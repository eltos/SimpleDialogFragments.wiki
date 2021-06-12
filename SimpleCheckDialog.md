# CheckBox dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplecheckdialog.png"/>

*extends [CustomViewDialog](CustomViewDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleCheckDialog.html)*


A dialog with a checkbox.


## Building dialogs

### Example
```java
SimpleCheckDialog.build()
            .title(R.string.terms_and_conditions)
            .msgHtml(R.string.terms_text_html)
            .label(R.string.read_and_accepted)
            .checkRequired(true)
            .pos(R.string.accept)
            .neut()
            .cancelable(false)
            .show(Activity.this, TERMS_DIALOG);
```


### Available customizations

* **Checkbox label**  
```java .label(String title)```, `.label(int resId)`   
* **Checkbox initial state**  
`.check(boolean checked)`
* **Required flag**  
`.checkRequired(boolean required)`  
If set to true, the positive button will be disabled as long as the checkbox is not checked.

## Receiving results
See [Receiving results from SimpleDialog](https://github.com/eltos/SimpleDialogFragments/wiki/SimpleDialog#receiving-results).
The `extras` Bundle returned will contain the following keys:

```java
boolean checked = extras.getBoolean(CHECKED);    // If the checkbox was checked
```
