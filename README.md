# Floor Plan Card (Home Twin)

![Floor Plan Card preview](docs/images/preview.png)

*Rendered from the card code with example data (no real Home Assistant). Sample apartment.*

<details><summary>More screenshots</summary>

**3D view**

![Floor Plan Card – 3D view](docs/images/3d-view.png)

**Built-in editor**

![Floor Plan Card – Built-in editor](docs/images/editor.png)

**Tracing a background plan**

![Floor Plan Card – Tracing a background plan](docs/images/tracing-template.jpg)

</details>

A central, editable floor plan of your home for Home Assistant – a "digital twin" in 2D and 3D.
Draw floors, rooms, walls, windows/doors, outdoor areas and furniture in the built-in editor, place devices
(lights, switches, thermostats, sensors, motion detectors, BLE positions) and show live states. Wall tablets
show named **cut-outs** of the same plan, so a change to the plan applies everywhere at once.

- Card types: `custom:home-twin-card` and `custom:haus-grundriss` (same card, old name kept for compatibility)
- Version: 2.42.0-beta.1 (3D module `home-twin-3d.js` 2.15.0-beta.1)
- UI language: German (English translation not yet available). Option names are German and kept for compatibility.

> Built for the author's own home. All coordinates are in meters (x to the right, y down).

## Features

- Editor (admins): rooms as rectangles or polygons, automatic inner/outer walls from room edges, free walls,
  per-wall thickness/height, doors and windows on walls, outdoor areas (lawn, garden, hedge, deck, paving,
  gravel, water, asphalt) and paths, furniture symbols, own images and own 3D models, undo/redo, snapping grid,
  multiple floors.
- Background plan per floor for tracing (PDF, DXF, PNG, JPG, SVG), visible only in the editor by default,
  see [Tracing a background plan](#tracing-a-background-plan).
- Walls and lines in the background plan are detected, and points snap to them while drawing,
  see [Snapping to the plan](#snapping-to-the-plan).
- Floor below shown translucently in the editor for orientation, alignment and scale,
  see [Showing the floor below](#showing-the-floor-below).
- 3D view merges room walls and free walls into one continuous wall body: mitred corners, closed gaps, no seams.
  With cut walls, the top edge runs continuously around corners at 45° and follows the viewing direction.
- Residential units and parties: assign rooms to units, show other units as glass outline or hide them.
- Export/import of the whole house, a floor, a unit or a single room as JSON.
- PC workplaces with monitors, case and peripherals, status and actions.
- Devices on the plan: light (with light cone in the light color), switch, thermostat (current › target,
  flame while heating), sensor values, detectors, BLE position (entity attributes `x`, `y`, `floor`).
- Building from LISA: button **LISA** (admins, master card) – enter address and API key, choose your building, sync now, decide on
  conflicts or disconnect. Needs home_twin_ha_integration 0.8.0 or newer.
- Network devices placed in LISA (via home_twin_ha_integration 0.8.0 or newer): button **Netzwerk**, in 2D and 3D, tap for IP
  address, switch port and state. Option `netzwerk: true` shows them from the start, `netzwerk: false` removes the button.
- Floor order: choose which floor lies on which (e.g. a basement added last), add floors above or below.
- Multi-part windows and door units: any number of sashes, doors and fixed panes side by side, optional top light,
  own contact per sash or door.
- Door types: interior, front door (aluminium/wood), steel, fire door, patio door, each fully adjustable.
- Window/door states (open/tilted/closed), pulsing when open while the alarm is armed or heating is on.
- Realistic 2D rendering (soft wall shadows, textures) or classic flat style.
- 3D view (three.js, bundled locally – works offline): walls, openings, doors, furniture, lights as real light
  sources, daylight from `sun.sun`, orbit controls; optional apartment-building context (neighbor units,
  stairwell, roofs).
- Rooms linked to Home Assistant areas: tap a room name to see and control the area's devices.
- Named cut-outs (`ausschnitt:`) for room tablets, `modus: fenster` for a house-wide windows/doors overview
  with light/motion/heating/person layers.
- Plan storage in the [home_twin_ha_integration](https://github.com/SysriX/home_twin_ha_integration)
  (database with revisions and live updates). Without the integration the plan is read from / saved to the
  Lovelace dashboard `haus-grundriss` (master card with `plan:`).
- Parts can be arranged freely inside [room_panel_ha_card](https://github.com/SysriX/room_panel_ha_card)
  (`rp-extcard` bridge, `teil:`), and the panel's `floorplan` module embeds cut-outs.

## Requirements

- Home Assistant 2024.1 or newer.
- Recommended: [home_twin_ha_integration](https://github.com/SysriX/home_twin_ha_integration) (plan database,
  BLE positions). Optional: [room_panel_ha_card](https://github.com/SysriX/room_panel_ha_card).

## Installation

### HACS (custom repository)

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/SysriX/floor_plan_ha_card`, category **Dashboard**.
2. Install **Floor Plan Card (Home Twin)**.
3. The resource is `/hacsfiles/floor_plan_ha_card/floor_plan_ha_card.js` (type *JavaScript module*).
   Only this file is registered; `home-twin-3d.js` and `vendor/` are loaded on demand from the same folder.

### Manual

Copy the whole `dist/` folder content (`floor_plan_ha_card.js`, `home-twin-3d.js`, `vendor/`) into one folder,
e.g. `/config/www/raum-tablet-card/`, and add the resource `/local/raum-tablet-card/floor_plan_ha_card.js`
(type *JavaScript module*). The script locates the 3D module next to itself (the old file name
`haus-grundriss.js` is still recognized).

## Configuration

Master card (whole plan, with editor):

```yaml
type: custom:home-twin-card
# plan_id: main          # plan in the home_twin integration (default main)
# twin: false            # force the old Lovelace storage
# etage: basement        # show one floor
# labels: true
# legend: true
# height: 500px
```

Cut-out on a room tablet:

```yaml
type: custom:home-twin-card
ausschnitt: office       # ID of a cut-out drawn in the editor
# quelle: haus-grundriss # dashboard holding the plan (fallback without integration)
# ansicht: 3d            # 3D instead of 2D
# stil: klassisch        # flat 2D style
# neigung: 30            # 3D camera tilt in degrees
# rund: 14 / rahmen: 3 / schatten: true   # corner radius, frame, shadow
```

Windows/doors overview for a hallway tablet:

```yaml
type: custom:home-twin-card
modus: fenster
etagen: alle
alarm_entity: alarm_control_panel.home_alarm
# ebenen: [licht, bewegung]                  # layers on at start: licht, bewegung, heizung, werte, ble
# ebenen_schalter: [licht, bewegung, heizung, ble]
```

Further 3D options: `wandhoehe`, `schatten3d: false`, `bewegen3d: false`, `tageslicht: false`, `knopf3d: false`,
`gebaeude: wohnung|etage|haus`, `raum_tippen: true|false`.

## Tracing a background plan

Every floor can have its own background plan to draw rooms, walls, doors and windows on top of.

1. Open the editor, choose the floor, select nothing, and load a file under **Vorlage** (template).
   Supported: PDF (page selectable), DXF (ASCII), PNG, JPG, SVG. Save DWG files as DXF or PDF first.
2. Set the size: enter the plan scale for a PDF (e.g. 1:100), or use **📏 Maßstab: 2 Punkte**, tap two points and
   enter their real distance. DXF files with units are sized automatically.
3. Align it with **✥ Verschieben: Punkt → Ziel** (tap a point on the template, then its target), or enter position
   and rotation. Opacity and light/dark lines are adjustable.
4. Draw on top. The 🗺 button in the toolbar hides and shows the templates while editing.

Outside the editor the template is hidden. To show it there for a floor, enable **auch außerhalb des Editors
anzeigen**; `vorlage: false` in a card always hides it. Images are stored in Home Assistant's image storage
(at most 10 MB each, larger ones are scaled down automatically), not in the plan itself.

> Files in Home Assistant's image storage can be opened without login by anyone who knows their random address.

### Snapping to the plan

With a background plan loaded, the editor detects horizontal and vertical walls (double lines or filled) and lines in it,
and also finds slanted walls near the pointer. A green marker shows what a point will snap to.

- **Rooms** snap to the inner face of outer walls and to the centre of inner walls, **free walls** to the wall centre,
  **outdoor areas and paths** to the drawn lines. Moving corners, room sides and walls snaps as well.
- Wall thickness is taken from the plan for new rooms and walls (can be switched off).
- The 🧲 button turns snapping on and off, hold Shift to place freely. **Einrasten auf** switches from walls to the exact
  lines of the plan.
- Scans tilted by up to 5° are straightened on loading; for plans loaded earlier use **⟂ Plan gerade richten**.

Set the scale first: detection needs real wall thicknesses (about 5 to 60 cm). Detection is automatic and not perfect;
furniture or dimension lines can also attract points.

## Showing the floor below

While drawing a floor, the editor shows the next lower floor translucently in orange (walls, windows, doors, stairs,
room names). New points snap to its corners (hold Shift to place freely).

- The 🧅 button in the toolbar turns it on and off. With nothing selected, the section **Ebene darunter anzeigen**
  lets you pick a different floor, set the opacity and also show that floor's background plan.
- If the plans have different scales, load the background plan of the current floor and use
  **⛶ An Ebene darunter ausrichten**: tap a corner on the plan, the same corner on the floor below, then repeat with a
  second corner far away. Position, scale and rotation are calculated from the two pairs.

These settings are kept per browser and are not part of the saved plan.

## User data folders

Not part of this repository – create them yourself if you use the feature:

| Path | Used for |
|---|---|
| `/config/www/grundriss/` → `/local/grundriss/<file>.png` | own furniture/plan images (PNG/JPG/SVG; small files can also be uploaded in the editor) |
| `/config/www/grundriss/moebel/` → `/local/grundriss/moebel/<model>.dae` | own 3D furniture models (COLLADA `.dae` from SketchUp with its texture folder, or `.glb`/`.gltf`) |

## Licenses

- Code: MIT License, see [LICENSE](LICENSE).
- `dist/vendor/`: [three.js](https://threejs.org/) and its loaders/controls, MIT License (see `dist/vendor/three-LICENSE.txt`);
  [PDF.js](https://mozilla.github.io/pdf.js/), Apache License 2.0 (see `dist/vendor/pdfjs-LICENSE.txt`).
