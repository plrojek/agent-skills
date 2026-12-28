---
name: pl-genealogy-tree-viewer
description: "Turn a GEDCOM and the research behind it into a private family-tree website and a printable family book: a family view with couples side by side, each grandparent's line on its own background, a whole-tree map, an ancestor fan, a timeline, a list, kinship between any two people and a path bar from the reader to whoever is in the centre, search by every spelling of a surname, by place and by years, the evidence for each fact (a transcribed act with its scan crop next to a date or a parent), walls with the next step, hypotheses and conflicting sources side by side, a downloadable ancestor picture (fan or tree, PNG/JPG/SVG), an Atlas 3D of everyone with the connection between any two people, a poster configurator (a tree illustration with the ancestors on cartouches, PDF/SVG for print), a living-people filter, and family books (the whole tree or one family's lines, for its readers, with a fan of every known ancestor) as a screen PDF and a print edition with page numbers. Static files, no server code; works offline and on phones. Add-on to pl-genealogy-record-search: use it when the user has a tree (GEDCOM, research notes, acts) and wants to show it to family, put it on a private page, print it, or asks for a tree 'like a website'. Trigger phrases: 'drzewo na stronę', 'drzewo genealogiczne online', 'pokaż drzewo rodzinie', 'strona z drzewem', 'księga rodzinna', 'księga dla rodziny', 'księga do druku', 'wersja do druku', 'wydrukuj drzewo', 'wachlarz przodków', 'oś czasu przodków', 'obraz przodków', 'family tree website', 'family book PDF', 'print the family book', 'ancestor chart picture', 'publish my family tree privately', 'plakat z drzewem', 'plakat genealogiczny', 'drzewo 3D', 'family tree poster'. Made by Applied AI (https://appliedai.dev)."
license: MIT
metadata:
  version: 1.4.0
---

# Family tree page and family book

Builds a private family-tree website and a printable book from a GEDCOM plus the research the
GEDCOM can't hold: which act proves what, where the knowledge ends, what is only a hypothesis.

Paths in this file (`scripts/`, `templates/`, `references/`) are relative to the folder holding this
`SKILL.md`. It pairs with `pl-genealogy-record-search`, which finds and grades the records; this skill
shows them. The interface and the book are in Polish.

Made by Applied AI (https://appliedai.dev), https://github.com/plrojek/agent-skills. Every page the
skill builds (the tree, every view in it, the poster configurator) has a footer "Made by" with the
Applied AI wordmark, and every family book ends with a page that says the same. Posters and exported
pictures carry nothing.

```
tree.ged  +  tree_data.py (me, lines, tiers, walls, acts, hypotheses, conflicts, variants)
        │  scripts/build_tree.py      (Pillow only for scan pages and photos; --no-atlas)
        ▼
out/tree.html + out/scans/             one page, data, photos and the Atlas 3D inside, scans beside it
        │  scripts/check_tree.py      (headless Chrome: every card, every layout)
        │  scripts/publish.py         (noindex, 11-digit numbers masked, --living YEAR, poster/; --no-posters)
        ▼
publication/index.html + scans/ + poster/  →  scripts/build_book.py  →  Ksiega-rodzinna.pdf   (screen: links)
                                                              --print →  Ksiega-rodzinna-druk.pdf  (paper: page numbers)
```

## What the page does

| Part | What it shows |
|---|---|
| Start screen | one card per line (the ancestors of one person), with photos and counts; under the cards "O drzewie": where to go next (acts, book, walls, everyone), what the tree is, its lines, the oldest ancestors, the legend |
| Rodzina | the person in the centre with all partners, children under each couple, every partner's ancestors above; side relatives on request; the direct line drawn thicker; a hint when parents are off screen |
| Line backgrounds | each line splits into its anchor's father's and mother's lines, each on its own colour band with a "linia: …" label; the same colours in the map, the fan, the minimap and the path bar |
| Path bar | under the header: the route from "to ja" (by default `ME`, the person the tree is for) to the person in the centre, each step in its line's colour and clickable, with the kinship term at the end |
| Mapa całości | everyone at once, with level of detail: dots with as many names as fit → names → tiles |
| Wachlarz | the centre person's ancestors on a half circle, all known generations; past seven, only known people get room, as much as their name needs; walls, and everyone beyond a guessed parent link, dashed |
| Oś czasu | lives as bars on a year axis for the centre person's line, or for search results |
| Lista | everyone by family; spellings of one family under one heading |
| Card | dates, places, parents, partners ("Dziecko z" for unmarried parents), children, siblings; **akt** marks next to facts an act proves; walls with the next step; hypotheses with variants; conflicting sources side by side (green once the acts settled them); the transcribed acts with scan crops; notes, including change notes. On a computer a wide panel on the right (✕ or Esc closes it), on a phone a bottom sheet |
| Search | name in every spelling, place, a year or years; "show all" highlights the hits in the tree |
| Kinship | between any two people, and "this is me" for every card |
| Obraz przodków | a picture of one person's ancestors to download or share: fan or tree, any number of generations up to all that are known, dates, places, photos, empty fields for unknown ancestors, certainty colours, light, print or dark theme, PNG/JPG (2000–4000 px) or SVG; no dates or places of people presumed living by default |
| Tiers | the left edge of a tile: act, probable, hypothesis; (?) after the surname only for research-level doubt |
| Uncertain ancestors | a person joined to the family only through a guessed parent link says "prawdopodobny przodek" or "możliwy przodek" on the card and in the book, and names the person whose parents are the guess; the filter hides them all |
| Generations − / + | how many generations up / down to draw; the limit is what the tree knows about the person in the centre |
| Atlas 3D | everyone at once as a 3D graph you can turn and fly through; the connection between any two people step by step; scope (all, one line), hypotheses on or off, a flat mode; the card opens next to it. Inline in the page (about 0.7 MB with three.js), no network |
| Posters | `poster/` from `publish.py`: a configurator page ("Plakaty do druku" in the header, "Ułóż plakat" on the start screen) that puts the ancestors of any person on one of three tree illustrations, two generations up to all that are known, a (?) after a probable or possible ancestor, siblings, titles, fonts, colours, labels you drag onto the branches; downloads a one-page PDF in the paper size (A1, panorama, A2, A3, own) or an SVG with vector text, all in the browser. The poster itself carries no credit |
| Footer | "Made by" + the Applied AI wordmark (light or dark with the theme) on every view, the Atlas included, and on the poster page |
| Phone | bottom sheet, tab bar, pinch zoom, back gesture through the browser history |
| Book | the whole tree or chosen lines (`--lines`); a contents page; a fan of every known ancestor at the front (`--fan`) and at each chapter; a chapter per line in pedigree numbering, its generation headers also counted from the reader (`--reader`); act marks, walls, hypotheses; every act (scan crop, transcription, translation) right under the entry of the person it is about, a marriage act after both spouses, the others in the act pointing to it, acts naming nobody in the chapters at the end; an index; a last page "Made by" with the Applied AI wordmark; a print edition (`--print`) |

## Phase 0: what to collect

- The GEDCOM (the record-search skill's patched copy, or an export from MyHeritage, Geni, Ancestry).
  `python3 scripts/parse_ged.py tree.ged` shows names and xrefs as the builder will see them.
- The research notes: which acts are transcribed, where each wall stands and what would break it,
  which links are hypotheses and why, which sources disagree.
- Scans of the transcribed acts (whole page; the entry is cropped by the builder).
- Photos, named by xref (`I30.jpg`).
- Who the tree is for: each line is the ancestors of one person, normally the parents of the people the
  tree is made for (four lines for a couple: both of each one's parents). That person goes into `ME`,
  where the path bar starts. For books: who gets one, which lines are theirs, and how their names go
  in the genitive ("dla Tomasza").
- Anything a certain act has replaced (a parent's name, a date): the old value and the acts that
  decided it, for a resolved conflict and a change note (Phase 1).

Ask the user before putting anything in: what they give as fact is certain. Only what they call
uncertain gets a tier below `akt` (`TIER: PRAWDOPODOBNE` / `HIPOTEZA` in a note, or `TIER_OVERRIDE`).

## Phase 1: tree_data.py

Copy `templates/example/` and replace its contents; the example uses every table. The tables, the
key format and the role vocabulary that drives the evidence marks are in
**`references/data-model.md`**: read it before writing `ACTS`.

Rules that matter most:

- Every person key is `"Given Surname|year"`, `"Given Surname"` or an xref looked up right then. The
  build prints every key that matches nobody or several people; fix them before going on.
- `LINES` anchors stand at the **bottom** of their branch. Their parents' lines get the background
  colours on their own; `LINE_HUES` only when the defaults clash with something.
- `VARIANTS` only for spellings proven in the records.
- `CONFLICTS` and `HYPOTHESES` copy values from the notes word for word, with the status the evidence
  reached. They never change a tier or a value in the tree.
- `HYPOTHESIS_LINKS` is about **one child's** parents. Its brothers and sisters, whose own acts name the
  couple, stay certain, and so does the couple. The builder works out who hangs on the guess.
- Probable people belong in the tree when the user wants it to grow: `praw` for two or more independent
  facts and no equal rival, `hip` for a single clue, always with the reason in words a relative understands.
- When certain acts replace a family fact, change the GEDCOM to the act's value **and** keep the old
  one visible: a `CONFLICTS` entry whose status starts `rozstrzygnięta według aktów` (shown green) and a
  GEDCOM `NOTE` on the person starting `🔁 ZMIANA <date> według aktów:` that says what it was, what
  it is now and which acts decided it. Never silently. The example does this for one name.

## Phase 2: build and check

```
uv run --with pillow==11.3.0 python3 scripts/build_tree.py path/to/tree_data.py
python3 scripts/check_tree.py path/to/out/tree.html
```

Read the build summary: people, walls (and walls without a description, listed), acts, evidence
counts, the grandparents' lines and where the path bar starts, and `!!` lines. `check_tree.py` opens
the page in headless Chrome, at a computer's and at a phone's window size, and renders every card, the family
layout with every person in the centre (side relatives off and on), the map with its far-zoom labels, the
fan, the timeline, the list, the path bar and the ancestor picture; any script error, overlap or
duplicate fails it. Then open the page yourself and look at one card with an act, one wall, one
hypothesis and one resolved conflict.

Changing the viewer: copy `templates/viewer/tree.html`, edit the copy, pass `--template`, and run
`check_tree.py` after every change to the layout. The output is rewritten on every build.

## Phase 3: publish

```
python3 scripts/publish.py out/tree.html publication/ --living 1926
uv run --with pillow==11.3.0 python3 scripts/build_book.py publication/index.html
```

`publish.py` adds noindex, masks every 11-digit number in the tree's data (a PESEL copied into a note)
and, with `--living`, redacts people presumed living (it prints them, and any line whose label you may
want to change; read the list). It also writes `publication/poster/`, the poster configurator, from the
same published data, so the redacted people stay redacted on posters; `--no-posters` leaves it out (the
illustrations are about 14 MB). Build the book from the
published page: a PDF can't be filtered afterwards. Set `BOOK = "Ksiega-rodzinna.pdf"` in
`tree_data.py` to put the link on the start screen ("O drzewie"). Hosting it privately (access control, caching,
checks): **`references/publishing.md`**.

### Books for one family, and the print edition

One book of every line suits the person the tree is for; each side of the family wants its own
lines. Ask who gets a book, which lines are theirs and the readers' names in the genitive, then:

```
python3 scripts/build_book.py publication/index.html --lines "Andrzeja Jaworskiego,Teresy Kos" \
    --title "Księga rodzinna Tomasza" --out publication/Ksiega-rodzinna-Tomasz.html \
    --reader "Jaworskiego,Kos=Tomasza" --fan "Tomasz"
```

- `--lines`: fragments of the `LINES` labels; the book keeps those chapters, the acts naming their
  people and an index of them. An unknown fragment is refused with the list of lines.
- `--reader FRAGMENTS=GENITIVE`: the chapters of those lines are read by a child of their anchor; the
  headers say what each generation is to the reader ("Rodzice · dla Tomasza: dziadkowie"). For a
  couple's book give it twice, his lines for him and hers for her.
- `--fan [WHO=]LABEL`: a fan of every known ancestor at the front, LABEL in its centre ("Jan i
  Michał"). Without WHO the centre is the nearest person descending from every chapter's anchor (a
  child of the couple), which also works on a page where living people's names are redacted; WHO is
  an xref or `Given Surname|year`. Each chapter starts with its own fan anyway. Hypothetical links are
  dashed in every fan.

For paper, add `--print` and run it with pypdf: the output is `…-druk.html/.pdf`, with page numbers in
the contents, the index and every reference to another chapter, a wider margin on the binding side
and the front fans on landscape pages. Page numbers change the text, so Chrome prints it two to four
times until they stop moving; the summary says when they did.

```
uv run --with pillow==11.3.0 --with pypdf==6.20.1 python3 scripts/build_book.py publication/index.html \
    --lines "…" --reader "…" --fan "…" --print
```

The print edition is for the printer; the page links the screen edition (its links work on screen).
Open the PDF and look at the contents page, one landscape fan and one cross-reference before sending it.
`BOOK` puts one book on the start screen; link the other families' books from wherever relatives open
the page (a short list next to it, or the message that sends them the link).

### Writing about the family

If the user also wants stories (a page or a chapter per family), write them for someone who doesn't know the
family. The rules that came out of rewriting a whole set are in `references/lessons.md`, "Family stories".

## Phase 4: keep it current

| Change | Where |
|---|---|
| a new act | `ACTS` entry + the page scan; people named in it rise to `akt`, evidence marks follow |
| a wall broken | the parents go into the GEDCOM; the wall disappears on the next build |
| a new wall text | `WALLS` |
| a hypothesis decided | the variant's `status`; if confirmed, a normal family in the GEDCOM and the `HYPOTHESIS_LINKS` entry removed; every "prawdopodobny przodek" above it disappears by itself |
| a new spelling | `VARIANTS`, only with the act that shows it |
| an act replaces a family fact | the GEDCOM value, a `CONFLICTS` entry "rozstrzygnięta według aktów", a `🔁 ZMIANA` note naming the acts |

Rebuild, check, publish, book, in that order, every time.

## What not to do

- Don't key anything by a remembered xref, and don't hand-edit the output page.
- Don't show a tier for doubt nobody expressed, and don't read an unmarked fact as uncertain.
- Don't mark a hypothetical link as backed by an act.
- Don't replace a family fact without leaving the old value and the deciding acts on the card.
- Don't publish without access control, or with living people the family hasn't agreed to show.

The reasons behind each of these, and the layout and phone rules the viewer follows:
**`references/lessons.md`**.

## Credits

Made by Applied AI (https://appliedai.dev) · https://github.com/plrojek/agent-skills. The footer and the
book's last page carry the Applied AI wordmark (`templates/brand/`); the wordmark and the poster
illustrations (`templates/poster/assets/`) are Applied AI's and not covered by the MIT licence. The
Atlas 3D bundles three.js (MIT, licence kept inline); its source is in `templates/atlas/src/`.

## Requirements

Python 3.10+. Pillow only for scan pages and photos (`uv run --with pillow==11.3.0 …`); pypdf only for
the print edition's page numbers (`--with pypdf==6.20.1`). Google Chrome or
Chromium for `check_tree.py` and the book PDF (`CHROME=/path` if it isn't on the usual paths; inside a
Linux container Chrome may also need `--no-sandbox`, which the scripts don't add for you). The
page itself needs nothing: no server code, no external requests, no fonts or scripts from the web. The
Atlas comes prebuilt (`templates/atlas/atlas.bundle.js`); Node is needed only to rebuild it after
editing `templates/atlas/src/` (`npm install && npm run build` there).
