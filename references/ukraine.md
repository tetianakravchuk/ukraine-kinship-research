# Ukraine-first research guide

Use this guide when the user is from Ukraine, writes in Ukrainian, or the family is tied to a place in present-day Ukraine. It adds a Ukrainian frame to the general skill; it does not replace `evidence-protocol.md`, `privacy-and-safety.md` or `regional-source-routes.md`. Catalogue names below refer to rows in `seed-sources.md`; check the row's provenance and access notes before relying on a site. Statutory periods, fees, procedures and site availability change, so verify them on the official page on the day of use and record what you read.

## 1. Language, terminology and tone

1. Reply in Ukrainian when the user writes Ukrainian. Use Ukrainian forms of present-day places and institutions (Київ, Харків, Одеса, Львів, Миколаїв, Дніпро, Чернігів), with the historical form beside it where records use another one (Киев, Екатеринослав, Николаев). Do not present Russian exonyms as the user's own place names.
2. Frame the research as Ukrainian family history (Ukrainian SSR, Russian Empire, Austria-Hungary, Poland, Romania, Czechoslovakia and Hungary are *jurisdictions at the event date*), not as a Russian-centred "ex-USSR" case. Russian is a language of many records, not of the user's identity or of the place.
3. Quote records in original script and spelling, then translate or transliterate into Ukrainian for the user. Mark Russian, Church Slavonic, Polish, Latin, German, Hungarian, Romanian and Yiddish passages by language.
4. Be sensitive to war, displacement, loss and the Holodomor and repressions. State limits plainly and do not press the user for painful details; ask one focused question at a time.
5. Record `requested_output_language: uk` in `case-intake.yaml`. Script messages have a `uk` catalogue (`scripts/locales/uk.json`); set `KINSHIP_LANG=uk` if the system locale does not select it.

## 2. Name, patronymic and transliteration variants

Build the matrix from `ex-ussr-locale-guide.md` §§3–4 and add the Ukrainian layer below. Keep every variant as a *research form*; the original spelling stays as written.

| Layer | What to try |
| --- | --- |
| Ukrainian vs Russian letters | `і/ї/є/ґ` against `и/е/г`; Олексій/Алексей, Михайло/Михаил, Ірина/Ирина, Ігор/Игорь, Гнат/Игнат, Гринь/Григорий; surnames Мельник/Мельникъ, Гладкий/Гладкой, Білий/Белый, Кравчук/Кравчюк; endings `-ський/-цький/-ий` against Russified `-ский/-цкий/-ой`. |
| Russification in Soviet records | The same person may be Іван in a parish book, Иван in a 1920s–80s civil record and Ivan or Ivan' in an abroad file. Patronymic spelling (Іванович/Иванович, Миколайович/Николаевич) and surname gender endings also shift. |
| Polish and Latin forms (Galicia, Volhynia, Podillia, Right-Bank) | Jan, Józef, Wojciech, Marianna, Katarzyna; surnames with `-ski`, `-icz`, `-uk` and diacritics; Latin *Ioannes, Maria, Catharina*. Greek-Catholic and Roman-Catholic books may record the same person differently. |
| Hungarian, Romanian and German forms (Transcarpathia, Bukovina, Bessarabia, German colonies) | János, Mihály, Ion, Gheorghe, Johann, Georg; Magyarised or Romanianised surnames. |
| Yiddish and Hebrew | Spellings reconstructed from Russian or Polish records; do not merge Jewish and non-Jewish namesakes by sound alone. |
| Nicknames and "vulgar" surnames | Family nicknames (прізвиська) can replace the surname in villages. Keep them as `alias` with their source. |
| Modern Latin transliteration | The 2010 national passport rules (Cabinet resolution No. 55 of 27 January 2010) give forms such as `Kyiv`, `Oleksii`, `Mykhailo`, `Ihor`. Foreign passports, visas and DNA or tree sites issued earlier may use other systems (Aleksey, Oleksiy, Mykhaylo, Igor). Search both and record which one the document uses. |
| Word order and case | Records use genitive and instrumental forms («у Івана Петровича», «Петрова»). A form like «Іван Петрів» can be a name with a father's name or a surname; decide from the column heading (`field-lessons.md` possessive note). |

## 3. Historical region → jurisdiction → first archives

Pick the row by the *place and year of the event*; modern oblasts often do not match the old jurisdiction (`ex-ussr-locale-guide.md` §1). The route table in `regional-source-routes.md` lists catalogue labels; this table adds reasoning.

| Area and period | Typical jurisdiction | First routes |
| --- | --- | --- |
| Left-Bank and Slobozhanshchyna (Chernihiv, Poltava, Sumy, Kharkiv) before 1917 | Russian Empire governorates; church books with confession lists; revision lists | `ДАЧО`, `ДАПО`, `ДАСО`, `ДАХО` online inventories; `ЦДІАК` for Kyiv-level fonds; FamilySearch catalogue by governorate |
| Kyiv, Podillia, Volhynia (Right-Bank) | Kyiv, Podolia and Volhynia governorates; Orthodox and Roman-Catholic books | `ЦДІАК (Киев)`, `ДАКО`, `ДАХмО` catalogue of church books, `ДАРО`; Polish sources for Catholic families |
| South (Katerynoslav, Kherson, Tavriia, Bessarabia) | Governorates settled from the late 18th century; Greek, German, Bulgarian, Jewish and Mennonite communities | `ДАДнО`, `ДАОО`, `ДАМО`; `bessarabia-moldova.md`, `black-sea-germans.md`, `mennonites-russian-germans.md` |
| Galicia (Lviv, Ternopil, Ivano-Frankivsk) before 1918/1939 | Austrian crown land, then Poland; Greek-Catholic and Roman-Catholic parish books, 1840s–1900s land and tax cadastres | `ЦДІАЛ (Львов)`, `Gesher Galicia`, Polish `Szukaj w Archiwach`, `Geneteka`, `habsburg-galicia-bukovina.md` |
| Bukovina (Chernivtsi) | Austrian crown land, then Romania 1918–1940, USSR from 1940 | Chernivtsi regional archive, Romanian and Austrian sources, `«Нескорена Буковина»` for repression lists |
| Transcarpathia (Uzhhorod) | Kingdom of Hungary, Czechoslovakia 1919–1938, Hungary 1939–1944, USSR from 1944–1945 | `«Családfa építés» (matrikula.blog.hu)` for FamilySearch parish books by county; Hungarian National Archives (MNL); Slovak and Czech archives for 1919–1939 |
| Crimea | Taurida governorate, Crimean ASSR, RSFSR (1921–1954), Ukrainian SSR from 1954; occupied since 2014 | State archive of Crimea is under occupation; check whether the file was copied or microfilmed before assuming loss; Crimean Tatar deportation of May 1944 (`chechnya-deportation.md` for method, not region) |
| Donbas, Zaporizhzhia, Kherson, Mariupol | Katerynoslav governorate, then Donetsk and other oblasts; heavy industrial and agricultural migration | Regional archives, evacuated or digitised fonds (see §6), `Arolsen Archives` for forced labour |

## 4. Record types that matter for Ukrainian families

- **Church and civil registration**: parish books (metrical books, confession lists) to 1917–1920s; РАЦС/ДРАЦС civil registry books after 1919. Older civil books are transferred to state archives after statutory periods that differ for births, marriages and deaths; check the current rule and the actual holder. Online copies (`ДАПО ф. Р-9126`, `ДАСО ф. Р-7720`, `ДАК ф. Р-1654` rows in the catalogue) cover only some oblasts and years.
- **Revision lists (ревізькі казки), 1719–1858**, and earlier Hetmanate-era surveys: household lists, not vital records; relationships are asserted by the clerk (`ЦДІАК ф. 51 оп. 3` indexes).
- **1897 census**: few personal lists survive for Ukrainian governorates; use `Каталог сохранившихся переписных листов 1897 г.` to find out if any exist for the place before searching.
- **Holodomor 1932–1933 and 1921–1923 and 1946–1947 famines** (full fate workflow for land loss, famine and camps: `land-loss-famine-camps.md`): the death registers of the period are often incomplete or missing. Use `Національна книга пам'яті жертв Голодомору` (regional volumes) and `Мартиролог жертв Голодомора` as leads. A name in a memorial book is a lead until checked against a civil entry, village council record or family testimony. A missing death entry does not establish when or whether the person died.
- **Repression and deportation**: `Національний банк репресованих («Реабілітовані історією»)`, the `ГДА УІНП` and SBU archive files under the 2015 law (see `field-lessons.md` Ukrainian access note), `Єдиний державний реєстр судових рішень` for modern court decisions, `Відкритий список`. Deportations: 1930s kulak and Polish/German deportations, 1944 Crimean Tatars, 1947 «Operation Vistula» (Akcja Wisła, Lemkos, Boikos and Hutsuls resettled to Poland's north and west), 1951 «Operation West» (Western Ukraine to Siberia). Source routes depend on whether the person was deported, repressed by name or moved as part of a population exchange.
- **Military**: WWI Austro-Hungarian casualty lists (`Verlustlisten Österreich-Ungarns` index), Imperial Russian lists (`ww1-search.md`), Polish army and POW lists (`Straty.pl`), WWII (`ОБД «Мемориал»` is Russia-hosted, see §5), UPA and OUN material in `Електронний архів українського визвольного руху` and ГДА УІНП. Memorial books of the war since 2014 (`Книга пам'яті (война с 2014 года)`) concern contemporary people; keep them as leads for living-person rules.
- **Forced labour (Ostarbeiter) and Nazi occupation**: `Arolsen Archives`, regional Ukrainian archives, `ЦДАВО ф. 3206` for the Reichskommissariat Ukraine, German-held registration (Ausweis) and labour-office cards. A person on a deportation list may have returned, died or stayed abroad; check each separately.
- **Chornobyl**: resettlement and liquidation records are personal and recent; treat them under `privacy-and-safety.md` and verify the legal basis before requesting.

## 5. Source priority and Russian-hosted resources

1. Start with Ukrainian state archives, Ukrainian digital libraries and projects (`Портал украинских госархивов`, `Archium`, `UaRoots`, `ЦДІАК`, `ЦДІАЛ`, regional archive rows, `Вікіджерела: указатель «Архів:…»`, `Duck Inspector`), then FamilySearch, Polish, Austrian, Hungarian, Romanian and German archives for cross-border periods.
2. Russia-hosted resources (`ОБД «Мемориал»`, «Память народа», some regional memorial maps) hold much WWII and Soviet-era material that has no equivalent elsewhere. Use them for source discovery and cross-checking only when the question needs them, record the host, and do not upload personal data or documents to them. If a site is unavailable, blocked or considered unsafe by the user, mark the route `not-checked` with the reason and continue: pursue the original custodian through Ukrainian archives, FamilySearch, ЦАМО or Arolsen when possible, and do not treat unavailability as absence.
3. Do not log in to Russian state portals or give them documents. A user who wishes to request a record from a Russian state body decides this; offer a draft only after they confirm, and note the risk.
4. Memorial and index sites run by volunteers are leads until the original is seen (`evidence-protocol.md`).

## 6. War, occupation and lost archives

1. Check the current status of the holding archive before planning a request: whether the building or fonds were damaged, evacuated, closed, or are in territory outside Ukrainian control (parts of Donetsk, Luhansk, Kherson, Zaporizhzhia oblasts and Crimea). State the limitation in the report. Do not infer loss from a missing website.
2. For occupied or damaged territory, look for:
   - copies elsewhere (FamilySearch microfilm of Soviet-era books, Duck Inspector links, `Вікіджерела`, Polish, Austrian or German duplicates, regional-archive duplicates of civil books held by the oblast archive);
   - digitisation or evacuation programmes announced by the National Archive and the Ukrainian Institute of National Memory (verify the current status);
   - independent paths to the same event: a village council book, a pension file, an enterprise or school fonds, a memorial book, an obituary, a church registry kept abroad, a family document.
3. Never ask the user to travel to or contact people in occupied areas. Do not suggest contacting local officials in occupied territory.
4. Relatives who are displaced, serving in the armed forces, held in occupied territory or missing are potentially living. Apply `privacy-and-safety.md`: do not seek current addresses, locations, unit or service details; do not publish them; keep a `living_status` of `unknown` or `living` until it is established.
5. Offer a respectful pause and an option to skip any topic; a family may not know or may not wish to say what happened.

## 7. Civil-registry and archive requests (Ukraine)

1. Identify the holder first: modern registry office (ДРАЦС) for recent entries, the state archive of the oblast or city for older books. The archive's official page tells you the fond, the years, and whether it accepts online requests.
2. Entitlement rules differ for self, relatives and heirs; the Ministry of Justice's online services and the archive's own site may offer electronic requests. Do not submit one on the user's behalf without their consent and entitlement; see `government-portals.md` and `correspondence.md`.
3. A request letter should state the fond and the call number if known, the full name in original script and variants, the place by its historical name, an approximate year range, and the kind of copy wanted (extract or digital image). Write it in Ukrainian by default.
4. Record every request in `search-log.csv` with the date, the holder, the reply and the limits of the answer. A negative reply states only that the holder did not find or does not hold it; it does not show that the record never existed.

## 8. Typical Ukrainian cases to check against

- Surname spelled differently in the Russian-era parish book and the Soviet civil entry. Treat them as one person only with a second identifier (parents, village, spouse, godparents, dates).
- A common surname in one village (Мельник, Коваль, Шевчук, Бондар, Ковальчук): separate `person_id` values until household and parents agree.
- A Greek-Catholic or Roman-Catholic family in Galicia recorded in Latin or Polish; the same family later in a Soviet Russian-language document.
- A family displaced by Holodomor, WWII, deportation or forced labour: expect gaps, new residence places and re-registered names.
- A village that was renamed, merged, flooded (for example by reservoirs), depopulated or decommunised since 2015–2016: check the historical name, the old and new place forms and `ex-ussr-locale-guide.md` §1 before concluding that a place "does not exist".
