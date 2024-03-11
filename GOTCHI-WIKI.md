# Lore

## Characteristics, Statuses, Perks.

We define three classes of parameters
* Characteristics
* Statuses
* Perks

Characteristics are **const.** parameters. 
They are used for probability check and comparison with between two or more GOTCHI entities.
Every characteristic is assigned to a single integer value.
Ex. [Strength] = 5;
Integer values vary from 1 to 10
Characteristics values **are not** modified by **time parameter [t]**

Statuses are **variable** parameters. They are used for probability check and comparison with between two or more GOTCHI entities.
Statu parameter is assigned to a single decimal value.
Ex. [Hunger] = 53.3564
Status parameters values vary from 1 to 100
Status parameters values **are** modified by **time parameter [t]**

Perks are interchangeable parameters.
They are used for probability check and comparison with between two or more GOTCHI entities.
Every perk is assigned to a key.
Some keys can modify statuses' and characteristics' values.
Ex. [Bulky] - adds +1 to [Strength]
Characteristics values **are not** modified by **time parameter [t]**

### List of characteristics

* [Strength]
* [Agility]
* [Intelligence]
* [Endurance]

### List of statuses

* [Hunger]
* [Joy]
* [Hygiene]
* [Energy]

### List of Perks (unfinished and can be supplied near future)

* [Bulky] - add +1 to [Strength] and [Endurance]
* [Hound] - add +2 to [Endurance] +1 to [Agility]
* [Smartpants] - +2 to [Intelligence]
* [Ill] - -2 to all Characteristics
* [Swift Legs] - +2 to [Agility]


## Activities

Main activities directly work with characteristics and status parameters. 

### Feed the GOTCHI

### Wash the GOTCHI

### Play with GOTCHI

### Make them SLEEP



