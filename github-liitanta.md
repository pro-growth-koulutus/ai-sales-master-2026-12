# GitHub-liitäntä: koulutuksen ohjeet omaan tekoälyysi

Koulutuksen ohjeet ja työpohjat ovat Pro Growthin GitHub-repossa https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Kun liität GitHubin tekoälypalveluusi, tekoäly lukee ohjeet suoraan reposta. Päivitämme repoa ohjelman aikana, ja tekoälysi näkee uudet työpohjat ilman uusia tiedostoja.

Liittäminen on vapaaehtoinen. Saat samat työpohjat myös tiedostoina, ja voit lisätä ne suunnittelupaikkaasi.

## 1. Hyväksy kutsu

1. Saat sähköpostiisi GitHubin kutsun organisaatioon pro-growth-koulutus. Avaa kutsun linkki.
2. Jos sinulla ei ole GitHub-tunnusta, luo se samalla sähköpostiosoitteella, johon kutsu tuli. GitHub lähettää sähköpostiisi vahvistuskoodin.
3. Jos sinulla on jo tunnus, kirjaudu sillä. Kutsun voi hyväksyä vain tunnuksella, jossa kutsun sähköpostiosoite on vahvistettuna. Lisää osoite tarvittaessa kohdassa Settings → Emails.
4. Valitse Join pro-growth-koulutus.

Kutsu on voimassa seitsemän päivää. Jos se ehtii vanhentua, pyydä kouluttajalta uusi.

Saat repoon lukuoikeuden. Voit lukea ohjeita, mutta et voi muuttaa niitä.

## 2. Liitä GitHub tekoälypalveluusi

Kun GitHub pyytää hyväksymään tekoälypalvelun sovelluksen, hyväksy se. Jos GitHub kysyy organisaatiota tai tarjoaa pääsypyyntöä, valitse pro-growth-koulutus. Pyyntö tulee Pro Growthille hyväksyttäväksi.

### Claude

1. Yhdistä GitHub Claudeen kohdassa Customize → Connectors. Claude ohjaa sinut GitHubiin kirjautumaan ja hyväksymään sovelluksen.
2. Repon osoite on suunnittelupaikkasi ohjeessa (työpohja B), joten Claude lukee repon sieltä. Keskusteluun repon voi liittää myös valikosta + → Add from GitHub.

Päivitykset: Claude lukee repon uusimman version aina, kun se käyttää repoa.

Repon voi liittää myös projektin tiedostoihin valinnalla Tiedostot → Lisää → GitHub. Projektiin liitetty repo pysyy liittämishetken versiona, ja sen päivittää repon rivin valikosta ••• → Synkronoi nyt (Sync now).

### ChatGPT

1. Avaa Asetukset → Plugins ja valitse GitHub. Joissakin versioissa kohdan nimi on Apps.
2. ChatGPT ohjaa sinut GitHubiin. Hyväksy ChatGPT-sovellus ja valitse repo pro-growth-koulutus/ai-sales-master-2026-12.

Repo voi näkyä ChatGPT:ssä vasta muutaman minuutin kuluttua. GitHubin saatavuus riippuu tilauksestasi.

Päivitykset: ChatGPT hakee sisällön reposta jokaisella kysymyksellä, joten päivitykset näkyvät heti.

### Copilot

1. Avaa Copilot Chat ja valitse ••• → Settings → Sources → GitHub → Connect.
2. Ensimmäisellä kerralla yhteys tehdään Teamsin kautta. Palaa sen jälkeen Copilot Chattiin, valitse GitHubin kohdalla uudelleen Connect ja hyväksy liitos.
3. Kirjoita repon osoite kysymykseesi. Copilotin haku ei löydä repoa ilman osoitetta.

Copilot Chatin projektissa GitHub-liittimen voi kytkeä päälle vasta, kun keskustelussa on ensimmäinen viesti. Aloita keskustelu ilman liitintä, esimerkiksi viestillä "Aloitetaan". Kytke sitten GitHub päälle ja kirjoita pyyntö repon osoitteen kanssa.

Jos Teams ei salli sovellusta, yrityksesi Microsoft 365 -ylläpitäjä voi sallia sen.

Päivitykset: Copilot lukee repon jokaisella kysymyksellä, joten päivitykset näkyvät heti.

### Gemini

1. Avaa tietokoneella gemini.google.com. Mobiilisovellus ei tue repon tuontia.
2. Valitse tekstikentän alta Add file → More uploads → Import code.
3. Liitä repon osoite ja valitse Import.

Ensimmäisellä kerralla Gemini pyytää linkittämään GitHub-tunnuksesi Google-tiliisi. Ilman linkitystä yksityistä repoa ei voi tuoda. Gemini-sovellusten toiminta (Keep Activity) pitää olla päällä. Työtilillä Workspace-ylläpitäjän pitää sallia sovellukset Geminissä.

Päivitykset: tuotu repo pysyy tuontihetken versiona, ja yhdessä keskustelussa voi olla yksi repo. Tuo repo uudelleen jokaiseen uuteen keskusteluun.

## 3. Testaa

Kysy tekoälyltä: "Lue Pro Growthin repo https://github.com/pro-growth-koulutus/ai-sales-master-2026-12 ja kerro, mitä ohjeita ja työpohjia siinä on."

## Jos jäät jumiin

Kysy apua omalta tekoälyltäsi. Se osaa neuvoa oman palvelunsa asetuksissa vaihe kerrallaan. Voit käyttää tätä kehotetta:

"Haluan liittää GitHubin sinuun, jotta voit lukea yksityisen repon https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Minulla on GitHub-tunnus ja lukuoikeus repoon. Neuvo minua vaihe kerrallaan. Lähetän sinulle kuvakaappauksen ruudusta jokaisen vaiheen jälkeen."

Valikot muuttuvat usein, joten näytä tekoälylle, mitä ruudulla näkyy. Kuvakaappaus on siihen paras tapa. Tekoäly näkee kuvasta, missä kohdassa olet, ja neuvoo seuraavan valinnan. Windowsissa kuvakaappaus otetaan näppäimillä Windows + Shift + S ja Macissa Cmd + Shift + 4, ja kuva liitetään keskusteluun. Rajaa kuvaan vain se ikkuna, jota kysymys koskee.

Jos liittäminen ei onnistu, käytä tiedostoina saamiasi työpohjia. Kouluttajat auttavat myös koulutuspäivänä 10.12.

## Lähteet

* GitHub, kutsu organisaatioon: https://docs.github.com/en/organizations/managing-membership-in-your-organization/inviting-users-to-join-your-organization
* Claude: https://support.claude.com/en/articles/10167454-use-the-github-integration
* ChatGPT: https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt
* Copilot: liitin testattu kouluttajan Copilot-ympäristössä 4.12.2026
* Gemini: https://support.google.com/gemini/answer/16176929
