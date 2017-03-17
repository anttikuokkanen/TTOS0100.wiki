# Vaatimusmäärittely


## Sisällysluettelo
* [Asiakastarina](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#sidosryhm%C3%A4t)
* [Profiilikuvaukset](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#profiilikuvaukset)
* [Asiakaspolku](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#asiakaspolku)
* [Tarttumapintakuvaus](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#tarttumapintakuvaus)
* [Yleiset käyttötapaukset](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset)
* [Toiminnalliset vaatimukset](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
* [Ei-toiminnalliset vaatimukset](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset)
* [MockUp](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Lähteet]()

<br />

## Johdatus

Työn tarkoituksena on tuottaa sapluuna opinnäytetöiden arviointijärjestelmän toteutukseen. 


### Palvelukuvaus

Palvelun on määrä digitalisoida ja yhdenmukaistaa nykyinen opinnäytetöiden arviointijärjestelmä. Arviointi tapahtuu täyttämällä JAMKin sähköisessä muodossa oleva arviointilomake.


### Vaatimusmäärittelytyön tilaaja

Työn tilaaja on kyberturvallisuuslinjan koulutusvastaava Karo Saharinen


### Vaatimusmäärittelyn toimittaja

Vaatimusmäärittelyn toimittaa kyberturvallisuuden opiskelija Antti Kuokkanen

<br />

## Asiakastarina

Auvo on hyvässä vauhdissa kohti tavoitettaan valmistua suunniteltua nopeammassa aikataulussa. Hän löysi opinnäytetyöaiheen kesätyöpaikan kautta, ja koulutusvastaavan hyväksyttyä aihe-ehdotuksen Auvo on työstänyt oppariaan kuumeisesti. Ohjaava opettaja on antanut kehitysehdotuksia työstämistä varten, ja monen korjatun version jälkeen ohjaaja näyttää vihreää valoa jatkolle. Auvo on tuottamassa työtään otolliseen aikaan, sillä Jyväskylän ammattikorkeakoulun ICT-alalla ollaan kokeilemassa sähköista opinnäytetyön arviointia.

Tässä vaiheessa kaikki arvioijat, eli työn tehnyt oppilas, vertaisarvioija, työn tilaaja, 1. ohjaaja ja 2. ohjaaja saavat automaattisesti kutsun sähköisen arviointilomakkeen täyttöön. Näiden osapuolien suorittama arvionti tuottaa tarvittavan materiaalin arvointipalaveria varten. Auvo on luonnollisesti tehnyt työnsä hienosti, ja pohdintojen jälkeen sieltähän pamahti arvosanaksi solidi 4! Koskaan ennen opinnäytetyön arviointia ei ole koettu yhtä mutkattomaksi prosessiksi, ja järjestelmän käyttöönottoa laajemminkin aletaan pohtia.

<br />

## Sidosryhmät

[Tästä sidosryhmiin](https://github.com/anttikuokkanen/TTOS0100/wiki/sidosryhm%C3%A4t)


## Profiilikuvaukset

[Tästä profiilikuvauksiin](https://github.com/anttikuokkanen/TTOS0100/wiki/profiilikuvaukset)


<br />

## Asiakaspolku

![](https://i.imgur.com/Qtn5mjc.png)

<br />

## Tarttumapintakuvaus

![](http://i.imgur.com/76OObcp.png)

## Yleiset käyttötapaukset

[Use case 1: Opinnäytetyön esitarkastus 1. ohjaajan toimesta](https://github.com/anttikuokkanen/TTOS0100/wiki/use-case-1)

![](http://i.imgur.com/sVdHeNN.png)

[Use case 2: Arviointien etenemisen seuraaminen 1. ohjaajan toimesta](https://github.com/anttikuokkanen/TTOS0100/wiki/use-case-2)

![](http://i.imgur.com/IItz8Ue.png)


<br />

## Palveluun liittyvät toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Opinnäytetyöaihe-ehdotus voidaan hyväksyä sähköisesti |
| REQ002 | Opinnäytetyön arviointikutsu lähetetään automaattisesti |
| REQ003 | Vain kirjautuneet käyttäjät pystyvät käyttämään tuotetta |
| REQ004 | Työn ohjaajia on mahdollista vaihtaa palvelussa |
| REQ005 | Palvelun pitää ilmoittaa, mikäli odottaa käyttäjältä toimenpiteitä |
| REQ006 | Työtä täytyy pystyä lukemaan suoraan arviointijärjestelmässä |
| REQ007 | Kirjautunut ohjaaja näkee ohjattavan oppilaansa työn tilan |
| REQ008 | Kirjautunut oppilas näkee oman työnsä tilan |
| REQ009 | Palvelun kieltä on mahdollista vaihtaa |
| REQ010 | Työ on mahdollista poistaa palvelusta |

<br />

## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Käyttöliittymä skaalautuu oikein erikokoisille ruuduille |
| REQ002 | Palvelulla on tuki eri käyttöalustoille |
| REQ003 | Palvelun käyttö ei ole rajattu JAMK:in verkkoon |
| REQ004 | Palvelun täytyy olla käytettävissä vähintään 99% ajasta |
| REQ005 | Palvelun tulee olla selkeä ja helppokäyttöinen |

<br />



### Suorituskyky

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Sivu latautuu alle 500ms |
| REQ00x | Sivustolla voi olla samanaikaisesti satoja käyttäjiä |

<br />

### Luotettavuus


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Vähintään päivittäiset varmuuskopiot |

<br />

### Tietoturva


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | HTTPS käytössä |
| REQ00x | Kirjautuminen, esim. JAMK:in tunnuksilla |
| REQ00x | Vahva suojaus palvelunestohyökkäyksiä vastaan |



<br />

## Palvelu MockUp-prototyyppi



<br />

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


<br />

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |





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


