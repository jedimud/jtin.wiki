Small unicode maps loaded into the right panel using `#split`. 

![](https://github.com/jedimud/jtin/blob/main/docs/map.png)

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
| `room void <dir>`              | Create void room at `<dir>`, effectively inserting a gap between rooms |
| `room unvoid <dir>`            | Remove void room at `<dir>` |
| `room link <dir> <map> <room>` | Link current room to another `<room>` on a different `<map>` at `<dir>` |
| `room shop`                    | Change current room to shop symbol |
| `room inn`                     | Change current room to innkeeper symbol |
| `room master`                  | Change current room to guild master symbol |
| `room fountain`                | Change current room to fountain symbol |
| `room bank`                    | Change current room to bank symbol |
| `room path`                    | Change current room to path symbol |
| `room donation`                | Change current room to donation symbol |

<br/> 

# Legend

| Symbol              | Description   |
| :------------------ | :------------ |
| `[ ]`               | Basic Path    |
| `DT`                | Death Trap    |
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

# Terrain

| Symbol | Terrain |
| :----- | :------ |
| `=` | CITY |
| `·` | FIELD |
| `⍋` | FOREST |
| `︵` | HILLS |
| `≡` | INSIDE |
| `⊰` | MIDAIR |
| `◮` | MOUNTAINS |
| `~` | NOSWIM |
| `~` | SWIM |

<br/> 

# Status

Total: **130** maps, **9921** Rooms, **18353** paths

| Zone | Map | Status |
| :--- | :-- | :----- |
| Abandoned Cathedral | `The Abandoned Cathedral.map` | :white_check_mark: |
| Abandoned Ship and the Deep Forest | `The Abandoned Ship and the Deep Forest.map` | :white_check_mark: |
| Abyss | `the Abyss.map` | :white_check_mark: |
| Amber Forest | `the Amber Forest.map` | :o: |
| Amusement Park | `Amusement Park.map` | :white_check_mark: |
| Andrus Toy Land | `Andrus Toy Land.map` | :white_check_mark: |
| Ant Hill | `The Ant Hill.map` | :o: |
| Arachnos | `Arachnos.map` | :white_check_mark: |
| Aralu | `Aralu.map` | :white_check_mark: |
| Arcadia | `Arcadia.map` | :white_check_mark: |
| Arctic Empire | `the Arctic Empire.map` | :white_check_mark: |
| Arctica | `Arctica.map` | :white_check_mark: |
| Area Near Skara Brae | `the area near Skara Brae.map` | :white_check_mark: |
| Balor | `the Balor.map` | :white_check_mark: |
| Bardic Colleges | `The Bardic Colleges.map` | :white_check_mark: |
| Camelot | `Camelot.map` | :white_check_mark: |
| Castle Mistamere | `Castle Mistamere.map` | :link: |
| Cedar Estate Mansion | `Cedar Estate Mansion.map` | :o: |
| Cheers | `Cheers.map` | :white_check_mark: |
| Chess Board | `The Chess Board.map` | :white_check_mark: |
| City of Sanctuary | `the city of Sanctuary.map` | :o: |
| Corsair Citadel | `The Corsair Citadel.map` | :white_check_mark: |
| Crystal Caves | `the Crystal Caves.map` | :white_check_mark: |
| Dark Haon-dor | `dark Haon-Dor.map` | :white_check_mark: |
| Darkspine Mountains | `The Darkspine Mountains.map` | :white_check_mark: |
| Donners Den of Iniquity | `Donners Den of Iniquity.map` | :white_check_mark: |
| Dragon City | `Dragon City.map` | :link: |
| Dragon Sea | `the Dragon Sea.map` | :white_check_mark: |
| Drake Isle | `Drake Isle.map` <br> `Drake Isle - Fortress.map` <br> `Drake Isle - Interior.map` | :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: |
| Drow City | `Drow City.map` | :white_check_mark: |
| Dwarven Kingdom | `the Dwarven Kingdom.map` | :white_check_mark: |
| Emerald Maze | `The Emerald Maze.map` | :link: |
| Enfan City | `Enfan City.map` | :white_check_mark: |
| Floodland | `Floodland.map` | :white_check_mark: |
| Frobozs Factory | `Frobozs Factory.map` | :white_check_mark: |
| Galaxy | `the Galaxy.map` | :white_check_mark: |
| Goblinsville | `Goblinsville.map` | :white_check_mark: |
| God Complex | `the God Complex.map` | :link: |
| Grand City of New Thalos | `the grand city of New Thalos.map` <br> `the grand city of New Thalos - Anti-Paladin Guild.map` <br> `the grand city of New Thalos - Bard Guild.map` <br> `the grand city of New Thalos - Cleric Guild.map` <br> `the grand city of New Thalos - Jails.map` <br> `the grand city of New Thalos - Jedi Guild.map` <br> `the grand city of New Thalos - Mage Guild.map` <br> `the grand city of New Thalos - Ninja Guild.map` <br> `the grand city of New Thalos - Palace.map` <br> `the grand city of New Thalos - Paladin Guild.map` <br> `the grand city of New Thalos - Sohei Guild.map` <br> `the grand city of New Thalos - Thief Guild.map` <br> `the grand city of New Thalos - Warrior Guild.map` | :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: |
| Great Eastern Desert | `the Great Eastern Desert.map` | :white_check_mark: |
| Great Pyramid | `The Great Pyramid.map` | :white_check_mark: |
| Gyles Keep | `Gyles Keep.map` | :white_check_mark: |
| Haon-dor | `Haon-Dor.map` | :white_check_mark: |
| Hell | `Hell.map` | :white_check_mark: |
| Hellas | `Hellas.map` | :o: |
| High Tower of Sorcery | `the High Tower of Sorcery.map` | :o: |
| Imperial Ravenna | `Imperial Ravenna.map` | :white_check_mark: |
| King Welmars Castle | `King Welmars Castle.map` | :white_check_mark: |
| Lichs Tower | `the Lichs Tower.map` | :white_check_mark: |
| Limbo | `Limbo.map` | :white_check_mark: |
| Lost City of Old Thalos | `the lost city of Old Thalos.map` | :white_check_mark: |
| Lost Isle of Shaedar | `Lost Isle of Shaedar.map` | :white_check_mark: |
| Lower Moria | `Lower Moria.map` | :white_check_mark: |
| Mahn-tor | `Mahn-Tor.map` | :white_check_mark: |
| Metro | `The Metro.map` | :white_check_mark: |
| Midennir | `MidenNir.map` | :white_check_mark: |
| Midennir Extension | `MidenNir Extension.map` | :white_check_mark: |
| Midgaard | `Midgaard.map` <br> `Midgaard - Anti-Paladin Guild.map` <br> `Midgaard - Bard Guild.map` <br> `Midgaard - Cleric Guild.map` <br> `Midgaard - Jedi Guild.map` <br> `Midgaard - Mage Guild.map` <br> `Midgaard - Ninja Guild.map` <br> `Midgaard - Paladin Guild.map` <br> `Midgaard - Sohei Guild.map` <br> `Midgaard - Thief Guild.map` <br> `Midgaard - Warrior Guild.map` | :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: |
| Midgaard Sewers | `The Midgaard Sewers.map` | :white_check_mark: |
| Midgaard Temple | `the Midgaard Temple.map` | :white_check_mark: |
| Midgaard Zoo | `the Midgaard Zoo.map` | :white_check_mark: |
| Monastery | `The Monastery.map` | :white_check_mark: |
| Moria | `Moria.map` | :white_check_mark: |
| Nightmire | `The Nightmire.map` | :white_check_mark: |
| Northern Plains | `the northern plains.map` | :white_check_mark: |
| Old Elven Village | `The Old Elven Village.map` | :white_check_mark: |
| Owlery | `the Owlery.map` | :o: |
| Players Keeps | `The Players Keeps.map` | :white_check_mark: |
| Pyramid of Doom! | `Pyramid of DOOM!.map` | :o: |
| Refuge and Asylum | `Refuge and Asylum.map` | :white_check_mark: |
| River Island Of Minos | `River Island Of Minos.map` <br> `River Island Of Minos - The Sea of Dreams.map` | :white_check_mark: <br> :link: |
| Rome | `Rome.map` | :white_check_mark: |
| Sesame Street and Muppet Theatre | `Sesame Street and Muppet Theatre.map` | :white_check_mark: |
| Shire Village | `Shire Village.map` | :white_check_mark: |
| Sieged Castle | `the Sieged Castle.map` | :white_check_mark: |
| Skara Brae | `Skara Brae.map` <br> `Skara Brae - Anti-Paladin Guild.map` <br> `Skara Brae - Bard Guild.map` <br> `Skara Brae - Cleric Guild.map` <br> `Skara Brae - Green Lung Bar.map` <br> `Skara Brae - Jedi Guild.map` <br> `Skara Brae - Mage Guild.map` <br> `Skara Brae - Ninja Guild.map` <br> `Skara Brae - Paladin Guild.map` <br> `Skara Brae - Sohei Guild.map` <br> `Skara Brae - Thief Guild.map` <br> `Skara Brae - Warrior Guild.map` <br> `Skara Brae - Welcome Center.map` | :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: <br> :white_check_mark: |
| Southern Part of Midgaard | `the southern part of Midgaard.map` | :white_check_mark: |
| Star Wars | `Star Wars.map` | :white_check_mark: |
| Straight Path | `The Straight Path.map` | :white_check_mark: |
| Three of Swords | `Three of Swords.map` | :white_check_mark: |
| Trails Around Midgaard | `the trails around Midgaard.map` | :white_check_mark: |
| Trails Near Midgaard | `the trails near Midgaard.map` | :white_check_mark: |
| Training Grounds | `The Training Grounds.map` | :white_check_mark: |
| Trog Caves and Outpost | `the Trog Caves and Outpost.map` | :white_check_mark: |
| Underworld | `The Underworld.map` | :white_check_mark: |
| Valhalla | `Valhalla.map` | :o: |
| Wamphyri Aerie | `Wamphyri Aerie.map` | :white_check_mark: |
| Wandering Ship | `the Wandering Ship.map` | :white_check_mark: |
| Watch Tower | `the watch tower.map` | :white_check_mark: |
| Wayhouse | `the Wayhouse.map` | :white_check_mark: |
| Wedding Shops | `the Wedding Shops.map` | :white_check_mark: |
| Weeden Underground | `Weeden Underground.map` | :white_check_mark: |
| Weeden and the Western Forest | `Weeden and the Western Forest.map` | :white_check_mark: |
