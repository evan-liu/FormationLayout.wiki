`LayoutGuide` defines a rectangular area that can interact with Auto Layout. 

`LayoutGuide()` method creates [UILayoutGuide](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UILayoutGuide_Class_Reference/index.html) on iOS 9 and dummy `UIView` on iOS 8.

You can use `LayoutGuide`s to define the space between elements in your layout

```swift
let layout = FormationLayout(rootView: canvas)

let space1 = LayoutGuide()
let space2 = LayoutGuide()

layout.group(icon1, space1, icon2, space2, icon3)
    .centerY(canvas)
    .first { $0.leading(canvas) }
    .last { $0.trailing(canvas) }
    .hSpace(0)

layout.group(space1, space2).sameWidth()
```

![image](https://cloud.githubusercontent.com/assets/126383/8400925/fd1177e0-1e7a-11e5-9bf2-496483c90d8d.png)

`LayoutGuide`s can also act as a black box, containing a number of other views and controls. This lets you encapsulate part of your view, breaking your layout into modular chunks.

```swift
let layout = FormationLayout(rootView: canvas)

let panel1 = LayoutGuide()
let panel2 = LayoutGuide()
let panel3 = LayoutGuide()

layout.view(panel1).size(view / 2).top(canvas).leading(canvas)
layout.view(panel2).size(view / 2).top(canvas).trailing(canvas)
layout.view(panel3).width(canvas).height(view / 2).bottom(canvas).leading(canvas)

layout.view(icon1).center(panel1)
layout.view(icon2).center(panel2) 
layout.view(icon3).center(panel3)
```

![image](https://cloud.githubusercontent.com/assets/126383/8400932/1197d114-1e7b-11e5-81df-c03a16444002.png)

----
Previous: [SizeClass](./SizeClass) | Next: [StackView](./StackView)