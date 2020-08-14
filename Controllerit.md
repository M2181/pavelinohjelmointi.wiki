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
![](https://i.imgur.com/vt66Z0P.jpg)

funktiolle päästään kun lisätään tuote ostoskoriin kauppa osiosta. Jälleen $id muuttujalle asetetaan kirjautuneen käyttäjän id. $kori ja $hinta muuttujille asetetaan tuote ja tuotteen hinta. Näitä muuttujia hyödynnetään Laravelin **UpdateOrInsert** funktiossa rivillä 52 joka lisää tuotteen jos sitä ei ole olemassa, mutta päivittää sen määrää ja hintaa ostoskoriin jos se onkin olemassa
Funktio palaa show() funktiolle tämän jälkeen, jotta saadaan ostoskori näkyviin.

# ProductController
![](https://i.imgur.com/9ZI2Tfy.jpg)

index() ja editlist() funktiossa valitaan kaikki products taulun tiedot ja palautetaan määritelty **view** muuttujan $products kanssa. Funktiossa store määritellään uusi tuote ja pyydetään koodissa näkyviä tietoja. Funktiolle store ohjaudutaan kun halutaan lisätä uusi tuote. 

![](https://i.imgur.com/czrWTvi.jpg)

edit($id) funktiossa palautetaan vain kaikki tietyn id:n omaavan tuotteen tiedot.
update($id) toimii melkein samalla tavalla kuin uuden tuotteen lisääminen. Funktiossa ei tehdä uutta tuotetta, vaan etsitään tuote id:n avulla ja odotetaan sille tietoja. 

# TiedotsController

![](https://i.imgur.com/J38LrUS.jpg)

Controlleri toimii melkein vastaavalla tavalla kuin ProductController. Erona kuitenkin on check() funktio. Check() funktio tarkistaa onko kirjautuneella käyttäjällä jo tietoja vai ei. Tämän avulla se ohjaa käyttäjän tekemään tietoja tai muokkaamaan niitä