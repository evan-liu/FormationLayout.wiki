FormationLayout is the top level layout class for one root view.

- FormationLayout takes a UIView as its rootView.
- translatesAutoresizingMaskIntoConstraints of rootView and all added views will be set to false.
- Added view with no superView will be added to rootView.

```swift
demo { view, icon in
    var layout = FormationLayout(rootView: view)
    layout.view(icon).center(view).active = true
}
```
![image](https://cloud.githubusercontent.com/assets/126383/8301858/e7a02706-19e5-11e5-8749-70cb6326f8bd.png)

### ViewFormation

Use `ViewFormation` to create and manager a group of constraints of one view.

Create `ViewFormation` use `FormationLayout.view()` method.

```swift
layout.view(icon)
```

### Activate constraints

Constraints are not active when they are created. 

If you have only one or two views you can set the `active` property to true. 

```swift
layout.view(icon).center(view).active = true
```

Or you can use `activate()` method of `FormationLayout` instead after you setup all constraints.

```swift
demo2 { view, v1, v2 in // Show Result of this line
    var layout = FormationLayout(rootView: view)
    
    layout.view(v1).centerY(view).leading(view)
    layout.view(v2).centerY(view).trailing(view)
    
    layout.activate()
}
```
![image](https://cloud.githubusercontent.com/assets/126383/8301896/575c991c-19e6-11e5-990f-6476a5bfaf3a.png)