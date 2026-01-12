# Features

Complete overview of all features available in JRXML Viewer & Editor.

## 🎨 Visual Preview

The main feature of the extension is the interactive visual preview of JRXML reports.

### Report Visualization
- See the complete structure of your report
- Visual representation of all bands (title, header, detail, footer, etc.)
- Display of all elements: textFields, staticTexts, images, lines, rectangles, subreports, charts

### Interactive Elements
- **Click** on any element to see its properties
- **Hover** to see tooltips with element information
- **Properties panel** shows complete element details

### Zoom & Pan
- **Zoom In/Out** with toolbar buttons or keyboard
- **Mouse wheel** zoom while holding `Ctrl/Cmd`
- **Pan** by clicking and dragging
- **Reset** with double-click or `Ctrl+0`

## 📁 JRXML Explorer Sidebar

Access the sidebar by clicking the JRXML icon in the Activity Bar.

### JRXML Files Panel
- Browse all `.jrxml` files in your workspace
- Folder structure preserved
- Click to open in visual editor
- Refresh button to reload file list

### Properties Panel
Real-time document information:
- Report name and dimensions
- Page size and orientation
- Margins (top, bottom, left, right)
- Column configuration
- Count of parameters, fields, variables
- Band statistics

### Elements Navigator
- Hierarchical tree view organized by band
- Position (x, y) and size information
- Visual icons for each element type
- Quick navigation through report structure

## 🔄 View Switching

### Visual Editor → Source
- Click the `</>` button in editor toolbar
- Right-click file → "Open JRXML Source"

### Source → Visual Editor
- Command Palette: "JRXML: Open Preview"
- Click file in JRXML Files panel

## 📤 Export to HTML

Generate standalone HTML files from your reports:

1. Open a JRXML file in visual preview
2. Click **"📄 Export HTML"** button
3. Choose save location
4. Open the HTML file in any browser

The exported HTML includes:
- Complete visual representation
- All styles embedded
- No external dependencies

## 🎯 Syntax Highlighting

Enhanced syntax highlighting for JRXML files:
- JasperReports-specific elements
- Expressions and variables
- Band definitions
- Property attributes

## 🔧 Commands

| Command | Description |
|---------|-------------|
| `JRXML: Open Preview` | Open visual preview of current file |
| `JRXML: Open JRXML Source` | Open XML source editor |
| `JRXML: Refresh JRXML Files` | Refresh sidebar file list |

## 📊 Supported Elements

The extension supports visualization of:

| Element | Support |
|---------|---------|
| staticText | ✅ Full |
| textField | ✅ Full |
| image | ✅ Full |
| line | ✅ Full |
| rectangle | ✅ Full |
| ellipse | ✅ Full |
| subreport | ✅ Full |
| chart | ✅ Basic |
| barcode | ✅ Basic |
| componentElement | ✅ Basic |
| genericElement | ✅ Basic |
| frame | ✅ Full |
| crosstab | ✅ Basic |
| table | ✅ Basic |

## 🔜 Coming Soon

- Live editing of elements
- Drag and drop positioning
- More export formats
- Report validation
