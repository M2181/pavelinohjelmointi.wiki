# Controllerit

Kontrollereita ja niiden funktioita kutsutaan edellisessä diassa esitetyn **Web.php** tiedoston avulla. Työssä toteutettiin kolme omaa controlleria 
* **KoriController**
Käsittelee ostoskoria
* **ProductController**
Käsittelee tuotteet
* **TiedotsController**
Käsittelee käyttäjien tietoja

# KoriController

Controlleri sisältää kaksi funktiota **show()** ja **add($tuote_id)**
## show()
![](https://i.imgur.com/NtkxQwK.jpg)

**show()** pyrkii näyttämään tuotteet, jotka käyttäjä on lisännyt ostoskoriin. Funktiossa asetetaan muuttujalle $id kirjautuneen käyttäjän id. Tämän jälkeen $kori muuttujalle haetaan tiedot tuotteista 'ostoskori' ja 'products' taulusta. Taulujen tuotteita ja käyttäjän ID:tä verrataan niin, että saadaan käyttäjälle kuuluvat tuotteet näkyviin.

## add($tuote_id)

funktiolle päästään kun lisätään tuote ostoskoriin kauppa osiosta. Jälleen $id muuttujalle asetetaan kirjautuneen käyttäjän id. $kori ja $hinta muuttujille asetetaan tuote ja tuotteen hinta. Näitä muuttujia hyödynnetään Laravelin **UpdateOrInsert** funktiossa rivillä 52 joka lisää tuotteen jos sitä ei ole olemassa, mutta päivittää sen määrää ja hintaa ostoskoriin jos se onkin olemassa
Funktio palaa show() funktiolle tämän jälkeen, jotta saadaan ostoskori näkyviin.