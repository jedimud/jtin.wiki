Comma-delimited log of items looted from corpses.

> Note: can be used by both `#session` while multi-boxing

<br/>

### Usage

`jt data-logs loot <state>`

**`state`**
* `enabled`: log corpse loot
* `disabled`: or don't

<br/>

### Log Format

`{npc},{item},{map}`
> Note: If corpse is empty, then `{item}` is logged empty

> Note: if `jt map` is not enabled, then `{map}` will be logged as `unknown`

### Sample Output

`logs/loot.log`

````
an enormous mound of gold coins,Shudde-M'ell,northern-plains
woolen sleeves,Shudde-M'ell,northern-plains
a clear potion,Shudde-M'ell,northern-plains
a strange template,Shudde-M'ell,northern-plains
,the pile of slime,wandering-ship
a big pile of gold coins,the snarling greza officer,wandering-ship
,the snarling greza officer,wandering-ship
````