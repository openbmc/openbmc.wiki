Archived March 2026. To be deleted.

# Release Content for current development cycle
## Release 2.10
* Yocto refresh to "Hardknott" 3.3
* Deprecated Linux-PAM modules (pam_tally2 and pam_cracklib) removed and replaced by supported modules to maintain compatible equivalent Redfish REST API function. Users may find some minor differences when changing passwords (exactly which new passwords are allowed) and for account lockout behavior (and note the pam_tally2 Linux command will be removed and replaced with its equivalent).

## Release 2.9
* Yocto refresh to "Gatesgarth" 3.2
* Redfish support for 2020.1, 2020.2, and 2020.3 Schemas
* Redfish support for: Dump, Multiple Firmware Image Support

## Release 2.8
* Yocto refresh to "Dunfell" version 3.1
* Redfish support for: full certificate management, complete LDAP management, full sensor support, event service schema, task schema
* Move to Redfish Specification 1.9.0
* Redfish support for 2019.4 Schemas
* GUI enhancements: LDAP, certificate management 
* Network: ipv6 Support

#### [Release 2.7 content issues](https://github.com/openbmc/openbmc/labels/Release2.7)

#### [Pre 2.7 release content spreadsheet (deprecated)](https://docs.google.com/spreadsheets/d/1lts-YX8J_AnS2dKfhW649OQHijz-JRiJWHTDpKY62Hk/edit?usp=sharing)