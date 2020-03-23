You can add method/properties to a class/struct/enum.

* Restrictions are: You can't re-implement method or property that are already there, and the properties you add can have no storage associated with them (computed only).

My use case was to add random generator method to Int type in my app:

```swift
extension Int {
    var arc4random: Int {
        if self > 0 {
            return Int(arc4random_uniform(UInt32(self)))
        } else if self < 0 {
            return -Int(arc4random_uniform(UInt32(abs(self))))
        } else {
            return 0
        }
    }
}
```
[For more details click here](https://docs.swift.org/swift-book/LanguageGuide/Extensions.html)