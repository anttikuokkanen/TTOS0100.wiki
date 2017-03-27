### Testitapaus ID  : TCID0001

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että palvelussa uusi sivu latautuu alle 1 sekunnissa

### Testin tavoite

Varmistetaan, että palvelua käytettäessä uusi sivu latautuu "kirjaudu sisään/seuraava/next" tms. painiketta klikattaessa alle 1 sekunnissa. Tätä testataan simuloimalla maksimissaan 200 yhtäaikaista käyttäjää

### Linkit

  * Vaatimus: [REQ016:]( https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#suorituskyky) Sivu latautuu alle 1 sekunnissa   

### Alkutilanne (Pre-state): 

* Palvelu käytettävissä, ei tarvitse vielä olla julkisessa verkossa
* Kuormituksen seuraaminen mahdollista
* Tunnukset olemassa jolla järjestelmään kirjaudutaan
* Aajanmittaus mahdollista

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Kirjaudu järjestelmään | Alle sekunnin latausaika |
| 3. Kokeile liikkua eri sivujen välillä | Alle sekunnin latausaika |

### Huomioitava testin aikana

 *  Kirjautumisen aikana näyttö ei välky
 *  Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

* Sivujen latausajat ovat alle 1 sekunnin

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Uuden sivun lataamiseen meni aikaa < 1 sekuntia

FAIL Uuden sivun lataamiseen meni aikaa  >= 1 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty
