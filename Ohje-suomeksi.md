# Työkalun asentaminen
Työkalu asennetaan käyttämällä asennusohjelmaa (https://github.com/MikaVainio/AffinityPublisherFISpelling/releases/tag/v.1.0.3).

> :warning: Työkalu on tehty Python-ohjelmointikielellä ja muutettu sovellukseksi **PyInstaller**-ohjelman avulla. Sovellus sisältää joukon Python-kirjastoja ja osa virustorjuntasovelluksista saattaa väittää ohjelman sisältävän haittaohjelman (troijalaisen). Sovelluksen tekijä on tarkistanut asennuspaketin F-Secure SAFE -ohjelman avulla, eikä haitallista ohjelmakoodia ole havaittu. 

Asennuksen voi voi suorittaa tavallisen käyttäjänä, mikäli asennushakemistona käytetään oletushakemistoa. Asennuksen voi tarvittaessa suorittaa järjestelmänvalvojana, jolloin sovellus voidaan sijoittaa myös järjestelmän suojaamiin hakemistoihin, kuten esim. `Program Files`-kansioon.

Asennusohjelmassa voi valita joko suomen tai englannin asennuskieleksi ensimmäisen asennuksen aikana. Tämän jälkeen asennusohjelman kieli luetaan Windows:n rekisteristä kunnes ohjelma poistetaan kokonaisuudessaan. 

## Lisenssiehdot

Ohjelma on toteutettu työkaluilla, jotka edellyttävät GNU GPL -lisensointia. Tämä tarkoittaa sitä, että sovellusta saa vapaasti muokata ja jakaa tämän lisenssin puitteissa. Asennuksen jatkaminen edellyttää lisenssin ehtojen hyväksymistä.

![image](https://user-images.githubusercontent.com/24242044/220041193-197464d8-305e-47d5-9ab2-6ad97f1d05aa.png)

## Asennettavien komponenttien valinta

Asennusohjelma mahdollistaa myös sanakirjojen asentamisen asennushakemiston `Dictionaries`-alihakemistoon, mistä ne voidaan joko siirtää tai kopioida Affinity Publisherin sanakirjakansioon (ks. [readme-tiedosto](https://github.com/MikaVainio/AffinityPublisherFISpelling/tree/v.1.0.3#installing-files))

![image](https://user-images.githubusercontent.com/24242044/219865749-93968715-0dee-44f8-8a52-8e134e6c41f7.png)


**Dictionary Maintainer** on varsinainen sanakirjan päivitysohjelma. **Dictionaries**-valinta asentaa sanakirjat

Oletuksena työkalu ja sanakirjat asennetaan käyttäjän `AppData\Local\Hunspell Dictionary Maintainer`-hakemistoon:

![image](https://user-images.githubusercontent.com/24242044/219865776-d724abeb-8965-434a-82de-f204127823a4.png)

## Käynnitysvalikon toiminnot
Oletuksena sovellukselle luodaan käynnistysvalikkoon **Hunspell Dictionary Maintainer**-kansio, johon tulee ohjelman käynnistys- ja poistolinkit:

![image](https://user-images.githubusercontent.com/24242044/219865811-78ccbec2-550c-4836-8f77-4322fe67c72c.png)

![image](https://user-images.githubusercontent.com/24242044/219866104-633a3f52-4920-452e-9c05-046f57ffdd11.png)

## Muutokset rekisteriin

Sovelluksen asentaminen luo rekisteriin `HKEY_CURRENT_USER\SOFTWARE`-haaraan oman hakemiston ja siihen merkinnät asennuksesta. Jos asennusohjelma käynnistetään uudelleen, se valitsee asennuskielen rekisterissä olevan vanhan asennuskielen mukaisesti.

![image](https://user-images.githubusercontent.com/24242044/219868829-5e758b0f-8b29-4a37-aaef-89f446df31ec.png)

## Asennuksen poistaminen
Asennus poisetetaan käynnistysvalikosta käsin valitsemalla `Uninstall`. Toiminito poistaa asennushakemiston, sanakirjahakemiston, käynnistysvalikon ohjelmaryhmän sekä rekisterimerkinnät. Jos asennusohjelma ei pysty poistamaan jotakin tiedostoa, koska se on käytössä, se poistetaa seuraavan koneen käynnistyksen yhteydessä.

# Työkalun käyttäminen
Sanastotyökalun ikkunan voi sijoittaa esim. Affinity Publisherin oikealle puolelle ja asettaa sen tarvittaessa pysymään kaikkien ikkunoiden päällä (mikäli näytönohjain tukee tätä ominaisuutta). Työkaluun kirjoitetaan sanat, joita sanakirjasta ei löydy. Massatyökaluilla voidaan tuoda kymmeniä tuhansia sanoja kerralla.

![image](https://user-images.githubusercontent.com/24242044/211202968-a4d84526-8972-495a-8c2b-b412ff80a4de.png)

## Sanojen lisääminen kirjoitettaessa
Sovelluksen käyttäminen on varsin suoraviivaista: sanastoon lisättävät sanat kirjoitetaan Lisättävä sana -kenttään (1) ja ne siirtyvät sanaluetteloon (2) `enter`-näppäimen painalluksella. Sanan voi poistaa painamalla `x`-symbolia kentän oikeassa reunassa. Listaan lisättyjä sanoja voi valita klikkaamalla niitä hiirellä. Kaksoisklikkaaminen poistaa sanan listalta ja siirtää sen muokattavaksi tai poistettavaksi Lisää sana -kenttään. Painikkeet (3) mahdollistavat joko listan kaikkien sanojen tallentamisen sanakirjaan tai valittujen sanojen tallentamisen sanakirjaan. Tallennuksen jälkeen sanat poistetaan listasta. Sanoja voi myös vetää hiirellä Lisättävä sana -kenttään. Valitettavasti Windows-pohjainen Affinity Publisher ei tue sovelluksen ulkopuolella tapahtuvaa vedä ja pudota -toimintoa. Vetäminen onnistuu mm. selaimista käsin. Affinity Publisheria käytettäessä pikanäppäinkomentojen `ctrl`+`c` ja `ctrl`+`v` avulla sanojen siirtäminen onnistuu riittävän joutuisasti.

![image](https://user-images.githubusercontent.com/24242044/211197818-ea423093-91b4-47be-a0f5-a1c8351d17f5.png)

> :warning: Affinity Publisher lukee oikolukusanakirjan ainoastaan käynnistyessään. Sanakirjaan lisätyt sanat eivät päivity muokattavaan dokumenttiin ennen Publisherin uudelleenkäynnistystä. Publisherin omaan käyttäjän sanakirjaan lisätyt sanat sen sijaan ovat heti käytettävissä.

## Asetukset
Asetukset-valikon avulla määritellään sanakirjatiedoston ominaisuudet sekä muutetaan sovelluksen ulkonäköä.

### Sanakirja

Ensimmäisellä käyttökerralla on määriteltävä työkalun asetukset. Avaa Asetukset-valikko (1) ja valitse Sanakirjatiedosto... -valinta (2).

![image](https://user-images.githubusercontent.com/24242044/211197977-6f1f2a6c-9a6d-4a54-a14a-ca4418049c76.png)

Valitse avautuvasta dialogi-ikkunasta sanakirjatiedoston merkistökoodaus (1). Jos käytät GitHub-repositorion sanakirjaa, oletusarvo (iso-8859-1) on oikea valinta. Paina selaa painiketta (2) ja valitse sanakirja. Oletusasetus toimii niissä tietokoneissa, joissa ohjelmistot on asennettu C-levylle. Valitun tiedoston polku näkyy Sanakirjatiedosto-kentässä (3). Jos asetuksia on muutettu, paina tallennuspainiketta (4).

![image](https://user-images.githubusercontent.com/24242044/211198282-cf93f89e-aa66-4ebc-8d58-aac9bcac43fc.png)

### Ulkoasu

Asetukset-valikosta voi valita haluamansa teeman avaamalla Teema-valikon (1) Vaihtoehtoina on Tumma-, Vaalea- tai Oletus-teema, jonka värit vastaavat Affinity Publisherin tummaa teemaa. Alavalikosta (2) löytyy Muokkaa-työkalu, jonka avulla voi määrittää itse käyttöliittymän  värisävyt. Tekstien ja käyttöliittymäelementtien kokoa voi muuttaa Koko-dialogin avulla (3).

![image](https://user-images.githubusercontent.com/24242044/211199903-7d16f242-e0d0-47d8-b690-2dcd72f96b92.png)

Sovelluksen vakkioteemat ovat Oletus, Tumma ja Vaalea. Viimeeksi valittu teema tallennetaan automaattisesti sovelluksen asetuksiin.

![Vakioteemat](https://user-images.githubusercontent.com/24242044/220050463-bd92d7af-285f-4c95-b499-a9b1fe1fbea6.png)


Värien muokkaus tapahtuu painamalla Change Theme -ikkunan painikkeita, jotka avaavat värinvalintadialogin. Valitse muokattava väri painikkeiden avulla.

![image](https://user-images.githubusercontent.com/24242044/211200346-18392411-fda2-47a6-b428-9044e7c198c8.png)

Painike avaa varsinaisen värinmuokkausdialogin, jota käyttämällä saadaan valittua uusi värisävy. Värin voi valita väripaleteista, värivalitsimen avulla tai kopioimalla kuvaruudulta haluttu väri Pick Screen Color -painikkeella. Valitun värin voi tallentaa mukautetuksi väriksi Add to Custom Colors -painikkeella. Värin voi myös määritellä HSL- tai RGB-asetuksien avulla. 

![image](https://user-images.githubusercontent.com/24242044/220055204-46e22fae-c5c5-4303-b273-b40f0ee2cc63.png)

Elementtien kokoa muutetaan suuremmaksi positiivisilla arvoilla ja pienennetään negatiivissa arvoilla yleensä 0 tai 1 ovat sopivia arvoja. Tallenna-painike tallentaa valinnan työkalun asetuksiin.

![image](https://user-images.githubusercontent.com/24242044/211200879-8a994d17-820f-4af7-9011-05cb0f73e21b.png)

## Massatyökalut
Sovelluksen avulla voi poistaa sanojen kaksoiskappaleet sanakirjasta, aakkostaa sanakirjan, päivittää sanalaskurin vastaamaan todellista sanamäärää (1) sekä tuoda uusia sanoja **Joukahainen**-sanakirjasta (2).

![image](https://user-images.githubusercontent.com/24242044/211200948-00a5c4d8-813a-44af-901a-ac71fdd99172.png)

### Sanakirjan huolto

Sanakirjan huoltotoiminto näyttää seuraavan ikkunan. Se sisältää sanalaskurin arvon, sanojen määrän sanakirjassa sekä sanojen määrän kaksoisarvojen poistamisen jälkeen. Jos laskurien arvot ovat samoja, sanakirja ei tarvitse huoltoa. Sanojen lisääminen työkalun käyttöliittymästä  käynnistää toiminnon automaattisesti. Huolto on syytä tehdä silloin, kun sanakirjaa on muokattu jollakin toisella työkalulla.

![image](https://user-images.githubusercontent.com/24242044/211201136-fc131043-0eee-4f08-baf1-56377c06ae15.png)

### Sanojen tuonti Joukahaisesta

Jos halutaan lisätä sanoja Joukahaisen sanakirjasta, se ladataan tietokoneelle ja määritellään sovellukseen kansio, josta xml-pohjainen sanakirja löytyy (kuvassa latauskansio) ja käynnistetään sanojen tuonti. Sovellus päivittää sanakirjan ja poistaa kaksoiskappaleet.

![image](https://user-images.githubusercontent.com/24242044/211201033-0b315236-6ff4-4c7c-8500-17b3566b0bfe.png)

Sanaston voi ladata osoitteesta https://joukahainen.puimula.org/.

## Ohjeet
Työkalun kentissä ja painikkeissa on työkaluvihjeet, jotka tulevat näkyviin, kun hiiri pysäytetään hetkeksi käyttöliittymäelementin päälle. 

![image](https://user-images.githubusercontent.com/24242044/218334341-8b83df29-f152-472a-bda4-747cb7224eca.png)

Dialogi-ikkunoiden oikeassa yläreunassa olevalla painikkeella pääsee ohjeidenlukutilaan. Kursori muuttuu kysymysmerkiksi, mikäli kenttään tai painikkeeseen on laadittu tarkempi ohje. Kysmysmerkkikursorilla klikkaamalla saa näkyviin tarkemman kuvauksen. 

![image](https://user-images.githubusercontent.com/24242044/218333714-b23b812b-9769-4f5f-8d78-a27a149cdbdb.png)

Sovelluksen ohjeen (tämän Wiki-sivun) voi avata selaimeen Ohje-valikosta:

![image](https://user-images.githubusercontent.com/24242044/218332991-7942e9a6-7c4b-4140-bc56-d1baed65c450.png)








