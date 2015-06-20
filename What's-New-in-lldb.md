#### Already shipped
* Swift debugger
* Swift REPL
  * lldb in disguise
  * see blog post
* `help` includes command aliases
  * `expression -O --` -> `po`
* Improved data formatting
* printf() prototype for expressions
* Easier to read disassembly
* Named breakpoints
  * Multiple non-unique names allowed (similar to tags)
  * other breakpoint commands take names
  * `breakpoint set -N name`
* Set breakpoints in `~/.lldbinit`
  * default commands executed when lldb starts
```
br s -n malloc -N memory
br s -n free -N memory
br di memory
```

#### Xcode 7
* address sanitizer integration
  * `memory history`, `memory read`, `memory write`, `memory find`
* type lookup command
  * `type lookup ErrorType` or `ty l ErrorType`

#### Compilers in LLDB
* LLDB contains two compilers
  * Clang (Obj-C compiler)
  * Swift compiler
* How Swift works in LLDB
  * `p for i in (0..<5) { print(names[i]) }`
  * LLDB and your program are separate processes
    * but Swift compiler can inject your code into your program
  * `p NSApplication.sharedApplication()`
    * LLDB finds SDK module -> compiler finds NSApplication
* These things didn't work in Obj-C
  * Now they do: `expr @import UIKit`

#### Swift error handling
* no need to `try` in LLDB
  * `expr ThisFunctionThrows()`
* Stopping when Swift errors occur
  * obj-C exceptions: `br s -E objc`
  * Swift errors: 
    * `br s -E swift`
    * `br s -E swift -O EnumError` (type name of error)

#### Examining data in LLDB
* The `frame variable` or `fr v` command
  * equivalent to Xcode variables view
  * `fr v --format hex theYear`
  * uses LLDB formatter system
* The `expression` or `p` command
  * uses LLDB formatter system
* The `po` command
  * doesn't use LLDB formatters
  * uses code to format object

##### Formatting models
* Out-of-process formatting
  * data and formatter are separate
  * easy to keep program state intact
  * easy access to debugger's object model
* In-process formatting
  * data and formatter are together
  * care required to keep program state intact
  * easy access to your program's object model
* In-process Swift formatting
  * powers the playground
  * Now powers LLDB's `po` command
  * can write custom formatters using four protocols
* `CustomStringConvertible`
  * String representation of object
  * Used by `print()` and string interpolation
* `CustomDebugStringConvertible`
  * Debugger-specific String representation of object
  * Used by `debugPrint()`
  * implement `debugDescription`
* `CustomPlaygroundQuickLookable`
  * Graphical representation for display in playgrounds
  * implement `customPlaygroundQuickLook() -> PlaygroundQuickLook`
* `CustomReflectable`
  * Allows vending an entirely custom children hierarchy
  * Returns a `Mirror`
```swift
extension TemperatureData : CustomReflectable {
  func customMirror() -> Mirror {
    return Mirror(self, children: [
      "Time": "\(Time)", // uses CustomStringConvertible
      "Temp C": Temperature,
      "Temp F": 1.8*Temperature+32
    ])
  }
}
```
* Conformances can be added while debugging, but _can't be changed_
