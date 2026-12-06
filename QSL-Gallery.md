<img src="https://foldynl.github.io/QLog/screens/qsl_gallery.png" width="60%" height="60%">

The **QSL Card Gallery** provides a visual overview of all QSL card images stored in the QLog database for both paper QSL scans and eQSL images. It is accessible from `Logbook` → `QSL Gallery`.

QSL cards are stored in the database via the [[QSO Detail]] dialog:

- **Paper QSL cards** are imported manually using the `Manage QSL Card` button in the QSL tab of the QSO Detail dialog.
- **eQSL cards** are saved when you open the image from a confirmed QSO in the logbook. See [[Download QSL]].

## Browsing

Cards are displayed as thumbnails in a grid. Each tile shows the card image (or a file icon for non-image files).

Hovering over a card shows a larger preview of the image in a tooltip.

## Filtering

The left panel provides a filter tree to narrow down the displayed cards:

| Filter | Description |
| ------ | ----------- |
| **All QSL Cards** | Shows all cards in the database |
| **Favorites** | Shows only cards marked as favorite |
| **By Country** | Filters cards by DXCC entity |
| **By Date** | Filters by QSO year, expandable to individual months |
| **By Band** | Filters by band |
| **By Mode** | Filters by mode |
| **By Continent** | Filters by continent |

The search box at the top allows filtering the currently shown cards by callsign. The status bar at the bottom shows the number of cards matching the current filter and search.

## Sorting

Use the **Sort by** dropdown to change the order of displayed cards:

- **Date (Newest)** — most recent QSOs first (default)
- **Date (Oldest)** — oldest QSOs first
- **Callsign (A-Z)**
- **Callsign (Z-A)**

## Exporting

**Export Filtered** saves all cards matching the active filter and search using their stored file names. A card replaces an existing file with the same name in the selected folder.

| Context Menu Field | Description |
| ------------------ | ----------- |
| Add to Favorites / Remove from Favorites | Marks the card with a gold star ★ visible in the thumbnail |
| Open | Opens the card in the system default application (image viewer, PDF reader, etc.) |
| Save... | Saves the card file to a location of your choice |

Double-clicking a card is a shortcut for **Open**.
