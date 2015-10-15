
Each Frame, we must:

1. Iterate over all of the Entity Processors
2. For each Processor:
  * Establish what subset of entity/component blobs it needs
  * Select that from the global entity/component pool
  * Send the data to the CPU, along with the code for the Processor itself.