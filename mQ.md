This library contains tools for the sake of DOM-access in the manialink.

**Requirements**  
These functions use the TextLib with exact this name.

**File**
mQ.Script.txt
  
Functions
----
**Text typeof(CMlControl c)**  
Returns `CMlQuad`, `CMlLabel`, etc. matching the given CMlControl.  
  
**CMlFrame Parent(CMlControl control)**  
Returns the parent frame of the given CMlControl.  
  
**Boolean isChildOf(CMlControl control, CMlFrame parent[, Boolean recursive=True])**  
Returns whether the given *control* is child of the CMlFrame *parent*. If *recursive* is set to `False`, *control* has to be a direct child of the given *parent*.  
  
**CMlControl[] mQ(Text selector[, CMlFrame root=Page.MainFrame])**  
Returns all elements matching the given selector below the given root element. See the description on selectors below for more information about them.  
  
**CMlControl[] mQAdd(CMlControl control, CMlControl[] elements)**  
Expands a given CMlControl array *elements* by *control*.  
**CMlControl[] mQAdd(CMlControl[] controls, CMlControl[] elements)**  
Expands a given CMlControl array *elements* by the elements in *controls*.  
**CMlControl[] mQAdd(Text selector[, CMlFrame root=Page.MainFrame], CMlControl[] elements)**  
Expands a given CMlControl array *elements* by the elements matching the given *selector*.  
  
**CMlControl[] mQNot(Text selector[, CMlFrame root=Page.MainFrame], CMlControl[] elements)**  
Removes all controls in *elements* that match the given *selector*.  
  
**CMlControl[] mQFilter(Text selector, CMlControl[] elements)**
Returns only the controls form *elements* that match the selector. This selector supports `:first, :last, :odd, :even, [visible], [hidden], :eq(n), :lt(n), :gt(n)`.  
For more information about these read the [jQuery reference](http://api.jquery.com/category/selectors/jquery-selector-extensions/).  
  
  
### Attribute-Functions  
You can use `Hide(Void), Show(Void), PosnX(Real), PosnY(Real), PosnZ(Real), RelativePosition(Vec3), Scale(Real), Size(Vec2), SetText(Text)` on sets of elements like below. They return the given set of elements so you can concatenate them:  
```javascript
PosnX(5., PosnZ(12., mQ(".myelements")));
```

### Other  
**Boolean isOver(CMlControl[] controls), Boolean isOver(CMlControl control)**  
Returns whether the cursor is currently above the given elements. This can be used if you want to prevent a loss of focus, if the cursor focuses a button within a container. You may check on MouseOut events if the cursor is still above the element it just left.

Selectors
----
A selector can contain multiple elements, seperated by a `,`. Each part will be treated equally. For the means of caching, the selectors get normalized which means ids > classnames > tagnames are sorted alphabetically.  
A selector part may be of these three parts:  
* `#ControlId`  
  Parts led by a # will be interpreted as ControlIds.
* `.ClassName`  
  Parts led by a . will be interpreted as class names.
* `TagName`
  Elements with leading letters will be interpreted as tag name. These are lowecase and will be `label, quad, frame, ...`.


Known Bugs
----
* In some cases the root specifier in the mQ-function won't have any effect.
* In rare cases class selectors won't return the right results.
* mQAdd and mQNot produce [errors](https://github.com/PRGfx/mQscripts/issues/1)