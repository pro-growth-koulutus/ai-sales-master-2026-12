# Toimivallan raja: mitä tekoäly tekee itse

Jokaisesta työvaiheesta kysytään ensin, voiko sen tehdä kokonaan tai osittain automaattisesti. Ihmiselle jätetään vain se, mikä on pakko jättää. Raja kirjataan suunnittelupaikan ohjeeseen (työpohja B) ennen automaatiota.

## Kolme tasoa

| Taso | Milloin | Esimerkki |
|---|---|---|
| Tekoäly tai automaatio tekee | Työllä on kirjattu sääntö, ja tuloksen voi korjata | Muutosten haku, pisteytys, poissulut, CRM-kirjaukset, vaiheen vaihto määritelmän mukaan, puuttuvien tietojen täydennys lähteineen |
| Tekoäly valmistelee, sinä hyväksyt | Tuotos lähtee asiakkaalle yrityksesi nimissä | Avausviesti, jatkoviesti, tarjous, julkaisu |
| Sinä teet | Päätös sitoo yritystä tai ei palaa | Hinta, lupaus asiakkaalle, tietojen poisto |

## Periaatteet

1. **Oletus on automaatio.** Jokainen hyväksyntävaihe kuluttaa myyjän aikaa ja jää kiireessä tekemättä. Hyväksyntä lisätään vain, kun virhe lähtisi asiakkaalle tai sitä ei voi perua.
2. **Korjaa sääntöä.** Kun tekoäly tekee työn väärin, korjaa sääntö ohjeeseen. Käsin tehty tarkistus jokaiselle tulokselle ei poista virheen syytä.
3. **Tulkinta kuuluu tekoälylle, kun kriteerit on kirjattu.** Esimerkiksi signaalikartta kertoo, mikä muutos on syy ottaa yhteyttä. Tekoäly soveltaa karttaa, ja sinä luet lopputuloksen eli viestin.
4. **Asiakkaalle lähtevä menee hyväksyttäväksi.** Viesti, tarjous ja julkaisu kertovat yrityksestäsi. Tekoäly kirjoittaa ja tarkistaa luonnoksen, ja sinä päätät lähettämisestä. Hyväksyjä lukee viestin. Taustatyön on tarkistanut kone.
5. **Peruuttamaton toimenpide kuuluu ihmiselle.** Poisto, lähetys, julkaisu ja maksu eivät palaa. Muut muutokset tehdään peruttavina: tekoäly kirjaa lähteen ja vanhan arvon.
6. **Yksi hyväksyntä ketjua kohden.** Kun viesti hyväksytään, sen pohjana olevaa pisteytystä, signaalia ja kirjausta ei hyväksytä erikseen. Ketjun sisäiset tarkistukset tekee kone: laskenta, sääntö tai toinen tarkastaja. Katso [toinen-tarkastaja.md](toinen-tarkastaja.md).
7. **Raportti nostaa poikkeamat.** Automaatio kertoo lopuksi, mitä se teki ja mitkä tapaukset eivät sopineet sääntöihin. Sinä luet vain poikkeamat. Toistuva poikkeama on puuttuva sääntö.
8. **Kirjaa raja suunnittelupaikan ohjeeseen.** Silloin jokainen keskustelu ja ajastettu ajo noudattaa samaa rajaa. Kun raja puuttuu, tekoäly ratkaisee sen itse jokaisella ajolla, ja tulos vaihtelee.

## Esimerkki suunnittelupaikan ohjeen osiosta

```
## Tekoälyn toimivalta
Teet itse: haet viikon muutokset, päivität seurantalistan, rajaat pois
asiakkaat ja kiellot CRM:n tiedoista ja kirjaat tulokset CRM:ään lähteineen.
Valmistelet hyväksyttäväksi: asiakkaalle lähtevät viestit.
Et tee: et lähetä viestejä, et lupaa hintoja etkä poista tietoja.
Kerro lopuksi, mitä teit ja mitkä tapaukset eivät sopineet sääntöihin.
```

Kirjoita oma osiosi omasta työstäsi. Esimerkki näyttää muodon.

## Sovella omaan työhösi

* Minkä työvaiheen tarkistat nyt käsin? Mikä sääntö tekisi tarkistuksen tarpeettomaksi?
* Mikä virhe lähtisi asiakkaalle tai olisi peruuttamaton?
* Kuka yrityksessänne hyväksyy asiakkaalle lähtevän viestin?
