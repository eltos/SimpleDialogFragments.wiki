# Dialogs with custom views

*extends [SimpleDialog](SimpleDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/index.html?eltos/simpledialogfragment/CustomViewDialog.html)*

Extend this class to create a dialog with a custom view.

### Requirements
It is strongly recommended to create a TAG field which will be used as a default tag for receiving results:
```java
public static final String TAG = "YourTag";
```

If you want to use the builder, make sure to overwrite the `.build()` function:
```java
public static MyDialog build() {
    return new MyDialog();
}
```

### Inflate view

```java
protected abstract View onCreateContentView(Bundle savedInstanceState)
```

Inflate, setup and return your custom view here.  
For inflating, use one of the provided `inflate(...)` functions to make sure custom theme attributes are applied correctly. 


### Providing results

```java
protected Bundle onResult(int which)
```

Overwrite this method to return a Bundle that will be merged into the results returned by `OnDialogResultListener.onResult`.

### Various
```java
protected void onDialogShown()
```
Overwrite this method to take action once the dialog is shown such as settings the initial state of the positive button (see below) or an input focus.

```java
protected boolean acceptsPositiveButtonPress()
```
Overwrite and return false from this function if you don't want the dialog to be closed yet, for example due to an invalid user input.

```java
protected void pressPositiveButton()
```
Simulates a positive button press e.g. due to an IME action.

```java
protected void setPositiveButtonEnabled(boolean enabled)
protected void setNegativeButtonEnabled(boolean enabled)
protected void setNeutralButtonEnabled(boolean enabled)
```
En-/disables the respective button.

    
### Examples
For exemplary use have a look at the following dialogs (which extend `CustomViewDialog`):
- [SimpleCheckDialog](SimpleCheckDialog) ([source code](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/src/main/java/eltos/simpledialogfragment/SimpleCheckDialog.java))
- [SimpleImageDialog](SimpleImageDialog) ([source code](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/src/main/java/eltos/simpledialogfragment/SimpleImageDialog.java))
- [SimpleColorWheelDialog](SimpleColorWheelDialog) ([source code](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/src/main/java/eltos/simpledialogfragment/color/SimpleColorWheelDialog.java))
- [SimpleFormDialog](SimpleFormDialog) ([source code](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/src/main/java/eltos/simpledialogfragment/form/SimpleFormDialog.java))
- [SimpleProgressDialog](SimpleProgressDialog) ([source code](https://github.com/eltos/SimpleDialogFragments/blob/main/simpledialogfragments/src/main/java/eltos/simpledialogfragment/SimpleProgressDialog.java))
- ...