### Use case 1: Opinnäytetyön esitarkastus 1. ohjaajan toimesta

[Takaisin](https://github.com/anttikuokkanen/TTOS0100/wiki/vaatimusmaarittely)

Käyttötapauksen tarkoitus on kuvata tilannetta, jossa oppilas on saanut opinnäytetyönsä sellaiseen kuntoon, että sen voi lähettää esiarviointiin 1. ohjaavalle opettajalle. Oppilas jättää X-versiossa olevan työnsä arvointialustalle, jonka jälkeen ohjaaja kuittaa saaneensa version. Ohjaaja lukee työn, ja mikäli kokee sen olevan valmis, lähettää sen eteenpäin useamman käyttäjän arviointia varten. Mikäli työ ei ole riittävän valmis, ohjaaja jättää tästä opiskelijalle ilmoituksen korjauskehotusten kera.


![](http://i.imgur.com/sVdHeNN.png)

### Laatija	Antti Kuokkanen

  * Päiväys 9.3.2017 / Versio 0.1

	
### Käyttäjäroolit

  * rooli 1: Oppilas - Luku- ja kirjoitusoikeudet
  * rooli 2: 1. Ohjaaja	- Luku- ja kirjoitusoikeudet

### Esitiedot/ehdot

	
* Oppilaan täytyy olla kirjautuneena arviointijärjestelmään, jotta työn lähetys onnistuu. Ohjaajan täytyy olla kirjaututuneen järjestelmään, jotta hän voi kuitata työn vastaanotetuksi ja tutustua työhön


### Käyttötapauksen kuvaus

  * 1:	Opiskelija lähettää opinnäytetyönsä arviointijärjestelmään
  * 2:	1. Ohjaaja saa tiedon lähetyksesta, ja kuittaa vastaanottaneensa sen
  * 3:	Luettuaan työn ohjaaja joko:
        <br /> A) Lähettää sen eteenpäin kattavaan, kaikkien osapuolien tekemään arviointiin
        <br /> B) Palauttaa työn opiskelijalle korjausehotustensa kera

### Poikkeukset
 
Tiedonsiirtovirhe: Opiskelija on siirtämässä tekemäänsä opinnäytetyötä arviointijärjestelmään, mutta tapahtuma katkeaa tiedonsiirtovirheeseen. Järjestelmä pyytää opiskelijaa tekemään siirron uudelleen.

	
### Lopputulos	

Lopputuloksena opinnäytetyöprosessi edistyy. Joko opiskelijalle annettujen korjauskehotusten muodossa, tai sitten työ siirtyy eteenpäin kattavaan arviointiin.

### Käyttötiheys

Esitarkastus suoritetaan niin monta kertaa uudistetuilla työn versioilla, kunnes 1. ohjaaja siirtää työn eteenpäin