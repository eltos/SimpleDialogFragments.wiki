The primary use case for fullscreen dialogs are dialogs with a lot of content, or those that require keyboard input. In these cases, a basic dialog can quickly become confusing. This is especially true for Material 3 themes which have a lot of blank space around the dialogs. Fullscreen dialogs are described in the [Material3 Design Guide](https://m3.material.io/components/dialogs/overview).

A basic dialog can be turned into a fullscreen dialog by adding a single line:  
[API Reference](https://eltos.github.io/SimpleDialogFragments/javadoc/eltos/simpledialogfragment/SimpleDialog.html#fullscreen(boolean))
```java
SimpleFormDialog.buildLogin("user", "password")
        .fullscreen() // <-- add this line
        .msg("Please login to continue")
        .show(this, "login_dialog_tag");
```




| Basic dialog | Fullscreen dialog |
|-|-|
|![grafik](https://github.com/eltos/SimpleDialogFragments/assets/19860638/f63fbc01-03cb-46a4-ae4f-6346432818c2)|![grafik](https://github.com/eltos/SimpleDialogFragments/assets/19860638/329ea7e2-7435-4926-adeb-aa5b5fe729e9)
|![grafik](https://github.com/eltos/SimpleDialogFragments/assets/19860638/3d2efcf7-9c2a-42a1-96cc-0ef33c4fad19)|![grafik](https://github.com/eltos/SimpleDialogFragments/assets/19860638/16ed6379-3176-4da8-8dfd-fc981a5e64e1)
