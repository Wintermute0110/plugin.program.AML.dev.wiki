# MAME basic usage #

## Important Keys ##

Default control configuration file is `~/.mame/cfg/default.cfg`.
Delete this file to restore all controls to its default values.

More than one key or button can be mapped to each command.
It is recommended to map joystick button and the default keyboard key.

ENTER plus ESC sets a command to `None`. ENTER plus ESC on a `None` command
sets the command to its default value.

What was the control to switch beteen keyboards when emulating computers???

`Input (general)` - `User Interface`

| Name           | Key    | Description           |
|----------------|--------|-----------------------|
| `Config Menu`  | <kbd>TAB</kbd>    | Brings the MAME menu. |
| `UI Up`        | <kbd>UP</kbd>     |
| `UI Down`      | DOWN   |
| `UI Left`      | LEFT   |
| `UI Right`     | RIGHT  |
| `UI Page Up`   | PGUP   |
| `UI Page Down` | PGDN   |
| `UI Select`    | RETURN | 
| `UI Cancel`    | ESC    | Go back in menu. Exits MAME. |

`Input (general)` - `Player 1 Controls`

| Name         | Key    |
|--------------|--------|
| `P1 Up`      | <kbd>UP</kbd> |
| `P1 Down`    | DOWN  |
| `P1 Left`    | LEFT |
| `P1 Right`   | RIGHT |
| `P1 Button1` | LCONTROL |
| `P1 Button2` | LALT |
| `P1 Button3` | SPACE |
| `P1 Button4` | LSHIFT |
| `P1 Button5` | Z |
| `P1 Button6` | X |
| `P1 Start`   | 1 |
| `P1 Select`  | 5 |

`Input (general)` - `Other Controls`

| Name             | Key    |
|------------------|--------|
| `1 Player Start` | 1 |
| `Coin 1`         | 5 |
| `Service`        | F2 |

## Recommended gamepad mapping ##

| Name             | Key    |
|------------------|--------|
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
