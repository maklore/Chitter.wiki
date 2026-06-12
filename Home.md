_**Hi and welcome!**_

Chitter is a text altering dialogue system that focuses on using [tags](https://github.com/maklore/Chitter/wiki/Modification-Tags) to alter how the text looks when drawn.

Like so:
```gml
chitter().add("0", "Maklore", "Hello [colour : #ff0000]world.[]"
```
This will draw the text `world.` as red.

Once the text has been altered it will be sent to a queue system to be stored and retrieved later.

As you have maybe noticed, Chitter does not use the `.` accessor in the "traditional" struct way.

You call `chitter()` and then use the `.` accessor.

By taking advantage of the autocomplete feature, you can begin typing `ch` or `chi` and then you 

can press `enter` and then type `.` and you will get suggestions for which method you wish to access. 

Though by hitting `enter` after typing `.` you get the `.add()` method.

Which will probably be the one used the most.

