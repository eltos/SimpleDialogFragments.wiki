# Color palette picker

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog.png"/>

*extends [CustomListDialog](CustomListDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorDialog.html)|[Examples](#examples)|
|-|-|


A dialog that can be used to choose a color from a pallet. It also allows to pick a custom color using the [SimpleColorWheelDialog](SimpleColorWheelDialog).


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage) and [CustomListDialog](CustomListDialog#usage).

Additional methods are provided to specify the color pallet (`colors`), the initial color (`colorPreset`), whether a field for custom colors is shown (`allowCustom`), the selection mode (`choiceMode`, see [CustomListDialog](CustomListDialog)), the color field style (`showOutline`) etc.
Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorDialog.html#method.summary)** for a comprehensive documentation of these methods.

The dialog provides a number of predefined color palettes:

| `SimpleColorDialog.MATERIAL_COLOR_PALLET` | `SimpleColorDialog.MATERIAL_COLOR_PALLET_LIGHT` | `SimpleColorDialog.MATERIAL_COLOR_PALLET_DARK` | `SimpleColorDialog.BEIGE_COLOR_PALLET` | `SimpleColorDialog.COLORFUL_COLOR_PALLET`
|-|-|-|-|-|
|<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_material_color_pallet.png"/>|<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_material_color_pallet_light.png"/>|<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_material_color_pallet_dark.png"/>|<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_beige_color_pallet.png"/>|<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_colorful_color_pallet.png"/>


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results) and [CustomListDialog](CustomListDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
@ColorInt int color = extras.getInt(SimpleColorDialog.COLOR);  // The color chosen 
int[] colors = extras.getIntArray(SimpleColorDialog.COLORS);   // Colors chosen if multi select was enabled
```

## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimpleColorDialog.build()
                 .title(R.string.pick_a_color)
                 .allowCustom(true)
                 .colorPreset(0xff009688)
                 .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog.png"/>
</td></tr>




<tr><td>

```java
SimpleColorDialog.build()
                 .title(R.string.pick_a_color)
                 .choiceMode(CustomListDialog.MULTI_CHOICE)
                 .colors(this, SimpleColorDialog.COLORFUL_COLOR_PALLET)
                 .choiceIdPreset(new long[]{0xfffff78c, 0xff00ff61, 0xff1d7fb9})
                 .choiceMin(2).choiceMax(5)
                 .allowCustom(true)
                 .showOutline(SimpleColorDialog.AUTO)
                 .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolordialog_multichoice.png"/>
</td></tr>


</table>



