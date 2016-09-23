Create a file and write to it. If the folder does not exists create it. (This is for Mac. Contributions for Windows are welcome. Actually the only thing to change is the path to the desktop. Does windows have a shortcut like the `~` on unix systems?).  

```js
// Folder.desctop A Folder object for the folder that contains the user’s desktop. Read only.
var myFolder = Folder(Folder.desktop.absoluteURI + '/testing'); 
if(myFolder.exists !== true){
    myFolder.create();
    }
var f = new File (myFolder.absoluteURI + '/file.txt');
f.open('w');
f.write('test');
f.close();
```