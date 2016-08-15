## Note: this document is for drafting the combat design and is a work in progress. We welcome your contributions!

Based on OA Basic rules (https://github.com/openadventure/Open-Adventure/blob/master/rulebook/biem/openadventure_basic.pdf) with some house rules to fit the mud setting. 

Turn-based. 

A standard roll in OA results in a number from -5 to 5. We may change the standard roll for Ainneve but the important point is that it is a range from negative to positive. 

## Initiative, Surprise, and Perception

* A combatant can gain Surprise if the adversary fails a perception check when the adversary initiates combat.
* In OA rules, a representative from each party makes an Initiative roll that determines the order each party takes its turn. Turns are taken sequentially, and each combatant waits for the others to finish during the others' turns.
* Proposal: instead of taking turns sequentially, we do an Initiative roll at the start of each turn, allow all combatants to declare their actions at the same time, and use the results of the Initiative roll to determine the order in which to apply actions and resolve combat for that turn.

## Range

Combat takes place on a range field, its length determined by the room’s terrain, size, and ambient conditions such as weather and light levels. The two sides in the battle start at opposite ends of the field. 

## Formations

A PC group can travel in a formation (e.g. tanks in front and ranged attackers in back). If so, the group starts the battle arranged in the same way on the range field. 

## Declaring Actions

Within a turn, characters involved in combat declare their actions. Actions can include any number of "free" actions, two "half-turn" actions, one "full-turn" action, or one "half-turn" and one "full-turn" action. In the last case, the full turn action will complete during the first half-turn of the character's next turn, and that character will only be able to enter the second half-turn's action in their next turn.

We will not be implementing "Delayed Actions."

### Combat action examples

#### Free actions
* Drop item
* Lie prone
* Speak
* Emote
* End spell

#### Half-turn Actions
* Unarmed attack
* Melee attack
* Ranged attack
* Cast spell
* Move on range field
* Get item
* Wield item
* Wear item
* Use item
* Stand from prone
* Dodge
* Aiming

#### Full-turn Actions
* Wrestle
* Light a torch

## Unarmed attacks

Use Dexterity trait as attack rating. 

### Examples of unarmed attacks

* Kick - full turn action; -1 to attacker's defense next turn if the kick does not do at least 1 damage
* Strike - quarter turn action; allows two attacks per half-turn action
* Wrestle - full turn action; if successful, allows the attacker to change defender's wrestling position or perform martial throw (see p.88 OA Basic)
* Tackle - full turn action; only valid if attacker previously moved at least 4 spaces toward defender; if successful, change wrestling position by 2 OR knockback 2 

** Wrestling Positions **
* standing
* clinching
* take-down
* pinned

### Melee attacks

Must be adjacent on range field, unless melee weapon has reach. 

(Standard roll + attack rating) - (defender defense rating) = damage amount

### Ranged attacks

(Standard roll + weapon range) = attack range

If target within attack range:

(Previous standard roll from range check + attack rating) - (defender defense rating) = damage amount


### Temporary Damage

A combatant may choose to inflict a loss of Stamina points, rather than Health points, to subdue their opponent. 

_Implementation question:_

* Should this involve commands that change the state on a character, such as entering `subdue` to set your character to inflict damage against Stamina rather than Health, and entering `kill` to set the character back?
* Or would it be better to have two separate commands that are always available, such as `subdue` and `attack`?

The second option would be somewhat complicated for unarmed combat, which requires that the character specify whether they want to "strike", "kick", or attempt to "wrestle" the opponent.

### Power Points (PP)

For every +1 on a standard roll the combatant earns 1 PP which can be used for attacks, defense, abilities and other effects. This mechanic may require prompting characters for choices during combat resolution.

### Movement

OA rules allow a character to spend their entire allowance of MV points to move as a half-turn action, meaning a player can spend 2xMV in one turn. Since we are using more of a linear range field model, this may be a bit excessive (and would be awkward to track/implement, since MV point replenishment is already handled in `at_turn_start`. For initial implementation, let's allow characters to spend all of their MV points in a single half-turn action, but not replenish them mid-turn.

OA rules also allow characters to spend SP to move additional spaces when they are out of MV points.

### Targeting

Characters may opt to spend a half-turn action "Aiming" before their attack. When doing an Aimed Attack, after the attack roll but before damage is applied, a _1d6_ roll is made to determine which body part the aimed attack strikes, following the table in the _Basic Rulebook_. Once the target is determined, the attacker can then spend any PP they have to add or subtract 1 damage for each PP spent.

There is also language that says at the GM's discretion, any attack could have a body part roll and corresponding damage modifier. _Question:_ should this be implemented on all attacks?

The hit target modifies the damage done.  

* Legs and feet = 1x damage
* Arms and hands = ½ x damage
* Torso = 1x damage
* Head = 2x damage


List of Conditions

* Bleed: Make a fortitude save for every bleed condition, if successful remove it, if not -1 HP
* Blind: -4 to attack and defense, ‘partial blind’ is -2
* Burning: -2 HP every 6 seconds
* Freezing: Fortitude save, if failed -1 Stamina and -1 to all saves for every Freezing condition
* Surprised: Take no actions this turn. Remove one surprise token at end of turn.

... -- conditions to implement will depend on gameplay (monsters, spells, abilities, etc.)
