### Testitapaus ID  : TCID0004

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että palvelussa näkyy arviointien etenemisen tila

### Testin tavoite

Varmistetaan, että palvelussa 1. ohjaaja näkee opinnäytetyön arvioijien suorittaman arvioinnin tilan, eli että onko kukin arvioija suorittanut arvioinnin.

### Linkit

  * Vaatimus: [REQ007](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
  * Käyttötapaus: [Use case 2](https://github.com/anttikuokkanen/TTOS0100/wiki/use-case-2)
  * Ominaisuus: [Ominaisuus 2](https://github.com/anttikuokkanen/TTOS0100/wiki/ominaisuus-2)   

### Alkutilanne (Pre-state): 

* Palvelu käytettävissä
* Opiskelija on ladannut opinnäytetyön järjestelmään
* Ohjaaja on kirjautunut järjestelmään

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta opinnäytetyö "valmis arvioitavaksi"-tilaan | |
| 2. Kun palvelu kysyy vahvistusta toiminnolle, vahvista | Kutsu arvioijille lähtee automaattisesti |
| 3. Varmistetaan arvioijilta, että he ovat vastaanottaneet kutsun | Kutsu arvioinnin tekoon on tullut perille |

### Testin lopputilanne (End-State)

* Kaikki arvioijat ovat saaneet sähköisen kutsun opinnäytetyön arvioinnin suorittamiseen

### Testin Pass/Fail kriteerit:

* PASS: Kutsut ovat menneet perille
* FAIL: Kutsut/kutsu eivät ole menneet perille
