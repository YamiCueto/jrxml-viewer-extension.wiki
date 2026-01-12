# Configuration

All available settings for JRXML Viewer & Editor.

## ⚙️ Settings

Access settings via:
- **File → Preferences → Settings** (`Ctrl+,`)
- Search for **"JRXML Viewer"**

### jrxml-viewer.defaultView

Choose which view opens by default when opening JRXML files.

| Value | Description |
|-------|-------------|
| `preview` | Open in visual preview mode (default) |
| `source` | Open in XML source code editor |

**Example in settings.json:**
```json
{
  "jrxml-viewer.defaultView": "source"
}
```

## 🎨 Recommended VS Code Settings

These VS Code settings work well with JRXML files:

```json
{
  // Associate .jrxml with XML for better editing
  "files.associations": {
    "*.jrxml": "jrxml"
  },
  
  // Format on save (for source view)
  "[jrxml]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "redhat.vscode-xml"
  },
  
  // XML extension settings (if installed)
  "xml.format.splitAttributes": true,
  "xml.format.preserveAttributeLineBreaks": true
}
```

## 🔧 Workspace Settings

You can have different settings per project by creating a `.vscode/settings.json` file:

```json
{
  "jrxml-viewer.defaultView": "preview"
}
```

## 🎯 Recommended Extensions

These extensions complement JRXML Viewer:

| Extension | Purpose |
|-----------|---------|
| [XML (Red Hat)](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) | XML formatting and validation |
| [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml) | XPath evaluation |

## 📝 File Associations

The extension automatically registers for `.jrxml` files. If you have issues:

1. Right-click a `.jrxml` file
2. Select **"Open With..."**
3. Choose **"JRXML Visual Editor"**
4. Check **"Use this editor for all .jrxml files"** (optional)
