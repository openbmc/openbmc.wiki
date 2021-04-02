**External links:**
  [**Attend the meeting**](https://ibm.webex.com/meet/joseph.reynolds1)
| [**Meeting Minutes**](https://docs.google.com/document/d/1b7x9BaxsfcukQDqbvZsU2ehMq4xoJRQvLxxsDUWmAOI)
| [**Report an issue**](https://github.com/openbmc/docs/blob/master/security/how-to-report-a-security-vulnerability.md)
| [**Security advisories**](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=Security+Advisory)

## Purpose
The security working group helps move toward security ideals.
Recent topics are:
* Implement best practices from upstream projects, nginx [controls](https://docs.nginx.com/nginx/admin-guide/security-controls) and [advisories](http://nginx.org/en/security_advisories.html) for example.
* Implement [static code analysis](https://en.wikipedia.org/wiki/Static_program_analysis).  Some repos perform cppcheck as part of the Gerrit code review process.  Details are in https://github.com/openbmc/openbmc-build-scripts.
* Design focus: User management (for BMC user roles and authorization).
* Document security-relevant BMC interfaces (attack surfaces) as part of a threat model, and team practices.
   - https://github.com/openbmc/docs/blob/master/security/network-security-considerations.md
   - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/22404 (BMC threat model - in review)

## Access information (meetings)
Meetings are held every other Wednesday at 10:00am PDT (noon CDT).

The video and phone access: 
* Join via Web: https://ibm.webex.com/meet/joseph.reynolds1
* Join via Phone: Use access code: 927 034 486 -- United States Toll Free: 1-844-531-0958.  [Click here for other phone numbers](https://ibm.webex.com/cmp3300/webcomponents/widget/globalcallin/globalcallin.do?siteurl=ibm&serviceType=MC&ED=756982637&tollFree=1)
* Visit the Webex web site for more ways to join or for an updated access code.

**Agenda items and notes from previous meetings** are in [Google Docs](https://docs.google.com/document/d/1b7x9BaxsfcukQDqbvZsU2ehMq4xoJRQvLxxsDUWmAOI).

Meetings are informal.  If you have a topic, add it to the agenda, send an email to the list, or simply attend a meeting and introduce your topic there.

## Where to find more information

Most OpenBMC security work happens in the following places:
 - The project's email and IRC venues: https://github.com/openbmc/openbmc#contact
 - Gerrit reviews (anchored by https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md) and currently: https://gerrit.openbmc-project.xyz/)
 - The security working group meetings

Threat models are available here:
 - Network security considerations - https://github.com/openbmc/docs/blob/master/security/network-security-considerations.md

Threat models and related docs are in review here: 
 - Threat model considerations - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/22404
 - OpenBMC security analysis - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/11164
 - Architecture interface overview - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/27969

## Security feature wish list
- Provide alternatives to network IPMI such as Redfish
- Use selected SE Linux features
- Default password - move away from the default root/0penBmc
- Use passwordless technology (like mTLS)
- Implement mTLS
- Don't run processes with root authority
- Isolate processes with technology like ARM TrustZone
- Secure boot the BMC - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/26169
- Support for Trusted Platform Management (TPM)
- Linux Integrity Management Architecture (IMA)
- RUST language
- Replace host IPMI with PLDM & MCTP
- Kernel address randomization, etc.
- Add Web App security features:
   - Delete the session when its password changes per https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
   - Require reauthentication when accessing sensitive features per https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#require-re-authentication-for-sensitive-features

## Security end-of-release checklist
Here are some things the community will look for as it prepares for a release.  We should send an email to the community with our thoughts on these topics:
1. Check industry standards for the following:
   - https connection protocols supported
   - ssh connection protocols supported
   - http response headers presented
   - certificates auto-generated (such as by bmcweb, and as LDAP client)
   - TODO: more!  Work through [network security considerations](https://github.com/openbmc/docs/blob/master/security/network-security-considerations.md).
2. Document changes which have security implications (bugs or features).  If the security or testing appears to be inadequate, comment on what improvements are needed.
3. Review security-related test cases. (list?)
4. Write up any other messages for the release notes.  For example, we can provide guidance to OpenBMC users that cover security practices or secure configurations, or highlight limitations which are new for the release.

## Security assurance workflow
We use publicly-available [information assurance](https://en.wikipedia.org/wiki/Information_assurance) documents 
to help prioritize security work and ensure all areas are addressed.  The project does not follow any particular approach, and instead uses these documents to identify security features and practices applicable to OpenBMC.  The information here is intended to be applicable to any security assurance scheme.

The list below is contains representative secure assurance documentation; it is not intended as a complete list.  Including a document should not be interpreted to mean OpenBMC follows the security scheme or complies with its guidance.
 - The [OpenBMC workflow][] impacts security.
 - The [Operating System Protection Profile (OSPP)](https://www.niap-ccevs.org/Profile/Info.cfm?PPID=442&id=442), where the OS is OpenBMC, and recognizing that OpenBMC is not intended as general purpose operating system.
- The [Virtualization Protection Profile (VPP)](https://www.niap-ccevs.org/Profile/Info.cfm?PPID=408&id=408) considers the BMC to be part of the platform management system.
- The Cloud Security Industry Summit:
   - [CSIS Secure Firmware Development Best Practices](https://github.com/opencomputeproject/Security/blob/master/SecureFirmwareDevelopmentBestPractices.md).
   - [CSIS A Case for a Trustworthy BMC](https://cloudsecurityindustrysummit.s3.us-east-2.amazonaws.com/a-case-for-a-trustworthy-bmc.pdf).
- The Open Compute Project [OCP Security Project](https://www.opencompute.org/wiki/Security).
- The [Center for Internet Security (CIS)](https://www.cisecurity.org/).

[OpenBMC workflow]: https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md

TODO: List security items that are important to project members, prioritize cost/benefit, and file defects against the project for new functions or features, doc updates needed, etc.  But consider [how to report a security vulnerability](https://github.com/openbmc/docs/blob/master/security/how-to-report-a-security-vulnerability.md) to report security bugs.

## Security assurance wish list
- Follow recommendations in publications such as [CSIS Secure Firmware Development Best Practices]().
- Checklist to help developers and testers think about security.
- Identify core security packages (and document their modes) Examples: busybox, openssl, dropbear.
- Identify configurations that are secure by default and provide mechanism (default recipe or add-on layer that sets them).
- Identify kernel security mode patches.
- Automated security testing during the code review process.  OpenBMC uses the Gerrit code review server which uses a Jenkins server to check the source code.  This should be leveraged to perform additional scans.  For example, use the `chipsec` tool.
- There is strong interest in following best practices from upstream projects.  The OpenBMC Yocto/bitbake build process can generate a Bill of materials (BOM) that includes information about all packages it retrieves (such as SPDX packages).  That is the starting point for Open source license compliance.  For security work, we would havw to get security advisories and CVEs for the packages we use.
- Write security assurance guides.  There have been multiple independent efforts to document various aspects of the security architecture, but the work is difficult, and time limited.  A basic [Network Security Considerations](https://github.com/openbmc/docs/blob/master/security/network-security-considerations.md) is merged into the project.  A larger scope [BMC Threat Model Considerations](https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/22404) is in review.

## Ideas for Initiatives
The group is interested in the following initiatives.

### Security testing
- Prevent denial of service (DoS) attacks which can be launched by script kiddies or by accidental misconfiguration of other agents in the data center.  Example: 443 port renegotiation attack (CVE-2011-1473) - https://github.com/openbmc/openbmc/issues/3624, attacks that can be prevented by rate limiting, etc.
- Work with the [OpenBMC test working group](https://github.com/openbmc/openbmc/wiki/Test-work-group).
- Develop security requirements to test against (see the "security assurance workflow" section above).
- Scan source code for security vulnerabilities: https://www.sonarqube.org.  (The existing clang-format tool is run during CI from here: https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/unit-test.py#L510.)
- Network penetration testing
- Host-based penetration testing?
- Fuzzing

### Using dynamic security scan tools
Community members use dynamic security scan tools that require a private licensed and the output of which is copyrighted so it cannot be shared with the OpenBMC community.  Examples of these tools include Nessus, HCL AppScan and ASoC,and tools from Synopsys: https://www.synopsys.com/software-integrity/security-testing.html  and Snyk: https://snyk.io/product/.
The usage pattern is for the downstream development team to run the scan tool and interpret the results, then push fixes back into the project, following [how-to-report-a-security-vulnerability](https://github.com/openbmc/docs/blob/master/security/how-to-report-a-security-vulnerability.md) as needed.

Perhaps more ideally, we would use a scan tool that we could publish results for the community. 

### Working group Action Items

- 11919 - ipmi password implementation: stoltz@: requests it be optional (not compiled in) and path to deprecation
   - Discussed here: https://lists.ozlabs.org/pipermail/openbmc/2019-September/018379.html
   - Allow BMC admin to disable network IPMI - https://github.com/ibm-openbmc/dev/issues/612
- Action Item(Google): Submit fixes to make ipmi-pass optional.
- Action Item: Look into and apply a static code analysis CI. (Under review)
- Action Item: whitelist extra security in CI (gcc or clang).
- Action Item: Need volunteer to check the size difference of using openssh instead of dropbear.

### Follow best practices from upstream projects
- Generate list of upstream projects (including openBMC projects)
- Identify security-relevant interfaces
- Identify security mechanisms and artifacts (user lists, ciphers, keys)
- Locate security configurations (upstream docs, OpenBMC bitbake recipes)
- Document OpenBMC decisions that led to custom security configurations
- Actively monitor for updates (versions, advisories)
- Create report for [OpenBMC releases](https://github.com/openbmc/openbmc/wiki/Release-Planning).
- [Yocto security][] efforts flow directly into the OpenBMC project.

[Yocto security]: https://wiki.yoctoproject.org/wiki/Security

### Model OpenBMC security functions
- Security models (firmware, physical access, trusted host)
   - OpenBMC architecture: https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/27969
   - Threat model (review): https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/22404
   - Network threats: https://github.com/openbmc/docs/blob/master/security/network-security-considerations.md
   - Build an OpenBMC threat model on top of the RunBMC spec (https://dropbox.tech/infrastructure/runbmc-ocp-hardware-spec-solves-data-center-bmc-pain-points) as discussed in the security working group minutes on 2020-06-10.
- Describe use cases (hobbyist, enterprise, scale out)
- List security features [list]:
   - Linux logins, SSH, PAM, LDAP, ReST APIs, web interfaces, reverse proxy, key pairs and certificates for: SSH, SSL, Firewall
   - Host-facing: IPMI, secure boot, digitally signed firmware, TPMs, hostile hosts
- For each feature:
   - Identify applicable standards
   - Identify security controls (bitbake layer, recipes, repos, /etc files)
   - Model risks: identify assets, threats, vulnerabilities
   - Document decisions

### Keep learning
- Interact with other groups (OpenBMC dev plus these): OpenCompute
- Linux foundation
- Trusted Computing Group
- Open Source Software Security (OSS Security)
- National Vulnerability Database
- Development security
   - Improve development process
   - Identify development ideals (links)
   - Developer education (gaps from ideals)
   - Actively participate in design and code reviews:
      + help clarify security considerations
      + help determine what testing is needed
- Security "fix-it" week ideas:
   - write documentation
   - write regression tests
   - brainstorm vulnerabilities & penetration tests
- Actively monitor all designs for security considerations
   - Help document security design
- Help write security test cases
- Background reading:
   - secure engineering
   - Wikipedia: Information_security
- Personal development, security professional: CISSP/CSSLP

## Applicable standards
 - TODO: Linux, OS
 - Open Web Application Security Project ([OWASP][]).
 - [Redfish security][] (part of DSP0266).
 - NIST Digital Identity Guidelines (NIST Special Publication 800-63B - https://pages.nist.gov/800-63-3/sp800-63b.html) apply to OpenBMC.  The passwords are called AAL1 "Memorized Secret".  OpenBMC also has SSH certificates and LDAP certificates to consider, and is working on mTLS (certificate based auth).
 - NIST Special Publication (SP) 800-193 "Platform Firmware Resiliency Guidelines"
https://doi.org/10.6028/NIST.SP.800-193
Which discusses the BMC's role in platform security.
 - https://www.owasp.org/index.php/OWASP_Internet_of_Things_Project
 - The Common Criteria (CC) standard: https://www.commoncriteriaportal.org/cc/
 - CA Law SB327 - https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=201720180SB327 as it related to authentication to the BMC via its network connection.


[OWASP]: https://www.owasp.org/
[Redfish security]: https://www.dmtf.org/standards/redfish

## Why is security important?

This section is to help motivate OpenBMC developers to focus on security topics.  The attacks are out there, and we must prevent them.

- Security researchers are targeting BMCs:
   + http://fish2.com/ipmi/
   + http://i.blackhat.com/us-18/Wed-August-8/us-18-Waisman-Soler-The-Unbearable-Lightness-of-BMC.pdf
   + http://i.blackhat.com/us-18/Wed-August-8/us-18-Waisman-Soler-The-Unbearable-Lightness-of-BMC-wp.pdf
   + https://airbus-seclab.github.io/ilo/ZERONIGHTS2018-Slides-EN-Turning_your_BMC_into_a_revolving_door-perigaud-gazet-czarny.pdf
   + https://arstechnica.com/information-technology/2019/02/supermicro-hardware-weaknesses-let-researchers-backdoor-an-ibm-cloud-server/
   + https://eclypsium.com/wp-content/uploads/2019/08/USBAnywhere.pdf
- A [**supply chain attack**](https://en.wikipedia.org/wiki/Supply_chain_attack) motivates the need for firmware digital signatures.
   + https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/
   + But what if your capacitor was actually a microcontroller? https://www.bloomberg.com/news/features/2018-10-04/the-big-hack-how-china-used-a-tiny-chip-to-infiltrate-america-s-top-companies  and  https://youtu.be/C7H3V7tkxeA?t=904
   + A web server module that opens up the HTTP request header Accept-Charset as an attack vector: https://forums.juniper.net/t5/Threat-Research/Growing-attacks-using-Accept-Charset-exploit/ba-p/469933
- An attack on upstream projects retrieved into the OpenBMC project:
   + https://gerrit.openbmc-project.xyz/#/c/16215
- The host system can gain full control of its BMC:
   + https://www.flamingspork.com/blog/2019/01/23/cve-2019-6260-gaining-control-of-bmc-from-the-host-processor/
- Why we need to fix security problems quickly:
   + https://www.scmagazine.com/linux-vulnerability-could-lead-to-ddos-attacks/article/786713/?utm_source=newsletter&utm_medium=email&utm_campaign=SCUS_Newswire_20180808&email_hash=6a4f091acbf900ed5e5a5085d3bdc9cf&hmSubId=i3iOegqpF241
- Why we care about coding style and code reviews:
   + http://users.csc.calpoly.edu/~jdalbey/SWE/Papers/att_collapse.html

## (WIP) Security Topics
This gives information about OpenBMC security topics and shows they relate to various security schemes.  The topics are adapted from publicly available high-level schemes like [Microsoft Security Engineering](https://www.microsoft.com/en-us/securityengineering), [Common Criteria](https://www.commoncriteriaportal.org/cc/), and [IBM Secure Engineering](https://ibm.com/redbooks) and [here](https://www.ibm.com/trust/security-spbd).

Some security guides span multiple topics:
 - Protection profiles:
    - There is no BMC protection profile either approved or in draft.  The following may apply to BMCs:
    - The [Operating System Protection Profile (OSPP)](https://www.niap-ccevs.org/Profile/Info.cfm?PPID=442&id=442), where the OS is OpenBMC, and recognizing that OpenBMC is not intended as general purpose operating system.
    - The [Virtualization Protection Profile (VPP)](https://www.niap-ccevs.org/Profile/Info.cfm?PPID=408&id=408) considers the BMC to be part of the platform management system.
 - The [Cloud Security Industry Summit CSIS Secure Firmware Development Best Practices](https://github.com/opencomputeproject/Security/blob/master/SecureFirmwareDevelopmentBestPractices.md). links to development practices such as the NIST 800 series and applies them to firmware development.  It addresses diverse areas including vulnerability tracking, digital signature topics, development practices, and details recommendations for BMCs. 

The topics are (WIP - placeholders):
### Education and awareness
todo

### Threat model
Here is a small subset of a BMC threat model showing where various schemes apply:
 - Network interfaces
    - HTTPS - Ref: [OWASP](https://www.owasp.org/)
       - Redfish / REST
       - WebUI - Ref: [vue security page](https://vuejs.org/v2/guide/security.html)
       - SNMP
    - Digital certificates
    - RAKP/RMCP+ / IPMI - Ref: IPMI security considerations
 - BMC card interfaces - Ref: BMC manufacturer guides
### Code scans
todo
### Security tests
todo
#### Function and regression test
todo
#### Dynamic scans
todo
#### Penetration testing
todo

### Vulnerability management and incident response
todo
### Development process
This includes planning, designs, reviews, secure coding.
References:
 - [CONTRIBUTING](https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md)
 - Discord > OpenBMC > [#workflows](https://discord.com/channels/775381525260664832/824012611539828808)
### Documentation
These describe where to find information about specifications, architecture, designs, code, and configuration.
#### Audit logs
todo
#### Communication paths
todo
#### Cryptographic support
todo
#### User data protection
todo
#### Authentication
todo
#### Security Management
todo
#### Privacy
todo
#### Protection of the BMC
todo
#### Resource Utilization
todo
#### BMC access, Trusted paths 
todo

### Incident response
todo
### Guidance documentation (for downstream projects and for BMC admins)
todo
### Supply chain
This includes source code from Yocto and projects built into the image.
### These topics are excluded:
- Threat assessment - varies between use cases
- Supply chain (physical) - not applicable 
