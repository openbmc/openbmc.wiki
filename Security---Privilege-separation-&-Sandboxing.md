## Common

#### Users & groups

#### Files

### [phosphor-ipmi-host](https://github.com/openbmc/phosphor-host-ipmid)

#### Users & groups
Use **DynamicUser** feature. Run as **ipmi** group to access shared files with [phosphor-ipmi-net](https://github.com/openbmc/openbmc/wiki/Security---Privilege-separation-%26-Sandboxing/_edit#phosphor-ipmi-net).

#### Files
| Path     |  Mode | User  | Group |
| -------- | ----- | ----- | ----- |
| /var/lib/ipmi/ipmi_user.json | 0660 | *dynamic* | ipmi |
| /var/lib/ipmi/channel_access_nv.json | 0660 | *dynamic* | ipmi |
| /run/ipmi/channel_access_volatile.json | 0660 | *dynamic* | ipmi |

### [phosphor-ipmi-net](https://github.com/openbmc/phosphor-net-ipmid)
This daemon requires privileged counterpart to access PAM to authenticate & change passwords. It use **dropbear** PAM config.

#### Users & groups
Use **DynamicUser** feature. Run as **ipmi** group to access shared files with [phosphor-ipmi-net](https://github.com/openbmc/openbmc/wiki/Security---Privilege-separation-%26-Sandboxing/_edit#phosphor-ipmi-host).

#### Files
| Path     |  Mode | User  | Group |
| -------- | ----- | ----- | ----- |
| /var/lib/ipmi/ipmi_user.json | 0660 | *dynamic* | ipmi |
| /var/lib/ipmi/channel_access_nv.json | 0660 | *dynamic* | ipmi |
| /run/ipmi/channel_access_volatile.json | 0660 | *dynamic* | ipmi |

### [phosphor-certificate-manager](https://github.com/openbmc/phosphor-certificate-manager)

#### Users & groups
User and group varies depending on actual unit configuration:
| Endpoint / Unit | User | Group | Notes |
| -------- | ---- | ----- | ---- |
| ldap / bmcweb.service | bmcweb | bmcweb |
| https / bmcweb.service | bmcweb | bmcweb | 
| ldap / | root | root | *TODO* |

#### Files
| Path     |  Mode | User  | Group | Notes |
| -------- | ----- | ----- | ----- | ----- |
| /etc/ssl/certs | 0775 | root | bmcweb | *Group should be changed to a common group that needs to manage certificates* |
| /etc/ssl/certs/authority | 0700 | bmcweb | bmcweb |
| /etc/ssl/certs/https | 0700 | bmcweb | bmcweb |

### [bmcweb](https://github.com/openbmc/bmcweb)
This daemon requires privileged counterpart to access PAM to authenticate & change passwords. It use **webserver** PAM config.

#### Users & groups
Run as **bmcweb** user and **bmcweb** group.

#### Files
| Path     |  Mode | User  | Group |
| -------- | ----- | ----- | ----- |
| /etc/ssl/certs/authority | 0700 | bmcweb | bmcweb |
| /etc/ssl/certs/https | 0700 | bmcweb | bmcweb |
