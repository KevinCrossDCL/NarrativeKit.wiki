Below you will find tables of JSON keys and values accepted, split into categories.

## Core Window

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
anchorTo | string | "Bottom" | No | Where to attach the dialog window vertically. Options: "Top", "Bottom". Controls whether the box grows from the top of the screen down, or from the bottom up.
offset | float[2] | [0, 0] | No | Pixel offset applied after anchoring. X = horizontal, Y = vertical. Positive and negative values accepted.
size | float[2] | — | Yes | Base width & height of the dialog window, including borders. Height will change if autoHeight = 1.
autoHeight | int | 0 | No | 0 = fixed size[1]. 1 = auto-resize height based on text content.
depth | int | internal | No | Rendering depth of the dialog background sprite. Only used if depth >= 3. Borders, text, and buttons are placed above this layer.
borderThickness | float | 25 | No | Thickness of the border sprites (top, bottom, left, right). Used when sizing/positioning border pieces.

## Background & Borders
### Background
Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
backgroundImagePath | string | — | Yes | Path to the background image for the dialog interior.
backgroundImageWrapUV | int[2] | [0, 0] | No | UV wrap flags for background texture. [wrapU, wrapV], where each value is 0 (no wrap) or 1 (wrap).
backgroundSpriteUVScale | float[2] | [1, 1] | No | UV scaling applied to the background sprite. Use to tile a pattern across the window.

### Borders
All border paths are required; this system builds the full frame from 8 sprites:
* 4 corners: Top Left, Top Right, Bottom Left, Bottom Right
* 4 edges: Top, Bottom, Left, Right

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
borderTopLeftImagePath | string | — | Yes | Path to top-left corner image.
borderTopImagePath | string | — | Yes | Path to top edge image.
borderTopImageWrapUV | int[2] | [0, 0] | No | UV wrap flags for top edge image.
borderTopSpriteUVScale | float[2] | [1, 1] | No | UV scale for top edge sprite (e.g. tiling).
borderTopRightImagePath | string | — | Yes | Path to top-right corner image.
borderBottomLeftImagePath | string | — | Yes | Path to bottom-left corner image.
borderBottomImagePath | string | — | Yes | Path to bottom edge image.
borderBottomImageWrapUV | int[2] | [0, 0] | No | UV wrap flags for bottom edge image.
borderBottomSpriteUVScale | float[2] | [1, 1] | No | UV scale for bottom edge sprite.
borderBottomRightImagePath | string | — | Yes | Path to bottom-right corner image.
borderLeftImagePath | string | — | Yes | Path to left edge image.
borderLeftImageWrapUV | int[2] | [0, 0] | No | UV wrap flags for left edge image.
borderLeftSpriteUVScale | float[2] | [1, 1] | No | UV scale for left edge sprite.
borderRightImagePath | string | — | Yes | Path to right edge image.
borderRightImageWrapUV | int[2] | [0, 0] | No | UV wrap flags for right edge image.
borderRightSpriteUVScale | float[2] | [1, 1] | No | UV scale for right edge sprite.

## Avatar Settings
These control where the portrait sprite is anchored relative to the dialog box.
> The actual avatarImage is supplied per-queue-entry in code via AddToNKitDialogQueue().

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
avatarAnchorTo | string | "Top Left" | No | Anchor for the avatar sprite (see Anchor Values section).
avatarOffset | float[2] | [0, 0] | No | X/Y offset from the anchor point.
avatarSize | float[2] | — | Yes | Width & height of the avatar sprite in pixels.

## Name Text Settings (Speaker Name)
These control the speaker name text above or beside the dialog.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
nameTextAnchorTo | string | "Top Left" | No | Where to anchor the name label relative to the dialog window (see Anchor Values section).
nameTextOffset | float[2] | [0, 0] | No | X/Y offset from the anchor.
nameTextAlignment | int | 0 | No | 0 = Left, 1 = Centre, 2 = Right.
nameTextBold | int | 0 | No | 0 = normal, 1 = bold.
nameTextColor | int[3/4] | [0, 0, 0, 255] | No | RGB or RGBA. 3 values = RGB (alpha = 255). 4 values = RGBA.
nameTextFontPath | string | "" | No | Path to .ttf font file. If empty, built-in AGK font is used.
nameTextSize | float | 25 | No | Text size for the speaker name.

## Message Text Settings (Dialog Content)
These control the main dialog text area.

### Position & Style
Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
messageTextAnchorTo | string | "Top Left" | No | Where to anchor the dialog text block (see Anchor Values section).
messageTextOffset | float[2] | [0, 0] | No | X/Y offset from the anchor.
messageTextAlignment | int | 0 | No | 0 = Left, 1 = Centre, 2 = Right.
messageTextBold | int | 0 | No | 0 = normal, 1 = bold.
messageTextColor | int[3/4] | [0, 0, 0, 255] | No | RGB or RGBA. 3 values = RGB (alpha = 255).
messageTextFontPath | string | "" | No | Path to .ttf font file. If empty, built-in AGK font is used.
messageTextSize | float | 20 | No | Text size for dialog lines.
messageTextWrapWidth | float | 0 | No | 0 = no wrapping, any value > 0 = max pixel width before wrapping text.

### Reveal / Animation
Parameter | Type | Default behaviour | Required | Description
-- | -- | -- | -- | --
textDisplayMode | string | "Instant" | No | "Instant" = show full text immediately. "Letter" = reveal one character at a time. "Word" = reveal one word at a time.
messageTextRevealDelay | int | depends on textDisplayMode | No | Delay in milliseconds between reveal steps. Defaults: 0for "Instant", 40 for "Letter", 250 for "Word" if not specified.

## Button Settings
There are three buttons:
* Back ⟵ (optional)
* Next ⟶ (required: image & size)
* Close ✕ (optional)

Some global behaviour flags affect all buttons / interaction.

### Global Behaviour Flags
Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
allowBackButton | int | 0 | No | 0 = back button disabled. 1 = back button enabled and created using config below.
allowCloseButton | int | 0 | No | 0 = no close button. 1 = show close button using config below.
allowTapToSkipTextAnimation | int | 0 | No | If 1 and text mode is "Letter" or "Word", tapping the avatar or dialog background will instantly reveal the full text.

### Back Button
> Only used if allowBackButton = 1.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
backButtonAnchorTo | string | "Bottom Left" | No | Anchor for back button sprite (see Anchor Values section).
backButtonImagePath | string | — | Yes if allowBackButton = 1 | Path to image for the back button.
backButtonOffset | float[2] | [0, 0] | No | X/Y offset from anchor.
backButtonSize | float[2] | — | Yes if allowBackButton = 1 | Width & height of the back button sprite.

Behaviour: when tapped, shows the previous message in the queue.

### Next Button
> Always needed visually, since this is how the user progresses through the dialog queue.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
nextButtonAnchorTo | string | "Bottom Right" | No | Anchor for next button sprite (see Anchor Values section).
nextButtonImagePath | string | — | Yes | Path to image for the next button.
nextButtonOffset | float[2] | [0, 0] | No | X/Y offset from anchor.
nextButtonSize | float[2] | — | Yes | Width & height of the next button sprite.

Behaviour: when tapped, shows the next message in the queue.

### Close Button
> Only used if allowCloseButton = 1.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
closeButtonAnchorTo | string | "Top Right" | No | Anchor for close button sprite (see Anchor Values section).
closeButtonImagePath | string | — | Yes if allowCloseButton = 1 | Path to image for the close button.
closeButtonOffset | float[2] | [0, 0] | No | X/Y offset from anchor.
closeButtonSize | float[2] | — | Yes if allowCloseButton = 1 | Width & height of the close button sprite.

Behaviour: when tapped, immediately closes the dialog and clears / ends that queue.

## Sound Settings
These control optional sound playback while a dialog is visible.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
soundFilePath | string | "" | No | Path to .wav or .ogg file. If empty, no sound is loaded.
soundPlayMode | string | "None" | No | "None" = no sound. "Start" = play once when dialog appears. "Reveal" = play during each letter/word reveal. "Loop" = loop sound while dialog is visible.
soundVolume | float | 25 | No | Volume used when playing sound (0–100 recommended). If <= 0, uses 25 internally.

> If soundFilePath is empty, all sound modes are effectively disabled.

## Behaviour & Animation Summary
These parameters affect how the dialog behaves/animates, not just how it looks.

Parameter | Type | Default | Required | Description
-- | -- | -- | -- | --
textDisplayMode | Text reveal | Instant vs letter vs word animation.
messageTextRevealDelay | Text reveal | Speed of reveal (ms per step).
allowTapToSkipTextAnimation | Interaction | Tap avatar/background to instantly show full text.
allowBackButton | Navigation | Enables Back button.
allowCloseButton | Navigation | Enables Close button.
autoHeight | Layout | Adjusts height of dialog to message length.
anchorTo | Layout | Attaches window to top or bottom of the screen.

## Anchor Values Reference
These string values are accepted for:
* avatarAnchorTo
* nameTextAnchorTo
* messageTextAnchorTo
* backButtonAnchorTo
* nextButtonAnchorTo
* closeButtonAnchorTo

You can use full names, compact, or spaced variants (case-insensitive):
Group | Accepted Values
-- | --
Top Left | "TL", "TopLeft", "Top Left"
Top Centre | "TC", "TopCentre", "TopCenter", "Top Centre", "Top Center"
Top Right | "TR", "TopRight", "Top Right"
Centre Left | "CL", "CenterLeft", "CentreLeft", "Center Left", "Centre Left"
Centre | "C", "Center", "Centre"
Centre Right | "CR", "CenterRight", "CentreRight", "Center Right", "Centre Right"
Bottom Left | "BL", "BottomLeft", "Bottom Left"
Bottom Centre | "BC", "BottomCentre", "BottomCenter", "Bottom Centre", "Bottom Center"
Bottom Right | "BR", "BottomRight", "Bottom Right"
---
## Example JSON
```json
{
	"backgroundImagePath": "images/dialog-background.jpg",
	"backgroundImageWrapUV": [1, 1],
	"borderTopLeftImagePath": "images/dialog-border-top-left.png",
	"borderTopImagePath": "images/dialog-border-top.png",
	"borderTopImageWrapUV": [1, 0],
	"borderTopSpriteUVScale": [0.5, 1],
	"borderTopRightImagePath": "images/dialog-border-top-right.png",
	"borderLeftImagePath": "images/dialog-border-left.png",
	"borderLeftImageWrapUV": [0, 1],
	"borderRightImagePath": "images/dialog-border-right.png",
	"borderRightImageWrapUV": [0, 1],
	"borderBottomLeftImagePath": "images/dialog-border-bottom-left.png",
	"borderBottomImagePath": "images/dialog-border-bottom.png",
	"borderBottomImageWrapUV": [1, 0],
	"borderBottomSpriteUVScale": [0.5, 1],
	"borderBottomRightImagePath": "images/dialog-border-bottom-right.png",
	"anchorTo": "bottom",
	"autoHeight": 1,
	"avatarAnchorTo": "Bottom Left",
	"avatarSize": [111, 150],
	"avatarOffset": [20, -23],
	"borderThickness": 25,
	"messageTextAlignment": 0,
	"messageTextBold": 0,
	"messageTextColor": [220, 195, 120, 255],
	"messageTextFontPath": "fonts/SpecialElite.ttf",
	"messageTextOffset": [145, 60],
	"messageTextSize": 25,
	"nameTextAlignment": 0,
	"nameTextBold": 0,
	"nameTextColor": [255, 255, 255, 255],
	"nameTextFontPath": "fonts/SpecialElite.ttf",
	"nameTextOffset": [145, 20],
	"nameTextSize": 35,
	"nextButtonAnchorTo": "Bottom Right",
	"nextButtonImagePath": "images/button-next.png",
	"nextButtonOffset": [-40, 10],
	"nextButtonSize": [60, 45],
	"offset": [0, -20],
	"size": [950, 100],
	"textDisplayMode": "Letter"
}
```