To find all locked pageItems you can loop through all pages. Let's make them magenta.  

```js
function main () {
  var doc = app.activeDocument;
  for(var i = 0; i < doc.pages.length; i++) {
    $.writeln('\'I\'m on page ' + i);
    var page = doc.pages[i];
    for(var j = 0; j < page.pageItems.length; j++) {
      var item = page.pageItems[j];
      if(item.locked === true) {
      // do something to the page item so you can
      // find it visually
        $.writeln('found a locked item');
        item.fillColor = doc.swatches[5]; // normally it is
      }
    }
  }
}
main();
```

If you quickly need to unlock everything you can run this command:  


    app.activeDocument.allPageItems.everyItem().locked = false;

If you want to do this in masterSpreads run this command:  

    app.activeDocument.masterSpreads.everyItem().pages.everyItem().pageItems.everyItem().locked = false;

[Written for graphicdesign.stackexchange.com "layers-In InDesign how can you script to detect a locked object?"](http://graphicdesign.stackexchange.com/questions/86461/in-indesign-how-can-you-script-to-detect-a-locked-object)

[layers-In InDesign how can you script to detect a locked object?](http://graphicdesign.stackexchange.com/questions/86461/in-indesign-how-can-you-script-to-detect-a-locked-objec)
