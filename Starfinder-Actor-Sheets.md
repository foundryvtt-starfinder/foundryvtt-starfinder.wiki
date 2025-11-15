There are six actor types in the Starfinder system: Player Character, Non-Player Character, Drone, Hazard, Starship, and Vehicle. Below are detailed the actor sheets for each of these types. Since some sections of the sheets will be similar or identical between actor types, the Player Character Sheet section will be fully detailed, and the sections for other actor types will focus on the differences

# Player Character Sheet
Below is the character sheet of the iconic character Raia, used as a reference in the following sections to explain the various parts of the character sheet. The sheet is made up of a Header and six tabs: Attributes, Inventory, Features, Spellbook, Modifiers, and Biography.

<img width="800" alt="Character Sheet" src="https://github.com/user-attachments/assets/45aa0826-f1f5-4a47-a6e5-50462b8f6f17" />

### Tooltips and Path References
In the Header and on the Attributes tab, many values will display a tooltip when hovered over. For calculated values, the tooltip will often specify the items or modifiers being used to calculate the value. In addition, many tooltips will show an _@path_ reference. This can be used in formulas to reference the value being hovered over.


## Sheet Header

<img width="800" alt="Character Sheet Header" src="https://github.com/user-attachments/assets/b7710995-c2ea-46cf-a871-487bebdcffe4" />

The sheet's header includes important information about the character including their name, portrait, level, amount of experience points, and experience points needed to level up. It also includes text input boxes for a character's species, theme, and alignment. Note that these boxes do not apply any mechanical benefits, they are present only for reference.

Below these text fields, there are 5 boxes. From left to right, these show the character's:
- Hit Points (HP): Current and Temporary Hit Points can be entered here, while the maximum value calculated from a character's Species and Class(es) is displayed.
- Stamina Points (SP): Current Stamina Points can be entered, and the maximum value calculated from a character's Class(es) and Constitution modifier is displayed.
- Energy Armor Class (EAC) and Kinetic Armor Class (KAC): Displays the character's calculated EAC and KAC. These also include buttons that can be pressed to take a 10 Minute or Full Rest, automatically applying the benefits from each.
- Speed: Displays a character's current main movement speed. Mousing over this will display all of the character's non-zero speeds along with their path references. Clicking on the gear button will open the movement speed editing dialog.

### Movement Speed Dialog

The movement speed dialog box can be used to set a character's base speeds. These can be modified by effects, items, and modifiers, with the final calculated speed shown on the character sheet. Setting a character's Main Movement to a particular type will show that type on the character sheet, and set it as the actor's token's default movement type when first placed onto a scene.

<img width="372" height="378" alt="Movement Speed Dialog" src="https://github.com/user-attachments/assets/9416286c-bf36-4f32-9e52-e3303cef9e87" />


## Attributes

Attributes have the basic character information; name, level, race, ability scores and modifiers, skills, speed, EAC, KAC, remaining HP/SP/RP, etc. Most things are calculated automatically based on other information.

Inventory is the character’s inventory. It also lets you use items from the inventory. 

Features shows your class, class features, feats, race, theme, and abilities.

Spellbook has your spells listed by their spell level, and also tracks how many spell slots you have per level.

Modifiers lets you toggle conditions (flat-footed, blinded, dazzled, etc), but also has two sub-pages, called Permanent and Temporary, which you can use to set modifiers for buffs and debuffs.

Biography is a page with a text editor where you can write whatever you want. Note that it’s the permission settings set by the GM that decides whether other players can see your sheet, and by extension what has been written here.

### Attributes page
HP/SP/AC/Speed

![image23](https://user-images.githubusercontent.com/2079751/169414998-5e614278-b47d-43b4-9e0e-5ec4443acb98.png)

You can manually edit current Hit Points and Stamina. If you want to take a short or long rest, press the corresponding buttons under EAC/KAC. Short rest automatically consumes a resolve point and gives you max SP. Long rest automatically recharges your spell slots, resolve points, stamina and 1HP per character level.

### Ability score
To change ability score, change the value in the bottom right corner of the ability score.

![image26](https://user-images.githubusercontent.com/2079751/169414891-0e02ee9a-ccef-4562-9166-2d2e6108bc29.png)

The number in the bottom left shows the ability score modifier. You can add ability damage, penalty and drain in the boxes above the ability score name.

### Skills
To change ranks in a skill, edit skill’s Ranks column. It automatically caps your ranks to your character level, and tells you how many skill ranks you have. If the Skill Ranks shows the incorrect amount (e.g. if you’re a human with additional skills), check the [custom modifiers](https://docs.google.com/document/d/1b46l_RUvwu1XsSloSG0LFnMHnQ_o7qC4qWYZSLs77NY/edit#heading=h.gajayzsnytpu) section.

![image22](https://user-images.githubusercontent.com/2079751/169414996-01317471-7a09-4a03-993f-c2d231c724a3.png)

Check mark before the skill’s name indicates whether it’s a class skill.<br/>
Asterisk after the skill’s name indicates whether it’s affected by armor check penalties.<br/>
Cross after the skill’s name indicates whether it’s a trained skill.

To edit a skill’s properties, right-click the skill. Besides changing class skill / armor check penalty / trained properties, you can also change which ability score the skill uses.

Saves, Initiative, CMD, BAB, Resolve

![image48](https://user-images.githubusercontent.com/2079751/169414923-fa7b8a4a-e938-4a6a-98c3-f3b7f746ce82.png)

You can manually add modifiers by entering them in the misc window, as well as modify your current resolve points.

### Misc information
![image36](https://user-images.githubusercontent.com/2079751/169414910-a938ad7c-aabb-4678-8ee8-9f4d4b2b07a4.png)

You can manually enter information for all rows, either by clicking the number or the edit button on the far right side. None of the information is used to automatically calculate anything.

~~Opening Special Traits by clicking the cog allows you to enable tracking Solarian Attunement in combat.~~ This has been removed from the system, and replaced with the much more robust [Actor Resources.](https://docs.google.com/document/d/1b46l_RUvwu1XsSloSG0LFnMHnQ_o7qC4qWYZSLs77NY/edit#heading=h.g9fa8hbo314w)

### Inventory
![image12](https://user-images.githubusercontent.com/2079751/169414976-559edef2-ad6f-415c-96bd-006365c2e939.png)

The inventory window automatically calculates wealth based on all items’ combined value, but does not take credits or UPBs into account. You can change your available credits and UPBs in the top right.

You can equip an item by clicking the checkbox on the far right (Laser pistol, azimuth is not equipped, but the Knife, survival is). You edit an item by clicking the edit button next to the checkbox, and delete an item by clicking the trash can. Clicking an item’s name expands the item’s description and shows basic information about the item; type, properties, range, etc.

If a weapon is equipped, you can make attack and damage rolls from the inventory sheet. If an armor is equipped, its AC values and armor penalties are automatically added to your character.

You can split a stack by right-clicking it. 

Move items into containers by dragging them to the container. Weapons are considered containers for weapon fusions and armors are considered containers for armor upgrades.

The blue bar at the bottom of the page shows how much you’re currently carrying, and what your total limit is. The halfway point marked on the bar is when you’re encumbered.

### Features page
![image62](https://user-images.githubusercontent.com/2079751/169414953-16388504-b156-4299-b145-7b0287c4dbee.png)

You can see, and edit, individual classes’ levels and what type of actions abilities are. Clicking an item’s name shows descriptions and details about the item.

### Spellbook page
![image33](https://user-images.githubusercontent.com/2079751/169414905-31633357-4310-48cc-a1dc-e3d020e16c87.png)

You can see spells’ levels and edit how many spell slots you have for a specific level, both current and total. Clicking a spell’s name shows its descriptions and some basic details about the spell. In this case, Acidic Mist shows its area size and type, what kind of action it is, range, and duration.

### Modifiers Page
![image21](https://user-images.githubusercontent.com/2079751/169414993-cf979fc7-f6ba-4491-8d64-ea553241ca14.png)

The modifiers page lets you toggle the common conditions, and it applies the appropriate modifiers. You can also add custom modifiers under the temporary and permanent pages.

### Biography Page
![image14](https://user-images.githubusercontent.com/2079751/169414984-170e5a51-f813-4b0b-9ae2-73f885fc2693.png)

Click the button in the upper right corner to enter edit mode.



# Non-Player Character Sheet

To Be Completed


# Drone Sheet

To Be Completed



# Hazard Sheet

To Be Completed



# Starship Sheet

To Be Completed



# Vehicle Sheet

To Be Completed