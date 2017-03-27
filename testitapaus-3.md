### Testitapaus ID  : TCID0003

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

  * Testitapauksen suunnittelija: Antti Kuokkanen
  * Luontipvm : 27.03.2017

### Testin kuvaus

Tarkistetaan, että palvelu lähettää automaattisen kutsun opinnäytetyön arvioijille

### Testin tavoite

Varmistetaan, että palvelu lähettää automaattisen kutsun opinnäytetyön arvioijille sen jälkeen, kun 1. ohjaaja on merkinnyt opinnäytetyön valmiiksi arviointiin

### Linkit

  * Vaatimus: [REQ016]( https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely#suorituskyky)
  * Käyttötapaus: [Use case 2](https://github.com/anttikuokkanen/TTOS0100/wiki/use-case-2)
  * Ominaisuus: [Ominaisuus 3](https://github.com/anttikuokkanen/TTOS0100/wiki/ominaisuus-3)   

### Alkutilanne (Pre-state): 

* Palvelu käytettävissä
* Opiskelija on ladannut opinnäytetyön järjestelmään
* Ohjaaja on kirjautunut järjestelmään

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta opinnäytetyö "valmis arvioitavaksi"-tilaan | |
| 2. Kun palvelu kysyy vahvistusta toiminnolle, vahvista | Kutsu arvioijille lähetetään |
| 3. Varmistetaan arvioijilta, että he ovat vastaanottaneet kutsun | Kutsu arvioinnin tekoon on tullut perille |

### Huomioitava testin aikana

 *  Kirjautumisen aikana näyttö ei välky
 *  Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

* Sivujen latausajat ovat alle 1 sekunnin

### Testin Pass/Fail kriteerit:

* PASS: Uuden sivun lataamiseen meni aikaa < 1 sekuntia
* FAIL: Uuden sivun lataamiseen meni aikaa  >= 1 sekuntia
