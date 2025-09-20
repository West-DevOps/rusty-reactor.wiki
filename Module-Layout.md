Final cut of modules for `1.0.0` are as follows

## project root level

* `main.rs` - Main module for program
* `constants.rs` - Public `consts` for material properties, boiling points etc.
* `units.rs` - Custom types for `SI` units and derived units.

## reactor module

In the `mod.rs` you will find the `Reactor` struct and implementation, this is the public interface of the module. 

### core.rs

Represents the heat generating core of a reactor.  

### coolant.rs

Houses the coolant loops and the  `HeatExchanger` struct which model the heat transfer between the core and the secondary loop. 

## control module 

This module will have the top-level `ControlRoom` struct which will deal with all non-reactor code.  CLI, SCADA etc. 

