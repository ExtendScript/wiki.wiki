## Create Groups  

This shows how to add a group.

```js
var doc = app.activeDocument;
var page = doc.pages[0];
var tf1 = page.textFrames.add({geometricBounds:[0,0,100,100]});
tf1.contents = "Hello";
var tf2 = page.textFrames.add({geometricBounds:[0,100,100,200]});
tf2.contents = "World";
var group = page.groups.add([tf1, tf2]);
```

## Find Groups
Here you can see how to find groups in a document.  

```js
var doc = app.activeDocument;
var page = doc.pages[0];
var groups = page.groups;
for (var i = 0; i < groups.length; i++) {
	$.writeln(groups[i].name);
}
```

This was written for this [stackoverflow](http://stackoverflow.com/questions/17685388/selecting-textframes-inside-of-a-group-in-indesign-cs6) question.

```js
var doc = app.activeDocument;
var page = doc.pages[0];
var groups = page.groups;
for (var i = 0; i < groups.length; i++) {
	var group = groups[i];
	for (var j = 0; j < group.allPageItems.length; j++) {
		var item = group.allPageItems[j];
		if (item instanceof TextFrame) {
			$.writeln(item.contents);
		}
	}
}
```
