# Overview
This is a to-be-expanded section to discuss the details of jetpack jumping.

# Questions To Resolve
* How does target selection work? How do I pick an island to jump to?
* How do we visualize what islands are in range, as well as their fuel cost?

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