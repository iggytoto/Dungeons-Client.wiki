Armored unit that equipped with a two-handed longsword. Mainly specializes to soak damage or deal it based on equipment configuration. Balances between DPS and TANK.
***
![HumanWarriorImage1to2](https://user-images.githubusercontent.com/20386676/215025685-44e1e989-f8be-4682-831f-d319a2513588.png)
***

# Base stats
* HP: 100
* MS: 6
* ARM: 15%
* MR: 0%
* AS: 1
* AR: 2
* DMG: 50
* MANA: 50

# Skills
Human warrior skills is based on two pillars: offence and defence. Player can spend up to 6 points in human warrior upgrades.

## Defence
- Level 1: +50HP, +10%ARM, -.5MS
- Level 2: +75HP, +20%ARM, -1MS
- Level 3: +100HP, +25%ARM, -1.25MS
- Level 4: +125HP, +30%ARM, -1.5MS
- Level 5: +135HP, +30%ARM, +15%MR, -1.5MS

## Offence
- Level 1: +50%AS, +.1AR, +10DMG
- Level 2: +66%AS, +.11AR, +15DMG
- Level 3: +75%AS, +.12AR, +20DMG
- Level 4: +80%AS, +.125AR, +25DMG
- Level 5: +82.5%AS, +.125AR, +30DMG

# Skill

## Whirlwind
Warrior spins his sword around in spin-to-win fashion receives bonuses based on equipment and damages all enemies in radius of AR. Bonuses are described next based on equipment levels:
Spins on duration of seconds, damages all enemies in radius of AR on value of DMG every 1/AS second.
(Defence level, Offence level)
* (0,0) -> 3 seconds duration
* (0,1) -> 4 seconds duration
* (0,2) -> 5 seconds duration
* (0,3) -> 6 seconds duration
* (0,4) -> 7 seconds duration
* (0,5) -> 8 seconds duration
* (1,0) -> 4 seconds duration, +5%ARM
* (1,1) -> 5 seconds duration, +5%ARM
* (1,2) -> 6 seconds duration, +5%ARM
* (1,3) -> 7 seconds duration, +5%ARM
* (1,4) -> 8 seconds duration, +5%ARM
* (1,5) -> 9 seconds duration, +5%ARM
* (2,0) -> 5 seconds duration, +10%ARM
* (2,1) -> 6 seconds duration, +10%ARM
* (2,2) -> 7 seconds duration, +10%ARM
* (2,3) -> 8 seconds duration, +10%ARM
* (2,4) -> 9 seconds duration, +10%ARM
* (3,0) -> 6 seconds duration, +15%ARM
* (3,1) -> 7 seconds duration, +15%ARM
* (3,2) -> 8 seconds duration, +15%ARM
* (3,3) -> 9 seconds duration, +15%ARM
* (4,0) -> 7 seconds duration, +20%ARM
* (4,1) -> 8 seconds duration, +20%ARM
* (4,2) -> 9 seconds duration, +20%ARM
* (5,0) -> 8 seconds duration, + 20%ARM, +10%MR
* (5,1) -> 9 seconds duration, + 20%ARM, +10%MR

# Equipment override
Warrior can replace his equipment by the given item types:
- Swords, 1H sword will lead to penalty -50%AR
- Charms
- Armor, except shields