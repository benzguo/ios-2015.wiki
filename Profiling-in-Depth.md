## Time Profiling in Depth
* Always profile in release mode
* Use extended detail to show Heaviest Stack Trace

### Tail call elimination
* saves stack memory
* profound effect on recursive code
* `drawsAsynchronously` option on `CALayer`

### Strategies in Instruments
* CPU strategy -> when zooming in, changes from usage to on/off
* thread strategy -> shows call stack samples

### Objective-C Runtime
* objc_msgSend is fast, but overhead can accumulate
* Required when:
  * invoking methods
  * accessing properties
* How do you inline in Obj-C?
  * C functions
  * Objective-C++
  * Swift!
    * only dynamic when it needs to be

### More Tips
* Record Waiting Threads
  * e.g. if code is contending on lock or waiting for I/O
* Invert call tree
  * Useful for seeing all callers
* Charge to caller
* Prune subtree

* (not from WWDC) in allocations instrument, turn on "track reference counts"
