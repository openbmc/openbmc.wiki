OpenBMC has a variety of interfaces and debug tools available. Some are industry tools and others are home grown. This wiki page is here to provide an overview of these tools and provide people pointers on where to look further.

# Accessing OpenBMC

## ssh
Most OpenBMC systems have ssh enabled: `ssh root@<bmc ip>`
The default password is `0penBmc` (note the 0 is a zero)

## Redfish
Redfish API's are also available. See this [doc](https://github.com/openbmc/docs/blob/master/REDFISH-cheatsheet.md) for more information.

## Web Interface
Most OpenBMC systems have a web interface available: `https://<bmc ip>`

# Tools

## obmcutil

obmcutil is located in the phosphor-state-manager [repo](https://github.com/openbmc/phosphor-state-manager/blob/master/obmcutil).
It provides basic functionality such as:
- `obmcutil state`: Query the state of the system
- `obmcutil poweron` : Power on the system
- `obmcutil poweroff`: Power off the system
- `obmcutil recoveryoff`: Turn off all automated BMC recovery (like auto reboot on boot failures)
- `obmcutil listlogs`: List all OpenBMC event logs
- `obmcutil showlog <log>`: Show log details (input comes from listlogs)
- `obmcutil deletelogs`: Delete all event logs
- `obmcutil --help` : List all supported commands

## journalctl

BMC software uses the systemd-journald for logging debug data. [journalctl](https://www.freedesktop.org/software/systemd/man/journalctl.html) is used to access this data. There are a variety of parameters this tool can take, here are a few of the most useful for OpenBMC:

- `journalctl`: Dump all logs to the console in oldest to newest order
- `journalctl -o json-pretty MESSAGE="<specific message>"`: Dump all meta data associated with a specific message
- `journalctl -t phosphor-host-state-manager -t phosphor-chassis-state-manager -t phosphor-bmc-state-manager`: Provide only the state manager log data

By default, most OpenBMC systems only enable Info and higher journal entries. If you would like to enable the debug as well, run the following:
```
sed -i 's/info/debug/' /lib/systemd/journald.conf.d/journald-maxlevel-policy.conf
systemctl restart systemd-journald.service
```

## systemctl

OpenBMC uses [systemd](https://www.freedesktop.org/wiki/Software/systemd/) to manage it's applications. `systemctl` is the command line interface into systemd. It provides the ability to check the status of the different applications and the ability to restart them when needed.
- `systemctl list-units --failed`: List all failed OpenBMC applications
- `systemctl status <unit>`: Input a unit (i.e. one from above failed command) to get status and relevant journal entries for failed service
- `systemctl restart <unit>`: Restart an application
- `systemctl stop <unit>`: Stop an application
- `systemctl daemon-reload`: Restart systemd to pick up any changes you've made locally to systemd files

## busctl

OpenBMC uses [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) for all IPC. [`busctl`](https://www.freedesktop.org/software/systemd/man/busctl.html) is a command line tool for interacting with D-Bus.
- `busctl tree xyz.openbmc_project.Settings`: List all BMC settings
- `busctl introspect xyz.openbmc_project.Settings /xyz/openbmc_project/control/host0/auto_reboot` Dump information associated with auto_reboot setting
- `busctl get-property xyz.openbmc_project.Settings /xyz/openbmc_project/control/host0/auto_reboot xyz.openbmc_project.Control.Boot.RebootPolicy AutoReboot`: Read the AutoReboot setting  

## dbus-monitor

## redfishtool

## ipmitool

## dreport

## gpio

## i2c

## vpd


# Patching

## Using an SDK

## Using devtool modify

## Applying a Patch Using Overlay Filesystem


# Miscellaneous

## Programming MAC Addresses

## Enabling Application Debug
- Generic mechanism vs. special applications (i.e. pldm and debug file)