This script creates radiobuttons with (de)selection animations and events.

**Note:** It only works with manialink version 2 at the moment!  
![Image of the radiobuttons](img/material_radiobutton.jpg)

# Usage
Requires [Material_Base.Script.txt](Material_Base).

## Required Markup
Every Radiobutton is just a quad like this:
```xml
<quad class="Material_Radiobutton"
      id="Radiobutton1"
      posn="-100 50 0"
      data-group="radiogroup1"
      data-value="Some Option"
      data-selected="false"
      data-enabled="true"
      data-color="rgb"
      scriptevents="1"
      />

<quad class="Material_Radiobutton_Selector" />
```
Note that `data-value`, `data-selected`, `data-color` and `data-enabled` optional arguments are. However don't forget the `scriptevents="1"`! Many methods and returned values rely on the `id` so you might want to add it to identify your events. In the same way `data-value` might be interesting if you don't want to iterate over your radiobuttons and see which one is selected ;)

Each radiogroup needs one quad available that will be found with the class `Material_Radiobutton_Selector`. It does not need any further attributes.

You can add a handle for a radiobutton like that:
```xml
<label class="Material_Radiobutton_Label"
       data-for="Radiobutton1"
       text="Click me"
       scriptevents="1" />
```
The important things are the `class`-value and the `data-for`-value which has to be the ControlId of the respective radiobutton.
Note that this control does not have to be a label as long as the mentioned attributes are given.

## Eventhandling
Radiobuttons throw three kinds of events:
* MATERIAL_EVENT_RADIOBUTTON_CLICKED (Called when an inactive radiobutton or it's handle is clicked)
* MATERIAL_EVENT_RADIOBUTTON_DESELECT (Called after the deselection animation finished)
* MATERIAL_EVENT_RADIOBUTTON_SELECT (Called after the selection animation finished)

After the Material eventloop you can iterate over the array `Material_PendingEvents`. Each "Event" is an associative array and contains
* Type, which you can compared to the constants above,
* Time, which is the `Now` value on event triggering
* Special values:

**MATERIAL_EVENT_RADIOBUTTON_CLICKED**
* ControlId: The Id of the clicked radiobutton
* Group: The button's radiogroup

**MATERIAL_EVENT_RADIOBUTTON_DESELECT**
* ControlId: The Id of the deselected radiobutton - if the quad had one
* Group: The button's radiogroup

**MATERIAL_EVENT_RADIOBUTTON_SELECT**
* ControlId: The Id of the input frame
* Group: The button's radiogroup
* Value: The value of the radiobutton

## ManiaScript API
All necessary methods regarding Radiobuttons:
```javascript
Material_Radiobutton_Enabled((MyRadiobutton as CMlQuad)); // Boolean
Material_Radiobutton_Enabled((MyRadiobutton as CMlQuad), True);
```
```javascript
Material_Radiobutton_Selected((MyRadiobutton as CMlQuad)); // Boolean

Material_Radiobutton_Select((MyRadiobutton as CMlQuad));
// Note that this will not fire an event!

// Start selection manually: (With animation and events)
Material_Radiobutton_StartAnimation(_Material_Radiobutton_Selected["radiogroup1"], (SomeOtherRadiobutton as CMlQuad));
// This is not recommended as you might get illegal offset errors!
```
```javascript
Material_Radiobutton_Value("radiogroup1");
// Returns the currently selected radiobutton's value
```
```javascript
Material_Radiobutton_SetColor((MyRadiobutton as CMlQuad), TextLib::ToColor("D84315"));
// Reset the color
Material_Radiobutton_SetColor((MyRadiobutton as CMlQuad), Null);
```
