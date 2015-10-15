## Definition

A signature of **Component** types that a **Processor** requires to process an **Entity**.


Example:

MovementProcessor:

Updates the positions of object each tick. Processes all entities that have at least a transform component and a velocity component.

Aspect = TransformComponent + VelocityComponent


