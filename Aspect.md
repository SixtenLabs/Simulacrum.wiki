## Definition

A signature of **Component** types that a **Processor** requires to process an **Entity**.


Example:

MovementProcessor:

Processes all entities that have at least a transform component and a velocity component each update tick.

Aspect = TransformComponent + VelocityComponent

## Requirements

* Components will be assigned a unique id that will be used to identify it in an Aspect.
* The aspect of an entity is generated from the unique ids of the components that belong to it.
* Processors will have an aspect property so it can retrieve all components for entities that have a matching aspect.


## Design

* Component
  * AspectMask
    * Unique ID
    * integer
    * Assigned when component is registered with a simulator.
    * Never serialized. Only lives during runtime.
* Processor
  * Aspect
 


