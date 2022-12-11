# Työkaluja suomenkielisen oikolukusanaston ylläpitoon
Affinity Publisher käyttää **LibreOffice**-tekstinkäsittelyohjelman **hunspell**-sanakirjoja Windows-pohjaisissa tietokoneissa. https://github.com/LibreOffice/dictionaries -repositoriossa ei kuitenkaan tällä hetkellä ole suomalaista sanastoa. Monet LibreOfficen käyttäjät ovat siirtyneet käyttämään **Voikon** oikeinkirjoituksen tarkistusta ja **Joukahainen**-sanakirjaa, jotka eivät ole yhteensopivia Affinity Publisher:n kanssa. Vanhoja hunspell-sanastoja löytyy internetistä. Niitä voi käyttää kirjoitusasun tarkistamiseen ja tavuttamiseen, mikäli merkkilajimääritykset on tehty oikein. Sanastojen käytöstä ja asentamisesta on olemassa ohjeita, mutta osa niistä on melko ylimalkaisia kertomuksia siitä, kuinka asennus on saatu toimimaan tietyssä laitteessa. Tämän repositorion tarkoituksena on tarjota työkaluja sanaston laajentamiseen ja ylläpitoon. Samalla annetaan ohjeet sanakirjojen asentamiseen Windows 10 ja Windows 11 käyttöjärjestelmillä varustettuihin tietokoneisiin. Tässä repositoriossa on 3 sanastotiedostoa sekä useita ohjelmia, jotka ilmenevät seuraavasta taulukosta:

| Tiedosto | Käyttötarkoitus |
|---|---|
`fi_FI.aff` | Sanojen muodostumisen yleiset säännöt
`fi_FI.dic` | Oikeinkirjoitussanasto
hyph_fi_Fi.dic | Tavustussäännöt
`consoleMaintain.py` | Luokkia sanaston ylläpitoon Python-konsolista käsin
`dictionaryMainainer.exe` | Graafisella käyttöliittymällä varustettu ylläpitotyökalu

`source`-hakemistosta löytyvät directortyMaintainer.exe-sovelluksen lähdekoodit. Sovelluksen käyttöliittymä on toteutettu Qt:n työkaluilla.