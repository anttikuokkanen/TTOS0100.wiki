### Testitapaus ID  : TCID0001

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että palvelussa uusi sivu latautuu alle 1 sekunnissa

### Testin tavoite

Varmistetaan, että palvelua käytettäessä uusi sivu latautuu "kirjaudu sisään/seuraava/next" tms. painiketta klikattaessa alle 1 sekunnissa. Tätä testataan simuloimalla maksimissaan 200 yhtäaikaista käyttäjää

### Linkit

  * Vaatimus: [REQ016]( https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#suorituskyky) Sivu latautuu alle 1 sekunnissa   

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


esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kosteuden hälytysraja 50%:iin | Hälytysraja muuttuu näytöllä |
| 2. Nosta kosteus yli 50%:in | Järjestelmä lähettää hälytyksen käyttäjälle |
| 3. Laske kosteus alle 50%:in | Järjesteläm lähettää hälytyksen peruutuksen |


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty
