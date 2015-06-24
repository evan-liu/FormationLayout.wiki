`LayoutTarget` is one format of Constraint Factory Methods. You can also create constraints by constants or another view. 

```swift
var layout = FormationLayout(rootView: view)

layout.view(v1).width(view.width / 5).height(20).center(view)

layout.view(v2).width(v1.width).height(v1).centerX(view).above(v1 - 5)

layout.view(v3).size(20).centerX(v1).below(v1 + 5)

layout.activate()
```
![image](https://cloud.githubusercontent.com/assets/126383/8302132/39a5bdd4-19e8-11e5-9b16-97ca382243f7.png)

### LayoutTarget

Width of both v1 and v2 are set by `LayoutTarget`.

### Constant Value

For now only width and height support constant values.

### Another View

You can use another view if you are setting the same attribute of two views.

    layout.view(v2).width(v1.width).height(v1.height)

is the same as 

    layout.view(v2).width(v1).height(v1)

### Combined properties

You can set width and height together by size. Also center as centerX and centerY. 

    layout.view(v1).center(view)
    //-> v1.centerX = view.centerX
    //-> v1.centerY = view.centerY

and 

    layout.view(v3).size(20)
    //-> v3.width = 20
    //-> v3.height = 20

The code above to set width and height of v2 can now be
    
    layout.view(v2).size(v1)

### Positions

There are 4 methods to set one view to some position of another view: 

    layout.view(v2).above(v1 - 5) //-> v2.bottom = v1.top - 5
    layout.view(v3).below(v1 + 5) //-> v3.top = v1.bottom + 5

Similarly

    layout.view(v1).before(v2) //-> v1.trailing = v2.leading
    layout.view(v1).after(v2)  //-> v1.leading = v2.trailing

### To Self

```swift
var layout = FormationLayout(rootView: view)

layout.view(v1).centerX(view).top(view).width(20).heightToWidth()
layout.view(v2).center(view).height(20).widthToHeight(by: 1.2, plus: 6)
layout.view(v3).centerX(view).bottom(view).height(20).widthToHeight(by: 1.5)

layout.activate()
```

![image](https://cloud.githubusercontent.com/assets/126383/8303530/a1a28b1a-19f2-11e5-8fc0-84117e5ded63.png)

    layout.view(v1).heightToWidth()
    //-> v1.height = v1.width

    layout.view(v2).widthToHeight(by: 1.2, plus: 6)
    //-> v2.width = v2.height * 1.2 + 6

----
Previous: [LayoutTarget](./LayoutTarget) | Next: [Constraints](./Constraints)