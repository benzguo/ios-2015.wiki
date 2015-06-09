* [Always use `final`](https://developer.apple.com/swift/blog/?id=27)
    * `private` declaration allows compiler to infer `final` keyword
    * Use `-whole-module-optimization` to infer `final` on `internal` declarations
* [Unwrapping multiple optionals](http://www.objc.io/blog/2015/02/02/functional-snippet-18-unwrapping-multiple-optionals/)
    * `if let email = getEmail(), pw = getPw() {`
* [Composition (protocols) > Inheritance](https://developer.apple.com/swift/blog/?id=19)
* A `defer` statement defers execution until the current scope is exited. Deferred actions are executed in reverse order of how they are specified.
* Availability condition
    * `if #available(iOS 8.2, OSX 10.10.3, *)`
    * `*` arg indicates that on any other platform, guarded code uses min. deployment target
* use `guard` instead of `if` to transfer control out of scope if a condition is not met.
    * `guard let location = person["location"] else {`
    * `guard` always has `else`
* a unit test target can access any internal entity if you mark the import declaration for a product module with the @testable attribute.
* optional pattern is useful for iterating across an array.
    * `for case let number? in arrayOfOptionalInts {`
* use `class` instead of `static` to define an overrideable type property.
    * `class var overrideableComputedTypeProperty: Int {`
* variable type properties can be used to track state across all instances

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

#### Labeled Statements
```swift
gameLoop: while square != finalSquare {
    switch square + diceRoll {
    case finalSquare:
        break gameLoop
    case let newSquare where newSquare > finalSquare:
        continue gameLoop
    default:
        square += board[square]
    }
}
```

#### Links
* [Github's Swift style guide](https://github.com/github/swift-style-guide)

 