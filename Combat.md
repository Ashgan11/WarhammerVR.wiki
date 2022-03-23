# Melee Combat
## Swordplay
* You swing your sword to attack stuff via overlap. Requires minimum velocity to damage.
* Less damage than gun, ballpark 5-6 hits to kill an enemy
* Hits multiple enemies
* More impactful knockback
* Primarily a crowd control tool

## Blocking & Parrying
* Sword needs a clearly readable, front-facing edge
* When blocking, this edge needs to face toward the attacker
  * Imagine a shield extending from the edge forward
* Sword can cover an entire wall in front of you (no super precise hitbox)
  * You need to hold it in the direction of the attacker though
* Cool feature to coordinate both of your hands (sword and gun, defense and offense)
* When you press block button or swipe your sword toward attack at the correct timing => parry
  * Parries add charges to your weapon (indicated on weapon with runes or smth)
  * Attacking with full charges (indicated on weapon as visual + audio effect) results in powerful hit => instagib, sauron sweep

## Hit Event (Melee)
* Raw Damage
* Touched Actor Component & Hit Location
* Impact Velocity (?)
* Instigating Player

# Ranged Combat
## Gunplay
* Projectile gains damage as it flies
  * Instagib enemies who are far away (other islands)
* Less damage when enemy is up close (ballpark 3-4 shots to kill enemy)
* **CONCEPT**: Enemies have weak spots on their body
  * Tagging at least two weak spots results in an instagib (reward accuracy over spray and pray)
* Maybe bullet penetration? Not super important for now

## Hit Event (Ranged)
* Raw Damage
* Touched Actor Component & Hit Location
* Instigating Player