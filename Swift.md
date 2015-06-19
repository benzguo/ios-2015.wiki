#### Style
* Use `final` where possible
  * Allows compiler to eliminate dynamic dispatch
  * Note: a `private` declaration allows the compiler to infer the `final` keyword for methods
* Prefer `let` over `var` where possible
* Prefer composition (protocols) over inheritance
* Prefer value types (`struct`, `enum`) over reference types (`class`)
  * Value types should always implement `Equatable`
  * See [WWDC15 Session 414](Value Types)
* Use `guard` instead of `if` to transfer control out of scope if a condition is not met.
  * `guard let location = person["location"] else { return }`
* Use enums (preferably as nested types) instead of string constants
  * Strongly-typed > Stringly-typed
  * Doesn't pollute global namespace
  * Compiler enforces uniqueness of enum cases
  * Allows APIs to be non-failable
  * Refer to examples in [WWDC15 Session 409](Swift in Practice)
* Use protocol extensions instead of generic global functions
```
func countIf<T: CollectionType>(collection: T,
                                match: T.Generator.Element -> Bool) -> Int {
   ...
}

extension CollectionType {
  func countIf(match: Element -> Bool) -> Int {
    ...
  }
}
```
* Use `if case` to pattern match a single case
```swift
switch bar() {
case .MyEnumCase(let value) = bar() where value != 42:
  doThing(value)

default: break
}

if case .MyEnumCase(let value) = bar() where value != 42 {
  doThing(value)
}
```
* Use filtering and pattern matching in `for...in` loops
```
for value in mySequence {
  if value != "" {
    doThing(value)
  }
}

for value in mySequence where value != "" {
  doThing(value)
}

for case .MyEnumCase(let value) in enumValues {
  doThing(value)
}
```
* Use `defer` to guarantee something will be executed no matter how current scope is exited
```swift
func processSale(json: AnyObject) throws {
  delegate?.didBeginReadingSale()
  defer { delegate?.didEndReadingSale() }

  guard let buyerJSON = json["buyer"] as? NSDictionary {
    throw DataError.MissingBuyer
  }
  let buyer = try processPerson(buyerJSON)
  guard let price = json["price"] as? Int {
    throw DataError.MissingPrice
  }
  return Sale(buyer, price)
}
```
* Enable Whole Module Optimization 
  * Increases visibility from single files to whole modules
  * Compiler can infer `final` on `internal` declarations
  * See [Increasing Performance by Reducing Dynamic Dispatch ](https://developer.apple.com/swift/blog/?id=27)

#### Misc Notes
* [Unwrapping multiple optionals](http://www.objc.io/blog/2015/02/02/functional-snippet-18-unwrapping-multiple-optionals/)
    * `if let email = getEmail(), pw = getPw() {`
* A `defer` statement defers execution until the current scope is exited. Deferred actions are executed in reverse order of how they are specified.
* Availability condition
    * `if #available(iOS 8.2, OSX 10.10.3, *)`
    * `*` arg indicates that on any other platform, guarded code uses min. deployment target
* use the `@testable` attribute in import declarations to allow the unit test target to access any internal entity
* the optional pattern is useful for iterating across an array of optionals.
    * `for case let number? in arrayOfOptionalInts {`
* use `class` instead of `static` to define an overrideable type property.
    * `class var overrideableComputedTypeProperty: Int {`
* variable type properties can be used to track state across all instances
* `@noescape` guarantees a parameter won't outlive the lifetime of a call
* use `@warn_unused_result` to provide a warning message about incorrect usage of a nonmutating method that has a mutating counterpart.
* use `@objc` to expose to objective c

#### Error Handling
* `throws`, `do-catch`, `try`, `try!`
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
* `try!` disables error propagation – use only if you're sure that something won't throw.
* `rethrows` indicates a function only throws an error if one of its function parameters throws an error
```swift
func functionWithCallback(callback: () throws -> Int) rethrows {
    try callback()
}
```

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

#### @autoclosure
* An autoclosure function captures an implicit closure over the specified expression, instead of the expression itself.

```swift
func simpleAssert(@autoclosure condition: Void -> Bool, _ message: String) {
    if !condition() {
        print(message)
    }
}
let testNumber = 5
simpleAssert(testNumber % 2 == 0, "testNumber isn't an even number.")
```

#### `weak` vs `unowned`
* `weak` references are optional. ARC will set a `weak` reference to nil when the instance it references is deallocated.
* `unowned` references are non-optional. Accessing an unowned reference after the instance it references is deallocated will trigger a runtime error.

#### Capture Lists
Define a capture list to resolve a strong reference cycle between a closure and a class instance.
```swift
lazy var someClosure: (Int, String) -> String = {
    [unowned self, weak delegate = self.delegate!] (index: Int, stringToProcess: String) -> String in
    // closure body goes here
}

lazy var someOtherClosure: Void -> String = {
    [unowned self, weak delegate = self.delegate!] in
    // closure body goes here
}
```

#### Links
* [Github: Swift style guide](https://github.com/github/swift-style-guide)
* [Apple Swift blog: Composition > Inheritance](https://developer.apple.com/swift/blog/?id=19)
* [Sunset Lake: Swift 2 Error Handling](http://www.sunsetlakesoftware.com/2015/06/12/swift-2-error-handling-practice)