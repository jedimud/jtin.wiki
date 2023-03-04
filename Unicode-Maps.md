Small unicode maps loaded into the right panel using `#split`. 

![](https://github.com/jedimud/jtin/blob/main/docs/midgaard.png)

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
| ------------------------------ | ----------- |
| `map show`                     | Show current map on right side of terminal |
| `map hide`                     | Remove map from terminal |
| `map open <map> <room>`        | Open `<map>` and center on `<room>` |
| `map edit`                     | Update map using player's movements |
| `map read`                     | Read-only mode for map |
| `map save`                     | Save changes to map |
| `map create <name>`            | Create a new map with `<name>` |
| `map split { <value> }`        | Configure a new terminal split, default is `0 1 0 -90` |
| `map offset { <value> }`       | Configure a new map offset, default is `1 91 -1 -1` |
| `room door <dir>`              | Create door at `<dir>` |
| `room lock <dir>`              | Create locked door at `<dir>` |
| `room loop <dir>`              | Create infinite-loop at `<dir>` |
| `room link <dir> <map> <room>` | Link current room to another `<room>` on a different `<map>` at `<dir>` |
| `room exit`                    | Change current room to one-way path |
| `room shop`                    | Change current room to shop symbol |
| `room inn`                     | Change current room to innkeeper symbol |
| `room master`                  | Change current room to guild master symbol |
| `room fountain`                | Change current room to fountain symbol |
| `room bank`                    | Change current room to bank symbol |
| `room recall`                  | Change current room to recall symbol |
| `room donation`                | Change current room to donation symbol |
| `room aggro`                   | Change current room to aggro color |

<br/> 

# Legend

| Symbol              | Description   |
| ------------------- | ------------- |
| `[ ]`               |  Basic Path   |
| `[$]`               |  Bank         |
| `[M]`               |  Guild Master |
| `[*]`               |  Path Point   |
| `[&]`               |  Innkeeper    |
| `[D]`               |  Donation     |
| `[#]`               |  Shop/Vendor  |
| `[%]`               |  Fountain     |
| `[ ]+`              |  Exit up      |
| `[ ]-`              |  Exit down    |
| `↖ ↑ ↗ ← → ↙ ↓ ↘` | One-way path  |

<br/> 

# Status

Total: **135** maps, **6297** Rooms, **13600+** paths

| Zone | Map | Status |
| ---- | --- | ------ | 
| Abandoned Cathedral | - | :x: Not Found |
| Abandoned Ship and Deep Forest | abandoned-ship | :white_check_mark: Complete |
| Abyss | abyss | :white_check_mark: Complete |
| Algodon's Pyramid of Doom | doom | :link: Initial Link |
| Amber Forest of Arden | amber-forest | :link: Initial Link |
| Amusement Park | amusement-park | :white_check_mark: Complete |
| Andrus' Toy Land | andrus-toy-land | :o: Partial Map |
| Anthill | ant-hill | :link: Initial Link |
| Arachnos | arachnos | :o: Partial Map |
| Aralu | aralu | :link: Initial Link | 
| Arcadia | arcadia | :link: Initial Link |
| Arctic Empire | arctic-empire | :white_check_mark: Complete |
| Arctica | arctica | :o: Partial Map |
| Area Near Skara Brae | trails-around-skara-brae | :white_check_mark: Complete |
| Balor's Domain | balor | :white_check_mark: Complete |
| Bardic Colleges | bardic-colleges | :link: Initial Link |
| Camelot | camelot | :white_check_mark: Complete |
| Castle Mistamere | castle-mistamere | :link: Initial Link |
| Cedar Estate Mansion | cedar-estate | :o: Partial Map |
| Cheer's Bar | cheers | :white_check_mark: Complete |
| Corsair Citadel | corsair-citadel | :link: Initial Link |
| Crystal Caves | crystal-caves | :o: Partial Map |
| Darkspine Mountains | darkspine-mountains | :white_check_mark: Complete |
| Donner's Den | donners-den | :white_check_mark: Complete |
| Dragon City | dragon-city | :o: Partial Map |
| Dragon Sea | dragon-sea | :o: Partial Map |
| Drake Isle | drake-isle<br>drake-isle-fortress<br>drake-isle-interior |:white_check_mark: Complete<br>:white_check_mark: Complete<br>:o: Partial Map |
| Drow City | drow-city | :white_check_mark: Complete | 
| Dwarven Kingdom | dwarven-kingdom | :white_check_mark: Complete |
| Elven Village Ruins | old-elven-village | :link: Initial Link |
| Emerald Maze | emerald-maze | :link: Initial Link |
| Enfan City | enfan-city | :white_check_mark: Complete |
| Floodlands | floodlands | :white_check_mark: Complete |
| Forest of Haon-Dor | haon-dor | :white_check_mark: Complete | 
| Froboz's Factory | froboz-factory | :link: Initial Link |
| Galaxy | galaxy | :white_check_mark: Complete |
| Goblinsville Under the Mountain | goblinsville | :white_check_mark: Complete |
| Golden Pagoda | - | :x: Not Found |
| Goth Camps | - | :x: Not Found |
| Great Chessboard | chessboard | :white_check_mark: Complete |
| Great Eastern Desert | great-eastern-desert | :o: Partial Map |
| Great Pyramid | - | :x: Not Found |
| Gyles Keep | gyles-keep | :white_check_mark: Complete |
| Hell | - | :x: Not Found |
| Hellas | hellas | :white_check_mark: Complete |
| High Tower of Sorcery | high-tower-of-sorcery | :link: Initial Link |
| Imperial Ravenna | ravenna | :o: Partial Map |
| King Welmar's Castle | king-welmars-castle | :white_check_mark: Complete |
| Lich's Tower | lich-tower | :white_check_mark: Complete |
| Lost Isle of Shaedar | lost-isle-of-shaedar |:white_check_mark: Complete |
| Mahn-Tor | mahn-tor | :link: Initial Link |
| Metro | metro | :link: Initial Link |
| Miden'Nir | miden-nir | :white_check_mark: Complete |
| Miden'Nir Extension | miden-nir-extension | :white_check_mark: Complete |
| Midgaard | midgaard<br>midgaard-antipaladin-guild<br>midgaard-bard-guild<br>midgaard-cleric-guild<br>midgaard-jedi-guild<br>midgaard-mage-guild<br>midgaard-ninja-guild<br>midgaard-paladin-guild<br>midgaard-sohei-guild<br>midgaard-thief-guild<br>midgaard-warrior-guild | :white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br> |
| Midgaard Sewers | midgaard-sewers | :white_check_mark: Complete |
| Midgaard Temple Complex | midgaard-temple | :white_check_mark: Complete |
| Midgaard Zoo | midgaard-zoo | :white_check_mark: Complete |
| Mines of Moria | moria | :o: Partial Map |
| Monastery | monastery | :white_check_mark: Complete |
| New Thalos | new-thalos<br>trails-around-new-thalos<br>trails-near-new-thalos<br>new-thalos-jails<br>new-thalos-palace<br>new-thalos-perrywinkle-drive<br>new-thalos-thief-guild<br>new-thalos-cleric-guild<br>new-thalos-paladin-guild<br>new-thalos-antipaladin-guild<br>new-thalos-jedi-guild<br>new-thalos-sohei-guild<br>new-thalos-ninja-guild<br>new-thalos-bard-guild<br>new-thalos-mage-guild<br>new-thalos-warrior-guild | :white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete |
| Nightmire | nightmire | :o: Partial Map |
| Northern Plains | northern-plains | :white_check_mark: Complete |
| Old Thalos | old-thalos | :white_check_mark: Complete |
| Parliament of Owls | owlery | :o: Partial Map |
| Player's Keeps | midgaard-home-of-bravoman<br>midgaard-soothesayers-shop<br>midgaard-dark-tower<br>midgaard-peaceful-grove<br>midgaard-tabard-inn | :white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br> |
| Refuge and Asylum | refuge-and-asylum | :link: Initial Link |
| Rhyoden Kingdom | - | :x: Not Found |
| River Island of Minos | river-island-of-minos | :link: Initial Link |
| Rome | rome | :link: Initial Link |
| Sanctuary City | sanctuary | :o: Partial Map |
| Scipio Dreaming | - | :x: Not Found |
| Sea of Dreams | - | :x: Not Found |
| Sesame Street | sesame-street | :link: Initial Link |
| Shadow Rift | - | :x: Not Found |
| Shadow Storm | - | :x: Not Found |
| Shire Village | shire-village | :white_check_mark: Complete |
| Sieged Castle | sieged-castle | :white_check_mark: Complete |
| Skara Brae | skara-brae<br>skara-brae-antipaladin-guild<br>skara-brae-cleric-guild<br>skara-brae-ninja-guild<br>skara-brae-paladin-guild<br>skara-brae-thief-guild<br>skara-brae-mage-guild<br>skara-brae-sohe-guild<br>skara-brae-jedi-guild<br>skara-brae-warrior-guild | :white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete<br>:white_check_mark: Complete |
| Southern Part of Midgaard | southern-midgaard | :white_check_mark: Complete |
| Star Wars | - | :x: Not Found |
| Straight Path | straight-path | :white_check_mark: Complete |
| Three of Swords | three-of-swords | :o: Partial Map |
| Trails Around Midgaard | trails-around-midgaard | :white_check_mark: Complete |
| Trails Near Midgaard | trails-near-midgaard | :white_check_mark: Complete |
| Training Grounds | training-grounds | :white_check_mark: Complete |
| Troglodyte Caves | trog-caves-and-outpost | :o: Partial Map |
| Underworld | underworld | :white_check_mark: Complete |
| Valhalla | valhalla | :link: Initial Link |
| Wamphyri Aerie | wamphyri-aerie | :white_check_mark: Complete |
| Wandering Greza Ship | wandering-ship | :white_check_mark: Complete |
| Weeden | weeden | :white_check_mark: Complete |
| Weeden Undeground | weeden-underground | :white_check_mark: Complete |
| Werith's Wayhouse | wayhouse | :white_check_mark: Complete |