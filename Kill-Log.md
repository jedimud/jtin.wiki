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