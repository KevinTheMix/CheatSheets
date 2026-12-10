# Inkscape

Inkscape is a FOSS vector graphics editor, serving as alternative to Adobe Illustrator.

## Quick Tips

* Pull left Toolbox menu bar to the right to enlarge it & align tools icons as multiple columns
* Alpha & Opacity are not the same (alpha is an intrinsic part of a RGBa color whereas opacity is an additional property)

### App Formats

| System | Type | Asset | Size | Safe area | Colors |
| ------ | ---- | ----- | ---- | --------- | ------ |
| Android | Launcher (adaptive) | Foreground | 1024×1024 px PNG (108 dp layer) | Central 66 dp circle (about 61%) | Pink `#ffb2be` logo, transparent |
| Android | Launcher (adaptive) | Background | No file, hex color in config | Full layer | Cream `#fff8f7` |
| Android 13+ | Launcher (themed) | Monochrome | 1024×1024 px PNG | Same as foreground | Solid black silhouette, transparent (system recolors it) |
| Android 12+ | Splash | Icon, no icon background | 1152×1152 px PNG (288 dp) | 768 px circle (192 dp) | Pink logo and stars, transparent |
| Android 12+ | Splash | Icon, with icon background | 960×960 px PNG (240 dp) | 640 px circle (160 dp) | Pink logo and stars, transparent, plus icon background color |
| Android 12+ | Splash | Window background | No file, hex color | Full screen | Light `#fff8f7`, dark `#191112` |
| Google Play | Store listing | Icon | 512×512 px PNG | Full square (Google applies mask) | Opaque: cream `#fff8f7` background, pink logo |
| iOS | Launcher and App Store | Icon | 1024×1024 px PNG, square | Full square (iOS applies mask) | Opaque, no alpha: cream background, pink logo |
| Both (in-app) | In-app icons | `scroll_one`, `scroll_list`, `scroll_done`, `scroll_spiral` | SVG, about 180×161 px native | n/a | Single light color `#eee7e6`, tinted in Flutter |

## Glossary

* Areas
  * **Background** = color of unlimited work area around page
  * **Border** = outline (and optional shadow) drawn around page
  * **Document** = actual net content in a page (page minus margins)
  * **Drawing** = all objects in file, whether inside or outside page
  * **Page** = full page rectangle including margins, there can be multiple pages in a project
* **Density-Independent Pixel** (dp or dip) = Android's virtual unit of length (≈ 1/160 inch), used to size things physically the same regardless of a device's pixel density
  * Defined against a baseline screen of 160 dpi (at that density, 1 dp == 1 pixel)
  * Pixels per dp scale with density: px = dp × (dpi ÷ 160)
* **Dots Per Inch** (dpi) or more correctly **Pixels Per Inch** (ppi) = pixel density, sometimes called resolution (which also means pixel count ie MxN)
* **Fill** = object color
* **Path** = basic vector object
* **Stroke** = surrounding line color, part of path (can be straight/rounded, colored, widened)

## GUI

* Top
  * Menus
    * **File** > *Document Properties* = set canvas width, height, background color
    * **Edit** > *Settings* (*Show Welcome dialog*)
    * **Object** = (un)group, raise/lower, rotate, flip
  * **Tool Control Bar** = contextual (depends on chosen tool)
* Left = Toolbox
* Right = **Command Bar** = Quick actions (open, save, cut/copy)
* Bottom
  * **Palette**
    * `Click` = set Fill color, Shift + Click` = set Stroke color
  * **Status Bar** = contextual information (number of selected objects, scaling factor, rotation angle)

## Shortcuts

* `Alt` = focus view on selected layer
* `Ctrl + Alt + C` = convert border as path
* `Ctrl + Shift + 4` = center view on page
* `Ctrl + Shift + A` = Align & Distribute
  * `Click` object to align first, then `Shift + Click` target second, then choose relative to *Last selected*
* `Ctrl + Shift + C` = convert object (eg text) to path
* `Ctrl + Shift + D` = Document Properties
* `Ctrl + Shift + E` = Export (Document, Page, Selection, Custom)
* `Ctrl + Shift + F` = Fill & Stroke
* `Ctrl + Shift + G` = ungroup
* `Ctrl + Shift + L` = Layers and Objects
* `Ctrl + Shift + M` = Transform
* `Ctrl + Shift + O` = Object Properties
* `Ctrl + Shift + P` = Settings
* `Ctrl + Shift + Page Up/Down` = move layer up/down (within its parent)
* `Ctrl + +` = Union
* `Ctrl + -` = Difference
* `Ctrl + A` = select all objects in a layer
* `Ctrl + B` = toggle scrollbars
* `Ctrl + D` = Duplicate
* `Ctrl + G` = Group (creates a subfolder with grouped objects)
* `Ctrl + R` = toggle rulers
* `Shift` = select multiple objects
* `Shift + Alt + P` = toggle Palette
* `Middle-Drag` = move canvas around
* `1` = zoom at 1:1
* `2` = zoom at 1:2
* `3` = zoom on selection
* `4` = zoom on content
* `5` = zoom on page
* `6` = zoom on page width
* `H` = flip selection horizontally
* `V` = flip selection vertically

### Tools

* `*` (Star) = draw star/polygon shapes
* `B` (Bézier) = line or curve paths
  * `Click` = draw line
  * `Drag` = Bézier curve
  * `Ctrl` = use 15° steps
* `D` = colour picker
  * `Click` = capture Fill
  * `Shift + Click` = capture Stroke
  * `+ Drag` = capture area average colour
  * `+ Alt` = capture inverse colour
  * `Ctrl + C` = copy colour under mouse to clipboard
* `E` (Ellipse) = draw circle/ellipse/arc shapes
  * `Drag Circle Handle` = draw a pie chart
  * `Drag Outside` = draw a straight arc
* `N` (Nodes) = manipulate individual/**multiple** nodes of a path
  * Make selected nodes hard (click twice to reset), soft, symmetric, automatic
  * Manually adjust smoothness of curves, or enlarge some nodes as a group
* `R` (Rectangle) = draw rectangle shapes (drag circle handle to round corners, click *Make corners sharp* to reset)
* `S` (Select)
  * `Click` = toggle between scaling & rotating/skewing handles (Status Bar shows angle/scale)
  * `Drag + Space` = Duplicate dragged object at current location
  * (In scaling mode) `Ctrl` = locks aspect ratio
  * (In scaling mode) `Shift` = draws from center out
  * (In rotating/skewing mode) `Ctrl` = locks 15° steps
  * (In rotating/skewing mode) `Shift` = uses opposite as pivot
  * (In rotating/skewing mode) `Drag Center` = move center (even outside)
    * `Ctrl` = follow axes
    * `Shift + Click` = reset
* `X` (Boolean) = Shape Builder Tool (to add/subtract shapes)
* **Pages** = create new pages with standard or custom dimensions & margins
