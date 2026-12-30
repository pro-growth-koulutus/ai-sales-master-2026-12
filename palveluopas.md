# AI Sales Master: palveluopas

Koulutuksessa esimerkit näytetään Claudella. Taulukosta näet, mistä sama toiminto löytyy ChatGPT:stä, Copilotista ja Geministä. Tiedot on tarkistettu palveluntarjoajien ohjeista 4.12.2026 ja taitojen rivi 30.12.2026.

Valikot muuttuvat usein. Jos et löydä kohtaa, kysy palvelulta itseltään, esimerkiksi "Missä voin perustaa projektin ja liittää siihen ohjeet?", tai kysy kouluttajilta.

Harjoituksissa käytetään yritysten julkista tietoa ja omaa tietämystäsi. Oman asiakastiedon käytöstä kerrotaan luvussa Asiakastieto tekoälypalvelussa.

Copilotin sarake olettaa Microsoft 365 Copilot -lisenssin ja Copilot-krediitit, joita Copilotin Cowork, agentit ja muut laajemmat ominaisuudet kuluttavat. Suunnittelupaikka on Copilot Chatin projekti, joka ei kuluta krediittejä. Coworkia käytetään valmiin taidon ajoon ja ajastuksiin. Työtapa on luvussa Copilot-krediittien säästäminen.

## Toiminnot palveluittain

| Toiminto | Claude | ChatGPT | Copilot | Gemini |
|---|---|---|---|---|
| **Suunnittelupaikka** (pysyvä työtila koko ohjelmalle) | Projects (claude.ai/projects) → New project. Kaikilla tasoilla, ilmaisella enintään viisi projektia. | Vasemman valikon Projects → uusi projekti. Kaikilla tasoilla. | Copilot Chatin projekti (Projects). Projektissa on oma tallennustila, ja liittimet toimivat siinä. Liittimen saa päälle vasta ensimmäisen viestin jälkeen, joten aloita keskustelu ilman liitintä. Projekti ei kuluta krediittejä. | Skill. Gemit siirtyivät asetuksiin 17.11.2026, ja Workspace-yritystileillä skillit korvaavat ne aikaisintaan 1.3.2027. Ohjelma jatkuu toukokuuhun, joten perusta suunnittelupaikka skilliksi. Jos tililläsi ei vielä ole skillejä, käytä Gemiä ja siirrä se skilliksi ennen maaliskuuta 2027. |
| **Ohjeet** (työpohja B) | Projektissa Set project instructions. Projektiohjeet vaativat maksullisen tason. | Projektin ••• → Project settings → ohjeet. Ohjeet koskevat vain projektia. | Projektin ohjeen tekstikenttä. Coworkissa Customize → Preferences antaa henkilökohtaiset ohjeet kaikkiin tehtäviin, ja omat taidot ovat SKILL.md-tiedostoja OneDriven kansiossa Documents/Cowork/Skills. | Skillin tai Gemin ohjeet (instructions). |
| **Tiedostot** (työpohja A ja muu aineisto) | Projektin tietopankin + -painike. | Projektiin ladatut tiedostot. Tiedostojen määrä riippuu tasosta. | Projektin tallennustila. Tekoäly tallentaa muokatun Word-tiedoston sinne uutena versiona. Markdown-tiedosto tallentuu OneDriveen eikä näy projektissa, joten pidä työpaperit ja yritystiedot Word-tiedostoina. Keskusteluun voi lisäksi liittää tiedoston koneelta, OneDrivesta, SharePointista tai Teamsista. | Skilliin voi liittää viitetiedostoja. Gemissä Knowledge → Add files: koneelta tai Drivesta. |
| **Taidot** (toistuvan tehtävän menetelmä, kuten profiili tai tapaamisen työnkulku) | Customize → Skills. Uudessa näkymässä taidot ovat kohdassa Plugins. Kaikilla tasoilla. Vaatii, että koodin suoritus ja tiedostojen luonti on päällä asetuksissa. | Plugins → välilehti Skills. Business-, Enterprise- ja Edu-tasoilla. Henkilökohtaisella tilillä taidot eivät välttämättä vielä näy, ja silloin menetelmä tallennetaan tiedostona projektiin. | Coworkin taito: SKILL.md-tiedosto OneDriven kansiossa Documents/Cowork/Skills. Copilot Chatissa menetelmä on Word-tiedostona projektissa. | Skill. Gemissä menetelmä on viitetiedostona kohdassa Knowledge. |
| **Verkkohaku** | Chat-ikkunan + → Web search. Uudessa Claude-näkymässä kytkintä ei ole, ja Claude hakee verkosta tarvittaessa. Team- ja Enterprise-tilillä omistajan pitää ensin sallia haku. | Chat-ikkunan + -valikosta verkkohaku. | Copilot Chatissa oikean yläkulman ••• → Web search -kytkin. Coworkissa käyttäjän kytkintä ei ole. Organisaatio voi estää haun, ja silloin kysy ylläpitäjältä. | Gemini käyttää Google-hakua osassa vastauksista. Lähteet näet vastauksen Sources-painikkeesta, ja G-painike tarkistaa vastauksen hakua vasten. |
| **Ajastettu tehtävä** | Vasemman sivupalkin Scheduled. Maksullisilla tasoilla. | Vasemman sivupalkin Scheduled, tai pyydä keskustelussa ajastamaan tehtävä. | Coworkin ajastukset ja automaatiot, tai Copilot Chatin vastauksen alla ••• → Schedule this prompt. Ajastukset vaativat Microsoft 365 Copilot -lisenssin. | Settings and help → Scheduled actions, tai pyydä keskustelussa. Aktiivisia ajastuksia voi olla enintään 10. |

## Ohjeet ja työpohjat omaan tekoälyyn

Koulutuksen ohjeet ja työpohjat tekoälylle ovat Pro Growthin GitHub-repossa https://github.com/pro-growth-koulutus/ai-sales-master-2026-12. Liittäminen omaan tekoälyyn on vapaaehtoinen. Repo on julkinen. Tekoäly lukee työpohjat linkistä tai GitHub-liitännän kautta, ja molemmat reitit on kuvattu tiedostossa [github-liitanta.md](github-liitanta.md). Jos kumpikaan ei toimi, saat työpohjat tiedostona.

## Copilotin muut työkalut

Copilot Studiossa on kolme rakennettavaa kohdetta: agentti, työnkulku ja sovellus. Tiedot on katsottu Copilot Studiosta 4.12.2026.

* **Agentti (käyttää Copilot-krediittejä):** agentti toimii itsenäisesti ja vastaa kysymyksiin. Agentille annetaan ohjeet, joihin voi ladata tiedoston, sekä taidot, työkalut, tietolähteet ja muisti. Agentti voi kutsua toisia agentteja. Kielimallin voi valita, ja valikossa on sekä Clauden että GPT:n malleja. Agentin voi käynnistää ajastus tai tapahtuma, jos ympäristö sallii sen, ja sitä käytetään Teamsissa ja Microsoft 365 Copilotissa. Agentti sopii suunnittelupaikaksi, jos Copilot Chatin projekti ei riitä.
* **Standard-agentti:** sääntöpohjainen keskusteluagentti, jolla on ennalta määritellyt aiheet ja kulut. Se ei kuluta krediittejä Microsoft 365 Copilot -lisenssin käyttäjältä, mutta sen ominaisuudet ja kielimallit ovat heikompia. Standard-agenttia ei voi liittää toisen agentin aliagentiksi, koska se ei tue yhteyksiä.
* **Workflow (käyttää Copilot-krediittejä):** monivaiheinen automaatio, jossa on käynnistimiä, toimintoja ja tekoälyvaiheita. Standard-tyyppinen vastine on Agent flow, jossa vaiheet määritellään itse.
* **App (preview):** oma sovellus, jossa on näkymät, data ja logiikka.
* **Code:** Microsoft 365 Copilot -sovelluksen uusi näkymä, jossa seurantataulukoita, näkymiä ja sovelluksia tehdään luonnollisella kielellä. Käyttö laskutetaan käytön mukaan, ja ylläpitäjän pitää ottaa se käyttöön.

## Copilot-krediittien säästäminen

Copilot-krediittejä kuluttavat Cowork, Code, Workflows ja Copilot Studion uusi kokemus. Apps ei kuluta krediittejä esikatseluvaiheessa, mutta todennäköisesti kuluttaa sen jälkeen. Copilot Chat sisältyy lisenssiin.

Suunnittele ja testaa Copilot Chatin projektissa. Krediittejä kuluttaviin työkaluihin viedään vain työ, joka on todettu toimivaksi.

1. **Suunnittele Copilot Chatin projektissa.** Automaation portaat 1 ja 2 eli keskustelu ja työkalun testaus tehdään projektissa. Ohje ja yritystiedot ovat mukana jokaisessa keskustelussa, ja testattava taito tai kehotetiedosto on projektin tallennustilassa.
2. **Iteroi taito tiedostossa.** Pyydä tekoälyä korjaamaan taitotiedosto ja aja sama testisyöte uudelleen. Copilot tallentaa taitotiedoston OneDriveen, koska markdown-tiedosto ei tallennu projektiin. Taito on valmis, kun se tuottaa oikean tuloksen useamman kerran. Katso [ohjepankki/tyopaperit.md](ohjepankki/tyopaperit.md).
3. **Siirrä valmis taito Coworkiin.** Tallenna SKILL.md OneDriven kansioon Documents/Cowork/Skills. Käytä Coworkia, kun työ vaatii monta vaihetta, useita tiedostoja tai sovelluksia tai ajastuksen.
4. **Anna Coworkille valmiit lähtötiedot.** Nimeä tehtävässä tiedostot, joita työ käyttää. Cowork ei silloin käytä aikaa niiden etsimiseen.
5. **Rakenna työnkulku tai agentti vasta testatusta taidosta.** Workflows ja Copilot Studion agentit kuluttavat krediittejä jokaisella ajolla. Niihin viedään vain sääntö, joka toimii jo projektissa.

## Asiakastieto tekoälypalvelussa

**Asetukset:** kytke mallikoulutus pois palvelun asetuksista äläkä anna palautetta peukaloilla. Asetus vähentää tietojen käyttöä. Kuluttajatililtä puuttuu silti käsittelijäsopimus ja ylläpidon hallinta.

**Kysy ensin, kenen tietoa käsittelet.**

| Tieto | Esimerkki | Saako tiedon viedä tekoälypalveluun |
|---|---|---|
| Yrityksesi oma asiakastieto | Asiakasyritysten yhteyshenkilöt omassa CRM:ssä, omat tarjoukset ja asiakaslistat | Kyllä, yrityksesi oman tietosuojaselosteen mukaan. Henkilötietoihin suositellaan yritystasoa. |
| Henkilötieto, jota käsittelet asiakkaasi puolesta | Tilitoimisto laskee asiakasyrityksen työntekijöiden palkat tai hoitaa asiakasyrityksen asiakasrekisteriä | Vain, jos asiakassopimus sallii sen. Lisäksi tarvitaan käsittelijäsopimus, jossa palveluntarjoaja sitoutuu käsittelemään tietoja vain teidän ohjeidenne mukaan. Käsittelijäsopimus on yritystasoilla, kuten ChatGPT Businessissa, Claude Teamissa, Microsoft 365 Copilotissa ja Google Workspacessa. |
| Asiakkaan liiketieto ilman henkilötietoja | Asiakkaan luvut ja suunnitelmat | Asiakassopimuksen salassapitoehtojen ja muiden salassapitovelvoitteiden mukaan. Jos niitä ei ole, yrityksesi päättää itse. |

**Datan koti:** säilytä aineisto SharePointissa tai vastaavassa. Tekoälypalveluun viedään vain se, mitä työssä tarvitaan, kuten työpaperit ja ohjeet.

## Lähteet

* Asiakastieto: EU:n tietosuoja-asetus 28 artikla (käsittelijän käyttämä toinen käsittelijä); liikesalaisuuslaki 595/2018, 4 §; Claude kuluttajatilin säilytysaika https://privacy.claude.com/en/articles/10023548; Claude Team ja Enterprise käsittelijänä https://support.claude.com/en/articles/9267385

* Claude, projektit: https://support.claude.com/en/articles/9517075-what-are-projects ja https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects
* Claude, projektiohjeet maksullisilla tasoilla: https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features
* Claude, verkkohaku: https://support.claude.com/en/articles/10684626-enable-and-use-web-search
* Claude, ajastetut tehtävät: https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork
* Claude, taidot: https://support.claude.com/en/articles/12512180, katsottu 30.12.2026
* ChatGPT, taidot: https://help.openai.com/en/articles/20001066, katsottu 30.12.2026
* ChatGPT, projektit: https://help.openai.com/en/articles/10169521
* ChatGPT, ajastetut tehtävät: https://help.openai.com/en/articles/10291617
* Copilot Chatin projektit: katsottu Copilotista 7.12.2026
* Copilot Cowork, projektit: https://learn.microsoft.com/copilot/cowork/cowork-projects
* Copilot, verkkohaku Coworkissa: https://learn.microsoft.com/en-us/microsoft-365/copilot/manage-public-web-access
* Copilot Cowork, tiedostot ja taidot: https://learn.microsoft.com/copilot/cowork/use-cowork ja https://learn.microsoft.com/copilot/cowork/cowork-faq
* Copilot Studio: copilotstudio.microsoft.com, katsottu 4.12.2026 (Agents, Workflows, Apps ja agentin asetukset)
* Copilot Agent Builder: https://learn.microsoft.com/microsoft-365-copilot/extensibility/agent-builder-build-agents
* Copilot Code: Microsoftin AI at Work -roadmap, "Introducing the new Copilot with Home, Code, and Autopilot" (syyskuu 2026)
* Copilot, verkkohaku: https://support.microsoft.com/en-us/microsoft-365-copilot/how-web-search-works-in-microsoft-365-copilot-chat-and-agents
* Copilot, ajastetut kehotteet: https://support.microsoft.com/microsoft-365-copilot/schedule-your-most-used-copilot-prompts
* Gemini, Gemit: https://support.google.com/gemini/answer/15146780
* Gemini, Gemien siirtyminen skilleihin: https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills ja https://blog.google/products-and-platforms/products/gemini/automate-tasks-with-skills/
* Gemini, lähteet: https://support.google.com/gemini/answer/14143489
* Gemini, ajastetut toiminnot: https://support.google.com/gemini/answer/16316416
