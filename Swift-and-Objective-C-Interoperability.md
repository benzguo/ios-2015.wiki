* To see generated swift header from Obj-C header:
  * In an Obj-C header -> Show related items -> Generated Interface 

#### When are methods exposed to Objective-C?
* Subclasses of NSObject
  * not private
  * not using Swift features (e.g. tuples) 
  * not using `@objc` protocols
* To explicitly expose to Obj-C
  * can use `@IBOutlet, @IBAction, @NSManaged`
  * use `dynamic` if exposing to KVO
  * use `@objc` to override
  * See Using Swift with Cocoa and Objective-C Guide

#### Selector conflicts
To not expose to objective-C
```swift
@nonobjc
func performOperation(op: (Double, Double) -> Double)
```

#### Function pointers
* Used in C for callbacks
* Like closures, but can't carry state
```swift
typedef void (*dispatch_function_t)(void *);

typealias dispatch_function_t = 
  @convention(c) (UnsafeMutablePointer<Void>) -> Void
```

#### Error handling
* `NSError **` automatically translates to `Swift` error handling
* If an enum is marked with @objc, it gets added to generated header
* Handling Cocoa errors

#### New Obj-C Features
##### Nullability Qualifiers
* Which pointers can be `nil`?
   * `nullable`, `nonnull`, `null_unspecified`
   * `NS_ASSUME_NONNULL_BEGIN/END`
* New warnings for misusing APIs
* `null_unspecified` -> keep as implicitly unwrapped optional in Swift
* C pointers -> use double-underscore `__nullable`
* Write nullability qualifier after pointer
* Watch out for multi-level pointers
  * `const void * __nonnull * __nullable values`

##### Lightweight Generics
* Typed Collections

#### Backward Compatibility
* Type erasure model provides binary compatibility
* No runtime cost

#### `kindof` types
* `id` is a weak API contract
  * `extern __kindof NSApplication *NSApp` 
* `kindof` = covariant type bound
* most uses of `id` can be replaced with a more precise type
