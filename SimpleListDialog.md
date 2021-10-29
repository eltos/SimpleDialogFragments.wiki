# List single- and multi-choice dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplelistdialog.png"/>

*extends [CustomListDialog](CustomListDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/list/SimpleListDialog.html)|[Examples](#examples)|
|-|-|



A ListDialog that displays simple text items.
Single choice, direct single choice and multi choice are supported as well as different or custom layout.


## <a name="usage"></a>Usage

For general usage see [CustomListDialog](CustomListDialog#usage) which provides choice modes, presets, filter etc.

Items can be provided by using any of
- `.items(String[] labels)`  
- `.items(Context context, @ArrayRes int labelArrayResourceIds)`  
- `.items(Context context, int[] labelsResourceIds)`  
- `.items(String[] labels, long[] ids)`  
- `items(ArrayList<? extends SimpleListItem> items)`  
The optional array of ids can be used to identify which labels were selected in `onResult` by id (rather than by index).
You can also use a custom set of objects extending SimpleListItem and customize it's `getString()` and (optionally) `getId()` method.

The item layout can be adjusted by using `layout(int layout)`.
The following presets are available:
- `LAYOUT_AUTO` (default, an appropriate layout is chosen automatically based on choice mode and preset)
- `LAYOUT_PLAIN`
- `LAYOUT_SINGLE_CHOICE` (radio button)
- `LAYOUT_MULTI_CHOICE` (check boxes)
- `LAYOUT_ACTION` (arrows)
When using a custom layout resource, a TextView with id `android.R.id#text1` is required.


Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/color/SimpleColorDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [CustomListDialog](CustomListDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
// Only for `SINGLE_CHOICE`- and `SINGLE_CHOICE_DIRECT`-modes:
String label = extras.getString(SimpleListDialog.SELECTED_SINGLE_LABEL);
long id = extras.getLong(SimpleListDialog.SELECTED_SINGLE_ID);  // derived from CustomListDialog

// For all modes except `NO_CHOICE`:
ArrayList<String> labels = extras.getStringArrayList(SimpleListDialog.SELECTED_LABELS);
long[] ids = extras.getLongArray(SimpleListDialog.SELECTED_IDS); // derived from CustomListDialog
```

## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimpleListDialog.build()
                .title(R.string.select_one)
                .items(this, new int[]{R.string.choice_A, 
                                       R.string.choice_B,
                                       R.string.choice_C})
                .choiceMode(SimpleListDialog.SINGLE_CHOICE)
                .choiceIdPreset(R.string.choice_B)
                .show(this);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplelistdialog.png"/>
</td></tr>




<tr><td>

```java
SimpleListDialog.build()
                .title(R.string.select_up_to_5)
                .choiceMode(SimpleListDialog.MULTI_CHOICE)
                .choiceMin(1)
                .choiceMax(5)
                .items(getBaseContext(), R.array.activites)
                .filterable(true)
                .show(this, CHOICE_DIALOG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplelistdialog_multichoice.png"/>
</td></tr>


<tr><td>

```java
SimpleListDialog.build()
                .title(R.string.select_one)
                .choiceMode(SimpleListDialog.SINGLE_CHOICE_DIRECT)
                .layout(SimpleListDialog.LAYOUT_ACTION)
                .items(getBaseContext(), R.array.settings)
                .show(this, CHOICE_DIALOG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplelistdialog_actions.png"/>
</td></tr>


<tr><td>

```java
SimpleListDialog.build()
                .title(R.string.select_one)
                .choiceMode(SimpleListDialog.SINGLE_CHOICE_DIRECT)
                .layout(SimpleListDialog.LAYOUT_ACTION)
                .items(getBaseContext(), R.array.countries)
                .filterable(true, true)
                .show(this, CHOICE_DIALOG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplelistdialog_filter.png"/>
</td></tr>







</table>


