# Color palette picker

*extends [CustomListDialog](CustomListDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorDialog.html)*

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplecolordialog.png"/>

A Dialog that can be used to chose a color from a pallet. Also allows for custom colors using the ColorWheelDialog
  

### Example
```java
SimpleColorDialog.build()
                 .title(R.string.pick_a_color)
                 .colorPreset(color)
                 .allowCustom(true)
                 .show(this, COLOR_DIALOG);
```


### Available customizations

* **Color pallet**  
`.colors(Context context, @ArrayRes int colorArrayRes)`  
`.colors(@ColorInt int[] colors)`  
*Predefined pallets:*  
 - `MATERIAL_COLOR_PALLET` (Default if unspecified)
 - `MATERIAL_COLOR_PALLET_LIGHT`
 - `MATERIAL_COLOR_PALLET_DARK`
 - `BEIGE_COLOR_PALLET`
* **Initial selected color**  
`.colorPreset(@ColorInt int color)`
* **Allow custom**  
`.allowCustom(boolean allow)`  


## Receiving results
See [Receiving results from SimpleDialog](https://github.com/eltos/SimpleDialogFragments/wiki/SimpleDialog#receiving-results).
The `extras` Bundle returned will contain the following keys:

```java
@ColorInt int COLOR    // The color chosen
```
