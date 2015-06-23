## SizeClass

Use size classes if you need different layouts on different sizes. Use `FormationLayout.activate()` method to switch constraints.

```swift
class ViewController: UIViewController {
    var layout: FormationLayout!
    override func viewDidLoad() {
        super.viewDidLoad()
        layout = FormationLayout(rootView: view)
        // ... Create constraints
        layout.activate(traitCollection)
    }
    override func willTransitionToTraitCollection(newCollection: UITraitCollection, withTransitionCoordinator coordinator: UIViewControllerTransitionCoordinator) {
        layout.activate(newCollection)
    }
}
```

```swift
var layout = FormationLayout(rootView: view)

layout.view(v3).center(view)

layout.group(v1, v2, v3, v4, v5)
    .vSpace(10)
    .forEach { icon, index, group in
        icon.size(CGFloat(25 + 5 * index))
        if index > 0 {
            icon.trailing(group[index - 1].view.trailing + 20)
        }
    }
    .install(.HRegular)

layout.group(v1, v2, v3, v4, v5)
    .hSpace(10)
    .forEach { icon, index, group in
        let distance = CGFloat(abs(2 - index))
        icon.size(50 - 10 * distance)
        if (index != 2) {
            icon.top(v3.top - 5 * distance)
        }
    }
    .install(.HCompact)
```
`HRegular`

![image](https://cloud.githubusercontent.com/assets/126383/8302349/ec66d380-19e9-11e5-901b-2729c003c3f9.png)

`.HCompact`

![image](https://cloud.githubusercontent.com/assets/126383/8302394/2a59bab8-19ea-11e5-8b42-24a7c6a5a9b0.png)