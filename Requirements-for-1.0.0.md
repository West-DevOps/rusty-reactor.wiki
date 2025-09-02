> Still WIP

# Functional Requirements

## Must have

* Model nuclear decay over multiple fuel elements assembled into a `Core`
* Heat generated must be transferred into the coolant using surface area and temperature calculations 
* That coolant undergoes phase changes in the loop and this is calculated in code
* Command / Response CLI for human -> sim interaction
  * SCRAM Command
  * `Getters` for viewing current state of reactor
  * `Setters` for moving rods, opening valves, changing pump flow rates etc.
* Detection of failure conditions (fuel has melted, containment overpressure etc.) and `panic!()` the program

## Should have

* Safeguards in the code to prevent running reactor in dangerous ways


## Nice to have

* none yet!


# Non-Functional Requirements

## Must have

* Complete CI/CD Test/Build/SemVer/Release pipeline (in `GHA`)
* Logging implementation
* Target performance of at least 100 core loops/sec on decent hardware
* at least 60% Test Coverage

## Should have

* over 80% Test Coverage
* Target performance of at least 1000 core loops/sec on decent hardware

## Nice to have

* over 95% Test Coverage
* Target performance greater than 1000 core loops/sec on decent hardware
