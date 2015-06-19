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
