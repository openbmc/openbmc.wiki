# Configuration guide

Purpose: This lists BMC configuration items, provides guidance, and shows how to configure each item.
There are two sections:
1. The Build Configuration section lists items that are configured at build time.
2. The Admin Configuration section lists items that are configured by a BMC administrator.

This relates directly to https://github.com/openbmc/docs/blob/master/architecture/user-management.md#deployment---out-of-factory and to what the BMC admin does with a newly-deployed system.  The reader is assumed to be familiar with concepts and terminology in https://github.com/openbmc/docs/blob/master/architecture/user-management.md, and specifically, privilege roles and group roles.

## Build Configuration

### Predefined accounts.
This specifies which accounts are pre-created (if any) such as root and admin.  This also includes account properties including role (aka privilege role), initial password, and access privileges (aka group roles).
Currently: The root account is created.
See also "sudo access".

See Yocto extrausers to create built-in users [6].  This creates new built-in users, set their initial password, privilege role, and group roles.  However, if the users have "ipmi" access, additional work is needed to set IPMI's copy of the password.
[6]: https://github.com/openbmc/openbmc/blob/master/meta-phosphor/conf/distro/include/phosphor-defaults.inc 
[3]: https://github.com/openbmc/pam-ipmi/

Understand and handle the initial IPMI passwords.  [Initial IPMI passwords]: https://lists.ozlabs.org/pipermail/openbmc/2020-April/021246.html

The phosphor-user-manager ENABLE_ROOT_USER_MGMT configuration option controls if the root account participates in OpenBMC user management per https://github.com/openbmc/phosphor-user-manager/blob/master/configure.ac.

### Sudo access.
This specifies if the sudo command is present, and what accounts have access to it.
Currently: The sudo command is not installed.

### Role-to-default-group-roles mapping.
This specifies which interfaces a newly-created local account is allowed to access (aka group roles).
Contrast with the Redfish role-to-privilege mapping.
Currently: New users get all access privileges.  However, see https://github.com/openbmc/openbmc/issues/3643.

### Which interfaces are present, and which are enabled by default.
Includes: Redfish, network IPMI, host IPMI, BMC serial console, SSH, etc.
See https://github.com/openbmc/docs/blob/master/architecture/interface-overview.md

### Network IPMI service.
This specifies if the network IPMI service is present in the image, and if so, if it is enabled by default.
Currently: The phosphor-ipmi-net recipe is built into the image, along with supporting pieces such as pam-ipmi and the presence of the "ipmi" group in phosphor-user-manager.  It is enabled by default.
Control if the network IPMI service is enabled by default by adding a bbappend to the [phosphor-ipmi-net recipe]() with content like: `SYSTEMD_AUTO_ENABLE_${PN} = "disable"`.  Obviously, this applies only when network IPMI is included in the image.

### SSH service.
This specifies if the SSH service is built into the image, and if so, if it is enabled by default.
Currently: SSH is built into the image, along with supporting pieces such as for Linux-PAM and the presence of the "ssh" group in phosphor-user-manager.  It is enabled by default.

### BMCWeb.
See https://github.com/openbmc/bmcweb/blob/master/README.md#configuration 

If wanted, pre-load a mTLS certificate.

### Web application.
Customize the web application: https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/29079

### Image signature.
This specifies the keys used to create and validate the digital signature over the BMC firmware image.
See https://github.com/openbmc/openbmc/blob/master/meta-phosphor/classes/image_types_phosphor.bbclass.
TODO: Advice on how to generate and handle private keys.

## Admin Configuration
This shows topics for a BMC administrator to perform.
The BMC defaults to DHCP and can be discovered via Avahi mDNS.

Genesis boot. Give guidance to the BMC administrator for the following:
    + How to access the BMC (which interfaces are available).
    + Logging in and setting a password.
    + Configure IP.
    + Add users or configure LDAP.
    + Replace BMCWeb HTTPS site certificate.
    + Disable unneeded interfaces

### Secure the default admin account
Change the admin password.

### BMC user interfaces
Understand which interfaces te BMC offers {Redfish, network IPMI, host IPMI, BMC serial console, SSH, etc.} and how the admin can enable and disable them, and how they can authorize specific users to each interface.


### BMCWeb
An administrator can configure the BMC by using REST APIs as follows:
- /redfish/v1/AccountService properties:
    - Oem.OpenBMC.AuthMethods
    - LDAP
    - AccountLockoutDuration
    - AccountLockoutThreshold
- redfish/v1/SessionService properties:
    - SessionTimeout

### Network setup
See https://github.com/openbmc/phosphor-dbus-interfaces/blob/master/xyz/openbmc_project/Network/README.md

### Site-identity certificate
Replace the self-signed HTTPS site identity certificate with one signed by a certificate authority (CA).
Is this URI /xyz/openbmc_project/certs/server/https?
https://github.com/openbmc/phosphor-dbus-interfaces/tree/master/xyz/openbmc_project/Certs

### Additional tasks
 - Ongoing operations:
    + Viewing Audit and log files.
    + Firmware update.
    + Ensure debug is turned off.
    + Understand privacy issues.
 - Decommissioning
    + Removing accounts.
    + Removing secrets.  Sanitize or destroy media.