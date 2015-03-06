**Note:** It only works with manialink version 2 at the moment!
![Image of the switches](img/material_switch.jpg)

# Usage
Requires [Material_Base.Script.txt](Material_Base).

## Required Markup
For each switch you have to create the following elements:
```xml
<frame id="Material_Switch_SomeName" posn="0 0 0" >
	<quad class="Material_Switch_Background" scriptevents="1" />
	<quad class="Material_Switch_Handle" />
</frame>
```
On the frame itself you can use `data-enabled="true|false"` to enable or disable the switch by default, `data-color="RGB|RRGGBB"` to use another accent color for this particular switch or `data-active="true|false"` to activate the switch by default.  

## Required ManiaScript
To initialize the switch simply call
```javascript
Material_Switch_Create("Material_Switch_SomeName");
```
**Alternatively** you can just add the class `Material_Switch` to the frame  and it will initialize the switch automatically.

## Eventhandling
Switches throw the event
* MATERIAL_EVENT_SWITCH_CHANGED (Called on flipping the switch)

After the Material eventloop you can iterate over the array `Material_PendingEvents`. Each "Event" is an associative array and contains
* Type, which you can compared to the constants above,
* Time, which is the `Now` value on event triggering
* Special values:

**MATERIAL_EVENT_SWITCH_CHANGED**
* ControlId: The Id of the switch frame
* Value: The value of the switch ("True"|"False")

## ManiaScript API
All necessary methods to access/modify the switch:
```javascript
Material_Switch_Active("Material_Switch_SomeName", True);
// Note that this will not send a MATERIAL_EVENT_SWITCH_CHANGED event!
// Get the switch state
declare Boolean IsActive = Material_Switch_Active("Material_Switch_SomeName");

// With animation and event
Material_Switch_Change("Material_Switch_SomeName");
```

```javascript
Material_Switch_Enabled("Material_Switch_SomeName", True);
Material_Switch_Enable("Material_Switch_SomeName");
Material_Switch_Disable("Material_Switch_SomeName");
// Get the switch state
declare Boolean IsEnabled = Material_Switch_Enabled("Material_Switch_SomeName");
```

```javascript
// Set a different accent color for this switch
Material_Switch_SetColor("Material_Switch_SomeName", TextLib::ToColor("D84315"));
// Reset the accent color for this switch
Material_Switch_SetColor("Material_Switch_SomeName", Null);
```
