[RU guide](https://piglinmine.com/guide/ispolzovanie-kisti-v-glassential-renewed-0F8dmy)


# Glassential Brush

> **Available since version 3.4.0.**

The **Glassential Brush** is a tool for customizing the colorable glass blocks added by Glassential Renewed. With it you can paint any glass in the full RGB spectrum and toggle a set of functional properties — light emission, redstone output and entity pass-through — all from a single in-game screen.

<img width="1030" alt="Glassential Brush Tuning screen" src="https://github.com/user-attachments/assets/b7a8d47d-f582-4eab-900d-5e9bae0c34c6" />

---

## Works with

The brush applies to all colorable glass variants:

- **Colorable Glass**
- **Colorable Stained Glass**
- **Colorable Glass Pane**
- **Colorable Stained Glass Pane**

---

## Opening the tuning screen

Hold the brush and **right-click in the air** (not on a block) to open the **Glassential Brush Tuning** screen.

### Color picker
- The large square sets **saturation/brightness**, the vertical bar sets the **hue**.
- The chosen color is previewed on the right, with its **hex code** shown below (e.g. `#CA0CED`).

### Properties
Toggle any combination of these checkboxes — they are applied to the glass along with the color:

| Property | Effect |
|----------|--------|
| **Emit Light** | The glass glows at full light level (15). |
| **Emit Redstone Signal** | The glass outputs a full redstone signal (15). |
| **Pass Player** | Players walk straight through the glass. |
| **Pass All Entities** | All entities pass through the glass. |

Press **Apply** to save your settings into the brush.

---

## Applying settings

Settings are **stored on the brush itself**. To apply them, simply **right-click a colorable glass block** with the brush in hand. The block instantly takes on the brush's color and properties.

You can re-tune the brush at any time and paint as many blocks as you like — no resources are consumed.

<img width="1517" alt="Painted colorable glass blocks" src="https://github.com/user-attachments/assets/5fc8d576-9601-44f2-9d4d-6c21d27f0759" />

---

## Eyedropper — copy a color from any block

**Shift + right-click any block** to copy its color straight into the brush. This works on:

- **Colorable glass** — copies the exact stored RGB.
- **Tinted blocks** like grass, leaves and water (vanilla *and* modded) — copies the in-game tint color.
- **Any other block** — falls back to the block's map color.

A chat message confirms the result:
- ✅ *"Color #RRGGBB copied to brush"*
- ❌ *"Couldn't copy a color from this block"* (only for the rare block with no usable color)

This lets you match the exact shade of the world around you in one click.

---

## Tooltip

Hover over the brush to see its current configuration at a glance — the active color and which properties are enabled.

<img width="318" alt="Brush tooltip" src="https://github.com/user-attachments/assets/17a86e8d-1ab9-4b5a-850d-d98a5756558a" />

---

## Tips

- The brush never runs out — paint freely.
- Use the **eyedropper** to grab a color from a block you like, then fine-tune it in the picker.
- Combine **Emit Light** with a bright color for glowing colored lamps, or **Emit Redstone Signal** for hidden colored redstone sources.
- **Pass Player** / **Pass All Entities** turn colored glass into invisible-feeling barriers or secret passages.

