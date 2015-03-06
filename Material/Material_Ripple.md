This script builds something like Google's ripple effect: a drop spreading over an element when you click it.

# Usage
Requires [Material_Base.Script.txt](Material_Base).

## Required Markup
```xml
<frame id="Material_Ripple_Container">
  <frame><quad /></frame>
  <frame><quad /></frame>
  <frame><quad /></frame>
  <frame><quad /></frame>
  <frame><quad /></frame>
</frame>
```
The amount of `<frame><quad/></frame>` elements in the container is your choice but a least of 5 is recommend for furiously clicking users :D
The id of the container is your choice as well as you have to use it in the function `Material_Ripple_Init` first in your main() function like this:
```javascript
[...]
main() {
  Material_Ripple_Init((Page.GetFirstChild("Material_Ripple_Container") as CMlFrame));
  [...]
}
```
## Define Rippling Elements
To state which elements should trigger the effect you can call a fitting function out of these
```javascript
Material_Ripple(CMlControl _Trigger[, Vec3 _Color]);
Material_Ripple(CMlControl _Trigger, Vec3 _BoundingPosition, Vec2 _BoundingSize[, Vec3 _Color]);
Material_Ripple(Text _TriggerControlId[, Vec3 _Color]);
Material_Ripple(Text _TriggerControlId, Vec3 _BoundingPosition, Vec2 _BoundingSize[, Vec3 _Color]);
```
**Note** that a trigger must have `scriptevents="1"`!
## Example
Why would you want to set a different BoundingSize than the Trigger's Size?  
![Image of the effect](img/material_ripple_bounding.jpg)  
In this image the trigger is the circled image (with about the size of the circle). The drop however should flow over the whole card, so the BoundingSize and -Position are set according to the Background.

## Other ManiaScript Functions
Unregister the trigger:
```javascript
Material_Ripple_Unbind(CMlControl _Trigger);
```
(Temporarily) Enable/disable triggers:
```javascript
Material_Ripple_Enabled(CMlControl _Trigger, Boolean _Enabled);
Material_Ripple_Enabled(CMlControl _Trigger); // Boolean
```
