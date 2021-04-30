# Menu

1. **View > Snap to Pixel** ❌ : Turn off this feature.
1. **Window > Control** ✅ : Toggle this to show/hide the top control bar.

# Preferences

### (1) General

| State | En | Fr | State | En | Fr |
| :---: | --- | --- | :---: | --- | --- |
| ∅ | Disable Auto Add/Delete || ✅ | Double click To isolate ||
| ∅ | Use Precise Cursors || ∅ | Use Japanese crop marks ||
| ✅ | Show Tool Tips || ✅ | Transform pattern tiles ||
| ✅ | Show/Hide Rulers Across All Documents || ∅ | Scale corners ||
| ✅ | Anti-aliased Artwork || ∅ | Scale strokes & effects ||
| ∅ | Select Same Tint % || ✅ | Enable content aware defaults ||
| ∅ | Show The Home Screen When No Documents Are Open || ∅ | Honor Scale on PDF Import ||
| ∅ | Use legacy « File New » interface || ✅ | Zoom with Mouse Wheel<br>-or-<br>Force Enable Pinch-to-Zoom on Touchpad ||
| ∅ | Use Preview Bounds | ||||
| ✅ | Display Print Size at 100% Zoom | ||||
| ✅ | Append \[Converted\] Upon Opening Legacy Files | ||||
| ✅ | Show system compatibility issues at startup | ||||

---

### (2) Selection & Anchor Display

#### Selection

- Tolerance: `3` px

| State | En | Fr |
| :---: | --- | --- |
| ∅ | Object selection by Path only ||
| ✅ | Snap to point `1` px ||
| ✅ | Control click to select Objects behind ||
| ∅ | Constrain path dragging on segment reshape ||
| ∅ | Show anchor points in selection tool and shape tools ||
| ✅ | Zoom to selection ||
| ∅ | Move locked and hidden Artwork with Artboard ||

#### Anchor points, Handle and Bounding box display

| State | En | Fr |
| :---: | --- | --- |
| ✅ | Highligh anchors on mouse over ||
| ∅ | Show handles when multiple anchors are selected ||
| ✅ | Hide corner widget for angles greater than: `177`° ||

- Enable rubber band for: ✅ Pen tool ✅ Curvature tool

---

### (5) Guides & Grid

#### Grid

- Gridline every: `10`px
- Subdivisions: `5`
- ✅ Grids in back
- ✅ Show pixel grid (above 600% zoom)

---

### (6) Smart Guides

#### Display options

| State | En | Fr | State | En | Fr |
| :---: | --- | --- | :---: | --- | --- |
| ✅ | Alignment guides || ✅ | Anchor/Path labels ||
| ✅ | Object highlighting || ✅ | Measurement labels ||
| ∅ | Transform tools || ✅ | Spacing guides ||

- ∅ Construction guides: `90° & 45° Angles`

#### Snapping Tolerance: `4 pt`

---

### (11) Performance

#### Others

- Undo counts: `100`

---

### (12) File Handling & Clipboard

#### Files

- Number of Recent Files to display (0-30): `20`

## SVGs

Here's how I generate cleaned SVG icons

1. Design it within Adobe Illustrator.
1. Save it as « `….ai.svg` » on your station.
1. Go online to the **_SVGOMG_ webapp** : https://jakearchibald.github.io/svgomg/
1. Upload my « `….ai.svg` ».
1. Download the optimised SVG file and rename it from « `….ai.svg` » to « `….svg` ».
1. Open the file with my HTML text editor.
1. Replace `id`s attributes by `class` wherever it is possible.

### SVGO Plugin

About « **SVG O**ptimisation » : https://www.sarasoueidan.com/blog/svgo-tools/

* _SVG NOW for Adobe Illustrator_ : https://github.com/davidderaedt/SVG-NOW

## Patterns

> Tiled background textures are define as **_Patterns_** in Illustrator.

### Create a new _pattern_

   1. Available from the menu : `Object > Pattern > Make`.
   1. Once done the new pattern is available from with the **Swatchs** window.

### Apply a _pattern_ to fill a shape :

   * To resize both the container AND it's pattern applied as a Swtach : `[Select the object] > [Right click] > Transform > Scale`.