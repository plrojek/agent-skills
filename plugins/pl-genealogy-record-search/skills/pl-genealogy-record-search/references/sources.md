# Sources, endpoints and archives

Checked October to December 2026. Sites change their markup; if a script returns nothing for a query
that should have hits, open the page in a browser before trusting the zero.

## Geneteka (geneteka.genealodzy.pl)

Parish indexes compiled by PTG volunteers. Index years grow every month: re-run
`geneteka.py parishes <woj>` before a big search. Its robots.txt asks for `Crawl-delay: 120`
(Skanoteka and Metryki: 60; checked 3 November 2026), and the scripts keep to it.

Province codes: `01ds` dolnośląskie · `02kp` kujawsko-pomorskie · `03lb` lubelskie ·
`04ls` lubuskie · `05ld` łódzkie · `06mp` małopolskie · `07mz` mazowieckie · `71wa` Warszawa ·
`08op` opolskie · `09pk` podkarpackie · `10pl` podlaskie · `11pm` pomorskie · `12sl` śląskie ·
`13sk` świętokrzyskie · `14wm` warmińsko-mazurskie · `15wp` wielkopolskie ·
`16zp` zachodniopomorskie · `21uk` Ukraine · `22br` Belarus · `23lt` Lithuania · `25po` other

| | |
|---|---|
| parish list | `index.php?op=gt&lang=pol&bdm=B&w=<woj>&rid=B`: `<option data-b data-s data-d data-years>` |
| search | `api/getAct.php?op=gt&lang=pol&bdm=<B/S/D>&w=<woj>&rid=<rid or letter>&search_lastname=&search_name=&from_date=&to_date=&start=&length=50&exac=1` |
| real answer | `recordsTotal` plausible, `parishes` names the parish asked for |
| pooled answer | `recordsTotal` in the tens of thousands, `parishes` empty, surname in no row |
| surname counts | `geneszukacz.genealodzy.pl?op=se` (counts only, no records) |

Columns: births and deaths `year, act, given, surname, father, mother, mother's surname,
parish, village, remarks`; marriages `year, act, groom, surname, groom's parents, bride,
surname, bride's parents, parish, remarks`.

## Indeks Represjonowanych (indeksrepresjonowanych.pl)

- Search: `/wyniki?search[<field>]=...&search[limit]=100&search[start]=<page>` (pages from 1).
- Fields: `last_name`, `name`, `father_first_name`, `mother_first_name`, `birth`,
  `birth_place`, `city`, `county`, `voivodeship`, `fate`, `repression_place`,
  `old_county` (district in the USSR), `old_voivodeship` (oblast), `old_country`.
- Every field has `exact_<field>=1`, which means **contains the text**. Without it the match
  is strict: a village search returns nothing for records that say "Village near Town".
- Cards: `/szczegoly/<uuid>`, fates in order (deportation, exile, army, return, death) and
  the source signature.

**Archiwum IPN** (originals of the questionnaires): ul. Janusza Kurtyki 1, 02-676 Warszawa,
tel. +48 22 581 89 04, `archiwumipn@ipn.gov.pl` (from abroad `archives@ipn.gov.pl`); forms at
`archiwum.ipn.gov.pl/pl/wnioski-i-formularze`. Give the fond signature (`IPN BU ...`) and
the questionnaire number (`IR/...`).

## Military: Anders' Army and the Polish forces in the West

No complete public index of the 2nd Corps exists.

| Collection | Coverage | Note |
|---|---|---|
| Kresy-Siberia, 2nd Corps index (`kresy-siberia.org`) | ~32 000 names | about a quarter; absence proves nothing |
| Lista Krzystka (`listakrzystka.pl`) | Polish Air Force in Britain 1940-47 | air force only |
| WBH-CAW, Warsaw | personnel cards, mostly **with a photo** | the best first move, and it is in Poland |
| Sikorski Institute, London | main personnel files of the 2nd Corps | paid queries |
| The National Archives, Kew | `WO 315`, Polish Resettlement Corps | |
| UdSKiOR | veterans' files | feeds the Indeks Represjonowanych |

**Austro-Hungarian casualty lists, 1914-1919** (`des.genealogy.net`, run by the German society
Compgen): surname, given name, land, district, home commune and birth year.
The home commune is often the birthplace a missing birth act hides. It answers a plain GET at a slow pace:

| | |
|---|---|
| search | `https://des.genealogy.net/ou1wk/search?lastname=&firstname=&value01=&…&value13=&pageValue01=&pageValue02=&pageName=&search=Search` |
| all fields | must be present, the empty ones too, or the filter is ignored |
| useful | `value05` land, `value06` district, `value07` place, `value08` birth year; `?` stands for one letter |
| paging | `page=N` from 0, 50 rows |

Search **by village without a surname**: German clerks wrote Polish names by ear. The rows name no parents.

Other soldiers' sources: WBH's search (`wbh-wyszukiwarka.wp.mil.pl`); the Anders' Army card files from
the Hoover Institution (szukajwarchiwach, fond 800/1); the Monte Cassino cross register
(`krzyz.montecassino.eu`).

## War victims, forced labour, deportation

| Source | What it gives |
|---|---|
| `straty.pl/szukaj-osoby.php` | victims of the German occupation. A form sent by POST (`nazwisko`, `imie`, `panienskie`, `imie_o`, `imie_m`, `ur_miejsce`, `ur_dzien`, `ur_miesiac`, `ur_rok`, `zam_miejsce`, `zawod`, `szukaj=Szukaj`); searches by **maiden name, parents and birthplace**; the card behind a row has the rest |
| Arolsen Archives (`collections.arolsen-archives.org`) | forced labourers and prisoners; registration cards often name the parents. Read online, don't republish the images |
| `resource.history.org.ua`, `reabit.org.ua` | the Ukrainian "Rehabilitated by History" volumes: people arrested or deported from the eastern voivodeships in 1939-41 |

## Emigrants

Ellis Island passenger lists (`statueofliberty.org/arrival-search`): surname plus last residence; the
manifest names the relative left behind and the one waiting. Find a Grave for where they were buried.

## Resettled from the Kresy (not deported)

A family that left the Kresy in 1944-46 will not be in the Indeks Represjonowanych. Look
for **PUR** (Państwowy Urząd Repatriacyjny) registration cards in the regional state archive
of where they settled.

Villages emptied of their Ukrainian population in 1945-47 were settled by Poles from across
the new border, so **a grave in such a village does not mean the person was born there**: do
not read that village's pre-war Greek-Catholic books for them. The state archive of the area
often has, besides the PUR files, **name lists of the settlers** in the county office
(*starostwo*) fonds (`Wykazy imienne repatriantów osiedlonych na gospodarstwach
poukraińskich w gromadzie ...`) and the village (*gromada*) registers of people arriving and
leaving (`Rejestr osób przybywających do gromady ...`, `... opuszczających gromadę ...`,
1946-1951). Search szukajwarchiwach for the village name and the word `gromady`. These units
rarely have scans, but the titles give the signature to order.

## Cemeteries

Where a town's dead are registered online, in the order to check:

- **The town's own grave locator** for its municipal cemeteries. Every voivodeship city runs one,
  e.g. Wrocław (`wroclaw.pl/wyszukiwarka-grobow`), Gdańsk (`cmentarze-gdanskie.pl`), Kraków (the
  Zarząd Cmentarzy Komunalnych's internet grave locator), Łódź, Poznań, Warsaw; many smaller towns
  too. Find it with `<town> wyszukiwarka grobów` / `lokalizator grobów`. No script except the
  Przemyśl one below; use the browser, or write a client like it.
- **Grobonet** instances, about 1,300 municipal and parish cemeteries (script below).
- **National search pages** over many registers (no scripts): `polskie-cmentarze.com`,
  `mogily.pl`, `polskie-cmentarze.pl`, `ecmentarze.pl`. They are aggregations: a hit gives the
  cemetery; the grave card is on the cemetery's own register.
- The national search at `grobonet.com` starts asking whether you are human after some dozens of queries
  (57 in one session). Stop there; the single cemeteries' own pages (`grobonet.py --host`) keep answering.
- A central register of all burial places is being prepared by the government (project
  "Cyfryzacja Miejsc Pamięci", gov.pl); check whether it is live before relying on the others alone.
- Parish cemeteries in villages are often not online: the parish office keeps the burial book.

**Grobonet** (`<name>.grobonet.com`), script `grobonet.py`:

| | |
|---|---|
| search | `/wyszukiwarka/wyniki?nazwisko=&imie=&ppstrona=N` (12 per page) |
| person | `/osoba/<id>`; `/osoba/<id>?inni=1` = everyone in the grave |
| all instances | `polskie-cmentarze.com` (national search) and `grobonet.com` |

**A town's own system, Przemyśl** (`cmentarzeprzemysl.pl`), script `cmentarze_przemysl.py`, the
model for a client of another town's register:

| | |
|---|---|
| list (paged) | `pages/find2.php?nazwisko=&imie=&data_ur=&data_zg=&rok_od=&rok_do=&search=Szukaj&page=N&c=` |
| grave card | `pages/mapa.php?c=<1-5>&id=<id>`: birth date, death date, section/row/grave, fee paid until |

Cemetery codes: `1` Główny · `2` Zasanie · `3` Wojskowy · `4` Przekopana · `5` Kruhel Mały.
Without `search=Szukaj` the filter is ignored. `nazwisko` is matched as `LIKE '<input>%'`.
The TLS certificate is issued for another host name.

## Other script-friendly sources

| Source | What it gives |
|---|---|
| `skanoteka.genealodzy.pl` | whole state-archive fonds of parish books, free (`skanoteka.py`) |
| `metryki.genealodzy.pl` | PTG scans, strong for Mazowsze (`skanoteka.py --site metryki`) |
| `caak.upjp2.edu.pl` | Kraków archdiocese books, IIIF (`caak.py`) |
| `jri-poland.org` | Jewish vital records; the route for a mixed-marriage lead |
| AGAD metrical scans (`agadd.home.net.pl/metrykalia/<fond>/sygn.%20<n>/album/slides/<file>.jpg`) | static image files behind many Geneteka Ukraine rows (fonds 298, 300, 301, 437). The album page lists the files; one image is one ordinary request (no robots.txt on that host, checked November 2026) |

## Before the parish books: land, courts, consistory

| Source | Where |
|---|---|
| Galician cadastre: owner lists (1850s), parcel protocols, lists of changes, field sketches | the state archives in Kraków, Rzeszów and Przemyśl; many units scanned on szukajwarchiwach |
| Josephine (1785-88) and Franciscan (1819-20) land registers | TsDIAL Lviv, fonds 19 and 20 |
| Pre-marriage protocols (*Протоколи передшлюбних опитувань*) | TsDIAL Lviv, fond 201 opis 4a, many on ARCHIUM |
| Probate, guardianship and land-registry files of the district courts | state archives; the unit titles on szukajwarchiwach name people |
| Episcopal and official acts, visitations, witness testimonies | CAAK Kraków (`caak.upjp2.edu.pl`), series `AEp`, `AOff`, `AV` |
| Chapter and consistory acts of the Sandomierz diocese | `bc.bdsandomierz.pl` (DjVu) |
| Court, land and Crown Metrica indexes and scans | `zrodlacyfrowe.pl` (what guests may see, without an account) |

## Volunteers' photographs of parish books

| Source | What it holds |
|---|---|
| Rodzina w Źródłach (`zdjecia.rodzinawzrodlach.pl`) | books photographed in archives and parishes, with a PDF inventory; non-commercial use, cite the photographer |
| Lubgens (`fotolubgens.lubgens.eu`) | Lublin region: photos of parish books and banns. The index site `regestry.lubgens.eu` refuses scripts (403): browser |
| `parafie.genealodzy.pl` | which parishes have books, where and for which years |
| `moremaiorum.pl` | among other guides, a list of the duplicate books kept by parishes of the Przemyśl archdiocese (as of 1928) |

## Closed to automation (checked December 2026)

Their robots.txt or a block says no to scripts and agents: BaSIA, Genealogy Indexer, Matricula,
BillionGraves, `stevemorse.org`, the search pages of ANNO and of dLibra libraries (`/results`). The user
searches them; you prepare the names, spellings, years and places, and read what they bring back.

## Places: gazetteer and names register

| | |
|---|---|
| Słownik geograficzny, full text | `https://dir.icm.edu.pl/?find_in=fulltext&volume_id=1&find_text=<name>&search_volume=all` (in November 2026 behind a bot check: the user's browser) |
| Słownik geograficzny, a page | `https://dir.icm.edu.pl/Slownik_geograficzny/Tom_<I-XIV, XV_cz.1, XV_cz.2>/<page>` |
| PRNG, state register of geographic names | `prng.geoportal.gov.pl`; the data can also be downloaded from `geoportal.gov.pl` |

The search answer lists hits "in the index" (the entry's own pages) and "in the text"
(mentions elsewhere). How to use them for the parish question: SKILL.md, "Which parish a
village belonged to".

## More indexes and scans, no script

No script for these. Search them in the user's browser, except BaSIA, which its robots.txt closes to
automation: there the user searches (list above).

| Source | What it holds |
|---|---|
| BaSIA (`basia.famula.pl`) | Wielkopolska and the west, 18th-20th century: baptisms, marriages, deaths and banns from civil registers and Catholic and Evangelical parishes, over 7 million entries from more than 700 places. Search by surname, given name, place (with a radius in km) and years; the surname match is fuzzy unless a percentage is given. Rows link to scans; the units with scans are on szukajwarchiwach. |
| Genealogia w Archiwach (`genealogiawarchiwach.pl`) | an index started by the state archives in Toruń and Bydgoszcz in 2015; a JavaScript application, so only in the browser |
| `metrikai.lt` | Lithuanian parish-book records, parish by parish (`RKB` = Roman-Catholic parish), about 1.1 million in November 2026 |
| TsDIAL, Lviv (`tsdial.archives.gov.ua`) | the archive's site; its inventories are PDFs there. The metrical books themselves are online in ARCHIUM, below |
| Digital libraries: Polona (`polona.pl`, the National Library), Śląska (`sbc.org.pl`), Małopolska (`mbc.malopolska.pl`), Wielkopolska (`wbc.poznan.pl`); FBC (`fbc.pionier.net.pl`) searches all dLibra libraries at once | old printed material: look there for diocesan schematisms (the parishes and their villages, year by year), address books and newspapers |

## TsDIAL Lviv: ARCHIUM (archium.tsdial.archives.gov.ua)

The Central State Historical Archive in Lviv shows its digitized files in ARCHIUM: free, no login,
scans about 2000 px wide. For Eastern Galicia it is the first place to look before any letter to Lviv.
It refuses requests from scripts (HTTP 403): use it in the user's browser like the other sites in
the next section. Checked November 2026.

| | |
|---|---|
| Roman-Catholic metrical books | fond 618 opis 2, ~4 000 units, inventory id **1446** |
| Greek-Catholic metrical books | fond 201 opis 4a, inventory id **666**: the parishes' books and the consistory's copies ("Копії") of them; a few Roman-Catholic communities' deaths are in it too |
| a whole inventory at once | `/api/v1/inventories/<id>?Limit=5000&Page=1`, then `Page=2` and on while pages come back full (unit numbers in 201/4a run past 10 000): JSON whose `View` field is the inventory as HTML rows (unit number, title, years, link to the files) |
| a unit's scans | `/file-viewer/<files id>`; the images are the `img[data-observe-src]` elements, in viewer order, each `/static/files/<id // 1000>/<id>.jpg` |
| from Geneteka | `search --links` rows for parishes in Ukraine often point at `/file-viewer/<files id>#file-<image id>`: that image is the act |

- **Read the whole inventory and filter it yourself.** The site's search box matches fragments of
  words and shows five results a page. One inventory URL opened in a tab gives every unit; read its
  `View` rows and search them locally.
- **The titles are in Ukrainian.** Village names are transliterated (Polish `Dębina` might stand as
  `Дембіна`), and a parish's units list its villages as "… з приналежними до парафії селами …"
  ("with the villages belonging to the parish …"). Search for the Ukrainian form of the village,
  for the parish seat, and for the neighbouring villages: a village's books are usually filed under
  its parish seat, not under its own name.
- **Listed is not digitized.** A unit in the inventory can open to "page not found" or to a viewer
  with no images. Log it as not online, with the signature, for a letter later.
- **The years in a title are the unit's range**, not a promise that every year is inside: map the
  volume before reading (`scans.md`).

- **Pages in the viewer can be out of order**, and a unit can hold years or a village its title doesn't
  name: read the page headers, not the position.

## Need a real browser or an account

| Source | Why | Worth it for |
|---|---|---|
| `szukajwarchiwach.gov.pl` | bot protection (Imperva); a real browser passes | scans of parish and civil books, PUR files, court files, every AP inventory |
| Gesher Galicia | JavaScript app; some content for members | Galician records incl. Jewish, record inventories, cadastral maps (see below) |
| `genealogyindexer.org` | its robots.txt forbids `/search/` to every automated client (checked November 2026): the user searches it themselves | city directories, yizkor books, school yearbooks, and the full text of the Austro-Hungarian casualty lists (searchable by script elsewhere: "Military" above) |
| FamilySearch | login, since November 2026 also for the catalog | indexes, the film catalog, emigrant documents (see below) |

**GenBaza (`genbaza.pl`) is for the user only.** It holds scans found nowhere else, but its regulations
(§ 7) forbid automated access, and an agent driving a browser is automation. Never open it, logged in or
not. Give the user a list (parish, book, years, what to look for, which file to save) and read the files
they hand over.

Use these through a browser session the user can see (Claude in Chrome or a DevTools MCP),
at a human pace. Don't move their cookies into scripts or disguise a script as a browser.
Don't conclude "not online" before these have been tried: between them they hold the scans,
the Jewish records and the address directories no index reproduces.

## FamilySearch (familysearch.org)

Needs the user's login; use their browser session and only read. Never save, edit or
attach anything to their FamilySearch tree. Checked October 2026.

**Record search**: `/search/record/results?q.surname=&q.givenName=&q.anyPlace=&q.birthLikeDate.from=&q.birthLikeDate.to=&f.collectionId=&count=20`
- Places match loosely by default: "Przemyśl" returned births in other towns of the same
  province. Add `q.anyPlace.exact=on` (and `q.surname.exact=on`).
- Even an exact place matches at **any level of FamilySearch's place hierarchy**, which uses
  historical districts: a village filed under an old district comes up for that district's
  town. Read the event place on every row.
- Main Polish collections: `Poland, Church Books, 1568-1990` (`f.collectionId=4135958`) and
  `Poland, Tarnow, Roman Catholic Diocese Church Books, 1612-1900` (`1985025`).
- The Polish index is **thin** next to Geneteka (a handful of rows where Geneteka has
  hundreds). Use it to cross-check and for parishes Geneteka doesn't cover. A record's
  "Residence Place" is often just the house number.
- A record page has no direct scan, only "Check Image Availability", which leads to the catalog.

- Give the user what they need to open it: catalog number, film and image group number, the image range
  and what to look for. A film can open for one login and stay locked for another.

**Catalog**: `/search/catalog/results?q.place=<village>`, grouped by subject (church records,
Jewish records, Ukrainian `Метричні книги`). An entry (`/search/catalog/<id>`) gives the years
and record types per film, the film number and image group number (DGS), and **which archive
the books were filmed in**: a quick way to learn where a parish's books physically are.
- Many Polish church-book films are marked "viewable with additional restrictions": the
  images open **only at a FamilySearch Center or affiliate library**, not at home. Check
  the icon or its tooltip in the Film/Digital Notes table before promising the user a scan.
- Each film row has "Search the Index", which limits the record search to that film.

**Full-text search**: `/search/full-text/results?q.text=<words>` searches machine-read text
of documents. For Polish names it mostly finds **emigrants**: Polish-American newspapers,
US naturalization papers, passenger lists. The text has no Polish letters (`Przemysl`), so
type names without diacritics. Use it for relatives who left; it does not search parish books.

## Gesher Galicia (geshergalicia.org)

Galician records, strongest for Jewish families but not only them. Some content is for
members. Checked October 2026.

- **All Galicia Database**: `www.geshergalicia.org/all-galicia-database/`. A JavaScript app
  that loads its data from `search.geshergalicia.org`; scripts get only "Loading...".
  On 26 October 2026 that data server did not answer at all, so searches were not tested.
  If it doesn't load, say so and move on rather than retrying.
- **Record Inventories** (`/inventory/`): which records survive for a town and in which
  archive (AGAD, the Przemyśl state archive, Ukrainian archives). Read it before writing to
  an archive. Also a JavaScript search form.
- **Map Room** (`maps.geshergalicia.org`): cadastral and town maps. Cadastral maps carry
  house and plot numbers, which link to the `Numerus domus` column of parish registers.
- **Knowledge base**: guides to AGAD's Jewish Galician records, the Przemyśl State Archive
  and Ukrainian archives, and a town locator for old district names.

## Archives: where the books are

- **AP** (state archives) signatures look like `56/1639/0/-/8` (archive/fond/series/unit).
- **Diocesan archives** use plain volume numbers (`21/T. 10`).
- **AGAD fond 301**: Kresy parish books before ~1900. **CDIAL (TsDIAL) Lviv**: Eastern Galicia,
  fond 618 Roman-Catholic, fond 201 op. 4a Greek-Catholic metrical books; many of them on ARCHIUM
  (above).
- **USC Warszawa-Śródmieście**: Kresy books after ~1900 (*księgi zabużańskie*).
- Civil registry offices (USC) keep recent books until they are old enough to pass to the
  state archive; ask the USC of the place for anything more recent than the AP holds.

### Civil registry offices (USC): the death act as a way past a wall

Checked in the consolidated text of *Prawo o aktach stanu cywilnego*, Dz.U. 2026 poz. 393
(November 2026); re-check before quoting it to anyone:
- A death act gives the deceased's **date and place of birth** and the **names and maiden
  names of the parents** (art. 95 ust. 1; older acts usually carry the same data). For a
  20th-century ancestor whose birthplace nobody knows, the full copy of the death act
  (*odpis zupełny*, a verbatim copy with all annotations, art. 44 ust. 2) is the fastest way
  to the right parish.
- A USC keeps **death and marriage acts for 80 years and birth acts for 100 years**, then
  hands them to the state archive within 2 years (art. 28 ust. 1 and 4; books from before 2015:
  art. 128 ust. 1). So every death act from the last 80 years is still in a USC.
- A copy is issued to the person, the spouse, **ascendants, descendants**, siblings, or
  someone who shows a legal interest (art. 45 ust. 1). A grandchild qualifies; the
  grandchild's spouse does not, unless he shows a legal interest.
- The application goes to **any USC the applicant chooses** (art. 44 ust. 5). The quick
  gov.pl e-service covers only the applicant's own, spouse's, children's and parents' acts
  (art. 45 ust. 2); for grandparents and older, an ordinary application at a USC.

## Wikipedia as a source

Before quoting a sentence, check its citation and its author:
`<lang>.wikipedia.org/w/index.php?title=<Article>&action=raw` and
`.../w/api.php?action=query&prop=revisions&titles=<Article>&rvlimit=30&rvprop=ids|timestamp|user|content&rvslots=main&format=json`.
