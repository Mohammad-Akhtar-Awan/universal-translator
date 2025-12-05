# Universal Translator - Professional Desktop Translation Suite

A professional-grade, feature-rich desktop application for real-time translation supporting 60+ languages with beautiful UI and full RTL language support.

## Features

### Core Translation Features
- **60+ Languages Support**: English, Spanish, French, Chinese, Arabic, Japanese, Korean, Russian, and many more
- **Real-time Translation**: Instant translation as you type (for shorter texts)
- **Auto Language Detection**: Automatically detect source language
- **Translation Caching**: Improved performance with intelligent caching system
- **Unlimited Text Length**: Handle long documents (up to 5000 characters per translation)

### User Interface
- **Professional Modern Design**: Clean, intuitive interface inspired by Google Translate
- **Split-View Layout**: Source and translation side by side for easy comparison
- **Live Character Count**: Real-time character and word count
- **One-Click Copy**: Easily copy translations to clipboard
- **Swap Languages**: Quickly swap source and target languages
- **Tab-Based Organization**: Translator, History, and Settings tabs

### Language Support
- **LTR Languages**: English, Spanish, French, German, Italian, Portuguese, Russian, Chinese, Japanese, Korean, etc.
- **RTL Languages**: Arabic, Hebrew, Urdu, Persian, etc.
- **Complex Scripts**: Devanagari (Hindi), Bengali, Tamil, Telugu, Kannada, Malayalam, Thai, Lao, Myanmar, etc.
- **Full Script Support**: CJK characters, diacritical marks, and special characters

### Advanced Features
- **Translation History**: Keep track of all translations with search capability
- **Export History**: Export translation history to JSON format
- **Keyboard Shortcuts**: Quick access to common functions
- **Background Processing**: Threading prevents UI freezing during translation
- **Error Handling**: Graceful error handling with informative messages

## Requirements

- Python 3.8 or higher
- PyQt6 6.6.0+
- deep-translator 1.11.4+
- Internet connection (for translation service)

## Installation

### ⚡ Quick Installation (Recommended for Users)

Simply download and run `UniversalTranslatorSetup.exe`:

1. **Download** the installer from the releases page
2. **Double-click** `UniversalTranslatorSetup.exe`
3. **Follow** the installation wizard
4. **Choose** installation location (default: `C:\Program Files\Universal Translator`)
5. **Select** options (desktop shortcut, PATH)
6. **Click Install** and wait for completion
7. **Done!** Use the desktop shortcut or Start Menu entry to launch

For detailed installer guide, see: [`BUILD_INSTALLER_GUIDE.md`](BUILD_INSTALLER_GUIDE.md)

### For Developers

To build the installer yourself:

#### Prerequisites
Ensure you have Python 3.8+ installed. You can download it from [python.org](https://www.python.org/downloads/)

#### Step 1: Clone/Download the Project
```bash
cd universal_translator
```

#### Step 2: Create Virtual Environment (Recommended)
```bash
python -m venv venv
venv\Scripts\activate
```

#### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

#### Step 4: Build the Installer
```bash
python build_installer.py
```

Or use the batch script:
```bash
build_installer.bat
```

This creates:
- `UniversalTranslatorSetup.exe` - Main installer (ready to distribute)
- `UniversalTranslator.exe` - Application executable
- `UniversalTranslatorUninstaller.exe` - Uninstaller

For detailed build instructions, see: [`INSTALLER_QUICKSTART.md`](INSTALLER_QUICKSTART.md)

## Uninstallation

### Uninstall Installed Application

If you installed using the installer executable, use one of these methods:

**Method 1: Control Panel (Recommended)**
1. Open Windows Settings → Apps → Apps & Features
2. Search for "Universal Translator"
3. Click the entry and select "Uninstall"
4. Follow the uninstallation wizard

**Method 2: From Start Menu**
1. Right-click "Universal Translator" in Start Menu
2. Select "Uninstall"
3. Follow the uninstallation wizard

**Method 3: Run Uninstaller Directly**
1. Go to `C:\Program Files\Universal Translator\`
2. Double-click `UniversalTranslatorUninstaller.exe`
3. Follow the uninstallation wizard

The uninstaller will:
- ✅ Remove the application from Program Files
- ✅ Delete shortcuts and Start Menu entries
- ✅ Remove registry entries
- ✅ Optionally remove user settings and history
- ✅ Leave no traces (when complete removal is selected)
# Universal Translator

![Universal Translator](assets/icon.ico)

Universal Translator is a polished, desktop translation application that offers fast, reliable translations across 60+ languages with a modern, user-friendly interface. It supports both LTR and RTL languages, provides translation history, and ships with a one-click installer and uninstaller for Windows.

---

## 🚀 Highlights

- Translate between 60+ languages
- Beautiful, responsive PyQt6 UI with split-view layout
- Translation caching and history for instant repeat lookups
- Installer & Uninstaller with GUI wizards (Windows-ready)
- Cross-platform source code (Windows-focused packaging)

---

## ⭐ Why Use Universal Translator

- Fast and accurate translations using the Deep-Translator library
- Professional UI that stays responsive via background workers
- Persistent history and export capability for records and workflows
- Easy distribution: single-file installer for Windows

---

## 🔧 Quick Start (Users)

1. Download the installer: `dist/installer/UniversalTranslatorSetup.exe`
2. Double-click and follow the installation wizard
3. Launch from the Start Menu or Desktop shortcut

If you already have the source and want to run in development:

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## 🛠️ Quick Start (Developers / Building Installer)

Install dependencies and build the single-file installer:

```powershell
# Install Python deps
pip install -r requirements.txt

# Build everything (creates dist/installer/UniversalTranslatorSetup.exe)
python build_installer.py
```

Or use the convenience Windows batch script:

```powershell
build_installer.bat
```

Notes:
- `build_installer.py` packages the main app, uninstaller, and the setup executable using PyInstaller.
- On Windows the installer will request administrator rights when installing to `C:\Program Files`.

---

## 🔎 Features

- 60+ language translations
- RTL/LTR handling (Arabic, Hebrew, Urdu, etc.)
- Translation caching and history with export
- Split-view UI, live character counts, and copy actions
- Background translation workers for a responsive UI
- GUI installation and uninstallation (Windows)

---

## 📁 What Gets Installed (Windows)

```
C:\Program Files\Universal Translator\
├── UniversalTranslator.exe
├── UniversalTranslatorUninstaller.exe
├── uninstall.bat
└── installation_info.json

Desktop:
└── Universal Translator.lnk

Start Menu:
└── Universal Translator.lnk

Registry:
HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall\UniversalTranslator
```

---

## 🧭 Project Structure

```
.
├── main.py
├── build_installer.py
├── installer_main.py
├── uninstaller_main.py
├── requirements.txt
├── src/
│   ├── core/
│   │   └── translator.py
│   ├── ui/
│   │   └── main_window.py
   └── installer/
	   ├── installer_wizard.py
	   └── uninstaller_wizard.py
└── assets/
	└── icon.ico
```

---

## ✅ Contributing

Contributions, issues, and feature requests are welcome. Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Commit changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feat/my-feature`
5. Open a Pull Request

Please add tests and update documentation for any changes that modify functionality.

---

## 📄 License

This project is provided for educational and personal use. Add a proper license (e.g., MIT) in `LICENSE` if you plan to distribute publicly.

---

## 📬 Contact

For questions or support, open an issue in this repository.

Thank you for using Universal Translator — happy translating! 🌍
