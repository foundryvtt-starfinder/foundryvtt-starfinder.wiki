So, you want to help with data entry for the system. Great! Here are some guidelines and principles to stick to. This guide assumes you're familiar with *how* to enter data, as described in [Contributing.md](https://github.com/wildj79/foundryvtt-starfinder/blob/development/CONTRIBUTING.md), as well as Foundry's text editor features.

# Useful tips, tools and modules
The following are a few things to assist you in data entry.
* **[Quick Insert](https://foundryvtt.com/packages/quick-insert/)**: This handy module lets you quickly search for items in every compendium at once. By default, you can open the search window with Ctrl + Space. Additionally, when you open the menu when editing text, you can quickly insert a compendium link to that item. Opening the menu with text highlighted will automatically put that text in the search window. Overall, this module dramatically speeds up populating text with compendium links.
* **[Starfinder Statblock Parser](https://foundryvtt.com/packages/sfrpg-statblock-parser/)**: Made by our very own Deepflame, this module quickly creates an actor from a Paizo statblock, such as one from a PDF, or Archives of Nethys, with very accurate results. This module is essential when entering NPCs or Aliens.
* **[Notepad++](https://notepad-plus-plus.org/)**: While any text editor will do, I personally swear by Notepad++ for its excellent JSON and JS features. I have it set up to show in bright red when there are any unpaired brackets, which stops errors before they can mess you up.

### Keyboard Shortcuts
* **Ctrl + Shift + V**: This pastes the text on your clipboard without pasting formatting. Great for copying from Archives of Nethys, as otherwise, the text will still have their HTML attached.
* **Windows + V**: This command opens a menu with the last 30 things you copied to your clipboard, very useful for when you accidentally copy over what you initially meant to in the first place.

# Data Entry Principles
* **Single-space descriptions for feats, abilities, spells, etc.** Double-spaced text can cause messy HTML. Text from Archives of Nethys may be double-spaced, so ensure you single-space it before pushing it to the system. In other words, a line should be wrapped in a `<p>` tag.
* **Stick to the source material, even if there's an error**. <u>This includes bolding, italics, underlines etc.</u> However, as described below, you can alter formatting if you believe it to be beneficial, but do not alter the actual text of an item, even if there's an indisputable typo. The exception to this is compendium links. The labels of compendium links don't have to follow the exact original text. For example, if you had `you must have the trick attack class feature`, you could insert the compendium link as `you must have the @Compendium[blah blah]{Trick Attack (Ex) class feature`.
   * This also means leave in page references.
* **Only add a compendium link the first time something is mentioned.**  For example, in the following: `On a success, the target is staggered for 1 round. On a failure, the target is staggered for a minute.`, you'd only add a compendium link for the first `staggered`.
* **Any notes about system functionality should be in italics**. For example, if a feature requires a choice by the user, you may add "*You can select the affected skill by changing the Specific Effected Value in the modifiers tab*".

![image](https://user-images.githubusercontent.com/77904738/169626310-5feca384-f799-4081-9f1f-92e627901857.png)

* **Source formatting is in the format `[book acronym] pg. [page number]`.** This is outlined in Contributing.md.
* **Set images when you can, but it's not essential**. You can use any image included with Foundry (mainly the `icons` folder), or anything within the system (`systems/sfrpg/icons`).

# Modifiers
Modifiers are a fundamental element of data entry. You should try to add modifiers wherever possible. 
* **The name of the modifier should be the name of the ability**. If an ability grants multiple modifiers to different attributes, append them with what they affect. For example, you may name the modifiers of a feature that granted 2 modifiers `[Feature name] - [Affected Attrbiute]` (slightly different for situational modifiers, see below).
* **Source should be the name of the ability.**
* **Notes should be the ability's text that describes this modifier**. You *can* alter this text slightly to focus only focus on that modifier.
* **If a modifier is constant, set it as a constant modifier. If it's conditional, set it as a situational modifier.** For example, [Weapon Focus](https://www.aonsrd.com/FeatDisplay.aspx?ItemName=Weapon%20Focus) is a constant modifier to a specific weapon type, while something like [Without a Trace](https://www.aonsrd.com/OpExploits.aspx?ItemName=Without%20a%20Trace) is conditional to an opposed skill check. Also, for situational modifiers, you may wish to append the condition to the Modifier Name, something like `[Ability Name] - Survival to Track`.

## Modifier Formulas
Modifiers accept 3 fundamental types of value.
1. A standard number (usually an integer, but can be a float): E.g +1, -2.
2. A dice roll (situational modifiers only): E.g 1d6, 2d12.
3. Roll syntax modifiers: E.g @details.level.value, @classes.soldier.levels, @abilities.wis.mod. You can view these by hovering over a value on the character sheet.
These fundamental values can be used in several ways, however.
* Any mathematical operation can be performed. `+`, `-`, `*`, `/` or even `^` if you're evil.
* Methods from Js's `Math` class can be used. The following are a few examples.
    * `floor()`. Rounds down. E.g `floor(@classes.mystic.levels/2)` will return 3 for a level 7 mystic.
    * `ceil()`. Rounds up.
    * `round()`. Rounds to the nearest integer.
    * `max()`. Returns the maximum of the inputted arguments.
    * `min()`. Returns the minimum of the inputted arguments.
    * `sign()`. If the input is positive, return 1. If it's negative, return -1. If it's 0, return 0.

Using the above, you can automate all bonuses, even scaling ones (Working out such a scaling formula is mostly trial and error). However, these formulas can be extremely long and look ugly. (Here's what Expertise would look like using this method `1d(6 + (floor(@classes.envoy.levels/13)*2)) + min(max((@classes.envoy.levels)-4, 0), 1) + floor(@classes.envoy.levels/8.5) + max(floor(@classes.envoy.levels/20), 0)`)

## The Magic of lookupRange

To avoid that however, you can use `lookupRange()` to automate scaling bonuses. lookupRange takes an input and compares it to a list of key-value pairs, and returns a specified value. The syntax is as follows:
```
lookupRange(input, default value,
minimum value, returned value,
[repeat...])
```
As an example, the following is [Mystic Cure](https://www.aonsrd.com/SpellDisplay.aspx?ItemName=Mystic%20Cure&Family=Mystic%20Cure)'s formula: `lookupRange(@item.level, 1, 2, 3, 3, 5, 4, 7, 5, 9, 6, 11)d8 + @abilities.wis.mod`. @item.level is the spell level, meaning at 1st level (and by default) it returns 1, which becomes 1d8. Then at 2nd level, it returns 3, and so on. Note that if you were to remove `3, 5` and you inputted 3rd level, it would defer to the next lowest value, in this case 2nd level. You can use that for a modifier that only comes online at a certain level. E.g `lookupRange(@details.level.value, 0, 10, 3)`. This will return 0 until level 10, where it'll return 3.

# Specific item formatting

## Class features
Class features are relatively straightforward, as they mainly consist of the feature's text. Most of the time, try and stick as close to the original text as possible, including italics, lists and bolds. However, if a certain format would work better in the VTT, you can take creative liberties. 
* **At the top of a "child" feature is a link to the parent feature.** If a feature has a "parent", that parent is linked at the top of the item's description, on its own line, in the format `>[link to parent]`. For example, an Operative Exploit would link to the Operative Exploit class feature, which itself would link to the Operative class.

![image](https://user-images.githubusercontent.com/77904738/169626191-a82577c5-d828-40aa-96a3-50a3d9a93e14.png)
![image](https://user-images.githubusercontent.com/77904738/169626204-77e1025f-a02d-41d5-8d81-a18260923548.png)

* **If the feature takes an action, set the activation cost accordingly**. For example, [Get 'Em](https://www.aonsrd.com/Improvisations.aspx?ItemName=Get%20%27Em) takes a Move Action, and is set accordingly. Remember to set it to **1** of the relevant action.
* **If the feature has a target/duration, set them accordingly**. This requires a bit of interpretation on your part. Usually, copy/pasting a relevant chunk of text into the duration/target box will do.
* **If the feature has a saving throw, set the DC in the details tab using roll syntax**. For example, say you're entering an Envoy Improvization with a Will save. In the details tab, set Action Type to Saving Throw, then at the bottom, set the saving throw type and descriptor (normally negates for a class feature). The DC for a class feature is usually `10 + half your level in the class + your key ability mod`, so for our Envoy Improvisation, the DC would be `10 + floor(@classes.envoy.levels/2) + @abilities.cha.mod`. You can easily adjust that formula by replacing the class name or the ability score. Ensure Ability Modifier is blank.

![image](https://user-images.githubusercontent.com/77904738/169628583-7077de37-1e92-4890-87c7-92b0d4d7d314.png)

* **Set Requirements to the minimum level required**. For a standard class feature, this is the level at which the feature is granted. For something like an Envoy Improvization, this is the minimum level required to take it. For example, Get 'Em has "2nd Level". This is done in ordinal form, e.g "3rd Level" or "17th Level" as opposed to something like "Level 7".
* **Feature names use Title Case and include the ability type**. E.g `Trick Attack (Ex)` or `Spell Cache (Su)`.
* **For class features such as Envoy Improvizations, remember to add a compendium link to the new item in the main class feature's list.**

![image](https://user-images.githubusercontent.com/77904738/169630696-a8cbe043-f68a-4d37-9967-eaaa7fb86dcb.png)
![image](https://user-images.githubusercontent.com/77904738/169630690-24006a83-fbe6-47bb-93a8-fe1c6edaa395.png)

### Alternate Class Features
* **The "This alters/replaces..." line is bolded and on a new line.**

![image](https://user-images.githubusercontent.com/77904738/169626532-9e7a1ab5-a841-4c47-afec-3bafe442c45b.png)

## Feats
* **Separate the flavour text and rules text with a `<hr />`**. This can be done with the horizontal line button in the text editor. Prerequisites also go above the line, below the flavour text.
* **Leave requirements blank**. Prerequisites are to be listed within the feat text as above.
* **Bold "Benefit:" and "Normal:"**. Each entry has its own line/`<p>`.
* **Set action types/Save DCs/targets/durations etc. as you would a [class feature](https://github.com/wildj79/foundryvtt-starfinder/wiki/_new#class-features).**

## Spells
* **If a spell "functions as another", copy/paste that spell's text into the initial spell's description**. Include this under a `<h1>` heading, and set the heading text as a compendium link to the spell.

![image](https://user-images.githubusercontent.com/77904738/169629856-f84ebfd9-9a2c-483e-a45b-b66deedd56df.png)

* **Alternate versions of spells have their specific word at the end** For example, `Mystic Cure, Mass`.
* **Variable level spell options are in bold**.

![image](https://user-images.githubusercontent.com/77904738/169629308-fc5c70d0-deb2-4ad4-987f-34c178c2937a.png)

* **Set action types/Save DCs/targets/durations etc. as you would a [class feature](https://github.com/wildj79/foundryvtt-starfinder/wiki/_new#class-features).**
    * If the spell has a spell attack, set Action type to melee/ranged spell attack. Then, change Ability Modifier to Strength/Dex accordingly. If the spell lets you use your Key Ability Score instead, leave Ability Modifier Blank. Don't forget to also set the Action Target too.
    * Set the save type and descriptor accordingly, but leave the DC calculation blank, as the system automatically calculates DCs.
* **If a spell has multiple pools of damage, add them as separate damage sections**. E.g If a spell does 2d8 acid damage and 2d8 fire damage, add those as two separate damage sections, named accordingly. You don't need to name damage sections if there's only one section.

## Races
* **Racial trait titles, as well as "Size and Type" and "Vital Stats" use `<h2>`, headigns within the flavour text like "Adventurers" use `<h3>`**.
* **Include modifiers for all core racial traits; you don't need to add modifiers for alternate racial traits**. At some point, we may move to an approach where racial traits are itemized, but that's purely hypothetical.
* **Alternate Ability Adjustments are entered as a separate item, identical to the main race item, except with differing ability adjustments.** Name the separate item as follows `[Race] ([Subrace])`. Additionally, add Alternate Ability Adjustments as a `<h1>` heading, and put the details of this subrace there with a `<h2>` heading.

![image](https://user-images.githubusercontent.com/77904738/169631669-a117aa86-6141-4534-9d43-8f43e4cf258a.png)

## Themes 
* **Theme Abilities use `<h2>` headings.** Headings use the format `[Ability Name] ([Ordinal Level])`.
* **Because abilities aren't itemized, you don't need to add modifiers for them.** Additionally, the 1st level ability is automated, so long as you set the theme ability and skill in the details tab.

## Archetypes
* **"Prequequisites" and "Alternate Class Features" use `<h1>` headings.**
* **Ability names use `<h2>`, and are in the format `[Ability Name - ([Ordinal Level])`.**
* **Some Archetypes may have more headings, in which case use `<h3>` and deeper as appropriate.** See Battle Leader for an example.
* **Similar to themes, you don't need to add modifiers for Archetypes**. Unless you're feeling particularly clever and want to use lookupRange to have a modifier come online at a specific level 🤷‍♂️.

## Equipment
While there are many categories of equipment, they all mostly follow the same set of fundamental guidelines.
* **Equipment names capitalize the first word of the name**. For example, `Skyfire armor, pinion`.
* **The "rank" of a piece of equipment is appended to the end of an item after a comma**. For example... `Skyfire armor, pinion` ;).
* **Leave the Proficient box unchecked**. Proficiency is automatically checked when adding an item to the character sheet.
* **Set Identified to checked**.
* **Unless you have a reason to, set quantity and pack size to 1**. Such a reason would be if you're adding ammunition, for example.
* **It's the default, but just so you know, set size and Dex mod to Medium and -5**. Of course, unless you're entering an item that specifies something different.
### Ammunition
TBD
### Augmentations
* **The mark of the augmentation functions in place of the rank in its name**. E.g `Vampire voice, Mk 5`
    * Mark is done as `Mk`.
* **If an augmentation has a table to show its function on different marks, include that table, in full, on all marks**. Make sure to clean up the styling on it if copying from AoN.
* **Set Bulk to -**.
### Consumables
* **Set the activation cost to the correct action type for activating the item**. Usually 1 Standard Action.
* **Set limited uses to 1 of 1 charges**. While I don't know of any, some items may have a greater number of charges; adjust accordingly.
* **Tick consume on use and destroy on empty**.
* **Set Action Type as appropriate**. Will usually end up being Healing or Saving Throw. Set them as described in class features.
### Containers
* *Tick "Contained items are counted towards character wealth**.
* **Add a storage section and set its max capacity**. Usually going to be a value in bulk for containers. E.g the Null-Space Chamber is set to Bulk and 25.
* **Set Accepted Item Types to include everything except Spells, Vehicle Attacks & Systems**. Most are set by default.
* **Tick "Contained items affect encumbrance"**. Unless you're dealing with an item that says otherwise, such as the Null-Space Chamber.