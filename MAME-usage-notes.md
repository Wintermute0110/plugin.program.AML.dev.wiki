# MAME basic usage #

## Important Keys ##

Default control configuration file is `~/.mame/cfg/default.cfg`. Delete this file to restore all controls to its default values.

More than one key or button can be mapped to each command. It is recommended to map joystick button and the default keyboard key.

<kbd>ENTER</kbd> plus <kbd>ESC</kbd> sets a command to `None`. <kbd>ENTER</kbd> plus <kbd>ESC</kbd> on a `None` command sets the command to its default value.

What was the control to switch beteen keyboards when emulating computers???

Menu `Input (general)`, submenu `User Interface`.

| Name           | Key               | Description           |
|----------------|-------------------|-----------------------|
| `Config Menu`  | <kbd>TAB</kbd>    | Brings the MAME menu. |
| `UI Up`        | <kbd>UP</kbd>     |
| `UI Down`      | <kbd>DOWN</kbd>   |
| `UI Left`      | <kbd>LEFT</kbd>   |
| `UI Right`     | <kbd>RIGHT</kbd>  |
| `UI Page Up`   | <kbd>PGUP</kbd>   |
| `UI Page Down` | <kbd>PGDN</kbd>   |
| `UI Select`    | <kbd>RETURN</kbd> | 
| `UI Cancel`    | <kbd>ESC</kbd>    | Go back in menu. Exits MAME. |

Menu `Input (general)`, submenu `Player 1 Controls`.

| Name         | Key    |
|--------------|--------|
| `P1 Up`      | <kbd>UP</kbd> |
| `P1 Down`    | <kbd>DOWN</kbd>  |
| `P1 Left`    | <kbd>LEFT</kbd> |
| `P1 Right`   | <kbd>RIGHT</kbd> |
| `P1 Button1` | <kbd>LCONTROL</kbd> |
| `P1 Button2` | <kbd>LALT</kbd> |
| `P1 Button3` | <kbd>SPACE</kbd> |
| `P1 Button4` | <kbd>LSHIFT</kbd> |
| `P1 Button5` | <kbd>Z</kbd> |
| `P1 Button6` | <kbd>X</kbd> |
| `P1 Start`   | <kbd>1</kbd> |
| `P1 Select`  | <kbd>5</kbd> |

Menu `Input (general)`, submenu `Other Controls`.

| Name             | Key    |
|------------------|--------|
| `1 Player Start` | <kbd>1</kbd> |
| `Coin 1`         | <kbd>5</kbd> |
| `Service`        | <kbd>F2</kbd> |

## Recommended gamepad mapping ##

![Gamepad](img/MAME_gamepad_grumbel.svg)

<img src="https://raw.githubusercontent.com/wiki/Wintermute0110/plugin.program.AML.dev/img/MAME_gamepad_grumbel.svg" width="75%">

| Gamepad control name | Key    |
|----------------------|--------|
| A | `P1 Button 1` |
| B | `` |
| X | `` |
| Y | `` |
| SELECT        | `Coin 1`           |
| START         | `1 Player Start`   |
| GUIDE         | `UI Cancel`        |
| Left Bumper   | `P1 Button 5` and `UI Page Up`   |
| Right Bumper  | `P1 Button 6` and `UI Page Down` |
| Left Trigger  |  |
| Right Trigger |  |
| Left Thumb    | `Service`     |
| Right Thumb   | `Config Menu` |
| Dpad Up       |
| Dpad Down     |
| Dpad Left     |
| Dpad Right    |
