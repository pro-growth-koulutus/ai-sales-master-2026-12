# Ajastetut tehtävät: ketju ja vianetsintä

Kun yksi ajastettu tehtävä toimii, seuraava tehtävä tarvitsee usein sen tuloksen. Esimerkiksi aamun viestiluonnokset tarvitsevat edellisen päivän muutokset. Tämä tiedosto kertoo, miten tehtävät järjestetään ketjuksi ja miten selvität, miksi tehtävä ei toiminut.

Yhden työnkulun portaat keskustelusta ajastetuksi tehtäväksi ovat tiedostossa [../ohjepankki/automaation-portaat.md](../ohjepankki/automaation-portaat.md).

## Periaatteet

1. **Porrasta tehtävät.** Seuraava tehtävä alkaa vasta, kun edellisen tulos on ehtinyt valmistua ja tallentua. Jätä väliin aikaa.
2. **Tarkista tuoreus ennen kuin käsittelet.** Tehtävä tarkistaa ensin, että sen lukema tieto on ajan tasalla. Vanha tieto pysäyttää tehtävän. Muuten eilinen tieto käsitellään uutena, ja samat yhteydenotot toistuvat.
3. **Erota tyhjä tulos virheestä.** Tehtävän tulos alkaa aina rivillä, josta näkee tilan: "Valmis", "Ei muutosta" tai "VIRHE: syy". Tyhjä lista ilman tilariviä ei kerro, onnistuiko tehtävä.
4. **Virhe näkyy jollekulle.** Kun tehtävä epäonnistuu, virhe näkyy paikassa, jonka joku lukee, esimerkiksi tehtävän tuloksessa tai sähköpostissa. Hiljaa epäonnistunut tehtävä huomataan vasta, kun joku ihmettelee tyhjää listaa.
5. **Hyväksyntää vaativa toiminto ei kuulu ajastettuun tehtävään.** Ajastetussa tehtävässä kukaan ei ole hyväksymässä. Lähetys, julkaisu ja kirjaus asiakkaalle näkyvään jätetään ihmiselle. Tehtävä valmistelee ne luonnoksiksi. Katso [hyvaksyntanakyma.md](hyvaksyntanakyma.md).
6. **Korjaa syy, älä jälkiä.** Kun sama tehtävä epäonnistuu toistuvasti, korjataan syy: ohje, ajoitus tai käyttöoikeus. Yksittäisen ajon jälkien paikkaaminen käsin ei estä seuraavaa virhettä.
7. **Käyttöraja jakautuu tehtävien kesken.** Tekoälypalvelun käyttöraja koskee kaikkia tehtäviäsi. Raskas tiedonhaku kannattaa tehdä valmiilla palvelulla tai skriptillä. Katso [tiedonkeruu.md](tiedonkeruu.md).
8. **Muutos yhteiseen ohjeeseen testataan ensin.** Kun monta tehtävää käyttää samaa ohjetta, virhe ohjeessa pysäyttää ne kaikki. Aja muutettu ohje ensin keskustelussa.

## Vianetsintä: tehtävä ei toimi

Käy läpi nämä kysymykset järjestyksessä:

1. **Ajettiinko tehtävä?** Katso palvelun ajohistoriasta, käynnistyikö tehtävä sovittuna aikana. Joissain palveluissa tehtävä ajetaan vain, kun kone on päällä tai sovellus auki.
2. **Mitä tulos sanoo?** Lue tehtävän tulos kokonaan. Kertooko se virheen, tyhjän tuloksen vai ei mitään?
3. **Oliko lähtötieto saatavilla?** Pääsikö tehtävä lukemaan tiedoston, liitetyn kansion tai järjestelmän? Oliko tieto päivittynyt?
4. **Toimivatko työkalut ajastettuna?** Verkkohaku, liittimet ja tiedostoihin kirjoittaminen voivat toimia keskustelussa mutta eivät ajastetussa tehtävässä. Tarkista palvelusi ohjeesta.
5. **Pysähtyikö tehtävä hyväksyntään?** Toiminto, joka vaatii luvan ajon aikana, pysäyttää tehtävän.
6. **Riittikö käyttöraja?** Monta raskasta tehtävää samana päivänä voi käyttää rajan loppuun.

## Esimerkki: Esimerkki Konepajan viikkoketju

| Vaihe | Tekijä | Edellytys |
|---|---|---|
| 1 Hankintailmoitukset ja seurattavien asiakkaiden muutokset tiedostoon | Valmis palvelu | Ei edellytystä |
| 2 Muutosten tulkinta ja yhteydenoton syyt | Tekoälytehtävä | Vaiheen 1 tiedosto on samalta päivältä |
| 3 Viestiluonnokset ja CRM-kirjaukset | Tekoälytehtävä | Vaihe 2 on valmis |
| 4 Luonnosten hyväksyntä ja soitot | Ihminen | Luonnokset ovat näkymässä |

Tyypillisiä vikoja ketjussa:

| Vika | Syy | Ratkaisu |
|---|---|---|
| Tehtävä käsittelee vanhan tiedon | Edellinen vaihe ei valmistunut | Tuoreustarkistus tehtävän alussa |
| Kirjoitus tiedostoon epäonnistuu | Tiedosto on toisen käyttäjän muokattavana | Kirjoitus omaan tiedostoon, joka yhdistetään seuraavassa ajossa |
| Tehtävä pysähtyy | Toiminto vaatii luvan ajon aikana | Lupaa vaativa toiminto ketjun ulkopuolelle |
| Tehtävät siirtyvät tunnilla | Ajastus noudattaa eri aikavyöhykettä | Ajat paikallisena aikana |

## Tekoälylle

1. Kun käyttäjä kertoo, ettei tehtävä toimi, kysy palvelu ja sen taso ja käy vianetsinnän kysymykset läpi järjestyksessä. Älä oleta syyksi esimerkkitaulukon vikoja.
2. Kun kirjoitat ajastetun tehtävän kehotteen, aloita se tuoreustarkistuksella ja puuttuvan tiedon käsittelyohjeella. Pyydä tulosta tilarivi: "Valmis", "Ei muutosta" tai "VIRHE: syy".
3. Älä kirjoita ajastettuun kehotteeseen toimintoa, joka lähettää, julkaisee tai kirjaa asiakkaalle näkyvää.
4. Älä lupaa, että tehtävä voi kirjoittaa tiedostoon tai käyttää liitintä. Kehota tarkistamaan se palvelun ohjeesta.

## Kopioitava kehote

```
Lue repon tiedosto tyonkulut/ajoketju.md. Ajastettu tehtäväni [nimi ja mitä se
tekee] ei toimi: [mitä tapahtui]. Käytän palvelua [palvelu ja taso].
Käy kanssani läpi vianetsinnän kysymykset yksi kerrallaan. Kirjoita sitten
tehtävän kehotteelle uusi alku, jossa on tuoreustarkistus ja tilarivi.
```

## Sovella omaan työhösi

* Mitkä ajastetuista tehtävistänne tarvitsevat toisen tehtävän tuloksen?
* Mistä näet, onnistuiko tehtävä tänään?
* Kuka lukee virheet, ja kuinka nopeasti?
