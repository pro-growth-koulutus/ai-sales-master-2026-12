# Tietolähteet ja liitännät: mihin dataan tekoäly voi nojata

Ennen kuin työnkulku automatisoidaan, selvitetään yrityksen tieto ja sen reitti tekoälylle. Kartoitus tehdään signaalikartan ja ihanneasiakasprofiilin jälkeen. Ne kertovat, mitä tietoa työnkulut tarvitsevat. Tämä tiedosto kertoo, mistä tieto löytyy ja miten se saadaan tekoälylle.

Keruun yksityiskohdat ovat tiedostossa [tiedonkeruu.md](tiedonkeruu.md). CRM:n käyttö on tiedostossa [crm-ja-tekoaly.md](crm-ja-tekoaly.md).

## Lähteet

| Lähde | Mitä se kertoo | Tyypillinen reitti tekoälylle |
|---|---|---|
| Oma CRM | Asiakkaat, kaupat, vaiheet, tapaamiset, avoimet tarjoukset ja kiellot | Liitin, raportti tiedostona tai CRM:n oma avustaja |
| Sähköposti ja kalenteri | Tapaamiset ja viestihistoria | Liitin |
| Taloushallinto ja laskutus | Myynti asiakkaittain ja ostetut tuotteet | Raportti tiedostona |
| Sähköpostimarkkinointi | Avaukset ja klikkaukset. Henkilötietoa. | Järjestelmän raportti tai automaatio |
| Verkkosivujen analytiikka ja kävijätunnistus | Mitkä yritykset katsoivat mitäkin sivuja | Palvelun raportti tai liitin |
| Kaupparekisteri ja YTJ (PRH:n avoin data) | Perustiedot, toimitusjohtaja ja rekisterimuutokset | Avoin rajapinta skriptillä tai yritystietopalvelu |
| Tilinpäätöstiedot | Liikevaihto ja henkilöstö | Kaupallinen yritystietopalvelu |
| Julkiset hankinnat (Hilma) | Hankintailmoitukset | Hakuvahti tai avoin rajapinta |
| Tilastokeskus | Toimialan ja alueen luvut | Avoin rajapinta |
| Yritysten verkkosivut ja tiedotteet | Uutiset, rekrytoinnit ja uudet tuotteet | Tekoälyn haku tai skripti |

## Neljä reittiä

| Reitti | Milloin | Huomioi |
|---|---|---|
| Liitin | Tekoäly tarvitsee tuoreen tiedon joka kerta, ja palvelussa on liitin järjestelmään | Liitin näkee sen, mitä kirjautunut käyttäjä näkee ja ylläpitäjä sallii. Rajaa kirjoitusoikeus. |
| Raportti tiedostona | Tieto tarvitaan harvoin, tai liitintä ei ole | Tiedosto on tilannekuva, joka vanhenee. |
| Rajapinta skriptillä | Avoin data, suuret määrät tai ajastus | Skripti tarvitsee ajopaikan ja ylläpitäjän. Noudata pyyntörajoja ja käyttöehtoja. |
| Järjestelmän oma avustaja | Järjestelmässä on oma tekoäly | Avustaja näkee vain oman järjestelmänsä tiedon. |

## Periaatteet

1. **Kartoita tarpeen mukaan.** Signaalikartan sarake Mistä näkyy ja profiilin kriteerit kertovat, mitä tietoa tarvitaan. Lähde, jota mikään työnkulku ei käytä, jää pois.
2. **Oma data ensin.** CRM ja laskutus kertovat, kuka jo ostaa ja mitä. Niillä rajataan nykyiset asiakkaat, avoimet tarjoukset ja kiellot pois uusasiakashankinnasta.
3. **Avoin rajapinta ennen sivujen lukemista.** Rajapinnan tieto on rakenteista ja päivättyä. Verkkosivun teksti muuttuu ilman ilmoitusta.
4. **Tarkista oikeudet ennen liittämistä.** Selvitä, mitä tietoa tekoälypalvelu saa käsitellä. Katso [../palveluopas.md](../palveluopas.md) ja [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).
5. **Kirjaa kartoitus työpaperiin.** Sama taulukko ohjaa myöhempiä työnkulkuja. Päivitä se, kun liitäntä lisätään tai poistuu.

## Tekoälylle

1. Lue ensin käyttäjän signaalikartta ja ihanneasiakasprofiili, jos ne ovat suunnittelupaikassa. Ne kertovat, mitä tietoa tarvitaan.
2. Haastattele yksi kysymys kerrallaan: mitä järjestelmiä yrityksessä on, mitä tietoa niissä on, kuka niitä ylläpitää ja onko tekoälypalvelussa liitin niihin.
3. Ehdota julkisia lähteitä signaalikartan ja profiilin tarpeiden mukaan taulukosta Lähteet.
4. Älä väitä liitintä olevan olemassa tarkistamatta sitä. Neuvo käyttäjää katsomaan palvelunsa liitinluettelo.
5. Kun lähde on henkilötason tietoa, kysy tiedoston tiedonkeruu.md kolme ehtoa.
6. Kirjoita tulos työpaperiin taulukkona: lähde, mitä se kertoo, mihin työnkulkuun, reitti, kuka ylläpitää ja tila (käytössä, mahdollinen tai puuttuu).

## Kopioitava kehote

```
Kartoita yritykseni tietolähteet ja liitännät tekoälyä varten. Lue repon
tiedostot tyonkulut/tietolahteet-ja-liitannat.md ja tyonkulut/tiedonkeruu.md
sekä signaalikarttani ja ihanneasiakasprofiilini, jos ne ovat suunnittelupaikassa.
Haastattele minua yksi kysymys kerrallaan. Kirjoita lopuksi työpaperi, jossa
on taulukko: lähde, mitä se kertoo, mihin työnkulkuun, reitti tekoälylle,
kuka ylläpitää ja tila. Ehdota, mistä yhdestä lähteestä kannattaa aloittaa,
ja perustele ehdotus.
```

## Sovella omaan työhösi

* Mitä järjestelmiä myyntinne käyttää nyt, ja onko tekoälypalvelussasi liitin niihin?
* Mikä signaalikartan tapahtuma ei vielä näy mistään lähteestä?
* Kuka yrityksessänne päättää, mitä tietoa tekoälypalveluun saa liittää?
