# Note: this document is for drafting the combat design and is a work in progress. We welcome your contributions!

Based on OA Basic rules (https://github.com/openadventure/Open-Adventure/blob/master/rulebook/biem/openadventure_basic.pdf) with some house rules to fit the mud setting. 

Real-time

Using Action Points (AP) and action delays  (not cooldowns/balance). 

The reason for action delays rather than cooldowns/balance is that balance systems are more favorable to automatic scripting. 

A standard roll in OA results in a number from -5 to 5. We may change the standard roll for Ainneve but the important point is that it is a range from negative to positive. 

## Action Points

* The motivation for APs is that it gives a feeling of turn-based combat (which OA uses) but is more suited to a real-time mud environment. 

* Combatants get more APs every six seconds. 

* Amount of APs based on Stamina secondary trait. 

## Initiative, Surprise, and Perception

* A combatant can gain Surprise if the adversary fails a perception check.

* Winning a perception check for initiative adds APs for the combatant at the start of combat. 

## Range

Combat takes place on a linear range field, its length determined by the room’s terrain, size, and ambient conditions such as weather and light levels. The two sides in the battle start at opposite ends of the field. 

## Formations

A PC group can travel in a formation (e.g. tanks in front and ranged attackers in back). If so, the group starts the battle arranged in the same way on the range field. 

### Combat action examples

* Unarmed attack
* Melee attack
* Ranged attack
* Cast spell
* Move on range field
* Drop item
* Get item
* Wield item
* Wear item
* Use item
* Change stance (standing, prone)
* Dodge
* Aiming


## Unarmed attacks

Use Dexterity trait as attack rating. 

### Examples of unarmed attacks
* Kick - +2 to attack but cost more APs, -1 defense if attack does no damage
* Strike - half as many APs as kick
* Wrestle
* standing
* clinching
* take-down
* pinned
* thrown (see p. 88 OA basic rules)
* Tackle

### Melee attacks

Must be adjacent on range field, unless melee weapon has reach. 

(Standard roll + attack rating) - (defender defense rating) = damage amount

### Ranged attacks

(Standard roll + weapon range) = attack range

If target within attack range:

(Previous standard roll from range check + attack rating) - (defender defense rating) = damage amount


### Temporary Damage

A combatant may choose to inflict a loss of Stamina points, rather than Health points, to subdue their opponent. 


### Power Points (PP)

For every +1 on a standard roll the combatant earns 1 PP which can be used for attacks, defense, abilities and other effects. 


### Targeting

The hit target modifies the damage done.  

* Legs and feet = 1x damage
* Arms and hands = ½ x damage
* Torso = 1x damage
* Head = 2x damage


List of Conditions

Bleed: Make a fortitude save for every bleed condition, if successful remove it, if not -1 HP

Blind: -4 to attack and defense, ‘partial blind’ is -2

Burning: -2 HP every 6 seconds

Freezing: Fortitude save, if failed -1 Stamina and -1 to all saves for every Freezing condition


... -- conditions to implement will depend on gameplay (monsters, spells, abilities, etc.)
