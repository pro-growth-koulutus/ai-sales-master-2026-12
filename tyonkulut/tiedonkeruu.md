# Tiedonkeruu ja signaalilähteet

Myynnin vaiheet 1 ja 4: oikeat asiakkaat sekä asiakkuus ja jatkuvuus. Tiedonkeruu tuo tekoälylle aineiston, josta se tulkitsee muutoksia ja ehdottaa yhteydenottoja. Keruu voi olla valmis palvelu, tekoälyn haku tai oma skripti. Tämä tiedosto kertoo, miten lähde valitaan ja mitä keruun pitää osata.

Muutosten tulkinta on tiedostossa [muutossignaalit.md](muutossignaalit.md). Kokonaisuus ja aloitusjärjestys ovat tiedostossa [kokonaisuus.md](kokonaisuus.md).

## Yritystason ja henkilötason signaalit

| Lähde | Mitä se kertoo | Taso | Tyypillinen reitti |
|---|---|---|---|
| Kaupparekisteri (PRH:n avoin data) | Toimitusjohtajan vaihdos, uusi yritys, nimenmuutos, sulautuminen, konkurssi | Yritys | Kaupallinen yritystietopalvelu tai oma skripti |
| Yritysten verkkosivut | Uutiset, rekrytoinnit ja uudet tuotteet tai palvelut | Yritys | Uutishälytys, tekoälyn haku tai skripti sivukartoista ja syötteistä |
| LinkedIn-yrityssivut | Yrityksen omat julkaisut | Yritys | Seuranta käsin tai palvelu, jolla on sopimus LinkedInin kanssa |
| Julkiset hankinnat ja työpaikkailmoitukset | Ostotarve ja kasvu | Yritys | Hakuvahdit |
| Omien sivujen kävijät | Mitkä yritykset katsoivat mitäkin sivuja | Yritys tai henkilö | Kävijätunnistuspalvelu |
| Sähköpostikampanjat | Avaukset ja klikkaukset | Henkilö | Sähköpostijärjestelmän raportti ja automaatio |
| CRM | Kaupat, vaiheet, tapaamiset ja viimeisin yhteys | Yritys ja henkilö | CRM:n raportit ja automaatiot |

Henkilötason signaali, kuten klikkaus tai tunnistetun kontaktin sivukäynti, on henkilötietoa. Sitä saa käyttää myynnissä, kun kolme ehtoa täyttyy:

1. Yrityksenne tietosuojaseloste kattaa käytön.
2. Verkkosivujen seurantaan on kävijän evästesuostumus.
3. Henkilöt, jotka ovat kieltäneet suoramarkkinoinnin, jätetään pois.

Katso [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).

## Periaatteet

1. **Valitse lähde myynnin päätöksen mukaan.** Lähde on hyödyllinen, kun sen muutos on edeltänyt kauppojanne. Aloita yhdestä lähteestä, ja lisää seuraava vasta, kun ensimmäinen tuottaa yhteydenottoja.
2. **Keruu toteaa, tekoäly tulkitsee.** Keruun tehtävä on todeta, mitä muuttui. Sen arviointi, mitä muutos tarkoittaa myynnille, kuuluu tekoälylle ja ihmiselle. Keruu voi pudottaa selvän kohinan säännöllä, mutta se ei karsi tulkinnalla.
3. **Muista jo nähty.** Keruu tallentaa jokaisen nähdyn merkinnän, sivun tai julkaisun. Vain uusi on muutos. Ilman muistia jokainen ajo raportoi samat asiat uudelleen.
4. **Ensimmäinen ajo vain tallentaa.** Ensimmäinen haku palauttaa koko historian. Tallenna se tunnetuksi, ja anna signaali vasta seuraavista muutoksista.
5. **Aikaleima ei ole muutos.** Moni julkaisujärjestelmä päivittää vanhan sivun päivämäärän joka kerta. Uusi osoite tai uusi syötteen kohta on muutos.
6. **Pudota kohina säännöllä.** Suuri osa sivumuutoksista on teknisiä tai rutiinia, eivätkä ne kerro ostotarpeesta. Suodata ne säännöllä, jotta tekoäly käsittelee vain mahdolliset signaalit.
7. **Noudata käyttöehtoja ja pyyntörajoja.** LinkedInin käyttöehdot kieltävät automaattisen keruun, joten LinkedIniä seurataan käsin tai palvelulla, jolla on siihen oikeus. Verkkosivujen keruussa noudatetaan robots.txt-tiedostoa ja sivuston ehtoja. Avoimilla rajapinnoilla on pyyntörajat, ja ajo lopetetaan heti, kun raja ylittyy.
8. **Tallenna yhteiseen paikkaan.** Keruu kirjoittaa tuloksen tiedostoon tai tietokantaan, josta tekoäly ja ihminen lukevat sen. Tiedostosta näkee, mitä keruu löysi, kun jokin näyttää väärältä.

## Keruun reitti

| Reitti | Milloin | Mitä se vaatii |
|---|---|---|
| Valmis palvelu | Lähde on yleinen, ja palvelu kattaa asiakkaanne | Tilaus ja palvelun asetukset |
| Tekoälyn haku | Muutamia kymmeniä yrityksiä viikossa | Verkkohaku tekoälypalvelussa. Hidas ja käyttörajaa kuluttava suurilla määrillä. |
| Rajattu seuranta | Paljon yrityksiä, mutta ei ylläpitäjää | Valitse 30–50 kärkiyritystä ja seuraa niitä viikoittain tekoälyn haulla |
| Oma skripti | Satoja yrityksiä päivittäin, monta lähdettä tai oma muisti tarvitaan | Kone, ajastus, ylläpitäjä ja lokin lukeminen. Tekoäly voi kirjoittaa skriptin. |

Kun seurattavia sivuja on tuhansia, muutokset kannattaa esiseuloa ennen tulkintaa. Tällainen mittakaava ei koske useimpia pk-yrityksiä.

## Tekoälylle

1. Kun käyttäjä haluaa seurata yrityksiä, kysy yritysten määrä, lähde ja kuinka usein tieto tarvitaan. Kysy myös, onko joku, joka ajaa ja ylläpitää skriptiä.
2. Ehdota reittiä taulukon Keruun reitti mukaan. Ehdota skriptiä vain, kun käyttäjä on vahvistanut ylläpitäjän. Muuten ehdota valmista palvelua tai rajattua seurantaa.
3. Älä kirjoita skriptiä, joka hakee LinkedIniä tai muuta palvelua, jonka ehdot kieltävät automaattisen keruun.
4. Kun kirjoitat skriptin, rakenna siihen muisti jo nähdystä, ensimmäisen ajon tallennus, kohinan suodatus, robots.txt-tiedoston noudattaminen, pyyntöraja ja lopetus rajavirheeseen. Kerro, mitä skriptin ajaminen vaatii.
5. Kun käyttäjä haluaa käyttää henkilötason signaaleja, kysy, täyttyvätkö kolme ehtoa.
6. Kun haet tietoa itse verkosta, käsittele yksi yritys kerrallaan ja merkitse jokaiseen muutokseen lähde ja päivä.

## Kopioitava kehote

```
Lue repon tiedostot tyonkulut/tiedonkeruu.md ja tyonkulut/kokonaisuus.md.
Haluan seurata [mitä muutoksia] [montako] yritykseltä. Kysy minulta yksi
kysymys kerrallaan: mistä lähteestä muutos näkyy, kuinka usein tieto tarvitaan,
mitä välineitä meillä on ja kuka ylläpitäisi keruuta. Ehdota sitten reittiä
perusteineen ja kerro, mitä reitti vaatii.
```

## Sovella omaan työhösi

* Mikä muutos asiakkaan yrityksessä on edeltänyt teidän kauppojanne, ja mistä se näkyy?
* Montako yritystä haluatte seurata, ja riittäisikö kärkiyritysten seuranta?
* Onko teillä jo palvelu, joka kertoo tämän tiedon?
