This page tracks the existing OpenBMC infrastructure. All infrastructure is donated by companies supporting OpenBMC.

## Debugging Infrastructure Issues

The best way to get attention on an infrastructure issue is to post in the #infrastructure channel of OpenBMC Discord.

There are ~4 people with access to the main infrastructure server, gerrit.openbmc.org.

To access this server, you will need someone who already has access to add your public ssh key to ~/.ssh/authorized_keys
Once in, you access via the following command: ssh root@gerrit.openbmc.org
You will be logged in as root, so be **careful**!

The server runs jenkins, gerrit, opengrok, and the autobump jobs. Each have their own user (`ls /home/`). All services are set to start upon a server reboot.

### Debugging and Restarting Gerrit

To access the docker container running gerrit, do the following:
- `docker ps`
  - Find "CONTAINER ID" for openbmc/gerrit-master-x86_64

```docker exec -e COLUMNS="`tput cols`" -e LINES="`tput lines`" -ti <CONTAINER ID> bash  # Enter into running docker container```

- su gerrit && cd  # switch to gerrit id and go to home dir
- Debug:
  - Look at ./logs/error_log
  - ./bin/gerrit.sh restart  # restart server

### Debugging and Restarting Jenkins
- Most debug should be possible in the jenkins web UI. If not, see next step.
- In general, probably best to just do a "docker restart <jenkins container id>" if it's totally broken.
- If jenkins has crashed, `su jenkins-master && ~/scripts/start-jenkins.sh`

## Current Infrastructure
**IBM:** 1 Compute Node, Used to run gerrit, jenkins, opengrok and per-repository CI

builder_ibm_c0
```
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Byte Order:                      Little Endian
Address sizes:                   46 bits physical, 48 bits virtual
CPU(s):                          96
On-line CPU(s) list:             0-95
Thread(s) per core:              2
Core(s) per socket:              24
Socket(s):                       2
NUMA node(s):                    2
Vendor ID:                       GenuineIntel
CPU family:                      6
Model:                           85
Model name:                      Intel(R) Xeon(R) Platinum 8260 CPU @ 2.40GHz
Stepping:                        7
CPU MHz:                         1001.001
CPU max MHz:                     3900.0000
CPU min MHz:                     1000.0000
BogoMIPS:                        4800.00
Virtualization:                  VT-x
L1d cache:                       1.5 MiB
L1i cache:                       1.5 MiB
L2 cache:                        48 MiB
L3 cache:                        71.5 MiB
NUMA node0 CPU(s):               0-23,48-71
NUMA node1 CPU(s):               24-47,72-95

MemToal: 96GB

Hard Drive: 4TB

```

**Google:** 2 Compute Nodes, Used for bitbake and per-repository CI

builder1
```
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                16
On-line CPU(s) list:   0-15
Thread(s) per core:    2
Core(s) per socket:    8
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 79
Model name:            Intel(R) Xeon(R) CPU @ 2.20GHz
Stepping:              0
CPU MHz:               2200.000
BogoMIPS:              4400.00
Hypervisor vendor:     KVM
Virtualization type:   full
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              56320K
NUMA node0 CPU(s):     0-15

MemTotal:       61847228 kB

Hard Drive: 1TB
```

builder2
```
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                16
On-line CPU(s) list:   0-15
Thread(s) per core:    2
Core(s) per socket:    8
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 63
Model name:            Intel(R) Xeon(R) CPU @ 2.30GHz
Stepping:              0
CPU MHz:               2300.000
BogoMIPS:              4600.00
Hypervisor vendor:     KVM
Virtualization type:   full
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              46080K
NUMA node0 CPU(s):     0-15
Flags:                 fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand hypervisor lahf_lm abm invpcid_single pti ssbd ibrs ibpb stibp fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid xsaveopt arat arch_capabilities

Hard Drive: 1TB

```


**Equinix:** 1 Compute Node,  Used for bitbake and per-repository CI
builder_equinix_c0
```
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Byte Order:                      Little Endian
Address sizes:                   43 bits physical, 48 bits virtual
CPU(s):                          48
On-line CPU(s) list:             0-47
Thread(s) per core:              2
Core(s) per socket:              24
Socket(s):                       1
NUMA node(s):                    1
Vendor ID:                       AuthenticAMD
CPU family:                      23
Model:                           49
Model name:                      AMD EPYC 7402P 24-Core Processor
Stepping:                        0
CPU MHz:                         3213.979
BogoMIPS:                        5589.74
Virtualization:                  AMD-V
L1d cache:                       768 KiB
L1i cache:                       768 KiB
L2 cache:                        12 MiB
L3 cache:                        128 MiB
NUMA node0 CPU(s):               0-47

Total online memory:    63.8G
```

**Facebook:** 4 Compute Node,  Used for bitbake and per-repository CI
builder_fb_c0, builder_fb_c1, builder_fb_c2, builder_fb_c3

### Infrastructure Scripts and Jenkins Jobs

#### [Build](https://github.com/openbmc/openbmc-build-scripts/blob/master/build-setup.sh)

Build the required docker image and then build the requested bitbake image. This is the main script utilized by jenkins to do full image builds of all supported CI systems.

#### [QEMU CI](https://github.com/openbmc/openbmc-build-scripts/blob/master/run-qemu-robot-test.sh)

This script calls [build-qemu-robot-docker.sh](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/build-qemu-robot-docker.sh) to build the required docker container.

run-qemu-robot-test.sh then calls [boot-qemu-test.exp](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/boot-qemu-test.exp) which will start up a QEMU session with the input bitbake image and wait for it to get to the login prompt.

run-qemu-robot-test.sh waits for the QEMU docker container to indicate it has reached the login prompt and then calls [run-robot.sh](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/run-robot.sh) which runs the QEMU CI robot tests against the QEMU docker container.

#### [Unit Test CI](https://github.com/openbmc/openbmc-build-scripts/blob/master/run-unit-test-docker.sh)

This script calls [build-unit-test-docker](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/build-unit-test-docker) to build the required docker container.

run-unit-test-docker.sh then then calls [dbus-unit-test.py](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/dbus-unit-test.py). This script launches a dbus session, which is required for some unit tests.

dbus-unit-test.py then calls [unit-test.py](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/unit-test.py) which will build any remaining dependencies into the docker container and run the unit test, code formatting, and cpp check tools.

### [Jenkins Jobs](https://jenkins.openbmc.org/)

[ci-openbmc](https://jenkins.openbmc.org/job/ci-openbmc/) is the main job that triggers when a new gerrit commit is uploaded to a openbmc/openbmc layer.

[run-ci-in-qemu](https://jenkins.openbmc.org/job/CI-MISC/job/run-ci-in-qemu/) executes provided image in QEMU and runs basic robot test suite to ensure image gets to BMC Ready and basic external interfaces (REST,IPMI,ssh) work as expected.

[ci-repository](https://jenkins.openbmc.org/job/ci-repository/) is the job which runs unit tests on all sub-repo openbmc projects

The bash scripts run by these jenkins jobs can be found up in the [jenkins](https://github.com/openbmc/openbmc-build-scripts/tree/master/jenkins) subdirectory.
## Access Information

Workgroup has been disbanded, below are the meeting minutes

**Next meeting None**

## Previous Agendas

- Review [June 26th Meeting Minutes](#06-26-19-meeting-minutes)
- Review recent changes to infrastructure gerrit [repo](https://gerrit.openbmc-project.xyz/#/q/project:openbmc/openbmc-build-scripts)
- Review [action item spreadsheet](https://docs.google.com/spreadsheets/d/1Y-AqTr3DIFoX6bTJgJn4_wTDFjXeYMRcpNM06io0r1A/edit?usp=sharing) and prioritize

## Links
- Current [infrastructure](#current-infrastructure)
- Current [infrastructure scripts](#infrastructure-scripts)

## Terms
- **Unit Test CI**: CI run on individual repositories, does make check, clang checks, cpp scans
- **Meta CI**: Extracts openbmc.git, puts meta layer under test into it and does bitbake then QEMU run
- **OpenBMC CI**: Final phase of CI, performs a bitbake and runs in QEMU

## 06-26-19 Meeting Minutes
- Nice support is in and enabled now (reduce bitbake build priority to give QEMU priority)
  - Using nice -1 right now, watch things, maybe nice -19 is better
- gcc9 is going to require Ubuntu 19.10
  - William to put up some commits for updates to CI docker
- Anything special for the 2.7 release?
  - At a minimum, build openbmc/openbmc changes for the tag
  - Wait for community feedback before doing any extra work
- Downstream building of witherspoon-128 ok? Should we give downstream votes or just the gerrit comment?
  - Long term we need reference platform(s). These would get votes, non-reference systems can give recommendations but not prevent a merge
  - We don't have reference platforms so for now it's whatever we want. witherspoon-128 will give -1 on a fail, no score (just success comment) on success
  - We don't want downstream machines to stop upstream changes, hence why we need reference platform(s). TSC should drive this discussion.
- Infrastructure maintenance next week
  - https://www.gerritcodereview.com/2.16.html (2.16.9), security patches on all nodes, reboot
  - no complaints, disable cron job hacks to clean up bitbake caches and instead just delete everything each quarter

## 05-15-19 Meeting Minutes

- Witherspoon128 coming, this is a frankenstein-like system that will support PLDM/MCTP
  - Would like to put this into CI but also want to discuss thoughts with the community on how to do it
  - Brad: We should be able to enable mctp/pldm on any machine, just need a recipe
  - Images are orthogonal to machines
  - "I want to build a witherspoon-128 that has PLDM/MCTP OR IPMI inband"
  - The complexity comes when your matrix gets bigger and bigger (do you want Redfish, PEL logging, ...)
  - Patrick always has to take OpenBMC default and strip out lots of things, need software concept there?
  - William: All our machines have software features tied to the machine
  - Brad: Would like to see a lot less machine meta data and more software feature recipes
  - Needs more discussion
- What do to do about gerrit/github [issue](https://bugs.chromium.org/p/gerrit/issues/detail?id=10657)?
  - Try a gerrit server [upgrade](https://www.gerritcodereview.com/2.16.html)?
  - William to see if Nancy can get us any help?
- Proposal to add GSJ system to openbmc meta ci
  - Any issues? Adds Nuvoton and Quanta layers. Still need [kernel](https://github.com/openbmc/openbmc/issues/3542) support in 
  - Yes, team agrees it would be nice to get Nuvoton in
- Intermittent QEMU issues resolved by removing python applications?
  - Made it occur less, still there. See if we can make bitbake lower priority so QEMU gets priority
- Action: Ensure QEMU has higher priority then bitbake. Dedicate CPU cores to QEMU job?


## 04-03-19 Meeting Minutes

- Gerrit synch to github
  - Andrew asked Reed to attend release planning meeting next week to discuss
- CLA / Gerrit group discussion
  - Everyone agrees that tying the CLA and gerrit group (CI permission) makes sense
  - Kurt still working with Linux Foundation on getting automated process for CLA's
- gitsm issue
  - Clearing bitbake cache and rebuilding docker container on builder4 fixed it
  - upstream yocto has official fix, almost have that incorporate in openbmc master
- tiogapass moved to meta-ci layer to catch fails earlier
- 2.16 gerrit upgrade
  - Overall looking more stable, only issue is https://bugs.chromium.org/p/gerrit/issues/detail?id=10657
- What to do with results.txt (filesystem size analysis)
  - Push to github repo, then write tools to use that data
- Action Items
  - Andrew: wget of ipmi tarball - where we at with this? Can we get from github?
  - Andrew: Did https://github.com/openbmc/openbmc-build-scripts/issues/25 get fixed?
  - George: Add redfish validator to HW CI job once we have a clean run


## 03-06-19 Meeting Minutes

- Gerrit synch to github
  - Andrew to ask Reed for design doc to distro list with proposal on synching gerrit to github
- gitsm issue
  - https://github.com/openbmc/openbmc/issues/3480
  - Still a problem and still on this teams list to get to the bottom of (or at least get a workaround in place for)
- Our first tiogapass fail in openbmc/openbmc
  - Move tiogapass to meta layer
  - Andrew to look into removing meta-* layers that are not tested by the systems in CI
    - Email list to let them know they will need to verify manually if this is done in gerrit
- Gerrit server crashed twice, without any relevant FFDC in last 2 weeks
  - Team decision to go straight to late 2.16 release
  - This will by default use the new PolyGerrit view. William has been using without issue.
  - Andrew to work on upstreaming scripts that are used to upgrade gerrit
- wget of ipmi tarball intermittently failing
  - Andrew to email Alexander (and list) and see if we can get github to host the required tarball
- /usr/loca/share installation issues in docker
  - https://github.com/openbmc/openbmc-build-scripts/issues/25
  - William and Andrew have on the TODO list. Unclear if it's build script or repo related.
- Dedicating some time in next sprint to infrastructure
  - Verify disaster recovery
  - Gerrit server upgrade
  - wget and /usr/local and gitsm issue
- What to do with rootfs analysis?
  - Michael to update script to take a max size as input
  - Andrew to have jenkins job provide max size and fail if it is reached
  - Not perfect but at least gets us some sort of indication that things are going bad. This will not fail code integration, just the post-integration build.
  - 2nd phase would be to create a separate job that pulls down file and plots graph of different sizes of files over time

## 02-20-19 Meeting Minutes

Actions: None

Notes:

- New gerrit group based authentication
  - https://github.com/openbmc/docs/blob/master/designs/ci-authorization.md
  - New script coming to synch gerrit id's to github organization so people can be assigned issues
- New filesystem analysis on every build
  - https://openpower.xyz/job/openbmc-build/distro=ubuntu,label=builder,target=witherspoon/lastSuccessfulBuild/artifact/deploy/images/results.txt
  - bmcweb and www taking up lots of space.  Legacy options like port 3000 dbus api we could disable in bmcweb?
- Disaster recovery - very minimal backup of gerrit and no testing to ensure it can be restored
  - Really need to at least verify we can recover with the data that is backed up (Andrew)
  - Kurt working with Linux Foundation to try and get them to help host
- gitsm issues with dbus-broker and CI11 packages
  - https://github.com/openbmc/openbmc/issues/3480
  - http://git.yoctoproject.org/cgit.cgi/poky/commit/?id=1979d9162a335b7d4718a6697ca57bfa16237f0e
  - William is also seeing on his internal servers as well. Had upstream proposal to switch dbus-broker over to release (vs. sub modules) but no solution yet to CI11.
  - Free beer(s) from Andrew for anyone who figures this one out
- s2600wf was broken - add to CI?
  - https://gerrit.openbmc-project.xyz/#/c/openbmc/meta-intel/+/18389/
  - Wait for someone to ask for it

## 01-23-19 Meeting Minutes

Actions:
- Sai to look into upstream status of patches required for support of FB system. Goal is to get this system added to bitbake CI builds

Notes:

- Thud Branch
  - No changes have been backported yet so difficult to know status of infrastructure
  - In theory, everything in place to support it except for per repository CI dependent repositories
  - Wait until there is an actual issue before pushing on thud branches in per repository CI dependent repositories

- Library Versioning
  - Long term, we should look into versioning our libraries
  - Versions can change when API broken or new function added and repos can specify their library version depdencies.

- CI Improvements
  - Break HW CI up into stages
    - Quick validation to ensure basics work, then longer running tests that update gerrit later
- Meson movement
  - Different groups are starting to look into moving to it.
  - Everything should be in place, vendoring may be challenging if a repos use it

## 01-09-19 Meeting Minutes

Actions:
- Sai to look into upstream status of patches required for support of FB system. Goal is to get this system added to bitbake CI builds
- Brad and Kurt - Discuss upstream machine within community call and release workgroup (see minutes below).

Notes:
- Why do we need an upstream machine?
  - Allows people to verify their work
  - Allows CI infrastructure to verify someones work
  - Allows for a very crisp definition of what needs to work to get changes into openbmc/openbmc
  - The machines in meta-* are starting to get out of control. There's no clear statement on what it means once you get a machine into openbmc/openbmc. Some are clearly not maintained, some don't build, some don't work, ...
  - Someone puts a nasty bbappend hack in their layer, Brad has to merge that into openbmc/openbmc. It's not his layer they're changing, but he's the maintainer of openbmc/openbmc. Causes some conflict.
  - Moving the majority of machines out of openbmc/openbmc and into third party distributed repositories allows a leaner focus by the OpenBMC community
  - How do we pick which machines are in upstream openbmc/openbmc? Vote? At a minimum hardware CI needs to be provided by machine owner.

- CI escape discussion
  - A change was made sdbusplus that broke phosphor-dbus-interfaces. Our current CI uses a cached phosphor-dbus-interfaces in the docker container so it was not rebuilt with the sdbusplus change under test
  - Need to either figure out all repositories that depend on repository under test OR ...
  - Just bitbake the reference machines with the repository under test
    - This will require a large increase in build infrastructure systems

- HW CI Testing
  - First, need people to want their machines tested
  - Then need them to setup internal jenkins servers to test commits and comment on them in gerrit
  
- Brainstorming
  - If you want your system in openbmc/openbmc then you need a jenkins instance setup that builds for it against all commits that affect a layer it uses

## 12-12-18 Meeting Minutes

Actions:
- Sai to look into upstream status of patches required for support of FB system. Goal is to get this system added to bitbake CI builds
- Andrew - Add branch and testing discussion to community call about upcoming release

Notes:
- Reviewed [11-27-18 Meeting Minutes](#11-27-18-meeting-minutes)

- Simulation Usage Discussion
  - Some use of romulus and witherspoon QEMU by William when doing something that may be destructive to a system
  - Sai noted that his company is focused on getting existing hardware working so not much simulation use
  - Some companies have hardware constraints, some have people who can write simulation constraints
- Does netbooting images alleviate some need for QEMU? (i.e. easier to recover HW)
  - Wont get uboot testing, and will miss out on some aspect of code update flow (not covered in QEMU anyway) but would help recover hardware.
- SPI chip emulator usage
  - Emulates the flash chip to the BMC but it's super fast to update via a USB interface
  - Pretty expensive but on a few CI systems could increase throughput and recovery time

- Upcoming 2.6 Release Discussion
  - Will probably need to branch everything, Andrew to add to community call for discussion
  - Infrastructure scripts will need to be updated to support branches
  - Jenkins jobs will need to be modified to build appropriate branches
  - Agree to testing plan for release (1 POWER and 1 x86 system?)

- Upstream Systems
  - Email on mailing list on this topic "OpenBMC Upstream Reference System(s)"
  - What are the steps to getting your system upstream and supported?
    - Get it in upstream code base
    - Get it built automatically as a part of meta and/or OpenBMC CI
    - Get it built and then have QEMU and hardware CI run against it
  - Should have some form of simulation available, like romulus and witherspoon do now in QEMU
  - Different OpenBMC based system run very different OpenBMC stacks - are we converging over time?
  - OpenBMC stacks are mostly different based on the host, so do we get a reference system for POWER, x86, and ARM initially? Maybe we converge those stacks over time? (mapper, bmcweb, mctp/pldm, ...).


## 11-27-18 Meeting Minutes

Actions:
- Sai to update build-setup.sh with new Facebook system and Andrew to add to build list
- Andrew to create spreadsheet with proposed work items for workgroup so team can add and rank
- Everyone evangelize the work this workgroup needs to get done with their teams!

CI terms:
- **Unit Test CI**: CI run on individual repositories, does make check, clang checks, cpp scans
- **Meta CI**: Extracts openbmc.git, puts meta layer under test into it and does bitbake then QEMU run
- **OpenBMC CI**: Final phase of CI, performs a bitbake and runs in QEMU

Brad Vision - Some day OpenBMC CI will go away, or will be very limited to a supported upstream system

Alternatives to how we do things?
- Azure cloud? Github providing CI service? Travis CI is used by a lot of companies.
- No matter what, we'll never be as efficient as we are with our own infrastructure due to sstate/download caching as well as docker container caching

How does someone add their own hardware to CI flow?
- Monitor for appropriate changes, test on hardware, update gerrit commit with status
- Should happen within 1 hour and must report fail data so gerrit commit owner can easily debug

Do we have upstream hardware that upstream supports?
- No, this is a hot topic. We need a system (or systemd) that cover as much code as possible that is on hardware which is easy to get.

New systems to add to Meta CI and OpenBMC CI?
- Yes, Sai will add new facebook system to build-setup.sh and request Andrew add to build list

Keeping gerrit, jenkins, build nodes up to date
- Periodic manual updating is not preferred, need to be more automated to ensure proper security fixes are picked up

Supporting release branches
- Some tooling and jenkins work will need to be done to handle the first release branch from OpenBMC

What is our current bottlenecks?
- CPU - bitbake uses lots of CPU

Testing:
- Any kernel tests in the CI infrastructure - Not currently other then basic boot and validation of userspace

Additional Action Items:
- Capture sstate from master builds, but not shared sstate, just the one for that build
- Etherpad service for team