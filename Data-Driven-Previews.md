<p align="center">
<img src="https://github.com/user-attachments/assets/801f8d16-02be-4593-8251-3af39356c97b" width=500 alt="custom shulker box example">
<br>
<em>Custom box with rows of size 5, orange window color, and no tooltip hints.</em>
</p>

> [!NOTE]  
> This feature is available on version 4.2.0 and later for Minecraft 1.20.6 and later

> [!NOTE]  
> You may only override items which already previews such as shulker boxes, chest, and modded containers.  
> It does *not* work on arbitrary items

# Description

ShulkerBoxTooltip supports overriding some properties of preview-able items (see the list below) using custom NBT data on a stack-by-stack basis.  
Overrides are located in the `shulkerboxtooltip` compound tag or the `minecraft:custom_data` item component, you may create them using a command of the following format:
```mcfunction
give @s chest[minecraft:custom_data={shulkerboxtooltip:{}}]
```

# Supported Properties

Any of the following properties may be overridden. When omitted, falls back to the default behavior of the item (e.g. A shulker box will use `window_color: {category: shulkerboxtooltip:shulker_boxes, id: shulker_box}` for its window color when missing).

## `should_display`

**Type**: boolean  
**Description**: Controls whether the preview window is allowed to display.
<details>
<summary>Example</summary>

Shulker box with no preview window:
```mcfunction
give @p minecraft:shulker_box[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{should_display:false}}]
```
<img src="https://github.com/user-attachments/assets/41fc5843-b57f-4031-a393-c0bf36c160d8" alt="shulker box with no preview" width=500>
</details>

## `inventory_max_size`

**Type**: integer  
**Description**: Limits the number of slots to display in the preview
<details>
<summary>Example</summary>

Barrel with only two slots:
```mcfunction
give @p minecraft:barrel[minecraft:container=[{slot:1,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{inventory_max_size:2}}]
```
<img src="https://github.com/user-attachments/assets/8ec70cbc-24b8-4046-b55a-de905f85a594" alt="barrel with two slots example" width=500>
</details>

## `active_slot_count`

**Type**: integer  
**Description**: The number of slots that are not disabled. Disabled slots will be grayed out.  
**Added in version**: 5.4.0
<details>
<summary>Example</summary>

Red shulker box with 3 active slots:
```mcfunction
give @p minecraft:white_shulker_box[minecraft:container=[{slot:1,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{active_slot_count:3}}]
```
<img width="1114" height="571" alt="image" src="https://github.com/user-attachments/assets/106f5f89-9b09-4487-81f5-0c0b6fddd54f" />
</details>

## `selected_slot`

**Type**: integer  
**Description**: Index of the current selected slot. The name of the selected item will show above the tooltip.  
**Added in version**: 5.4.0
<details>
<summary>Example</summary>

Red shulker slot 1 (cobblestone stack) selected:
```mcfunction
give @p minecraft:red_shulker_box[minecraft:container=[{slot:1,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{selected_slot:1}}]
```
<img width="964" height="693" alt="image" src="https://github.com/user-attachments/assets/f6c322c4-478d-43fb-b715-7add33003adb" />
</details>

## `max_row_size`

**Type**: integer  
**Description**: The maximum number of slots per row in full preview mode.
<details>
<summary>Example</summary>

Red shulker box with rows of 3 slots:
```mcfunction
give @p minecraft:red_shulker_box[minecraft:container=[{slot:1,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{max_row_size:3}}]
```
<img src="https://github.com/user-attachments/assets/8d3cb156-6913-43e8-b375-49ac0bdaf53b" alt="red shulker box with rows of 3" width=500>
</details>

## `compact_max_row_size`

**Type**: integer  
**Description**: The maximum number of slots per row in compact preview mode.  
**Added in version**: 5.2.0

## `full_preview_available`

**Type**: boolean  
**Description**: Controls whether the full preview window can be shown.
<details>
<summary>Example</summary>

Shulker box with full preview disabled:
```mcfunction
give @p minecraft:shulker_box[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{full_preview_available:false}}]
```
<img src="https://github.com/user-attachments/assets/5f8ce973-5a40-4b42-b73e-4de5c401c137" alt="shulker box without full preview" width=500>
</details>

## `show_tooltip_hints`

**Type**: boolean  
**Description**: Whether to show hints like "Left Controls: lock tooltip" in the tooltip of the container.
<details>
<summary>Example</summary>

Shulker box without key hints:
```mcfunction
give @p minecraft:shulker_box[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{show_tooltip_hints:false}}]
```
<img src="https://github.com/user-attachments/assets/83c45b55-66e5-4eef-a52f-461bf43422ef" alt="shulker box without key hints" width=500>
</details>

## `tooltip_hint_lang_key`

**Type**: string  
**Description**: The localization string to use for the "view contents" hint.
<details>
<summary>Examples</summary>

White shulker box with modified hint text:
```mcfunction
give @p minecraft:shulker_box[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{tooltip_hint_lang_key:"gui.proceed"}}]
```
<img src="https://github.com/user-attachments/assets/9d1c5aa6-a38c-496e-aab4-4b8dc3293bbe" alt="white shulker with modified hint text" width=500>
</details>

## `full_tooltip_hint_lang_key`

**Type**: string  
**Description**: The localization string to use for the "view full contents" hint.

## `lock_tooltip_hint_lang_key`

**Type**: string  
**Description**: The localization string to use for the "lock tooltip" hint.

## `window_color`

**Type**: integer OR compound of format `{category: "mod:category_id", id: "color_key_id"}`  
**Description**: Overrides the window color with a specific color code or a named color key.  Color keys are listed in the "Colors" tab of the mod's configuration screen.
<details>
<summary>Examples</summary>

Chest using `#ff5512` for its preview window color:
```mcfunction
give @p minecraft:chest[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}},{slot:15,item:{id:diamond_sword}}],minecraft:custom_data={shulkerboxtooltip:{window_color:16733458}}]
```
<img src="https://github.com/user-attachments/assets/12151807-41f8-4816-a025-55840a05dd9f" alt="chest with fixed color code" width=500>

Chest using ender chest color:
```mcfunction
give @p minecraft:chest[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}},{slot:15,item:{id:diamond_sword}}],minecraft:custom_data={shulkerboxtooltip:{window_color:{category:"shulkerboxtooltip:default",id:"ender_chest"}}}]
```
<img src="https://github.com/user-attachments/assets/b6c2a6a9-1a59-4ec5-ba85-fd2eaf23106c" alt="chest with fixed color code" width=500>
<img src="https://github.com/user-attachments/assets/b337d4f9-40dd-4e6e-ac37-82db2f9821e4" alt="colors configuration" width=500>

</details>

## `texture`

**Type**: string / resource location (format: `namespace:path/to/texture.png`)  
**Description**: Use the specified texture for the preview window. Accepts any texture from vanilla, mods, and resource packs. Works best with textures similar to [shulker_box_tooltip.png](https://github.com/MisterPeModder/ShulkerBoxTooltip/blob/1.21.x/common/src/main/resources/assets/shulkerboxtooltip/textures/gui/shulker_box_tooltip.png)
<details>
<summary>Example</summary>

Dispenser using cobblestone as the preview texture:
```mcfunction
give @p minecraft:dispenser[minecraft:container=[{slot:2,item:{id:cobblestone,count:31}}],minecraft:custom_data={shulkerboxtooltip:{texture:"minecraft:textures/block/cobblestone.png"}}]
```
<img src="https://github.com/user-attachments/assets/2a8b4dc6-ad5f-4a94-96c9-7c978aa79da1" alt="dispenser with cobblestone preview texture" width=500>
</details>

## `can_insert_items`

**Type**: boolean  
**Description**: Controls whether the player is allowed to insert items into the container by clicking with a stack.

**not yet implemented**

## `can_extract_items`

**Type**: boolean  
**Description**: Controls whether the player is allowed to extract items from the container by clicking.

**not yet implemented**

# Developer Notes

Overrides are controlled by the `OverridingPreviewProvider` class, which wraps the `PreviewProvider` instance of the item when it has the `shulkerboxtooltip` compound tag.
