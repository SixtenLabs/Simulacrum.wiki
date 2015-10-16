## Requirements

* All data will be as contiguous in RAM as possible. It might not be tightly packed, but it will always be in order.
* All Processors will process their data - every frame(tick) - in the order it sits in RAM
  * huge advantage of ECS's (when used correctly) is that they don't care what order you process your entities.
  * This simplifies the performance problems.
* Keep the structures simple and easy to use/debug.
* Type-safety, compile time checks, and auto-complte FTW.