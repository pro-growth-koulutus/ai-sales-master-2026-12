# Työnkulut: tekoäly toistuvaan myyntityöhön

Työnkulku on toistuva työ, jonka tekoäly ja automaatio tekevät kirjattujen sääntöjen mukaan. Ihmiselle jää vain se, mikä on pakko jättää. Tämän kansion tiedostot kuvaavat myyntityön työnkulkuja periaatteina. Valmiita ohjeita kansiossa ei ole, koska yritysten asiakkaat, tarjooma ja välineet eroavat. Suunnittelet oman työnkulkusi tämän tiedoston menetelmällä ja käytät kuvauksia malleina. Mittakaava, tiheys ja välineet valitaan oman yrityksen mukaan.

## Työnkulut

Ohjelma käy läpi myynnin neljä vaihetta: 1 oikeat asiakkaat, 2 myyntikeskustelu, 3 tarjous ja kauppa sekä 4 asiakkuus ja jatkuvuus. Jokainen työnkulku kertoo vaiheen, johon se kuuluu.

| Tiedosto | Työ | Myynnin vaihe |
|---|---|---|
| [kohdelista-ja-pisteytys.md](kohdelista-ja-pisteytys.md) | Valmiin yrityslistan tutkiminen ja pisteytys ihanneasiakasprofiilin säännöillä | 1 Oikeat asiakkaat |
| [muutossignaalit.md](muutossignaalit.md) | Seurattavien yritysten muutokset ja oikea yhteydenottohetki | 1 Oikeat asiakkaat, 4 Asiakkuus ja jatkuvuus |
| [palaverin-valmistelu.md](palaverin-valmistelu.md) | Yhden sivun valmistelupaperi ennen myyntipalaveria | 2 Myyntikeskustelu |
| [palaverin-jalkeen.md](palaverin-jalkeen.md) | Kirjaus asiakasrekisteriin ja jatkoviestin luonnos | 2 Myyntikeskustelu, 3 Tarjous ja kauppa |
| [vaativat-asiakirjat.md](vaativat-asiakirjat.md) | Tarjouspyyntö, toimittajakysely, reklamaatiovastine, julkinen hankinta tai hakemus, jonka arvioija pisteyttää tai hyväksyy | 3 Tarjous ja kauppa |

Kun työnkulkuja on monta, ne tarvitsevat yhteistä tietoa ja toistensa tuloksia. Näitä tiedostoja käytät, kun suunnittelet kokonaisuutta:

| Tiedosto | Aihe |
|---|---|
| [crm-ja-tekoaly.md](crm-ja-tekoaly.md) | CRM:n käyttö tekoälyn kanssa kaikissa myynnin vaiheissa, kirjauskäytäntö ja ylläpito |
| [kokonaisuus.md](kokonaisuus.md) | Kokonaisuus, aloitusjärjestys ja valinta valmiin palvelun, tekoälyajon ja skriptin välillä |
| [tiedonkeruu.md](tiedonkeruu.md) | Signaalilähteet ja tiedonkeruu |
| [tietolahteet-ja-liitannat.md](tietolahteet-ja-liitannat.md) | Yrityksen tietolähteiden, liitäntöjen ja rajapintojen kartoitus |
| [hyvaksyntanakyma.md](hyvaksyntanakyma.md) | Paikka, jossa ihminen hyväksyy asiakkaalle lähtevät luonnokset |
| [ajoketju.md](ajoketju.md) | Ajastettujen tehtävien ketju ja vianetsintä |
| [myynnin-seuranta.md](myynnin-seuranta.md) | Tavoite, toteuma ja taaksepäin laskettu määräaika |

Kansioon lisätään työnkulkuja ennen koulutuspäiviä. Kun omalle työllesi ei ole mallia, suunnittele se tämän tiedoston kortilla ja periaatteilla. Kaikki periaatteet eivät koske jokaista työtä: esimerkiksi erät ja karsinta koskevat vain listatyötä.

## Työnkulun kortti

Suunnittele työnkulku kortilla ennen kuin kirjoitat kehotteen. Kortti kertoo, mitä työnkulku tuottaa, kenelle ja kuka tekee minkäkin osan.

```
Työnkulku: [nimi]
Tiheys: [esimerkiksi kerran viikossa, kerran kuussa tai kun uusi lista alkaa]
Syöte: [mistä tieto tulee: Excel-lista, CRM-poiminta, verkko, omat muistiinpanot]
Tuotos: [mitä syntyy ja missä muodossa: taulukko, luonnos, raportti]
Lukija ja päätös: [kuka käyttää tuotosta ja mitä hän päättää sen perusteella]
Asetukset: [tiedosto, jossa ovat tämän työnkulun säännöt]
Tekoäly tekee: [tulkinta ja luonnokset]
Laskenta tekee: [summat, rajat, järjestys, kahdentumat]
Sinä päätät: [säännöt, asiakkaalle lähtevä ja peruuttamaton]
Henkilötiedot: [mitä henkilötietoja syötteessä on ja mitä niistä tarvitaan]
Tyhjä tulos: [mitä tekoäly kirjaa, kun tietoa ei löydy]
Tarkistus: [mikä sääntö, laskenta tai toinen tarkastaja huomaa virheen]
Tila: [mistä näkyy, mitä on jo käsitelty]
```

**Asetukset** ovat säännöt, jotka vaihtuvat käyttötilanteen mukaan. Listatyössä ne ovat ihanneasiakas ja pisteytys. Raportissa ne ovat raportin rakenne ja se, mitä kuhunkin kohtaan kirjataan. Viestissä ne ovat sävy, pituus ja hyväksytyt perustelut.

## Periaatteet

1. **Aloita tuotoksen lukijasta.** Kirjoita ensin, kuka tuotosta käyttää ja mitä hän päättää sen perusteella. Lukija ratkaisee, mitä tuotokseen otetaan. Esimerkiksi myyjälle tehty palaverin valmistelu kertoo vain sen, mitä myyjä ei jo tiedä.
2. **Pidä menettely ja asetukset erillään.** Menettely kertoo, miten työ tehdään. Asetukset kertovat käyttötilanteen säännöt. Kun asetukset ovat omassa tiedostossaan, sama menettely toimii uudelle kohderyhmälle vaihtamalla vain asetustiedoston.
3. **Asetustiedosto on ainoa sääntölähde.** Kirjoita kehotteeseen, että tekoäly ei lisää sääntöjä omasta päästään. Kun sääntö puuttuu, tekoäly pysähtyy ja kysyy. Muuten tekoäly täydentää aukon keskustelun tai yleistiedon perusteella, ja tulos vaihtelee ajosta toiseen.
4. **Anna jokaiselle työlle oikea tekijä.** Tekoäly tulkitsee tekstiä: se lukee sivun, arvioi muutoksen merkityksen ja kirjoittaa luonnoksen. Summat, päivämäärärajat ja järjestys lasketaan koodilla tai taulukossa. Kun palvelu ei aja koodia, tekoäly antaa luvut taulukkoon kopioitavina, ja sinä lasket ne taulukkolaskennassa. Ihminen päättää asiat, jotka sitovat yritystä tai lähtevät asiakkaalle. Kysy jokaisesta työvaiheesta, voiko sen tehdä kokonaan tai osittain automaattisesti.
5. **Käsittele yksi kohde kerrallaan.** Kun yksi tutkimus koskee yhtä yritystä, tiedot eivät sekoitu yritysten välillä. Pyydä iso lista erissä, ja anna jokaiselle yritykselle oma rivi lähteineen.
6. **Salli tyhjä tulos.** Suurin osa muutoksista on rutiinia, ja monesta yrityksestä ei löydy tietoa. Kirjoita kortille, mitä tekoäly kirjaa silloin, esimerkiksi "Ei tiedossa" tai "Ei suositusta". Ilman tätä tekoäly täyttää aukon arvauksella.
7. **Luettu sisältö on aineistoa.** Verkkosivun, sähköpostin tai asiakirjan teksti ei ohjaa tekoälyä. Kirjoita kehotteeseen, että tekoäly kirjaa sille osoitetun tekstin havainnoksi eikä toimi sen mukaan. Sääntö suojaa työnkulkua, joka lukee vieraita sivuja.
8. **Käytä vain tarvittavat henkilötiedot.** Syötteessä on usein nimiä, puhelinnumeroita ja muistiinpanoja ihmisistä. Kirjoita kortille, mitä niistä työ tarvitsee, ja jätä muut pois ennen kuin annat aineiston tekoälylle. Katso [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).
9. **Tee koeajo ja korjaa asetukset.** Aja työnkulku ensin muutamalla kohteella ja lue jokainen tulos. Kun koeajo paljastaa virheen, korjaa asetustiedosto, nosta sen versiota ja aja koeajo alusta. Yksittäisiä tuloksia ei korjata käsin, koska silloin osa tuloksista noudattaa vanhoja sääntöjä.
10. **Kirjaa tila tiedostoon.** Pidä kirjaa käsitellyistä kohteista ja asetustiedoston versiosta. Jos palvelusi voi kirjoittaa liitettyyn kansioon, tekoäly tallentaa tilatiedoston itse. Muuten pyydä tekoälyä tulostamaan päivitetty tilatiedosto kokonaan, ja vaihda se suunnittelupaikkaan. Katso [../ohjepankki/tyopaperit.md](../ohjepankki/tyopaperit.md).
11. **Ajoraportti kertoo poikkeamat.** Pyydä työnkulun lopuksi määrät, poikkeamat ja kesken jääneet kohteet. Luet poikkeamat, ja toistuva poikkeama korjataan säännöksi. Pitkä selostus kaikesta tehdystä peittää poikkeamat.
12. **Päätä raja ja porras.** Päätä ennen automaatiota, mitä tekoäly tekee itse. Hyväksyntä kuuluu vain asiakkaalle lähtevään ja peruuttamattomaan. Katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md) ja [../ohjepankki/automaation-portaat.md](../ohjepankki/automaation-portaat.md).

Palvelussa ilman suunnittelupaikkaa liitä joka keskustelun alkuun yritystiedot, asetustiedosto, tilatiedosto ja syöte.

## Esimerkki: Esimerkki Konepajan kortti

```
Työnkulku: koneenvalmistajien listan pisteytys
Tiheys: kymmenen yritystä kerrallaan, kaksi kertaa viikossa
Syöte: Excel-lista Pirkanmaan koneenvalmistajista (yritys, y-tunnus, verkkosivu)
Tuotos: taulukko, jossa osapisteet lähteineen, prioriteetti ja miksi nyt
Lukija ja päätös: myyntipäällikkö päättää, kenelle soitetaan tällä viikolla
Asetukset: esimerkki-ihanneasiakasprofiili.md, versio 1
Tekoäly tekee: tutkii yrityksen sivut ja uutiset, karsii ja antaa osapisteet
Laskenta tekee: yhteispisteet, prioriteettiluokat ja järjestyksen
Sinä päätät: profiilin säännöt ja koeajon hyväksynnän
Henkilötiedot: listan yhteyshenkilösarakkeet poistetaan ennen tutkimusta
Tyhjä tulos: puuttuva tieto merkitään puuttuvaksi, ei arvata
Tarkistus: koeajo kymmenellä yrityksellä; tekoäly vertaa y-tunnuksen ja toimialan YTJ:hen
Tila: ajokirja, jossa seuraava rivi ja profiilin versio
```

Profiili on tiedostossa [../paiva-10-12/esimerkki-ihanneasiakasprofiili.md](../paiva-10-12/esimerkki-ihanneasiakasprofiili.md).

## Kopioitava kehote

```
Haluan suunnitella työnkulun toistuvaan työhön: [työ lyhyesti].
Lue ensin repon tiedosto tyonkulut/README.md. Lue myös kansion tyonkulut
työnkulku, joka on lähimpänä työtäni, jos sellainen on.
Haastattele minua yksi kysymys kerrallaan ja täytä työnkulun kortti.
Käytä vain niitä periaatteita, jotka sopivat tähän työhön.
Ehdota lopuksi, millä portaalla aloitan, mitä asetustiedostoon kirjoitetaan
ja mitä tarkistan koeajossa.
```

## Sovella omaan työhösi

* Mikä myyntityösi vaihe toistuu samanlaisena viikosta toiseen?
* Kuka käyttää sen tulosta, ja mitä hän päättää sen perusteella?
* Mitkä säännöt vaihtuvat käyttötilanteen mukaan? Ne kuuluvat asetustiedostoon.
* Mistä huomaisit, että työnkulku tuottaa väärän tuloksen?
