`FormationLayout` is the top level layout class for one root view.

- `FormationLayout` takes a `UIView` as its `rootView`.
- translatesAutoresizingMaskIntoConstraints of `rootView` and all added views will be set to false.
- Added view with no `superView` will be added to `rootView`.

```swift
FormationLayout(rootView: canvas)
    .view(icon).center(canvas)
```
![image](https://cloud.githubusercontent.com/assets/126383/8301858/e7a02706-19e5-11e5-8749-70cb6326f8bd.png)

### ViewFormation

Use `ViewFormation` to create and manager a group of constraints of one view.

Create `ViewFormation` use `FormationLayout.view()` method.

```swift
layout.view(icon)
```

```swift
let layout = FormationLayout(rootView: canvas)
    
layout.view(icon1).centerY(canvas).leading(canvas)
layout.view(icon2).centerY(canvas).trailing(canvas)
```

![image](https://cloud.githubusercontent.com/assets/126383/8301896/575c991c-19e6-11e5-990f-6476a5bfaf3a.png)

----
Next: [LayoutTarget](./LayoutTarget)