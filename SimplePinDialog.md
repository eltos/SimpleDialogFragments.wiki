# Pin dialog

<img width="40%" align="right" src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplepindialog.png"/>

*extends [CustomViewDialog](CustomViewDialog)*  

|[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/input/SimplePinDialog.html)|[Examples](#examples)|
|-|-|


A dialog asking for a pin.


## <a name="usage"></a>Usage

For general usage see [SimpleDialog](SimpleDialog#usage).




Additional methods are provided to set the length (`length`) or expected pin to validate (`pin`).

Please refer to the **[API reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/input/SimplePinDialog.html#method.summary)** for a comprehensive documentation of these methods.


## <a name="receiving-results"></a>Receiving results

For general usage see [SimpleDialog](SimpleDialog#receiving-results).

The `extras` Bundle returned will contain the following additional keys:

```java
String pin = extras.getString(SimplePinDialog.PIN);
```


## <a name="examples"></a>Examples


<table>


<tr><td>

```java
SimplePinDialog.build()
               .length(4)
               .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplepindialog.png"/>
</td></tr>




<tr><td>

```java

SimplePinDialog.build()
               .pin("123456")
               .show(this, DIALOG_TAG);
```

</td><td>
<img src="https://raw.githubusercontent.com/wiki/eltos/SimpleDialogFragments/screenshots/simplepindialog_verify.png"/>
</td></tr>


</table>



