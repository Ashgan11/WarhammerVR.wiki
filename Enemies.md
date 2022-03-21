# Fantasy
To be determined: What are players actually fighting? Tyranids, Lesser Chaos Daemons, Necrons?

# Types
To be determined: What types of enemies exist? E.g. Hormagaunt (Melee) / Termagaunt (Ranged), do variants exist, what do they do, what components do they have, etc.

# Programmer's Notes
* All enemy actors should inherit from Enemy_Base.
* Use regular Unreal ApplyDamage() functions to deal damage and cause knockback to actors.
  * Make sure to hand over both an instigator and an appropriate damage type!
  * Damage types determine the ratios of health and knockback damage caused. You can add your own subtypes if you like, simply make a child of DT_Base.
* Only the normal ApplyDamage() is implemented for now. Future revision will see the addition of Point and Radial damage.