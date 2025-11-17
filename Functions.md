# Functions

This page lists **all public functions** provided by NarrativeKit, including:
- Dialog system creation
- Queue handling
- Navigation
- Updating & rendering
- Closing & cleanup
- Utility functions

Each section includes:
- Function signature  
- Parameter descriptions  
- Return values  
- Behaviour notes  
- Usage examples  

---

# Table of Contents

- [Initialisation](#initialisation)
  - `InitiateNKitDialogFromJSON()`
- [Dialog Queue Management](#dialog-queue-management)
  - `AddToNKitDialogQueue()`
  - `ClearNKitDialogQueue()`
  - `StartNKitDialogQueue()`
- [Runtime Control](#runtime-control)
  - `CloseNKitDialog()`
  - `UpdateNKitDialog()`
- [Utility Functions](#utility-functions)
  - `GetCurrentNKitDialogQueueIndex()`
  - `GetNKitDialogQueueLength()`
  - `GetNKitDialogQueueName()`
  - `GetNKitDialogVisible()`
  - `SetNKitDialogQueueName()`
- [Example](#example)
---
# Initialisation
## `InitiateNKitDialogFromJSON(jsonPath$)`
**Creates a new dialog system instance using a JSON config file.**
```
dialogID = InitiateNKitDialogFromJSON("json/dialog.json")
```
### Parameters
| Name        | Type   | Description                                  |
| ----------- | ------ | -------------------------------------------- |
| jsonPath$ | string | Path to your dialog configuration JSON file. |

### Returns
Integer → Unique dialog instance ID.

**Notes**
- You can have multiple dialog styles (fantasy, sci-fi, green) by loading multiple instances with different JSON files.
- The returned ID is required for all queue operations.
---
# Dialog Queue Management
## `AddToNKitDialogQueue(dialogID, avatarImg, name$, message$)`

Adds a new dialog entry to the queue.
```
AddToNKitDialogQueue(dialog, aelricImage, "Aelric", "The runes are glowing again.")
```
### Parameters
| Name        | Type    | Description                              |
| ----------- | ------- | ---------------------------------------- |
| dialogID  | integer | ID returned from initialisation.         |
| avatarImg | integer | Loaded image ID for the avatar portrait. |
| name$     | string  | Speaker name.                            |
| message$  | string  | Dialog message text.                     |

**Notes**
- You may add any number of messages before calling StartNKitDialogQueue().

## `ClearNKitDialogQueue(dialogID)`
Removes all pending message entries from the queue.

Does not hide the dialog—it simply clears queued messages.

```
ClearNKitDialogQueue(dialog)
```

## `StartNKitDialogQueue(dialogID)`
Starts the dialog sequence, displaying the first message.

```
StartNKitDialogQueue(dialog)
```
**Behaviour**
- Loads the first entry.
- Plays any Start or Loop sound (depending on JSON settings).
- Begins the text animation (instant/letter/word).

---
# Runtime Control
## `CloseNKitDialog(dialogID)`
Closes the dialog immediately and clears internal state.
```
CloseNKitDialog(dialog)
```
Behaviour:
- Stops all dialog sounds.
- Hides dialog window, buttons, borders, avatar, and text.
- Queue remains intact unless you also call ClearNKitDialogQueue().

## `UpdateNKitDialog()`
Must be called every frame.

Handles:
- Text reveal animation
- Button interactions
- Tap-to-skip
- Auto-height resizing
- Queued message progression
```
do
    UpdateNKitDialog()
    Sync()
loop
```
**Notes**
- Without calling this every frame, the dialog will not function properly.

---
# Utility Functions
## `GetCurrentNKitDialogQueueIndex(dialogID)`
Returns the active queue index.
```
if (GetCurrentNKitDialogQueueIndex(dialog) = 4)
    // Flash object on screen
endif
```

## `GetNKitDialogQueueLength(dialogID)`
Returns the active queue length.

## `GetNKitDialogQueueName(dialogID)`
Returns the active queue name.
```
if (GetNKitDialogQueueName(dialog) = "Level 1 Tutorial")
    // Do Something
endif
```

## `GetNKitDialogVisible(dialogID)`
Returns 1 if the dialog is currently visible, otherwise 0.
```
if (GetNKitDialogVisible(dialog) = 1)
    // Pause game controls
endif
```

## `SetNKitDialogQueueName(dialogID, queueName$)`
Sets the queue name for the dialog.
```
SetNKitDialogQueueName(dialog, "Level 1 Tutorial")
```
---
# Example
```
#insert "../NarrativeKit/NarrativeKit.agc"

local aelricImage as integer : aelricImage = LoadImage("images/aelric.png")
local liraImage as integer : liraImage = LoadImage("images/lira.png")
local morgImage as integer : morgImage = LoadImage("images/morg.png")

global dialog as integer
dialog = InitiateNKitDialogFromJSON("json/dialog-config.json")

do
	if (GetRawKeyPressed(32) = 1)
		ClearNKitDialogQueue(dialog)
		AddToNKitDialogQueue(dialog, aelricImage, "Aelric", "The runes are glowing again. That can’t be good.")
		AddToNKitDialogQueue(dialog, liraImage, "Lira", "You said that last time, and we just triggered a light trap.")
		AddToNKitDialogQueue(dialog, morgImage, "Morg", "Bah! Traps or not, the gem’s worth more than my cart of ale!")
		AddToNKitDialogQueue(dialog, aelricImage, "Aelric", "If we don’t break the seal correctly, it’ll vaporize us and your ale.")
		AddToNKitDialogQueue(dialog, liraImage, "Lira", "Alright, you two. Aelric handles the runes, Morg watches our backs.")
		AddToNKitDialogQueue(dialog, morgImage, "Morg", "Fine. But if anything jumps out, I’m throwing you at it first, wizard!")
		AddToNKitDialogQueue(dialog, aelricImage, "Aelric", "Noted. Now... everyone stay quiet, I’m starting the incantation.")
		AddToNKitDialogQueue(dialog, liraImage, "Lira", "I swear, if this crystal whispers to me again, I’m done with magic quests.")
				
		StartNKitDialogQueue(dialog)
	endif
	
	UpdateNKitDialog()
	Sync()
loop
```