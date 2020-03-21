If you want to shuffle elements in an array, simply call the function on that array.

My use case was to shuffle cards in an array of my memory game.

```swift
init(numberOfPairsOfCards: Int) {
        for _ in 1...numberOfPairsOfCards {
            let card = Card()
            cards += [card, card]
        }
        cards.shuffle()
    }
```
[For more details click here](https://developer.apple.com/documentation/swift/array/2994753-shuffle)