# Architecture
In Wirehome all devices like lamps, buttons, sensors etc. are called _Components_. Those components are a logical representation of the real device. Each component has a `status`, `settings` and a `configuration`. 

Wirehome.Core itself is not able to execute any smart home related code. This means that this functionality must be added by plugins. Two types which are relevant for components are called `Component Logic` and `Component Adapter`. A _Component Logic_ encapsualtes the business logic of a _Component_ (like turning it on and off). The _Component Adapter_ instead is responsible for accessing the hardware (like a relay at the I2C bus).

The following picture shows the relationship between all parts of a component.

<p align="center">
<img src="https://github.com/chkr1011/Wirehome.Core/blob/master/docs/drawings/ComponentArchitecture.png?raw=true">
</p>

# Status
Every component has a status which is a dictionary with key/value-pairs. The supported types for a value are `string`, `number`, `boolean` and `null`. The keys are defined in a separate document (https://github.com/chkr1011/Wirehome.Core/blob/master/docs/Status.md). A component logic or adapter can define own keys but it is recommended to use the built-in ones in Wirehome.Core.

The status of a lamp may contain the following status items:
```
"power.state": "on",
"brightness.value": 100
```

The status is completely read only and should be changed only by the component logic.

# Settings
The settings of a component are following the same concept as for the status. But the settings are stored in the filesystem and may be changed by the user (via the App).

The settings of a lamp may contain the following settings:
```
"app.caption": "Lamp 1",
"is_enabled": true
```