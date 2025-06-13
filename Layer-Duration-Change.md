How to change the duration of a layer?  
The thing is not that easy. Layers like solids don't have a duration you can set. But you can set their `inPoint` and `outPoint`. Other layers like a comp need to be changed at their source. See the code below on how to do that.  



```js
var comp = app.project.activeItem;
if (comp && comp instanceof CompItem) {
	var layer = comp.selectedLayers[0];
	if (layer) {
		layer.outPoint = comp.time + 2;
	}
}
```

