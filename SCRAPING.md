# Importing tournaments

How to find upcoming Portuguese chess tournaments and get them onto the site,
written for whoever does the next import run.

The scripts fetch, compare and submit. A human decides what is worth
publishing and fills in what the sources don't carry. That review step is not
optional — see [Traps](#traps) for why.

## The run

```bash
# 1. fetch everything upcoming
python3 scripts/scrape_chess_results.py scrape --out /tmp/cr.json   # ~3 min
python3 scripts/fetch_sources.py --out /tmp/sources.json            # ~1 min

# 2. what is NOT on the site yet?
python3 scripts/gaps.py /tmp/cr.json /tmp/sources.json --out /tmp/missing.json

# 3. READ /tmp/missing.json and edit it — see Review checklist below.
#    Expect to fill in time controls by hand: no source carries them reliably.

# 4. dry run, then send. Lands in the pending queue; nothing goes live.
python3 scripts/scrape_chess_results.py submit /tmp/missing.json --dry-run
python3 scripts/scrape_chess_results.py submit /tmp/missing.json --ledger scripts/submitted.json
```

Then open `/admin` and approve, edit or reject each one. **Don't approve them
yourself:** the maintainer accepts each one.

Corrections to tournaments already on the site go the same way: through the
public form (`POST /torneios/<id>/corrigir`, the "Corrigir ou acrescentar
informação" link), with only the changed fields, their `seen_<field>` values,
a note and the source link. They then wait under **Correções pendentes**. Use
`admin_edit.py` only when the maintainer asks for a specific edit.

`--ledger` defaults to `submitted.json` **in the current directory**, so pass
`scripts/submitted.json` from the repo root or the ledger won't see past runs.

### Sources the scripts don't read — check these by hand every run

The scripts cover chess-results, the Portugal Chess Tour, AX Lisboa and the
FPX calendar index. These find the rest; details under [Sources](#sources).

| Where | What to look for |
| --- | --- |
| `https://ratings.fide.com/a_tournaments.php?country=POR` (header `X-Requested-With: XMLHttpRequest`, body has a UTF-8 BOM) | events registered before they reach chess-results |
| `https://clubes.fpx.pt/listagens/lista_torneios_busca.php` | homologated opens and *Provas regionais* |
| `https://clubes.fpx.pt/fpxcalendario_ics/000102…21:000102…21:FVJ` | the FPX club iCal feed (sparse; see below) |
| `https://fpx.pt/site/public/uploads/regulamentos/Calendario-Nacional-2026-2027.pdf` | tie-breaker for every national date |
| `https://www.axsetubal.pt/calendarios.html` | AX Setúbal season; compare its "última atualização" date |
| `https://www.postal.pt/?s=xadrez`, `https://www.viralagenda.com/pt/tags/xadrez` | local opens announced in the press |
| `https://chess-results.com/fed.aspx?lan=10&fed=POR` (+ `&bdld1=N`), plain GET | the last ~50 updated tournaments per district, including ones that already started. Catches retitles such as "… - CANCELADO" (the Atmosfera M of 20/11/2026) that the "upcoming" scrape drops |
| `https://portugalchesstour.fpx.pt/calendario/` event pages and `https://fpx.pt/site/destaques/1` | venues and organizers of PCT opens, and the season list with a ritmo code (CL/SR) per event: it caught Braga's 2027 open listed at 90 + 30 when the FPX says SR. Its links go to `/site/historico/<prova>/<edição>` pages, which may carry the season's regulation |
| `https://www.montepio.org/?s=xadrez` | Montepio's Atmosfera M dates. Its pages say members only; the regulation on chess-results is what counts |
| `http://gxalekhine.weebly.com/` | GX Alekhine (Lisboa) posts each tournament with its regulation PDF about ten days ahead: both Christmas events of 2026 (posted 8/12) |
| `https://cxsintra.pt/dados/calendario.json` | CX Sintra's national calendar as public JSON (since 2026-12-14): ~250 events merged from chess-results, FPX and AXL, with time control, rounds, venue and round dates. Not a primary source, but a quick cross-check |
| Regulation PDFs attached on chess-results (`UploadData.aspx?...`) | venue town, time control, start time, who may enter |

Then re-check the [Dead ends](#dead-ends) table and date each row you looked at.

All four scripts use only the Python standard library, so they run without the
app's virtualenv. The tests need pytest (`.venv/bin/pytest tests/`).

## The scripts

| Script | What it does |
| --- | --- |
| `scrape_chess_results.py` | `scrape` pulls chess-results.com; `submit` POSTs a reviewed file to `/submeter` |
| `fetch_sources.py` | The other sources: Portugal Chess Tour, AX Lisboa, FPX national calendar |
| `gaps.py` | Diffs candidates against the site; prints coverage and what's missing |
| `admin_edit.py` | Fixes tournaments already on the site |

`fetch_sources.py` and `scrape_chess_results.py scrape` write the same JSON
shape, so `gaps.py` and `submit` take either.

### Deduplication

`submit` skips a tournament twice over, so re-running is safe:

- **already published** — title + date against `/calendario.ics`
- **already sent** — `scripts/submitted.json`, the ledger

The ledger key is a normalized title (lowercased, accents and punctuation
stripped) plus the date. **A retitled tournament therefore looks new.** If you
rename something between runs you will submit a duplicate — which is what
`gaps.py` is for: it matches loosely (same date plus a shared distinctive
word), so it catches renames the ledger misses.

### `gaps.py` and the pending queue

It reads the site from the **admin dashboard** when `.env` has credentials, so
tournaments still awaiting approval count as covered. Without credentials it
falls back to the public `.ics`, which only lists approved ones — then
anything pending looks missing. `--public-only` forces the fallback.

Matching is deliberately loose. A false "already there" silently drops a
tournament; a false "missing" only costs you a look. Loose is not blind,
though: a shared *generic* word ("xadrez", "jovens", "rápidas") on the same
day proves nothing on its own — "46º Dia Xadrez Fábrica da Pólvora de
Barcarena" once passed as the Figueira da Foz festival over "xadrez" — and
titles naming a different ritmo, or team against individual, never match. The
FPX holds the national Feminino de Rápidas and Feminino de Semi-Rápidas on the
same day under near-identical titles. `tests/test_scraping.py` pins these.

Some entries come back as "missing" on every run although they are handled.
Recognise them and move on (as of 2026-11-25):

- the European Rapid/Blitz/960 championships: the sources use English titles,
  the site uses "Campeonato Europeu de …"
- Pizzarte's 960: chess-results says 13/11, the site has the organizer's 12/11
- FIDE's per-section youth entries (`CD Lisboa Jovens … - U12`) are covered by
  one site entry per championship
- team-league fixtures, Taça da AXL rounds, school events: deliberately left out.
  So are the SXAAC's "Liga RedeMaior Engenharia" (Coimbra, team round robin of
  11 rounds, 28/11 to 05/06) and the "Torneio Interno Cine Clube Torres Novas"
  (its regulation says CCTN players only)
- held, as of 2026-12-14: "I Torneio do Franco" (Mirandela) and "VII Torneio
  de Natal das Torrinhas" (Loulé), which exist only on FIDE with no venue or
  regulation; "Chocolate e Pipocas – Leça" and "I Torneio de Lentas AAUAv –
  Federados" (Aveiro), whose chess-results pages don't say who may enter; and
  AXRAA's "Torneio da Juventude", a season-long youth event under way since
  31/10
- the VII Torneio de Xadrez do Arunca (Soure, 01/05/2027): the maintainer
  rejected it (#82). Don't send it again unless they ask

The loose match can also be **wrong the other way**. On 2026-11-25 the ACXA's
"Campeonato Distrital … Clássicas Individual Jovens/Veteranos" (Algarve, 19/12)
counted as covered because AX Lisboa's clássicas championships share the date
and 75% of the words, all generic ("campeonato distrital clássicas individual
2026 2027"). Neither Algarve event was on the site. When an association
championship looks covered, check that the region matches.

### `admin_edit.py`

```bash
python3 scripts/admin_edit.py --find "Benfica"        # get the id
python3 scripts/admin_edit.py 34 --show               # current values
python3 scripts/admin_edit.py 34 --set "location=Pavilhão X, Lisboa" --dry-run
```

The admin edit form rewrites **every** column from the POST body, so anything
left out is stored empty. The script reads the current values first and
overrides only the fields you name — don't hand-roll that POST.

**Login is rate-limited to 5 attempts per 15 minutes per IP**, and each
invocation logs in once. For several edits, write one script that imports
`admin_edit`, logs in once and loops. Test against a throwaway instance first:

```bash
DATABASE_URL=sqlite:///tmp/t.db ADMIN_USERNAME=admin ADMIN_PASSWORD=testpw \
  SECRET_KEY=test SESSION_HTTPS_ONLY=false \
  .venv/bin/uvicorn app.main:app --port 8766
```

## Sources

### chess-results.com — the bulk of the listings

Everything `scrape_chess_results.py` uses. Date, venue, time control,
organizer, rounds, often a regulation PDF.

- Federation listing: `https://chess-results.com/fed.aspx?lan=10&fed=POR`
  (`lan=10` is Portuguese)
- Per-district: `&bdld1=N`, codes 3–22 for Aveiro…Madeira (see `DISTRICTS` in
  the script). Codes 0–2 are other/national and carry **no** district.
- Detail page: `tnr<ID>.aspx?lan=10&turdet=YES` — `turdet=YES` renders the
  details table.

**The "upcoming" filter is an ASP.NET postback, not a query string**: you POST
the form back with its own hidden state echoed (`__VIEWSTATE`,
`__VIEWSTATEGENERATOR`, `__EVENTVALIDATION`) plus `combo_tur_sel=2` (within 7
days) or `3` (later). `list_upcoming_ids()` does this. The server drops
connections under load, so `fetch()` retries.

Regulations are linked **relative to the page** (`UploadData.aspx?...`) and
must be absolutized or the site rejects them.

### Portugal Chess Tour and AX Lisboa — iCal feeds

Both run WordPress "The Events Calendar", which publishes a clean iCal feed
with venue addresses:

- `https://portugalchesstour.fpx.pt/calendario/lista/?ical=1`
- `https://axadrezlisboa.pt/eventos/lista/?ical=1`

Reading the feed beats scraping their HTML, and it is what `fetch_sources.py`
does. **If another association turns out to run the same plugin, adding it is
one line in `SOURCES`** — look for a `/eventos/lista/?ical=1` or
`/calendario/lista/?ical=1` URL. That is the cheapest way to widen coverage.

The Portugal Chess Tour is the FPX's circuit of open tournaments and was
**missed entirely on the first import**; it then corrected venues, organizers
and time controls that neither chess-results nor the main FPX site had. It
often links the *previous* edition's regulation — the dates on the page are
current, an attached PDF may be a year old. **The venue can be stale too:** on
2026-11-25 the feed still placed the Pombal open (feed title "XIV Open") at the
Bombeiros Voluntários, while the 2026 regulation attached on chess-results
(`tnr1397991`, created 22/11) moved it to ADAC, Charneca. A newer regulation
beats the PCT page.

iCal all-day events use an **exclusive `DTEND`** (one past the last day).
Getting that wrong adds a phantom day to every multi-day tournament.

### FPX — the national calendar

`https://fpx.pt/site/calendario`, the authoritative list of national
championships and cups. A bespoke site with no feed, so `fetch_sources.py`
parses the HTML: event pages are `/site/calendario/<prova>/<edicao>`, and the
content starts at the first `<h1>` and ends at the share/back links.

Many 2027 events have a confirmed date but **no venue yet**. Some pages carry
a stale edition number or a previous season's regulation — check the
regulation's year against the event. The pages also drop the "de" particles
inconsistently (`18 a 23 dezembro de 2026`), which is why the date regex
treats every one of them as optional.

Time controls live in the regulation PDFs. Extract with `pdftotext -layout`.

**The event page's free text can still carry last season's day.** On
2026-11-01 the Taça Clubes Formadores page said 19 September and the Amador
Rápidas page 7 September, both the 2025/26 days; the site took them from
there. The tie-breaker is the FPX's own season calendar, the **Calendário
Nacional** PDF linked from `https://fpx.pt/site/nacional/calendario`
(2026/27: `/site/public/uploads/regulamentos/Calendario-Nacional-2026-2027.pdf`,
read it with `pdftotext -raw`; `-layout` scrambles the rows), which agrees
with the date on the calendar index. Check every national date against it.
**But the PDF is only refreshed occasionally** (still "Atualização a 22 de setembro
de 2026" on 2026-12-14). A newer event regulation beats it. The Mestres/Honra
regulations of 27/11 moved the start to 17/12 at the Hotel Pombalense in Pombal.
The event page, chess-results and the FPX iCal agreed. The PDF and FIDE still
said 18/12.
The same pages also link old regulations as placeholders (`RegCNRE21-22`,
`Reg-CNAmador_23-24`); leave `regulation_url` empty until the season's own is
out. Several championships share a day under near-identical titles (Feminino
and Amador Rápidas + Semi-Rápidas, youth individual + team Rápidas) — each is
its own entry.

### FIDE — registrations, earlier than anywhere else

- `https://ratings.fide.com/a_tournaments.php?country=POR` — since October
  2026 this returns an **empty body** unless the request carries
  `X-Requested-With: XMLHttpRequest`; with it, it returns JSON
  (`{"data": [[id, name, city, system, start, end, …], …]}`).
- `https://ratings.fide.com/tournament_information.phtml?event=<N>` — parse
  the `<tr>` pairs for name, city, dates, system, time control, arbiter.

Events are registered here before they reach chess-results, so this is where
you find things early. Not automated: the yield is low and needs judgement.

**FIDE's time controls are often the category default rather than the real
one.** When FIDE disagrees with chess-results or a regulation, FIDE is usually
wrong. Cities are sometimes placeholders too — the European championships in
Portimão were listed as "Lisbon". **Dates of national championships can be off
too:** on 2026-11-12 FIDE had the Veteranos Rápidas/Semirrápidas on 10 and 11
June and the CN Rápidas Equipas on 19 June. The Calendário Nacional (and the
site) say 11, 12 and 20 June. Its youth team events also carry dates a day
off from the AXL feed. Believe the Calendário Nacional.

### FPX club platform — open-tournament list, iCal feed, regulations

Found 2026-10-17. Most of `clubes.fpx.pt` sits behind a club login, but three
parts are public and carried tournaments that no other source had yet:

- **Open-tournament list:** `https://clubes.fpx.pt/listagens/lista_torneios_busca.php`,
  the FPX's homologated opens with dates, rhythm, organizer, chess-results and
  regulation links. The HTML never closes its `<tr>`/`<td>` tags, so split on
  `<tr class=linfil>`. As of 2026-11-01 a second table, **Provas
  regionais**, lists association championships (the AX Viseu e Beiras youth
  championships were only here and on FIDE). It has no PCT column, so its
  cells sit one place to the left. Dates carry no year (`28-Nov a 01-Dez`).
- **iCal feed:** `https://clubes.fpx.pt/fpxcalendario_ics/<oficiais>:<outras>:<flags>`
  (plain `http://` now answers with a 301 to it; `fetch()` follows it, `curl`
  needs `-L`),
  built by the form at `https://clubes.fpx.pt/fpxcalendario`. Each list is
  two-digit region codes from `00` (Nacionais) to `21` (Internacionais); the
  flags `J`, `V`, `F` add youth, veteran and women's events. Everything is
  `000102…21:000102…21:FVJ`. Events are timed rather than all-day, and the
  description names the regulation. `parse_ical` reads it, so adding it is one
  line in `SOURCES`. **On 2026-11-12 the feed looked frozen:** every event
  carried `DTSTAMP 20260929`, and nothing was listed between 12 November and
  the national events of December, although the open-tournament list had
  several. On 2026-11-20 it was updating again (`DTSTAMP` up to 20261117, and
  20261121 on 2026-11-25, 20261213 on 2026-12-14) but
  still sparse, with a year typo (Supertaça AXDC on 2027-11-21). Use the list
  as the primary source and the feed as a backup.
- **Regulations:** `/provas/regulamentos/<DIST>_<season end>_<code>.pdf` for
  association championships (`POR_2027_CDSR` is AX Porto's 2026/27
  semi-rápidas) and `/provas/homologadas/<file>.pdf` for opens. Links can be
  mistyped: the list pointed at `ALG_2007_CDSR.pdf`, the file is
  `ALG_2027_CDSR.pdf`. Its chess-results links can be wrong too: Lagoa's
  "Dia Mundial do Xadrez" pointed at `tnr1496708`, a GXP circuit event
  (2026-10-23). Check the title on the page you land on. Its ritmo codes can
  be wrong too: the same event is marked `SR`, but its regulation says
  5 + 3 blitz.
- **Regulations here go stale.** The GXP circuit's copy (12 March 2026) was
  superseded by a revised one attached to chess-results `tnr1527718`
  (25 October 2026): new stages, moved dates, 21h30 start. For circuits,
  read the newest regulation on chess-results and the note at the top of each
  stage's page. On 2026-11-25 that note (on `tnr1548789`, updated 23/11) moved
  the 11th stage from 11/12 to 08/01 and the 12th to 15/01, while the attached
  regulation was still the May one and FIDE still had the old days.

Homologation asks clubs to register an event at least 15 days ahead, so the
open-tournament list only fills in two or three weeks out — re-read it on
every run.

The 2026-10-17 run found the Philanderkas (Chaves) and Cucujães opens, the
Setúbal and Algarve semi-rápidas championships, and the remaining dates of the
GXP Campeãs Mundiais circuit here. The first four were also on FIDE; none were
on chess-results yet.

## Coverage

`gaps.py` prints a figure per source. As of the 2026-11-01 run, before that
run's additions, against a site with 111 published tournaments:

| Source | Covered |
| --- | --- |
| Portugal Chess Tour | 7/7 |
| FPX national calendar | 27/35 |
| chess-results | 15/34 |
| FIDE registrations | 33/50 |
| AX Lisboa | 12/29 |

That run added 18 tournaments and corrected 22. The sources not in the
scripts — the FPX club list, FIDE, the GXP regulation — produced a third of
the additions and most of the corrections.

The AX Lisboa number is low because its feed carries school tournaments and
round-by-round league fixtures that are deliberately not published here — see
[What to leave out](#what-to-leave-out). Don't chase 100%; read what's missing
and decide.

## Field conventions

### Time control — read this carefully

Portuguese chess vocabulary does not map onto the English terms:

| Portuguese | What it means | Typical value |
| --- | --- | --- |
| **Clássicas** | classical | `90 + 30` |
| **Semi-rápidas** | rapid | `10 + 5`, `15 + 5` |
| **Rápidas** | **blitz** | `3 + 2` |

"Rápidas" is *blitz*, not rapid. This is the easiest mistake to make and it
has already happened: the Braga tournament went up as `90 + 30` when it is
`15 + 3`.

Format is `minutes + seconds-of-increment`. No increment → `15 + 0`.
Multi-period controls stay long-form: `90/40 + 30 + 30`.

`parse_time_control()` normalizes the many ways chess-results writes this and
deliberately leaves anything it doesn't recognise untouched, rather than
inventing a plausible-looking wrong answer. **No feed carries a time control
at all** — `fetch_sources.py` leaves it empty so the review step and `gaps.py`
both flag it.

The site's ritmo filter sorts tournaments into these three groups by reading
the first `X + Y` in this field, so the format is not just cosmetic. Base +
increment up to 10 is Rápidas, under 60 Semi-rápidas, 60 or more Clássicas
(FIDE's limits). Edge cases follow those limits too: `10 + 0` and `5 + 5`
count as Rápidas, and `30 + 30` as Clássicas. A time control without an
`X + Y`, like `a definir` or `2h + 30s`, drops out of every group, so the
tournament only appears when no ritmo is picked. `ritmo_of()` in
`app/view.py` gives the group for any text.

### Everything else

- **title** — official name, cleaned. Strip embedded dates, times and prize
  clutter (`(4 de Outubro, Domingo, 15:00)`, `26/11 - 02/12 (13000€ IN
  PRIZES)`). Convert ALL CAPS to normal capitalization. Keep the edition
  number. Max 200 chars.
- **district** — from the venue's **municipality**, not from whatever category
  the source filed it under. One of the 20, or `Nacional`.
- **location** — venue + town, and it must name the town. Max 200.
- **date** — `YYYY-MM-DD`, the start date.
- **description** — 1–3 short sentences in Portuguese: format, rounds, start
  time, date range, who may enter, rating.
- URLs must start with `http://` or `https://`.

### The `Nacional` district

National championships with no announced venue use `Nacional`, with
`Local a anunciar pela FPX` as the location. This matches how the FPX and
chess-results categorize (chess-results `bdld1=2` is literally "Nacional").
Move them to the real district once a venue is published: that is also when
the tournament page starts carrying the event data search engines list it by.

## Traps

Things that have actually gone wrong.

- **chess-results districts are sometimes wrong.** A Penafiel tournament was
  filed under Santarém; it is Porto.
- **Streets named after other places.** "Rua Camilo Castelo Branco 23,
  Arrentela, Seixal" is in Setúbal, not Castelo Branco. `guess_district()`
  handles this by taking the match that ends latest in the string, since
  addresses run venue, street, town — but it is still a guess. Check it.
- **Mistyped years.** chess-results has abandoned entries dated 2919, 2925 and
  3014 that show up forever under "starting later". The scraper drops anything
  starting more than 365 days out. Watch for dates that are merely a *season*
  off — a "2025/2026" event dated 2027.
- **Relative regulation URLs** — see chess-results above.
- **Multi-section events.** `Sub8+Sub10` and `Sub12+Sub14` of the same youth
  tournament, same venue, date and time control, are one entry; put the second
  chess-results link in the description. Different time controls or dates stay
  separate — the site lists "CD Equipas Rápidas" and "CD Equipas Semi-Rápidas"
  separately on purpose.
- **Our own data can be wrong.** The Lagos open sat on the site with the wrong
  date (03/10 instead of 31/10–07/11) and "Faro" as its location, so it showed
  as finished before it had started. When a source disagrees with what is
  published, check the regulation before assuming the source is wrong.
- **chess-results dates can be wrong in both directions.** Jogos Desportivos
  de Castro Daire (`tnr1495731`) was listed as upcoming on 13/11 while its page
  already had the final standings of 20/09; it was taken off the site
  (rejected, with an admin note). Pizzarte's 960 says 13/11 in the details
  table and 12/11 in its own title, form and regulation. If an "upcoming"
  page already has final standings, or the title disagrees with the details
  table, believe the organizer's documents.
- **Cloned chess-results entries keep old titles.** CX Sintra's 6 November
  tournament is still called "Torneio de Outubro" on chess-results (its
  regulation calls the series "Encontrão"). `gaps.py` then offers it as a date
  change to the October entry, which was already played.
- **"KO" in a chess-results time control means no increment,** not
  knockout: GDC Casquilhos' "15' KO" is a Swiss at 15 + 0. Check the
  regulation before calling an event an elimination.
- **A chess-results "parent" can be empty.** The ACXA youth championship's
  `tnr1550124` had 0 players. The real groups are separate pages, linked
  from each other (`tnr1550912/3/4`). Link the biggest group and name the
  others in the description.
- **AX Lisboa's summary pages lag behind its event pages.** On 2026-12-14
  the "Distritais de Clássicas" page (last edited 21/09) still had the Feminino
  on 19–27/12 at the AXL seat. The event page and the iCal entry (both edited
  that day) had moved it to 04–17/01/2027 at ADRC Mata de Benfica. Believe the
  event page and the feed's newest `DTSTAMP`.
- **"Escolar" in a chess-results title is a hint, not a verdict.** SCP
  Alcântara's "Torneio Escolar Sub 08 a Sub 12" is the youth section of an
  open event, and the Gulbenkian (Braga) event is labelled "Torneio Escolar"
  but open to all ages. Read the regulation before leaving one out.

## What to leave out

- Club-internal tournaments (members only)
- School sport — CLDE events, anything titled by school year
  ("7º 8º e 9º Anos"), and the AX Lisboa "Torneio Escolar" series
- Events outside Portugal, and online-only events
- Anything starting on or before today
- Dates that cannot be confirmed on a page you actually opened

**Team league competitions** (the national 1ª/2ª/3ª Divisão, Taça de Portugal,
and AX Lisboa's "CD Clássicas Equipas ... - R1/R2/R3") are fixture lists of
many rounds spread over months at each club's home venue — their feed entries
literally give the location as "casa-fora". They don't fit one-row-per-event.

The Taça da AXL *was* published, as a single entry dated to its first round,
because that round has a known venue. **This is an unresolved inconsistency** —
decide which way you want it before the next run, because the feed will keep
offering both.

## Dead ends

Every row was re-checked on 2026-12-14. Skip them unless you have reason to
think they changed.

| Source | State |
| --- | --- |
| chessmanager.com | tournament search still returns 403 (a Cloudflare challenge) to scripts and to WebFetch |
| tornelo.com, chess.com/events, lichess broadcasts | nothing for Portugal OTB; tornelo is a JavaScript shell with no listings; lichess's `/api/broadcast` and `/api/broadcast/search?q=Portugal` list only past events (the Portimão Europeans, CD Porto, the Funchal open) |
| chess-calendar.eu, ajedrezenmadrid.com | only re-list chess-results, FIDE and fpx.pt; ajedrezenmadrid.com carries ART's monthly rápidas (Telheiras) |
| clubes.fpx.pt | login-only, **except** the open-tournament list, the iCal feed and regulation files by exact name (see Sources); `/listagens/` and `/provas/*/` directory listings are 403 (2026-11-01) |
| axaveiro.pt | NXDOMAIN again; the placeholder is gone |
| xadrez64.com | resolves and answers, but only with a hosting panel's "website has been stopped" page |
| axbraga.weebly.com | last updated 2018 |
| axporto.weebly.com | newest post 14/10/2024; AXP's 2026/27 regulations are on clubes.fpx.pt |
| gxp.pt | JavaScript shell; the GXP circuit regulation is attached to its chess-results pages |
| lecachessopen.com, espacomusas.pt, art-telheiras.pt | no Events Calendar iCal (404), nothing upcoming. Other sites tried for that feed with no result: seixaliada.pt, atv.pt, funchalchessopen.com, lagoschessopen.com, axp.pt (403) |
| academiaxadrezmaia.pt, gdblxadrez.pt, maiachessopen.com | domains do not resolve; the Academia de Xadrez da Maia posts its regulations on chess-results |
| Web search (postal.pt, viralagenda.com, montepio.org) | 2026-12-14: nothing upcoming; the Montepio 18/12 rápidas still say **Cancelado**. 2026-11-25: Montepio lists an "Edição de Rápidas" on 18/12, marked **Cancelado** and for members (Atmosfera M, Rua Castilho 5), with no chess-results page yet. Earlier (2026-11-12): the search tool is US-centric and returns Brazilian events for Portuguese queries. Mostly past editions, but worth one pass: postal.pt carried the Alte open (14/11) and Viral Agenda's `/pt/tags/xadrez` the FNAC Aveiro event (7/11) before anywhere else but chess-results. Montepio's "Atmosfera M" rápidas are **not** members-only: they are on chess-results with an open section and a FIDE-rated one, one entry (2026-11-01) |
| ACXA (Algarve), AXRAA (Açores) | no site, no 2026/27 calendar; ACXA's championship regulation is on clubes.fpx.pt |
| AXRAM (Madeira) | has a site now, `https://www.axram.org/`, but its calendar is a 2025/26 image; `blog-feed.xml` is the cheap check, newest post still 19/02/2026 |
| cxsintra.pt | rebuilt on 2026-12-14: no ICS, but `calendario.html` now loads a public JSON (see the manual-source table). The monthly Encontrão (first Friday, 20h30, 10 + 2) has its own page and sign-up form; the regulations stay on chess-results |
| galitos.pt, axm.pt | nothing for club tournaments ("Eventos: em breve"; axm.pt is still the 2026 Maia Chess Festival site). Galitos' Future Masters stages appear only on chess-results, created about a week before by `fpxaveiro` |
| Regional press | barlavento.sapo.pt no longer connects, use `https://www.barlavento.pt/?s=xadrez`; Diário do Minho's search is `https://www.diariodominho.pt/search?search=xadrez`; dnoticias.pt, Açoriano Oriental and Diário do Alentejo have no usable search. Nothing upcoming |
| AXDC, Leiria, Guarda, Castelo Branco, Santarém | no site or calendar found; guessed domains (axcoimbra.pt, axleiria.pt, axcb.pt, acxa.pt, …) don't resolve. AXCB posts its championships on chess-results |
| Municipal agendas, juntas de freguesia, local press | almost nothing; not worth a sweep. Matosinhos' sports agenda did list the GD Basquete de Leça open (2026-10-17), but not its 20/12 event |

**No longer a dead end: AX Setúbal.** `https://www.axsetubal.pt/calendarios.html`
lists the whole season row by row with its "última atualização" date — the
2026/27 district championships went on the site from it on 2026-11-04. It
gives no time controls: the previous season's regulations
(`clubes.fpx.pt/provas/regulamentos/SET_<year>_<code>.pdf`) do. It also
explains the PDF's misaligned table: morning and afternoon events share a
date. Still no iCal feed. On 2026-11-12, 2026-11-20, 2026-11-25 and 2026-12-14 it still said "última
atualização: 01/10/2026" — but the association posts each regulation earlier:
on chess-results (venue, sections) and on clubes.fpx.pt (`SET_2027_CDSRE`,
`SET_2027_CDJSRE`, linked from *Provas regionais*). That is where the venues
of its 22/11 and 29/11 team championships first appeared.

**When re-checking these, note the date here.** A dead-ends list with no dates
rots into "check everything again".

## Review checklist

Before `submit`, go through the JSON:

- [ ] Starts after today, and the year is plausible
- [ ] District matches the venue's municipality
- [ ] Location names the town
- [ ] Time control is filled in, in `X + Y` form, and
      **Rápidas = 3 + 2, Semi-rápidas = 10 + 5**
- [ ] Title has no leftover dates, times or prize text, and is not ALL CAPS
- [ ] Description is in Portuguese
- [ ] Every URL is http(s) and is the page it claims to be
- [ ] Not already on the site under a slightly different name
- [ ] Open to the public or to any federated player

Then `--dry-run`, read the output, and only then submit.

## Tests

```bash
.venv/bin/pytest tests/test_scraping.py
```

Covers the parsers the import depends on — time controls, FPX date formats,
district guessing, iCal, ledger normalization — using strings taken verbatim
from real source pages. **Run these after touching any parser.** They already
caught the street-name district bug above.
