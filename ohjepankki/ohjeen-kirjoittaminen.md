# Ohjeen kirjoittaminen tekoälylle

Suunnittelupaikassa on neljä tasoa, jotka ohjaavat tekoälyä. Jokainen tieto kuuluu yhdelle tasolle. Hyvä ohje on lyhyt ja täsmällinen, ja se kasvaa käytön mukana.

## Neljä tasoa

| Taso | Paikka | Mitä siinä on | Muuttuu |
|---|---|---|---|
| 1 Työtapa | Suunnittelupaikan ohje (työpohja B) | Mitä paikassa tehdään, miten tekoäly toimii, milloin se lukee minkäkin tiedoston tai taidon, säännöt ja toimivalta | Harvoin |
| 2 Yritystiedot | Tiedosto (työpohja A) | Tarjooma, toimintaympäristö, USP:t eli syyt valita teidät ja asiakkaat lyhyesti | Kun yritys tai markkina muuttuu |
| 3 Menetelmä | Taito tai oma tiedosto | Yhden toistuvan tehtävän säännöt, kuten ihanneasiakasprofiili pistetasoineen tai signaalikartta | Kun tulos ei vastaa omaa arviotasi |
| 4 Työ | Työpaperi | Yhden työn tila, kuten pisteytetty lista tai myyntisuunnitelman luonnos. Katso [tyopaperit.md](tyopaperit.md). | Joka työkerralla |

Ohje viittaa tasoihin 2 ja 3, esimerkiksi "Lue yritystiedot ennen jokaista vastausta. Pisteytyksessä käytä ihanneasiakasprofiilia." Silloin tekoäly tietää, mitä lukea milloinkin.

Päivämäärät, hinnat ja kampanjat muuttuvat usein. Pidä ne omissa tiedostoissaan, joita päivität.

Projekteissa, skilleissä ja Gemeissä ohje on mukana jokaisessa keskustelussa. Jos palvelussasi ei ole niistä mitään, liitä työpohjat jokaisen keskustelun alkuun.

## Periaatteet

1. **Aloita valmiilla ja lisää käytön mukaan.** Työpohjan B säännöt riittävät alkuun. Lisää uusi sääntö, kun sama virhe toistuu tai kun yksikin virhe olisi vakava, kuten väärä hinta tai lupaus asiakkaalle.
2. **Yksi sääntö yhteen kohtaan.** Virke, jossa on monta sääntöä, jää helposti osittain noudattamatta.
3. **Kerro ensin, mitä tekoälyn pitää tehdä.** Ohje oikeaan suuntaan toimii yleensä paremmin kuin kielto. Kielto sopii rajaksi, jota ei saa ylittää, kuten keksityt luvut.
4. **Kirjoita täsmällisesti.** "Enintään viisi riviä" ohjaa paremmin kuin "lyhyesti".
5. **Pidä ohje lyhyenä.** Pitkässä ohjeessa yksittäinen sääntö jää helpommin huomiotta. Poista sääntö, joka ei muuta tekoälyn toimintaa.
6. **Poista ristiriidat.** Kun lisäät säännön, tarkista, ettei se kumoa aiempaa. Ristiriitaisista säännöistä tekoäly voi noudattaa kumpaa tahansa.
7. **Päätä, mistä tekoäly saa päättää.** Kirjoita ohjeeseen, mitä tekoäly tekee itse ja missä sen pitää kysyä sinulta. Esimerkiksi tekoäly kirjoittaa viestin, ja sinä päätät, lähteekö se.
8. **Kuvaa tehtävä ja tuloksen muoto.** Tuloksen muoto on esimerkiksi taulukko, kolmen virkkeen viesti tai numeroitu lista. Kun ohje ei nojaa yhden palvelun ominaisuuteen, se toimii myös toisessa palvelussa.

## Huono ja parempi sääntö

| Huono | Parempi |
|---|---|
| Ole tarkka lähteiden kanssa. | Merkitse jokaiseen lukuun lähde ja julkaisupäivä. |
| Kirjoita hyviä myyntiviestejä. | Kirjoita enintään kolmen virkkeen avaus: muutos, hyöty asiakkaalle ja seuraava askel. |

**Testaa sääntö:** pyydä samaa tehtävää ennen sääntöä ja sen jälkeen ja vertaa tuloksia. Jos tulos ei muuttunut, sääntö on turha tai epäselvä.

## Sovella omaan työhösi

* Mikä virhe toistuu tekoälyn vastauksissa? Kirjoita siitä yksi sääntö ja testaa se.
* Mitkä tiedot yrityksestänne pysyvät samoina kuukausia? Ne kuuluvat yritystietoihin.
* Mikä toistuva tehtävä tarvitsee omat sääntönsä? Siitä tehdään taito tai oma tiedosto.
* Missä kohdissa tekoälyn pitää kysyä sinulta ennen työtä?
* Jos suunnittelupaikkaa käyttää useampi ihminen, sopikaa, kuka ylläpitää ohjetta.
