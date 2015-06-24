`LayoutTarget` holds `secondItem`, `secondAttribute`, `multiplier` and `constant` of a `NSLayoutConstraint`.

Use extension methods of `UIView` to create `LayoutTarget` and `+ - * /` operators for `multiplier` and `constant` calculation.

```swift
var layout = FormationLayout(rootView: view)
layout.view(v1).size(20).centerX(view).top(view)
layout.view(v2).centerX(view).bottom(view)

// Look at these 3 lines of code only
layout.view(v2)
    .width(v1.width * 1.5 + 20)
    .height(v1 * 2.5)

layout.activate()
```
![image](https://cloud.githubusercontent.com/assets/126383/8301948/b476ba24-19e6-11e5-9ff1-da567bbb01d7.png)

```swift
v1.width * 1.5 + 20
```

Creates a `LayoutTarget` as:

- view: v1
- attribute: .Width
- multiplier: 1.5
- constant: 20

The `secondAttribute` can be emitted if it is the same as `firstAttribute`.

```swift
layout.view(v2).height(v1 * 2.5)
```
is the same as

```swift
layout.view(v2).height(v1.height * 2.5)
```

----
Previous: [FormationLayout](./FormationLayout) | Next: [FactoryMethods](./FactoryMethods)