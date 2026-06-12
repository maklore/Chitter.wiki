### Hello and thank you for checking out Chitter!

Chitter is a text altering dialogue system.

By using [tags](https://github.com/maklore/Chitter/wiki/Modification-Tags) to alter how the text looks when drawn.
```gml
"Hello [colour : #ff0000]world.[]"
```
This will draw the text `world.` as red.

Once the text has been altered it will be sent to a queue system to be stored and retrieved later.

<br></br>

Chitter is set up in the way that it does not use the `.` accessor in the "traditional" way. 

You call `chitter()` and then use the `.` accessor.

This takes advantage of the autocomplete feature.

By typing `ch` or `chi` you can press `enter` and then type `.` and you get suggestions for which

method you wish to access. By hitting `enter` after typing `.` you get the `.add()` method.

Which will probably be the one used the most.

