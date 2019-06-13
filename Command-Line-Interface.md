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

<img width="314" alt="cli_help1" src="https://user-images.githubusercontent.com/30869523/59468597-b2ebaa80-8def-11e9-828e-664409ac68ef.png"> <img width="314" alt="cli_help2" src="https://user-images.githubusercontent.com/30869523/59468684-e62e3980-8def-11e9-9e12-621a139ed48f.png">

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

<img width="400" alt="cli_loadscene1" src="https://user-images.githubusercontent.com/30869523/59468915-85533100-8df0-11e9-9977-49f285f86d5b.png"> <img width="400" alt="cli_loadscene2" src="https://user-images.githubusercontent.com/30869523/59468917-871cf480-8df0-11e9-8306-662d4aaf507b.png">

**GameState (string _input_)**

- Sets the game manager's GameState to the specified state. Due to the nature of the backend systems in SeedQuest, simply changing the gamestate alone may cause some issues.
- Available game states include: _previous_, _pause_, _interact_, _end_, _menu_, _play_.

**GameMode (string _input_)**

- Sets the game manager's GameMode to the specified mode. Due to the nature of the backend systems in SeedQuest, simply changing the gamemode alone may cause some issues.
- Available game modes include: _recall_, _learn_, _sandbox_.

**ShowColliders (string _input_)**

- Toggles showing the box colliders of interactables. '_true_' and '_false_' can be passed to activate and deactivate them as well.
- '_b_' can be passed to toggle showing the box colliders of non-interactable objects.
- Objects with colliders other than 'box' type colliders are currently not supported.

**NextAction ()**

- Performs the next action queued in the interactable log. Only works in Learn (rehearsal) mode.

<img width="720" alt="cli_nextaction" src="https://user-images.githubusercontent.com/30869523/59468930-8c7a3f00-8df0-11e9-9e4b-dbf36a01adc2.png">

**Skip ()**

- Performs all actions required for the current scene, and skips ahead to the level end screen. Only works in Learn (rehearsal) mode.

<img width="380" alt="cli_skip1" src="https://user-images.githubusercontent.com/30869523/59468920-897f4e80-8df0-11e9-98de-fd8088feb60b.png"> <img width="380" alt="cli_skip2" src="https://user-images.githubusercontent.com/30869523/59468922-8ab07b80-8df0-11e9-8918-1efe885c51a0.png">

**CustomLearn (string SceneName1 string SceneName2)**

- Takes up to six scene names (or whatever the current scene per seed count is) and automatically generates a custom seed that visits the entered scenes in order. Learn mode then begins, loading the first scene of the seed, and continuing from there.
- Does not have the functionality to specify the interactables in the seed.
- If fewer than six scenes are chosen, the remaining unspecified scenes will be set to castlebeach by default.

<img width="400" alt="cli_customlearn1" src="https://user-images.githubusercontent.com/30869523/59468932-8edc9900-8df0-11e9-8711-6b5c160b957d.png">
<img width="400" alt="cli_customlearn2" src="https://user-images.githubusercontent.com/30869523/59468933-900dc600-8df0-11e9-8950-28dd6a96413c.png">