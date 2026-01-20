# What is this guide?
This guide is aimed towards players and Gamemasters who are either new to either Foundry, the SFRPG system, or both. Depending on how your table is handled, you might not need to know everything in this guide, but we are aiming for it be as extensive as possible.

If you’re joining a game for a one-shot or just a few sessions, at a minimum we recommend reading the following sections:
- [Foundry Basics](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#foundry-basics)
- [Character Sheet Components](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#sheet-components)
- [Using Skills, Items and Abilities](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#using-skills-items-and-abilities)
- [Your Token](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#your-token)
- [Combat Tracker and Initiative](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#combat-tracker-and-initiative)

It might also be worth glancing over the [Modules](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/New-GM's-and-Players-Guide#modules) section to see what modules can do and how they might change some of the things in this guide.



# Foundry Basics


## What is Foundry?

Foundry is a self-hosted VTT that requires a one-time purchase by only one of the players. The hosting player provides login address, username and password. There’s no need to register or create an account if you’re joining a hosted game. A game can either be hosted locally or on a cloud service, but that doesn’t matter to a player joining a game. Foundry offers a wide variety of game systems and a lot of customization through modules (plugins / addons) that can change both flavor and behavior of the platform.

What Foundry does for a player (may vary depending on the GM’s settings):
- Shows a scene (map), customizable with grid, audio, dynamic lighting, fog of war and walls, populated with tokens and image tiles.
- Allows players to control a token on a scene, access journal entries (handouts, notes, etc.), access compendiums of items and character options, change local volume of sounds and music, and view and edit their character sheet(s).
- Measure distances on the scene and track movement with waypoints.
- Chat with the other players.
- Automate character statistic calculation (system-dependent).
- Make dice rolls from a character sheet (system-dependent) or from a custom input box and decide who gets to see them
- Make custom macros with JavaScript

What Foundry doesn’t do (by default, though in some cases they can be done with modules):
- Automatically resolve rolls (hit or miss, deal damage, etc.)


## Foundry GUI basics
There is an excellent [player guide](https://foundryvtt.com/article/player-orientation/) on the Foundry website which is the best place for someone brand new to Foundry to start. 

The sidebar tab and layer controls are important and it’s recommended you get acquainted with them. The default player layer controls are basic controls, measurement controls, and journal notes.

Any button on the sidebar tab can be popped out by right-clicking it. If you want to see the Chat and the Combat Tracker at the same time, for example, right-click one or both of them.


## Foundry "Documents"

In Foundry, all information within a world is stored in a database populated by "documents". Actors, Items, Tokens, Journals, Scenes, Combats, etc. are all different kinds of document. Documents may also have types to further subdivide them. The Starfinder system uses the default Foundry implementation of most documents with the exception of Actors, Items, Tokens, and Combats. Each of these have special types defined or modified implementations to enable the features of the system.

### Actors
[Actors](https://foundryvtt.com/article/actors/) represent players, enemies, characters, vehicles, and traps. Actors are defined by their statistics, can be given items that represent physical items or character features, and interact with each other during the course of the game. Actors can be placed onto scenes as Tokens, and make rolls using dice. Starfinder has support for six types of Actor: Player Characters, NPCs (Non-Player Characters), Drones, Hazards, Starships, and Vehicles. Mechs will be added in a future system update.

### Items
[Items](https://foundryvtt.com/article/items/) are objects that have their own statistics that can be held/assigned to Actors. Items typically cannot be placed onto a scene directly (though the Starfinder system does allow this via the use of a temporary "loot" token). Items are used to represent physical items (weapons, armor, ammunition, magic items, etc.), starship systems and components (shields, thrusters, Drift engines, etc.), character options (species, class, class features, etc.), and more.

A **Combat** keeps track of actors in initiative, while a **Token** represents an actor when placed onto a **Scene** (map).



# Actors
Below is the character sheet of the iconic character Raia, showing a typical Player Character sheet. The sheet is made up of a Header and six tabs: Attributes, Inventory, Features, Spellbook, Modifiers, and Biography. For a full description of the character sheet and how to use it, visit the [Starfinder Actor Sheets](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/Starfinder-Actor-Sheets) page.

<img width="800" alt="Character Sheet" src="https://github.com/user-attachments/assets/45aa0826-f1f5-4a47-a6e5-50462b8f6f17" />



# Items
Items in Starfinder fall into one of four categories:
- Physical Items
- Character Options
- Starship & Vehicle Systems
- Effects & Conditions

Below is an example of an item sheet in Starfinder, in this case a Class Feature character option for the Operative class called Trick Attack. It has three tabs: Description, Details, and Modifiers. Not all item types will have all three tabs, but most will. For a full description of items, see the [Starfinder Items](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/Starfinder-Items) page (currently under construction).

<img width="771" height="600" alt="image" src="https://github.com/user-attachments/assets/7f258d8f-bd4f-4a33-b249-f021c1ff13ff" />

Items can exist on the _Items_ tab on the right side of the screen, as actors exist on the _Actors_ tab, but items can also exist on actors as sub-documents (where they will appear on the actor's sheet in an appropriate location). In this case, the item is referred to as being "owned" by the actor. It is important to note that when an item is placed on an actor's sheet, it is fully cloned from the original and becomes an independent item. If an item owned by an actor is edited, changes are not propagated back to the original item, and vice versa.


## Modifying an owned item
If you are looking at an item on a character sheet and want to modify it you must open its Item Sheet by clicking the edit button on the right side. Within the Item Sheet you can then edit the object’s description, details and modifiers.

<img width="701" height="59" alt="image" src="https://github.com/user-attachments/assets/5ec97319-03b0-426d-aa80-2ab526cc0459" />



# System Compendiums
The SFRPG system includes the following compendiums. Note that all compendiums are a work in progress (WIP). Any errors or omissions should be reported on the Github page, and we are always looking for contributors willing to assist with data entry.

- **Alien Archives**: Various Monsters and NPCs, divided into folders by source. Light grey folders and `(TBC)` markers indicate known missing entities.
- **Archetype Features**: Alternate class features that come from archetypes. Most include relevant automation where supported by the system.
- **Characters**: Starfinder Iconic characters (pre-made characters) of each class at levels 1, 4, & 8.
- **Class Features**: Features that come from classes directly. Most include relevant automation where supported by the system.
- **Classes**: Character classes.
- **Conditions**: Effect items for each condition. These are applied via the token HUD or character sheet, you shouldn't need to access them directly.
- **Creature Companions**: Creature companions built using the NPC sheet.
- **Effects**: Effect items for specific spells, features, and equipment.
- **Equipment**: Physical items that characters and NPCs would use, including weapons, armor, upgrades, augmentations, consumables, gear, ammunition, etc.
- **Feats**: Regular and Combat feats available as player options.
- **Hazards**: Hazards actors for traps & similar.
- **Macros**: Macros used to execute a specific sequence of actions, either as part of an item or feature or for GM quality-of-life automation.
- **Setting**: Journals detailing the Starfinder setting.
- **SFRPG Rules**: Journals detailing Starfinder 1st Edition game rules and optional rules.
- **Species**: Species items for applying bonuses and penalties to Character actors.
- **Species Features**: Feature items that are species-based.
- **Spells**: Spell items.
- **Starship Actions**: Actions that characters can perform while on a starship. These are called through the Starship sheet, you shouldn't need to access them directly.
- **Starship Components**: Added to a Starship actor to represent systems, upgrades, etc.
- **Starships**: Starship actors for pre-made Starship options.
- **Summoned Creatures**: NPC actors representing creatures summoned by spells, features, etc.
- **Tables**: Rollable tables for critical hits/fumbles, random character option selection, and features/spells/items where a die is rolled and an outcome is selected based on the value.
- **Theme Features**: Feature items that are theme-based.
- **Themes**: Theme character option items.
- **Universal Creature Rules**: Feature options that are common to more than one creature, or a creature type.

<img width="714" height="954" alt="image" src="https://github.com/user-attachments/assets/d300c9a3-606c-4e3e-9fd8-bfe44079751a" />

To open a compendium, click the Compendium Packs button (red) in the sidebar and pick a compendium (blue). You can search for an item in the compendium window that opens via the search bar. To add an item to an actor, drag it from the compendium to the actor's sheet or to a token on a scene. If dragging to a token (or actor sheet opened by double-clicking a token), note that if the token is not linked to its parent actor the item will only be added to that token's instance of the actor, not the parent actor in the Actors directory.

At the bottom of the compendium sidebar, you can also see the buttons to open Compendium Browsers. These will allow you to search the compendiums (and Actor/Item directories) in a more granular manner, filtering them by a selection of properties. There are four compendium browsers, one each for Aliens (Alien Archives), Spells, Equipment, and Starships (Starship Parts). For more information on the compendium browsers, see the [Compendium Browsers](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/Starfinder-Compendiums) section of the Compendiums page.



# Using Skills, Items and Abilities
Clicking something that is “rollable” opens up a roll dialogue window. You can add any situational bonus (or penalties) in the Situational Bonus window. You can choose Roll Mode to either be public, privately to only GM, privately for yourself. 

![image39](https://user-images.githubusercontent.com/2079751/169414912-cb25a116-cf6f-4d2b-96f8-43447073974e.png)

Clicking an object’s icon posts the item to chat, along with some nifty things; description, some information details, and buttons for attack, damage and saving throws.

![image27](https://user-images.githubusercontent.com/2079751/169414892-f8a2414c-cbcc-4d70-9a07-e42df2b42abc.png)

Clicking any of the buttons makes the relevant roll. Note that if you have several tokens that you control in the current scene, make sure you have the one you want to be rolling to be targeted - this won’t be relevant to most players, since they’ll only have access to their own token. The person getting targeted by the effect clicks the save button, and it will roll that actor’s save instead of the one making the attack.


## Skills
To make a skill roll, click the skill you want to use on the character sheet.


## Rolling Attacks

Either click the weapon or attack’s icon to post it to chat and click from there, or click the Attack or Damage buttons on it from the inventory. If the weapon doesn’t have the Attack or Damage buttons in the inventory, it’s probably not equipped.

An attack roll has several options in the roll window by default. 

![image13](https://user-images.githubusercontent.com/2079751/169414981-4a470b0f-2dd8-4b67-96a9-5b13fdbbb318.png)

Check the box with the modifier you want to use. If you’re making a full attack, you need to make two separate rolls with Full Attack checked.

![image42](https://user-images.githubusercontent.com/2079751/169414915-45ad8f63-f70f-4f1f-af8d-0853b16283fe.png)

The damage roll lets you choose between a normal and critical. Critical roll will roll the damage twice.


## Rolling Damage
To resolve rolled damage dealt to a character you’re controlling, you have a few options.
* Change it in your character sheet.
* Apply it to your token. You can use either flat values, which changes it to that number (writing just 5 makes the value 5), or add/remove by writing +X (writing +5 in the window with 20, makes it 25).

![image60](https://user-images.githubusercontent.com/2079751/169414948-790bfafe-08c2-45ac-a5f0-2d28de1cc645.png)

* Right-click the damage roll in the chat window and click the effect you want in the window that pops up.

![image3](https://user-images.githubusercontent.com/2079751/169414963-4d55d922-45a5-4114-82d4-caefade03239.png)


## Consumables
Consumables are used the same way as attacks, but can be set to automatically consume the item when clicked.



# Custom Modifiers
This is where it can get a bit fiddly, but also where the SFRPG system shows one of its best features. For items or features you can add a custom modifier that is active either constantly, or as a roll formula that can be used contextually.

Using an android operative with the ghost specialization as an example, they wouldn’t get Constructed racial trait bonus to all saving throws, but would get it to some. They also wouldn’t get Trick Attack damage added to all damage rolls, but would get it to some. They would also want their operative weapons to use dex for attack but strength for damage. They would also get a free skill rank to Acrobatics and Stealth from Ghost, and their Trick Attack roll gets a bonus to its check. Let’s make those changes.

Most things on the character sheet show what its variables are called in the tooltip that pops up when you hover over it. For what we’re interested in, we want to know how to find the strength modifier.

![image51](https://user-images.githubusercontent.com/2079751/169414926-5ccab023-8523-4294-ac4a-dded707ea993.png)

Hover over Strength and it shows @abilities.str.value. Hover over the strength modifier and it shows @abilities.str.mod. 
First we fix the Survival Knife, keeping @abilities.str.mod in mind.

![image1](https://user-images.githubusercontent.com/2079751/169414958-3dd6df6e-b2be-466e-b03f-980e4b4e2b85.png)

Change Ability Modifier to Dexterity. Then make the Damage Formula 1d4 + @abilities.str.mod. The weapon now works as an operative weapon.

Adding Trick Attack as a custom modifier.

Add Trick Attack to your character sheet. Edit, then go to Modifiers. Click +Add, then Edit on the new modifier that popped up.

![image57](https://user-images.githubusercontent.com/2079751/169414938-a282efca-3868-484e-b3c7-37f61ca26da9.png)

![image44](https://user-images.githubusercontent.com/2079751/169414917-789c550d-d59e-4dff-b286-039efd060637.png)

Add a relevant Name and a Note that makes sense to you - they will be shown on the roll dialogue for damage. The Name will be what it’s called in the list and Notes will be the tooltip. 

Type is what kind of bonus type it is. Stacking works largely as intended, with a known issue on how it compares rolls with static modifiers. As an example, an Envoy that has added an insight Skill Expertise for Sense Motive, but also has another insight bonus to Sense Motive, will take the insight roll over the static roll even if the result was lower than the static bonus.

Effected Attribute is most of the commonly used things you want to change; attacks, damage, saves, hp/sp/rp, ac, skills, skill ranks, etc.

Trick Attack can either be added with Effected Attribute as Specific Weapon Damage and then choosing Small Arms for Specific Affected Value. If you do it that way, you’ll also want to add another similar modifier for Basic Melee (and maybe Advanced Melee if your operative is using that). That way the additional roll modifier will only show up on attacks with weapons of those types. Alternatively, you can add it with Effected Attribute as All Weapon Damage, but you’ll have to remember to not use it for weapons that can’t do Trick Attack. If you do it with Small Arms, as the example above, the damage roll with a Small Arms weapon will look like this.

![image49](https://user-images.githubusercontent.com/2079751/169414924-1b33b8bd-16de-480a-b279-42fdfe19b373.png)

If the box is checked, it’ll add 3d8 to the damage roll. 

Next thing with Trick Attack is that we want to add the +1 bonus the Ghost specialization gives. We could either do that by doing a Stealth roll and adding +1 as a Situational Bonus, we could do it as a macro, or we could add it to Trick Attack. It’s a bit of a hack, but let’s add it as a damage roll to Trick Attack, even if it’s not actually a damage roll. 
1. Go to Trick Attack
1. Edit
1. Details
1. Scroll down to Feature Attack and change it to something else - I personally use Utility
1. Click + on the Damage Formula line
1. Add the roll as you want it.
   1. Hovering over the Stealth skill (Ghost specialization’s Trick Attack skill), it says that it’s @skills.ste.mod. 
   1. In Damage Formula we write 1d20 + @skills.ste.mod + 1  ← the +1 is the bonus Ghost gives.

![image19](https://user-images.githubusercontent.com/2079751/169414991-6a6a7f5c-0f4c-4baa-9547-98fe6df24130.png)

The result is that the Trick Attack feature now has a Damage button that does the roll we want.

Let’s do Constructed as well, with a custom feature and modifier. 
1. Go to the Features page
1. Click +Add under Passive Features
1. Click Edit on the newly added feature
1. Modifiers
1. +Add
1. Edit

![image61](https://user-images.githubusercontent.com/2079751/169414951-dd7b308f-fba0-4255-988e-d386b0b02d86.png)

When you make a saving throw, Constructed will show up the same way Trick Attack did for a damage roll. It’s particularly useful that hovering over where it says Constructed shows what you wrote in Notes as a tooltip.

![image47](https://user-images.githubusercontent.com/2079751/169414921-910ca746-7783-447a-b0aa-b106af3ee429.png)

Finally, let’s add the two free skill ranks Ghost gives. Make a new feature (or add it to the Ghost specialization itself if you’ve dragged it to your sheet). 
1. +Add a passive feature
1. Go to Modifiers tab
1. +Add
1. Edit
1. Add a Name and Notes that make sense.
1. Under modifier, write @classes.operative.levels - since we don’t want it to go up if we add a level of another class, we’ll have to specify which class it is. This way it will scale with every operative level you take. 
1. Make it Modifier Type Constant, and make sure it’s enabled.

![image53](https://user-images.githubusercontent.com/2079751/169414929-6e258a3d-4d27-4b23-84d6-bea0df659756.png)



# Common Modifiers
Expanding on the custom modifiers in the section above, here are some common modifiers (Work In Progress).


## Weapon Specialization
Since there are four values of Weapon Specialization (0.5 per level, 1 per level, 1.5 per level and 2 per level), adding them has to be done with care, particularly as they can overlap. Adding the 1 per level weapon specialization is easy enough. The modifier is @details.level.value, the Effected Attribute is Specific Weapon Damage, and Specific Affected Value is the weapon type you want to add.

![image55](https://user-images.githubusercontent.com/2079751/169414935-11e6dba9-ecbc-4642-aa5b-83e00f754823.png)

But what if you want to use a Basic Melee Weapon that is also Operative? Since you only add half a level to those, and you’ve already added full level to Basic Melee Weapon, you have to subtract half a level from Operative Weapons.

This time the modifier is -ceil(@details.level.value/2). Ceil means it rounds up, which is correct for our way of dealing with Operative Weapons. Since we’ve already added Basic Weapons to add 1 per level, if we want Operative to be added at 0.5 level (rounded down), we need to remove 0.5 from 1 but rounded up. 

The Effected Attribute is Weapon Property Damage and Specific Affected Value is Operative.

![image9](https://user-images.githubusercontent.com/2079751/169414971-978f6cec-704d-4de1-8721-fea34bdd02bb.png)

Adding Weapon Specialization for natural Unarmed Weapons is trickier since there is no Specific Affected Value we can use to target only Unarmed Weapons.

Instead, add a Roll Modifier for all Melee Weapon Damage and only tick the box when you’re doing an unarmed attack.

You’ll have to make a custom Unarmed Weapon item, let it be Weapon Type: Basic Melee. Add a new modifier for Basic Melee, like the first one, but make it add half level and as a Modifier Type: Roll Modifier. This time, use floor(@details.level.value/2) as a Modifier, so it rounds down.

![image52](https://user-images.githubusercontent.com/2079751/169414928-ee33ee2d-88b2-423a-b1f7-6ffe3d2e1edf.png)

What that does is it gives you the option to add half your level to damage when rolling a Basic Melee weapon. 

![image54](https://user-images.githubusercontent.com/2079751/169414933-43c21c82-32bb-4fd6-94f5-c5f7550596af.png)

What this does to the damage is that it adds +1 per level from Basic Melee Weapon specialization, and another +0.5 if the box is ticked. The player just has to make sure the box isn’t ticked when they’re using a melee weapon that isn’t Unarmed. 

There is a pitfall with setting up Weapon Specialization this way, that there’s no real, non-hacky, way around at the moment. If you have a character that uses an Advanced Weapon without having the Weapon Specialization for it, if it’s also Operative it will add the 0.5 Weapon Specialization from the Operative Weapon modifier. If that’s the use case, consider adding the Operative modifier as a Roll Modifier.



# Actor Resources
Actor Resources are a way to track actor-specific things. Those resources can then be used to set up scaling modifiers (such as negative levels) or toggling modifiers on and off. Very handy.

Under the Features page, click +Add on the Actor Resources line. 

![image63](https://user-images.githubusercontent.com/2079751/169414955-8efafcc0-d749-4c02-a47f-81be179bf8a9.png)

Type and subtype are just its name, but also allows you to set it up as a way to track modifiers elsewhere. @type.subtype.base or @type.subtype.value lets you use the actor resource as a modifier - just like you would use @details.level.value to get a character’s level - and is also what you’d use to show it in Token Tooltip Alt. Base is its current value. Value range is its minimum and maximum value. Look in the macro section for a quick and easy way to change resource values.


## Solar Attunement
![image56](https://user-images.githubusercontent.com/2079751/169414937-732c7c00-7fb3-4a53-941a-fa7cbe0fc9ed.png)

Setting up one resource for each attunement mode would look roughly like this. Value range is 0 (unattuned) to 3 (fully attuned). The Conditional Visualization is interesting as it’ll change the icon and name of the resource in the combat tracker depending on its value. 

![image24](https://user-images.githubusercontent.com/2079751/169414999-f7890ae2-6d6e-4b39-84fc-d83ab63985dd.png)![image50](https://user-images.githubusercontent.com/2079751/169414925-3a95891a-0247-4ea9-8b26-50b0141470de.png)

Photon mode adds damage whenever it’s active, and thanks to the Actor Resources we can add that as a modifier.

In the modifier field, you can start with: max(0, sign(@resources.attunement.photon.value))
What it does is, simply put, “do the mathy stuff if resources.attunement.photon.value is 1 or more”. Less simply put, sign() returns -1, 0, or 1, depending on whether the parentheses value is negative, 0 or positive. max() returns the larger numbers of the two. So if sign() is -1 or 0, max(0,sign()) will return 0. So if you put max(0, sign(ANYTHING 1 OR GREATER)) you can multiply it with whatever comes after to keep the value: it’s simply multiplied by 1. This needs examples.

Photon Mode insight bonus is 1, and increases by 1 at 6 and every sixth level. You can either set it manually to just be the value you know it will be, or you can set it to automatically scale.

Manually update: max(0, sign(@resources.attunement.photon.value))*1
Change the 1 at the end to be the value you want it to be when attunement.photon is positive. The line means “if photon mode is on, add the value at the end”.

Automatically scale: max(0, sign(@resources.attunement.photon.value))*(1+(floor(@classes.solarian.levels/6)))
Same thing, it’ll multiply with whatever is after the first part of the line, and floor(@classes.solarian.levels/6) will handle the scaling at every sixth level (solarian levels divided by 6, rounded down). 

Put this into practice by making a new modifier under Attunement (or under any feat you prefer). Name and notes to something descriptive. Type insight, Effected Attribute to all attack damage. Constant modifier. 

![image10](https://user-images.githubusercontent.com/2079751/169414973-cdc0e796-ffc2-4552-9c4c-f8cf3cfc8cfa.png)

Now it’ll only add the insight damage if the character is attuned to Photon. 

If you want to, you can have the same resource handle both of the Attunement modes. Set the range to -3 to 3. Let’s say we’re making Graviton active on -3 to -1. The start of the modifier would then be: max(0, 0 - sign(@resources.attunement.photon.value))

It works exactly the same way, but by adding 0 - in front of sign(), it’ll now check for if the resource value is -1 or less.


## Stacking bonuses or penalties
Another way to use actor resources is as a basis for scaling modifiers. Let’s use negative levels as an example. Each negative level adds some penalties, and they stack with the number of negative levels on the character. This example will focus on the AC penalty, but it works the same for the other ones as well.

New Actor Resource called Negative Levels, i called it type: negative and subtype: levels, range 0-20. In the modifier window, we can now reference @resources.negative.levels. Set up a new modifier. Name and notes as something descriptive. Modifier -@resources.negative.levels. Effected Attribute to Armor Class Both. Constant modifier. For every value of the negative level resource, the character’s AC will go down by 1. 

![image41](https://user-images.githubusercontent.com/2079751/169414914-f66db3a6-58c1-48b5-bce9-e5574eb57383.png)

Set up each of the modifiers you need for the Effected Attribute.



# Your token
Right-clicking your token brings up a few buttons. By default, on the left side from top to bottom is Elevation, Configuration and Targeting. On the right side it’s Assign Status Effects and Toggle Combat State.

![image40](https://user-images.githubusercontent.com/2079751/169414913-03f488d8-db5f-4463-8834-e67518eac9f5.png)

Elevation is neat for keeping track of elevation in zero-g situations or during flight. Write a number and hit enter, and it’ll show just above the token.

![image11](https://user-images.githubusercontent.com/2079751/169414974-e23deddd-3fd0-4b9d-845e-0c4485d888f1.png)

Configuration opens up the token settings, which has a bunch of different settings, many of which are mostly up to the GM to set. 

![image43](https://user-images.githubusercontent.com/2079751/169414916-fdd573f9-7ee6-40af-9a96-4d4217a40a9c.png)

Token Name is what is displayed under your token. 

Display Name changes under which conditions the name is visible, with options like Always, Hovered By Anyone, Hovered By Owner, Never Displayed, etc. 
Represented Actor is which character sheet the token pulls its information from.

Link Actor Data is whether changes made to the token, once placed on a scene, will modify things on the character sheet it represents, and vice versa. As a player, you likely want Link Actor Data enabled all the time. But for a bit of an explanation, when an Actor is placed on a scene, it creates a token that is not the same object as the Actor. This is helpful for things like if a GM wants to have four enemies of the same type but don’t want all of them to have their hp reduced when one takes damage. When you double-click a token, the character sheet opens, and it’ll say which sheet is opened at the top left. It’s either [Token] Actor Name or just Actor Name. Modifications made to the character sheet that says [Token] Actor Name (or Token resource bars) will not carry over to the Actor itself. Basically, as a player, check if the setting is enabled by either going into the configuration or double-clicking your token and checking what name it says in the top window frame.

Token Disposition changes the outline color of the token. Green for friendly, orange for neutral, red for hostile.

Another important tab is Resources.

![image31](https://user-images.githubusercontent.com/2079751/169414899-b24ae9bb-f036-45bd-9433-9d0afcb1f011.png)

This is for the resource bars that can be above and below the token. Display Bars have the same settings as Display Name under the Character tab; Always For Everyone, Hover for Everyone, Hover for Owner, Never Displayed, etc. 

Bar Attribute has a bunch of things you can track on your character. For ease of use, I recommend Stamina Points and Hit Points, since that lets you change it easily by editing the windows. But it can also show things like how many spell slots you have available for a specific spell, EAC/KAC, or plenty of other things. Just pick what you want from the drop-down menu (attributes.hp for Hit Points and attributes.sp for Stamina Points) and it’ll pull the information into Bar Data. Bar 1 is at the bottom, Bar 2 is at the top.

![image28](https://user-images.githubusercontent.com/2079751/169414894-d916c353-3c4b-4aea-8279-98081ad10136.png)

Assign Status Effects allows you to toggle conditions the same way you can from the character sheet’s modifiers page. 

Toggle Combat State adds the token to the Combat Tracker, or removes it if it’s already there.



# Combat Tracker and Initiative
When the GM has added an encounter, as a player you can add yourself to the combat tracker, assuming you have a token on the scene where the combat is activated. Click the die next to your character to roll for initiative.

![image2](https://user-images.githubusercontent.com/2079751/169414960-57758038-a4e2-44f7-8e0c-a3adc99166a0.png)

During your turn, the combat tracker gets an extra button at the bottom, End Turn, which you can click to end your turn.

![image46](https://user-images.githubusercontent.com/2079751/169414920-7bd88803-9608-4422-ad82-2285269be4cb.png)



# Macros
Macros are made with JavaScript and there are a lot of good resources out there that can help you with that. I’ll give a quick example, though.

Let’s say you’re a mechanic that picked up the Energy Shield mechanic trick. It takes your mechanic level and adds your int modifier as temp hp. 

```js
let playerActor = canvas.tokens.controlled[0].actor;
let actorLevel = playerActor.data.data.classes.mechanic.levels;
let actorIntMod = playerActor.data.data.abilities.int.mod;
let energyShield = actorLevel + actorIntMod;
playerActor.update({
  data: {
    attributes: {
      hp: {
        temp: energyShield
      }
    }
  }
});
ChatMessage.create({
  user: playerActor,
  speaker: ChatMessage.getSpeaker({token: actor}),
  content: `Activating Energy Shield. Beep-beep-boop.`
});
```

It gets the target token (or, if you only have owner permission for one token, it gets that one), gets your mechanics level, gets your int mod. Updates the temp hp attribute. Then spit out a chat message.

A very useful macro is the one that lets you change Actor Resource values with a single click. It’s a rather large block, grab it all.

```js
/*
Adds or Subracts 1 usage from a listed Starfinder resource.
Change "TYPE" and "SUBTYPE" to those listed in the resource details, keeping " "
    • SELECT A TOKEN FIRST
    • Click to subtract
    • Shift-Click to add
    • Alt-Click to reset
    • Ctrl-Click for minimum value
    • Ctrl-Shift-Click for maximum
*/
(()=> {
    if (!token)
    {
        return ui.notifications.error("Please select a token first");
    }

    // Set the type and subtype of the resource
    const resourceType = "solarian"; // e.g. solarian
    const resourceSubtype = "stellarMode"; // e.g. stellarMode

    const resource = token.actor.getResource(resourceType, resourceSubtype);
if (!resource)
    {
        return ui.notifications.error("Token does not have this resource available.");
    }

    const base = resource.data.data.base;
    const min = resource.data.data.range.min;
    const max = resource.data.data.range.max;


    let newBase = base;
    if (event.altKey)
    {
        // Reset
        return token.actor.setResourceBaseValue(resourceType, resourceSubtype, 0);
    }

    if (event.ctrlKey)
    {
        if (event.shiftKey) {
            // Maximum
            return token.actor.setResourceBaseValue(resourceType, resourceSubtype, max);
        } else {
            // Minimum
            return token.actor.setResourceBaseValue(resourceType, resourceSubtype, min);
        }
    }

    if (event.shiftKey)
    {
        // Increment
        if ((max || max === 0) && base >= max)
        {
            return ui.notifications.error(`${resource.name} already at the maximum value of ${Math.abs(max)} for resource`);
        }

        newBase = Math.min(base + 1, max);
    }
    else
    {
        // Decrement
        if ((min || min === 0) && base <= min)
        {
            return ui.notifications.error(`${resource.name} already at the maximum value of ${Math.abs(min)} for resource`);
        }

        newBase = Math.max(base - 1, min);
    }

    return token.actor.setResourceBaseValue(resourceType, resourceSubtype, newBase);
})();
```



# Modules
Foundry VTT is easily modifiable through modules, which are community-made addons/plugins. Some of them are specific to a game system or systems, while others are system agnostic. While no modules are required, there are some that are very handy and that we recommend. For a list of these, see the [FAQ page](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/Frequently-Asked-Questions#what-are-some-recommended-modules-for-starfinder).



# Being a Starfinder GM in Foundry
The Starfinder system aims to make it as easy as possible to be a GM using the system. For instructions on how to GM a game using the system, please see the [GM Guide](https://github.com/foundryvtt-starfinder/foundryvtt-starfinder/wiki/GM-Guide).