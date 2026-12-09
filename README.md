# LN2 Inventory

**Live demo:** https://elnln2project.netlify.app/

A drag-and-drop web app for managing cryopreserved samples in a liquid nitrogen tank. It shows the tank as towers and boxes, so you can see where every vial is, move boxes between slots, and fill box grids by dragging vials into place.

## Storage model

Inventory is organized the way a real LN2 tank is:

```
Tank
└── Towers (configurable capacity, default 15 box slots)
    └── Boxes (9×9 or 10×10 grid)
        └── Vials (one per grid position)
```

Boxes and vials that haven't been put away yet live in two staging areas, **Unplaced Boxes** and **Unplaced Vials**, until you drag them into a location.

## Features

**Boxes**
- Create boxes in 9×9 or 10×10 formats
- Drag boxes from the Unplaced list into an empty tower slot, or between slots
- Move a placed box back to the Unplaced list
- Delete a box, with a confirmation step; any vials inside go back to Unplaced Vials, so no records are lost

**Vials**
- Add vials in batches: enter the quantity once and every vial in the batch gets the same metadata, a shared batch ID, and its own number within the batch
- Each vial records label, experiment name, cell type, passage, concentration, freeze date, and owner
- Open a box in the **Box Contents Editor** and drag vials into grid positions
- Remove a single vial or clear a whole box; removed vials go back to Unplaced Vials

**Selecting and editing**
- Click to select one vial, Shift-click to select several, or select a whole batch at once
- Edit metadata for a single vial, a multi-selection, or a whole batch in one step
- Metadata editing applies to unplaced vials; placed vials are view-only in the box editor

## Tech stack

- [React](https://react.dev) + [Vite](https://vite.dev)
- [React DnD](https://react-dnd.github.io/react-dnd/) with the HTML5 backend for drag and drop
- [uuid](https://github.com/uuidjs/uuid) for box, vial, and batch IDs
- Deployed on [Netlify](https://www.netlify.com)

## Getting started

Requires [Node.js](https://nodejs.org) 18 or later.

```bash
git clone https://github.com/laurelstokely/LN2-Inventory.git
cd LN2-Inventory
npm install
npm run dev
```

Then open the local URL shown in the terminal (usually http://localhost:5173).

| Command           | What it does                         |
|-------------------|--------------------------------------|
| `npm run dev`     | Start the dev server with hot reload |
| `npm run build`   | Build for production into `dist/`    |
| `npm run preview` | Serve the production build locally   |
| `npm run lint`    | Run ESLint                           |

## Project structure

```
src/
├── App.jsx                        # App state and all inventory handlers
└── components/
    ├── TowersContainer.jsx        # Tank view: towers and box slots (drop targets)
    ├── TabbedManagementForm.jsx   # Add/edit boxes, vials, and towers
    ├── UnplacedList.jsx           # Staging list for unplaced boxes
    ├── UnplacedVials.jsx          # Staging list for unplaced vials, with selection
    ├── BoxContentsEditor.jsx      # Grid editor for placing vials in a box
    └── ConfirmDialog.jsx          # Confirmation before deleting
```

## Demo data

The app loads with a sample tank ("Tank Alpha") holding two towers (15 and 10 slots) and four unplaced vials from two batches, so you can try placing boxes and vials right away.

## Current limitations

- **No saved data yet.** Inventory lives in browser memory only, so refreshing the page resets it to the demo data.
- Adding, renaming, and resizing towers is not finished yet.
- Editing a box's label and format after creation is not finished yet.

## Roadmap

- [ ] Save inventory (localStorage or a backend database)
- [ ] Finish tower management (add, rename, change capacity)
- [ ] Box metadata editing
- [ ] Search and filter vials (by cell type, owner, freeze date)
- [ ] Export inventory to CSV

## Author

Laurel Stokely · [GitHub](https://github.com/laurelstokely) · [LinkedIn](https://www.linkedin.com/in/laurel-stokely-streamlining/)
