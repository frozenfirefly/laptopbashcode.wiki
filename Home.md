
https://wiki.archlinux.org/index.php/Fan_speed_control#Dell_laptops
Dell laptops
i8kutils is a daemon to configure fan speed according to CPU temperatures on some Dell Inspiron and Latitude laptops. It uses the /proc/i8k interface provided by the dell_smm_hwmon driver (formerly i8k). Results will vary depending on the exact model of laptop.

Installation
i8kutilsAUR is the main package to control fan speed. Additionally, you might want to install these:

tcl - must be installed in order to run i8kmon as a background service (using the --daemon option).
tk - must be installed together with tcl to run as X11 desktop applet.
Configuration
By default, i8kmon only monitors the CPU temperature and fan speed passively. To enable its fan speed control, either run it with the --auto option or enable the option permanently in /etc/i8kutils/i8kmon.conf:

set config(auto)       1
The temperature points at which the fan changes speed can be adjusted in the same configuration file. Only three fans speeds are supported (high, low, and off). Look for a section similar to the following:

set config(0)  {{0 0}  -1  55  -1  55}
set config(1)  {{1 1}  45  75  45  75}
set config(2)  {{2 2}  65 128  65 128}
This example starts the fan at low speed when the CPU temperature reaches 55 °C, switching to high speed at 75 °C. The fan will switch back to low speed once the temperature drops to 65 °C, and turns off completely at 45 °C.