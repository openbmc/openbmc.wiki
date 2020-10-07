# Configuration guide

Purpose: This lists BMC configuration items, provides guidance, and shows how to configure each item.  Items that are configured at build time are marked with **[Build]**.  Items that are configured by a BMC administrator are marked with **[Admin]**.

This relates directly to https://github.com/openbmc/docs/blob/master/architecture/user-management.md#deployment---out-of-factory and to what the BMC admin does with a newly-deployed system.  The reader is assumed to be familiar with concepts and terminology in https://github.com/openbmc/docs/blob/master/architecture/user-management.md, and specifically, privilege roles and group roles.

## Configuration items

### [Build] Predefined accounts.
This specifies which accounts are pre-created (if any) such as root and admin.  This also includes account properties including role (aka privilege role), initial password, and access privileges (aka group roles).
Currently: The root account is created.
See also "sudo access".

See Yocto extrausers to create built-in users [6].  This creates new built-in users, set their initial password, privilege role, and group roles.  However, if the users have "ipmi" access, additional work is needed to set IPMI's copy of the password.
[6]: https://github.com/openbmc/openbmc/blob/master/meta-phosphor/conf/distro/include/phosphor-defaults.inc 
[3]: https://github.com/openbmc/pam-ipmi/

The phosphor-user-manager ENABLE_ROOT_USER_MGMT configuration option controls if the root account participates in OpenBMC user management per https://github.com/openbmc/phosphor-user-manager/blob/master/configure.ac.

### [Build] Sudo access.
This specifies if the sudo command is present, and what accounts have access to it.
Currently: The sudo command is not installed.

### [Build] Role-to-default-group-roles mapping.
This specifies which interfaces a newly-created local account is allowed to access (aka group roles).
Contrast with the Redfish role-to-privilege mapping.
Currently: New users get all access privileges.  However, see https://github.com/openbmc/openbmc/issues/3643.

### [Build] Network IPMI service.
This specifies if the network IPMI service is present in the image, and if so, if it is enabled by default.
Currently: The phosphor-ipmi-net recipe is built into the image, along with supporting pieces such as pam-ipmi and the presence of the "ipmi" group in phosphor-user-manager.  It is enabled by default.
Control if the network IPMI service is enabled by default by adding a bbappend to the [phosphor-ipmi-net recipe]() with content like: `SYSTEMD_AUTO_ENABLE_${PN} = "disable"`.  Obviously, this applies only when network IPMI is included in the image.

### [Build] SSH service.
This specifies if the SSH service is built into the image, and if so, if it is enabled by default.
Currently: SSH is built into the image, along with supporting pieces such as for Linux-PAM and the presence of the "ssh" group in phosphor-user-manager.  It is enabled by default.

### [Build][Admin] BMCWeb.
See https://github.com/openbmc/bmcweb/blob/master/README.md#configuration 

An administrator can configure the BMC by using REST APIs as follows:
- /redfish/v1/AccountService properties:
    - Oem.OpenBMC.AuthMethods
    - LDAP
    - AccountLockoutDuration
    - AccountLockoutThreshold
- redfish/v1/SessionService properties:
    - SessionTimeout

### [Build] Image signature.
This specifies the keys used to create and validate the digital signature over the BMC firmware image.
See https://github.com/openbmc/openbmc/blob/master/meta-phosphor/classes/image_types_phosphor.bbclass.

