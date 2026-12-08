# Myynnin automaatiokokonaisuus: rakenne ja aloitusjärjestys

Yksittäiset työnkulut toimivat keskustelussa ja ajastettuina tehtävinä. Kun niitä on monta, ne alkavat tarvita samaa tietoa ja toistensa tuloksia. Silloin ne kannattaa suunnitella kokonaisuutena, jossa tieto kerätään, tulkitaan ja tuodaan ihmisen päätettäväksi säännöllisesti samalla tavalla.

Tämä tiedosto kuvaa, miten kokonaisuus rakentuu ja missä järjestyksessä sitä kannattaa rakentaa. Useimmille pk-yrityksille riittää muutama valmis automaatio ja yksi tai kaksi ajastettua tekoälytehtävää.

## Kolme tekijää

| Tekijä | Tekee | Miksi raja on siinä |
|---|---|---|
| Valmis palvelu tai skripti | Hakee tiedon, yhdistää, laskee, muistaa jo nähdyn ja ajastaa | Työ on toistuvaa ja suurta, ja sen pitää olla halpaa ja tarkistettavaa |
| Tekoäly | Tulkitsee muutoksen, valitsee sopivan tarjooman, kirjoittaa luonnoksen ja tiivistää yrityksen tilanteen | Tulkinta vaatii kieltä ja harkintaa, eikä sääntölista kata kaikkia tapauksia |
| Ihminen | Hyväksyy asiakkaalle lähtevät viestit, soittaa ja kertoo puhelun tuloksen, jonka tekoäly kirjaa | Asiakkaalle lähtevä viesti ja puhelu kuuluvat ihmiselle |

Tekijän valinta ja automaation portaat ovat eri asioita. Portaat kertovat, kuinka pitkälle yksi työnkulku on automatisoitu: keskustelu, työkalu vai ajastettu tehtävä. Tekijä kertoo, kuka työn osan tekee. Katso [../ohjepankki/automaation-portaat.md](../ohjepankki/automaation-portaat.md).

## Aloitusjärjestys pienessä yrityksessä

1. **CRM kuntoon ensin.** Jokainen myöhempi vaihe nojaa siihen, että yritykset, kaupat ja tapaamiset on kirjattu. Muutos, jota ei voi yhdistää asiakasrekisterin yritykseen, jää käyttämättä. CRM voi olla myös hyvin pidetty taulukko.
2. **Yksi työnkulku keskustelussa.** Kokeile ensin yhtä työnkulkua keskustelussa, esimerkiksi palaverin valmistelua tai muutossignaaleja. Katso kansion [README.md](README.md).
3. **Yksi signaali valmiilla palvelulla.** Kun työnkulku toimii, ota käyttöön yksi lähde, jolla on suora yhteys myyntiin. Moni CRM ja sähköpostijärjestelmä tekee esimerkiksi kampanjan klikkaajasta soittotehtävän ilman koodia. Tarkista ominaisuus oman palvelusi ohjeesta.
4. **Toistuva työ ajastetuksi tekoälytehtäväksi.** Kun sama pyyntö toistuu joka viikko, siitä tehdään kirjallinen ohje ja ajastettu tehtävä. Katso [ajoketju.md](ajoketju.md).
5. **Koodi vasta, kun valmis palvelu loppuu ja ylläpitäjä on olemassa.** Koodia tarvitaan, kun yhdistetään monta lähdettä, muistetaan jo nähdyt tapahtumat tai seurataan jatkuvasti suurta joukkoa verkkosivuja. Tekoäly voi kirjoittaa skriptin, mutta sen ajaminen ja ylläpito vaativat koneen, ajastuksen ja ihmisen, joka lukee lokin.

## Valmis palvelu, tekoälytehtävä vai skripti

| Tarve | Valmis palvelu | Tekoälytehtävä | Skripti |
|---|---|---|---|
| Kenelle kampanjan klikkaajista soitetaan | CRM:n tai sähköpostijärjestelmän automaatio | Tiivistää klikkaajan yrityksen tilanteen | Harvoin tarpeen |
| Mitkä yritykset kävivät omilla sivuilla | Kävijätunnistuspalvelu | Arvioi, kannattaako ottaa yhteyttä | Harvoin tarpeen |
| Valmiin yrityslistan pisteytys kerran | | Erissä, katso [kohdelista-ja-pisteytys.md](kohdelista-ja-pisteytys.md) | Harvoin tarpeen |
| Asiakkaiden rekisterimuutokset jatkuvasti | Kaupallinen yritystietopalvelu | Tulkitsee muutoksen merkityksen | Satojen yritysten seuranta avoimesta datasta |
| Asiakkaiden uutiset ja julkaisut jatkuvasti | Uutishälytykset ja hakuvahdit | Muutamien kymmenien yritysten viikkohaku | Satojen sivustojen päivittäinen seuranta |
| Viestiluonnos ja valmistelupaperi | | Kyllä | |

Kertaluonteinen työ, kuten listan pisteytys, tehdään tekoälyllä erissä. Jatkuva seuranta tehdään valmiilla palvelulla tai skriptillä, koska se toistuu joka päivä samalle joukolle.

Henkilötason signaalit, kuten klikkaukset, ovat henkilötietoa. Niiden käytön ehdot ovat tiedostossa [tiedonkeruu.md](tiedonkeruu.md).

## Esimerkki: laaja kokonaisuus ja milloin se kannattaa

Kuvitellaan teknisen tukkukaupan Esimerkki Tukku, jolla on tuhansia asiakasyrityksiä ja kolme myyjää. Sen kokonaisuus voisi olla tällainen:

* **Tiedonkeruu:** skripti hakee joka yö muutokset kaupparekisteristä, yritysten verkkosivuilta, verkkokäynneistä, sähköpostikampanjoista, CRM:stä ja kalentereista. Katso [tiedonkeruu.md](tiedonkeruu.md).
* **Tulkinta:** ajastettu tekoälytehtävä kirjoittaa yhteydenoton syyt ja viestiluonnokset ja kirjaa ne CRM:ään.
* **Päätös:** myyjät hyväksyvät luonnokset yhteisessä näkymässä. Katso [hyvaksyntanakyma.md](hyvaksyntanakyma.md).
* **Seuranta:** CRM:n raportti näyttää tavoitteen ja toteuman. Katso [myynnin-seuranta.md](myynnin-seuranta.md).

Tällainen kokonaisuus vaatii ohjelmointia osaavan ylläpitäjän ja koneen, joka on päällä ympäri vuorokauden. Se kannattaa, kun yhteydenottoja ja luonnoksia syntyy päivittäin kymmeniä. Pienemmällä määrällä sama hyöty saadaan valmiilla palveluilla ja muutamalla ajastetulla tehtävällä.

## Periaatteet

1. **Rakenna tarpeesta, älä mallista.** Kysy ensin, mikä päätös myynnissänne on vaikein tai hitain. Kokonaisuuden osa on hyödyllinen vain, jos se nopeuttaa tai parantaa jotain päätöstä.
2. **Käytä ensin sitä, mitä teillä jo on.** CRM:n ja sähköpostijärjestelmän omat automaatiot ovat usein riittäviä, ja niitä ylläpitää toimittaja.
3. **Raskas työ palvelulle tai skriptille, harkinta tekoälylle.** Kun tekoäly hakee tietoa yritys kerrallaan jatkuvasti, työ on hidasta ja kuluttaa palvelun käyttörajaa.
4. **Ihminen päättää kaikesta, mikä näkyy asiakkaalle.** Tekoäly ei lähetä mitään itse, eikä mikään asiakkaalle näkyvä automaatio käynnisty pelkästä tekoälyn kirjoituksesta. Katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md).
5. **Jokaisella osalla on ylläpitäjä.** Automaatio, jota kukaan ei seuraa, tuottaa vanhaa tietoa tai pysähtyy hiljaa. Päätä ennen rakentamista, kuka lukee virheet.

## Tekoälylle

1. Älä ehdota laajaa kokonaisuutta käyttäjän malliksi. Aloita käyttäjän nykyisistä välineistä ja myynnin vaikeimmasta päätöksestä.
2. Kun käyttäjä pyytää laajaa kokonaisuutta, kerro, mitä se edellyttää: luonnosten määrä, ylläpitäjä, kone ja ajastus. Kysy sitten signaalien määrä viikossa ja kuka ylläpitäisi. Ehdota ensimmäiseksi askeleeksi yhtä työnkulkua käyttäjän nykyisillä välineillä.
3. Ehdota ensin käyttäjän nykyisen järjestelmän automaatiota tai valmista palvelua. Ehdota skriptiä vasta, kun käyttäjä on vahvistanut, että joku pystyy ajamaan ja ylläpitämään sitä.
4. Kysy käyttäjän palvelu ja sen taso ennen kuin kerrot, mitä palvelu osaa. Kehota tarkistamaan ominaisuus palvelun ohjeesta, äläkä lupaa sitä.
5. Älä suosittele nimettyä kaupallista palvelua ilman perustetta. Kerro, millaista palvelua tarve vaatii, ja anna käyttäjän valita.

## Kopioitava kehote

```
Lue repon tiedosto tyonkulut/kokonaisuus.md ja yritystietoni. Haastattele minua
yksi kysymys kerrallaan: mitä välineitä myynnissämme on nyt (CRM, sähköposti,
verkkosivut, kalenteri), mikä myynnin päätös on vaikein tai hitain, montako
yhteydenottoa teemme viikossa ja kuka ylläpitäisi automaatiota. Ehdota sitten
kolme ensimmäistä askelta. Kerro jokaisesta, tehdäänkö se valmiilla palvelulla,
tekoälytehtävällä vai skriptillä, ja miksi.
```

## Sovella omaan työhösi

* Mikä myynnin päätös vie teillä eniten aikaa tai jää tekemättä?
* Mitä automaatioita CRM:ssänne ja sähköpostijärjestelmässänne on jo, ja käytättekö niitä?
* Kuka lukisi automaation virheet?
