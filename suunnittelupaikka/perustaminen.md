# Suunnittelupaikan perustaminen ennen 10.12.

Ohjelman työ tehdään yhdessä pysyvässä työtilassa, jota kutsumme suunnittelupaikaksi. Perusta se ennen koulutuspäivää, niin pääset 10.12. suoraan harjoituksiin.

## 1. Perusta suunnittelupaikka

| Palvelu | Suunnittelupaikka |
|---|---|
| Claude | Projekti |
| ChatGPT | Projekti |
| Copilot | Copilot Chatin projekti. Coworkia tarvitaan vasta valmiin taidon ajoon ja ajastuksiin, ja se kuluttaa Copilot-krediittejä. |
| Gemini | Skill. Jos tililläsi ei vielä ole skillejä, Gem, joka siirretään skilliksi ennen maaliskuuta 2027. |

Valikkopolut löydät palveluoppaasta.

## 2. Liitä työpohja B ohjeeksi

Kopioi työpohja B suunnittelupaikan ohjeisiin (instructions). Jos palvelusi taso ei salli ohjeita, lisää työpohja B tiedostoksi suunnittelupaikkaan.

**Työpohja B: suunnittelupaikan ohje**

```
Autat minua kehittämään yritykseni myyntiä tekoälyn avulla AI Sales Master -ohjelmassa.

Työtapa
- Lue liitetyt yritystiedot ennen jokaista vastausta.
- Kun työ koskee ihanneasiakasta tai pisteytystä, käytä ihanneasiakasprofiilia. Kun työ koskee muutosten seurantaa, käytä signaalikarttaa. Ne ovat taitoja tai omia tiedostojaan.
- Kun työ kestää yli yhden keskustelun, kirjoita se työpaperiin ja tee korjaukset siihen.
- Tallenna jokainen muutos tiedoston uutena versiona. Kirjoita tiedoston ensimmäiselle riville päivitysaika ja versionumero.
- Jos olen liittänyt GitHubin, koulutuksen ohjeet ja työpohjat ovat repossa https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Hae ne sieltä, kun pyydän työpohjaa tai kysyn koulutuksen ohjeista.

Säännöt
- Kun käytät verkosta haettua tietoa, kerro lähde ja päivämäärä. Merkitse erikseen asiat, jotka päättelit etkä löytänyt lähteestä.
- Kysy minulta, kun tieto puuttuu, äläkä keksi lukuja, nimiä tai asiakkaita.
- Pyydä vain tehtävän vaatimat henkilötiedot.

Toimivalta
- Teet itse haut, analyysit, luonnokset ja tiedostojen päivitykset.
- Valmistelet hyväksyttäväksi asiakkaalle lähtevät viestit.
- Et lähetä viestejä, lupaa hintoja etkä poista tietoja.
```

Toimivalta-osio on lähtökohta. Muokkaa se omaan työhösi sopivaksi, katso [../ohjepankki/toimivallan-raja.md](../ohjepankki/toimivallan-raja.md).

**Ohjeen muokkaus tekoälyn kanssa**

Muokkaa työpohja B tekoälyn kanssa tällä kehotteella. Ilman kehotetta tekoäly keksii oman haastattelunsa, ja ohje paisuu yleisiksi säännöiksi. Jos GitHub ei ole liitettynä, liitä työpohja B keskusteluun tiedostona. Kopioi valmis ohje itse suunnittelupaikan ohjekenttään, koska tekoäly ei kirjoita ohjekenttään.

```
Tehdään suunnittelupaikkani ohje AI Sales Master -repon työpohjasta B
(suunnittelupaikka/perustaminen.md,
https://github.com/pro-growth-koulutus/ai-sales-master-2026-12).

1. Ota työpohja B pohjaksi. Älä lisää osioita, joita pohjassa ei ole.
2. Kysy minulta yksi kysymys kerrallaan vain nämä:
   - mihin työhön käytän suunnittelupaikkaa (ohjeen ensimmäinen virke)
   - mitä muutan Toimivalta-osioon: mitä teet itse ja mikä vaatii
     hyväksyntäni.
3. Tarkista ennen kokoamista, ovatko vastaukseni ristiriidassa keskenään
   tai pohjan sääntöjen kanssa. Kerro ristiriita ja kysy, kumpi jää voimaan.
4. Kokoa ohje pohjan mittaiseksi. Lisää uusi sääntö vain, jos pyydän sitä.
5. Tallenna ohje tiedostoksi suunnittelupaikkaan. Kirjoita ensimmäiselle
   riville päivitysaika ja versio.
```

Uusi sääntö lisätään myöhemmin samalla tavalla, kun sama virhe toistuu. Katso [../ohjepankki/ohjeen-kirjoittaminen.md](../ohjepankki/ohjeen-kirjoittaminen.md).

## 3. Lisää työpohja A tiedostoksi

Kopioi tiedosto suunnittelupaikka/yritystiedot-pohja.md tästä reposta. Kirjoita yrityksesi nimi otsikkoon. Lisää tiedosto suunnittelupaikan tiedostoihin. Copilot Chatin projektissa tallenna yritystiedot Word-tiedostoksi, koska markdown-tiedosto ei tallennu projektiin. Osiot täytetään 10.12. harjoituksissa.

**Työpohja A: yritystiedot**

```
# [Yrityksen nimi]: yritystiedot tekoälylle

## Yritys ja tarjooma
Mitä myymme, kenelle ja millä alueella.

## Toimintaympäristö
SWOTin tiivistelmä ja tärkeimmät muutokset lähteineen.

## USP:t
Kolme syytä ostaa meiltä. Kenelle, mitä asiakas saa ja mihin vaihtoehtoon verrattuna.

## Asiakkaat
Kenelle myymme parhaiten, lyhyesti. Ihanneasiakasprofiili pistetasoineen on omana taitonaan tai tiedostonaan.
```

## 4. Tarkista asetukset

- Kytke verkkohaku päälle, jos palvelussa on siihen kytkin.
- Kytke mallikoulutus pois tietosuoja-asetuksista.
- Lue palveluoppaan luku Asiakastieto tekoälypalvelussa ennen kuin käytät omaa asiakastietoa.

## 5. Testaa

Kirjoita suunnittelupaikkaan: "Mitkä otsikot yritystiedoissani on?" Vastauksessa pitäisi näkyä yritystietojen neljä otsikkoa. Jos ne puuttuvat, tiedosto ei ole liitettynä.

Tuo 10.12. mukaan oma kone, jolla tekoälypalvelu on kirjautuneena. Jos perustaminen ei onnistu, kouluttajat auttavat päivän alussa.
