If you're interested in seeing who sets the value of a field (eg. `X_C_Order#setAD_User_ID`), you will see that the setter is not always called.

It's better to set breakpoints in
- `de.metas.ui.web.window.model.DocumentField.setValue(Object, IDocumentChangesCollector)`
- `org.compiere.model.PO.set_Value(int, Object)`

And don't forget to set a breakpoint condition, for the column name/field you're interested in:
![Add Breakpoint](https://i.imgur.com/Fac0Tvu.png)