## Title Message
To send title messange to player.

| Type | Format | Depiction | Example |
| :---: | --- | --- | --- | 
| title | title: Title /n Subtitle | Sends a action bar message to the player. | action-bar: This is Action Bar message. |  
| title-custom  | title-custom: Group, Message | Sends a formatted action bar message to the player. | -actionbar-custom: ShutDown, The server will shut down after 10 second." |  
```
title_message.yml

Title-Message:
  Winner:
    Stay: 70
    FadeIn: 10
    FadeOut: 20
```
* **Winner** - The group name.
* **Stay** - The  time in ticks for titles to stay.
* **FadeIn** - The time in ticks for titles to fade in.
* **FadeOut** - The time in ticks for titles to fade out.
***