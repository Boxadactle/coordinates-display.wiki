# Overview

**BEFORE YOU READ**: the configurations displayed in the wiki are not the default and were changed. If you want the default configuration, use the reset to default button in the main GUI.

If you don't want to read this entire page, each button will show a short explanation of what it does when it is hovered.

## Opening the GUI

The configuration GUI is accessed with [Mod Menu](https://www.curseforge.com/minecraft/mc-mods/modmenu), so you will need to have it installed.

![mod menu](https://boxadactle.github.io/img/coordinates-display/configuration/mod_menu.png)

# Examples

Here are some examples of how you could make your HUD look

![custom1](https://boxadactle.github.io/img/coordinates-display/configuration/custom1.png)

![custom2](https://boxadactle.github.io/img/coordinates-display/configuration/custom2.png)

![custom3](https://boxadactle.github.io/img/coordinates-display/configuration/custom3.png)

![custom4](https://boxadactle.github.io/img/coordinates-display/configuration/custom4.png)

![custom5](https://boxadactle.github.io/img/coordinates-display/configuration/custom5.png)

# Categories

The configuration GUI is split into 5 categories: Visual settings, Rendering, Colors, Death Position, and Texts.

![gui](https://boxadactle.github.io/img/coordinates-display/configuration/gui.png)

The following will explain each of these categories.

# Visual Settings
Changing these settings will control how the HUD will look. Change these to your personal preference.

![visual gui](https://boxadactle.github.io/img/coordinates-display/configuration/visual/gui.png)

## Visible

![visible](https://boxadactle.github.io/img/coordinates-display/configuration/visual/visible.png)

This does exactly what you think it does. Toggling this on/off will control if the HUD should be rendered.

**Default**: yes

## Round with decimals

![round with decimals](https://boxadactle.github.io/img/coordinates-display/configuration/visual/round_with_decimals.png)

This option controls whether numbers should be rounded with 2 trailing decimals. When enabled, most numbers will round to something like "1.76" where they would round to "2" if disabled

**Default**: yes

## Change position of HUD

![change position of hud](https://boxadactle.github.io/img/coordinates-display/configuration/visual/position.png)

This option will control where the HUD will render on the screen. To move the HUD, click anywhere on the screen to lock its position to your cursor. When you have moved it to where you want it, click again to save the position. Press "escape" to go back to the previous screen.

**Default**: top left corner

Example:

![changing position](https://boxadactle.github.io/img/coordinates-display/configuration/visual/change_position.gif)

## Padding

![padding](https://boxadactle.github.io/img/coordinates-display/configuration/visual/padding.png)

This option controls how much space there will be between the edge of the HUD and the content of the HUD. Setting this number too high will cause all of the content to be displayed off the screen.

**Default**: 5

## Text Padding

![text padding](https://boxadactle.github.io/img/coordinates-display/configuration/visual/text_padding.png)

This option controls how much space there will be between the different blocks of text on the HUD. Setting this number too high will cause the chunk data to render off of the screen.

**Default**: 10

# Render Settings

Changing these settings will control what will be rendered on the HUD. If you don't like something that is being displayed, you can turn off its rendering.

![gui](https://boxadactle.github.io/img/coordinates-display/configuration/rendering/gui.png)

## Background

![background](https://boxadactle.github.io/img/coordinates-display/configuration/rendering/background.png)

This option controls whether the translucent gray background should render behind the text.

**Default**: yes

## Chunk Location

![chunk location](https://boxadactle.github.io/img/coordinates-display/configuration/rendering/chunk.png)

This option controls whether the chunk X and the chunk Z should render.

**Default**: yes

## Direction

![direction](https://boxadactle.github.io/img/coordinates-display/configuration/rendering/direction.png)

This option controls whether the direction you are looking in should render

**Default**: yes

## Biome

![biome](https://boxadactle.github.io/img/coordinates-display/configuration/rendering/biome.png)

This option controls whether the biome you are in should render.

**Default**: yes

# Color configuration

Changing these settings will determine the color of the text on the HUD. If you don't like the default green color of the definitions, you can easily change it in these options.

![gui](https://boxadactle.github.io/img/coordinates-display/configuration/color/gui.png)

## Supported Colors

These colors limited to vanilla Minecraft colors at the moment. The current supported colors are:

* white
* silver
* grey
* black
* dark red
* red
* gold
* yellow
* dark green
* green
* aqua
* dark aqua
* blue
* dark blue
* light purple
* dark purple

Eventually, I will change these options into text fields and allow custom hex colors.

## Keys

![keys](https://boxadactle.github.io/img/coordinates-display/configuration/color/keys.png)

This option controls the color of the definitions. This option will change the "X:" in "X: 100.01"

**Default**: green

## Values

![values](https://boxadactle.github.io/img/coordinates-display/configuration/color/values.png)

This option controls the color of the data. This option will change the "100.01" in "X: 100.01"

**Default**: white

## Death position

![death pos](https://boxadactle.github.io/img/coordinates-display/configuration/color/death_pos.png)

This option controls the color of the coordinates displayed in chat when you die, and the color of the coordinates displayed on the death screen.

**Default**: aqua

# Death Position Configuration

When you die, Coordinates Display can display your location of death on the death screen and in chat. You can decide if it will with these settings.

![gui](https://boxadactle.github.io/img/coordinates-display/configuration/death_pos/gui.png)

## Display on Death Screen

![death screen](https://boxadactle.github.io/img/coordinates-display/configuration/death_pos/deathscreen.png)

This option controls whether your location of death and a button to copy your position should be added to the death screen.

**Default**: yes

## Send in chat

![chat](https://boxadactle.github.io/img/coordinates-display/configuration/death_pos/chat.png)

This option controls whether your location of death should be sent to you in the chat (for only you to see) when you respawn.

**Default**: yes 

# Texts Configuration

These options control different texts used by the mod. For example, when you click "send in chat message" in the coordinates gui, the mod will parse the text from this menu.

![gui](https://boxadactle.github.io/img/coordinates-display/configuration/texts/gui.png)

## Variables

When parsed, there are a set of variables that will be inserted into the text. You can decide where the mod will insert these variables with the following text:

* **{dimension}** will be replaced with the player's current dimension
* **{x}** will be replaced with the player's current x position
* **{y}** will be replaced with the player's current y position
* **{z}** will be replaced with the player's current z position
* **{direction}** will be replaced with the player's current direction
* **{name}** will be replaced with the player's username

**ALL NUMBERS WILL BE ROUNDED WITH 2 DECIMALS IF ENABLED IN VISUAL CONFIGURATION**

## Position Chat Message

![position](https://boxadactle.github.io/img/coordinates-display/configuration/texts/chatmessage.png)

This option controls what will be sent in chat when "send in chat is pressed in the Coordinates GUI.

**Default**: {x} {y} {z}

## Copy Position Message

![copy](https://boxadactle.github.io/img/coordinates-display/configuration/texts/coordsmessage.png)

This option controls what will be copied to the clipboard when "copy" is pressed in the Coordinates GUI

**Default**: {x}, {y}, {z}