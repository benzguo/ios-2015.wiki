(WWDC15-409)

#### Swift is fast
* Big table of compiler optimizations
* Unoptimized code is also faster
    * StdLib and runtime optimized in Swift

#### Swift Compilation
* Xcode compiles files independently
* Optimizer is restricted to scope of single files

#### Whole Module Optimization 
* Compilation not limited to scope of one file
* Swift 2.0 improvements:
    * new WMO-specific optimizations
    * faster compilation times using WMO
* WMO is a level in Xcode7 next to -O

#### Reference counting
* A struct requires reference counting if its properties require reference counting

#### Generics
* Generic Specialization
    * Compiler clones generic functions to create specialized versions
    * Specialization is limited by visibility (use Whole Module Optimization to increase visibility)

#### Dynamic Dispatch
* Inheritance constraints (final) & access control (private)
    * final means implementation will never be overriden
    * allows compiler to directly call method, eliminating dynamic dispatch

#### Why is Swift faster than Objective-C?
* Compiler can't eliminate dynamic dispatch of obj_msgSend

#### Instruments
* View -> Snap track to fit
* Extended Detail View (right icon in right bar) -> Heaviest Stack Trace
    * black symbols are your code
    * look for a jump in time, click on it
    * click arrow on right in row to drill down
    * after jumping to code in instruments, can see disassembly view

