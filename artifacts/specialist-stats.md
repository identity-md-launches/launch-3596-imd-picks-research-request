# IMD PICKS — stats specialist, Stage 1 of 3

Research date: **2026-12-02 UTC**, before all three scheduled starts. This report answers the stats assignment only. Event numbers and ESPN IDs come from the request; ESPN's pages returned a JavaScript verification screen, so the IDs were not independently validated. The matchup start times were independently observed on [Daily Faceoff's dated slate](https://www.dailyfaceoff.com/starting-goalies/2026-12-02), retrieved **2026-12-02T21:59:04Z**.

**Reading the evidence:** “Fact” means a source reported it, not that an independent audit proved it. “Reported confirmed” refers to the named source's starter status; “likely” and projected lines are not confirmed game sheets. UTC in each evidence row records retrieval/observation by the end of its research batch, not the time an injury happened. Historical game dates below are the source's local schedule dates. Season statistics are pregame 2026–27 regular-season figures; W–L–OTL records include overtime/shootout outcomes. GF/GA and shot rates are all-situations statistics, **not five-on-five xG**. PP/PK percentages describe past opportunities, not a probability that a team scores tonight.

**Shared advanced-stat gap:** neither [MoneyPuck teams](https://moneypuck.com/teams.htm) nor [MoneyPuck goalies](https://moneypuck.com/goalies.htm) exposed numerical tables in the browser response. The [Natural Stat Trick 2026–27 five-on-five query](https://www.naturalstattrick.com/teamtable.php?fromseason=20262027&thruseason=20262027&stype=2&sit=5v5&score=all&rate=n&team=all&loc=B&gpf=410&fd=&td=) was inaccessible. Observed during **2026-12-02T21:58Z**. Public MoneyPuck season-summary [team CSV](https://moneypuck.com/data/seasonSummary/2026/regular/teams.csv) and [goalie CSV](https://moneypuck.com/data/seasonSummary/2026/regular/goalies.csv) requests returned HTTP 403 at **2026-12-02T21:58:45Z**. No access restriction was bypassed. Therefore **GSAx, five-on-five xGF/60, xGA/60 and xG share are not observed for any of the six teams/goalies**; save percentage and shot differential do not replace them.

## 1. Tampa Bay Lightning vs Montreal Canadiens

Scheduled start: **2026-12-03T00:30Z**; ESPN ID supplied: **401892840**. Start source: [dated slate](https://www.dailyfaceoff.com/starting-goalies/2026-12-02), retrieved **2026-12-02T21:59:04Z**.

### Form and statistical baseline — reported facts

All rows below: [StatMuse matchup and its embedded December 1 AP/Sportradar preview](https://www.statmuse.com/nhl/game/12-2-2026-mtl-vs-tbl-70937), retrieved **2026-12-02T21:58:45Z**. Columns are away then home; recent scoring rates use the last ten games, season rates use 26/28 games respectively.

| Measure | Tampa Bay | Montreal |
|---|---:|---:|
| Season W–L–OTL | 16–8–2 | 14–9–5 |
| Last ten | 5–5–0 | 3–6–1 |
| Last-ten GF / GA per game | 2.9 / 2.6 | 1.8 / 2.9 |
| Season GF / GA per game | 3.42 / 2.96 | 2.79 / 3.07 |
| Shots for / against per game | 28.46 / 24.88 | 27.50 / 27.36 |
| PP / PK | 20.5% / 76.5% | 12.8% / 76.8% |
| Latest completed game | Nov 28: won 2–1 at Florida | Nov 30: lost 0–1 in OT at Utah |

**Schedule inference:** neither is on the second night of a back-to-back. Tampa has three intervening off-days; Montreal one, plus a return from Utah. These are calendar calculations from the latest-game rows, not verified flight itineraries. Tampa's next-day Ottawa trip is listed on the [NHL schedule](https://www.nhl.com/schedule/2026-12-02), retrieved **2026-12-02T21:57:19Z**; tonight is the front end of that back-to-back. A goalie rotation cannot be inferred as certain.

### History, availability and goaltending

| Status | Observation | Source; retrieved UTC |
|---|---|---|
| Historical fact | Last season's regular-season H2H: 2–2. Vasilevskiy career versus Montreal: 16–5–2, .929 SV%; last season 0–2–0, .905. | [Lightning preview](https://www.nhl.com/lightning/news/topic/nuts-and-bolts/nuts-bolts-montreal-awaits-dec-2-2026); 2026-12-02T21:58:03Z |
| Reported injuries / projection | Tampa: Cirelli questionable; Cernak, Geekie, Hagel, Hedman, Holmberg, Kucherov injured. Montreal: Kreider, Matheson, Guhle, Bolduc injured. Projected: Cirelli–Point–Guentzel; Newhook–Suzuki–Demidov. | [NHL projected lineups](https://www.nhl.com/news/tampa-bay-lightning-montreal-canadiens-game-preview-december-2-2026); 2026-12-02T21:58:45Z |
| Club update | Anderson returns after a lower-body injury. | [Montreal morning skate](https://www.nhl.com/canadiens/news/lines-and-defense-pairings-at-morning-skate-dec-2026); 2026-12-02T21:58:03Z |
| Source wording uncertainty | Hedman on IR; Kucherov and Hagel described as likely out. | [NHL status report](https://www.nhl.com/news/nhl-status-report-news-and-notes-december-2-2026); 2026-12-02T21:59:37Z |
| Likely starter | Andrei Vasilevskiy: .899 SV%, 2.48 GAA; source update 2026-12-02T18:23:34.844Z. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |
| Reported confirmed starter | Jacob Fowler: .913 SV%, 2.44 GAA; source update 2026-12-02T16:04:42.432Z, citing Renaud Lavoie. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |

**Conflict handling:** the older AP injury list on the StatMuse page still says Anderson is out; prefer the same-day club return announcement. [The Hockey News preview](https://thehockeynews.com/nhl/montreal-canadiens/game-day/game-29-canadiens-vs-lightning-battle-of-the-injured), retrieved **2026-12-02T21:59:04Z**, also retains Anderson as out and says Montreal won four of ten, conflicting with the AP/StatMuse 3–6–1. Do not mix those snapshots. NHL's “likely out” wording means the injury list is not a final game-sheet certification. The direct Lavoie post linked by Daily Faceoff was inaccessible; confirmation is attributed to Daily Faceoff, not claimed as independently read from Lavoie.

### Matchup interpretation — inference, not a pick

The baseline favors Tampa's overall shot balance, but the currently listed absences make a full-season offensive estimate poorly representative of the expected lineup. Montreal's recent scoring weakness argues against treating Tampa's missing defenders as an automatic home scoring surge. Conversely, an apparent low-scoring setup is exposed to penalties, changed defensive pairs and late empty-net goals. The conflicting career and recent H2H goalie records illustrate why historical dominance alone cannot settle this matchup.

**Handoff:** examine team totals and game totals as well as sides once a price specialist has observed the markets. First resolve Tampa's final availability and starter, check Montreal's final defensive pairs, and obtain five-on-five xG and goalie GSAx. Confidence in a directional conclusion is **LOW** because lineup and shot-quality adjustments remain unresolved. No player-prop conclusion is supported without verified usage and final personnel.

## 2. Pittsburgh Penguins vs St. Louis Blues

Scheduled start: **2026-12-03T01:00Z**; ESPN ID supplied: **401892841**. Start source: [dated slate](https://www.dailyfaceoff.com/starting-goalies/2026-12-02), retrieved **2026-12-02T21:59:04Z**.

### Form and statistical baseline — reported facts

All rows below: [StatMuse matchup and its embedded December 1 AP/Sportradar preview](https://www.statmuse.com/nhl/game/12-2-2026-stl-vs-pit-70938), retrieved **2026-12-02T21:58:45Z**. Season sample: 27 games per team.

| Measure | Pittsburgh | St. Louis |
|---|---:|---:|
| Season W–L–OTL | 9–16–2 | 14–10–3 |
| Relevant venue split | Away 4–9–1 | Home 9–4–1 |
| Last ten | 3–7–0 | 7–2–1 |
| Last-ten GF / GA per game | 2.5 / 3.2 | 3.8 / 3.3 |
| Season GF / GA per game | 2.96 / 3.56 | 3.26 / 3.19 |
| Shots for / against per game | 28.15 / 27.63 | 26.30 / 29.81 |
| PP / PK | 18.9% / 78.6% | 21.1% / 81.1% |
| Latest completed game | Nov 30: lost 3–5 at home to Columbus | Nov 28: lost 1–4 at home to Washington |
| Previous season meeting | Lost 2–5 to St. Louis | Won 5–2; Holloway scored twice |

**Schedule inference:** neither is on a back-to-back tonight. Pittsburgh has one intervening off-day and travels from home; St. Louis has three and remains at home. Those calendar comparisons derive from the latest-game rows above. They do not measure actual travel fatigue.

### History, availability and goaltending

| Status | Observation | Source; retrieved UTC |
|---|---|---|
| Historical fact | Pittsburgh is 8–3–1 in the last twelve H2H, but 0–2–1 in its last three St. Louis visits. | [Penguins club preview](https://www.nhl.com/penguins/news/game-preview-12-02-26-at-st-louis-blues); 2026-12-02T21:58:03Z |
| Earlier club status | Snuggerud and Carlo game-time decisions; Broberg expected back Wednesday after a dental procedure. | [Blues December 1 preview](https://www.nhl.com/blues/news/topic/gameday/preview-blues-vs-penguins-1222026); 2026-12-02T21:58:03Z |
| Newer beat update | Snuggerud and Carlo activated and returning. Buchnevich remains a possibility after a morning-skate incident; Stenberg or Johnston could replace him. | [Lou Korac, The Hockey News](https://thehockeynews.com/nhl/st-louis-blues/game-day/12-2-26-penguins-blues-gameday-lineup); 2026-12-02T21:59:37Z |
| Reported outs | Pittsburgh: Graves, Soderblom, Robertson, Chinakhov. St. Louis: Tucker, Dube. | [Korac lineup report](https://thehockeynews.com/nhl/st-louis-blues/game-day/12-2-26-penguins-blues-gameday-lineup); 2026-12-02T21:59:37Z |
| Projected leading lines | Pittsburgh: Rakell–Crosby–Rust; Novak–Kindel–Malkin. St. Louis: Neighbours–Thomas–Snuggerud; Holloway–McTavish–McMichael. | [Korac lineup report](https://thehockeynews.com/nhl/st-louis-blues/game-day/12-2-26-penguins-blues-gameday-lineup); 2026-12-02T21:59:37Z |
| Reported confirmed starter | Arturs Silovs: .874 SV%, 3.28 GAA; source update 2026-12-02T18:04:55.651Z, citing Josh Getzoff. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |
| Reported confirmed starter | Joel Hofer: .919 SV%, 2.35 GAA; source update 2026-12-02T19:08:16.479Z, citing Korac. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |
| Independent reporting of starts | Korac names Silovs and Hofer as starters; Murashov and Binnington as backups. | [Korac lineup report](https://thehockeynews.com/nhl/st-louis-blues/game-day/12-2-26-penguins-blues-gameday-lineup); 2026-12-02T21:59:37Z |

**Conflicts and limitations:** AP's earlier injury list still has Snuggerud/Carlo out and Rakell day-to-day ([StatMuse/AP](https://www.statmuse.com/nhl/game/12-2-2026-stl-vs-pit-70938), **2026-12-02T21:58:45Z**). Prefer Korac for the two reported returns; Rakell's projection is not a guarantee of fitness. Korac's article contains a self-pairing typo for Carlo; its lineup table instead pairs him with Cam Fowler. Do not copy the typo or treat a projection as settled. [Daily.hockey](https://daily.hockey/games/2026020446/pit-at-stl-2026-12-02), retrieved **2026-12-02T21:58:03Z**, gives Hofer 2.36 GAA versus Daily Faceoff's 2.35; the small discrepancy is unresolved, not averaged. Getzoff's direct linked post was inaccessible.

### Matchup interpretation — inference, not a pick

St. Louis has the stronger recent results, relevant venue record and reported starter save percentage. The important challenge is its negative shot balance: the recent wins do not establish dominant territorial play. Hofer's raw save percentage can reflect shot difficulty as well as goaltending; without GSAx the size of his underlying advantage is uncertain. Pittsburgh's slightly positive shot balance makes it especially unsafe to translate the standings gap directly into a large win probability.

The special-teams matchup modestly favors St. Louis on season percentages, but opportunities and current units matter. Carlo's return is a reason to reassess the lineup rather than project an unchanged recent penalty kill. Buchnevich's unresolved status can change depth and deployment. The older Pittsburgh H2H advantage and more recent St. Louis home advantage are overlapping, small samples, not independent evidence to multiply together.

**Handoff:** this is the clearest provisional home-side statistical lean of the three, with **MODERATE** confidence in that qualitative direction, not in any bet. Compare a home side with the visiting team total and broader totals after observed pricing. Challenge the lean with five-on-five xG, shot quality and confirmed final skaters; high recent scoring also creates risk for defensive or low-total conclusions. No probability or EV is computed in this seat.

## 3. Winnipeg Jets vs Utah Mammoth

Scheduled start: **2026-12-03T02:30Z**; ESPN ID supplied: **401892842**. Start source: [dated slate](https://www.dailyfaceoff.com/starting-goalies/2026-12-02), retrieved **2026-12-02T21:59:04Z**.

### Form and statistical baseline — reported facts

All rows below: [StatMuse matchup](https://www.statmuse.com/nhl/game/12-2-2026-uta-vs-wpg-70939), retrieved **2026-12-02T21:58:45Z**. Season sample: 29 games per team.

| Measure | Winnipeg | Utah |
|---|---:|---:|
| Season W–L–OTL | 14–11–4 | 15–11–3 |
| Last ten | 6–3–1 | 5–3–2 |
| Season GF / GA per game | 3.03 / 3.14 | 3.31 / 3.38 |
| Shots for / against per game | 27.03 / 27.83 | 29.14 / 25.24 |
| PP / PK | 22.5% / 73.8% | 30.8% / 71.7% |
| Latest completed game | Nov 30: lost 2–3 at home to Chicago | Nov 30: won 1–0 at home over Montreal |

**Schedule inference:** one intervening off-day for each, so neither is on the second night of a back-to-back. Winnipeg travels from home; Utah remains home, based on the latest-game rows. [Winnipeg's club preview](https://www.nhl.com/jets/news/topic/jets-news/gameday-jets-at-mammoth-x2488), retrieved **2026-12-02T21:58:03Z**, describes a three-game trip ending with Vegas/Anaheim on consecutive days. That later back-to-back is not tonight's rest situation.

### History, availability and goaltending

| Status | Observation | Source; retrieved UTC |
|---|---|---|
| H2H fact | Nov 23: Winnipeg won 4–2 despite being outshot 15–35; Vilardi scored a hat trick. Both teams went 0-for-2 on the PP. | [Official combined game notes, H2H/game logs](https://media.d3.nhle.com/image/private/t_document/prd/ermduf8avnhhez3nv6i3.pdf#page=62); 2026-12-02T21:58:45Z |
| Special-teams denominators | Winnipeg PP 18/80; PK allowed 21/80. Utah PP 28/91. | [Official combined notes, power-play and penalty-kill sections](https://media.d3.nhle.com/image/private/t_document/prd/ermduf8avnhhez3nv6i3.pdf); 2026-12-02T21:58:45Z |
| Recent-form context | Winnipeg finished November 10–4–1, but lost its last two in regulation. | [David Minuk, Illegal Curve](https://illegalcurve.com/game-30-winnipeg-jets-vs-utah-mammoth-pre-game-report/); 2026-12-02T21:58:45Z |
| Projected leading lines | Winnipeg: Connor–Scheifele–Vilardi; Perfetti–Barron–Mercer. Utah: Keller–Trocheck–Crouse; Lee–Cooley–Guenther. Utah projection is explicitly based on its previous Montreal game. | [Illegal Curve pregame report](https://illegalcurve.com/game-30-winnipeg-jets-vs-utah-mammoth-pre-game-report/); 2026-12-02T21:58:45Z |
| Provisional injury feed | Winnipeg outs: Rosen, Namestnikov, DeMelo, Bjugstad. Utah outs: Lamoureux, Sergachev, Marino, Schmidt, Schmaltz, Carcone; Cooley and But day-to-day. | [StatMuse injury panel](https://www.statmuse.com/nhl/game/12-2-2026-uta-vs-wpg-70939); 2026-12-02T21:58:45Z |
| Likely starter | Stuart Skinner: .889 SV%, 3.11 GAA; source update 2026-12-02T17:52:11.586Z, citing Mitchell Clinton. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |
| Likely starter | Karel Vejmelka: .874 SV%, 3.04 GAA; source update 2026-12-02T17:51:39.607Z, citing Cole Bagley. | [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-02); 2026-12-02T21:59:04Z |
| Goalie-stat conflict | Utah's own preview reports Vejmelka .877 SV%, 3.04 GAA, 9–7–2. | [Utah club preview](https://www.nhl.com/utah/news/utah-hosts-winnipeg-in-divisional-matchup-game-preview-12-2-26); 2026-12-02T21:58:45Z |

**Source assessment:** treat neither goalie as formally confirmed. Illegal Curve reports Skinner in net via Mike McIntyre; that supports the likely selection, but Daily Faceoff still labels it likely. The directly linked Clinton and Bagley posts were inaccessible. The .874/.877 Vejmelka conflict remains unresolved; use the club figure as the preferred descriptive baseline, not a secretly averaged input. Cooley and But appearing in projected lines does not resolve their day-to-day flags. Utah's complete final lineup and current PP deployment remain unanswered.

The official notes also disagree internally on Connor's season shots: **121** in the skater table versus **120** in the season-leaders section ([same notes](https://media.d3.nhle.com/image/private/t_document/prd/ermduf8avnhhez3nv6i3.pdf), retrieved **2026-12-02T21:58:45Z**). Do not build a finely calibrated shot prop from that unreconciled count. The notes were readable as extracted text; the tool could not render their PDF screenshots, so no visual-table verification is claimed.

### Matchup interpretation — inference, not a pick

Utah's shot balance and power play provide a statistical case for the home attack, but Winnipeg's stronger last-ten results point in the other direction. The last H2H score conceals a large shot imbalance; it supports caution about simply repeating the previous winner. Raw shot volume alone cannot establish that Utah had the better chances, because five-on-five shot quality was not observed.

Each penalty kill has been vulnerable. More power-play opportunities would favor a higher-scoring path, while Utah's injury list makes its season PP rate a questionable estimate of the current unit. The opposing paths cannot be resolved by extrapolating Utah's latest shutout. Neither the recent shutout nor the previous H2H score justifies a strong total conclusion by itself.

**Handoff:** compare game/team totals and sides only after the actual line and price are observed. Confirm both starters, resolve Cooley/But and the available Utah defenders, verify the PP units, and obtain five-on-five xG/GSAx. Confidence in a directional conclusion is **LOW**. Player shots/points require reconciled counts and deployment; no supported player-prop selection is made here.

### Cross-event handoff — specialist interpretation

Event **2** has the clearest provisional directional evidence and should be reviewed first. Events **1** and **3** remain too dependent on lineup and goalie uncertainty to rank confidently against each other. This is a research-priority ordering, not a ranking of value or strongest bets. Risk remains material in every event, and no outcome or profit is guaranteed.

The next assignments must observe prices and market rules, then estimate probabilities and EV with uncertainty. An eventual full-game outcome must explicitly include OT/shootout unless the market is regulation-only; this report's historical wins must not be used as regulation-win frequencies. No cross-game independence or parlay probability has been established. Shared modeling errors could affect several selections together, and same-game totals, team totals and player points can be correlated.

## Agent

- **Stage actually run:** Stage 1 only — stats/history/form/H2H/matchups/injuries/lineups/schedule specialist, this assistant's own seat. Research used web search, accessible source pages, public-data requests, local writing and local checks.
- **Model:** GPT-6, as identified by the session instructions; an exact deployment/build identifier was not independently exposed.
- **Other agents/stages:** no separate specialist, subagent, pricing stage or independent risk reviewer ran. Tool calls are not agents. No claim of multi-agent agreement is made.
- **Findings:** event 1 requires substantial lineup adjustments; event 2 has a provisional St. Louis lean challenged by shot balance; event 3 has competing recent-form, shot-volume and special-teams signals. These are qualitative interpretations of the cited evidence, not calibrated probabilities.
- **Disagreements:** source conflicts are documented per event, including stale injury labels, differing H2H windows, goalie statistics and an inconsistent player shot count. No inter-agent disagreements exist because no other agent ran.
- **Gaps:** GSAx and five-on-five xG unavailable; three starters remain likely rather than reported confirmed; final game sheets and some injury statuses unresolved; ESPN IDs remain requester-supplied. Full period splits, verified player usage and complete historical H2H distributions were not established. Source retrieval is not independent certification of data accuracy.
- **Calibration:** the request supplies a settled value-pick record of 2 wins, 0 losses and 25 void/no-pick entries, mean stated p 73.2% versus 100% hit rate, winner calls 4/7 and Brier 0.180. These are requester-provided, not independently audited here. Two settled value decisions are insufficient to justify increasing confidence; void/no-pick entries are not wins. The record was not used as evidence about any matchup or to manufacture a probability correction.
