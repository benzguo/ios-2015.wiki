#### View Debugger
* double-click to focus on a view
* use size inspector to examine constraints
* exception breakpoint can be configured to only stop on Obj-C breakpoints
* If no variables are visible, there's a trick:
 * go to `@objc_exception_throw` in stack to print exception object (`po $arg1`)
 * can modify exc breakpoint with action `po $arg1`

#### Advanced Breakpoint Actions
* Use to print values and continue in a loop

#### Address Sanitizer
* Memory corruption is hard to debug
* Language memory safety helps
* Similar to Guard Malloc and Valgrind
* Edit Scheme -> Diagnostics -> Enable Address Sanitizer
* Consider using in integration tests
* Note that higher than Fast optimization is not supported

#### How Address Sanitizer Works
* Clang produces instrumented binary
* Address Sanitizer tracks shadow memory
* large lookup table to check if memory is poisoned
  * `mmap`ed at launch
* Default malloc implementation
  * bad for catching bugs
* Custom malloc implementation
  * lays objects further apart, marks regions in between as poisoned zones
* Compiler instrumentation of stack
  * redzones placed between stack variables
* Compiler instrumentation of globals
  * redzones placed around global vars
* Runtime function interposition
  * replaces `memcpy`, `memset`, etc
* Performance overhead: 2x-5x
* Memory overhead: 2x-3x

#### Complementary Tools
* Guard malloc
  * doesn't work on iOS devices (sim only)
* `NSZombie`
  * catches object over-releases
  * replaces dealloced objects with zombie objects that trap
* Malloc Scribble
  * helps detect uninitialized variables
