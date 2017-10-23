TODO: Come up with use cases that define how users might use Jambi.

***

## Actors

* Developer
* Player

## Use case: Starting a game project

_A developer wants to start a new game project._

* A developer downloads the Jambi app and runs it
* They create a new game project by selecting "Create new Game" from the app menu
* A new game project is scaffolded out for them with key Phaser files created and wired up

## Use case: Loading a game project

_A developer wants to open an existing game project for editing or testing._

* A developer selects "open project" from the menu
* They navigate to their project from dialog box that is presented and they click "open"
* The project is loaded into Jambi

## Use case: Editing a game project

_A developer wants to modify a game project._

* A developer creates a new game project or loads an existing one
* Within the UI provided, they can modify the game's code or manage assets to be used by the game (these each need to be broken out into Use Cases)

## Use case: Saving a game project

_A developer wants to save their game project so that they can come back to it later._

* A developer creates a new game project or loads an existing one
* They perform some amount of edits to the game's code or assets
* They save the game project by entering a keyboard shortcut or selecting "Save project" from the menu

## Use case: Testing a game project

_A developer wants to playtest their game project so that they can see if and how it works._

* A developer creates a new game project or loads an existing one
* They perform some amount of edits to the game's code or assets
* They run the game in the "preview" area of the UI by hitting a entering a keyboard shortcut or selecting "Playtest" from the menu

## Use case: Exporting a game project

_A developer wants to export their game project so that players can play it._

* A developer creates a new game project or loads an existing one
* They perform some amount of edits to the game's code or assets
* They export the game by entering a keyboard shortcut or selecting "Export" from the menu
* They are prompted for a file system location to save the exported game
* Jambi generates as executable file and saves it at the indicated location

## Use case: Playing an exported game

_A player wants to play a game that was authored with Jambi._

* A developer creates and exports a game project
* They give it to a player by whatever means they choose for sharing files
* The player opens the game file and plays the game