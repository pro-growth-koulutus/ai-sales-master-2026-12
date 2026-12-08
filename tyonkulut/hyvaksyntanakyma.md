# Yhteinen näkymä ja hyväksyntä

Tämä tiedosto koskee kaikkia myynnin vaiheita. Kun tekoäly tekee asiakkaalle lähteviä luonnoksia säännöllisesti, ne tarvitsevat paikan, jossa myyjä näkee, hyväksyy, muokkaa tai hylkää ne. Paikka voi olla CRM:n tehtävälista, jaettu taulukko, sähköpostijärjestelmän luonnoskansio tai oma sivu. Tiedosto kertoo, mitä näkymän pitää tehdä, olipa väline mikä tahansa.

## Kaksi lajia näkymiä

| Laji | Mitä ihminen tekee | Esimerkki |
|---|---|---|
| Päätösnäkymä | Hyväksyy, muokkaa, hylkää tai kuittaa | Viestiluonnokset ja palaverimuistutukset |
| Lukunäkymä | Lukee ja korjaa tarvittaessa lähteeseen | Avoimet tarjoukset, valmistelupaperit, ajoraportin poikkeamat |

## Periaatteet

1. **Päätösnäkymään tulee vain asiakkaalle lähtevä.** Kirjaukset, pisteytykset ja poissulut tekoäly tekee itse, ja ne näkyvät ajoraportissa. Näkymä näyttää jokaisen luonnoksen perusteen: mikä muutos, mistä lähteestä ja miksi tämä ehdotus. Ilman perustetta myyjä ei voi arvioida luonnosta.
2. **Luonnos ei lähde ilman ihmistä.** Tekoäly kirjoittaa viestin luonnokseksi. Lähetys tapahtuu vasta, kun ihminen on hyväksynyt viestin. Mikään asiakkaalle näkyvä automaatio ei käynnisty pelkästä tekoälyn kirjoituksesta. Katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md).
3. **Hyväksynnän jälkeen mahdollisimman vähän käsityötä.** Tavoite on, että hyväksytty viesti siirtyy järjestelmään, joka lähettää sen. Kun hyväksynnän jälkeen pitää kopioida, osa jää helposti tekemättä. Pienellä määrällä kopiointi on silti hyväksyttävä aloitus.
4. **Lukunäkymää korjataan lähteessä.** Kun lukunäkymässä on virhe, korjaus tehdään tiedostoon tai järjestelmään, josta tieto tulee. Näkymään tehty korjaus katoaa seuraavassa päivityksessä.
5. **Hylkäys on tietoa.** Kirjaa hylkäyksen syy. Toistuva syy kertoo, mitä tekoälyn ohjeesta puuttuu. Katso [../ohjepankki/palaute-tekoalylle.md](../ohjepankki/palaute-tekoalylle.md).
6. **Vanha luonnos vanhenee.** Muutokseen perustuva viesti menettää arvonsa, jos se odottaa viikkoja. Näytä luonnoksen ikä, ja siirrä vanha luonnos arkistoon sovitun ajan jälkeen.
7. **Tieto kulkee sovitussa muodossa.** Kun tekoäly ja näkymä vaihtavat tietoa tiedoston kautta, sovi tiedoston kentät ja niiden merkitys. Silloin vian paikan näkee tiedostosta, ja näkymä näyttää vanhan tiedon vanhana eikä kaadu.
8. **Jokaisella luonnoksella on omistaja.** Monen käyttäjän näkymässä luonnoksen omistaa viestin lähettäjä tai asiakkuuden vastuumyyjä.

## Välineen valinta

| Väline | Sopii, kun | Rajoite |
|---|---|---|
| CRM:n tehtävät ja luonnokset | Myynti elää CRM:ssä | Tekoälyn pääsy CRM:ään vaatii liittimen |
| Sähköpostijärjestelmän luonnokset | Luonnokset ovat sähköposteja | Muut päätökset jäävät muualle |
| Jaettu taulukko | Pieni tiimi ja muutamia luonnoksia viikossa | Hyväksynnän jälkeen kopiointi käsin |
| Oma sivu | Kymmeniä luonnoksia päivässä ja monta käyttäjää | Rakentaminen ja ylläpito |

Tarkista oman välineesi ominaisuudet sen ohjeesta. Palveluiden automaatiot ja oikeudet vaihtelevat tilaustason mukaan.

Oma sivu kokoaa yhteen paikkaan luonnokset, jotka muuten olisivat monessa järjestelmässä. Hyväksytty viesti siirtyy sähköpostijärjestelmän jonoon, ja järjestelmä lähettää sen. Oma sivu kannattaa, kun luonnoksia tulee päivittäin kymmeniä ja käyttäjiä on monta.

## Tekoälylle

1. Kysy ensin, missä myyjä tekee työnsä nyt. Ehdota näkymäksi sitä välinettä, ellei luonnosmäärä tai käyttäjämäärä vaadi muuta.
2. Kirjoita jokaiseen luonnokseen peruste, lähde ja päivä.
3. Älä lähetä tai julkaise mitään itse äläkä poista tietoja. Älä rakenna automaatiota, joka lähettää viestin ilman ihmisen hyväksyntää.
4. Tuo näkymään vain asiakkaalle lähtevät luonnokset ja muistutukset. Muut tulokset kuuluvat ajoraporttiin.

## Kopioitava kehote

```
Lue repon tiedosto tyonkulut/hyvaksyntanakyma.md. Tekoäly tekee meille
[mitä luonnoksia], noin [montako] viikossa, ja niitä käsittelee [ketkä].
Kysy minulta, missä välineissä teemme työtä nyt ja mitä hyväksytylle
luonnokselle pitää tapahtua. Ehdota sitten näkymä ja kerro, miten
hyväksytty luonnos siirtyy eteenpäin.
```

## Sovella omaan työhösi

* Missä myyjänne tekevät päätöksensä nyt: CRM:ssä, sähköpostissa vai taulukossa?
* Mitä hyväksytylle luonnokselle pitää tapahtua, ja kuka sen nyt tekee käsin?
* Kenen nimissä viestit lähtevät?
