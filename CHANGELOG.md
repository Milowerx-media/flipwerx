# Changelog

The version shows in the top bar of the app. Click it to see this list inside Loopwerx.

## 0.13.1 (2026-12-22)

- Inside a symbol, the stage and everything around the symbol are greyed out, the stage gets an orange frame and the Editing badge turns orange. Turn the grey off under View.

## 0.13.0 (2026-12-22)

- New brush engine: strokes taper to sharp points at both ends, with separate start and end taper controls.
- Thick and thin lines from pen pressure, with a pressure response setting, and from speed: fast strokes thin out, so a mouse gets thick and thin lines too.
- The Brush panel shows a live sample stroke and tells you whether your pen is sending pressure.
- Tablets that the browser reports as a mouse but that send real pressure now work with the brushes.

## 0.12.1 (2026-12-22)

- Clicking a layer selects all its art on the stage at the current frame; Shift-click more layers to add theirs. Turn it off under Edit > Clicking a layer selects its art.

## 0.12.0 (2026-12-22)

- Distribute to layers (Ctrl+Shift+D, Modify menu, or right-click): each selected object gets a layer named after it, such as its symbol name, and takes its animation with it. A layer left empty is removed.
- Converting to symbol renames a plain "Layer 3" style layer to the symbol's name when the symbol is all it holds.
- Hold Option (Alt) and drag to drag out a copy, with the Selection or Transform tool.

## 0.11.1 (2026-12-22)

- Undo and redo keys work again after you have used a slider, colour or number box in a panel.
- Large Undo and Redo buttons under Width in the toolbar.
- New toolbar icons.

## 0.11.0 (2026-12-22)

- Layer opacity: a slider in the Layer panel, or right-click a layer and choose Layer opacity. The timeline shows the percentage next to the layer name, and exports use it too.

## 0.10.0 (2026-12-13)

- Transform tool (Q): scale, rotate and skew anything you select, including several objects and symbols at once. Ctrl or Cmd on a corner distorts it; add Shift for perspective. The pivot can be dragged, and there are flip buttons.
- The Lattice is now called Warp (W). Switching to it with art selected wraps that art so the 16-point grid can bend it straight away.
- Drag around warp points to lasso them, or Shift-click to pick several, then move only those.
- The Lasso picks objects that are mostly inside it, and tells you how to transform or warp them next.
- Pictures can be distorted and warped too.

## 0.9.0 (2026-11-25)

First numbered version. It includes everything built so far, plus:

- A version number in the top bar, a What's new list, and a notice when a new version loads.
- One click selects just the fill or just the stroke of a shape, and a double-click selects both. Delete removes only the part you picked.
- 1 and 2 zoom the timeline after you click in it.
- Frame Picker window (F): see every frame inside a symbol and click one to show it.
- HTML panels inside `.zxp` extensions open in their own window.
- Saving and exporting work in an ordinary browser tab as well as in Claude.
