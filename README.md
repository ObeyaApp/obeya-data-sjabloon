# Data repository for the Obeya app

*[English](#english) · [Nederlands](#nederlands)*

## English

This is a **template** for storing one team's board for the [Obeya app](https://obeyaapp.github.io/obeya-app/). The app runs in the browser and has no server; a team's data lives in its own **private** repository created from this template. One team, one repository. The app's screens are in Dutch, so the step-by-step instructions below (in Dutch) quote the Dutch labels.

| Path | Contents |
| --- | --- |
| `data/obeya.json` | the board: themes, objectives, measurable results, projects, actions, notes and the change log; starts empty |
| `stukken/` | Markdown documents shown in the app under *Stukken* (optional) |
| issues labelled `inbox` | the inbox for new work; the label is created with the first inbox item |

In short:

1. **Create the repository:** *Use this template → Create a new repository*, owner = your organisation, **Private**.
2. **Access:** give a GitHub team **Write** on the new repository. With several teams in one organisation, set *Base permissions* to *No permission* so each team only sees its own board.
3. **Token (each member):** a fine-grained personal access token with your organisation as resource owner, only this repository, *Contents* and *Issues* read and write.
4. **Connect in the app:** *○ Alleen in deze browser → Verbinden met team*; fill in owner (*Eigenaar*), repository (*Repo*) and token, keep branch `main` and path `data/obeya.json`, then *Opslaan & testen* and *Ophalen van team*.
5. **Set up the board** (once): name and vision under *Instellingen → Bord*, people under *Eigenaren*, then the first theme with *+ Thema*, and *Delen met team*.

Confirming structural changes: with your own repository, who may confirm is set in the app (*Instellingen → Rollen*, "mag bevestigen"); anyone with write access can change that, so agree on it as a team. Tokens and data go only from the browser to GitHub.

## Nederlands

Dit is een **sjabloon** voor de opslag van één Obeya-bord. De [Obeya-app](https://obeyaapp.github.io/obeya-app/) zelf draait in de browser; de gegevens van je team staan in een eigen, afgeschermde repository die je met dit sjabloon maakt. Eén team, één repository.

Wat erin staat:

| Pad | Wat |
| --- | --- |
| `data/obeya.json` | Het bord: thema's, doelen, meetbare resultaten, projecten, acties, notities en de wijzigingslog. Begint leeg. |
| `stukken/` | Documenten voor het tabblad Stukken (optioneel). |
| Issues met het label `inbox` | De inbox voor nieuw werk. Het label ontstaat vanzelf bij het eerste inbox-item. |

Reken op een half uur voor de beheerder en een kwartier per teamlid.

### 1. De repository maken (beheerder)

1. Klik rechtsboven op **Use this template → Create a new repository**.
2. Kies bij **Owner** je organisatie op GitHub.
3. Geef een naam, bijvoorbeeld `obeya-teamnaam`.
4. Kies **Private**. Dit is belangrijk: anders kan iedereen het bord van je team lezen.
5. Klik **Create repository**.

### 2. Toegang regelen (beheerder)

In je organisatie op GitHub:

1. **Een team voor de leden:** *Teams → New team*, bijvoorbeeld `obeya-teamnaam`. Voeg de teamleden toe en geef het team bij *Repositories* het recht **Write** op de nieuwe repository.
2. **Borden van elkaar gescheiden houden:** werken er meer teams in dezelfde organisatie, zet dan *Settings → Member privileges → Base permissions* op **No permission**. Dan ziet elk team alleen de eigen repository.
3. **Tokens:** sta bij *Settings → Personal access tokens* fine-grained tokens toe, en kies of je ze eerst goedkeurt.
4. **Aanbevolen:** tweestapsverificatie verplicht (*Settings → Authentication security*).

### 3. Een eigen token maken (elk teamlid)

Op [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new):

| Veld | Wat je kiest |
| --- | --- |
| Token name | bijvoorbeeld *Obeya-app* |
| Resource owner | **je organisatie** (niet je eigen account) |
| Expiration | 90 dagen; daarna maak je een nieuw |
| Repository access | **Only select repositories** → de repository uit stap 1 |
| Permissions → Contents | **Read and write** |
| Permissions → Issues | **Read and write** (voor de inbox) |

Klik **Generate token** en bewaar het in je wachtwoordbeheerder. Deel het nooit.

### 4. Verbinden in de app (elk teamlid)

Open [obeyaapp.github.io/obeya-app](https://obeyaapp.github.io/obeya-app/) in Chrome of Edge. Klik rechtsboven op **○ Alleen in deze browser → Verbinden met team** en vul in:

| Veld in de app | Wat je invult |
| --- | --- |
| Eigenaar (gebruiker of organisatie) | de naam van je organisatie op GitHub |
| Repo | de naam uit stap 1, bijvoorbeeld `obeya-teamnaam` |
| Personal access token | je token uit stap 3 |
| Branch | `main` (staat er al) |
| Bestandspad in het repo | `data/obeya.json` (staat er al) |

Daarna:

1. Klik **Opslaan & testen**. Bij "Verbonden als …" is het gelukt; anders zegt de melding wat er mis is.
2. Klik **Ophalen van team**. Het demobord maakt plaats voor het bord van je team, dat de eerste keer leeg is.

### 5. Het bord inrichten (één persoon, de eerste keer)

1. Open **Instellingen** (het tandwiel rechtsboven) → **Bord** en vul de naam van het bord en de visie in.
2. Zet bij **Instellingen → Eigenaren** de namen van het team, en bij **Rollen** de rollen; wie welke rol heeft, kies je weer bij Eigenaren. Elk teamlid kiest daarna bij *Instellingen → Team en opslag* onder **Jij bent** de eigen naam.
3. Voeg op het tabblad **Bord** de thema's toe (**+ Thema**), en daaronder de doelen. Meetbare resultaten, projecten en acties kunnen ook via **+ Toevoegen** bovenaan.
4. Klik **Delen met team**. Vanaf nu ziet de rest van het team het bord na **Ophalen van team**.

Het **?** rechtsboven in de app opent de handleiding bij elk scherm, met uitleg over de Obeya-methode.

### Goed om te weten

- **Wie mag bevestigen:** met een eigen repository regel je dat in de app: bij *Instellingen → Rollen* vink je "mag bevestigen" aan bij een rol, en bij *Eigenaren* geef je mensen die rol. Iedereen met schrijfrecht kan die instelling aanpassen; spreek in het team af wie dat doet.
- **Dagelijks:** **Ophalen van team** aan het begin, **Delen met team** als je klaar bent. Hebben twee mensen tegelijk gewijzigd, dan voegt de app dat samen; alleen bij hetzelfde veld kies je zelf.
- **Een bestaand bord meenemen:** heb je een export (`.json`) uit de app, gebruik dan na stap 4 *Importeren* in de app en daarna **Delen met team**.
- **Je token en je gegevens** gaan alleen van je browser naar GitHub. De website van de app bevat geen gegevens van teams.
