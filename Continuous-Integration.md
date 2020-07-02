## Jenkins
OpenBMC project has a [Jenkins Instance](https://jenkins.openbmc.org/) for continuous integration.

### Build and configuration
The machine uses the [official Jenkins image](https:_jenkins-ci.org/content/official-jenkins-lts-docker-image) running in a docker container.

We want to run OpenBMC builds under docker also, so that we can easily test various distributions. To avoid docker in docker, we will add the host as a jenkins node and run the docker build instances there.

Therefore the host:
 * runs the latest upstream docker
 * has jenkins master running in official docker container
 * is running as a jenkins slave build node, with a local jenkins user
 * runs jenkins builds in docker containers on the host, kicked off by the jenkins master

#### Docker prep
As the machine is using Ubuntu 14.04 (which comes with Docker 1.01) we will use the [upstream docker repo](https:_docs.docker.com/engine/installation/ubuntulinux/) (supports exec and overlay, etc).

``` bash
apt-key adv --keyserver hkp:_pgp.mit.edu:80 --recv-keys \
58118E89F3A912897C070ADBF76221572C52609D
cat > /etc/apt/sources.list.d/docker.list << EOF
# Ubuntu Trusty
deb https:_apt.dockerproject.org/repo ubuntu-trusty main
EOF
apt-get update && apt-get install docker
```

Set docker to [use overlay fs](https:_sthbrx.github.io/blog/2015/10/30/docker-just-stop-using-aufs/) instead of aufs.

``` bash
echo 'DOCKER_OPTS="--storage-driver=overlay"' >> /etc/default/docker
mkdir -p /scratch/var/lib/docker/
echo "/var/lib/docker /scratch/var/lib/docker none bind 0 0" >> /etc/fstab
mount -a
service docker restart
```

#### Jenkins prep
Create the home dir for the host jenkins user.
``` bash
mkdir -p /scratch/var/lib/jenkins/
echo "/var/lib/jenkins /scratch/var/lib/jenkins none bind 0 0" >> /etc/fstab
mount -a
```

The jenkins user inside the docker container has a home dir at /var/jenkins_home so we will mount this directory from the host (/scratch/var/lib/jenkins/) rather than using a docker image container, for easy access to shared data.

The jenkins user in the jenkins docker container has uid and gid of 1000, which on the ubuntu host is the ubuntu user. Therefore this directory will be owned on the host by the ubuntu user (which will be the jenkins user inside the container).

``` bash
chmod 777 /scratch
chmod +t /scratch
mkdir -p /scratch/docker-jenkins/jenkins_home
chown ubuntu:ubuntu /scratch/docker-jenkins
```

Install dependencies for running as a jenkins slave and docker
``` bash
apt-get install openjdk-7-jre expect libsdl1.2debian
```

Create a local jenkins user on the host and add to docker group to run containers for jenkins slave builds.

``` bash
adduser jenkins --home /var/lib/jenkins
passwd jenkins
gpasswd -a jenkins docker
chown jenkins:jenkins -Rf /scratch/var/lib/jenkins
```

Switch to the jenkins user, create ssh keys (to log in from jenkins host) and test.
``` bash
su - jenkins
ssh-keygen
ssh-copy-id localhost
exit
```

##### Create local reference git repos
Switch to jenkins user and pull some git repos.
``` bash
su - jenkins
mkdir git && cd git
git clone https:_github.com/openbmc/openbmc.git
```

#### Create Jenkins docker container
Now that we have docker running, let's create the jenkins container, passing through our mount point for shared data. We will configure it to restart automatically so that the docker service starts it up again on a reboot. We pass through ports 8080 for Jenkins and 50000 for slave communication.

``` bash
docker run --name jenkins --restart=always -p 50000:50000 -p 8080:8080 -v \
/scratch/docker-jenkins/jenkins_home:/var/jenkins_home -it jenkins
```
### Jenkins configuration

Make sure the following plugins are installed and enabled:

 * conditional-buildstep
 * Dynamic Axis
 * embeddable-build-status
 * GitHub plugin
 * GitHub API Plugin
 * GitHub Pull Request Builder
 * JUnit Plugin
 * Matrix Authorization Strategy Plugin
 * Matrix Project Plugin
 * Multiple SCMs plugin
 * Parameterized Trigger plugin
 * Plain Credentials Plugin
 * Run Condition Plugin
 * Run Condition Extras Plugin
 * SSH Slaves plugin
 * Token Macro Plugin
 * Workspace Cleanup Plugin

Browse to _Manage Jenkins_ -> _Configure System_ and set:
 * _Shell executable_ default shell to /bin/bash
 * _Quiet period_ to 10 or 20

Set job subject line to HTML, so that links to PR work.
Browse to _Manage Jenkins_ -> _Configure Global Security_ and set:
  * _Markup Formatter_ to _Safe HTML_

Add an ssh key to allow jenkins to ssh into the host:
Browse to _Credentials_ -> _Global credentials (unrestricted)_
 * Click _Add Credentials_
 * Under _Kind_ drop down, select _SSH Username with private key_
 * _Username_ to "jenkins"
 * Under _Private Key_ select _From the Jenkins master ~/.ssh_
 * Under _Passphrase_ type in the passphrase for the key
 * Under _Description_ type something meaningful

Browse to _Manage Jenkins_ -> _Manage Nodes_ and select:
 * _New Node_

Fill in the details for the host:
 * _Node name_ = _Slave_
 * _Dumb Slave_
 * Select _OK_
   * _# of executors_ = _10_
   * _Remote root directory_ = _/var/lib/jenkins_
   * _Labels_ = _docker_
   * _Launch method_ = _Unix machines via SSH_
     * _Host_ = _openpower.xyz_
     * _Credentials_ = the ssh one you added previously
   * _Save_

Back at _Nodes_, select the master and click _Configure_, set:
 * _# of executors_ = 0
 * _Save_

##### Generate a GitHub token

Browse to _Manage Jenkins_ -> _Configure System_

Under _GitHub Pull Request Builder_ click _Create API Token_ and enter the username and password of the GitHub account who Jenkins will be managing the pull requests on behalf of (perhaps a jenkins bot).

Select the newly created credentials from the _Credentials_ drop down.

Note: If you are using two-factor auth on GitHub, then you might need to [create the token manually](https:_github.com/settings/tokens) instead, with permissions _repo_ and _repo:status_. Then in Jenkins, create a new _api.github.com_ credential domain with _Add domain_ and use those details from GitHub to add a credential account of _Shared Text_ type.

Now set the following:

[[/images/01-github-pr.png]]
[[/images/02-github-pr.png]]

##### GitHub hook build job
At Jenkins login screen click _New Item_ to create our job:
[[/images/02-jenkins-job-creation.png]]

Now, set the following:
[[/images/03-jenkins-job-details.png]]
[[/images/04-jenkins-job.png]]
[[/images/05-jenkins-job.png]]
[[/images/06-jenkins-job.png]]
[[/images/07-jenkins-job.png]]
[[/images/08-jenkins-job.png]]
[[/images/09-jenkins-job.png]]


##### Pull Request Job
For the Pull request job, create a _New Item_ but copy the above job _openbmc-build_.

[[/images/12-jenkins-pr-job.png]]

Then before saving, make the following changes:

Tick _This build is parameterized_ and set:

[[/images/12-jenkins-pr-job.png]]

Set the Refspec and branch to build under the git job:

[[/images/14-jenkins-pr-job-git.png]]

Under Triggers, remove _Build when a change is pushed to GitHub_ and tick _GitHub Pull Request Builder_ and set:

[[/images/15-jenkins-pr-job-builder.png]]

Remove post build steps:

[[/images/15-jenkins-pr-job-remove.png]]

Save the job.

### Adding external slaves

We have some external slaves hooked up to openpower.xyz. They should have a fast internet connection for downloading and uploading packages, at least 30GB of disk space, and more than 4 CPU cores to be useful.

This method is for machines with a public facing IP address.

1. Fire up a machine with a modern Linux distribution. Ubuntu 16.04 is the most tested option
1. Install java, docker and git
1. Add a `jenkins` user with the home directory `/var/lib/jenkins-slave`
1. Add https://ozlabs.org/~joel/openpower.xyz-jenkins-pubkey.txt to jenkins' `~/.ssh/authorized_keys`
1. Contact joel@jms.id.au (shenki on #openbmc) and ask for the slave to be added to openpower.xyz, providing the machine name and IP address or DNS name
