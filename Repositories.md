Wirehome.Core is not capable of interacting with any smart home device. This part of the system is separated into _Entities_. These are stored in the official repository _Wirehome.Repositories_. It is possible to browse all of them in GitHub (while the ManagementApp is available). 

Entities can be downloaded using the `/api/v1/repositories/{type}/download` API (see API wiki). All required files of an Entity will be downloaded automatically to the local installation. After that each service, adapter etc. can be used in configuration files.
