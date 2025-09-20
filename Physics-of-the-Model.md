I'll say it now, I'm not a physicist, I don't know how to accurately model the thermodynamics, material state changes, energy transfer etc. etc. of a boiling kettle let alone a nuclear reactor! 

But... I do want to try! 

This is the list of all the major `physics` fields I want to dive into, learn and try to model in `Rust`: 

* `thermodynamics` - Heat, Work and Temperature and energy transfer to an outside system.
  * Understanding this at a fundamental level I think will help me model the reactor better. 
* `state changes` - Things (the coolant) boil, it's volume changes it's energy changes I would like to model this as well. 
  * In an _ideal_ reactor design, your coolant doesn't boil (or is already a gas) and state changes usually are unexpected or minimal.
* `void coefficient` - This is _deep_ nuclear physics, probably beyond my (or my computers!) ability to accurately model!  
* `nuclear decay` - Currently we just use `rand` and the current rod position (essentially the rod position is the probability of a decay event)
  * Would be nice to physically model the reactor and use real, mathematical calculations to determine decay events not only in the core but _where_ in the core the decay events will happen.  e.g. in the old `RBMK` design as most rods came in from the top, so the _bottom_ of the reactor was usually more reactive and generated more heat than the top of it.  This would need all physical measurements, distances between materials, actual scale of the `Core` structure to be modeled.  This is probably moving far too close to an actual `simulation` rather than a learning project. 


# `0.4.0` 


