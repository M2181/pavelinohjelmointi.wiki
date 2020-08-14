# Reititys
Laravel frameworkissa todella isossa roolissa on reititys tiedosto **Web.php**

![](https://i.imgur.com/gFyi7cg.jpg)

Koodista nähdään että kirjautumaton käyttäjä pääsee vain etusivulle ja kauppaan katsomaan tuotteita. Kirjautumaton käyttäjä pääsee kuitenkin myös Laravelin avulla rekisteröitymään ja kirjautumaan. Tämä on toteutettu rivillä 13 **Auth::routes();**

Koodista nähdään myös, että jokainen kirjautuneen käyttäjän reitti ohjautuu Controllerille. Controllerit sisältävät funktioita ja ovat todella suuressa roolissa työssä.

Riviltä **21** lähtien olevat reitit ovat vain admin käyttäjän käytössä ja muut eivät niihin pääse käsiksi.