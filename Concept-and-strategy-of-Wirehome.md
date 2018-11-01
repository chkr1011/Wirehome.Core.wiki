# Summary
Wirehome is a Open Source Home Automation system written in C# targeting .NET Core 2.1+. It runs on Windows, Linux and macOS. 

# Terminology
Wirehome consists of several concepts which are described in the following table.

| Name | Description |
|------|-------------|
| Wirehome | The name of the whole project. |
| Wirehome.Core | The service which runs on e.g. a Raspberry Pi. |
| Wirehome.Repository | The public repository at GitHub which hosts all plugins for Wirehome.Core. |
| Wirehome.Plugin | An entity from the Wirehome.Repository which can be a service, tool etc. |
| Wirehome.Cloud | The cloud backend of Wirehome.Core which is hosted in Microsoft Azure. |
| Wirehome.App | The HTML based App which can be used to interact with Wirehome.Core. |
| Wirehome.Configurator | The HTML based App which allows configuring Wirehome.Core including debugging features, logs etc. (not yet started). |
| Wirehome.Service | A service plugin which will be started once after the core is started. |
| Wirehome.Tool | A tool plugin which can be executed and returns a result. |
| Wirehome.Component | A component is a logical representation of a lamp, button etc. |
| Wirehome.ComponentLogic | A component logic plugin which encapsulates the logic of a e.g. lamp. |
| Wirehome.ComponentAdapter | A component adapter plugin which connects a component logic with a physical device. |
| Wirehome.Device | A physical device which may host one ore more components. |

# Principles
## Flexibility
The main idea behind Wirehome is to build a core service in C# which can be extended via Plugins in order to implement Home Automation features. Without these Plugins the core is a passive service which is not able to perform any Home Automation feature. Adding new plugins will not require changing the C# code of the core.

All plugins have a version number (e.g. 1.0.0) which allows having beta versions for testing or falling back to an old version if a newer one doesn't work well.

## Stability
In order to keep the system stable the main goal is to provide "as much features as possible". It means that a broken plugin feature due to a typo should break the whole core. To achieve this Python is used as the programming language for plugins. Reasons for choosing Python over other languages are.
1. Python supports OOP.
2. With IronPython a powerful host is available for .NET.
3. Python code gets compiled into IL which increases performance a lot in comparison to interpreting.
4. Even if a typo is made in a variable name the code will only crash when hitting the affected line. That means in comparison to a C# plugin a Python plugin can be compiled and used even a certain feature has a syntax issue. This ensures that turning a lamp off even works if setting the brightness has syntax errors.
5. Python scripts can access plugins from the PIP from the local system. So you can use all the "batteries" available in Python.

