#### Swiftification

##### Nullability
* `nonnull` -> never nil
* `nullable` -> can be nil
* `null_resettable` -> property can be set to nil, but won't return nil
* `null_unspecified` -> not specified (used for deprecated / non-audited APIs)
* `nonnull` is the majority case
  * can also use `NS_ASSUME_NONNULL_BEGIN`, `NSASSUME_NONNULL_END`
* Example
  * `NSMenu`: `@property (null_resettable, strong) NSFont *font`
    * font is never nil - setting to nil just sets it to the default
* Guidelines
  * APIs that accept or return nil should document what nil means

##### Generics
* Use generics in variable declarations in your call sites
* Decorate your own properties and APIs
* Apply generics to your custom collections and categories on foundation collections
* `kindof`
  * `@property(copy) NSArray<__kindof NSView *> *subviews;`
  * ok for caller to access elements as specified class or as subclass
  * no runtime type check -> use sparingly
    * use where it is safe for caller to make assumption about the object's class
    * avoid in cases where the caller should do a runtime type query

##### Error handling
* Use NSError and Swift error handling for runtime errors
  * file not found, out of disk space, unreachable network
* Use exceptions for programming errors
  * array index out of bounds
  * assertion failures

##### Naming cleanup
* `NSTextAlignment.LeftTextAlignment -> NSTextAlignment.Left`

#### Autolayout
##### `NSStackView`
* on iOS too -> `UIStackView`
* alternative to autolayout

##### `NSLayoutAnchor`
* anchor = edges
```swift
var constraint = 
  view.trailingAnchor.constraintEqualToAnchor(text.leadingAnchor, 
                                              constant: padding)
```
##### `NSLayoutGuide`
Lightweight object that can participate in autolayout much like a view

##### `NSFont`
* New API for system fonts at different weights  
  * `systemFontOfSize(10, weight: NSFontWeightUltraLight)`
* Digits are no longer monospaced (can use `monospacedDigitSystemFontOfSize`)

#### `NSUndoManager`
* Better API for swift -> block based undo

#### `NSError` value provider
* `setUserInfoValueProviderForDomain:provider:`
  * invoked with any keys missing in the userInfo dictionary

#### `NSProgress`
* More explicit management of progress reporting
  * `NSProgressReporting` protocol
* Ability to resume

#### `NSNotificationCenter`
* Deallocated observers are automatically unregistered

#### `NSPersonNameComponentsFormatter`
* Enables proper localized formatting of names
* Provides styles for different forms

#### `NSString`
* Conditional quotation (different rules in different languages)
* Simpler localized case changing and searching
* Transliteration
* Adaptive (variable width) strings for UI presentation
* See "What's New in Internationalization"

