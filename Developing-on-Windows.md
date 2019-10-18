If you want to set up the OpenBMC development environment on a Windows laptop, there are several options:
* [VirtualBox](#virtualbox)
* [Docker for Windows](#docker-for-windows)
* [Hyper-V with Linux](#hyper-v-with-linux)
* [Windows Subsystem for Linux](#windows-subsystem-for-linux)
 
## VirtualBox
* Overview
  * VirtualBox is widely used within the OpenBMC community.
  * VirtualBox runs on Windows, Linux, Macintosh, and Solaris.
  * You can perform full bit-bake builds and SDK builds.
  * You can run test cases using the local CI build process with Docker (https://github.com/openbmc/docs/blob/master/local-ci-build.md).
  * Does not seem to work when Hyper-V is enabled, so you cannot run Hyper-V and VirtualBox at the same time.
* Tips
  * Allocate at least 200 Gig of disk space if you want to do full bitbake and SDK builds.
  * Allocate at least 16 Gig of RAM.
  * Allocate all of your CPUs.  The performance hit is not noticeable except during heavy builds.
  * Allocate 128 MB to Video Memory.  The default setting is quite low and sometimes causes the GUI login to hang due to lack of memory.
  * If you are using the default "NAT" networking configuration:
    * If you are having DNS issues, you may need to run the following Windows commands:
      * `cd to "C:\Program Files\Oracle\VirtualBox"`
      * `VBoxManage modifyvm "VM name" --natdnshostresolver1 on`
    * You can ssh from Windows into the Linux VM using port forwarding.
  * Bitbake recommends running twice as many parallel build tasks (threads) as you have processor cores.  For example, if you have 6 cores, then 12 tasks/threads are recommended.  This can be accomplished by adding the following line to your build/conf/local.conf file:
```
          BB_NUMBER_THREADS = "12"
```
 
## Docker for Windows
* Overview
  * Docker for Windows provides a Docker environment that can run both Linux and Windows images/containers.
  * You need to create a Dockerfile that is used to build your development environment image.
  * Your development environment should be based on an existing Docker image containing the Linux distribution.
  * Once the Docker image is built, you can run your development environment in a Linux container.
  * You can perform full bit-bake builds.
  * Uses Hyper-V for virtualization.
* Tips
  * You will need to rebuild your development environment image each time you need to add or remove a software package.
  * You should store your file system data in a bind mount or volume.  That will allow your data to persist after the container stops running.  Containers themselves are not supposed to contain persistent data.
  * It is possible to have your development environment spawn another Docker container for CI build/test.  However, the method is not obvious.  You need a bind mount to the docker.sock file.
 
## Hyper-V with Linux
* Overview
  * Windows 10 provides an optional hypervisor named Hyper-V.
  * Linux can run on top of the hypervisor.
  * Hyper-V must be enabled using Control Panel -> Programs -> Turn Windows features on and off.
  * You can create a new Linux virtual machine using the Hyper-V Quick Create tool.
  * Once a virtual machine is created, you can configure and run it using the Hyper-V Manager.
  * You can perform full bit-bake builds.
* Tips
  * Enhanced Session Mode provides better GUI behavior and performance.  During the Linux install/setup, make sure you choose "Require my password to login".  Otherwise enhanced session mode does not work properly.
  * You may need to modify the disk partitions/space usage.  You can do that by booting the VM using the GParted ISO.
 
## Windows Subsystem for Linux
* Overview
    * The Windows Subsystem for Linux (WSL) enables you run a Linux distribution.
    * You install the distribution from the Microsoft Store.  Setup is fast and easy.
    * Unfortunately at this time (October, 2019) you cannot perform bitbake builds in WSL.  The bitbake command fails saying it is not supported in WSL.  This is apparently a known problem with OpenEmbedded on WSL.
    * The latest version of WSL uses Hyper-V.