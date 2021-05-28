# Color wheel

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplecolorwheeldialog.png"/>

*extends [CustomViewDialog](CustomViewDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/index.html?eltos/simpledialogfragment/color/SimpleColorWheelDialog.html)*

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
When defined, an second color pad showing the *old* color will be shown and the wheel will be initialised to this color.
* **Transparency**   
`alpha(boolean enabled)`  
Weather or not to allow for transparent colors. When enabled, a slider for the alpha value will be displayed.  
