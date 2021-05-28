# List single- and multi-choice dialog

*extends [CustomListDialog](CustomListDialog), [Full API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/index.html?eltos/simpledialogfragment/list/SimpleListDialog.html)*


<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/media/simplelistdialog.png"/>


A ListDialog that displays text items.
Single choice, direct single choice and multi choice are supported

## Building dialogs

### Example
```java
CustomListDialog.build()
                .title(R.string.select_one)
                .items(context, new int[]{R.string.choiceA, R.string.choiceB, R.string.choiceC})
                .choiceMode(SINGLE_CHOICE)
                .show(Activity.this, DIALOG_1);
```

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


## Receiving results

Additionally to the results of the [CustomListDialog](CustomListDialog#receiving-results), these are returned:

```java
ArrayList<String> SELECTED_LABELS       // Selected Labels (except in `NO_CHOICE`-mode)
           String SELECTED_SINGLE_LABEL // Selected Label (only for `SINGLE_CHOICE`- and `SINGLE_CHOICE_DIRECT`-mode)
```

