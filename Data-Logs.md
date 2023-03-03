## Identify Scroll

Capture output from `scroll of identify` to long-running log file. Items are additionally tested for wearable, holdable, wieldable attributes. The log can be parsed to both `json` and `csv`.

<br/> 

### Usage

`jt data-logs identify <state>`

**`state`**
* `enabled`: capture `scroll of identify` output
* `disabled`: or don't

Run alias on item in inventory.

`ident krrf`

Output: `logs/ident.log`

````
-----
Object 'a block of krrf', Item type: LIQ-CONTAINER
Item will give you following abilities:  NOBITS 
Item is: INVIS UNIQUE 
Weight: 5, Value: 2000, Rent: 12, Min. level: 0
It can hold approximately 50 units of liquid.
````
> Items are delimited by `-----`

<br/> 

### Update Data

| Description | Script | Output |
| ----------- | ------ | ------ |
| Parse `ident.log` and convert to `json`. Used by other scripts for additional filtering, sorting, and searching. | `py/item_parser.py` | `data/items.json` |
| Convert items into distinct map of short descriptions. Used by `jt item-brief` to markup items inline. | `py/item_brief.py` | `data/item-briefs.json` |
| Convert wearbable items into `csv` for importing into Excel. | `py/item_wearable_csv.py` | `data/item-wearables.csv` |
| Convert items into `csv`, with emphasis on sac value only. Useful for importing into Excel. | `py/item_sac_csv.py` | `data/item-sac.csv` |

<br/> 

## Kill Log

Comma-delimited log of NPC deaths. 

> Note: if multi-boxing, enable loot logging only on one `#session`, otherwise duplicate log entries will occur.

<br/>

### Usage

`jt data-logs kill <state>`

**`state`**
* `enabled`: log NPC deaths
* `disabled`: or don't

<br/>

### Log Format

`{npc},{map}`

> Note: if `jt map` is not enabled, then `{map}` will be logged as `unknown`

<br/>

### Sample Output

`logs/kill.log`

````
The Sailor,midgaard
The Janitor,midgaard
The green enfan,enfan-city
The message bot,midgaard-thief-guild
The Assassin,midgaard-thief-guild
The Knight,midgaard-warrior-guild
The Ninja Lord,midgaard-ninja-guild
Izumo No Okumi,midgaard-ninja-guild
A citizen of Midgaard,midgaard
Welmar's Ranger,midgaard
````
<br/>

## Loot Log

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