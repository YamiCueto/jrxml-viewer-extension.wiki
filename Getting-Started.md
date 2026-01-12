# Getting Started

This guide will help you install and start using JRXML Viewer & Editor.

## 📦 Installation

### From VS Code Marketplace (Recommended)

1. Open VS Code
2. Go to Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Search for **"JRXML Viewer"**
4. Click **Install**

### From VSIX File

1. Download the `.vsix` file from [GitHub Releases](https://github.com/YamiCueto/jrxml-viewer-extension/releases)
2. In VS Code, open Command Palette (`Ctrl+Shift+P`)
3. Run **"Extensions: Install from VSIX..."**
4. Select the downloaded file

### From Source (Development)

```bash
# Clone the repository
git clone https://github.com/YamiCueto/jrxml-viewer-extension.git

# Install dependencies
cd jrxml-viewer-extension
npm install

# Compile
npm run compile

# Press F5 in VS Code to run the extension
```

## 🚀 First Steps

### Opening a JRXML File

1. Open any `.jrxml` file in VS Code
2. The extension will automatically open the **Visual Preview**
3. You'll see your report rendered with all elements visible

### Using the JRXML Explorer

1. Click the **JRXML icon** in the Activity Bar (left sidebar)
2. You'll see three panels:
   - **JRXML Files** - All `.jrxml` files in your workspace
   - **Properties** - Document properties and statistics
   - **Elements** - Hierarchical view of report elements

### Switching Views

- **Visual → Source**: Click the `</>` button in the editor toolbar
- **Source → Visual**: Right-click the file → "Open JRXML Preview"

## ⚙️ Initial Configuration

### Default View Setting

If you prefer to open JRXML files in source view by default:

1. Open Settings (`Ctrl+,`)
2. Search for **"JRXML Viewer"**
3. Change **Default View** to `source`

See [[Configuration]] for all available settings.

## 🎓 Next Steps

- Explore all [[Features]]
- Learn the [[Keyboard Shortcuts]]
- Check the [[FAQ]] for tips and tricks
