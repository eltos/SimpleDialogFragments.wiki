# Time dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simpletimedialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleTimeDialog.html)|[Examples](#examples)|
|-|-|


A dialog providing a time picker

See also [SimpleDateDialog](SimpleDateDialog)


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage).


Additional methods are provided to set the initial time (`hour` and `minute`) etc.

Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleTimeDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
int hour = extras.getInt(SimpleTimeDialog.HOUR);
int minute = extras.getInt(SimpleTimeDialog.MINUTE);
```


## <a name="examples"></a>Examples


<table>


<tr><td>

```java
 SimpleTimeDialog.build()
                 .hour(12)
                 .minute(30)
                 .show(this);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simpletimedialog.png"/>
</td></tr>




</table>



