# CRM ja tekoäly

Tämä tiedosto koskee kaikkia myynnin vaiheita. CRM on myynnin muisti: siinä ovat asiakkaat, kaupat, tapaamiset ja se, mitä on sovittu. Tekoäly lukee CRM:ää, kun se valmistelee, priorisoi ja seuraa. Se kirjaa CRM:ään sovitun kirjauskäytännön mukaan ja pitää tiedot ajan tasalla. Tekoälyn tulokset ovat yhtä luotettavia kuin CRM:n kirjaukset.

Tämä tiedosto kokoaa CRM:n käytön yhteen. Yksittäiset työnkulut ovat omissa tiedostoissaan, ja niihin on linkit alla.

## CRM jokaisessa myynnin vaiheessa

| Myynnin vaihe | Tekoäly lukee CRM:stä | Tekoäly tuottaa tai kirjaa | Työnkulku |
|---|---|---|---|
| 1 Oikeat asiakkaat | Nykyiset asiakkaat, avoimet kaupat, kieltäytyneet ja suoramarkkinointikiellot | Poissulut ja pisteytetyt yritykset uusiksi liideiksi | [kohdelista-ja-pisteytys.md](kohdelista-ja-pisteytys.md) |
| 1 Oikeat asiakkaat ja 4 Asiakkuus ja jatkuvuus | Seurattavat yritykset ja mitä asiakkaat ostavat nyt | Yhteydenoton syy ja viestiluonnos | [muutossignaalit.md](muutossignaalit.md) |
| 2 Myyntikeskustelu | Aiemmat yhteydet, tarjoukset ja sovitut asiat | | [palaverin-valmistelu.md](palaverin-valmistelu.md) |
| 2 Myyntikeskustelu ja 3 Tarjous ja kauppa | Kaupan vaihe ja aiempi kirjaus | Muistiinpano, seuraava askel ja vaihe | [palaverin-jalkeen.md](palaverin-jalkeen.md) |
| 3 Tarjous ja kauppa | Kaupat, vaiheet, kestot, voitetut ja hävityt | | [myynnin-seuranta.md](myynnin-seuranta.md) |
| 4 Asiakkuus ja jatkuvuus | Ostetut tuotteet, viimeisin osto, viimeisin yhteys ja hävittyjen kauppojen syyt | Lisämyynnin kohteet, uinuvat asiakkaat ja herätettävät hävityt kaupat | Tämä tiedosto, luku Asiakkuus |
| Kaikki vaiheet | Puuttuvat ja vanhentuneet tiedot | Täydennykset ja korjaukset lähteineen | Tämä tiedosto, luku Ylläpito |

## Mitä CRM:ssä pitää olla

Tekoäly voi käyttää vain sitä, mikä on kirjattu johdonmukaisesti. Nämä tiedot tekevät CRM:stä tekoälylle käyttökelpoisen:

| Tieto | Miksi |
|---|---|
| Yrityksen y-tunnus | Yksiselitteinen tunniste. Sillä CRM:n yritys yhdistetään kaupparekisteriin, ostettuihin listoihin ja muutoksiin. Pelkkä nimi menee sekaisin. |
| Verkkosivu | Tekoäly lukee yrityksen tilanteen sen omilta sivuilta. |
| Yhteyshenkilön rooli | Tekoäly tietää, kenelle viesti kuuluu. Rooli kirjataan omaan kenttäänsä sovituilla arvoilla, kuten toimitusjohtaja tai myyntijohtaja. |
| Suoramarkkinointikielto | Kieltäneisiin ei oteta yhteyttä markkinointitarkoituksessa. |
| Kaupan vaihe ja sen määritelmä | Ennuste ja seuranta luetaan vaiheista. Jokaisella vaiheella on ehto, joka kertoo, milloin kauppa on siinä. |
| Seuraava askel ja sen päivä | Kauppa ilman seuraavaa askelta unohtuu. Tekoäly löytää ne, kun askel on kirjattu samaan paikkaan joka kerta. |
| Muistiinpano sovitussa muodossa | Päivä, osallistujat rooleineen, tilanne ja sovittu jatko. Samanmuotoisesta muistiinpanosta tekoäly löytää tiedon luotettavasti. |
| Ostetut tuotteet, viimeisin osto ja viimeisin yhteys | Lisämyynti ja uinuvien asiakkaiden haku nojaavat näihin. Ostot voivat tulla myös laskutusjärjestelmästä. |
| Hävityn kaupan syy | Syistä näkee, mitä myynnissä pitää muuttaa ja mitkä kaupat voi herättää. |

## Ilman CRM:ää

Taulukko riittää alkuun. Pidä siinä nämä sarakkeet: yritys, y-tunnus, verkkosivu, kauppa, vaihe, seuraava askel ja sen päivä, viimeisin yhteys ja suoramarkkinointikielto. Kirjaa palaverien muistiinpanot samaan taulukkoon tai yrityksen nimellä nimettyyn sähköpostikansioon. CRM:n hankintaa kannattaa harkita, kun myyjiä on useampi. Sitä kannattaa harkita myös silloin, kun taulukosta ei enää näe kauppojen seuraavia askelia.

## CRM:n lukeminen

1. **Vie vain tarvittavat tiedot.** Yrityksen analyysiin riittävät nimi, y-tunnus, toimiala, koko ja kauppojen tiedot. Yhteyshenkilöiden nimiä, sähköposteja ja puhelinnumeroita ei tarvita, ellei tehtävä ole viesti tietylle henkilölle. Katso [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).
2. **Muistiinpanot ja sähköpostit sisältävät henkilötietoa.** Niissä on nimiä, puheita, allekirjoituksia ja joskus yksityisiä asioita. Valitse ensin analysoitavat kaupat lasketuilla kentillä, kuten vaihe, hävityn kaupan syy ja viimeisin yhteys. Lue sitten vain valittujen kauppojen muistiinpanot, erissä ja nimet rooleiksi korvattuina.
3. **Analysoi yrityksiä, älä ihmisiä.** Tekoäly ei pisteytä, luokittele eikä vertaile yhteyshenkilöitä tai myyjiä. Se analysoi yrityksiä, kauppoja ja asiakasryhmiä.
4. **Tarkista käsittelyn perusta.** Yrityksenne tietosuojaseloste kertoo, mihin tarkoituksiin asiakastietoja käsitellään. Tekoälypalvelun sopimusasema tarkistetaan erikseen. Katso [../palveluopas.md](../palveluopas.md), luku Asiakastieto tekoälypalvelussa.
5. **CRM on lähde, muisti ei.** Kun tekoäly kertoo, mitä asiakkaan kanssa on sovittu, tiedon pitää tulla CRM:stä tai käyttäjältä. Aiempi keskustelu tekoälyn kanssa ei ole lähde.

## CRM:ään kirjoittaminen

Tekoäly kirjaa CRM:ään itse, kun kirjauskäytäntö on kirjattu suunnittelupaikan ohjeeseen tai sen viittaamaan tiedostoon. Kirjauskäytäntö kertoo vaiheiden määritelmät, muistiinpanon muodon ja kentät, joihin tekoäly kirjoittaa. Liittimen tai CRM:n oikeuksilla rajataan samat kentät. Katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md).

1. **Vaihe vaihtuu määritelmän mukaan.** Tekoäly vaihtaa vaiheen, kun määritelmän ehto täyttyy, ja kirjaa ehdon muistiinpanoon. Tilanne, joka ei osu yhteenkään määritelmään, menee ajoraportin poikkeamaksi.
2. **Seuraava askel kirjataan aina.** Jokaisen kirjauksen jälkeen kaupalla on seuraava askel ja päivä, tai merkintä siitä, ettei jatkosta sovittu. Asiakkaan tekemiseksi kirjataan vain se, minkä asiakas on sanonut tekevänsä.
3. **Päivitä olemassa oleva kirjaus.** Kun samasta tapahtumasta on jo kirjaus, se päivitetään eikä tehdä toista.
4. **Yksityiselämä ei kuulu CRM:ään.** Poissaolon syy, perhe ja terveys jäävät pois, vaikka asiakas olisi kertonut niistä. Jos syy pitää mainita, kirjoitetaan "henkilökohtainen syy".
5. **Muutos on peruttavissa.** Kun tekoäly muuttaa kenttää, se kirjaa muistiinpanoon lähteen, päivän ja vanhan arvon. Tekoälyn kirjauksissa on sovittu merkintä, esimerkiksi tunniste muistiinpanon alussa. Merkinnästä näkee, mitä tekoäly teki.
6. **Tietueet.** Tekoäly luo uuden yrityksen tai kaupan kirjauskäytännön säännöillä. Tietueen poisto ja kahden tietueen yhdistäminen eivät palaa, joten ne tekee ihminen CRM:n omalla toiminnolla.

Asiakkaalle näkyvä toimenpide, kuten CRM:stä lähtevä sähköposti, menee hyväksyttäväksi.

## Asiakkuus: lisämyynti, uinuvat ja hävityt

| Kohde | Valintaehto | Mitä tekoäly tekee |
|---|---|---|
| Lisämyynti | Asiakas ostaa tuotetta A, ja tuote B sopii samalle asiakkaalle | Listaa asiakkaat, joilta B puuttuu, ja perustelee jokaisen |
| Uinuvat asiakkaat | Ei ostoa eikä yhteyttä sovittuun aikaan, esimerkiksi 12 kuukauteen | Listaa asiakkaat ja tiivistää viimeisimmän kirjauksen |
| Herätettävät hävityt kaupat | Hävitty syystä, joka voi muuttua, kuten ajoitus tai budjetti | Kirjaa kaupalle paluupäivän syyn perusteella |
| Hävittyjen syyt | Kaikki hävityt kaupat ajanjaksolta | Laskee syyt ja kertoo, mitkä toistuvat |

Valintaehdot lasketaan koodilla tai taulukossa. Asiakkaat, joilla on suoramarkkinointikielto tai avoin kauppa, rajataan pois ennen listaa. Yhteydenoton syy kirjoitetaan tiedoston [muutossignaalit.md](muutossignaalit.md) periaatteilla.

## Ylläpito

Tekoäly tarkistaa CRM:n laadun säännöllisesti, esimerkiksi kerran viikossa. Se korjaa itse sen, minkä todiste riittää korjaamaan, ja kokoaa loput raporttiin.

| Tarkistus | Mistä löytyy | Tekoäly tekee |
|---|---|---|
| Puuttuva y-tunnus tai verkkosivu | Tyhjä kenttä | Täyttää arvon, kun todiste riittää |
| Kauppa ilman seuraavaa askelta | Tyhjä seuraava askel tai mennyt päivä | Muistuttaa myyjää, koska vain myyjä tietää askeleen |
| Kauppa, joka ei ole liikkunut | Vaiheessa pidempään kuin käyttäjän antama raja | Nostaa kaupan myyjän viikkolistalle |
| Lakannut tai konkurssiin mennyt yritys | Kaupparekisterin tila | Merkitsee yrityksen, ettei siihen oteta yhteyttä |
| Toimitusjohtajan vaihdos | Kaupparekisterin merkintä | Päivittää toimitusjohtajan tiedot ja entisen toimitusjohtajan roolin lähteineen |
| Kaksi tietuetta samasta yrityksestä | Sama y-tunnus tai verkkosivu kahdella | Listaa tietueet raporttiin yhdistettäviksi |

**Vain todisteella.** Y-tunnuksen lähde on YTJ tai yrityksen oma sivu, ja lisäksi jonkin toisen tiedon pitää täsmätä, kuten verkkosivun tai osoitteen. Pelkkä samankaltainen nimi tai paikkakunta ei riitä, ja silloin löydös menee raporttiin. Täytetty kenttä korjataan vain, kun todiste osoittaa nykyisen arvon vääräksi.

**Yritystietopalvelu on johtolanka.** Kaupalliset yritystietopalvelut kopioivat rekisteriä ja vanhenevat. Niistä saa vihjeen, joka tarkistetaan YTJ:stä tai yrityksen omalta sivulta.

**Erissä ja palautettavassa muodossa.** Hae puuttuvia tietoja enintään 20 yritystä kerrallaan. Liittimellä tekoäly kirjoittaa arvot suoraan. Ilman liitintä tulos on tuontitaulukko: tietueen tunniste CRM:ssä, kenttä, arvo, lähde, päivä ja täsmäävä tieto. Kun puuttuvia on satoja, valmis yritystietopalvelu tai skripti on parempi reitti. Katso [kokonaisuus.md](kokonaisuus.md).

## Kolme tapaa tuoda CRM tekoälylle

| Tapa | Sopii, kun | Huomioi |
|---|---|---|
| Raportti tiedostona | Kerran viikossa tai harvemmin, kun ei ole liitintä | Vie vain tarvittavat sarakkeet. Tiedosto on tilannekuva, joka vanhenee. |
| Liitin tekoälypalveluun | Tekoäly tarvitsee tuoreen tiedon joka kerta | Liitin näkee tyypillisesti sen, mitä kirjautunut käyttäjä näkee ja ylläpitäjä on sallinut. Rajaa kirjoitusoikeus kirjauskäytännön kenttiin. |
| CRM:n oma tekoälyavustaja | Työ tehdään CRM:n sisällä | Ominaisuudet ja hinnat vaihtelevat tilaustason mukaan. Tarkista palvelun ohjeesta. |

## Tekoälylle

1. Kysy ensin, mikä CRM käyttäjällä on ja miten tieto tulee sinulle: raportti, liitin vai CRM:n oma avustaja. Älä lupaa ominaisuutta, jota et ole tarkistanut. Neuvo käyttäjää tarkistamaan liittimen oikeudet palvelun ohjeesta.
2. Pyydä CRM-vienti ilman yhteyshenkilöiden sarakkeita. Kun aineistossa on jo nimiä tai muistiinpanoja useasta yrityksestä, älä analysoi niitä. Pyydä uusi vienti tai korvaa nimet rooleilla erillisenä vaiheena.
3. Tee poissulut ja estot itse CRM:n tiedoista y-tunnuksella: asiakkaat, avoimet kaupat, kieltäytyneet ja suoramarkkinointikiellot. Kerro raportissa määrät syittäin. Jos kieltoja ei ole kirjattu mihinkään, kysy, miten ne näkyvät.
4. Kirjaa CRM:ään kirjauskäytännön mukaan. Kun käytäntöä ei ole, auta käyttäjää kirjoittamaan se ennen ensimmäistä kirjausta. Älä poista tietueita äläkä yhdistä niitä.
5. Kirjaa yhteyshenkilön rooli lähteen mukaan, esimerkiksi rekisterin tai yrityksen sivujen tittelistä. Älä päättele roolia henkilön ominaisuuksista.
6. Kun täytät tai korjaat kentän, kirjaa lähde, päivä, vanha arvo ja täsmäävä tieto. Ilman todistetta arvo menee raporttiin.
7. Kun suunnittelet käyttäjän kanssa CRM-työnkulkua, älä lisää hyväksyntävaihetta kirjauksiin. Hyväksyntä kuuluu asiakkaalle lähtevään viestiin ja peruuttamattomaan toimenpiteeseen.
8. Raportoi lopuksi, mitä kirjasit, ja listaa tapaukset, jotka eivät sopineet sääntöihin.

## Kopioitavat kehotteet

**Kirjauskäytäntö:**

```
Lue repon tiedosto tyonkulut/crm-ja-tekoaly.md. Auta minua kirjoittamaan
CRM:n kirjauskäytäntö. Kysy minulta yksi kysymys kerrallaan: mitä CRM:ää
käytämme, mitkä ovat kauppojen vaiheet, mitä palaverista kirjataan, missä
seuraava askel näkyy, miten suoramarkkinointikiellot merkitään ja mihin
kenttiin tekoäly saa kirjoittaa. Kirjoita sitten vaiheiden määritelmät
ehtoina ja muistiinpanon malli. Tallennan ne suunnittelupaikkaan.
```

**CRM:n laadun tarkistus:**

```
Lue repon tiedosto tyonkulut/crm-ja-tekoaly.md. Liitän CRM:n raportin, jossa
ovat yritykset ja kaupat ilman yhteyshenkilöiden tietoja. Kysy ensin, mitkä
sarakkeet ovat mitäkin ja kuinka monta päivää kauppa saa olla samassa
vaiheessa. Tee sitten luvun Ylläpito tarkistukset. Kirjoita todisteelliset korjaukset
tuontitaulukkoon ja listaa loput tarkistuksittain. Laske määrät koodilla
tai anna taulukkokaavat. Älä täytä arvoja ilman todistetta.
```

**Viikon kaupat:**

```
Lue repon tiedosto tyonkulut/crm-ja-tekoaly.md. Liitän avoimet kauppani:
vaihe, vaiheen alkupäivä, seuraava askel ja sen päivä. Listaa kaupat, joilla
ei ole seuraavaa askelta tai joiden askeleen päivä on mennyt, ja kaupat, jotka
ovat olleet samassa vaiheessa yli [montako] päivää. Vertaa päiviä tähän
päivään. Kysy minulta listattujen kauppojen seuraava askel, äläkä keksi sitä.
```

**Lisämyynti ja uinuvat asiakkaat:**

```
Lue repon tiedosto tyonkulut/crm-ja-tekoaly.md, luku Asiakkuus. Liitän
asiakaslistan: yritys, ostetut tuotteet, viimeisin osto, viimeisin yhteys,
avoimet kaupat ja suoramarkkinointikielto, ilman yhteyshenkilöitä.
Kysy ensin valintaehdot. Laske sitten koodilla tai taulukkokaavoilla
lisämyynnin kohteet, jotka eivät vielä osta tuotetta, ja uinuvat asiakkaat.
Rajaa molemmista pois kiellon antaneet ja asiakkaat, joilla on avoin kauppa.
```

## Esimerkki: Esimerkki Konepajan kauppojen vaiheet

| Vaihe | Kauppa on tässä vaiheessa, kun |
|---|---|
| Tunnistettu | Yritys täyttää ihanneasiakasprofiilin, ja yhteydenoton syy on kirjattu |
| Tapaaminen sovittu | Tapaamisen päivä on sovittu, mutta sitä ei ole pidetty |
| Tarve todettu | Tapaaminen on pidetty, ja asiakas on kertonut tarpeen, jonka voimme toimittaa |
| Tarjous lähetetty | Tarjous on lähetetty, ja vastauksen päivä on sovittu |
| Voitettu tai hävitty | Asiakas on tilannut tai kieltäytynyt. Hävityllä on syy. |

Esimerkki koskee keksittyä yritystä. Kirjoita omat vaiheesi oman myyntisi mukaan.

## Sovella omaan työhösi

* Mistä CRM:nne kertoo, mikä on kunkin kaupan seuraava askel?
* Onko kauppojen vaiheilla määritelmät, joista myyjät ovat samaa mieltä?
* Mitkä tiedot CRM:stänne puuttuvat useimmin?
* Miten suoramarkkinointikiellot näkyvät teillä?
* Mihin kenttiin tekoäly saa kirjoittaa, ja mistä näette sen kirjaukset?
