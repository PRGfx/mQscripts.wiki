Provides basic functions and variables used by other UI elements.

## Math
```javascript
_Material_Math_Max(_Arg1) // Vec2, Vec3, Int3
_Material_Math_Max(_Arg1, _Arg2) // Real, Integer
_Material_Math_Max(_Arg1, _Arg2, _Arg3) // Real, Integer
// Same for _Material_Math_Min
_Material_Math_Boundaries(_Value, _Min, _Max) // Real, Integer

_Material_Math_Mod(Real _Arg1, Integer _Mod) // Modulo for Real values, _Mod being Integer
```

## Color
Color modification
```javascript
_Material_Color_Boundarize(Vec3 _Color) // Puts each component in [0., 1.]

Material_Color_Darken(Vec3 _RGB, Real _Amount) // Darkens a rgb color
Material_Color_Lighten(Vec3 _RGB, Real _Amount) // Lightens a rgb color
```
Color palettes (See http://www.google.com/design/spec/style/color.html#color-color-palette)
```javascript
// Material_Color_Palette(Text _Name, Integer _Step)
log(Material_Color_Palette("Red", 500)); // #F44336
// Steps > 900 would be 1000, 1100, ...

// Use Material_Color_PaletteVec with the same arguments to get a color vector
```
Color Scheme
```javascript
Material_ColorAccent();
Material_ColorAccent(Vec3 _Color);
Material_ColorPrimary();
Material_ColorPrimary(Vec3 _Color);
Material_ColorPrimaryDark();
Material_ColorPrimaryDark(Vec3 _Color);
```
These colors can be used by different UI elements.

## Event Handling
Each gameloop you can iterate over `Material_PendingEvents` and catch custom events. These are `Text[Text]` Arrays with a field `Type`, `Time` and maybe others.

## Gameloop
You will have to define and call this function:
```javascript
Void Material_EventLoop() {
	Material_PendingEvents = Text[Text][];
	foreach (Event in PendingEvents) {
		+++Material_EventLoop+++
	}
	+++Material_AnimationLoop+++
}
```
Or you include that code in your own. Note that the variable name `Event` is expectet!