* didSet is called immediately after the new value is stored
* willSet is called just before the value is stored

My use case was:

```swift
var flipCount = 0 {
        // didSet observeing flipCount and whet it changes, didSet will execute
        didSet {
            flipCountLabel.text = "Flips: \(flipCount)"
        }
    }
```
[Official documentation](https://docs.swift.org/swift-book/LanguageGuide/Properties.html)