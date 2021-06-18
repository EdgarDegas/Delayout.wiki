When adding a constraint, there's a parameter named `id`:
```swift
        DetailView()
          .topInset(from: .safeArea, greaterThan: 0)
          .fillHorizontally()
          .top(
            to: .bottom,
            of: self,
            by: 0,
            priority: .defaultHigh,
            id: "Some ID"  // here's the parameter id
          )
```

If not specified, then a UUID is passed in. 

With this ID, you can retrieve the `NSLayoutConstraint` after the actual layout has happened:

```swift
    let constraint = detailView.constraintsAddedByDelayout[detailViewTopConstraintID]
    constraint?.constant = {
      if visible {
        return -detailView.frame.height
      } else {
        return 0
      }
    }()
    UIView.animate(
      withDuration: 0.3,
      delay: 0,
      usingSpringWithDamping: 1,
      initialSpringVelocity: 0,
      options: []
    ) { [self] in
      self.layoutIfNeeded()
    } completion: { _ in
      completion?()
    }
```

And the code above is exactly how I did the animation in the example project.