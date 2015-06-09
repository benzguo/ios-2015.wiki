* [Always use `final`](https://developer.apple.com/swift/blog/?id=27)
    * `private` declaration allows compiler to infer `final` keyword
    * Use `-whole-module-optimization` to infer `final` on `internal` declarations
* [Unwrapping multiple optionals](http://www.objc.io/blog/2015/02/02/functional-snippet-18-unwrapping-multiple-optionals/)
    * `if let email = getEmail(), pw = getPw() {`
* [Composition (protocols) > Inheritance](https://developer.apple.com/swift/blog/?id=19)
* [Github's Swift style guide](https://github.com/github/swift-style-guide)
* A `defer` statement defers execution until the current scope is exited. Deferred actions are executed in reverse order of how they are specified

#### Error handling
```swift
func vend(itemNamed name: String) throws { ... }

do {
    try vend(itemNamed: "Candy Bar")
} catch VendingMachineError.InvalidSelection {
    print("Invalid Selection.")
} catch VendingMachineError.OutOfStock {
    print("Out of Stock.")
}
```
* `try!` disables error propagation
 