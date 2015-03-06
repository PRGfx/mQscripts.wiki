This script helps creating a tab-based navigation with animated indicator on the selected tab.

**Note:** It only works with manialink version 2 at the moment!  
![Image of the tabs](img/material_tabs.jpg)

# Usage
Requires [Material_Base.Script.txt](Material_Base) and [Material_Ripple.Script.txt](Material_Ripple).

## Required Markup
```xml
<frame id="Navi1" class="Material_Tabs">
  <quad id="Boundingbox" halign="right" posn="150 58 10" sizen="260 8" />
  <label text="Tab 1" scriptevents="1" />
  <label text="Tab 2" scriptevents="1" data-value="tab2" />
  <label text="Tab three is wider" scriptevents="1" data-value="tab3" />
  <label text="Tab 4"
         scriptevents="1"
         data-value="tab4"
         data-enabled="false"
         data-selected="true" />
  <label text="Tab 5" scriptevents="1" data-value="tab5" />
</frame>
```
The first thing you want to set is the quad with id `Boundingbox`. This is required, all elements will be hidden otherwise.  
It's height will always be 8 but with the `posn`, `width` (in size) and `halign` you determine where the tabs will be placed.
The horizontal alignment sets whether the Tabs will start at the left or the right side of the bounding box or will be centered.  
**Note** however that the tabs will only fill the space they'll need! They will be compressed if needed but never expanded!

You can give the attribute `data-color="rgb"` to the frame if you want another highlight color than `Material_ColorAccent()`.

Each Tab's label **must** contain `scriptevents="1"` and probably a not-empty `text` attribute. **Note** that you might encounter unexpected results if you use the in-game translation for the displayed text.  
If `data-value` is not set, the Tab's text will be regarded as value.
Each Tab can have the options `data-enabled="true|false"` and `data-selected="true|false"`. Since only one tab can be selected, only the last one with this attribute will be selected in the end.

## Eventhandling
Material Tabs throw two kinds of events:
* MATERIAL_EVENT_TAB_CLICK (Called when an inactive tab is clicked)
* MATERIAL_EVENT_TAB_SELECTED (Called after a tab has been selected)

After the Material eventloop you can iterate over the array `Material_PendingEvents`. Each "Event" is an associative array and contains
* Type, which you can compared to the constants above,
* Time, which is the `Now` value on event triggering
* Special values:

**MATERIAL_EVENT_TAB_CLICK**
* TabGroup: The Id of the tab navigation
* Index: The index of the selected label (0 for "Tab 1" in the example above)
* Value: The value of the selected tab

**MATERIAL_EVENT_TAB_SELECTED**
* TabGroup: The Id of the tab navigation
* Index: The index of the selected label (0 for "Tab 1" in the example above)
* Value: The value of the selected tab

## ManiaScript API
All necessary methods regarding Tabs:
```javascript
declare Navigation = Material_Tabs_Values("Navi1");
// Navigation:
["Tab 1"=>"Tab 1", "tab2"=>"Tab 2", "tab3"=>"Tab three is wider", ...]
```
```javascript
Material_Tabs_Enabled("Navi1", 0); // True
Material_Tabs_Enabled("Navi1", 3); // False
Material_Tabs_Enabled("Navi1", 3, True);
```
```javascript
Material_Tabs_Selected("Navi1", 3); // True
Material_Tabs_Selected("Navi1"); // 3
// Will return -1 if no tab is selected
Material_Tabs_Id("Navi1"); // "tab3"
```
