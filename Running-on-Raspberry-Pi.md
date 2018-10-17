Wirehome.Core is able to run on a Raspberry Pi. At least a Raspberry Pi 2 Model B+ is required. A Pi 3 Model B+ is recommended.

The following 3rd-Party applications are required:
1. .NET Core 2.1 (including ASP.NET 2.1 workload)
2. screen
3. MariaDB

## Autostart on Raspberry Pi (Raspbian)
To ensure that Wirehome.Core will start after the device has rebooted the following line must be added to the file `/etc/rc.local`.

> sudo sh /opt/wirehome/rund.sh

The script will start a new `screen` session with ID `main` and starts Wirehome.Core inside the `screen` session. It is possible to attach to the exising session via SSH (`sudo screen -R`).