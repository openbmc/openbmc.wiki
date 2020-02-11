# Changelog
Update and farewell 2020-02-10.  I am deleting this wiki; see reasons below.  For me personally, I am getting what 
I need from the security working group wiki https://github.com/openbmc/openbmc/wiki/Security-working-group (Joseph)

This experimental changelog was started part way through OpenBMC 2.7 development.  However, it was perhaps misguided.  We'll continue through the 2.7 release, then discontinue use.  The preferred practice is to create content in github issues and label them appropriately (such as https://github.com/openbmc/openbmc/labels/Release2.7).  Let's try that exercise for the 2.7 release.

This shows noteworthy changes that were merged into the project for each [OpenBMC release](https://github.com/openbmc/openbmc/wiki/Releases).  For example, new functions and end-user impacts (differences someone using the external interfaces of an OpenBMC-based system would notice).  This is not intended to be a complete list.

Intended use cases:
 - Testers to help ensure test coverage, show test case location, and test results.
 - Release managers to gauge progress toward goals.
 - Security folks to give extra focus to security changes.
 - Technical writers to quickly identify changes.
 - Creating [release notes](https://github.com/openbmc/docs/blob/master/release/release-notes.md).

You can help by adding or correcting facts and moving items from the [Work-in-progress wiki](https://github.com/openbmc/openbmc/wiki/Work-in-progress).

Other ways to get changes:
 - scrape issues: https://github.com/openbmc/openbmc/issues
 - scrape gerrit reviews: https://gerrit.openbmc-project.xyz/#/q/is:closed
 - scrape emails: https://lists.ozlabs.org/pipermail/openbmc/

## 2.7 changes (2/2019 to 7/2019)

Changed the default web server to BMCWeb: https://github.com/openbmc/bmcweb/
This affects REST API authentication.  See https://github.com/openbmc/docs/blob/master/REST-cheatsheet.md.
(The previous scheme is described here: https://github.com/openbmc/docs/blob/a493305a34257aadd30a261d42996563ba9669aa/REST-cheatsheet.md.)

Added new Redfish schema (various).
Added tests for Redfish security - https://gerrit.openbmc-project.xyz/c/openbmc/openbmc-test-automation/+/17859

Updated which ciphers the https server BMCWeb accepts - https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/18083

Implemented KVM websocket proxy in BMCWeb - https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/16976

Testing notes: https://github.com/openbmc/openbmc-test-automation/issues/1534

**User management** [#security]
Ties together Redfish and IPMI user accounts.
https://github.com/openbmc/openbmc-test-automation/issues/1718
https://github.com/openbmc/openbmc-test-automation/issues/1523

**Certificate management** [#security]
APIs to handle http server and LDAP client certificates.
https://github.com/openbmc/openbmc-test-automation/issues/1715

**Virtual Media**
https://gerrit.openbmc-project.xyz/q/topic:%22virtual-media%22
WebUI: https://gerrit.openbmc-project.xyz/c/openbmc/phosphor-webui/+/19439
Websocket handler: https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/17561/16
And https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/16747

**Redfish BMC Date Time**

Redfish BMC date time: Development link: https://github.com/ibm-openbmc/dev/issues/257 
Test result: https://github.com/openbmc/openbmc-test-automation/issues/1759

**removed python from the firmware image**
https://gerrit.openbmc-project.xyz/q/rmpython
 Test Result: Verified python is not available using which python used build 2.7.0-dev-860-g13aa51428

**Removed incorrect function: IPMI MC Reset Warm**

**Redfish LDAP Create Config & Authentication**
Test Result: Able to create Secured LDAP config and login as well -updated at https://github.com/openbmc/openbmc/issues/3578
