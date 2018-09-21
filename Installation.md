# Installation
Wirehome.Core supports running in Windows or Linux (Raspberry Pi etc.). In both cases .NET Core 2.1+ must be installed on the machine. Also the ASP.NET extension must be installed.

# Linux
The binaries of Wirehome.Core should be written to `/opt/wirehome`. The configuration files etc. are stored in `/etc/wirehome`. Wirehome.Core will create the data directory automatically.

# Windows
The configuration files are stored in `%APPDATA%\Wirehome`. Wirehome.Core will create the data directory automatically.

# WebApp
The WebApp of Wirehome (Wirehome.App) is not bundled in the binaries. It is required to copy all files from `Wirehome.App.Old` to the directory `WebApp` in the bin directory.

# ManagementApp
At the moment no configuration UI is available for Wirehome.Core. It will be released in a near future after all configuration files are complete and stable in terms of schema etc. Until this is done all configuration files must be edited manually (via SMB-Share etc.)