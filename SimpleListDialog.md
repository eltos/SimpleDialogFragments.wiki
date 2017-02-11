# CustomListDialog

*extends [CustomListDialog](CustomListDialog)*


<img width="40%" align="right" src="https://github.com/eltos/SimpleDialogFragments/blob/master/wiki/simplelistdialog.png"/>


A ListDialog that displays text items.

### Additional customizations


* **Labels**  
`.items(String[] labels)`  
`.items(Context context, int[] labelsResourceIds)`  
`.items(String[] labels, long[] ids)`  
Populate the list with the labels provided (either Strings or android resource ids). Optionally, an array of ids can be used to identify which labels were selected in `onResult`.  
* **Items**  
`items(ArrayList<? extends SimpleListItem> items)`  
Use a custom set of objects extending SimpleListItem and overwrite it's `getString()` and (optionally) `getId()` method.


## Receiving results

*See [CustomListDialog](CustomListDialog)*