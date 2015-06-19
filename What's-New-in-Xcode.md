* Swift 2.0 Migrator
* Generics & nullability annotations in Objective-C

#### Playgrounds
* Rich comments
* Display results inline
* Supporting Sources folder
* Pages

#### Energy Usage
* Jump directly into instruments from reports in Xcode

#### Instruments
* Redesigned track view (pinch to zoom)
* New instruments
  * Location
  * Metal System Trace

#### Address Sanitizer
* Instruments Obj-C/C code to catch buffer overflows when they happen
* Scheme Editor (hold option while clicking Run)
  * Diagnostics -> Enable Address Sanitizer
* Xcode shows memory trace (when was memory allocated/deallocated, buffer overflow/underflow)
* Makes it easy to find lurking memory issues
* Also works with Xcode Server

#### New crash logs
* Xcode collects crash logs from app store and Testflight
* Organizer -> App -> Filter build -> list sorted by frequency
* Xcode can transfer crash log directly to debugger

#### Testing
* UI Testing
* Code coverage (check "Gather coverage data")

#### UI Testing
* Add new UI testing target
* Click record on bottom left
* Xcode turns application events into source code
* UI assertions
  * `XCTAssert(app.images["SciFi"].exists)`
