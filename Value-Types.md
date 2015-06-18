(WWDC15-414)

#### Problems with reference Semantics
* Unexpected sharing
* Defensive copying
* Eliminating mutation isn't the best solution
    * awkward interfaces
    * hard to map to machine model
    * can be inefficient

#### Value types are great
* Value types can compose easily
   * collections are value types when given value types
* Equality is established by value, not identity 
* `let` means value will never change
* `var` means you can update the value without affecting other values
* copying is constant time
* extensible data structures (e.g. strings) use copy-on-write (sharing behind the scenes)

#### Value types in practice
* Immutable reference types are okay
* Use copy-on-write to hide mutable reference types
```Swift
struct BezierPath: Drawable {
    private var _path = UIBezierPath()
    var pathForReading: UIBezierPath {
        return _path
    }
    var pathForWriting: UIBezierPath {
        mutating get {
            _path = _path.copy() as! UIBezierPath
            return _path
        }
    }
}
extension BezierPath {
    var isEmpty: Bool {
       return pathForReading.empty
    }
    mutating func addLineToPoint(point: CGPoint) {
        pathForWriting.addLineToPoint(point)
    }
}
```

#### Uniquely Referenced Swift Objects
```swift
if !isUniquelyReferencedNonObjC(&_object) {
    _object = _object.copy()
}
```