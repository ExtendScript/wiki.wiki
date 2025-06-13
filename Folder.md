Select a folder and get the path from it. (or something else)

```js
var folder = Folder.selectDialog("Select a folder");
if (folder) {
	alert("You selected: " + folder.fsName);
}
```
