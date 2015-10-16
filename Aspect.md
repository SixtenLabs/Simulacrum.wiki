## Definition

A signature of **Component** types that a **Processor** requires to process an **Entity**.

Example:

MovementProcessor:

Processes all entities that have at least a transform component and a velocity component each update tick.

Aspect = TransformComponent + VelocityComponent

## Requirements

* Must be able to get a list of entities that are relevant for a processor.


## Design

* Aspect
  * Underlying datastructure is a BitArray

* Component
  * AspectMask
    * Unique ID
    * integer
    * Assigned when component is registered with a simulator.
    * Never serialized. Only lives during runtime.
* Processor
  * Aspect
    * Created when Processor is registered with the simulation.
    * Never serialized. Only lives during runtime.
    * Created after all components are registered.
    * Processor uses the **Aspect** to request a list of EntityHandles from the Simulator to process each game tick.
 


