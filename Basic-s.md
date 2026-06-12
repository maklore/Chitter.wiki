(WORK IN PROGRESS)

# Installation

* Go to [latest release](https://github.com/maklore/Chitter/releases/latest)* and download the `Chitter_v*.yymps`.
> *Nothing is released yet.....
* Import `Chitter_v*.yymps` as a local package.
> ADD IMAGES HERE.

## Setup
Recommend using a persistent object for initialise and draw.
> Replace the values with your own.
### Create Event
```gml
Chitter().initialise(fontAsset, colour);
```

### Draw GUI Event
```gml
Chitter().draw(x, y);
```
> Draw should only be in one object in the room.
## Adding

When add it's highly recommended to use the create event of an object.
```gml
Chitter().add("ID", "Talker", "String")
```
As it will add modified strings to the queue of set ID.
> See modification page for modifier tags.

## Retrieve

To retrieve the queued string and send it to draw, it is recommended to use some sort of trigger.
```gml
if keyboard_check_pressed(vk_space) {
    Chitter().next("ID");
}
```

Now you are ready to start using Chitter!
> Documentation page has more in depth information.

