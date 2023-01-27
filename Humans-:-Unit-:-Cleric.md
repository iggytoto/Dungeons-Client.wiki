Ranged support unit specializes to debuff enemies or buff allies.
***
![HumanClericImage1to2](https://user-images.githubusercontent.com/20386676/215025057-48340be7-3cd0-4a85-ae97-feb9166977c8.png)
***

## Base stats
* HP: 25
* MS: 4
* ARM: 0%
* MR: 10%
* AS: 1
* AR: 10
* DMG: 25
* MANA: 150

## Skills table
Clerics are support units can be balanced between support allies or debuff of enemies. While discipline increases magic power of the cleric it has a choice of various additional skill options. 6 skill points allowed to spare.

### Discipline
- Level 1: +33% increased mana gain
- Level 2: +50% increased mana gain
- Level 3: +66% increased mana gain
- Level 4: +75% increased mana gain, basic attacks do magic damage instead of physical
- Level 5: +100% increased mana gain, basic attacks do magic damage instead of physical

### Shatter
- Level 1: -10 max mana, +5DMG

### Divine
- Level 1: -10 max mana, +10%MR

### Purge
- Level 1: -10 max mana, +5DMG

## Skill

### Multicast
Cleric provides massive attack on several targets, allies and enemies, allies gets buffs enemies gets debuffs. Number of targets is calculated on level of discipline and Shatter, Divine and Purge provides additional effects.
Base number of targets = 1, each level of discipline gets +1. At discipline level 5 multicast will target 6 targets.
Shatter on enemy hit will cause debuff to -25%ARM for 1+Discipline level seconds, on ally hit does +25%ARM for same amount of seconds.
Divine on enemy hit will cause magic damage equal 5*Discipline level, on ally hit heals ally for 5*Discipline level HP to ally
Purge on enemy hit will remove all positive effects from it, on ally hit will remove all negative effects

## Equipment override
Archer can replace his equipment by the given item types:
- Staff
- Charms