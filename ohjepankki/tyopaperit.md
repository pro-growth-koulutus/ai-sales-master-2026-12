# Työpaperit: suunnittelun muisti tiedostoina

Keskustelu tekoälyn kanssa katkeaa, pitenee ja unohtuu. Kun työ kestää useamman päivän, sen pitää olla tiedostossa, jonka tekoäly lukee seuraavalla kerralla. Työpaperi on tällainen tiedosto: siinä on työn nykyinen tila, tehdyt päätökset ja avoimet kysymykset.

## Periaatteet

1. **Yksi työ, yksi työpaperi.** Esimerkiksi myyntisuunnitelma, kampanja tai tarjouspohja saa oman tiedostonsa. Kun samassa tiedostossa on monta työtä, tekoäly sekoittaa niiden päätökset.
2. **Iteroi tiedostossa, älä keskustelussa.** Tekoäly kirjoittaa luonnoksen markdown-tiedostoon ja tekee korjaukset siihen. Keskusteluun jää vain tieto siitä, mitä muuttui. Markdownia tekoäly lukee ja muokkaa tarkasti, ja siitä saa lopuksi Wordin tai PDF:n. Copilot Chatin projektissa työpaperi on Word-tiedosto, koska markdown-tiedosto ei tallennu projektiin.
3. **Ensimmäisellä rivillä on päivitysaika ja versio.** Esimerkiksi "Päivitetty 15.1.2027, versio 3". Näin sinä ja tekoäly tiedätte, mikä tiedosto on uusin, kun kopioita on useampi.
4. **Kirjaa päätös ja sen peruste.** "Ensimmäiset yhteydenotot tehdään listan kärkiyrityksille, koska myynti on yhden ihmisen varassa." Ilman perustetta tekoäly voi myöhemmin ehdottaa samaa hylättyä ratkaisua uudelleen.
5. **Erota tehty, sovittu ja suunniteltu.** Merkitse jokaiseen kohtaan tila, esimerkiksi tehty, kesken tai avoin. Tekoäly kuvaa suunnitelman helposti valmiina asiana, jos tilaa ei ole merkitty.
6. **Pyydä tekoälyä päivittämään työpaperi työn lopuksi.** Pyydä samalla kertomaan, mitä muuttui. Jos palvelusi voi kirjoittaa liitettyyn kansioon, tekoäly tallentaa tiedoston itse. Muuten kopioi päivitetty teksti tiedostoon ja vaihda tiedosto suunnittelupaikkaan.
7. **Aloita uusi keskustelu työpaperista.** Kun keskustelu on venynyt pitkäksi, aloita uusi ja pyydä tekoälyä lukemaan työpaperi ensin. Uusi keskustelu tiiviillä lähtötiedoilla toimii usein paremmin kuin pitkä keskustelu.
8. **Pidä pysyvä tieto yritystiedoissa, menetelmä taidossa ja muuttuva työpaperissa.** Yrityksen tarjooma pysyy kuukausia, ja pisteytyksen säännöt muuttuvat vain korjattaessa. Kampanjan tila ja tämän viikon päätökset muuttuvat. Katso [ohjeen-kirjoittaminen.md](ohjeen-kirjoittaminen.md).

## Työpaperin runko

```
Päivitetty [päivämäärä], versio [numero]

# [Työn nimi]

Tavoite: mitä työ tuottaa ja kenelle.

## Tila
Tehty, kesken ja avoin.

## Päätökset
Päivämäärä, päätös ja peruste.

## Avoimet kysymykset
Mitä pitää selvittää tai päättää, ja kuka päättää.
```

## Kopioitava kehote

```
Päivitä työpaperi tämän keskustelun perusteella. Kasvata versionumeroa ja
päivitä päivämäärä. Kirjaa uudet päätökset perusteineen. Merkitse jokaiseen
kohtaan tila: tehty, kesken tai avoin. Kerro lopuksi, mitä muuttui.
```

## Sovella omaan työhösi

* Mikä työsi kestää yli yhden keskustelun? Siitä kannattaa tehdä työpaperi.
* Mitkä päätökset olet joutunut kertomaan tekoälylle useammin kuin kerran?
* Jos työpaperia käyttää useampi ihminen, kuka päivittää sen?
