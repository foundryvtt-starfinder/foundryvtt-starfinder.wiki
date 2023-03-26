The Starfinder system adds a handful of additional inline buttons to implement system functionality into item descriptions and journals.

Each button can be followed by a label in curly brackets, e.g `@Check[type:reflex]{Dodge the fireball!}`

# `@Check`
E.g `@Check[type:life-science]`, `@Check[type:reflex]`, `@Check[type:dexterity]`

`@Check` rolls a check for the selected token/actor. 

The `type` argument accepts the name of any skill, save, or ability (skills of multiple words are separated by hyphens, see `life-science` above).

In the future, a `dc` argument will be introduced, which can take positive integer.

# `@Icon`
E.g `@Icon[type:graviton]`, `@Icon[type:photon]`, `@Check[type:sense-dependent]`

`@Icon` creates an image in the text editor using the provided type. 

The `type` argument accepts `graviton`, `photon`, `sense-dependent`, `language-dependent` and `mind-affecting`.

# `@Browser`
```diff
- NOTE: @Browser uses () instead of []
```
E.g `@Browser(type:alien)`, `@Browser(type:starship)`, `@Browser(type:equipment|filters:{"equipmentTypes":"weapon","weaponTypes":"smallA","weaponCategories":"cryo","search":"Big Gun"})`

`@Browser` opens the specified compendium browser, optionally with predefined filters.

`type` accepts `alien`, `starship`, `spell` and `equipment`.

`filters` is a JSON object which align with the filters on the left pane of each compendium browser. Meaning each value must be comma separated, and suitably in an array (`[1,2,3]`), string `"string"`, number `123` or object `{"key": "value"}`. The syntax for the JSON object requires some explaining.

## `filters`
```diff
- NOTE: The alien browser currently does not support filters.
```

Most filters will take a string for a single filter type, or an array of strings for multiple types. (Including a single filter type in an array still works too). Valid options for each filter type can be found in `config.js`.

Every browser takes the `"search"` filter. `"search"` takes a string, and is used to search for items directly by name.

### Starship
E.g ` @Browser(type:starship|filters:{"starshipComponentTypes":["starshipWeapon"], "starshipWeaponTypes":"ecm","starshipWeaponClass":"heavy"})`

* `"starshipComponentTypes"` takes the starship component types. These take the form of `starship{TypeName}`, e.g `starshipWeapon`, `starshipThruster`, `starshipExpansionBay`.

#### Starship weapons

* `"starshipWeaponTypes"` takes the type of weapon. Valid options are `direct`, `ecm`, `melee`, `tracking`.

* `"starshipWeaponClass"` takes the class of weapon Valid options are `light`, `heavy`, `capital`, `spinal`.

### Spell
E.g `@Browser(type:spell|filters:{"classes":["mystic","technomancer"],"levels":[0,1,2],"schools":"conjuration"}){Some cool spells}`

* `"classes"` takes the name of a class, and filters depending if the spell is on that class's spell list. Valid options are `technomancer`, `mystic`, `precog`, `witchwarper`

* `"levels"` takes the levels of spells to filter by. Again, either as a number for a single level (e.g `2`), or as an array for multiple (e.g `[0,1,2]`)

* `schools` takes the lowercase name for the school of magic to filter by. E.g `"conjuration"`, `"abjuration"` `"evocation"`

### Equipment
E.g `@Browser(type:equipment|filters:{"equipmentTypes":"weapon","weaponTypes":"smallA","weaponCategories":"flame","search":"Big Gun"})`

* `equipmentTypes` takes the type of equipment to filter by. Valid types are `"ammunition"`, `"augmentation"`, `"consumable"`, `"container"`, `"equipment"`, `"fusion"`, `"goods"`, `"hybrid"`, `"magic"`, `"shield"`, `"technological"`, `"upgrade"`, `"weapon"`, `"weaponAccessory"`

#### Weapons

* `weaponTypes` takes the type of weapon. Valid types are `"basicM"`, `"advancedM"`, `"smallA"`, `"longA"`, `"heavy"`, `"sniper"`, `"grenade"`, `"special"`, `"solarian"`.

* `weaponCategories` takes the category of weapon. These are simply the lower case name of the weapon category, e.g `"cryo"`, `"flame"`, `"projectile"`.

#### Armor

* `armorTypes` takes the type of armor. Valid types are `"light"`, `"heavy"`, `"power"`

#### Augmentations

* `augmentationTypes` takes the type of augmentations. Valid types are `"cybernetic"`, `"biotech"`, `"magitech"`, `"necrograft"`, `"personal"`, `"speciesGraft"`