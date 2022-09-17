# How to make Bots
## Basic Info

For information on XYZ's and Orients, check [the Flythroughs section of this wiki](https://github.com/Slackaduts/Deimos-Wizard101/wiki/Flythroughs).

### Syntax

Here's the syntax for bot commands:

    client, action, arguments

**Keep in mind that the client argument must be omitted for commands that do not use a client.**

### Specifying Clients

To do things to all clients at once, use "mass" as your client string. Example:

    mass, teleport, XYZ(0, 0, 0)

To do things on multiple clients, use a colon to seperate the clients. Example:

    p1:p2:p4, teleport, XYZ(0, 0, 0)

To do things on all clients EXCEPT 1 or more clients, use "except". Example:

    except p1:p2, teleport, XYZ(0, 0, 0)

## Command List

### teleport or tp
Teleports the client(s) to a specified XYZ. Does not move afterward. Example:

    p1, tp, XYZ(0, 0, 0)

### walkto or goto
Walks the client(s) in a straight line to a specified XYZ. Keep in mind the Z coordinate here is irrelevant. Example:

    p1, walkto, XYZ(0, 0, 0)

### sendkey, press, or presskey
Sends a specified key press (check #reference for a list of valid key names) to the client(s) and holds for a specified period of time (in seconds). Example:

    p1, sendkey, A, 0.1

### waitfordialog or waitfordialogue
Waits for dialogue to appear on the specified client(s). Optional "completion" argument waits for dialogue to stop. Example:

    p1, waitfordialogue

### waitforbattle or waitforcombat
Waits for combat on the specified client(s). Optional "completion" argument waits for combat to stop. Example:

    p1, waitforcombat, completion

### waitforzonechange
Waits for the zone to change on the specified client(s) Optional "completion" argument waits for the loading screen to finish. Example:

    p1, waitforzonechange, completion

### waitforfree
Waits until the specified client(s) is not in combat, dialogue, or a loading screen. Optional "completion" argument waits for the opposite of this. Example:

    p1, waitforfree

### usepotion
Uses a potion on the specified client(s). Example:

    p1, usepotion

### buypotions
Buys potions on the specified client(s). Returns via a mark location. Example:

    p1, buypotions

### sleep, wait, or delay
Delays for a specified number of seconds. Example:

    p1, sleep, 2

### logoutandin or relog
Logs out and then logs back in on the specified client(s). Example:

    p1, relog

### click
Clicks at the specified screen X and screen Y. Example:

    p1, click, 400, 500

### clickwindow
Clicks the specified window, by its window path. Example:

    p1, clickwindow, ['WorldView', 'windowHUD', 'compassAndTeleporterButtons', 'OpenCantripsButton']

### friendtp or friendteleport
Uses the friend port feature to sync up clients. Your client string MUST not contain the client you're porting to. Example:

    except p1, friendtp, p1

### waitforwindow or waitforpath
Waits for a specific window, by its path, to be visible. Optional "completion" argument waits for the opposite of this. Example:

    p1, waitforwindow, ['WorldView', 'windowHUD', 'compassAndTeleporterButtons', 'OpenCantripsButton']

### entitytp or entityteleport
Teleports to the entity that closest matches a specified name. This works with inexact names. Example:

    p1, entitytp, Mana

### log, debug, or print
Logs a string of text. Example:

    p1, print, This is a log.