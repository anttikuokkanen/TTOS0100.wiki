### Testitapaus ID  : TCID0002

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että palvelu skaalautuu oikein erikokoisilla näytöillä käytettäessä

### Testin tavoite

Varmistetaan, että palvelua käytettäessä käyttöliittymä näkyy oikean kokoisena ja valikot ryhmittyvät oikein

### Linkit

  * Vaatimus: [REQ011:]( https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset) Käyttöliittymä skaalautuu oikein erikokoisille ruuduille   

### Alkutilanne (Pre-state): 

* Palvelu käytettävissä, ei tarvitse vielä olla julkisessa verkossa
* Käytettävissä eri laitteita (tietokone, puhelin, tabletti), jolla voidaan kokeilla palvelua
* Tunnukset olemassa jolla järjestelmään kirjaudutaan


### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet eri laitteilla

| Testiaskel |
| ---------- |
| 1. Kirjaudu järjestelmään |
| 2. Liiku eri sivujen välillä |


### Huomioitava testin aikana

 *  Tietokoneella tulee kokeilla vähintään kahta eri näytön resoluutiota


### Testin lopputilanne (End-State)

* Sivut näkyvät oikein kaikilla laitteilla

### Testin Pass/Fail kriteerit:

* PASS: Uuden sivun lataamiseen meni aikaa < 1 sekuntia
* FAIL: Uuden sivun lataamiseen meni aikaa  >= 1 sekuntia
