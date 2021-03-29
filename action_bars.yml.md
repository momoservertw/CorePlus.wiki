Sends action bar messages to player.
***
**Index:**  
- [Normal](#Normal)
- [Group](#Group)
***
## Normal
```
actionbar: <message> -t:<times> -i:<interval>
```
```
Example: /crp cmdplayer <player> actionbar: &4Warning! -t:5 -i:20
```

| Arg | Depiction | Example
| :---: | --- | ---
-t:\<times\> | The repeat times of showing particle. | -t:2
-i:\<interval\> | The repeat interval of showing particle. | -i:20
***
## Group
```
actionbar-group: <group>
```
```
> action_bar.yml

Action-Bars:
  Example:
    Run:
      Times: 4
      Interval: 50
```
* **Example** - The group name.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***