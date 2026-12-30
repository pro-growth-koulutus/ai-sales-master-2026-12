# Koulutuksen ohjeet omaan tekoälyysi: linkki tai GitHub-liitäntä

Koulutuksen ohjeet ja työpohjat ovat Pro Growthin julkisessa GitHub-repossa https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Tekoäly lukee ne kahta reittiä:

| Reitti | Mitä tarvitset | Päivitykset |
|---|---|---|
| Linkki | Tekoälypalvelu, joka avaa verkko-osoitteita. GitHub-tunnusta ei tarvita. | Tekoäly lukee linkin uusimman version aina, kun annat linkin. |
| GitHub-liitäntä | GitHub-tunnus ja liitäntä tekoälypalveluusi (kohdat 1–3) | Palvelukohtaiset, katso kohta 2. |

Päivitämme repoa ohjelman aikana. Molemmilla reiteillä tekoälysi näkee uudet työpohjat ilman uusia tiedostoja. Jos tekoäly ei avaa linkkiä eikä liitäntä onnistu, saat työpohjat myös tiedostona.

## Linkki

Päivän 10.12. työpohjat, suunnittelupaikan perustaminen, muutossignaalien seuranta ja palveluopas ovat yhdessä tiedostossa:

https://raw.githubusercontent.com/pro-growth-koulutus/ai-sales-master-2026-12/main/kaikki-10-12.md

Päivän 14.1. tapaamisrunko, työpohjat I–L ja pienryhmien kysymykset ovat tässä tiedostossa:

https://raw.githubusercontent.com/pro-growth-koulutus/ai-sales-master-2026-12/main/kaikki-14-1.md

Anna linkki tekoälylle ennen ensimmäistä pyyntöä, esimerkiksi: "Lue tämä tiedosto ja tee yritystiedot työpohjalla A." Tekoälyn verkkohaun tai sivujen avaamisen pitää olla päällä. Copilotissa yrityksen ylläpitäjä voi rajata verkkohaun pois. Silloin käytä GitHub-liitäntää tai tiedostoa.

Repon muut tiedostot avautuvat samalla tavalla. Osoitteessa vaihtuu vain tiedoston polku, esimerkiksi https://raw.githubusercontent.com/pro-growth-koulutus/ai-sales-master-2026-12/main/paiva-10-12/tyopohjat.md.

## 1. Hyväksy kutsu

Kutsu koskee vain GitHub-liitäntää. Linkkireitti ei tarvitse kutsua.

1. Saat sähköpostiisi GitHubin kutsun organisaatioon pro-growth-koulutus. Avaa kutsun linkki.
2. Jos sinulla ei ole GitHub-tunnusta, luo se samalla sähköpostiosoitteella, johon kutsu tuli. GitHub lähettää sähköpostiisi vahvistuskoodin.
3. Jos sinulla on jo tunnus, kirjaudu sillä. Kutsun voi hyväksyä vain tunnuksella, jossa kutsun sähköpostiosoite on vahvistettuna. Lisää osoite tarvittaessa kohdassa Settings → Emails.
4. Valitse Join pro-growth-koulutus.

Kutsu on voimassa seitsemän päivää. Jos se ehtii vanhentua, pyydä kouluttajalta uusi.

Repo on julkinen. Voit lukea ohjeita, mutta et voi muuttaa niitä.

## 2. Liitä GitHub tekoälypalveluusi

Kun GitHub pyytää hyväksymään tekoälypalvelun sovelluksen, hyväksy se. Jos GitHub kysyy organisaatiota tai tarjoaa pääsypyyntöä, valitse pro-growth-koulutus. Pyyntö tulee Pro Growthille hyväksyttäväksi.

### Claude

1. Yhdistä GitHub Claudeen kohdassa Customize → Connectors. Claude ohjaa sinut GitHubiin kirjautumaan ja hyväksymään sovelluksen.
2. Repon osoite on suunnittelupaikkasi ohjeessa (työpohja B), joten Claude lukee repon sieltä. Keskusteluun repon voi liittää myös valikosta + → Add from GitHub.

Päivitykset: Claude lukee repon uusimman version aina, kun se käyttää repoa.

Tunnettu vika: Clauden henkilökohtaisilla tilauksilla GitHubin yhdistäminen voi pysähtyä ilmoitukseen "You don't have access to organization settings. Organization settings are available on Claude Team and Enterprise plans." Silloin repo ei näy Claudessa. Vialle ei ole ilmoitettu korjausta. Käytä silloin linkkiä. Claude Teamissa ja Enterprisessa työtilan omistajan pitää ensin sallia GitHub-liitäntä.

Repon voi liittää myös projektin tiedostoihin valinnalla Tiedostot → Lisää → GitHub. Projektiin liitetty repo pysyy liittämishetken versiona, ja sen päivittää repon rivin valikosta ••• → Synkronoi nyt (Sync now).

### ChatGPT

1. Avaa Asetukset → Plugins ja valitse GitHub. Joissakin versioissa kohdan nimi on Apps.
2. ChatGPT ohjaa sinut GitHubiin. Hyväksy ChatGPT-sovellus ja valitse repo pro-growth-koulutus/ai-sales-master-2026-12.

Repo voi näkyä ChatGPT:ssä vasta muutaman minuutin kuluttua. GitHubin saatavuus riippuu tilauksestasi.

Päivitykset: ChatGPT hakee sisällön reposta jokaisella kysymyksellä, joten päivitykset näkyvät heti.

### Copilot

1. Avaa Copilot Chat ja valitse ••• → Settings → Sources → GitHub → Connect.
2. Ensimmäisellä kerralla yhteys tehdään Teamsin kautta. Palaa sen jälkeen Copilot Chattiin, valitse GitHubin kohdalla uudelleen Connect ja hyväksy liitos.

Copilot Chatin projektissa GitHub-liittimen voi kytkeä päälle vasta, kun keskustelussa on ensimmäinen viesti. Aloita keskustelu ilman liitintä, esimerkiksi viestillä "Aloitetaan". Kytke sitten GitHub päälle ja kirjoita pyyntö.

Jos Teams ei salli sovellusta, yrityksesi Microsoft 365 -ylläpitäjä voi sallia sen.

Päivitykset: Copilot lukee repon jokaisella kysymyksellä, joten päivitykset näkyvät heti.

GitHubin oma Copilot (Copilot Business) ei kuulu koulutukseen, eikä sitä tarvitse pyytää.

### Gemini

1. Avaa tietokoneella gemini.google.com. Mobiilisovellus ei tue repon tuontia.
2. Valitse tekstikentän alta Add file → More uploads → Import code.
3. Liitä repon osoite ja valitse Import.

Repo on julkinen, joten sen voi tuoda ilman GitHub-tunnuksen linkitystä. Gemini-sovellusten toiminta (Keep Activity) pitää olla päällä. Työtilillä Workspace-ylläpitäjän pitää sallia sovellukset Geminissä.

Päivitykset: tuotu repo pysyy tuontihetken versiona, ja yhdessä keskustelussa voi olla yksi repo. Tuo repo uudelleen jokaiseen uuteen keskusteluun.

## 3. Testaa

Linkki: anna tekoälylle linkki ja kysy: "Mitä työpohjia tässä tiedostossa on?"

GitHub-liitäntä: kysy tekoälyltä: "Lue Pro Growthin repo https://github.com/pro-growth-koulutus/ai-sales-master-2026-12 ja kerro, mitä ohjeita ja työpohjia siinä on."

## Jos jäät jumiin

Kysy apua omalta tekoälyltäsi. Se osaa neuvoa oman palvelunsa asetuksissa vaihe kerrallaan. Voit käyttää tätä kehotetta:

"Haluan liittää GitHubin sinuun, jotta voit lukea julkisen repon https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Minulla on GitHub-tunnus. Neuvo minua vaihe kerrallaan. Lähetän sinulle kuvakaappauksen ruudusta jokaisen vaiheen jälkeen."

Valikot muuttuvat usein, joten näytä tekoälylle, mitä ruudulla näkyy. Kuvakaappaus on siihen paras tapa. Tekoäly näkee kuvasta, missä kohdassa olet, ja neuvoo seuraavan valinnan. Windowsissa kuvakaappaus otetaan näppäimillä Windows + Shift + S ja Macissa Cmd + Shift + 4, ja kuva liitetään keskusteluun. Rajaa kuvaan vain se ikkuna, jota kysymys koskee.

Jos liittäminen ei onnistu, käytä linkkiä. Jos tekoäly ei avaa linkkiä, käytä tiedostona saamiasi työpohjia. Kouluttajat auttavat myös koulutuspäivänä.

## Lähteet

* GitHub, kutsu organisaatioon: https://docs.github.com/en/organizations/managing-membership-in-your-organization/inviting-users-to-join-your-organization
* Claude: https://support.claude.com/en/articles/10167454-use-the-github-integration
* Clauden tunnettu vika henkilökohtaisilla tilauksilla: https://github.com/anthropics/claude-code/issues/78761
* ChatGPT: https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt
* Copilot: liitin testattu kouluttajan Copilot-ympäristössä 4.12.2026
* Gemini: https://support.google.com/gemini/answer/16176929
