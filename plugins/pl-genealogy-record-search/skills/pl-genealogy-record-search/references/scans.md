# Scans: getting them and reading them

Read downloaded scans yourself rather than handing the user a page range: online viewers
zoom in coarse steps and pan badly, while a local JPEG can be cropped and magnified exactly.

## Getting the scans

### Skanoteka and metryki.genealodzy.pl (`skanoteka.py`)

- The viewer page `index.php?op=pg&id=<id>&sy=<sy>&kt=<kt>&plik=<file>.jpg` builds the image
  URL in JavaScript: `https://metbox<N>.genealodzy.pl/metryka_get.php?dir=<dir>&znak=<znak>&plik=<file>.jpg`.
  `dir` and `znak` are constant for one volume, and on metryki **different for each `kt`**
  (kt1 births, kt2 marriages, kt3 deaths). The script reads them once per volume.
- **File names are not page numbers.** Some volumes number by page (`007.jpg`), others by the
  acts on the page (`031-032.jpg`, `135-138.jpg`), and density differs within one parish
  (one act per scan in one year, four in another). Run `files`, download one from the middle,
  count the acts, then aim. The first file can be `000` (a title card) or `001`.
- Scans are 3000-4000 px wide, 0.4-1.2 MB. The image host throws 502s and truncates
  downloads; the script retries and rejects anything that isn't a whole JPEG.
- Skanoteka's front page lists newly added fonds; PTG adds them weekly.
- Skanoteka's and Metryki's pages ask for 60 s between requests (robots.txt), so listing a
  volume and reading its image credentials takes a minute or two. The images come from the
  `metbox` hosts, which publish no delay, so they download at about one a second after that.
  Download the scans you will read, not whole volumes "just in case".

### CAAK and other IIIF hosts (`caak.py`)

- The page list is in the page's `__NEXT_DATA__` (`props.pageProps.record.pages`).
- The server caps an image at 10 million pixels, so a whole page comes down at about a
  quarter of its size. **Take a region instead**: `/x,y,w,h/max/` returns that area at native
  resolution. That is the only way to read small handwriting there.

### szukajwarchiwach.gov.pl

The national archives portal is behind bot protection; scripts get a challenge page, a
real browser passes. Work in a browser session the user can see.

- Search: the terms are ANDed and matched loosely, so pair a surname with a village
  (`Kowal Wola`) and filter the results; a bare surname returns thousands of place-name hits.
- A unit page (`/jednostka/-/jednostka/<id>`) shows the scan count and the gallery,
  200 thumbnails per page (`_Jednostka_delta=200&_Jednostka_cur=<page>`).
- 🔴 **Above 200 scans the gallery numbering restarts on every page**: "Obraz 1" on page 2 is
  scan 201. Real number = N + 200 x (page - 1). Page through by navigating the tab; a
  `fetch()` of another page from the same tab returns page 1 again (the page number is
  server-side session state).
- 🔴 Don't ask for a very large page size: a single request with `delta=600` got the whole
  browser session blocked for several minutes.
- Thumbnails end in `_mid`; the same address ending in `_max` is the full-resolution image
  (~2500x3600, some 3500 px wide). Other suffixes return a 12 KB placeholder.
- **With 15 per page the gallery behaves**: `_Jednostka_delta=15&_Jednostka_cur=<page>`, the real scan
  number in `.number-of-scan`, the image's hash in `.jednostka-skan img`. Read the hashes of the pages you
  need in the browser session once, and keep the list with the volume's year map.
- The images are on `photos.szukajwarchiwach.gov.pl/<hash>_max` (and `_mid`), behind the same bot
  protection as the portal. Save them from the browser session as below, only the scans you will read.
- In some units only odd scan numbers hold images and even ones return a "PLIK NIEDOSTĘPNY"
  placeholder (379x273 px, about 10.7 KB). In such a unit "plik N" in a Geneteka remark was
  scan 2N-1. Check a known act before trusting a mapping.
- The portal's own "download scans" returns an empty ZIP when not logged in.
- Always run `file` on the first downloaded image before fetching a batch: a folder of
  200-byte "JPEGs" is an error page saved under image names.
- Court files (`Akta spadkowe`, `Akt zejścia`) have no scans, but the unit **title** usually
  names the deceased, the village and every heir: the search index alone rebuilds a household.

**Saving scans from a DevTools MCP browser.** `evaluate_script` can write a file only inside
the MCP's configured roots, which usually exclude the working folders. What works: in the
unit page, `fetch()` the image (`credentials: 'include'`), make a blob and click an
`<a download>` link; the file lands in the user's Downloads, saved by their own browser, with
no cookies copied anywhere.
- 🔴 Chrome lets a page start **one automatic download per page load**. Later downloads from
  the same page are dropped silently, with no error in the script. Put several images into
  **one JSON file** (`{name: base64}`), download that once, reload the page before the next
  one, then decode the JSON locally and delete it from Downloads.
- **Finding a year in a 200-scan book**: pack every tenth `_mid` thumbnail (about 130 KB each),
  lay them out side by side and read the year headers; then pack the window around the year;
  then fetch the one or two `_max` scans to read. Thumbnails are too small to read a year
  reliably: confirm it on a full-size crop.

**Galician yearly extracts (`Extractus metricalis`).** Many AP fonds of Roman-Catholic parishes
hold, besides the books, a yearly duplicate ("ex anno 1891", made the following year, about 20
scans) for the years around 1890-1904. A multi-village parish numbers its acts **separately for
each village** (`Pagus A`, `Pagus B`, ...), births first, then deaths. "Act 2" means act 2 of
that village, so find the village's heading first. A Geneteka remark `skan nr N` for such a unit
can be off by a couple of scans against the portal's gallery: look for the heading instead of
trusting N. A main book titled with one village (`Księga urodzeń <village>`) can hold that
village only, while the extracts hold the whole parish: check before reading it for another
village. The extract was copied from the book, so on a conflict prefer the book (or another
original): in one case an extract gave the mother's parents different given names from two
originals that agreed.

### TsDIAL Lviv: ARCHIUM

Addresses and the inventories: `sources.md`. The site refuses scripts (HTTP 403), so this is work in
the user's browser session (Claude in Chrome or a DevTools MCP), at a human pace.

- **Go straight to the act when Geneteka links it.** A link `/file-viewer/<files id>#file-<image id>`
  names the image: its file is `/static/files/<image id // 1000>/<image id>.jpg` (id 412377 →
  `/static/files/412/412377.jpg`). Open that instead of paging a 500-image volume, then note where it
  sits in the viewer's order (`search_log.py lesson add --book <signature> "act 1888/12 = image 57"`):
  the next act in that book is found from there.
- **The viewer's order is the `img[data-observe-src]` list** on the `/file-viewer/<files id>` page;
  "obraz 57" in your notes means the 57th of them. Read the list once and keep it with the volume.
- **Saving scans**: save the images you will read from that tab, as the user would (open the image and
  let the browser save it, or a download link per image), a few at a time with pauses. Don't copy the
  session's cookies into curl or a script, and don't download whole volumes "just in case".
- Many images are dark copies from microfilm: autocontrast the crop before reading
  (`contact_sheet.py crop --autocontrast`).
- A unit can be listed and still show "page not found" or no images: not digitized. Log it so.

## Mapping a volume before hunting in it

A unit titled like `Kopie ksiąg metrykalnych parafii X z filią Y i Z` is not one register.
It is births, marriages, deaths, **repeated for each village**, each block restarting its
years and opening with a handwritten title (`Copia Natorum de pago Y ab anno 1857`). In one
unit of about 150 scans the third village started two thirds of the way in; miss that and you read the right years
in the wrong village all afternoon.

1. **Year map**: `contact_sheet.py sheet` over every ~13th scan, top strip only
   (`--y 0 0.13`; landscape birth books `--y 0.12 0.24 --x 0.13 0.62`). One image read gives
   the block boundaries, register types and years. The year is printed in the table header,
   and also written mid-page as an `Annus 186x` banner. Write the scan-to-year table into the
   research note: it is the expensive part and it never changes. Measured page-to-scan pairs
   go into the research log (`search_log.py calibrate --book <signature> --page P --scan N`), so
   `search_log.py where` can aim at a page next time.
2. Then a second sheet over the target block to pin the year and month.
3. **Jump and magnify**: `contact_sheet.py crop` on a half page (`--x 0.04 0.49` or
   `0.49 0.96`, `--y 0.03 0.53` or `0.50 0.99`) at 2x makes entries legible; one row at 3x
   settles a surname. When scanning *for* a surname, crop only the name columns (`Nomen` +
   `Parentes`, or `Sponsus` + `Sponsa`) of both pages side by side.

Exact dates from court probate files or cemetery cards land you on the right scan first time.

Numbering traps:

- The handwritten page number is not the portal's scan number (cover frames shift it by several
  frames). An index citing "skan 116" may mean either: try both. Measure the offset on an image
  (never guess it) and log it with `search_log.py calibrate`; a quirk of the book goes in with
  `search_log.py lesson add --book <signature> "..."`.
- Microfilmed units contain **duplicate frames**. Don't read the year cadence as "one page per
  year" without checking.
- Pencil renumbering next to the ink numbers can shift acts by one.
- **The last frame is the microfilm target card** and states the page and frame count
  (`LICZBA STRON ... · LICZBA KLATEK ...`). Read it before concluding "the book must continue
  somewhere": it settles whether later years are hiding further in.
- **A unit's title years are not its contents.** A parish book whose title spanned more than fifty
  years held births for only about twenty of them; the earlier years were in the diocesan archive.
  Map the volume before you write "not in this book".
- **Slips pasted onto a page hide entries**, and the same spread is often photographed twice, with and
  without the slip: read both images.
- **A fond's description generalises; the unit list does not.** A Greek-Catholic parish fond
  advertised "Death book 1851-1945", which reads like the whole parish; the unit's own title
  showed it covered one filial village only. Open the unit list and read each title.

## Reading the registers

Read from a full-resolution crop, never from a reduced whole page. A cell a conclusion rests on
(a maiden name, a house number, an age) gets a blind second reading: SKILL.md, Phase 3.

Transcribe the **whole row**, not just the names: house number (`Numerus domus`, the era's
address, and what tells two same-named families apart and links a marriage to the children's
births), age, marital state, occupation, cause of death, witnesses, godparents, midwife, and
any later note in the margin.

- 19th-century Latin registers: the `Parentes` block names the father and the mother **with
  her own father** (and often mother), so one act gives two generations. Marriage acts add
  both spouses' parents, ages and `natus in ...`.
- Galician Greek-Catholic birth registers name both sets of grandparents and the mother's
  home village: `Joannes X filius Petri et Annae` / `Maria filia Michaelis Y de Z`.
- The scribe does not always fill the origin column; read the neighbouring rows before
  concluding the register never records it.
- `Aetas` / `Dies vitae` convert straight into a birth year; ages in children's marriage acts
  order a parent's successive marriages.
- Russian-partition acts (Polish or Russian text) give Julian and Gregorian dates; the event
  date and the date the act was written differ.
- Later USC notes (1949-53 in Galicia) beside an entry give a spouse's death date and act
  number: a free bridge to the 20th century.
- An indexer's struck-out first attempt (`Marianna` corrected to `Magdalena`) is a correction,
  not a second person.
- **Later annotations can belong to another entry.** Dates added in the 20th century beside the
  parents' names (`*12.4.88, ślub 3.2.910`) were in one book copied beside the wrong couple: they
  were another family's, from a marriage act of the same year. Check such a note against the
  parents' own acts before using it.
- **Years on a page come from its header.** A run of acts written into the notes under the wrong year
  looks consistent with itself; check every tenth page's header against the notes.
- **The index at the end of the year is the fastest way in**: a surname read there gives the act number,
  and a missing surname is a far better negative than a skimmed book. Read declined and variant forms.
- **Godparents, witnesses and midwife belong with the parents.** Transcribed together over all the
  children of a couple, they show who the relatives are.
- **A negative covers what was read, nothing more.** A child "not born in this parish" was written
  after reading fifteen years of the book; she was born the year after the range read. Log the years
  and pages read, and phrase the conclusion as exactly that range.

Latin worth knowing:

| | |
|---|---|
| `filius / filia leg(itimus)` | legitimate son / daughter of |
| `maritus N.` | husband of (living wife N.) |
| `vidua post N.`, `viduus post N.` | widow / widower of |
| `I° voto ... II° voto ...` | first / second marriage |
| `p.d.` (`pie defunctus`) | the late |
| `orta`, `nata` | née, born |
| `agricola` (`agr.`) | farmer |
| `hortulanus` (`hort.`) | cottager |
| `inquilinus` (`inquil.`) | lodger |
| `mercenarius` (`mercen.`) | labourer |
| `miles reservatis` | army reservist |
| `Testes`, `Patrini`, `Obstetrix` | witnesses, godparents, midwife |
| `e pago X oriundus` | coming from the village X |
