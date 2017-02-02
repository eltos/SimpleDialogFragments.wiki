# SimpleCheckDialog

<img width="40%" align="right" src="https://github.com/eltos/SimpleDialogFragments/blob/master/wiki/simplecheckdialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*


A dialog with a checkbox.


### Available customizations

* **Checkbox label**  
```java .label(String title)```, `.label(int resId)`   
* **Checkbox initial state**  
`.check(boolean checked)`
* **Required flag**  
`.checkRequired(boolean required)`  
If set to true, the positive button will be disabled as long as the checkbox is not checked.

## Receiving results

The Bundle returned from this dialog will contain the following extras
```java
boolean CHECKED    // Weather the checkbox was finally checked
```