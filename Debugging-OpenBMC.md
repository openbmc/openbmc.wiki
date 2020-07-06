OpenBMC has a variety of interfaces and debug tools available. Some are industry tools and others are home grown. This wiki page is here to provide an overview of these tools and provide people pointers on where to look further.

# Accessing OpenBMC

## ssh
Most OpenBMC systems have ssh enabled: `ssh root@<bmc ip>`
The default password is `0penBmc` (note the 0 is a zero)

## Redfish
Redfish API's are also available. See this [doc](https://github.com/openbmc/docs/blob/master/REDFISH-cheatsheet.md) for more information.

## Web Interface
Most OpenBMC systems have a web interface available: `https://<bmc ip>`

# Updating OpenBMC

There are a variety of ways to update an OpenBMC system. Some systems may only support a subset. Here are the advanced user options which we wont go into much detail up here:
- Physically remove BMC flash chip and dediprog it
- Use uboot to network copy in an image and write it or to setup a netboot
- Use bmc command line tools like pflash or dd

Here are the recommended ways to update your BMC flash image:
- Utilize the web ui: `https://<bmc ip>` and then Configuration->Firmware
- Utilize Redfish API via curl commands (See Redfish section above and link to doc). Look for "Firmware Update" section

# Debugging

Here are some common steps when debugging issues on OpenBMC

- `dreport -d /tmp/ -v`: Generate a debug tar with relevant debug information
- `systemctl list-units --failed`: Look for any failed services files
- `systemctl status <failed unit>`: Look at details of failed units (if any)
- `obmcutil listlogs`: Look for any log entries
- `obmcutil showlog <entry>`: Look at details of entries from listlogs
- `journalctl`: Look through journal for fails
    - `journalctl | grep state-manager`: Look for key power on/off events to get a rough time frame for failures to then zero in on the larger journal for the issue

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

### OpenBMC State Control

- BMC Ready:
The BMC has started all services and is ready for system power on commands when `obmcutil state` shows the following for the BMC state:
```
CurrentBMCState     : xyz.openbmc_project.State.BMC.BMCState.Ready
```

- Chassis Power On:
Turn power on to the chassis and verify it is on (via obmcutil state):
```
obmcutil chassison
...
CurrentPowerState   : xyz.openbmc_project.State.Chassis.PowerState.On
```

- Host Start:
Start the host and verify it is running (via obmcutil state)
```
obmcutil poweron
...
CurrentHostState    : xyz.openbmc_project.State.Host.HostState.Running
```
Note that a `obmcutil poweron` will power on the chassis and start the host. The `obmcutil chassison` is really just a debug command for situations where the user only wants chassis power on.

- Other Host Progress Data:
`obmcutil state` also provides some more detailed boot progress. They can be found in the following:
    - BootProgress        : xyz.openbmc_project.State.Boot.Progress.ProgressStages.Unspecified
    - OperatingSystemState: xyz.openbmc_project.State.OperatingSystem.Status.OSStatus.Inactive

[BootProgress](https://github.com/openbmc/phosphor-dbus-interfaces/blob/master/xyz/openbmc_project/State/Boot/Progress.interface.yaml) and [OperatingSystemState](https://github.com/openbmc/phosphor-dbus-interfaces/blob/master/xyz/openbmc_project/State/OperatingSystem/Status.interface.yaml) provide more details on what information is provided in these as the system boots.

- Rebooting the BMC:
`reboot`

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