# Command Line Interface

SeedQuest has a command line interface (CLI) for help in the development and debugging process. The CLI is a work in progress, and is subject to ongoing changes. The information here may not always accurately reflect the status of the CLI.

The CLI can be accessed 'in-game' by pressing the backtick (`) key. It can be disabled by pressing the backtick key again. Commands can be entered by typing them in, and pressing the enter key. While the CLI is open, the up and down keys can scroll back through previously entered commands.

The CLI is not case-sensitive. All inputs are converted to lowercase when parsed. Camelcase may be used here to describe the available functions, and make them easier to read, but it is not necessary to capitalize any commands.

## In-game help

The commands currently available in the CLI can be viewed by entering the `help` command. Additionally, entering `help commandName` for a command will display additional information about that command.

## Available commands

The following commands are available for use with the CLI. 

**Help (string _input_)**

- If no parameter is given, returns a list of all available commands.
- If a command is passed as input, returns additional information about that command
- Available help topics include: help, print, get, movePlayer, loadScene, scenes, gameState, gameMode, showColliders, nextAction, selectAction

<img width="365" alt="cli_help1" src="https://user-images.githubusercontent.com/30869523/59468597-b2ebaa80-8def-11e9-828e-664409ac68ef.png">

**Print (string _input_)**

- Print (or 'echo') the given input string to the console.

**Get (string _input_)**

- Prints the variable to the console, if available. 
- Available values include: _gamemode_, _gamestate_, _prevstate_ 

**MovePlayer (int _x_, int _y_, int _z_)**

- Finds the object with the 'player' tag, and moves that object to coordinates _x_, _y_, _z_.
- Fails if less than three coordinates are passed, or if non-integer parameters are passed.

**LoadScene (string _sceneName_)**

- Loads the specified scene. 
- Since the scene name is required for this function, the currently available scene names can be viewed by entering `help scenes`

**GameState (string _input_)**

- Sets the game manager's GameState to the specified state.
- Available game states include: _previous_, _pause_, _interact_, _end_, _menu_, _play_.

**GameMode (string _input_)**

- Sets the game manager's GameMode to the specified mode.
- Available game modes include: _recall_, _learn_, _sandbox_.

**ShowColliders (string _input_)**

- Toggles showing the box colliders of interactables. '_true_' and '_false_' can be passed to activate and deactivate them as well.
- '_b_' can be passed to toggle showing the box colliders of non-interactable objects.
- Objects with colliders other than 'box' type colliders are currently not supported.

**NextAction ()**

- Performs the next action queued in the interactable log. Only works in Learn (rehearsal) mode.

