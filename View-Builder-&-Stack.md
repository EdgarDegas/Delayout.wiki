## View Builder

With Swift's powerful `@resultBuilder`, Delayout is able to provides an as powerful view builder. The builder allows us to describe our UI hierarchy by writing DSL-styled code.

[The build test cases](https://github.com/EdgarDegas/Delayout/blob/f0764836b065dfbf361c814c76b8780d70aad1fa/Tests/DelayoutTests/BuilderTests.swift) explains how it works.

Add a subview:

```swift
let subview1 = UIView()
view {  // views themselves are callable as function
    subview1
}
```

Add an array of subviews:
```swift
let subviews = [
    UIView(),
    UIView(),
    UIView()
]

view {
    subviews
}
```

Add a filter result:
```swift
let addOnlyTheLabel = [
    UIView(),
    UILabel(),
    UIView()
]
view {
    addOnlyTheLabel.filter {
        $0 is UILabel
    }
}
```

Even with control flows:
```swift
let ifSubview = UIView()
view {
    if true {
        ifSubview
    }  // also supports else
}
```

## Stack

Delayout encourages the use of stack views. Thus Delayout provided a typealias:

```swift
public typealias Stack = UIStackView
```

And 2 stack builder functions:
```swift
VStack {
    HStack {
        avatarImageView
        nameLabel
    }
    descLabel
}
```

The stack builder functions make use of the Delayout view builder. But instead of adding views in the closure as subviews, it invokes `addArrangedSubview(_:)`.