Use size classes if you need different layouts on different sizes. Use `FormationLayout.activate()` method to switch constraints.

```swift
class ViewController: UIViewController {
    let layout: FormationLayout!
    override func viewDidLoad() {
        super.viewDidLoad()
        layout = FormationLayout(rootView: view, activateAddedFormations: false)
        // ... Create constraints
        layout.activate(traitCollection)
    }
    override func willTransitionToTraitCollection(newCollection: UITraitCollection, withTransitionCoordinator coordinator: UIViewControllerTransitionCoordinator) {
        layout.activate(newCollection)
    }
}
```

```swift
let layout = FormationLayout(rootView: canvas, activateAddedFormations: false)

layout.view(icon3).center(canvas)

layout.group(icon1, icon2, icon3, icon4, icon5)
    .vSpace(10)
    .forEach { icon, index, group in
        icon.size(CGFloat(25 + 5 * index))
        if index > 0 {
            icon.trailing(group.viewAt(index - 1) + 20)
        }
    }
    .install(.HRegular)

layout.group(icon1, icon2, icon3, icon4, icon5)
    .hSpace(10)
    .forEach { icon, index, group in
        let distance = CGFloat(abs(2 - index))
        icon.size(50 - 10 * distance)
        if index != 2 {
            icon.top(icon3 - 5 * distance)
        }
    }
    .install(.HCompact)
```
`.HRegular`

![image](https://cloud.githubusercontent.com/assets/126383/8302349/ec66d380-19e9-11e5-901b-2729c003c3f9.png)

`.HCompact`

![image](https://cloud.githubusercontent.com/assets/126383/8302394/2a59bab8-19ea-11e5-8b42-24a7c6a5a9b0.png)

### SizeClass

```swift
public enum SizeClass {
    case Any	// wAny_hAny
    case WCompact, WRegular // wCompact_hAny & wRegular_hAny
    case HCompact, HRegular // wAny_hCompact & wAny_hRegular
    case BothCompact, BothRegular // wCompact_hCompact & wRegular_hRegular
    case WCompactHRegular, WRegularHCompact // wCompact_hRegular & wRegular_hCompact
}
```

### Install and Except

By default all constraints will be installed on `.Any`(wAny_hAny). `install()` method make the constraints only active on some sizes and `except()` methods make the constraints not active on some sizes.

Make sure your install/except methods cover all sizes.

```swift
layout.view(icon1).width(100).install(.WCompact)
layout.view(icon1).width(200).install(.WRegular)

layout.group(icon1, icon2, icon3).vSpace(5).install(.BothCompact)
layout.group(icon1, icon2, icon3).vSpace(10).except(.BothCompact)
```

### LayoutBlock

Use `layout.block {}` to install constaints to size classes together.

```swift
//-- wAny hAny
// ... Create constraints

//-- wCompact_hCompact
layout.block {
// ... Create constraints
}.install(.BothCompact)

//-- not wCompact_hCompact
layout.block {
// ... Create constraints
}.except(.BothCompact)
```

----
Previous: [GroupFormation](./GroupFormation) | Next: [LayoutGuide](./LayoutGuide)