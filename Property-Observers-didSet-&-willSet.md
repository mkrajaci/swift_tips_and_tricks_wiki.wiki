* didSet is called immediately after the new value is stored
* willSet is called just before the value is stored

My use case was to update label when variable flipCount was changed:

```swift
var flipCount = 0 {
        // didSet observeing flipCount and whet it changes, didSet will execute
        didSet {
            flipCountLabel.text = "Flips: \(flipCount)"
        }
    }
```
[For more details click here](https://docs.swift.org/swift-book/LanguageGuide/Properties.html)