**External links:**
  [**Attend the meeting**](https://meet.google.com/fcr-ogje-etj)
| [**Meeting Minutes**](https://docs.google.com/document/d/1b7x9BaxsfcukQDqbvZsU2ehMq4xoJRQvLxxsDUWmAOI)
| [**Report an issue**](https://github.com/openbmc/docs/blob/master/security/how-to-report-a-security-vulnerability.md)
| [**Security advisories**](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=Security+Advisory)


## Purpose
The security working group helps move toward security ideals.
Recent topics are:
* Implement best practices from upstream projects, nginx [controls](https://docs.nginx.com/nginx/admin-guide/security-controls) and [advisories](http://nginx.org/en/security_advisories.html) for example.
* Implement [static code analysis](https://en.wikipedia.org/wiki/Static_program_analysis).
* Creating a security response team to privately address vulnerabilities (done).
* Design focus: User management (for BMC user roles and authorization).
* Documenting security-relevant BMC interfaces (attack surfaces) and team practices.

## Access information
Meetings are held every other Wednesday at 10:00am PDT (noon CDT, currently 19:00 UTC).

This event has a video call:
* Join: https://meet.google.com/fcr-ogje-etj
* +1 530-500-4187 PIN: 121198#
* View more phone numbers: https://tel.meet/fcr-ogje-etj?pin=1705218207071&hs=7

## Agenda items and notes from previous meetings
The agenda and meeting notes are in [Google Docs](https://docs.google.com/document/d/1b7x9BaxsfcukQDqbvZsU2ehMq4xoJRQvLxxsDUWmAOI).

Meetings are informal.  If you have a topic, add it to the agenda, or simply attend a meeting and introduce your topic there.

## Ideas for Initiatives
The group is interested in the following initiatives.

### Security testing
- Work with the [OpenBMC test working group](https://github.com/openbmc/openbmc/wiki/Test-work-group).
- Develop security requirements to test against
- Scan source code for security vulnerabilities: https://www.sonarqube.org.  (The existing clang-format tool is run during CI from here: https://github.com/openbmc/openbmc-build-scripts/blob/master/scripts/unit-test.py#L510.)
- Network penetration testing
- Host-based penetration testing?
- Fuzzing

### Current development work with security impact
Reviews under https://gerrit.openbmc-project.xyz/:
- [11919](https://gerrit.openbmc-project.xyz/11919) - ipmi password implementation
   - [11918](https://gerrit.openbmc-project.xyz/11918) - user management first layer
- [13364](https://gerrit.openbmc-project.xyz/13364) - certificate management verification support
- [13891](https://gerrit.openbmc-project.xyz/13891) - dropbear SSH remove support for MAC MD5
- [14444](https://gerrit.openbmc-project.xyz/14444) - inband firmware update (blobs over IPMI)
- [15163](https://gerrit.openbmc-project.xyz/15163) - BMCWeb Configuration Guide
- [15621](https://gerrit.openbmc-project.xyz/15621) - Proposed answers to the DWF CNA Registration form
- [15765](https://gerrit.openbmc-project.xyz/15765) - BMCWeb Update Content-Security-Policy

### Working group Action Items
- 11919 - ipmi password implementation: stoltz@: requests it be optional (not compiled in) and path to deprecation
- Action Item(Google): Submit fixes to make ipmi-pass optional.
- Action Item: Look into and apply a static code analysis CI. (Under review)
- Action Item: whitelist extra security in CI (gcc or clang).
- Action Item: Ed volunteers to seek out whether dropbear supports SHA1 and the size difference of using openssh instead of dropbear.
- Action item: Joseph to write bmcweb configuration guide (15163) as a starting point for a security review.

### Follow best practices from upstream projects
- Generate list of upstream projects (including openBMC projects)
- Identify security-relevant interfaces
- Identify security mechanisms and artifacts (user lists, ciphers, keys)
- Locate security configurations (upstream docs, OpenBMC bitbake recipes)
- Document OpenBMC decisions that led to custom security configurations
- Actively monitor for updates (versions, advisories)
- Create report for [OpenBMC releases](https://github.com/openbmc/openbmc/wiki/Release-Planning).

### Model OpenBMC security functions
- Security models (firmware, physical access, trusted host)
- Describe use cases (hobbyist, enterprise, scale out)
- List security features [list]:
   - Linux logins, SSH, PAM, LDAP, ReST APIs, web interfaces, reverse proxy, key pairs and certificates for: SSH, SSL, Firewall
   - Host-facing: IPMI, secure boot, digitally signed firmware, TPMs, hostile hosts
- For each feature:
   - Identify applicable standards
   - Identify security controls (bitbake layer, recipes, repos, /etc files)
   - Model risks: identify assets, threats, vulnerabilities
   - Document decisions

### Creating a Response team
- Fix vulnerabilities before public disclosure
- Write OpenBMC security advisories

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
- Security "fit-it" week ideas:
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
- Identify applicable standards
   - Linux-ish, OWASP, OS

## Why is security important?

This section is to help motivate OpenBMC developers to focus on security topics.  The attacks are out there, and we must prevent them.

- Security researchers are targeting BMCs:
   + http://fish2.com/ipmi/
   + http://i.blackhat.com/us-18/Wed-August-8/us-18-Waisman-Soler-The-Unbearable-Lightness-of-BMC.pdf
   + http://i.blackhat.com/us-18/Wed-August-8/us-18-Waisman-Soler-The-Unbearable-Lightness-of-BMC-wp.pdf
   + https://airbus-seclab.github.io/ilo/ZERONIGHTS2018-Slides-EN-Turning_your_BMC_into_a_revolving_door-perigaud-gazet-czarny.pdf
- A [**supply chain attack**](https://en.wikipedia.org/wiki/Supply_chain_attack) motivates the need for firmware digital signatures.
   + https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/
   + But what if your capacitor was actually a microcontroller? https://www.bloomberg.com/news/features/2018-10-04/the-big-hack-how-china-used-a-tiny-chip-to-infiltrate-america-s-top-companies
- An attack on upstream projects fetched into the OpenBMC project:
   + https://gerrit.openbmc-project.xyz/#/c/16215
- Why we need to fix security problems quickly:
   + https://www.scmagazine.com/linux-vulnerability-could-lead-to-ddos-attacks/article/786713/?utm_source=newsletter&utm_medium=email&utm_campaign=SCUS_Newswire_20180808&email_hash=6a4f091acbf900ed5e5a5085d3bdc9cf&hmSubId=i3iOegqpF241
- Why we care about coding style and code reviews:
   + http://users.csc.calpoly.edu/~jdalbey/SWE/Papers/att_collapse.html
