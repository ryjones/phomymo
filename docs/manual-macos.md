<!-- SPDX-License-Identifier: MIT -->

# Phomymo for Mac User Manual

A guide to designing and printing labels with the Phomymo app for macOS.

The Mac app wraps the same label designer as the browser version in a native document window. Designing a label works the same way in both; what differs is how you open and save labels, how you connect a printer, and a few things the browser needs that the app does not. If you use Phomymo in a browser, read the [browser manual](manual.html) instead.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Label Files](#label-files)
3. [Connecting a Printer](#connecting-a-printer)
4. [Adding Elements](#adding-elements)
5. [Element Properties](#element-properties)
6. [Templates and Batch Printing](#templates-and-batch-printing)
7. [Print Settings](#print-settings)
8. [Custom Printer Definitions](#custom-printer-definitions)
9. [Exporting](#exporting)
10. [Differences from the Browser Version](#differences-from-the-browser-version)
11. [Troubleshooting](#troubleshooting)

---

## Getting Started

Phomymo for Mac needs macOS 13 or later and a Phomemo printer that connects over Bluetooth.

### Building the App

The app is built from source with Xcode's command-line tools:

```bash
cd macos
xcodebuild -project Phomymo.xcodeproj -scheme Phomymo -configuration Release -derivedDataPath build build
open build/Build/Products/Release/Phomymo.app
```

Copy `Phomymo.app` from `macos/build/Build/Products/Release/` to your Applications folder to keep it.

### The Window

Opening the app gives you a new, untitled label. Each label has its own window, and each window has three main areas:

- **Toolbar** (top) - Buttons to add elements, undo/redo, arrange layers, and export
- **Canvas** (center) - Your label design area with zoom controls
- **Properties Panel** (right) - Edit the selected element's properties

![Interface overview](screenshots/01-getting-started/02-interface-overview.png)

The screenshots in this manual show the designer on its own; in the app it sits inside a standard Mac window with the menu bar above it.

The app works without an internet connection. The fonts and libraries the designer uses are built into it.

---

## Label Files

In the Mac app a label is an ordinary file with the extension `.phomymo`. Everything in the **File** menu works the way it does in other Mac apps.

| Menu item | Shortcut | What it does |
|---|---|---|
| **File ▸ New** | ⌘N | Opens a new, empty label in its own window |
| **File ▸ Open…** | ⌘O | Opens a `.phomymo` file, or a `.json` design exported from the browser version |
| **File ▸ Open Recent** | | Lists the labels you opened or saved most recently; **Clear Menu** empties the list |
| **File ▸ Save…** | ⌘S | Saves the label; asks for a name and location the first time |
| **File ▸ Save As…** | ⇧⌘S | Saves a copy under a new name and continues working in the copy |
| **File ▸ Revert to Saved** | | Discards changes made since the last save |
| **File ▸ Close** | ⌘W | Closes the window, asking first if there are unsaved changes |

### Unsaved Changes

When a label has changes that are not saved, the red close button in the window's title bar shows a dot. Closing the window or quitting the app then asks whether to save. The app does not save automatically, so save your work with ⌘S as you go.

### Opening Labels from Finder

Double-click a `.phomymo` file in Finder to open it in Phomymo. You can also drag a file onto the app's icon in the Dock.

### Several Labels at Once

Every label opens in its own window. Windows can be gathered into tabs in one window, like tabs in Finder, using the tab commands macOS adds to the **View** and **Window** menus. Each window connects to the printer on its own, so a printer can be in use by only one window at a time.

### Sharing Labels with the Browser Version

A `.phomymo` file contains the same data the designer produces with **Export ▸ Export as JSON**. This means:

- A `.json` design exported from the browser version opens in the app with **File ▸ Open…**.
- A `.phomymo` file loads in the browser version through its JSON import. The browser's file picker lists only `.json` files, so give a copy of the label the extension `.json` first.

### The Save and Load Buttons in the Toolbar

The designer's own **Save** and **Load** toolbar buttons keep named designs in a list stored inside the app, not in files. That list is separate from your `.phomymo` files and is not visible in Finder. Use the **File** menu when you want a label you can find, copy, back up, or send to someone.

---

## Connecting a Printer

The app prints over Bluetooth.

1. Switch the printer on.
2. Click **Connect** in the top toolbar.
3. The first time, macOS asks whether Phomymo may use Bluetooth. Click **Allow**.
4. A **Connect to a Printer** panel lists the printers found nearby. Select yours and click **Connect**.
5. The app detects the printer model and configures the correct settings.

If the list stays on "Looking for printers…", check that the printer is on, charged, and not already connected to a phone or another window.

### Remembered Printers

A printer that has connected once is remembered. Each time you open a window, the app looks for remembered printers for about ten seconds and connects to one that is switched on and in range, without showing the panel.

To stop this, choose **Phomymo ▸ Forget Remembered Printers**. The next connection will show the panel again.

### USB Printers

USB printing is not available in the Mac app. Printers that need USB, such as the PM-241 shipping label printer, work with the browser version of Phomymo in Chrome or another Chromium-based browser.

---

## Adding Elements

Use the toolbar buttons to add elements to your label. Each element appears on the canvas and can be dragged, resized, and rotated.

### Text

Click **Text** to add a text element. It starts in inline edit mode - type your text and click outside to finish.

![Text element added](screenshots/02-adding-elements/01-text-element-added.png)

### Barcodes

Click **Barcode** to add a barcode. The default format is Code 128 - change it in the properties panel.

![Barcode added](screenshots/02-adding-elements/02-barcode-element-added.png)

### QR Codes

Click **QR** to add a QR code. Enter any text or URL in the properties panel.

![QR code added](screenshots/02-adding-elements/03-qr-element-added.png)

### Shapes

Click **Shape** to open the shape menu, then pick from rectangle, ellipse, triangle, or line.

![Shape dropdown](screenshots/02-adding-elements/04-shape-dropdown.png)

![Rectangle added](screenshots/02-adding-elements/05-rectangle-element-added.png)

### Images

Click **Image** to choose a picture with the standard Mac file panel. Images can be scaled, cropped, and dithered for thermal printing.

![Image added](screenshots/02-adding-elements/06-image-element-added.png)

### Multiple Elements

You can add as many elements as you need. Use the layer buttons (Raise/Lower) to control which elements appear on top. Select several elements with Shift-click, and group them with ⌘G.

![All elements](screenshots/02-adding-elements/07-all-elements-on-canvas.png)

---

## Element Properties

Click any element on the canvas to select it. The properties panel on the right updates to show that element's settings.

### Text Properties

Text elements have the most options: font family, size, bold/italic/underline, text color, background color, horizontal and vertical alignment, word wrap, and auto-scale.

![Text properties panel](screenshots/03-element-properties/01-text-properties-panel.png)

Change the text content in the textarea and adjust styling with the buttons and inputs below.

![Text modified](screenshots/03-element-properties/02-text-properties-modified.png)

### Fonts

The font menu always includes a **System Fonts** group listing every font installed on your Mac, alongside the fonts built into the designer. There is no "Add System Fonts" step as there is in the browser. A label that uses a system font needs that font installed on any other Mac that opens it.

### Barcode Properties

Set the barcode data and format (Code 128, EAN-13, UPC-A, or Code 39). You can toggle the text display below the barcode.

![Barcode properties](screenshots/03-element-properties/03-barcode-properties-panel.png)

![Barcode modified](screenshots/03-element-properties/04-barcode-properties-modified.png)

### QR Code Properties

Enter the data to encode. The QR code auto-sizes based on content length.

![QR properties](screenshots/03-element-properties/05-qr-properties-panel.png)

![QR modified](screenshots/03-element-properties/06-qr-properties-modified.png)

### Shape Properties

Choose the shape type, fill style (solid, dithered grayscale, or none), stroke color, stroke width, and corner radius (rectangles only).

![Shape properties](screenshots/03-element-properties/07-shape-properties-panel.png)

![Shape modified](screenshots/03-element-properties/08-shape-properties-modified.png)

### Position and Size

All elements share position (X, Y), size (Width, Height), and rotation controls at the top of the properties panel. You can type exact values or drag elements on the canvas.

![Position properties](screenshots/03-element-properties/09-position-properties.png)

---

## Templates and Batch Printing

Templates let you print multiple labels with different data - like name badges, product labels, or address labels.

### Creating Template Fields

Use `{{FieldName}}` syntax in any text, barcode, or QR code element. For example, type `{{Name}} - ${{Price}}` in a text element.

When template fields are detected, a purple **Template** button appears in the toolbar.

![Template field in text](screenshots/04-templates-batch/01-template-field-in-text.png)

### Template Panel

Click the template button to open the template panel, which shows your detected fields and data management options.

![Template panel](screenshots/04-templates-batch/02-template-panel-open.png)

### Importing Data

Click **Manage Data** to open the data dialog. You can import a CSV file or manually add rows.

![Empty data dialog](screenshots/04-templates-batch/03-template-data-dialog-empty.png)

Click **Import CSV** and choose your file in the Mac file panel. The CSV headers should match your field names (e.g., `Name,Price`).

![CSV imported](screenshots/04-templates-batch/04-csv-data-imported.png)

### Previewing Labels

Click **Preview** to see all your labels rendered with the data. Click any thumbnail to see it full-size.

![Preview grid](screenshots/04-templates-batch/05-preview-grid.png)

### Batch Printing

Click **Print All** to print every label in sequence. A progress indicator shows the current label being printed. You can cancel at any time.

---

## Print Settings

Click the **gear icon** in the toolbar to open print settings.

![Print settings dialog](screenshots/05-print-settings/01-print-settings-dialog.png)

### Choosing a Printer Model

The **Printer Model** dropdown lists all supported printers. The default is **Auto-detect**, which identifies your printer from its Bluetooth name.

![Printer dropdown](screenshots/05-print-settings/02-printer-model-dropdown.png)

If auto-detection doesn't work (e.g., your printer broadcasts a serial number instead of a model name), select your model manually.

![Printer selected](screenshots/05-print-settings/03-printer-selected.png)

### Print Density

The density slider controls how dark the print is (1 = light, 8 = dark). Some printers may not respond to this setting.

![Density adjusted](screenshots/05-print-settings/04-density-adjusted.png)

### Other Settings

- **Copies** - Number of copies to print
- **Feed After Print** - How much blank space to feed after the label

Click **Save** to apply your settings. They are kept by the app and apply to every label, not stored in the label file.

![Settings saved](screenshots/05-print-settings/05-settings-saved.png)

---

## Custom Printer Definitions

If your printer isn't in the built-in list, or if you need to tweak settings for your specific hardware, you can create custom printer definitions.

### Opening the Manager

In Print Settings, click **Manage Printers** to open the printer definitions manager.

![Printer definitions list](screenshots/06-custom-printers/01-printer-defs-list.png)

### Adding a New Printer

Click **Add New Printer** to open the editor form.

![New printer form](screenshots/06-custom-printers/02-new-printer-form.png)

Fill in the fields:

- **ID** - Unique identifier (lowercase, no spaces)
- **Display Name** - What appears in the dropdown
- **Group** - Dropdown group label
- **Protocol** - The print protocol your printer uses (M-series, M02, M110, D-series, P12/Tape, or TSPL)
- **Width (bytes)** - Print head width (each byte = 8 pixels = ~1mm at 203 DPI)
- **DPI** - 203 (standard) or 300 (high-res)
- **Alignment** - How the label is positioned on the print head
- **Auto-detect Patterns** - Bluetooth device name prefixes for automatic recognition

![Filled form](screenshots/06-custom-printers/03-new-printer-filled.png)

After saving, your custom printer appears in the list with a **custom** badge and in all printer dropdowns.

![Custom in list](screenshots/06-custom-printers/04-custom-printer-in-list.png)

### Editing Built-in Printers

Click **Edit** on any built-in printer to override its settings. Modified built-ins show a **modified** badge.

![Editing built-in](screenshots/06-custom-printers/05-editing-builtin.png)

![Modified badge](screenshots/06-custom-printers/06-modified-builtin-in-list.png)

### Deleting and Resetting

- **Delete** - Removes custom printers you created
- **Reset** - Reverts a modified built-in printer back to its original settings

![After delete](screenshots/06-custom-printers/07-after-delete.png)

![After reset](screenshots/06-custom-printers/08-after-reset.png)

Custom and modified printer definitions are kept by the app on this Mac and stay in place between launches. They are not stored in label files, so they do not travel with a label you send to someone else.

---

## Exporting

The toolbar's **Export** menu saves the label as JSON, PDF, or PNG. Choosing one opens the standard Mac save panel, where you pick the name and location.

Links in the designer, such as the project's website, open in your default browser.

---

## Differences from the Browser Version

| | Mac app | Browser version |
|---|---|---|
| Labels | `.phomymo` files, with Open Recent, Save As, and Revert | Designs kept in the browser, plus JSON import and export |
| Bluetooth | Built in, through macOS | Needs Chrome, Edge, or another Chromium-based browser |
| USB printing (PM-241) | Not available | Available |
| Remembered printers | Reconnects when a window opens | Connect each time |
| System fonts | Always listed | Added with "Add System Fonts" after a permission prompt |
| Internet connection | Not needed | Needed to load the page |
| Phone and tablet layout | Not used; the window has a minimum size | Used on small screens |

---

## Troubleshooting

**The printer does not appear in the Connect panel.** Make sure it is switched on and charged, and that no phone or other Phomymo window is connected to it. If the panel reports a Bluetooth problem instead of a list, open **System Settings ▸ Privacy & Security ▸ Bluetooth** and switch Phomymo on, and check that Bluetooth itself is on.

**The app connects to a printer I no longer want to use.** Choose **Phomymo ▸ Forget Remembered Printers**, then connect to the right one.

**A file will not open.** The app opens `.phomymo` files and JSON designs exported by Phomymo. Other JSON files are rejected with "The file is not a Phomymo label design."

**I saved with the toolbar's Save button and cannot find the file.** That button keeps the design in the app's own list; use the toolbar's **Load** button to get it back, then **File ▸ Save…** to make a file.

**Changes were lost after closing.** The app does not save automatically. Watch for the dot in the red close button and save with ⌘S.

**I need the manual again.** Choose **Help ▸ Phomymo Manual**.
