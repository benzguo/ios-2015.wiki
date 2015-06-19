(WWDC15-106) with Chris Lattner

#### Printable enums
* no more `(Enum Type)`

#### Associated Values in Enums
```swift
enum Either<T1, T2> {
  case First(T1)
  case Second(T2)
}
```

#### Recursive Enums
* (not in beta 1)
```swift
enum Tree<T> {
  case Leaf(T)
  indirect case Node(Tree, Tree)
}
```

#### `do` and `repeat`
* do-while is `repeat` in Swift

#### Option Sets
* `viewAnimationOptions = [.Repeat, .CurveEaseIn, .TransitionCurlUp]`
* `if viewAnimationOptions.contains(.TransitionCurlUp) {`
* Defining an Option Set is easy because of default implementations in protocols (new)
```
struct MyFontStyle: OptionSetType {
  let rawValue : Int
  static let Bold = MyFontStyle(rawValue: 1)
  static let Italic = MyFontStyle(rawValue: 2)
}
```

#### Consistent argument labels in functions and method
* global `func` declarations now require argument labels

#### Argument label controls
* Labels are more prominent in the system
* No special rules for defaulted parameters
```swift
func save(name: String, _ encrypt: Bool) // save("foo", true)
func save(name name: String, encrypt: Bool) // save(name: "foo", encrypt: true)
```

#### Rich documentation comments 
* markdown
* images!

#### Compound `if let` statements
```swift
if let dest = seuge.destinationViewController as? BlogViewcontroller
   let blogIndex = tableView.indexPathForSelectedRow()?.row
   where segue.identifier == blogSegueIdentifier {
  ...
}
```

#### Patterns for early exits
```swift
guard let name = json["name"] as? String 
      let year = json["year"] as? Int else {
  return .Second("missing name")
}
```

#### Pattern matching with switch
* `switch` is syntactically heavy for one case
* new `if case`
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

#### Other improvements
* `x?` pattern for optionals
* improved exhaustiveness checker
* "Unreachable case" warning

#### Protocol extensions -> Methodification
* filter and map are in extensions

#### Error Handling
##### Kinds of errors
* `Init(someString)` can fail -> optional results
* Logic errors (assertions, overflows, NSException, etc)
* Detailed, recoverable errors
  * file not found
  * network failure
  * user cancellation

##### Example
* Errors are bounded (by default, functions can't throw)
* propagate errors with `throws`
* handle errors with `do-catch`
```swift
func preflight() -> Bool {
  do {
    try url.checkResourceIsReachable()
    resetState()
    return true
  } catch NSURLError.FileDoesNotExist {
    return true
  } catch let error {
    return false
  }
}
```
* Use `try!` to trap on error (equivalent to using `fatalError()`)

##### `ErrorType` protocol
* Use `defer` to guarantee something will be executed no matter how current scope is exited
```swift
func processPerson(json: AnyObject) throws -> Person {
  guard let name = json["name"] as? String {
    throw DataError.MissingName
  }
  guard let year = json["year"] as? String {
    throw DataError.MissingYear
  }
  return Person(name, year)
}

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

##### Error handling implementation
* In many exception handling schemes, performance is heavily biased against exceptions
* Swift error handling is more balanced
  * not table-based unwinding
  * similar in performance to an explicit if statement