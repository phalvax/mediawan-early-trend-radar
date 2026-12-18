# 🔭 Atlas — spotting stories and creators before the screen buys them

> When a platform announces a screen adaptation, it spotted the work months, often years, earlier. A team prototype that looks where stories are *made* (game jams, fan-fiction archives, small YouTube horror worlds, short-film and animation communities) so that a scout sees a work or a creator while it is still a niche, and every claim stays dated and sourced.

**Albert School × Mediawan · Business Deep Dive "From Social to Screen" · 23 Nov – 11 Dec 2026 · team of 4 · finalist, presented at the final at Mediawan**

> 🔒 **Carried out under the case's confidentiality rules.** The brief, the client's feedback, the code, the data snapshots and the deliverables stay private. This page describes the problem, our approach and the backtest results we obtained **on public data only**. It contains no client data and no client document.

---

## The problem
Mediawan is an independent French audiovisual group (fiction, entertainment, documentaries, animation). Cultural trends now appear on YouTube, fan-fiction archives, indie-game pages or web-fiction platforms long before they reach the mainstream. By the time a title tops a public ranking, a competitor has usually optioned it, and the rights are expensive.

The decision the radar serves: **which genre to move into, which work to option and which creator to approach, before a competitor does.**

Our first version measured how far ahead of an *audience peak* a signal fired (28 days on our pilot case). The first review showed that this was the wrong yardstick: a rights negotiation takes months, so a useful radar must be **one to three years early**. From then on, every lead time is measured against the **first public screen deal**, not against popularity.

## Our reading of the brief: blind spots, very early
Mediawan's editorial teams already know what is trending. What they cannot do themselves is watch the hundreds of small places where stories are born. So we set ourselves two goals:

1. **Show the blind spots**: places their teams cannot search by hand (indie game jams and devlogs, fan-fiction archives, animation work-in-progress forums, short-film selections, small creators), and leads with a niche audience and **no buyer seen yet**.
2. **Go very early stage**: listen where people *create*, not where they *buy*. A casting call, a first pilot or a devlog is visible before any search curve or sales ranking.

| | Post-trend data | Pre-trend data |
|---|---|---|
| Examples | sales, bestseller lists, search volume, signed deals | new fan works, new creators on a world, jam entries, devlogs, casting calls |
| When it moves | once the work is in fashion | while the work is being made |
| Our use | **ground truth**, to measure how early we were | **detection** |

## What we built
```mermaid
flowchart LR
    A[Registry of 56 places<br/>where stories are made] --> B[43 free public feeds<br/>title · link · date only]
    B --> C[Word lists<br/>casting call · our pilot · devlog]
    C --> D[Hints to verify<br/>the scout's morning queue]
    D --> E{Scout review}
    E -- worth a look --> F[Lead with dated public evidence<br/>work · niche · creator]
    E -- no --> X[Dropped]
    F --> G[Shortlist with status,<br/>owner and frozen date]
    H[Deal ledger<br/>competitors' public deals] --> I[Backtests:<br/>lead time and false alarms]
    F --> I
    G --> J[Forward test:<br/>were our picks right in 6–12 months?]
    F --> K[Optional local AI brief<br/>3 sentences, numbers checked]
```

| Workstream | What it involved |
|---|---|
| **Scope, chosen by data** | Every film and series of 2015–2025 recorded in Wikidata as "based on" another work (3,606 films, 4,109 series): books lead, born-online works are marginal but rising (3 adaptations in 2015, 24 in 2025). Scope: stories before they become books or screen projects, and the creators behind them |
| **Source registry** | 56 candidate birthplaces, each with its terms of use read and cited; 43 read automatically, the rest manual or excluded (platforms whose terms forbid collection were never scraped, even for a test) |
| **Atlas, the scout's tool** | Radar of 32 qualified leads (works, niches, creators) with their first dated public evidence and a next action; 17 of them flagged as **blind spots** (niche audience, no buyer in our evidence); genre view; sources inbox; shortlist with follow-up |
| **Deal ledger** | Competitors' public screen deals, used as ground truth: for each one, which open signal came first, and how early |
| **Backtests** | Rules and cases fixed *before* each measurement, and always **never-adapted controls** next to the adapted cases |
| **Talent** | Archived copies of public YouTube channel pages to measure a creator's size the year before a first screen credit |
| **Local AI brief** | A free model on a laptop drafts 3 sentences per lead from its evidence only; any number absent from the evidence gets the brief rejected |
| **Cost** | **€0 to run**: free APIs, public pages, a laptop. A separate investment study ranks paid sources by the step they improve |

## Backtest results (public data)

| Signal | Kind | Adapted cases seen ≥ 6 months before the deal | Never-adapted controls that also fired |
|---|---|---|---|
| Google Trends, genres, since 2004 | attention | 4 of 6 genres | **7 of 7** |
| Wikipedia views, genres | attention | 2 of 5 genres | **7 of 7** |
| Wikipedia views, 18 internet-born works | attention | 3 of 6 works | **9 of 9** |
| New fan works per month on AO3 (official 2021 data release) | **creation** | **4 of 6 works, up to 7 years ahead** | **8 of 8** |
| Rising AO3 fandoms picked by the rule, list frozen as of Jan. 2021 (forward test) | **creation** | **4 of 18** got a screen deal by 2026 | **0 of 14** size-matched stable fandoms |
| Distinct creators making videos about a horror world | **creation** | *Backrooms* 324 days before A24; *The Mandela Catalogue* 1,107 days before Amazon MGM | **0 of 6** comparable worlds |
| All open signals, on our deal ledger | mixed | **10 of 22** measurable deals | see above |

Two more measurements:
- **Indie games:** *Amanda the Adventurer*, now a Blumhouse film project, was public as a free game-jam entry about **4½ years** before the deal; across 9 game-to-screen deals, the game was visible 8 months to 11 years before.
- **Talent size:** French YouTubers had a median of about **527,000 subscribers** the year before their first screen credit, and 9 of 11 were under one million. An order of magnitude for where to look, not a rule (11 cases, all successes).

The pilot of our first version (*Solo Leveling* on AniList) fired 23 months before the anime announcement, but on 40 works the same rule flagged 11 of 20 adapted works **and** 14 of 20 equally popular works never adapted. That result is what pushed us to add controls to every test.

## What we concluded, and told the client
1. **Open signals detect, they do not select.** Every living community grows, so growth alone fires on almost everything, adapted or not. Attention signals (searches, Wikipedia) also arrive late, because a trend gets its name late.
2. **Creation signals see earlier.** Counting new fan works or new creators gives years of lead time, which is exactly what a rights negotiation needs. That is the case for buying data from the places where stories are born (a data partnership), rather than more search or sales data.
3. **One exploratory sign of selection.** When the rule picks the cases itself, the rising fandoms of early 2021 got 4 deals in 18, against 0 in 14 stable fandoms of the same size (p = 0.085, small sample, two unverified deals on the control side). A lead to confirm, not a proof.
4. **So Atlas detects and the scout chooses.** The tool surfaces dated evidence from places the team cannot watch; the decision (does the rights holder want to sell, what are buyers looking for, does the story fit a screen) stays human. Every saved lead keeps its date, so the shortlist becomes a forward test the client can check in 6 to 12 months.

## My role
**Sources and backtests**, and part of the team's tooling:
- researched where trends are born and split sources into pre-trend and post-trend; built the source registry with a terms-of-use review for each candidate;
- ran most of the backtests: genre radar on Google Trends and Wikipedia, AO3 creation speed, deal ledger, indie-game lead times, talent size from archived pages, scope study on Wikidata, YouTube query tuning;
- measured the local AI brief (cost, time, errors);
- set up the team workflow: one repository, a journal entry required on every commit (git hooks), tests before every push, CI, and AI sub-agents including a "scope guardian" that challenged each design change against the client's feedback;
- presented the **Sources** and **Backtest** part, and the Sources tab of the tool, at the final.

## What I take away from it
- **Measure against the decision, not the hype.** Lead time only means something against the moment a competitor signs.
- **No backtest without controls.** Our early "wins" all fired on the never-adapted cases too; showing that honestly was more convincing than hiding it.
- **Fix the rule before looking at the data.** Cases, thresholds and success criteria were committed before every measurement.
- **Detecting is not choosing.** A good radar widens what a team can see; it does not replace editorial judgment.
- **Respect the terms, even for a test.** A result built on a breach of a platform's terms could never be used by the client.

## Skills
| Area | Tools & methods |
|---|---|
| Data collection | Public APIs (YouTube Data API, Wikimedia, Wikidata SPARQL via QLever, Open Library), RSS feeds, official data dumps (AO3), Internet Archive CDX, terms-of-use review |
| Analysis | Backtesting with negative controls, pre-registered protocols, forward (prospective) test, time series, Fisher's exact test |
| AI | Local LLM with Ollama (`gemma3:4b`), OpenAI-compatible API, automatic fact checks on generated text |
| Apps | Python (standard library only), SQLite, local JSON API, HTML / CSS / JavaScript, Reveal.js |
| Engineering | Git & GitHub, git hooks, unit tests, GitHub Actions, Claude Code sub-agents |
| Business | Rights and option economics, data investment study, client presentation in English |

`Python` `backtesting` `trend detection` `Wikidata` `YouTube API` `AO3` `SQLite` `Ollama` `GitHub Actions`

---

### 🇫🇷 En bref
Cas d'entreprise Albert School × Mediawan (Business Deep Dive « From Social to Screen », novembre-décembre 2026, équipe de 4, finaliste, présenté en finale chez Mediawan). Atlas aide un scout à repérer des œuvres et des créateurs **là où les histoires se fabriquent** (game jams, archives de fanfictions, petites chaînes YouTube, festivals de courts-métrages), bien avant les classements, pour que Mediawan puisse négocier des droits ou approcher un talent avant ses concurrents. Notre objectif pour Mediawan : lui montrer **ses angles morts**, les endroits qu'il ne peut pas surveiller lui-même, et aller chercher **très tôt**. Nos backtests sur données publiques montrent que les signaux de création voient venir les adaptations jusqu'à 7 ans avant le contrat, mais qu'ils se déclenchent aussi sur des œuvres jamais adaptées : l'outil détecte, le scout choisit. J'étais responsable des sources et des backtests. **Projet soumis aux règles de confidentialité du cas** : brief, retours du client, code, données et livrables restent privés.
