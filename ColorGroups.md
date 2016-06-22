This snippet shows how to remove empty `colorGroups`.

```js
var doc = app.activeDocument; // get the doc
var grp1 = doc.colorGroups.add('empty group'); // add a new group
var grp2 = doc.colorGroups.add('not empty group'); // add another
var col = doc.colors.add(); // create a color
grp2.colorGroupSwatches.add(col); // move the color to a group

// loop all groups and remove the empty ones
for (var i = doc.colorGroups.length - 1; i >= 0; i--) {
  if (doc.colorGroups[i].colorGroupSwatches.length === 0) {
    $.writeln('group "' + doc.colorGroups[i].name + '" is empty. removing it!');
    doc.colorGroups[i].remove();
  } else {
    $.writeln('this group is not empty');
  }
}
```
