# Overview
This is a to-be-expanded section to discuss the details of jetpack jumping.

# Questions To Resolve
* In a coop scenario, how (if at all) can we avoid mid-air collisions?

# Vision
OK, here's a bit of gameplay visualization with a TON of presumed stuff, just to get the juices flowing
1) player (player, not character) takes jump stance (what is this and how?)
2) jump ui (crosshair + fuel gauge*) appears on screen
3) player looks at (moves the reticule over) a mote
— if out of range, mote blinks in red and fuel gauge shows required (and missing) fuel level in blinking red, if out of range at full charge, display: OUT OF RANGE in high gothic
— if in range, mote blinks in green and fuel gauge shows remaining (and spent) fuel level in blinking green
4) player presses ignition button to execute jump
— or player leaves jump stance (at any time) to cancel
5) player is either:
— instantly teleported to the target mote
— travels through a preset arc
— controls their flight path (many questions here: what can they control, what happens if they miss the landing, can they shoot mid-air, etc.?)
* the fuel gauge must constantly be visible on screen but in a less prominent manner than in jump stance

# Modes of Use
## Variant 1
* Three states: Charged (= ready to jump), Recharging (on cooldown, charge building, unusable) and In-Use (charge spent, being used)
* In this approach, the jetpack has a preset range and so all platforms within that range are possible targets.

## Variant 2
* Jumps consume fuel proportional to their distance.
* Jetpack constantly recharging.
* No cooldown, jumps only check if enough fuel is present to execute.
  * Could introduce a minimum charge/cd period if it feels necessary, e.g. 25% charge spent on ignition, 1% per distance
* More flexible, risk/reward mechanism

# Variables
* Jump Distance
  * Determine min/max distances
* Jetpack Recharge
  * Determine recharge time formula. Static, dynamic based on fuel spent, etc.