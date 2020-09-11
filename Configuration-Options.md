## Table of contents:
Main:
- [Always On](#always-on)
- [Colored Preview Window](#colored-preview-window)
- [Compact Preview NBT](#compact-preview-nbt)
- [Enable Preview](#enable-preview)
- [Lock Preview Window](#lock-preview-window)
- [Loot Table Info Type](#loot-table-info-type)
- [Maximum Row Size](#maximum-row-size)
- [Server Integration](#server-integration)
- [Show Key Hints](#show-key-hints)
- [Swap Modes](#swap-modes)
- [Theme](#theme)
- [Tooltip Type](#tooltip-type)

Server:
- [Client Integration](#client-integration)
- [Ender Chest Sync Type](#ender-chest-synchronization-type)

***

## Enable Preview
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `true`  
> __JSON Name__: `main.enablePreview`  
> __Added In__: `1.0.0`  
>
> ### Description
> Controls the display of the preview window if a container is hovered.
> If `false`, disables the preview window feature.
***

## Lock Preview Window
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `false`  
> __JSON Name__: `main.lockPreview`  
> __Added In__: `1.0.0`
>
> ### Description
> Locks the preview window above the tooltip.
> When locked, the window will not adapt when out of screen.
***

## Swap Modes
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `false`  
> __JSON Name__: `main.swapModes`  
> __Added In__: `1.0.0`
>
> ### Description
> Swaps the preview modes.
> If `true` pressing `shift` will display the full preview window instead of compact mode.
***

## Always On
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `false`  
> __JSON Name__: `main.alwaysOn`  
> __Added In__: `1.2.0`
>
> ### Description
> If `true`, the preview window is always displayed when hovering a container
> regardless of the `shift` key being pressed.
***

## Theme
> ### Overview
> __Type__: `enum`  
> __Default Value__: `Auto`  
> __JSON Name__: `main.theme`  
> __Added In__: `2.2.0`  
>
> ### Description
> Controls what theme to use when drawing the preview windows.
>
> ### Values
> Value | JSON Value | Description
> -|-|-
> Auto (_default_) | `"AUTO"` | Uses the dark theme setting from LibGui if installed, light theme otherwise
> Light | `"LIGHT"` | The default vanilla-style theme
> Dark | `"DARK"` | A darker version of the vanilla style
***

## Tooltip Type
> ### Overview
> __Type__: `enum`  
> __Default Value__: `Modded`   
> __JSON Name__: `main.tooltipType`  
> __Added In__: `1.0.0`
>
> ### Description
> Controls the type of information to be added in the tooltip of containers.
> 
> ### Values
> Value | JSON Value | Description
> -|-|-
> Modded (_default_) | `"MODDED"` | Adds text if container is empty
> Vanilla | `"VANILLA"` | If the container is a shulker box, shows the first 5 stacks contained
> None | `"NONE"` | No info about the contents is added
***

## Compact Preview NBT
> ### Overview
> __Type__: `enum`  
> __Default Value__: `Separate Items`  
> __JSON Name__: `main.compactPreviewTagBehavior`  
> __Added In__: `1.3.0`
>
> ### Description
> Controls how item stacks that share the same ID but have different NBT data should be represented in the compact preview mode.
>
> ### Values
> Value | JSON Value | Description
> -|-|-
> Separate Items (_default_) | `"SEPARATE"` | Stacks with different NBT are separated
> Ignore | `"IGNORE"` | Always groups stacks with the same ID together
> First Item | `"FIRST_ITEM"` | Stacks with the same ID are grouped together and displayed as having the NBT data of the first stack.
***

## Loot Table Info Type
> ### Overview
> __Type__: `enum`  
> __Default Value__: `Hide`  
> __JSON Name__: `main.lootTableInfoType`  
> __Added In__: `1.4.0`
>
> ### Description
> Controls information about the hovered container's loot table in its tooltip.
>
> ### Values
> Value | JSON Value | Description
> -|-|-
> Hide (_default_) | `"HIDE"` | No info about the loot table is added
> Simple | `"SIMPLE"` | Displays whether the stack uses a loot table
> Advanced | `"ADVANCED"` | Shows the loot table used by the container
***

## Colored Preview Window
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `true`  
> __JSON Name__: `main.coloredPreview`  
> __Added In__: `1.4.2`
>
> ### Description
> Controls whether the preview window should be colored.  
> if `false`, the preview window will always be the same.
***

## Maximum Row Size
> ### Overview
> __Type__: `integer`  
> __Default Value__: `9`  
> __JSON Name__: `main.defaultMaxRowSize`  
> __Added In__ `1.4.4`
>
> ### Description
> The maximum number of item stacks in a row.  
> May not affect modded containers.
>
> ## Values
> Any integer greater than zero.
***

## Show Key Hints
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `true`  
> __JSON Name__: `main.showKeyHints`  
> __Added In__ `2.0.0`
>
> ### Description
> Controls whether the key hint in tooltips is shown.  
***

## Server Integration
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `true`  
> __JSON Name__: `main.serverIntegration`  
> __Added In__ `2.0.1`
>
> ### Description
> If on, the client will try to send packets to the server to allow for extra features such as ender chest previews.
> Note: this only works with servers that have the mod installed and client integration enabled.
***

## Client Integration
> ### Overview
> __Type__: `boolean`  
> __Default Value__: `true`  
> __JSON Name__: `server.clientIntegration`  
> __Added In__ `2.0.0`
>
> ### Description
> If on, the server will send extra preview information (i.e. ender chest content)
> to clients that have the mod installed.  
***

## Ender Chest Synchronization Type
> ### Overview
> __Type__: `enum`  
> __Default Value__: `Active`  
> __JSON Name__: `server.enderChestSyncType`  
> __Added In__ `2.0.0`
>
> ### Description
> Controls the way the server synchronizes the ender chest preview infomation.
>
> ### Values
> Value | JSON Value | Description
> -|-|-
> Active (_default_) | `"ACTIVE"` | Sends a packet to the owner each time the ender chest's contents are changed
> Passive | `"PASSIVE"` | Clients must request an ender chest update each time they preview their ender chest
> None | `"NONE"` | No synchonization, clients will not be able to preview ender chests