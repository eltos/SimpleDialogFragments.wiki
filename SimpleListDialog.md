# List single- and multi-choice dialog

*extends [CustomListDialog](CustomListDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/list/SimpleListDialog.html)*


<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplelistdialog.png"/>


A ListDialog that displays text items.
Single choice, direct single choice and multi choice are supported

## Building dialogs

### Example
```java
SimpleListDialog.build()
                .title(R.string.select_one)
                .items(context, new int[]{R.string.choiceA, R.string.choiceB, R.string.choiceC})
                .choiceMode(SimpleListDialog.SINGLE_CHOICE) // or SimpleListDialog.SINGLE_CHOICE_DIRECT or SimpleListDialog.MULTI_CHOICE
                .choicePreset(1)
                .choiceMin(1).choiceMax(5) // useful to limit multi choice number
                .filterable(true) // to show text search field
                .show(Activity.this, DIALOG_1);
```

_More examples in the demo app._

### Customizations

All of [CustomListDialog](CustomListDialog#available-customizations) plus:


* **Labels**  
`.items(String[] labels)`  
`.items(Context context, @ArrayRes int labelArrayResourceIds)`  
`.items(Context context, int[] labelsResourceIds)`  
`.items(String[] labels, long[] ids)`  
Populate the list with the labels provided (either Strings or android resource ids). Optionally, an array of ids can be used to identify which labels were selected in `onResult`.  
* **Items**  
`items(ArrayList<? extends SimpleListItem> items)`  
Use a custom set of objects extending SimpleListItem and overwrite it's `getString()` and (optionally) `getId()` method.
* **Layout**
`layout(int layout)`  
Customize the item layout (one of the many presets available or a custom layout resource). By default, an appropriate layout is chosen automatically based on choice mode (single/multi) and preset.


## Receiving results
See [Receiving results from SimpleDialog](https://github.com/eltos/SimpleDialogFragments/wiki/SimpleDialog#receiving-results).
The `extras` Bundle returned will contain the keys for each field as specified when the dialog was created. i.e.:

```java
// Selected IDs or labels (except in `NO_CHOICE`-mode)
ArrayList<String> labels = extras.getStringArrayList(SimpleListDialog.SELECTED_LABELS);
long[] ids = extras.getLongArray(SimpleListDialog.SELECTED_IDS); // derived from CustomListDialog

// Selected ID or label (only for `SINGLE_CHOICE`- and `SINGLE_CHOICE_DIRECT`-mode)
String label = extras.getString(SimpleListDialog.SELECTED_SINGLE_LABEL);
long id = extras.getLong(SimpleListDialog.SELECTED_SINGLE_ID);  // derived from CustomListDialog
```

