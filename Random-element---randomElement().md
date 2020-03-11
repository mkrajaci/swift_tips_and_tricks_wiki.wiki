If you want to use random element function on array, simply call the function and store it where you need to.

My use case was to store a random image to imageView.image property.

```swift
import UIKit

imageView.image = someArray.randomElement()
```

[Documentation for more details](https://developer.apple.com/documentation/swift/array/2994747-randomelement)