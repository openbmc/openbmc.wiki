The security working group helps move toward security ideals.
Recent topics are:
* Implement best practices from upstream projects, nginx [controls](https://docs.nginx.com/nginx/admin-guide/security-controls) and [advisories](http://nginx.org/en/security_advisories.html) for example.
* Implement [static code analysis](https://en.wikipedia.org/wiki/Static_program_analysis).
* Creating a security response team to privately address vulnerabilities (in progress).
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
