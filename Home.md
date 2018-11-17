# kPortals
### A pre-calculated Portal visibility system for Unity.

![alt text](https://github.com/Kink3d/kPortals/blob/master/Source/Images/HowItWorks00.png?raw=true)
*An example of Manual Volume mode visibility.*

kPortals is a pre-calculated Portal visibility system. It offers Manual, Automatic and Hybrid volume modes, where Manual mode gives the user ability to generate very aggressive culling, Automatic requires zero user setup but provides more conservative culling, and Hybrid provides a mixed solution. Bake time can be offset against visibility accuracy using parameters on the component.

## Features
- Multiple Volume generation modes.
- Define Occluders by manual placement and/or static flags. 
- Define Occludees by static flags.
- PortalAgents allow multiple positions for calculating runtime visibility.
- Multiple debug views and statistics for bake data.

## Contents
- [Development Status](https://github.com/Kink3d/SimpleCulling/wiki/Development-Status)
- [Bake Method](https://github.com/Kink3d/SimpleCulling/wiki/Bake-Method)
- [Runtime Method](https://github.com/Kink3d/SimpleCulling/wiki/Runtime-Method)
- [Performance Metrics](https://github.com/Kink3d/SimpleCulling/wiki/Performance-Metrics)