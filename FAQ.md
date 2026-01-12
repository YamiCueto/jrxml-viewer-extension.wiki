# Frequently Asked Questions

Common questions and answers about JRXML Viewer & Editor.

## 📦 Installation

### Q: The extension doesn't appear after installation
**A:** Try these steps:
1. Restart VS Code completely
2. Check if the extension is enabled in Extensions view
3. Look for "JRXML Viewer" in the Output panel for error messages

### Q: Can I install from a VSIX file?
**A:** Yes! Download the `.vsix` from [GitHub Releases](https://github.com/YamiCueto/jrxml-viewer-extension/releases), then:
1. Open Command Palette (`Ctrl+Shift+P`)
2. Run "Extensions: Install from VSIX..."
3. Select the downloaded file

---

## 🎨 Visual Preview

### Q: The preview shows an error or is blank
**A:** This usually means the JRXML file has parsing errors:
1. Check if the file is valid XML
2. Look for unclosed tags or invalid characters
3. Try opening the file in source view first

### Q: Some elements don't display correctly
**A:** The extension supports most common JasperReports elements. Complex elements like charts and crosstabs have basic support. If you find an unsupported element, please [open an issue](https://github.com/YamiCueto/jrxml-viewer-extension/issues).

### Q: Images don't show in preview
**A:** The preview shows image placeholders. Actual images aren't loaded because:
- Image paths may be relative to the report execution environment
- Images might require runtime resolution
- Security restrictions in VS Code webviews

### Q: Can I edit elements in the visual preview?
**A:** Currently, the visual preview is read-only. You can:
- View and inspect elements
- See their properties
- Export to HTML

Full visual editing is planned for future versions.

---

## 🔧 Configuration

### Q: How do I open files in source view by default?
**A:** 
1. Open Settings (`Ctrl+,`)
2. Search for "JRXML Viewer"
3. Set **Default View** to `source`

Or add to settings.json:
```json
{
  "jrxml-viewer.defaultView": "source"
}
```

### Q: The visual editor opens instead of source view
**A:** Make sure you have the setting configured correctly. If it still opens the visual editor:
1. Right-click the file
2. Select "Open With..."
3. Choose "Text Editor"

---

## 📁 JRXML Explorer

### Q: The sidebar doesn't show my files
**A:** Try:
1. Click the refresh button in the JRXML Files panel
2. Make sure files have `.jrxml` extension
3. Check if the files are in the current workspace

### Q: Properties panel is empty
**A:** The Properties panel updates when you open a JRXML file. Make sure:
1. You have a JRXML file open
2. The file was parsed successfully (no errors)

### Q: Elements panel shows "No elements"
**A:** This happens when:
- No JRXML file is currently open
- The file has no reportable elements
- There was a parsing error

---

## 📤 Export

### Q: Export to HTML doesn't match exactly
**A:** The HTML export is a visual representation, not a pixel-perfect copy. Differences may occur in:
- Font rendering
- Complex expressions (shown as placeholders)
- Runtime-dependent content

### Q: Can I export to PDF?
**A:** Not directly. For PDF generation, you need JasperReports runtime. This extension focuses on design preview.

---

## ⚡ Performance

### Q: The preview is slow with large reports
**A:** For very large reports:
1. Close other preview tabs
2. Use source view for editing
3. Only open preview when needed

### Q: VS Code becomes unresponsive
**A:** If this happens:
1. Close the JRXML preview tab
2. Restart VS Code
3. [Report the issue](https://github.com/YamiCueto/jrxml-viewer-extension/issues) with details about the file

---

## 🐛 Troubleshooting

### Q: How do I report a bug?
**A:** 
1. Open the Output panel (View → Output)
2. Select "JRXML Viewer" from the dropdown
3. Copy the relevant log messages
4. [Open an issue](https://github.com/YamiCueto/jrxml-viewer-extension/issues/new) with:
   - VS Code version
   - Extension version
   - Steps to reproduce
   - Log messages

### Q: Where are the logs?
**A:** 
1. View → Output
2. Select "JRXML Viewer" in the dropdown
3. Logs show parsing and extension activity

---

## 💡 Tips

### Q: What's the best workflow for editing reports?
**A:** Recommended workflow:
1. Open the file in visual preview to understand structure
2. Use the Elements panel to navigate
3. Switch to source view for editing
4. Switch back to preview to verify changes

### Q: Can I use this with JasperSoft Studio?
**A:** Yes! The files are fully compatible. You can:
- Design in JasperSoft Studio
- Preview in VS Code with this extension
- Edit XML directly in VS Code when needed
