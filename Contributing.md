# Contributing

Thank you for your interest in contributing to JRXML Viewer & Editor! 🎉

## 🌟 Ways to Contribute

### Report Bugs
Found a bug? [Open an issue](https://github.com/YamiCueto/jrxml-viewer-extension/issues/new) with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- VS Code and extension versions
- Sample JRXML file (if possible)

### Suggest Features
Have an idea? [Open a feature request](https://github.com/YamiCueto/jrxml-viewer-extension/issues/new) with:
- Clear description of the feature
- Use case / why it would be helpful
- Mockups or examples (if applicable)

### Submit Code
Want to fix a bug or add a feature? Pull requests are welcome!

## 🛠️ Development Setup

### Prerequisites
- Node.js 20.x or higher
- npm 9.x or higher
- Visual Studio Code 1.85.0 or higher
- Git

### Setup

```bash
# Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/jrxml-viewer-extension.git
cd jrxml-viewer-extension

# Install dependencies
npm install

# Compile
npm run compile

# Open in VS Code
code .
```

### Running the Extension

1. Open the project in VS Code
2. Press `F5` to launch Extension Development Host
3. A new VS Code window opens with the extension loaded
4. Open a `.jrxml` file to test

### Watch Mode

For active development:
```bash
npm run watch
```

This recompiles automatically when you save files.

## 📁 Project Structure

```
jrxml-viewer-extension/
├── src/
│   ├── extension.ts              # Extension entry point
│   ├── jrxmlEditorProvider.ts    # Custom editor (visual preview)
│   ├── jrxmlParser.ts            # JRXML file parser
│   ├── jrxmlFilesProvider.ts     # File explorer tree
│   ├── jrxmlPropertiesProvider.ts # Properties panel tree
│   └── jrxmlElementsProvider.ts  # Elements navigator tree
├── media/
│   ├── preview.css               # Visual preview styles
│   └── preview.js                # Visual preview logic
├── syntaxes/
│   └── jrxml.tmLanguage.json     # Syntax highlighting
├── package.json                  # Extension manifest
└── tsconfig.json                 # TypeScript config
```

## 📝 Pull Request Process

1. **Fork** the repository
2. **Create a branch** for your feature/fix:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes** with clear commits
4. **Test** your changes thoroughly
5. **Update documentation** if needed
6. **Submit a PR** with:
   - Clear title and description
   - Reference to related issues
   - Screenshots for UI changes

### Commit Messages

Follow conventional commits:
```
feat: add new feature
fix: resolve bug in parser
docs: update README
chore: update dependencies
refactor: improve code structure
```

## 🧪 Testing

Before submitting a PR:

1. Test with various JRXML files
2. Check both visual preview and source view
3. Verify sidebar panels work correctly
4. Test on different VS Code themes

## 📋 Code Style

- Use TypeScript
- Follow existing code patterns
- Add comments for complex logic
- Keep functions focused and small

## 🏷️ Versioning

We use [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.

## 💬 Questions?

- Open a [Discussion](https://github.com/YamiCueto/jrxml-viewer-extension/discussions)
- Check existing [Issues](https://github.com/YamiCueto/jrxml-viewer-extension/issues)

---

**Thank you for helping make JRXML Viewer better!** 🙏
