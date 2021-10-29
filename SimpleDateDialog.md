# Date dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simpledatedialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleDateDialog.html)|[Examples](#examples)|
|-|-|


A dialog providing a date picker.

See also [SimpleTimeDialog](SimpleTimeDialog)


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage).




Additional methods are provided to set the initial date (`date`), allowed range (`minDate` and `maxDate`) etc.

Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleDateDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
long dateMillis = extras.getLong(SimpleDateDialog.DATE);
```


## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimpleDateDialog.build()
                .date(1577833200000L)
                .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simpledatedialog.png"/>
</td></tr>




<tr><td>

```java
SimpleDateDialog.build()
                .minDate(1578610800000L)
                .maxDate(1579474800000L)
                .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simpledatedialog_range.png"/>
</td></tr>


</table>



