<div align="center">

**English** · [Italiano](README.it.md)

# 🏠 Planim-inator

**The floor plan editor that fits in a single file.**

Draw walls and rooms, furnish the place with more than 40 true-to-scale objects and export the result as PNG or SVG.<br>
It runs in your browser, even offline, with nothing to install and no account to create.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![A single HTML file](https://img.shields.io/badge/file-1%20HTML-orange.svg)
![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![Works offline](https://img.shields.io/badge/works-offline-brightgreen.svg)
![Languages: English and Italian](https://img.shields.io/badge/languages-english%20%7C%20italiano-informational.svg)

### [▶ Try it online](https://francescofdd5.github.io/Planim-inator/?lang=en)

[Download `index.html`](https://github.com/FrancescoFdd5/Planim-inator/raw/main/index.html) · [User guide](#user-guide) · [Shortcuts](#keyboard-and-mouse-shortcuts)

![Planim-inator with the sample floor plan](docs/screenshot-en-light.png)

</div>

---

## Contents

- [Why Planim-inator](#why-planim-inator)
- [Quick start](#quick-start)
- [Features](#features)
- [User guide](#user-guide)
  - [The interface](#the-interface)
  - [Language](#language)
  - [Units and coordinates](#units-and-coordinates)
  - [Drawing walls](#drawing-walls)
  - [Creating rooms](#creating-rooms)
  - [Editing rooms](#editing-rooms)
  - [Placing and editing objects](#placing-and-editing-objects)
  - [Doors and windows](#doors-and-windows)
  - [Measurements](#measurements)
  - [Texts](#texts)
  - [Labels](#labels)
  - [Multiple selection, alignment and order](#multiple-selection-alignment-and-order)
  - [Layers and visibility](#layers-and-visibility)
  - [Grid and snapping](#grid-and-snapping)
  - [Themes](#themes)
- [Object library](#object-library)
- [Saving, opening and restoring](#saving-opening-and-restoring)
- [Exporting to PNG and SVG](#exporting-to-png-and-svg)
- [Keyboard and mouse shortcuts](#keyboard-and-mouse-shortcuts)
- [FAQ](#faq)
- [Project file format](#project-file-format)
- [Compatibility](#compatibility)
- [Privacy](#privacy)
- [Known limitations](#known-limitations)
- [For developers](#for-developers)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Why Planim-inator

- **A single file.** The whole editor (interface, graphics and logic) lives in [`index.html`](index.html): copy it to a USB stick, email it or open it from any folder.
- **No dependencies.** No frameworks, no external libraries, no build step: plain HTML, CSS and JavaScript.
- **Offline and private.** The editor makes no network requests. Your projects stay on your computer.
- **Real measurements.** You work in centimeters, areas are calculated in m² and the library objects have the typical size of real furniture.
- **English and Italian.** The interface, object names and number formats (decimal point in English, decimal comma in Italian) follow the language you pick, and you can switch at any time.

---

## Quick start

### Try it online

Open **<https://francescofdd5.github.io/Planim-inator/>**: the editor starts right away in your browser, with nothing to install. Even in the online version your projects stay on your device.

The language follows your browser's. To open it straight in English use [`?lang=en`](https://francescofdd5.github.io/Planim-inator/?lang=en).

### Use it on your computer

1. Download [`index.html`](https://github.com/FrancescoFdd5/Planim-inator/raw/main/index.html) (or clone the repository).
2. Double-click it: it opens in your default browser.
3. The first time, you get a sample floor plan. Press **New** to start from a blank sheet.

```bash
git clone https://github.com/FrancescoFdd5/Planim-inator.git
cd Planim-inator
# then open index.html in your browser
```

### Publish it online with GitHub Pages

1. Fork the repository (or use your own).
2. Go to **Settings → Pages**.
3. Under **Build and deployment** choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the editor is live at `https://<your-username>.github.io/Planim-inator/`.

### Host it on another server

It is a static page: just copy `index.html` to any web server. To try it locally with a server:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

---

## Features

**Drawing**
- Walls with adjustable thickness and **automatic corner joints**.
- **Rectangular** rooms (by dragging) or **polygonal** rooms (corner by corner).
- **Detect rooms**: automatically creates the floors from every perimeter closed by walls.
- **Measurement lines** in meters and free **texts** that you can rotate and color.
- Angles locked to 0° / 45° / 90° with `Shift`.

**Furnishing**
- **44 objects** in 7 categories, drawn in plan view and to real scale.
- Doors and windows that **snap to the wall**, taking its angle and thickness.
- Resizing, free rotation or 15° steps, mirroring, colors and opacity for every object.

**Measurements**
- Area of every room in m² and **total area** of the project.
- Size (width × height) of every room.
- Wall length shown while you draw and edit.

**Organization**
- **Layers**: show or hide rooms, walls, objects, measurements, texts and labels, also by object category.
- **Five visual themes**: Light, Warm, Minimal, Blueprint and Night.
- **Two languages**: English and Italian, with a switch in the top bar.
- Multiple selection, alignment, stacking order, copy, paste and duplicate.
- **Undo / Redo** up to 90 steps.

**Files**
- Save the project to a `.json` file and open it again.
- **Automatic restore** of your last work when you reopen the page.
- **Export** to PNG (from 1× to 4×) or vector SVG, with a choice of background, margin and optional grid.

<div align="center">

![The same project with the Blueprint theme](docs/screenshot-en-blueprint.png)

*The same project with the Blueprint theme.*

</div>

---

## User guide

### The interface

| Area | What it contains |
|---|---|
| **Top bar** | Drawing tools, Undo/Redo, grid and snapping, theme, **Detect rooms**, zoom, the **New**, **Sample**, save 💾, open 📂 and **Export** commands, the **IT / EN** language switch and the **?** help |
| **Left panel** | **Library** tab (the objects you can place) and **Layers** tab (visibility and the list of rooms) |
| **Drawing area** | The floor plan, with the grid |
| **Right panel** | The properties of the selected item. With nothing selected it shows the project summary: name, number of rooms, total area, walls, objects and theme colors |
| **Status bar** (bottom left) | Zoom level, pointer position in cm and a hint about the active tool |

To move around the drawing:
- **Zoom:** mouse wheel (zooms towards the pointer), the **−** and **+** buttons, or the `+` and `-` keys. It goes from 4% to 1000%.
- **Fit to window:** the **Fit** button or the `F` key.
- **Pan:** hold the `space bar` and drag, or drag with the middle or right mouse button, or use the ✋ tool (`H`).

### Language

Planim-inator speaks **English** and **Italian**.

- **On first launch** it follows your browser: Italian if your browser is set to Italian, English in every other case.
- **To change it** use the **IT / EN** switch in the top bar, next to **?**. Your browser remembers the choice.
- **From a link:** add `?lang=en` or `?lang=it` to the page address to open it in a given language.

Switching language also translates the **default names** already in the drawing: library object names, rooms called "Room 1", "Room 2"… and the texts of the sample floor plan. Names you typed yourself stay as they are. The same happens when you open a project created in the other language.

### Units and coordinates

- All internal measurements are in **centimeters**: 1 unit = 1 cm.
- Lengths are shown in meters with two decimals (`3.85 m`), areas in m² with one decimal (`16.7 m²`). In Italian the decimal separator is a comma (`3,85 m`).
- The **X** axis grows to the right and the **Y** axis grows **downwards**.
- Angles are in degrees and grow clockwise.

### Drawing walls

1. Pick the **Wall** tool (`W`).
2. Click the starting point, then click every corner: each click immediately creates a wall segment.
3. Finish with `Enter`, a double-click or `Esc`.

While drawing:
- the length of the current segment is shown;
- `Shift` locks the direction to multiples of 45°;
- the pointer **snaps** to nearby wall ends and room corners (within 12 pixels on screen), otherwise to the grid;
- `Alt` temporarily turns off all snapping.

When two walls share an end, Planim-inator extends them by half their thickness so the corner closes cleanly.

**Editing a wall.** Select it and drag the small circles at its ends to lengthen or rotate it (`Shift` locks the angle). In the right panel you can set the start and end coordinates, **length**, **angle**, **thickness** and **color** precisely. New walls are 10 cm thick.

### Creating rooms

Rooms are the colored floors, with a name and an area. There are three ways to create them:

| Method | How |
|---|---|
| **Rectangular** (`E`, **Rect.** button) | Drag from one corner to the opposite one, or click twice. The size is shown while you drag. |
| **Polygonal** (`R`, **Room** button) | Click each corner. Close it by clicking the first point, with `Enter` or with a double-click. `Shift` locks the angles. At least 3 corners are needed. |
| **Detect rooms** (**⌂ Detect rooms** button) | Finds every perimeter closed by walls and creates a room for each one, already inset by half a wall thickness. It does not duplicate existing rooms and ignores spaces smaller than 0.08 m². |

New rooms are called "Room 1", "Room 2" and so on: rename them from the right panel.

> **Tip.** For **Detect rooms** to work, the walls really have to touch. Draw them with snapping on: their ends attach to nearby ones by themselves.

### Editing rooms

Select a room to see its **area**, **size** and **number of corners** in the right panel, and to edit it:

- **Move a corner:** drag a small circle. With `Shift` the side stays aligned at 0° / 45° / 90° to the previous corner.
- **Add a corner:** double-click a side.
- **Delete a corner:** `Alt` + click the corner (the room must keep at least 3 corners).
- **Scale the whole room:** drag the purple squares at the corners of its bounding box. With `Shift` the scaling is uniform.
- **Update from walls:** recalculates the shape of the room from the walls around it.
- **Make rectangular:** replaces the shape with its bounding rectangle.

**Fill.** Every room has three color modes:

| Mode | Effect |
|---|---|
| **Theme color** | Uses the room color of the active theme. |
| **Linked to walls** | Takes the color of the wall that borders the room for the longest stretch and lightens it towards the background. If you color the walls, the floors follow. Rooms created with **Detect rooms** use this mode. |
| **Custom** | A color of your choice. |

You can also adjust the **opacity**, add a **border** (width and color) and manage the label (see [Labels](#labels)).

### Placing and editing objects

1. In the **Library** tab, click an object: a preview follows the pointer.
2. Click on the floor plan to drop it. If snapping is on, it aligns to the grid.

With an object selected:
- **Move:** drag it. With `Shift` the movement stays horizontal or vertical.
- **Resize:** drag the squares at the corners or on the sides; the opposite side stays put. With `Shift` on a corner you keep the proportions. On very thin objects the side handles are hidden so you can drag them comfortably.
- **Rotate:** drag the orange circle above the object. With `Shift` it rotates in 15° steps. The ↺ ↻ buttons rotate by 90°.
- **Mirror:** the ↔ (horizontal) and ↕ (vertical) buttons.

In the right panel you can also set the **name**, **category**, position, **width**, **depth**, **rotation**, **corner radius**, **fill** and **border** color, **border width** and **opacity**. The **T** button next to a color goes back to the theme color.

### Doors and windows

Doors, double doors, sliding doors, windows and French windows **snap to the nearest wall by themselves** (within 45 cm) when you drop or drag them: they line up with the wall, take its thickness, and an orange circle shows the snap point. If you move the wall afterwards, use **Snap to wall** 🧲 in the panel to attach them again.

The door swing is drawn on the "front" side of the object: use mirroring ↔ ↕ or rotation to choose which way and on which side it opens.

### Measurements

1. Pick the **Measure** tool (`Q`).
2. Drag from the start point to the end point, or click twice. `Shift` locks the angle.

The measurement line shows the distance in meters. When selected, it has two small circles to move its ends (with snapping) and an orange square to move the line away from what it measures. In the panel you set the coordinates, **line offset**, **text size** and **color**.

### Texts

1. Pick the **Text** tool (`T`) and click where you want to write.
2. Type the text in the dialog that opens.

Double-click a text to edit it. In the panel you can change its content, position, **size**, **rotation**, **bold**, **color** and **alignment** (left, center, right).

### Labels

- Every **room** shows its name, its area and, if you turn it on in Layers, its size. You can hide the name, change the text size and color and move the label.
- Every **object** can show its name below itself, with adjustable size, color and position.
- **Drag labels directly on the floor plan** to move them. **Reset position** puts them back in the default spot.

### Multiple selection, alignment and order

- `Shift` + click adds an item to the selection or removes it.
- Drag on an empty area to select with a rectangle (with `Shift` you add to the selection).
- `Ctrl+A` selects everything, except objects in hidden categories.

With several items selected the panel applies changes to every compatible one: fill, border, radius, rotation, wall thickness and color. You can **align** them left, center or right, top, middle or bottom.

For every selection you also get:
- **Order:** bring to front ⤒ or send to back ⤓, relative to items of the same type.
- **Actions:** duplicate ⧉ and delete 🗑.

Item types are always stacked in this order, from bottom to top: rooms, walls, doors and windows, objects, measurements, labels, texts.

### Layers and visibility

The **Layers** tab contains:

- **General visibility:** rooms, walls, objects, measurements, texts.
- **Labels:** room names, area (m²), size (W × H), object names.
- **Object categories:** for each category you can hide the objects 👁 or only their names **A**. Next to the name you see how many objects it holds. At first, the names of **Doors & windows** and **Basic shapes** are hidden.
- **Room list:** click a name to select the room; its area is shown next to it.

Hidden objects are not picked by the selection rectangle or by `Ctrl+A`, and by default they are left out of exports.

### Grid and snapping

- **Grid spacing:** 5, 10, 20, 25 or 50 cm. Every 10 steps there is a stronger line.
- **🧲 Snap** (`S`): points, moves and resizing go in multiples of the grid step.
- **▦ Grid** (`G`): shows or hides the grid.
- **Magnet:** regardless of the grid, points attach to nearby wall ends and room corners.
- `Alt` while dragging turns off all snapping for free positioning.
- The **arrow keys** move the selection by one grid step; with `Shift` by five steps.

### Themes

| Theme | Style |
|---|---|
| **Light** | White background, charcoal walls, ivory floors. The default theme. |
| **Warm** | Cream and wood tones. |
| **Minimal** | Black and white, essential. |
| **Blueprint** | The classic technical drawing: blue background and light lines. |
| **Night** | A dark theme, easy on the eyes. |

The theme sets the colors of the background, grid, walls, rooms, objects, texts and measurements. Items you gave a custom color keep it when you change theme.

---

## Object library

Default sizes in centimeters (width × depth). Once placed, you can resize them freely.

<details>
<summary><b>Doors & windows</b> (5 objects)</summary>

| Object | Size |
|---|---|
| Door | 85 × 10 |
| Double door | 140 × 10 |
| Sliding door | 90 × 10 |
| Window | 120 × 30 |
| French window | 160 × 30 |

</details>

<details>
<summary><b>Living room</b> (8 objects)</summary>

| Object | Size |
|---|---|
| 3-seat sofa | 220 × 90 |
| 2-seat sofa | 160 × 90 |
| Armchair | 85 × 85 |
| Coffee table | 110 × 60 |
| TV stand | 180 × 45 |
| Bookcase | 180 × 35 |
| Rug | 240 × 160 |
| Plant | 50 × 50 |

</details>

<details>
<summary><b>Kitchen</b> (9 objects)</summary>

| Object | Size |
|---|---|
| Table | 160 × 90 |
| Round table | 120 × 120 |
| Chair | 45 × 45 |
| Kitchen counter | 260 × 60 |
| Sink | 60 × 50 |
| Cooktop | 60 × 60 |
| Fridge | 70 × 70 |
| Oven | 60 × 60 |
| Dishwasher | 60 × 60 |

</details>

<details>
<summary><b>Bedroom</b> (7 objects)</summary>

| Object | Size |
|---|---|
| Double bed | 160 × 200 |
| Single bed | 90 × 200 |
| Nightstand | 45 × 40 |
| Wardrobe | 250 × 60 |
| Desk | 130 × 60 |
| Dresser | 100 × 45 |
| Crib | 120 × 65 |

</details>

<details>
<summary><b>Bathroom</b> (6 objects)</summary>

| Object | Size |
|---|---|
| Toilet | 40 × 62 |
| Bidet | 38 × 55 |
| Washbasin | 65 × 48 |
| Shower | 90 × 90 |
| Bathtub | 170 × 75 |
| Washing machine | 60 × 60 |

</details>

<details>
<summary><b>Outdoor & stairs</b> (4 objects)</summary>

| Object | Size |
|---|---|
| Stairs | 110 × 280 |
| Balcony | 300 × 120 |
| Car | 180 × 430 |
| Tree | 150 × 150 |

</details>

<details>
<summary><b>Basic shapes</b> (5 objects)</summary>

| Object | Size |
|---|---|
| Rectangle | 100 × 60 |
| Circle | 80 × 80 |
| L-shape | 120 × 100 |
| Triangle | 100 × 90 |
| Arrow | 120 × 40 |

</details>

---

## Saving, opening and restoring

| Action | How | Result |
|---|---|---|
| **Save** | 💾 or `Ctrl+S` | Downloads the project as `project-name-YYYYMMDD-HHMM.json` |
| **Open** | 📂 | Loads a `.json` file you saved before |
| **New** | **New** button | Clears the sheet (asks for confirmation) |
| **Sample** | **Sample** button | Loads the sample apartment (asks for confirmation) |

**Automatic restore.** On every change the project is saved in the browser's local storage (`localStorage`). When you reopen the page you find your last work and the message "Previous project restored" appears.

> **Watch out.** Local storage keeps **only one project** per browser and is tied to the page address: the file opened from disk and the GitHub Pages version have separate storage. If you clear your browsing data, the project is lost. For important work always use **Save**.

You change the project name in the right panel when nothing is selected; it is used for the names of saved and exported files.

---

## Exporting to PNG and SVG

Press **⤓ Export** or `Ctrl+E`. The options are:

| Option | Values |
|---|---|
| **Format** | PNG (image) or SVG (vector, scales without losing quality) |
| **PNG resolution** | 1× (1 pixel = 1 cm), 2× (default), 3×, 4× |
| **Background** | Theme color, white or transparent |
| **Margin** | Space around the drawing, in cm (default 40) |
| **Include the grid** | Adds the grid to the image |
| **Visible elements only** | Follows the Layers settings (on by default). If you turn it off, everything is exported. |

The dialog shows the size of the exported area and of the resulting PNG in advance. For example, the sample apartment (10 × 8 m, plus title and measurements) with a 40 cm margin covers about 11.7 × 10.7 m and becomes a PNG of about 1165 × 1065 pixels at 1× and 2330 × 2130 pixels at 2×. The exact height depends slightly on the font your browser uses for the title.

Selection handles never end up in the export. PNG images are limited to 80 million pixels: for very large plans lower the resolution or use SVG.

**To print**, export to PNG at 3× or 4× (or to SVG) and print the image.

---

## Keyboard and mouse shortcuts

On a Mac use `Cmd` instead of `Ctrl`.

### Tools

| Key | Tool |
|---|---|
| `V` | Select / move |
| `W` | Wall |
| `R` | Polygon room |
| `E` | Rectangular room |
| `Q` | Measure |
| `T` | Text |
| `H` | Pan |

### Commands

| Key | Action |
|---|---|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Ctrl+C` / `Ctrl+V` | Copy / Paste |
| `Ctrl+D` | Duplicate |
| `Ctrl+A` | Select all |
| `Ctrl+S` | Save the project |
| `Ctrl+E` | Export |
| `Delete` or `Backspace` | Delete the selection |
| `Esc` | Cancel the drawing in progress, deselect and close dialogs |
| `Enter` | Finish the current wall or room |
| Arrow keys | Move by one grid step (`Shift` = 5 steps) |
| `F` | Fit to window |
| `G` | Show / hide the grid |
| `S` | Turn snapping on / off |
| `+` / `-` | Zoom in / out |

### Mouse

| Gesture | Action |
|---|---|
| Wheel | Zoom towards the pointer |
| `Space` + drag, middle or right button | Pan |
| `Shift` + click | Add to or remove from the selection |
| Drag on an empty area | Rectangle selection |
| Double-click a room side | Add a corner |
| `Alt` + click a room corner | Delete the corner |
| Double-click a text | Edit the text |
| `Shift` while drawing | Lock to 0° / 45° / 90° |
| `Shift` while rotating | 15° steps |
| `Shift` on a corner handle | Keep proportions |
| `Alt` while dragging | Turn snapping off |

---

## FAQ

<details>
<summary><b>Where does my data go?</b></summary>

Nowhere: it stays on your computer. The editor makes no network requests. Automatic restore uses the browser's local storage, and files are created only when you press **Save** or **Export**.
</details>

<details>
<summary><b>Does it work without an internet connection?</b></summary>

Yes. Once you have downloaded `index.html`, you can use it completely offline.
</details>

<details>
<summary><b>"Detect rooms" says it cannot find closed rooms. Why?</b></summary>

The walls must form a truly closed perimeter: their ends must meet, or a wall must end on another one. Even a gap of a couple of centimeters leaves the room "open". Redraw the corners with snapping on (without `Alt`), or drag the wall ends until they attach.
</details>

<details>
<summary><b>How do I change the wall thickness?</b></summary>

Select the wall and change **Thickness** in the right panel. To change many at once, select them all (`Shift` + click or a selection rectangle) and set **Wall thickness**.
</details>

<details>
<summary><b>Can I use my project on another computer?</b></summary>

Yes: save it with 💾, copy the `.json` file and open it with 📂 on the other computer.
</details>

<details>
<summary><b>I closed the page without saving. Have I lost everything?</b></summary>

Probably not: reopen the page **in the same browser and from the same address** and the project is restored automatically. It does not work if you cleared your browsing data or used a private window.
</details>

<details>
<summary><b>How do I print the floor plan?</b></summary>

Export to a high-resolution PNG (3× or 4×) or to SVG, then print the image with the program you prefer.
</details>

<details>
<summary><b>The editor opened in Italian. How do I switch it to English?</b></summary>

Pick **EN** in the language switch at the top right, next to **?**. Your browser remembers the choice. Alternatively, open the page with `?lang=en` at the end of the address.
</details>

<details>
<summary><b>Can I open in English a project made in Italian?</b></summary>

Yes: the file format is the same in both languages. When you open it, default names (objects, "Stanza 1"…) switch to the active language; the ones you typed yourself stay unchanged.
</details>

---

## Project file format

Saved projects are JSON files that you can read and even edit by hand. All measurements are in centimeters.

```json
{
  "v": 1,
  "name": "Apartment — ground floor",
  "theme": "chiaro",
  "grid": { "size": 10, "snap": true, "show": true },
  "show": { "rooms": true, "walls": true, "items": true, "roomNames": true, "areas": true,
            "roomSize": false, "itemNames": true, "dims": true, "texts": true },
  "catShow": { "soggiorno": true, "cucina": true },
  "catName": { "aperture": false, "soggiorno": true },
  "walls": [ { "id": "wabc1234", "type": "wall", "x1": 0, "y1": 0, "x2": 1000, "y2": 0, "thickness": 30 } ],
  "rooms": [ { "id": "rabc1234", "type": "room", "name": "Living room",
               "points": [[15, 15], [395, 15], [395, 455], [15, 455]],
               "fillMode": "wall", "opacity": 1, "fill": null, "stroke": "none", "strokeW": 0,
               "lx": 0, "ly": 0, "labelSize": 22 } ],
  "items": [ { "id": "iabc1234", "type": "item", "kind": "sofa3", "cat": "soggiorno", "name": "3-seat sofa",
               "x": 95, "y": 355, "w": 220, "h": 90, "rot": 180,
               "fill": null, "stroke": null, "strokeW": 2, "radius": 2,
               "showLabel": true, "lx": null, "ly": null, "labelSize": 12 } ],
  "dims":  [ { "id": "dabc1234", "type": "dim", "x1": 0, "y1": 0, "x2": 1000, "y2": 0, "off": -70, "size": 20, "sw": 1.4 } ],
  "texts": [ { "id": "tabc1234", "type": "text", "x": 500, "y": -130, "text": "GROUND FLOOR",
               "size": 38, "color": null, "bold": true, "rot": 0, "anchor": "middle" } ]
}
```

*(Shortened example: `catShow` and `catName` hold all seven categories.)*

Theme and category identifiers (`chiaro`, `soggiorno`…) are Italian words in both interface languages, so a project saved in English opens fine in Italian and vice versa.

<details>
<summary><b>Field reference</b></summary>

**Project**

| Field | Meaning |
|---|---|
| `v` | Format version (currently `1`) |
| `name` | Project name |
| `theme` | `chiaro` (Light), `caldo` (Warm), `minimal`, `blueprint` or `notte` (Night) |
| `grid` | `size` step in cm, `snap` snapping on, `show` grid visible |
| `show` | General visibility and labels, as in the Layers tab |
| `catShow` / `catName` | Visibility of objects and names by category: `aperture` (doors & windows), `soggiorno` (living room), `cucina` (kitchen), `camera` (bedroom), `bagno` (bathroom), `esterno` (outdoor & stairs), `generici` (basic shapes) |

**Wall** (`walls`)

| Field | Meaning |
|---|---|
| `x1`, `y1`, `x2`, `y2` | Ends of the wall's center line |
| `thickness` | Thickness in cm |
| `color` | Color (optional, `#rrggbb`); the theme color if missing |

**Room** (`rooms`)

| Field | Meaning |
|---|---|
| `name` | Name |
| `points` | Polygon corners, `[[x, y], ...]` |
| `fillMode` | `theme`, `wall` (linked to walls) or `custom` |
| `fill` | Color used with `fillMode: "custom"` |
| `opacity` | From 0 to 1 |
| `stroke`, `strokeW` | Border color and width |
| `lx`, `ly` | Label offset from the centroid |
| `labelSize`, `labelColor`, `hideName` | Label size and color, hidden name |

**Object** (`items`)

| Field | Meaning |
|---|---|
| `kind` | Library object type (for example `sofa3`, `door`, `bedD`) |
| `cat` | Category |
| `name` | Name shown in the label |
| `x`, `y` | Top-left corner **before** rotation |
| `w`, `h` | Width and depth |
| `rot` | Rotation in degrees around the center |
| `fx`, `fy` | Horizontal and vertical mirroring |
| `fill`, `stroke`, `strokeW`, `radius`, `opacity` | Appearance; `null` means "use the theme" |
| `showLabel`, `lx`, `ly`, `labelSize`, `labelColor` | Label; `lx`/`ly` are relative to the center, `null` = automatic position |

**Measurement** (`dims`)

| Field | Meaning |
|---|---|
| `x1`, `y1`, `x2`, `y2` | Measured points |
| `off` | Distance of the measurement line from the measured points |
| `size` | Text size |
| `sw` | Line width |
| `color` | Color (optional) |

**Text** (`texts`)

| Field | Meaning |
|---|---|
| `x`, `y` | Anchor point |
| `text` | Content |
| `size`, `bold`, `color` | Appearance |
| `rot` | Rotation in degrees |
| `anchor` | `start`, `middle` or `end` |

</details>

---

## Compatibility

Planim-inator needs a recent browser with modern JavaScript (ES2020) and Pointer Events: current versions of **Chrome**, **Edge**, **Firefox** and **Safari** all work.

It is designed for a computer with a **mouse and keyboard**: on tablets and phones it is of limited use.

---

## Privacy

- **No network requests:** no analytics, no tracking, no fonts or libraries loaded from the internet.
- **Automatic restore** only in the browser's local storage, on your device.
- **Files** (`.json`, `.png`, `.svg`) are created only when you download them.
- **Online version:** the page is downloaded from GitHub Pages servers, like any website. Once loaded, the editor sends nothing: your drawings never leave the browser.

> **If you contribute to the repository:** the floor plan of your home is personal data. The [`.gitignore`](.gitignore) file already excludes projects and images saved with the editor's default file names, but always check what you are about to publish.

---

## Known limitations

- **One floor per project:** for a multi-story house use one file per floor.
- **Straight walls only:** no curved walls.
- **Only one project in automatic restore:** to work on several projects use **Save** and **Open**.
- **Undo / Redo** remembers the last 90 changes and is reset when you open another project.
- **New walls** are always 10 cm thick: change it afterwards from the panel.
- **Texts** are typed in the browser's dialog box.
- **Two languages:** English and Italian. To add more, see [Translating the interface](#translating-the-interface).

---

## For developers

There is nothing to install or build: edit `index.html` and reload the page.

### Code structure

The file has three parts: the style (`<style>`), the interface structure (HTML) and the script. The script is split into sections, each with a commented header. Comments and section names are in Italian:

| Section | Contents |
|---|---|
| `utils` | Helper functions: geometry (area, centroid, intersections), colors, measurement formatting |
| `lingue` | The `STR` dictionary with every text in Italian and English, the `tx()` function and the language choice |
| `temi` | The `THEMES` table with the colors of every theme |
| `categorie` / `libreria` | `CATS` (categories) and `LIB` (objects with default sizes) |
| `disegno forme` | `shape()`: the SVG drawing of every object |
| `scena` | The project state `S`, the view `view` and the selection `sel` |
| `cronologia` | Undo/redo with JSON snapshots and automatic saving |
| `geometria` | Wall polygons with joints, bounding boxes, measurements |
| `rilevamento stanze dai muri` | Planar graph of the walls, search for closed faces, inset by half a thickness |
| `render` / `overlay UI` | SVG generation by layer; handles and previews |
| `interazione` / `handle drag` / `strumenti di disegno` | Pointer events, dragging, item creation |
| `pannelli sx` / `pannello dx` | Library, Layers and the properties panel |
| `tastiera` / `vista` | Shortcuts, zoom and fit |
| `esportazione` / `salva / apri` | PNG, SVG and JSON |
| `scena demo` / `cambio di lingua` / `avvio` | The sample apartment, the translation of default names and startup |

The flow is simple: every change updates `S`, then `render()` rebuilds the SVG and `commit()` stores a snapshot for undo/redo and automatic restore.

### Translating the interface

Every text lives in the `STR` dictionary, in the `lingue` section of the script. Each entry is an `[Italian, English]` pair:

```js
'b.detect':['⌂ Rileva stanze','⌂ Detect rooms'],
'm.detected':[n=>`${n} stanze rilevate`, n=>`${n} rooms detected`],
```

- In the script a text is read with `tx('key')`, or `tx('key', parameters…)` when the value is a function.
- In the HTML, the `data-i18n` (text), `data-i18n-title` (tooltip) and `data-i18n-html` (text with markup) attributes are used.
- `def.*` keys are the default names that end up in the project: switching language translates them in the drawing too.
- Library object and category names live directly in `LIB` and `CATS`, also as pairs.

To add a language: add its code to `LANGS`, a third value to every entry of `STR`, `LIB` and `CATS`, and an `<option>` to the `#lang` menu. Where a translation is missing, Italian is used.

### Adding an object to the library

1. Add an entry to `LIB`:
   ```js
   {k:'piano', c:'soggiorno', n:['Pianoforte','Piano'], w:150, h:60},
   ```
   `k` is the identifier, `c` the category, `n` the Italian and English name, `w` and `h` the size in cm.
2. Add a `case` to `shape(kind, w, h, st)` that returns the object's SVG, drawn between `(0,0)` and `(w,h)` with its **front facing down** (+y). The `L`, `R`, `C`, `E` and `P` functions draw lines, rectangles, circles, ellipses and paths with the object's style.
3. If the object should not have the base rectangle, add its identifier to `NO_BASE`.
4. If it is a door or window that must snap to walls, add it to `OPEN_KINDS`.

### Adding a theme

1. Add an entry to `THEMES` with the `bg`, `grid`, `gridM`, `wall`, `room`, `ink`, `open`, `fill` and `stroke` colors.
2. Add the matching `<option>` to the `#theme` menu in the top bar, with `data-i18n="th.<id>"`.
3. Add the theme name to `STR`: `'th.<id>':['Nome italiano','English name']`.

---

## Contributing

Bug reports and suggestions are welcome.

- **Bugs and ideas:** open an [issue](https://github.com/FrancescoFdd5/Planim-inator/issues) describing what you did, what you expected and what happened. If you can, attach a `.json` project that reproduces the problem, **without personal data**. Issues in English or Italian are both fine.
- **Code changes:** fork the repository, create a branch and open a pull request.

To keep the spirit of the project:
- everything stays in **one single** `index.html` file;
- **no external dependencies** and no network requests;
- the interface is in **English and Italian**: every new text must be written in both languages;
- before opening the pull request, test your changes in the main browsers.

---

## License

Released under the **MIT** license: you can use, modify and redistribute it freely, even for commercial purposes, as long as you keep the copyright notice. The full text is in the [LICENSE](LICENSE) file.

---

## Author

Created by the **Console di Spilamberto**.
