### Testitapaus ID  : TCID0005

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että opiskelija pystyy lataamaan työnsä järjestelmään

### Testin tavoite

Varmistetaan, että palvelussa 1. ohjaaja näkee opinnäytetyön arvioijien suorittaman arvioinnin tilan, eli että onko kukin arvioija suorittanut arvioinnin.

### Linkit

  * Vaatimus: [REQ007](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
  * Käyttötapaus: [Use case 2](https://github.com/anttikuokkanen/TTOS0100/wiki/use-case-2)
  * Ominaisuus: [Ominaisuus 2](https://github.com/anttikuokkanen/TTOS0100/wiki/ominaisuus-2)   

### Alkutilanne (Pre-state): 

* Palvelu käytettävissä
* Ohjaaja on merkinnyt opinnäytetyön valmiiksi arviointiin


### Testiaskeleet (Test Steps)

Kaikkien arvioijien tulee tehdä askeleet 1-4. Vain 1. ohjaaja tekee askeleet 5 ja 6.

| Testiaskel |
| ---------- |
| 1. Kirjaudu järjestelmään |
| 2. Avaa kyseisen opinnäytetyön arviointilomake |
| 3. Täytä arviointi |
| 4. Lähetä arviointi |
| 5. Ohjaaja kirjautuu tililleen |
| 6. Ohjaaja varmistaa arviointien tilan päivittymisen |

### Testin lopputilanne (End-State)

* Arviointien tila päivittyy ohjaajan järjestelmässä sitä mukaa, kun arvioijat suorittavat arvioinnin

### Testin Pass/Fail kriteerit:

* PASS: Kaikkien arviointien tila päivittyy oikein
* FAIL: Arviointien tila ei päivity oikein
