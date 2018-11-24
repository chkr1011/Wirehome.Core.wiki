# Architecture
In Wirehome all devices like lamps, buttons, sensors etc. are called _Components_. Those components are a logical representation of the real device. Each component has a `status`, `settings` and a `configuration`. 

Wirehome.Core itself is not able to execute any smart home related operation. This means that this functionality must be added by additional packages. Two types which are relevant for components are called `Component Logic` and `Component Adapter`. A _Component Logic_ encapsulates the business logic of a component (like turning it on and off). The component adapter instead is responsible for accessing the real hardware (like a relay at the I2C bus).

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
The settings of a component are following the same concept as for the status. But the settings are stored in the file system and may be changed by the user (via the App).

The settings of a lamp may contain the following settings:
```
"app.caption": "Lamp 1",
"is_enabled": true
```

# Configuration
The configuration is split into two parts. The first part is the JSON configuration which is stored in the file system (`Configuration.json`). This configuration is read by the core and passed to the logic and the adapter. While initializing the additional configuration is generated and stored in memory only. This configuration contains values which are not predictable by the logic. One example for this situation is a state machine where all states are populated by the adapter or logic. The App needs to know which states are available in order to show proper buttons. For a basic power state the states are obvious (on and off) and there is no need to put them to the configuration.

The configuration is a also a dictionary with key/value-pairs but may contain any JSON compatible value (like arrays or dictionaries).

The configuration of a state machine may contain the following configuration:
```
"state_machine.states": ["on", "off", "partially_on", "party_mode", "47"]
```
