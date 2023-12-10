Small unicode maps loaded into the right panel using `#split`. 

![](https://github.com/jedimud/jtin/blob/main/docs/shire.png)

<br/> 

# Usage

`jt map <state>`

**`state`**
* `enabled`: Allow maps to be loaded
* `disabled`: Close and unload mapping features

<br/> 

# Getting started

```sh
jt map enabled;
map split {0 1 0 -90};
map offset {1 91 -1 -1}; 
map open midgaard 1;
```

<br/> 

# Aliases

Map features can be called with `room` or `map` aliases.

| Alias                          | Description |
| :----------------------------- | :---------- |
| `map show`                     | Show current map on right side of terminal |
| `map hide`                     | Remove map from terminal |
| `map open <map> <room>`        | Open `<map>` and center on `<room>` |
| `map edit`                     | Update map using player's movements |
| `map read`                     | Read-only mode for map |
| `map save`                     | Save changes to map |
| `map create <name>`            | Create a new map with `<name>` |
| `map split { <value> }`        | Configure a new terminal split, default is `0 1 0 -90` |
| `map offset { <value> }`       | Configure a new map offset, default is `1 91 -1 -1` |
| `map locate`                   | Enable MSDP and find current map location |
| `room door <dir>`              | Create door at `<dir>` |
| `room lock <dir>`              | Create locked door at `<dir>` |
| `room fog <dir>`               | Change room at `<dir>` to undiscovered |
| `room dt <dir>`                | Change room at `<dir>` to death trap |
| `room void <dir>`              | Create void room at `<dir>`, effectively gap between rooms |
| `room unvoid <dir>`            | Remove void room at `<dir>` |
| `room loop <dir>`              | Create infinite-loop at `<dir>` |
| `room link <dir> <map> <room>` | Link current room to another `<room>` on a different `<map>` at `<dir>` |
| `room exit`                    | Change current room to one-way path |
| `room shop`                    | Change current room to shop symbol |
| `room inn`                     | Change current room to innkeeper symbol |
| `room master`                  | Change current room to guild master symbol |
| `room fountain`                | Change current room to fountain symbol |
| `room bank`                    | Change current room to bank symbol |
| `room path`                    | Change current room to path symbol |
| `room donation`                | Change current room to donation symbol |
| `room aggro`                   | Change current room to aggro color |
| `room water`                   | Change current room to fountain symbol |

<br/> 

# Legend

| Symbol              | Description   |
| :------------------ | :------------ |
| `[ ]`               | Basic Path    |
| `[$]`               | Bank          |
| `[M]`               | Guild Master  |
| `[*]`               | Path Point    |
| `[&]`               | Innkeeper     |
| `[D]`               | Donation      |
| `[#]`               | Shop/Vendor   |
| `[%]`               | Fountain      |
| `[ ]+`              | Exit up       |
| `[ ]-`              | Exit down     |

<br/> 

# Status

Total: **111** maps, **6030** Rooms, **12858+** paths

| Zone | Map | Status |
| :--- | :-- | :----- | 
| Abandoned Cathedral | `The Abandoned Cathedral` | :o: |
| Abandoned Ship and Deep Forest | `The Abandoned Ship and the Deep Forest` | :white_check_mark: |
| Abyss | `the Abyss` | :white_check_mark: |
| Algodon's Pyramid of Doom | `Pyramid of DOOM!` | :link:|
| Amber Forest of Arden | `the Amber Forest` | :link:|
| Amusement Park | amusement-park | :white_check_mark: |
| Andrus' Toy Land | `Andrus Toy Land` | :o: |
| Anthill | `The Ant Hill` | :link:|
| Arachnos | `Arachnos` | :o: |
| Aralu | `Aralu` | :link:| 
| Arcadia | `Arcadia` | :link:|
| Arctic Empire | `the Arctic Empire`| :white_check_mark: |
| Arctica | arctica | :o: |
| Area Near Skara Brae | `the area near Skara Brae` | :white_check_mark: |
| Balor's Domain | `The Balor` | :white_check_mark: |
| Bardic Colleges | `The Bardic Colleges` | :link:|
| Camelot | `Camelot` | :white_check_mark: |
| Castle Mistamere | `Castle Mistamere` | :link:|
| Cedar Estate Mansion | `Cedar Estate Mansion` | :o: |
| Cheer's Bar | `Cheers` | :white_check_mark: |
| Corsair Citadel | `The Corsair Citadel` | :link:|
| Crystal Caves | `The Crystal Caves` | :o: |
| Dark Haon-Dor | `dark Haon-Dor` | :white_check_mark: |
| Darkspine Mountains | `The Darkspine Mountains` | :white_check_mark: |
| Donner's Den | donners-den | :white_check_mark: |
| Dragon City | dragon-city | :o: |
| Dragon Sea | `the Dragon Sea` | :o: |
| Drake Isle | drake-isle<br>drake-isle-fortress<br>drake-isle-interior |:white_check_mark:<br>:white_check_mark:<br>:o: |
| Drow City | drow-city | :white_check_mark: | 
| Dwarven Kingdom | `the Dwarven Kingdom` | :white_check_mark: |
| Elven Village Ruins | old-elven-village | :link:|
| Emerald Maze | `The Emerald Maze` | :link:|
| Enfan City | enfan-city | :white_check_mark: |
| Floodlands | floodlands | :white_check_mark: |
| Forest of Haon-Dor | `Haon-Dor` | :white_check_mark: | 
| Froboz's Factory | froboz-factory | :link:|
| Galaxy | `the Galaxy` | :white_check_mark: |
| Goblinsville Under the Mountain | goblinsville | :white_check_mark: |
| Golden Pagoda | - | :x: |
| Goth Camps | - | :x: |
| Great Chessboard | `The Chess Board` | :white_check_mark: |
| Great Eastern Desert | `the Great Eastern Desert` | :o: |
| Great Pyramid | `The Great Pyramid` |  :link:|
| Gyles Keep | gyles-keep | :white_check_mark: |
| Hell | - | :x: |
| Hellas | `Hellas` | :white_check_mark: |
| High Tower of Sorcery | high-tower-of-sorcery | :link:|
| Imperial Ravenna | `Imperial Ravenna` | :o: |
| King Welmar's Castle | `King Welmars Castle` | :white_check_mark: |
| Lich's Tower | lich-tower | :white_check_mark: |
| Limbo | `Limbo` | :white_check_mark: |
| Lost Isle of Shaedar | `Lost Isle of Shaedar` | :white_check_mark: |
| Lower Moria | `Lower Moria` | :o: |
| Mahn-Tor | `Mahn-Tor` | :link:|
| Metro | metro | :link:|
| Miden'Nir | `MidenNir` | :white_check_mark: |
| Miden'Nir Extension | `MidenNir Extension` | :white_check_mark: |
| Midgaard | `Midgaard`<br>`Midgaard Anti-Paladin Guild`<br>`Midgaard Bard Guild`<br>`Midgaard Cleric Guild`<br>`Midgaard Jedi Guild`<br>`Midgaard Mage Guild`<br>`Midgaard Ninja Guild`<br>`Midgaard Paladin Guild`<br>`Midgaard Sohei Guild`<br>`Midgaard Thief Guild`<br>`Midgaard Warrior Guild` | :white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br> |
| Midgaard Sewers | midgaard-sewers | :white_check_mark: |
| Midgaard Temple Complex | midgaard-temple | :white_check_mark: |
| Midgaard Zoo | midgaard-zoo | :white_check_mark: |
| Mines of Moria | `Moria` | :o: |
| Monastery | monastery | :white_check_mark: |
| New Thalos | `the grand city of New Thalos`<br>trails-around-new-thalos<br>trails-near-new-thalos<br>`New Thalos Jails`<br>`New Thalos Palace`<br>new-thalos-perrywinkle-drive<br>`New Thalos Thief Guild`<br>`New Thalos Cleric Guild`<br>`New Thalos Paladin Guild`<br>`New Thalos Anti-Paladin Guild`<br>`New Thalos Jedi Guild`<br>`New Thalos Sohei Guild`<br>`New Thalos Ninja Guild`<br>`New Thalos Bard Guild`<br>`New Thalos Mage Guild`<br>`New Thalos Warrior Guild` | :white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark: |
| Nightmire | nightmire | :o: |
| Northern Plains | northern-plains | :white_check_mark: |
| Old Thalos | old-thalos | :white_check_mark: |
| Parliament of Owls | owlery | :o: |
| Player's Keeps | midgaard-home-of-bravoman<br>midgaard-soothesayers-shop<br>midgaard-dark-tower<br>midgaard-peaceful-grove<br>midgaard-tabard-inn | :white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br> |
| Refuge and Asylum | `Refuge and Asylum` | :link:|
| Rhyoden Kingdom | - | :x: |
| River Island of Minos | `River Island Of Minos` | :link:|
| Rome | `Rome` | :link:|
| Sanctuary City | `the city of Sanctuary` | :o: |
| Scipio Dreaming | - | :x: |
| Sea of Dreams | - | :x: |
| Sesame Street | `Sesame Street and Muppet Theatre` | :link:|
| Shadow Rift | - | :x: |
| Shadow Storm | - | :x: |
| Shire Village | `Shire Village` | :white_check_mark: |
| Sieged Castle | sieged-castle | :white_check_mark: |
| Skara Brae | `Skara Brae`<br>skara-brae-antipaladin-guild<br>skara-brae-cleric-guild<br>skara-brae-ninja-guild<br>skara-brae-paladin-guild<br>skara-brae-thief-guild<br>skara-brae-mage-guild<br>skara-brae-sohe-guild<br>skara-brae-jedi-guild<br>skara-brae-warrior-guild | :white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark:<br>:white_check_mark: |
| Southern Part of Midgaard | southern-midgaard | :white_check_mark: |
| Star Wars | `Star Wars` | :o: |
| Straight Path | straight-path | :white_check_mark: |
| Three of Swords | three-of-swords | :o: |
| Trails Around Midgaard | trails-around-midgaard | :white_check_mark: |
| Trails Near Midgaard | trails-near-midgaard | :white_check_mark: |
| Training Grounds | training-grounds | :white_check_mark: |
| Troglodyte Caves | trog-caves-and-outpost | :o: |
| Underworld | underworld | :white_check_mark: |
| Valhalla | valhalla | :link:|
| Wamphyri Aerie | wamphyri-aerie | :white_check_mark: |
| Wandering Greza Ship | wandering-ship | :white_check_mark: |
| Weeden | weeden | :white_check_mark: |
| Weeden Undeground | weeden-underground | :white_check_mark: |
| Werith's Wayhouse | wayhouse | :white_check_mark: |