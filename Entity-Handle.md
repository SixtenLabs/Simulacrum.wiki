## Definition

An Entity Handle is as close as we get to actually having an entity. The handle holds the ID of an entity, an lookup index, and an Aspect Mask. 

## Design

* Index: integer. The index is used to find components (all components are stored in the same index position).
* Aspect Mask: integer. Assigned at runtime by the ComponentManager. Used to find entities for processors.
* Id: Guid. 