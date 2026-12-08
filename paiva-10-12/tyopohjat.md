# Työpohjat koulutuspäivään 10.12.

Pyydä tekoälyä tekemään työpohja, esimerkiksi "Tee työpohja C". Kun koulutuksen repo on kytketty suunnittelupaikkaan, tekoäly lukee työpohjan tästä tiedostosta. Muuten liitä tämä tiedosto suunnittelupaikkaan. Tekoäly täyttää hakasulkeissa olevat kohdat yritystiedoistasi ja kysyy sinulta vain tiedot, joita se ei löydä. Kehotteet pyytävät lähteet, joten näet, mihin tulos perustuu.

Jos palvelusi voi kirjoittaa liitettyyn kansioon, tekoäly tallentaa tiedostot itse. Muuten tekoäly antaa tallennettavan tekstin kokonaan, ja sinä vaihdat päivitetyn tiedoston suunnittelupaikkaan. Uuden tiedoston, kuten pisteytetyn listan, lisäät suunnittelupaikan tiedostoihin.

## Toimintaympäristö ja SWOT

**Työpohja C**

```
Toimi myynnin ja liiketoiminnan analyytikkona. Yritykseni on [nimi], verkkosivu [osoite]. Myymme [mitä] asiakkaille [kenelle].

1. Hae julkisista lähteistä viimeisen 12 kuukauden muutokset, jotka vaikuttavat asiakkaidemme ostamiseen. Jaa ne PESTLE-ryhmiin: poliittiset, taloudelliset, sosiaaliset, teknologiset, lainsäädännölliset ja ympäristöön liittyvät. Arvioi jokainen muutos kolmella kysymyksellä: koskeeko se asiakkaitamme, näkyykö vaikutus seuraavan vuoden aikana ja liittyykö se siihen, mitä myymme. Merkitse signaaliksi muutokset, joissa vastaus on kolme kertaa kyllä.
2. Nimeä 3–5 kilpailijaa. Kerro, millä kukin kilpailee ja miten toimiala on muuttunut.
3. Kysy minulta nämä kysymykset vahvuuksistamme ja heikkouksistamme: Mitä teemme hyvin? Mikä on tarjontamme ainutlaatuinen kulma? Mitä muut näkevät vahvuuksinamme? Mitä voisimme parantaa? Missä meillä on resursseja vähemmän kuin muilla? Mitä meissä nähdään heikkoutena? Kysy myös, mitkä signaalit poistan tai lisään. Odota vastauksiani ennen kohtaa 4.
4. Kokoa SWOT. Vahvuudet ja heikkoudet tulevat vastauksistani. Mahdollisuudet ja uhat johdat hyväksymistäni signaaleista ja kohdasta 2.
5. Kirjoita jokaisesta SWOT-osasta lyhyt analyysi. Vahvuudet: miten saamme niistä kaiken irti ja miten ne auttavat tarttumaan mahdollisuuksiin ja torjumaan uhkia? Heikkoudet: miten niitä vähennetään tai poistetaan? Mahdollisuudet: mitä toimenpiteitä niiden täysi hyödyntäminen vaatii? Uhat: miten niihin varaudutaan?

Merkitse jokaiseen muutokseen ja kilpailijatietoon lähde ja päivämäärä. Merkitse erikseen asiat, joita et löytänyt lähteestä.
```

**Tarkistus:** tekoäly avaa jokaisen käyttämänsä lähteen uudelleen ja lainaa väitettä tukevan kohdan. Se poistaa väitteen, jolle tukea ei löydy, ja merkitsee yli vuoden vanhan tiedon.

**Syvennä halutessasi:** liitä mukaan omaa aineistoa, kuten strategia tai oma arvio kilpailijoista.

**Tallennus:** tekoäly tallentaa SWOTin tiivistelmän yritystietojen osioon Toimintaympäristö. SWOT ja analyysi siirretään päivän jälkeen tutkinnon työpohjaan Toimintaympäristön analyysi ja kustannusrakenteen kuvaus.

## USP:t, ihanneasiakas ja yritysten pisteytys

**Työpohja E, kolme vaihetta**

```
Vaihe 1, USP:t
Lue SWOTini. Ehdota kolme USP:tä kohdista, joissa vahvuutemme osuu mahdollisuuteen. Käytä vain vahvuuksia, jotka asiakas huomaa. Kerro jokaisesta, kenelle se on tärkeä, mitä asiakas saa ja mihin vaihtoehtoon asiakas sitä vertaa: toinen toimittaja, tekeminen itse tai asian jättäminen ennalleen.

Vaihe 2, ihanneasiakas
Paras asiakkaamme on [toimiala, koko, alue ja ostotilanne]. Asiakas ostaa meiltä, koska [syy]. Kirjoita tästä ihanneasiakasprofiili: toimiala, koko (henkilöstö ja liikevaihto), alue, merkit ostotilanteesta, kuka ostaa ja kuka päättää (rooli, ei nimeä) ja kolme merkkiä siitä, että yritys ei sovi. Kirjoita loppuun pisteytys: mikä antaa kullakin kriteerillä 5, 3 ja 1 pistettä tai tarkemmat tasot. Kirjoita koko ja alue karsintasäännöiksi, jos ne ovat ehdottomia rajoja.

Vaihe 3, pisteytys
Hae enintään 10 suomalaista yritystä, jotka vastaavat profiilia. Jätä pois yritykset, joissa näkyy jokin "ei sovi" -merkki. Pisteytä muut profiilin pisteytyksen mukaan ja perustele pisteet yhdellä virkkeellä. Jos sopivia yrityksiä löytyy alle 10, listaa vain ne ja kerro, montako löytyi. Kerro jokaisen yrityksen tietojen lähde. Pisteytä yrityksiä, älä henkilöitä. Järjestä lista pisteiden mukaan.
```

**Tarkistus:** tekoäly vertaa jokaisen listan yrityksen y-tunnuksen ja toimialan YTJ:hen (ytj.fi) ja merkitsee poikkeamat. Ilman tarkistusta tekoäly voi keksiä yrityksen tai antaa väärän toimialan.

**Syvennä halutessasi:** käytä profiilin pohjana omaa asiakastietoa. Lue ensin palveluoppaan luku Asiakastieto tekoälypalvelussa.

**Tallennus:** tekoäly tallentaa USP:t yritystietojen osioon USP:t ja lyhyen kuvauksen osioon Asiakkaat. Ihanneasiakasprofiili pistetasoineen tallennetaan taidoksi tai omaksi tiedostokseen, jota tekoäly käyttää jokaisessa pisteytyksessä. Pisteytetty lista tallennetaan omaksi tiedostokseen suunnittelupaikkaan, koska sitä tarvitaan myyntisuunnitelmassa.

## Oma signaalikartta

**Työpohja H**

```
Tee yritykselleni signaalikartta muutosten seurantaan. Lue repon tiedosto
tyonkulut/muutossignaalit.md ja yritystietoni. Haastattele minua yksi kysymys
kerrallaan: mikä tapahtuma asiakkaan yrityksessä on edeltänyt viimeisimpiä
kauppojamme, mitkä muutokset eivät ole johtaneet kauppaan ja milloin emme ota
yhteyttä. Kysy jokaisesta tapahtumasta, mistä se näkyy: julkinen lähde, kuten
tiedote, kaupparekisteri tai työpaikkailmoitus, vai oma CRM. Kirjoita sitten
signaalikartan luonnos ohjeen taulukon kaikilla osilla. Älä käytä
esimerkkiyrityksen karttaa pohjana.
```

**Tarkistus:** tekoäly tarkistaa, että kartassa on kaikki osat ja jokaisella tapahtumalla on lähde. Tapahtuma, joka ei näy mistään, merkitään.

**Tallennus:** tekoäly tallentaa kartan omaksi tiedostokseen tai taidoksi suunnittelupaikkaan. Kartta on muutosseurannan asetus ja myyntisuunnitelman kontaktointimallin lähtötieto.

## Päivän jälkeen: nykytila ja kustannusrakenne

Tällä kehotteella teet tutkinnon dokumentin 1 nykytilan ja kustannusrakenteen. Dokumentti palautetaan 31.1.2027 mennessä.

**Työpohja D**

```
Auta minua kuvaamaan yritykseni nykytila ja kustannusrakenne tutkinnon dokumenttia varten. Kysy minulta yksi kysymys kerrallaan ja odota vastaustani:
1. Mitä myymme, kenelle ja millä kanavilla, ja miten myynti tehdään nyt?
2. Millä perusteilla hinnoittelemme, ja mitkä ovat katetavoitteemme?
3. Mistä suurimmat tulomme koostuvat?
4. Mitä talouden mittareita seuraan?
5. Miten kustannukset muuttuvat vuonna 2027, ja mitä investointeja suunnittelemme?
6. Mitkä ovat suurimmat menomme, ja miten ne ovat kehittyneet 2–3 vuoden aikana suhteessa tuloihin?
7. Mitä kehittämistoimia tarvitaan, mitä on jo tehty, mitä vaikutuksia tavoitellaan ja mitä minä voin tehdä?
Kokoa vastauksistani nykytilan kuvaus ja tekstit kustannusrakenteen kuuteen kohtaan. Kerro lopuksi kolme havaintoa, jotka vaikuttavat myynnin suunnitteluun. Älä arvaa lukuja, joita en anna.
```

Siirrä tekstit tutkinnon työpohjan kustannusrakenteen kohtiin.

## Tekoälylle

1. Kun käyttäjä pyytää työpohjaa, lue se tästä tiedostosta ja lue käyttäjän yritystiedot.
2. Täytä hakasulkeissa olevat kohdat yritystiedoista ja ihanneasiakasprofiilista. Kysy puuttuvat tiedot yksi kerrallaan.
3. Tee työpohjan Tarkistus-kohdan tarkistus itse ennen kuin näytät tuloksen. Kerro, mitä poistit tai korjasit.
4. Tallenna tulos Tallennus-kohdan mukaan. Jos et voi kirjoittaa tiedostoon, anna tallennettava teksti kokonaan.
