# Palaverin jälkeen: kirjaus ja jatkoviesti

Myynnin vaiheet 2 ja 3: myyntikeskustelu sekä tarjous ja kauppa. Työnkulku muuttaa myyjän kertomuksen palaverista kirjaukseksi ja tarvittaessa jatkoviestin luonnokseksi. Viesti tarkistetaan ennen kuin myyjä lähettää sen itse. Tarjouksen sisältö ei kuulu tähän työnkulkuun.

## Työnkulun kortti

```
Tiheys: jokaisen palaverin jälkeen ja kun asiakas perui palaverin tai ei tullut siihen
Syöte: myyjän kertomus palaverista, yrityksen perustiedot ja aiempi lähetetty viesti
Tuotos: kirjaus, myyntivaihe ja viestiluonnos
Lukija ja päätös: asiakas lukee viestin; myyjä hyväksyy viestin ja lähettää sen
Asetukset: viestimallit tilanteittain, hyväksytyt tekstipalat, kirjauksen muoto, myyntivaiheet ja tarkistuslista
Tekoäly tekee: tunnistaa tilanteen, kirjoittaa kirjauksen ja luonnoksen ja tarkistaa sen
Laskenta tekee: päivämäärät
Sinä päätät: viestin lähettämisen
Henkilötiedot: vain palaveriin osallistuneiden nimet ja roolit
Tyhjä tulos: kun viestiä ei tarvita, tuotos on pelkkä kirjaus
Tarkistus: tarkistuslista ja tarvittaessa toinen tarkastaja
Tila: kirjaus asiakasrekisterissä, Excelissä tai sähköpostikansiossa
```

Kirjaus on teksti, jonka liität asiakasrekisteriin. Ilman asiakasrekisteriä liitä se Excelin asiakasriville tai tallenna se sähköpostikansioon yrityksen nimellä.

## Asetukset

| Osa | Mitä siinä on |
|---|---|
| Viestimallit | Yksi malli tilannetta kohden, mieluiten oma aiemmin lähetetty viesti |
| Hyväksytyt tekstipalat | Kappaleet, joita käytätte sellaisinaan, kuten tarjooman tiivis kuvaus |
| Kirjauksen muoto | Mitä kirjaukseen merkitään ja missä järjestyksessä |
| Myyntivaiheet | Mikä ehto täyttyy, kun kauppa siirtyy seuraavaan vaiheeseen |
| Tarkistuslista | Säännöt, joita jokaisen viestin pitää noudattaa, ja niiden rikkomuksia esimerkkeinä |

## Ensimmäinen kerta ilman asetuksia

Ilman malleja jatkoviesti kirjoitetaan tiedoston [../ohjepankki/myyntiviesti.md](../ohjepankki/myyntiviesti.md) periaatteilla 3, 4, 6 ja 9. Sen kolmen virkkeen runko on tarkoitettu ensimmäiseen yhteydenottoon, joten jatkoviesti ei noudata sitä. Ensimmäinen tarkistuslista kootaan saman tiedoston periaatteista. Kun olet lähettänyt viestin, tallenna se ensimmäiseksi viestimalliksi.

```
Haluan rakentaa asetukset palaverin jälkeiseen työhön. Lue repon tiedosto
tyonkulut/palaverin-jalkeen.md ja ohjepankki/myyntiviesti.md. Liitän
aiemmin lähettämiäni viestejä. Haastattele minua yksi kysymys kerrallaan:
mitkä kappaleet toistuvat viesteissäni, mitä kirjaan palaverista ja milloin
kauppa siirtyy seuraavaan vaiheeseen. Kirjoita sitten viestimallit,
tekstipalat, kirjauksen muoto, myyntivaiheet ja tarkistuslista luonnoksina.
```

## Tilanne ratkaisee toimenpiteen

| Tilanne | Toimenpide |
|---|---|
| Palaveri pidettiin, ja asiakas pyysi lisätietoa | Kirjaus, jatkoviesti ja pyydetty materiaali |
| Palaveri pidettiin, ja asiakas pyysi tarjouksen | Kirjaus ja lyhyt vahvistus siitä, mitä ja milloin sovittiin. Tarjouksen sisältöä ei kirjoiteta viestiin. |
| Palaveri pidettiin, eikä mitään pyydetty | Kirjaus; viesti vain, jos myyjä pyytää |
| Asiakas ei tullut palaveriin | Kirjaus ja viesti, jossa ehdotetaan uutta aikaa |
| Asiakas perui tai siirsi palaverin | Vastaus asiakkaan viestiin samassa ketjussa |
| Tilanne muuttui puhelimessa | Kirjauksen päivitys ilman viestiä |

## Periaatteet

1. **Myyjän kertomus on ainoa lähde.** Vain myyjä tietää, mitä asiakas sanoi ja mitä sovittiin. Yrityksen perustiedoista otetaan vain nimi, toimiala ja muut tosiasiat yrityksestä. Aiemman valmistelun ehdotukset eivät siirry viestiin, ellei kertomus mainitse niitä.
2. **Sovittu säilyy täsmälleen.** Viesti kirjoitetaan omin sanoin, mutta sovitut päivät, määrät ja toimenpiteet säilyvät täsmälleen kertomuksen mukaisina. Viesti ei lupaa päivää, sisältöä tai hintaa, jota kertomuksessa ei ole. Katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md).
3. **Kirjaa ensin.** Kirjaus tehdään joka kerta: osallistujat, tilanne ja sovittu jatko. Kun samasta tapahtumasta on jo kirjaus, liitä se mukaan, ja tekoäly päivittää sen.
4. **Myyntivaihe vaihtuu määritelmän mukaan.** Tekoäly vaihtaa vaiheen, kun määritelmän ehto täyttyy, ja kirjaa ehdon. Kun kertomus ei osu yhteenkään määritelmään, tekoäly kysyy.
5. **Oma aiempi viesti on paras malli.** Liitä keskusteluun saman tilanteen viesti, jonka olet aiemmin lähettänyt. Olet jo hyväksynyt sen, joten uusi viesti rakennetaan sen päälle ja vain tilanteen tiedot muutetaan.
6. **Hyväksytyt tekstipalat pysyvät sellaisinaan.** Kappale, joka on hyväksytty, käytetään sanasta sanaan. Tekoäly merkitsee jokaisen uuden tai muutetun lauseen, ja myyjä tarkistaa vain ne. Hyväksytty uusi kappale lisätään tekstipaloihin.
7. **Asiakkaan torjuma asia jää pois.** Viesti muistuttaa palaverin aiheista, joista asiakas kiinnostui. Se ei perustele niitä uudelleen. Kun palaveri meni hyvin, viesti selittää vähemmän.
8. **Lopetus jättää päätöksen asiakkaalle.** Viesti ei luo keinotekoista kiirettä. Asiakas voi edetä heti tai myöhemmin, ja viesti kertoo molemmat mahdollisuudet. Kun jatkosta on jo sovittu, viesti ei kysy sitä uudelleen.
9. **Ajat tulevat myyjältä.** Kun viesti ehdottaa palaverille aikoja, myyjä antaa vapaat ajat tai tekoäly tarkistaa ne kalenterista. Kun aikoja ei ole annettu, viesti pyytää asiakasta ehdottamaan aikaa.
10. **Tarkista virheen hinnan mukaan.** Tekoäly käy jokaisen viestin läpi tarkistuslistaa vasten. Kun viesti on pitkä tai siinä on liite, toinen tarkastaja lukee sen uudessa keskustelussa ilman kirjoittajan perusteluja. Katso [../ohjepankki/toinen-tarkastaja.md](../ohjepankki/toinen-tarkastaja.md).
11. **Luonnos jää lähettämättä.** Tekoäly tekee luonnoksen, ja myyjä lähettää. Korjaus tehdään olemassa olevaan luonnokseen: nimetty kohta muuttuu, ja muu teksti säilyy sanasta sanaan.
12. **Yksityiselämä jää pois.** Poissaolon henkilökohtainen syy, perhe tai terveys ei kuulu kirjaukseen eikä viestiin, vaikka asiakas olisi kertonut niistä. Katso [../ohjepankki/tietosuoja.md](../ohjepankki/tietosuoja.md).
13. **Tarkistuslista kasvaa virheistä.** Kun lähetetystä tai hylätystä viestistä löytyy virhe, kirjaa sääntö tarkistuslistaan ja virhe sen esimerkiksi. Sama virhe ei silloin toistu seuraavassa viestissä.

## Kolme porrasta

| Porras | Miltä se näyttää |
|---|---|
| 1 Keskustelu | Kerrot palaverista ja pyydät jatkoviestin. |
| 2 Työkalu | Asetukset tiedostoina ja alla oleva kehote. Tekoäly kirjoittaa kirjauksen ja luonnoksen. |
| 3 Automaatio | Palaverin muistiinpanoista tai tallenteen yhteenvedosta syntyy kirjaus ja luonnos automaattisesti. Lähetys on aina myyjän. Tallentamisesta sovitaan osallistujien kanssa. |

## Kehote

```
Lue asetukset [tiedostot tai "ei asetuksia"]: viestimallit, tekstipalat,
kirjauksen muoto, myyntivaiheet ja tarkistuslista.
Jos asetuksia ei ole, noudata tiedoston ohjepankki/myyntiviesti.md
periaatteita 3, 4, 6 ja 9.
Palaverin tulos kertomanani: [kertomus]
Yrityksen perustiedot: [nimi, toimiala ja muut tosiasiat]
Aiempi lähetetty viesti samasta tilanteesta: [liitä tai "ei mallia"]
Aiempi kirjaus tästä tapahtumasta: [liitä tai "ei kirjausta"]
Vapaat ajat, jos viesti ehdottaa palaveria: [ajat tai "ei aikoja"]

1. Tunnista tilanne taulukosta ja kerro, mikä toimenpide siitä seuraa.
2. Kirjoita kirjaus kirjauksen muodossa. Käytä vain kertomustani lähteenä
   sille, mitä asiakas sanoi ja mitä sovittiin.
3. Valitse myyntivaihe määritelmien mukaan, ja nimeä ehto, joka täyttyy.
4. Jos tilanne vaatii viestin, rakenna se mallin päälle. Käytä tekstipaloja
   sellaisinaan, ja merkitse jokainen uusi tai muutettu lause. Kirjoita viesti
   omin sanoin, mutta säilytä sovitut päivät ja määrät täsmälleen.
   Älä lupaa päivää, sisältöä tai hintaa, jota kertomuksessani ei ole.
   Jos aikoja ei ole annettu, pyydä asiakasta ehdottamaan aikaa.
   Jätä pois yksityiselämän tiedot.
5. Käy viesti läpi tarkistuslistan jokaista kohtaa vasten ja korjaa rikkomukset.
Kerro lopuksi, mitkä lauseet ovat uusia ja mitä korjasit. Jos viesti on pitkä
tai siinä on liite, kirjoita tarkastuskehote, jonka liitän uuteen keskusteluun
luonnoksen ja tarkistuslistan kanssa.
```

## Sovella omaan työhösi

* Mitkä viestit kirjoitatte palaverin jälkeen useimmin? Etsi kustakin paras lähetetty versio malliksi.
* Mitkä kappaleet toistuvat viesteissänne sellaisinaan? Niistä tulee tekstipalat.
* Milloin kauppa siirtyy teillä seuraavaan vaiheeseen? Kirjoita ehto jokaiselle vaiheelle.
* Mikä virhe on mennyt viestissänne asiakkaalle asti? Siitä tulee tarkistuslistan ensimmäinen kohta.
