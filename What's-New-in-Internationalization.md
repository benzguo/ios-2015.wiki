* 69% of Apple's revenue ins international
* 41% of users are from China and Japan

#### Regional preferences
* Not just language, also concepts
* New in iOS9 - Number system
* See 2014 talk: Localizing with Xcode 6

#### String translation
* `String.localizedStringWithFormat(NSLocalizedString("%@", d), nil)`
  * Localizer can add positional formatting arguments

#### Pluralization
* `stringsdict` file
  * lives in `lproj` directory
  * See Internationalization and Localization guide
* *variable width*
  * add `NSStringVariableWidthRuleType` dict to `stringsdict`
  * use NSLocalizedString with key in in `stringsdict` file

#### Formatting
* Numbers
  * New styles: CurrencyISOCodeStyle, CurrencyPluralStyle, OrdinalStyle
* Dates
  * Don't use a date format "MM/dd/yyyy"
  * instead, use df.dateStyle = .ShortStyle, df.timeStyle = .ShortStyle
  * `df.setLocalizedDateFormatFromTemplate` (new)
* Units
  * `NSMassFormatter`, `NSLengthFormatter`
* Names (new)
  * `NSPersonNameComponents`, `NSPersonNameComponentsFormatter`

#### Handling text
* Correct way to enumerate over string:
  * `str.enumerateSubstringsInRange:` with `.ByComposedCharacterSequence`
* Case
  * `localizedCapitalizedString` (new)
  * `localizedUppercaseString` (new)
  * `localizedLowercaseString` (new)
* Searching
  * `localizedStandardRangeOfString`
  * diacritic insensitive, case insensitive
* Transforms:
  * formerly only available at CF level
  * `stringByApplyTransform(NSStringTransformToXMLHex, reverse: false)`
    * other transforms for transliteration


#### Layout
* Autolayout makes localization easier
* Xcode can simulate double width and half width pseudo languages (Scheme menu)
* Labels can expand with locale
* Right to left interfaces

 
