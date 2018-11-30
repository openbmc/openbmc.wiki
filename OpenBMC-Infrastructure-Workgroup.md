## Access Information

We meet every other Wednesday (see agenda below), 3:00pm Central Time (currently 2100 UTC)

Next meeting 12/12

https://ibm.webex.com/meet/andrewg 

## Agenda

- Review [11-27 Meeting Minutes](#11-27-meeting-minutes)
- Term definition (per repository CI vs. meta-* CI vs. openbmc/openbmc CI)
- Overview by Andrew on what we have currently
- Review current [infrastructure](#current-infrastructure)
- Review current [infrastructure scripts](#infrastructure-scripts)
- Alternatives to existing flow (ability to use freely provides clouds
for open source projects, ...)
- Process for adding hardware CI (mechanism for individuals to add HW
CI to gerrit commits)
- Gerrit, Jenkins, and build node periodic update process
- Overall maintenance and responsibilities for infrastructure
- Supporting release branches (and potentially downstream branches)
- Potential Work Items
  - Documenting the existing flow
  - Managing the Jenkins nodes - Bringing new nodes online quickly
(chef, puppet, ansible?)
  - Pruning the downloads, sstate, and docker containers reliably
  - Managing and optimizing the CI flow (repository CI, meta CI, openbmc CI)
    - Which systems do we build?
  - Optimizations to existing scripts (docker building, CI, QEMU)
    - What could we do to be faster or to get more coverage?
    - What type of work could we do to profile our existing flows?
  - Move gerrit to [note-db](https://gerrit-review.googlesource.com/Documentation/note-db.html)?
  - Location to host doxygen output
  - Move to new [jenkins.openbmc.org](https://jenkins.openbmc.org/)?
- Set priorities on above items

## 11-27 Meeting Minutes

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


## Current Infrastructure
**Rackspace:** 1 Compute Node, Running openpower.xyz, used to build openpower images
```
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                16
On-line CPU(s) list:   0-15
Thread(s) per core:    1
Core(s) per socket:    1
Socket(s):             16
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 62
Model name:            Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz
Stepping:              4
CPU MHz:               2800.038
BogoMIPS:              5600.08
Hypervisor vendor:     Xen
Virtualization type:   full
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              25600K

MemTotal:       30848656 kB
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

```
**ITRenew:** 1 Compute Node, Used for bitbake and per-repository CI
builder3
```
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                40
On-line CPU(s) list:   0-39
Thread(s) per core:    2
Core(s) per socket:    10
Socket(s):             2
NUMA node(s):          2
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 62
Model name:            Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz
Stepping:              4
CPU MHz:               1296.531
CPU max MHz:           3600.0000
CPU min MHz:           1200.0000
BogoMIPS:              5601.46
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              25600K
NUMA node0 CPU(s):     0-9,20-29
NUMA node1 CPU(s):     10-19,30-39

MemTotal:       65941832 kB
```

**IBM:** 2 Compute Nodes, Used for bitbake, per-repository CI, and hosts gerrit.openbmc-project.xyz
builder4, ci1
```
Architecture:          ppc64le
Byte Order:            Little Endian
CPU(s):                80
On-line CPU(s) list:   0-79
Thread(s) per core:    8
Core(s) per socket:    10
Socket(s):             1
NUMA node(s):          1
Model:                 TN71-BP012
L1d cache:             64K
L1i cache:             32K
L2 cache:              512K
L3 cache:              8192K
NUMA node0 CPU(s):     0-79

MemTotal:       267683904 kB
```

### Infrastructure Scripts

#### [Build](https://github.com/openbmc/openbmc-build-scripts/blob/master/build-setup.sh)

Build the required docker image and then build the requested bitbake image. There is some discussion about breaking this into 2 separate scripts, 1 to build the docker container and one to build the image using the docker container. This enables easier unit test of changes to the docker building script.

#### [QEMU CI](https://github.com/openbmc/openbmc-build-scripts/blob/master/run-qemu-robot-test.sh)

This script calls [build-qemu-robot-docker.sh](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/build-qemu-robot-docker.sh) to build the required docker container.

run-qemu-robot-test.sh then calls [boot-qemu-test.exp](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/boot-qemu-test.exp) which will start up a QEMU session with the input bitbake image and wait for it to get to the login prompt.

run-qemu-robot-test.sh waits for the QEMU docker container to indicate it has reached the login prompt and then calls [run-robot.sh](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/run-robot.sh) which runs the QEMU CI robot tests against the QEMU docker container.

#### [Unit Test CI](https://github.com/openbmc/openbmc-build-scripts/blob/master/run-unit-test-docker.sh)

This script calls [build-unit-test-docker.sh](https://github.com/openbmc/openbmc-build-scripts/blob/master/build-unit-test-docker.sh) to build the required docker container.

run-unit-test-docker.sh then then calls [dbus-unit-test.py](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/dbus-unit-test.py). This script launches a dbus session, which is required for some unit tests.

dbus-unit-test.py then calls [unit-test.py](https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/unit-test.py) which will build any remaining dependencies into the docker container and run the unit test, code formatting, and cpp check tools.
