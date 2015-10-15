## Definition

A signature of **Component** types that a **Processor** requires to process an **Entity**.


Example:

MovementProcessor:

Processes all entities that have at least a transform component and a velocity component each update tick.

Aspect = TransformComponent + VelocityComponent


