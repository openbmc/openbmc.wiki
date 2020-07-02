OpenBMC has a variety of interfaces and debug tools available. Some are industry tools and others are home grown. This wiki page is here to provide an overview of these tools and provide people pointers on where to look further.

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

## systemctl

## busctl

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