# Tools for Finnish spelling dictionary maintenance
**Affinity Publisher** uses the **LibreOffice's hunspell** dictionaries for spell checking and hyphenation on Windows computers. Thus Finnish dictionaries can't be found from https://github.com/LibreOffice/dictionaries at the moment. Many LibreOffice users have started using **Voikko** as spell checker and **Joukahainen** dictionary which unfortunately are  not compatible with Affinity Publisher. Old versions of the hunspell dictionary can be found from various sources in the internet. Those dictionaries can be used if the character encoding is set correctly. Varying instructions can also be found, but some of them are not accurate enough, but mere people describe how they have been able to set up spelling on their own specific computers. The purpose of this repository is to offer tools to expand and maintain spelling dictionary. Another goal is to share instructions how to set spelling correctly on Windows 10 and Windows 11 computers. This repository contains 3 dictionaries and a program to maintain the spelling dictionary. To use the program download an installer from the Releases page. If you are interested in source code see the following table:

| File | Purpose|
|---|---|
`fi_FI.aff` | General rules for constructing words
`fi_FI.dic` | The spelling dictionary
`hyph_fi_Fi.dic` | The hyphenation dictionary
`maintainGui.py` | The main module for the application
`dialogs.py` | A module for various dialogs invoked by the main module
`dictionaryMaintain.py` | A module for maintaining integrity of the dictionary and adding words from **Joukahainen** dictionary
`settings.json` | A file for storing application's settings
`mainWindow.ui` | UI definitions for the main window
`settingsDialog.ui` | UI definitions for the settings window
`sizeDialog.ui` | UI definitions for a dilog to set over all size of UI elements
`sanitizeDictionary.ui` | UI definitions for a window used in maintaining integrity of the dictionary
`joukahainenDialog.ui` | UI definitions for reading words from Joukahainen dictionary





Source code can be found on the Code page or Releases page as a [zipped folder](https://github.com/MikaVainio/AffinityPublisherFISpelling/archive/refs/tags/v.1.0.3.zip). The UI has been created with **Qt Designer**. Themes has been created with `qt_material` library. Theme files are needed to store the default theme `default_theme.xml` and a custom theme `my_theme.xml` made by the user.

There is also `installer2.nsi` file for creating a **NSIS installer** for the application. For the installer you must build executables first by using **PyInstaller**. A spec file `maintainGui.spec` for PyInstaller can be downloaded from the Code page. Python dependencies can be found out using `requirements.txt` file.

For more information about tools used in this project see the following links:

* [PyQt5](https://pypi.org/project/PyQt5/)
* [QT Designer](https://doc.qt.io/qt-6/qtdesigner-manual.html)
* [Qt-material](https://pypi.org/project/qt-material/)
* [PyInstaller](https://pyinstaller.org/en/stable/)
* [NSIS](https://sourceforge.net/projects/nsis/)
