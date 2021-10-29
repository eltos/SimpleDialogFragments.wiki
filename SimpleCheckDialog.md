# CheckBox dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecheckdialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleCheckDialog.html)|[Examples](#examples)|
|-|-|


A dialog with a single checkbox.

If multiple check boxes are required consider using a [SimpleListDialog](SimpleListDialog) or a [SimpleFormDialog](SimpleFormDialog) instead.


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage).

Additional methods are provided to adjust the checkbox label (`label`), it's initial state (`check`), whether the check is required to press the positive button (`checkRequired`) etc.
Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleCheckDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
boolean checked = extras.getBoolean(SimpleCheckDialog.CHECKED);    // If the checkbox was checked
```


## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimpleCheckDialog.build()
                 .title("Accept?")
                 .msg("Please accept to continue.")
                 .label("Accept")
                 .check(true)
                 .checkRequired(true)
                 .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecheckdialog.png"/>
</td></tr>




<tr><td>

```java
SimpleCheckDialog.build()
                 .title(R.string.terms_title)
                 .msgHtml(R.string.terms_and_conditions_html_styled)
                 .label(R.string.terms_accept)
                 .checkRequired(true)
                 .pos(R.string.accept)
                 .neg(R.string.decline)
                 .cancelable(false)
                 .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplecheckdialog_terms.png"/>
</td></tr>


</table>



