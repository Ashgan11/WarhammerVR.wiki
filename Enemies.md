# Fantasy
~~To be determined: What are players actually fighting? Tyranids, Lesser Chaos Daemons, Necrons?~~

We assume a Tyranid situation for now, going with a Genestealer/Hormagaunt-style enemy design.

![Genestealer - Dramatic](https://cdn.discordapp.com/attachments/954740733313708062/956188862739279992/latest.png)

# Types
To be determined: What types of enemies exist? E.g. Hormagaunt (Melee) / Termagaunt (Ranged), do variants exist, what do they do, what components do they have, etc.

**For now:** One enemy, melee. Two sets of arms (1 x claws, 1 x scythes)

# Attack Patterns
## Thrash
* Scratch at player
* Front-facing (mostly vertical and forward)
* Looped for a duration
* Low-end damage?

## Cleave
* Overhead **or** sideways swipe using scything arms
* Block needs to match the direction of the swing (overhead or sideways)
* One-off attack, i.e. it hits or it doesn't
* Can be parried by pressing the block button at the correct time

## Leap
* Crouch wind-up animation before leaping forward
* Wind-up is uninterruptible
* Leap is an unblockable attack
* Solution: You need to physically move (room-scale) to dodge it (step to the side or crouch)
* When you dodge, enemy might leap off the platform and die
* Also used to traverse between platforms (reusability)

![Genestealer - Profile](https://cdn.discordapp.com/attachments/954740733313708062/956188429547372594/250.png)

# Features
* Enemies should have a couple of weak spots on them for the gunplay.
* Weak spots could be indicated on the model (exposed flesh without exoskeleton) or more as a UI element (tactical scanner?)

# Programmer's Notes
* All enemy actors should inherit from Enemy_Base.
* Use regular Unreal ApplyDamage() functions to deal damage and cause knockback to actors.
  * Make sure to hand over both an instigator and an appropriate damage type!
  * Damage types determine the ratios of health and knockback damage caused. You can add your own subtypes if you like, simply make a child of DT_Base.
* Only the normal ApplyDamage() is implemented for now. Future revision will see the addition of Point and Radial damage.