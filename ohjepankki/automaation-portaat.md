# Automaation portaat: keskustelusta toistettavaksi työnkuluksi

Sama työ voidaan tehdä kolmella portaalla. Porras valitaan sen mukaan, kuinka usein työ toistuu ja mitä virhe maksaa. Moni jää ensimmäiselle portaalle, vaikka sama työ toistuu joka viikko.

## Kolme porrasta

| Porras | Mitä se on | Milloin |
|---|---|---|
| 1 Keskustelu | Kirjoitat pyynnön itse joka kerta | Työ tehdään kerran tai harvoin |
| 2 Työkalu | Kehote tiedostona, taito tai skripti, jota tekoäly käyttää uudelleen | Sama työ toistuu, ja tuloksen pitää olla samanmuotoinen joka kerta |
| 3 Automaatio | Ajastettu tehtävä tai agentti tekee työn ilman sinun käynnistystäsi | Työ toistuu säännöllisesti, sääntö on selvä ja toimivallan raja on päätetty |

Copilotissa portaat 1 ja 2 tehdään Copilot Chatin projektissa, joka ei kuluta Copilot-krediittejä. Katso palveluoppaan luku [Copilot-krediittien säästäminen](../palveluopas.md#copilot-krediittien-säästäminen).

## Periaatteet

1. **Siirry seuraavalle portaalle vasta, kun edellinen toimii.** Automaatio toistaa myös virheet. Kun työkalu tuottaa oikean tuloksen useamman kerran, se on valmis ajastettavaksi.
2. **Työkalussa on tehtävä, tarvittavat tiedot, tuloksen muoto ja tarkistus.** Merkitse kohdat, jotka vaihtuvat joka kerta. Katso [ohjeen-kirjoittaminen.md](ohjeen-kirjoittaminen.md).
3. **Tallenna säännöt tiedostoon.** Kun kriteerit ovat tiedostossa, jokainen ajo tekee saman. Esimerkiksi pisteytys pysyy samana, kun ihanneasiakasprofiili on tiedostossa. Malli on tiedostossa [../paiva-10-12/esimerkki-ihanneasiakasprofiili.md](../paiva-10-12/esimerkki-ihanneasiakasprofiili.md).
4. **Päätä toimivallan raja ennen kolmatta porrasta.** Katso [toimivallan-raja.md](toimivallan-raja.md).
5. **Automaatio raportoi poikkeamat.** Pyydä ajoa kirjoittamaan tulos listaan tai tiedostoon ja kertomaan muutokset edelliseen ajoon sekä tapaukset, jotka eivät sopineet sääntöihin. Sinä luet poikkeamat. Toistuva poikkeama korjataan säännöksi.
6. **Aloita ajastetusta tehtävästä.** Ajastettu tehtävä ajaa saman kehotteen aikataululla. Se on helpoin automaatio, ja se löytyy kaikista neljästä palvelusta.
7. **Liitä oma data vasta, kun tarvitset sitä.** Liitin hakee tietoa esimerkiksi CRM:stä, sähköpostista tai tiedostoista. Tarkista ennen liittämistä, mitä tietoa tekoäly saa käyttää. Katso [tietosuoja.md](tietosuoja.md).
8. **Aja tuttu esimerkki uudelleen, kun palvelu päivittyy.** Vertaa tulosta aiempaan. Näin huomaat, jos sama kehote alkaa tuottaa eri tuloksen.

## Ajastettu tehtävä palveluittain

| Palvelu | Mistä löytyy |
|---|---|
| Claude | Vasemman sivupalkin Scheduled. Maksullisilla tasoilla. |
| ChatGPT | Vasemman sivupalkin Scheduled, tai pyydä keskustelussa ajastamaan tehtävä. |
| Copilot | Coworkin ajastukset ja automaatiot, tai Copilot Chatin vastauksen alla ••• → Schedule this prompt. Ajastukset vaativat Microsoft 365 Copilot -lisenssin. |
| Gemini | Settings and help → Scheduled actions, tai pyydä keskustelussa. Aktiivisia ajastuksia voi olla enintään 10. |

Valikot muuttuvat usein. Tarkemmat tiedot ovat palveluoppaassa [../palveluopas.md](../palveluopas.md), ja oma tekoälysi osaa neuvoa oman palvelunsa asetuksissa.

## Kopioitava kehote

```
Tee tästä keskustelusta toistettava kehote. Kirjoita siihen tehtävä,
tarvittavat tiedot, tuloksen muoto ja tarkistus. Merkitse hakasulkeisiin
kohdat, jotka vaihtuvat joka kerta. Kerro lopuksi, mitkä vaiheet voi
automatisoida kokonaan ja mitä pitää päättää ennen ajastusta.
```

## Sovella omaan työhösi

* Mikä työvaiheesi toistuu joka viikko? Millä portaalla se on nyt?
* Mikä tieto pitäisi tallentaa tiedostoon, jotta tulos olisi sama joka kerta?
* Mitä pitää päättää, ennen kuin työvaiheen voi ajastaa?
