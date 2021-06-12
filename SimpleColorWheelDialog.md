# Color wheel

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplecolorwheeldialog.png"/>

*extends [CustomViewDialog](CustomViewDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorWheelDialog.html)*

A dialog with a stylish and intuitive HSV color picker

## Building dialogs

### Example
```java
SimpleColorWheelDialog.build()
                      .color(0xFFCF4747)
                      .alpha(true)
                      .show(Activity.this, COLOR_PICKER);
```

### Available customizations

* **Initial color**  
`.color(int color)`  
When defined, a second color pad showing the *old* color will be shown and the wheel will be initialised to this color.
* **Transparency**   
`alpha(boolean enabled)`  
Whether to allow for transparent colors. When enabled, a slider for the alpha value will be displayed.  

## Receiving results
See [Receiving results from SimpleDialog](https://github.com/eltos/SimpleDialogFragments/wiki/SimpleDialog#receiving-results).
The `extras` Bundle returned will contain the following keys:

```java
@ColorInt int color = extras.getInt(SimpleColorWheelDialog.COLOR);  // The color chosen
```
