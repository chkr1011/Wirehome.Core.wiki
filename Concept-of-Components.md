In Wirehome all devices like lamps, buttons, sensors etc. are called _Components_. Those components are a logical representation of the real device. Each component has a `status`, `settings` and a `configuration`. 

Wirehome.Core itself is not able to execute any smart home related code. This means that this functionality must be added by plugins. Two types which are relevant for components are called `Component Logic` and `Component Adapter`. A _Component Logic_ encapsualtes the business logic of a _Component_ (like turning it on and off). The _Component Adapter_ instead is responsible for accessing the hardware (like a relay at the I2C bus).

The following picture shows the relationship between all parts of a _Component_.

<p align="center">
<img src="https://github.com/chkr1011/Wirehome.Core/blob/master/docs/drawings/ComponentArchitecture.png?raw=true">
</p>
