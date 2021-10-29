# Color wheel

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolorwheeldialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorWheelDialog.html)|[Examples](#examples)|
|-|-|


A dialog with a stylish and intuitive HSV color picker.


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage).

Additional methods are provided to specify the initial color (`color`), whether an alpha channel is allowed (`alpha`), whether to show the hex text input (`hideHexInput​`) etc.
Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorWheelDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
@ColorInt int color = extras.getInt(SimpleColorWheelDialog.COLOR);  // The color chosen
```


## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimpleColorWheelDialog.build()
                      .color(0x80e9a11d)
                      .alpha(true)
                      .show(this, COLOR_DIALOG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolorwheeldialog.png"/>
</td></tr>




<tr><td>

```java
SimpleColorWheelDialog.build()
                      .color(0xFFCF4747)
                      .alpha(false)
                      .hideHexInput(true)
                      .show(this, COLOR_DIALOG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecolorwheeldialog_noalpha.png"/>
</td></tr>


</table>



