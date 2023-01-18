# Tools for Finnish spelling dictionary maintenance
**Affinity Publisher** uses the **LibreOffice's hunspell** dictionaries for spell checking and hyphenation on Windows computers. Thus Finnish dictionaries can't be found from https://github.com/LibreOffice/dictionaries at the moment. Many LibreOffice users have started using **Voikko** as spell checker and **Joukahainen** dictionary which unfortunately are  not compatible with Affinity Publisher. Old versions of the hunspell dictionary can be found from various sources in the internet. Those dictionaries can be used if the character encoding is set correctly. Varying instructions can also be found, but some of them are not accurate enough, but mere people describe how they have been able to set up spelling on their own specific computers. The purpose of this repository is to offer tools to expand and maintain spelling dictionary. Another goal is to share instructions how to set spelling correctly on Windows 10 and Windows 11 computers. This repository contains 3 dictionaries and several programs. See the following table:

| File | Purpose|
|---|---|
`fi_FI.aff` | General rules for constructing words
`fi_FI.dic` | The spelling dictionary
`hyph_fi_Fi.dic` | The hyphenation dictionary
`dictionaryMainainer.exe` | GUI tool for maintaining the spelling dictionary

Source code can be found in the `source` folder. The UI has been created with Qt Designer.