# Vaatimusmäärittely


## Sisällysluettelo
* [Asiakastarina]()
* [Sidosryhmät](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4t)
* [Profiilikuvaukset](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#profiilikuvaukset-profile-descriptions)
* [Asiakaspolku](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Työn tarkoituksena on tuottaa sapluuna opinnäytetöiden arviointijärjestelmän toteutukseen. 


### Palvelukuvaus

Palvelun on määrä digitalisoida ja yhdenmukaistaa nykyinen opinnäytetöiden arviointijärjestelmä. Arviointi tapahtuu täyttämällä JAMKin sähköisessä muodossa oleva arviointilomake.

### Vaatimusmäärittelytyön tilaaja

Työn tilaaja on kyberturvallisuuslinjan koulutusvastaava Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Vaatimusmäärittelyn toimittaa kyberturvallisuuden opiskelija Antti Kuokkanen

## Asiakastarina

Auvo on hyvässä vauhdissa kohti tavoitettaan valmistua suunniteltua nopeammassa aikataulussa. Hän löysi opinnäytetyöaiheen kesätyöpaikan kautta, ja koulutusvastaavan hyväksyttyä aihe-ehdotuksen Auvo on työstänyt oppariaan kuumeisesti. Ohjaava opettaja on antanut kehitysehdotuksia työstämistä varten, ja monen korjatun version jälkeen ohjaaja näyttää vihreää valoa jatkolle. Auvo on tuottamassa työtään otolliseen aikaan, sillä Jyväskylän ammattikorkeakoulun ICT-alalla ollaan kokeilemassa sähköista opinnäytetyön arviointia.

Tässä vaiheessa kaikki arvioijat, eli työn tehnyt oppilas, vertaisarvioija, työn tilaaja, 1. ohjaaja ja 2. ohjaaja saavat automaattisesti kutsun sähköisen arviointilomakkeen täyttöön. Näiden osapuolien suorittama arvionti tuottaa tarvittavan materiaalin arvointipalaveria varten. Auvo on luonnollisesti tehnyt työnsä hienosti, ja pohdintojen jälkeen sieltähän pamahti arvosanaksi solidi 4! Koskaan ennen opinnäytetyön arviointia ei ole koettu yhtä mutkattomaksi prosessiksi, ja järjestelmän käyttöönottoa laajemminkin aletaan pohtia.


## Sidosryhmät

[Tästä sidosryhmiin](https://github.com/anttikuokkanen/TTOS0100/wiki/sidosryhm%C3%A4t)


## Profiilikuvaukset (Profile descriptions)

[Tästä profiilikuvauksiin](https://github.com/anttikuokkanen/TTOS0100/wiki/profiilikuvaukset)



## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/Qtn5mjc.png)


## Yleiset käyttötapaukset (General Use Cases)


![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/UseCase%20-%20Imgur.png)

| Käyttötapaus | Linkki | Muuta |
|:-:|:-:|:-:|
| Käyttötapaus LOREM IPSUM1 | [Use Case 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM2 | [Use Case 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |
| Käyttötapaus LOREM IPSUM3 | [Use Case 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-kayttotapauskuvaus.md) | - |

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Opinnäytetyöprosessin etenemistä on mahdollista seurata tuotteen avulla | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Tuote on selkeä ja helppokäyttöinen | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vain oikeutetut käyttäjät pystyvät käyttämään tuotetta | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Tuotteella on tuki eri käyttöalustoille | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Tuotteen käyttö ei ole rajoitettu käyttöpaikkaan | Mikä osa-alue | Kuka vastaa |
| GENREQ006 | Opinnäytetyön arviointi digitalisoituu täysin | Mikä osa-alue | Kuka vastaa | 



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Opinnäytetyöaihe-ehdotuksen hyväksyntä sähköisesti | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Opinnäytetyön arviointikutsu lähetetään automaattisesti | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Käyttöliittymä skaalautuu oikein erikokoisille ruuduille | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Kirjautunut ohjaaja näkee ohjattavan oppilaansa työn tilan | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Kirjautunut oppilas näkee oman työnsä tilan | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Sivu latautuu alle 500ms | Suorituskyky | Kuka vastaa | 
| REQ00x | Sivustolla voi olla samanaikaisesti satoja käyttäjiä | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Säännölliset varmuuskopiot | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | HTTPS käytössä | Tietoturva | Kuka vastaa | 
| REQ00x | Sivustolle kirjautuminen | Tietoturva | Kuka vastaa | 
| REQ00x | Vahva suojaus palvelunestohyökkäyksiä vastaan | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi




## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


