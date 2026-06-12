(WORK IN PROGRESS)

# Installation

* Go to [latest release](https://github.com/maklore/Chitter/releases/latest)* and download the `Chitter_v*.yymps`.
> *Nothing is released yet.....
* Import `Chitter_v*.yymps` as a local package.
> ADD IMAGES HERE.

## Setup
It is recommended to use a persistent object created game initialisation for `.initialise()`.

### Create Event
```gml
Chitter().initialise(fontAsset, colour);
```

### Draw GUI Event
```gml
Chitter().draw(x, y);
```
> Replace the values with your own.

> Draw should only be in one object in the room.
## Adding

When adding it is highly recommended to use the create event of an object, 

as it will add the modified text to a queue with set ID for storing.

```gml
Chitter().add("ID", "Talker", "String")
```

> See modification [tag](https://github.com/maklore/Chitter/wiki/Modification-Tags) page for a list of tags.

## Retrieving

To retrieve the queued string and send it to draw, it is recommended to use some sort of trigger.
```gml
if keyboard_check_pressed(vk_space) {
    Chitter().next("ID");
}
```

Now you are ready to start using Chitter!
> Documentation page has more in depth information.

