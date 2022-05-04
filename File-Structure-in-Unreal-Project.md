# Overview
## Art
This folder is for **finished** art assets to be placed into. It contains sub-folders for different categories of assets, such as animations, effects, materials, meshes and so on - please respect these.
## Game
This folder is for **finished** code and level assets to be placed into. The Game_Maps folder is for finished levels (these will be packaged in built versions) and Game_Blueprints is for any blueprint files that are considered done.
Game_Blueprints is, again, divided into sub-categories that should be respected to keep things orderly.

* When is a blueprint/feature considered "done"?
  * We'll decide by consensus during meetings if all objectives have been satisfied by the current implementation.
## Testing_Mechanics
This folder is for all unfinished / in-development code, level and art assets to be placed into. Use the categories that are in place or, if you are working on a feature that isn't listed, simply create a new one with the same structure inside here. Every sub-category (such as Character, Game_AI, etc.) should have a Blueprints and TestMaps folder to separate level assets from blueprints. If you have art assets that need to be tested, use an Art folder as well.
# Development Procedure
When developing new features, we proceed as follows:
* Duplicate Template folder inside Testing_Mechanics and change the top name from Template to whatever your feature is.
* During meeting, we figure out if the feature is ready for deployment or not.
* If it is, we move it to the Game and/or Art folders (as appropriate).
* If not, they remain where they are until further development occurs.
# Style Guide
Please refer to the [following URL](https://github.com/Allar/ue5-style-guide#anc=) when naming your files. Ignore the file structure they suggest, although it is interesting to consider adopting in the future.