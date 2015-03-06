**Note:** It only works with manialink version 2 at the moment!
![](img/material_input_layout.jpg)
![](img/material_input_disabled.jpg)
# Usage
Requires [Material_Base.Script.txt](Material_Base).

## Required Markup
Paste this line once in your Manialink:
```xml
<quad id="Material_Inputs_Overlay" sizen="320 180" posn="-160 90 74" hidden="1" scriptevents="1" bgcolor="0000" />
```
Then for each input you have to create the following elements:
```xml
<frame id="Material_Input_SomeName" data-enabled="false" data-color="E65100" >
	<entry sizen="60 2" focusareacolor1="0000" focusareacolor2="0004" textsize="2" textcolor="000" scriptevents="1"/>
	<label class="Material_Input_Placeholder"/>
	<label class="Material_Input_Hint"/>
	<quad class="Material_Input_Line"/>
	<quad class="Material_Input_Overlay" scriptevents="1"/>
</frame>
```
The elements `Material_Input_Placeholder` and `Material_Input_Hint` are optional.  
* The placeholder label is a text displayed when no text is input and should tell what the input expects.
* The hint label is displayed below the input when it is focussed.
* The styling of the entry as above is optional but recommended. All other elements will be formatted according to the default style above. (Entries can't be formatted in ManiaScript.) Optionally you can use a `<textedit>`

On the frame itself you can use `data-enabled="true|false"` to enable or disable the input by default, `data-color="RGB|RRGGBB"` to use another accent color for this particular input.  

## Required ManiaScript
To initialize the input simply call
```javascript
Material_Input_Create("Material_Input_SomeName");
```
**Alternatively** you can just add the class `Material_Input` to the frame with the input and it will initialize the input automatically.

## Eventhandling
Inputs throw three kinds of events:
* MATERIAL_EVENT_INPUT_FOCUS (Called on clicking the input)
* MATERIAL_EVENT_INPUT_BLUR (Called on leaving the input - via click or submit)
* MATERIAL_EVENT_INPUT_CHANGE (Called when the value has been changed)

After the Material eventloop you can iterate over the array `Material_PendingEvents`. Each "Event" is an associative array and contains
* Type, which you can compared to the constants above,
* Time, which is the `Now` value on event triggering
* Special values:

**MATERIAL_EVENT_INPUT_FOCUS**
* ControlId: The Id of the input frame

**MATERIAL_EVENT_INPUT_BLUR**
* ControlId: The Id of the input frame

**MATERIAL_EVENT_INPUT_CHANGE**
* ControlId: The Id of the input frame
* Value: The value of the input

## ManiaScript API
All necessary methods to access/modify the input:
```javascript
Material_Input_Enable("Material_Input_SomeName");
Material_Input_Disable("Material_Input_SomeName");
// Get the enabled state
declare Boolean IsEnabled = Material_Input_Enabled("Material_Input_SomeName");
```

```javascript
// Focus or leave the input (not public methods since it is not really necessary)
_Material_Input_Focus("Material_Input_SomeName");
_Material_Input_Blur();
```

```javascript
// Get the current value
Material_Input_Value("Material_Input_SomeName");
// Set a value
Material_Input_Value("Material_Input_SomeName", "some value");
```

```javascript
// Set a different accent color for this input
// Note that it has to be refocussed to take effect
Material_Input_SetColor("Material_Input_SomeName", TextLib::ToColor("D84315"));
// Reset the accent color for this input
Material_Input_SetColor("Material_Input_SomeName", Null);
```

```javascript
// Get the current placeholder value
Material_Input_PlaceholderValue("Material_Input_SomeName");
// Set a value for the placeholder
Material_Input_PlaceholderValue("Material_Input_SomeName", "some value");
```

```javascript
// Get the current hint value
Material_Input_HintValue("Material_Input_SomeName");
// Set a value for the hint
// Note that a hint xml element has to exist!
Material_Input_HintValue("Material_Input_SomeName", "some value");
```
