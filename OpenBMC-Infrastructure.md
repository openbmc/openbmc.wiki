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

builder_google_c0
```
Architecture:            x86_64
  CPU op-mode(s):        32-bit, 64-bit
  Address sizes:         46 bits physical, 48 bits virtual
  Byte Order:            Little Endian
CPU(s):                  72
  On-line CPU(s) list:   0-71
Vendor ID:               GenuineIntel
  Model name:            Intel(R) Xeon(R) CPU @ 2.00GHz
    CPU family:          6
    Model:               85
    Thread(s) per core:  2
    Core(s) per socket:  18
    Socket(s):           2
    Stepping:            3

MemTotal:       260GB

Hard Drive: 1TB SSD
```

builder_google_c1
```
Architecture:            x86_64
  CPU op-mode(s):        32-bit, 64-bit
  Address sizes:         46 bits physical, 48 bits virtual
  Byte Order:            Little Endian
CPU(s):                  72
  On-line CPU(s) list:   0-71
Vendor ID:               GenuineIntel
  Model name:            Intel(R) Xeon(R) CPU @ 2.00GHz
    CPU family:          6
    Model:               85
    Thread(s) per core:  2
    Core(s) per socket:  18
    Socket(s):           2
    Stepping:            3

MemTotal:       260GB

Hard Drive: 1TB SSD

```


**AMD:** 1 Compute Node,  Used for bitbake and per-repository CI
builder_amd_c0
```
Architecture:             x86_64
  CPU op-mode(s):         32-bit, 64-bit
  Address sizes:          52 bits physical, 57 bits virtual
  Byte Order:             Little Endian
CPU(s):                   64
  On-line CPU(s) list:    0-63
Vendor ID:                AuthenticAMD
  BIOS Vendor ID:         Advanced Micro Devices, Inc.
  Model name:             AMD
    BIOS Model name:      ACPU @ 3.1GHz
    BIOS CPU family:      107
    CPU family:           26
    Model:                2
    Thread(s) per core:   2
    Core(s) per socket:   32
    Socket(s):            1
    Stepping:             0
    Frequency boost:      enabled
    CPU(s) scaling MHz:   38%
    CPU max MHz:          4205.1260
    CPU min MHz:          1500.0000
    BogoMIPS:             6290.90
Virtualization features:
  Virtualization:         AMD-V
Caches (sum of all):
  L1d:                    1.5 MiB (32 instances)
  L1i:                    1 MiB (32 instances)
  L2:                     32 MiB (32 instances)
  L3:                     128 MiB (4 instances)
NUMA:
  NUMA node(s):           1
  NUMA node0 CPU(s):      0-63

Total online memory:    258 G

Hard Drive: 1.8 TB NVMe SSD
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
