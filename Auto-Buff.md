Notify when buff/debuff changes and prevent combat when tank buffs are missing.

<br/> 

# Usage

`jt auto-tank auto-buff <state>`

**`state`**
* `console`: send warning messages to target window, as configured by `jt toon window`
* `group`: send warning messages to `groupsay`
* `disabled`: don't send warning messages

> Note: `group` is slower than `console` due to combat and spell lag. 

<br/> 

# Configure

`jt auto-tank auto-buff set <buff> <state>`

**`buff`**
* `sanctuary`
* `stone-skin`
* `aid`
* `bless`
* `armor`

**`state`**
* `block`: prevent player from attacking
* `warn`: allow player to attack, but send alert message
* `disabled`: do nothing
