**To send advance action bar message.**

| Type | Format | Depiction | Example |
| :---: | --- | --- | --- | 
| actionbar | actionbar: Message | Sends a action bar message to the player. | action-bar: This is Action Bar message. |  
| actionbar-custom  | actionbar-custon: Group, Message | Sends a formatted action bar message to the player. | actionbar-custom: shutdown, The server will shut down after 10 second. |  

```
CorePlus/config.yml

Action-Bar:
  ShutDown:
    Times: 4
    Interval: 50
```
* **ShutDown** - The group name.
* **Times** - The execute times.
* **Interval** - The interval between next execution.
***