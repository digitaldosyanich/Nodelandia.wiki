Welcome to the Nodelandia wiki!
# Nodelandia – v0.1 Alpha

**Nodelandia** is an experimental node-based UI playground, focusing on the foundation for a flexible, Houdini-inspired node editor.
This **0.1 Alpha** release delivers the core UX, visual styles, and node/wire interaction features, without yet implementing data-processing logic.


## ✨ Current Features

### Node Interaction

* **Add nodes** — via Tab menu.
* **Select nodes** — LMB click.
* **Move nodes** — Drag by shape.
* **Duplicate nodes** — Alt + Drag.
* **Copy/Paste nodes** — Ctrl+C / Ctrl+V, works on multiple selections.
* **Rename** — Click node label to edit.
* **Enter folders** — Double-click folder/container nodes.
* **Path navigation** — Breadcrumbs above canvas track folder path and allow navigation back.
* **Shape customization** — `X` key for Shape Picker.
* **Color customization** — `C` key for Color Picker.
* **Null node defaults** — Circular, dashed outline, no fill.

### Wire Interaction

* **Wire styles** — Bezier, Manhattan, PortFillet (switchable).
* **Rewire** — Drag from input or output to reattach.
* **Highlight** — Yellow outline on selection.
* **No duplicate overlapping wires** — Automatic prevention.

### Selection & Canvas

* **Rectangle selection** — LMB drag.
* **Deselect** — Click empty space.
* **Pan** — Middle mouse button.
* **Zoom** — Mouse wheel.
* **MiniMap** — View whole canvas.
* **Custom background grid** — Adjustable color/spacing.

---

## 📦 Data Model

Each node has a **unique ID** and stores its attributes:

* **id** — Unique identifier.
* **type** — Node type (e.g., null, folder, custom).
* **position** — { x, y } on canvas.
* **data** — Custom attributes such as color, shape, label, etc.
* **parentFolder** — For folder hierarchy tracking.

Folder navigation is tracked via a **path array**, used for rendering the breadcrumb navigation above the canvas.

---

## 📂 Project Structure

```
/src
  App.jsx                // Main app logic and layout
  App.css                // Styles

  /nodes
    CustomNode.jsx       // Custom node rendering

  /edges
    manhattan.js              // Manhattan path logic
    portfillet.js              // PortFillet path logic
    RoundedManhattanEdge.jsx  // Manhattan style component
    PortFilletEdge.jsx        // PortFillet style component
    RoundedConnectionLine.jsx // Bezier/rounded preview line
    PortFilletConnectionLine.jsx // PortFillet preview line

  /ui
    ColorPicker.jsx      // Color selection
    ShapePicker.jsx      // Shape selection
    WireStyleToggle.jsx  // Wire style toggle
    TopBar.jsx           // Top toolbar
    AddNodeMenu.jsx      // Node creation

  /graph
    constants.js         // Labels, swatches, shapes
    utils.js             // Utility functions

  /app
    useAltDuplicate.js   // Alt+Drag duplication logic
    useClipboard.js      // Copy/Paste logic
    useEdgeStyle.js      // Wire style state management
    useGraphState.js     // Node/edge state management
    useHotkeys.js        // Keyboard shortcuts
    useSelection.js      // Selection box logic

  index.js               // Entry point

```

## 🛠 Editing Guide

* **Add a shape** → `constants.js` + `CustomNode.jsx`.
* **Change colors** → Edit `SWATCHES` in `constants.js`.
* **Add wire style** → New file in `/edges` + register in `App.jsx`.
* **Change grid** → `<Background />` props in `App.jsx`.


## 🚧 Limitations (Alpha)

* No node execution/data logic.
* No ghost wire for click–click creation.
* No undo/redo.
* Basic folder navigation.
* No save/load state.



