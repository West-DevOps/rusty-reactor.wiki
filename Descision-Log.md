# Decide on a reactor type to model

There are many reactor types in operation around the world and in order to not re-write a load of code it's probably best to settle on a reactor type before going all in on the implementation!

## Shortlist 

* Pressurised Water (PWR)
  * Most deployed reactor type today 
  * United States, France, Russia, China, South Korea are some of the main operators of this type
* Boiling Water (BWR)
  * 2nd most deployed reactor type today (22%)
  * Fukishima was of a BWR type

### Also Considered (not shortlisted)

* Graphite Moderated Water Cooled (RBMK)
  * 7 operational units left in the world
* CO2 cooled (GCR / MAGNOX / AGR)
  * No `MAGNOX` reactors left
  * Few advanced gas reactors left (Heysham and 2 other locations)
* Heavy water (HWR / CANDU) 
  * Again very low on the deployment scale (26 CANDUs left in operation)

Fast neutron `breeders` were intentionally omitted as their primary design goal is not normally the production of electricity. 

## PWR design notes

* Coolant (water) is held under pressure by use of a `pressuiser` vessel in the primary loop which maintains a steam bubble above the loop. 
* The coolant stays in liquid state for the entirety of the primary loop.  
* The `steam generator` is where primary and secondary loops meet, heat is exchanged and secondary is allowed to turn into steam / drive turbine and condense back to liquid state 

![PWR Overview](https://upload.wikimedia.org/wikipedia/commons/a/a0/PressurizedWaterReactor.gif)

## BWR design notes

* Water changes state inside the primary containment vessel
* No secondary loop, only condensation 

![BWR Overview](https://nuclear-energy.net/media/funcionamiento_central_nuclear/BoilingWaterReactor.gif)

## Rationale

* `BWR` design is simpler than the `PWR` (in terms of basic number of things to model)
* `BWR` is also a design type that has suffered significant real-world incident which has been well understood and could be interesting to attempt to model.


## Decision 

Pressurised water reactor (PWR).
