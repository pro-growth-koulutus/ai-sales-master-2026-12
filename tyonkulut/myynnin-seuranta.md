# Myynnin seuranta ja ennuste

Tämä tiedosto koskee kaikkia myynnin vaiheita. Seuranta kertoo, ollaanko tavoitteessa ja mitä pitää tehdä nyt, jotta tavoite saavutetaan. Data tulee asiakasrekisteristä, laskenta tehdään taulukossa tai koodilla, ja tekoäly tulkitsee poikkeamat.

Myyntisuunnitelman tavoitteet ja niiden seuranta ovat tutkinnon dokumentissa 2. Katso [../tutkinto/myyntisuunnitelma.md](../tutkinto/myyntisuunnitelma.md).

## Mitä seuranta näyttää

| Kohta | Kysymys | Lähde |
|---|---|---|
| Tavoite ja toteuma | Montako kauppaa tai euroa on nyt verrattuna tavoitteeseen? | CRM ja oma tavoite |
| Avoimet kaupat | Riittävätkö avoimet kaupat tavoitteeseen, kun ne kerrotaan toteutuneella voittoprosentilla? | CRM:n avoimet kaupat ja aiemmat voitetut ja hävityt |
| Vaiheiden kestot | Kauanko kauppa viipyy kussakin vaiheessa? | CRM:n vaihehistoria |
| Taaksepäin laskettu määräaika | Mikä on viimeinen päivä sopia palaveri, kun kaupan pitää syntyä ennen määräaikaa? | Määräaika ja vaiheiden kestot |
| Viikon toimet | Montako yhteydenottoa ja tapaamista tehtiin, ja mitä ensi viikolle suunnitellaan? | CRM ja sähköpostijärjestelmä |

## Periaatteet

1. **Seuranta johtaa toimeen.** Näytä vain luvut, joista seuraa päätös: kenelle soitetaan, mihin kampanjaan panostetaan ja mikä tuote tai palvelu tarvitsee lisää myyntiä.
2. **Ennuste avoimista kaupoista.** Tavoitteesta puuttuva määrä verrataan avoimiin kauppoihin kerrottuna toteutuneella voittoprosentilla. Kun tulos jää alle tavoitteen, tarvitaan uusia kauppoja, ja määräaika kertoo, milloin ne pitää aloittaa.
3. **Laske taaksepäin määräajasta.** Kun myynnillä on määräaika, kuten kvartaalin loppu, kampanjan loppu tai toimituksen alku, vaiheiden kestot kertovat, milloin viimeinen palaveri pitää sopia.
4. **Ilman historiaa käytä omaa arviota.** Kun CRM:ssä ei ole vaihehistoriaa tai toteutuneita kauppoja on vähän, kysy myyjän arvio kestoista ja voittoprosentista. Merkitse se oletukseksi, ja vaihda omiin lukuihin, kun niitä kertyy.
5. **Pieni otos ei ole ennuste.** Kun toteutuneita kauppoja on alle viisi, kesto tai osuus vaihtelee sattumalta. Kerro otoksen koko luvun vieressä.
6. **Laskenta taulukolle tai koodille.** Summat, osuudet ja kestot lasketaan taulukossa tai koodilla, jotta sama data antaa saman tuloksen. Tekoäly tulkitsee poikkeamat ja ehdottaa toimia.
7. **Määrittele mittari kerran.** Sovi, mikä CRM:n vaihe tarkoittaa esimerkiksi sovittua tapaamista, tarjousta tai tilausta. Kun määritelmä muuttuu, vanhat luvut eivät ole vertailukelpoisia.
8. **Seurataan myyntiä, ei myyjiä.** Seuranta tehdään yrityksen, tiimin, tuotteen tai asiakasryhmän tasolla. Myyjiä ei vertailla eikä järjestetä. Katso [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).
9. **Kirjaus palaa laskentaan.** Kun myyjä kirjaa tavoitteen, määräajan tai viikon suunnitelman, se tallentuu paikkaan, josta laskenta lukee sen seuraavalla kerralla.

Kun tuotteita ja myyjiä on monta, seuranta kannattaa rakentaa CRM:n raporttiin tai omaan näkymään, jonka luvut päivittyvät automaattisesti. Pienemmässä myynnissä sama onnistuu taulukolla, johon viedään CRM:n raportti kerran viikossa.

## Tekoälylle

1. Pyydä ensin CRM-raportin sarakeotsikot ja muutama esimerkkirivi. Kerro sitten, mitkä sarakkeet tarvitset.
2. Käsittele raportti tiedoston crm-ja-tekoaly.md luvun CRM:n lukeminen mukaan: pyydä vienti ilman henkilöiden nimiä, äläkä analysoi nimiä sisältävää aineistoa. Älä vertaile tai järjestä myyjiä.
3. Laske koodilla. Kun et voi ajaa koodia, anna taulukkokaavat käyttäjän sarakkeiden mukaan.
4. Kerro jokaisen luvun otoksen koko. Kun historiaa ei ole, kysy käyttäjän arvio ja merkitse se oletukseksi.
5. Erota data ja oma päättelysi. Ehdota toimea, ja kerro, mihin lukuun se perustuu.

## Kopioitava kehote

```
Lue repon tiedosto tyonkulut/myynnin-seuranta.md. Tavoitteemme on [tavoite]
[määräaikaan] mennessä. Liitän CRM:n raportin ilman henkilöiden nimiä.
Kysy ensin, mitkä sarakkeet ovat mitäkin. Laske sitten toteuma, avoimien
kauppojen odotusarvo toteutuneella voittoprosentilla, vaiheiden kestot
otoskokoineen ja viimeinen päivä, jolloin palaveri pitää sopia. Kerro,
ollaanko tavoitteessa, ja ehdota enintään kolme tointa ensi viikolle.
```

## Sovella omaan työhösi

* Mihin määräaikaan teidän myyntinne tähtää: kampanjaan, kvartaaliin vai toimitukseen?
* Mitkä CRM:n vaiheet kertovat, että kauppa etenee?
* Kuka päättää toimista, kun seuranta näyttää tavoitteen jäävän toteutumatta?
