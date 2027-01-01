# The Graham Family Tree — static site

A single-file family-tree website (`index.html`, inline CSS/JS, no build step).
Works from `file://` and on GitHub Pages.

## Publish on GitHub Pages (free)

1. Create a GitHub repository (e.g. `graham-family-tree`).
2. Upload `index.html` (and this README) to the repo root.
3. Repo **Settings → Pages → Build and deployment**: source "Deploy from a
   branch", branch `main`, folder `/ (root)`. Save.
4. The site appears at `https://<username>.github.io/graham-family-tree/`
   within a few minutes.

To update later: edit `index.html`, commit/push (or re-upload), and Pages
redeploys automatically.

## How to update content

Everything lives in the `<script>` at the bottom of `index.html`:

- `PEOPLE` — one entry per person on the pedigree. Fields: `name`, `rel`
  (relationship to Jaxyn), `dates`, `stamp`
  (`confirmed` / `probable` / `remembered` / `unknown`), `body` (HTML shown
  in the pop-up), `sources` (list of `[label, url]` pairs).
- `TREE` — the pedigree structure: `[personId, fatherSubtree, motherSubtree]`.
  Add a generation by nesting another array.
- `EXTENDED` — great-uncles/aunts cards. `LIVING` — living family, name and
  relationship only.

## Privacy rules (do not break)

- Living people: **name and relationship only** — no birthdates,
  addresses, schools, photos, or contact details; a town only where a
  published obituary gives it (Ed's request, Dec 27, 2026). Jaxyn is a
  minor: name only.
- The Kiehl family is omitted by Ed's direction; Margaret Anne Kiehl appears
  only as Seth Edward's mother.
- James Richard Graham's children: Ed lifted the stop Dec 26, 2026 and
  confirmed son Hans Corey Graham (daughter Amanda Graham) and daughters
  Carrie Lynn, Sheri Lynn, and Gay Lynn Graham, plus Hans's wife Brenda
  Graham (different person from Marcia's daughter Brenda) — living, name only. His
  Union-Tribune obituary (Dec 31, 2006, via Legacy pid 20504440) names no
  children in the accessible text.
- Every factual claim keeps its confidence stamp; when research upgrades a
  "probable" to "confirmed," update the stamp and add the source link.

Research behind the content: December 2026 genealogy reports on the
Graham/Nelson/McCord and Warren/Shelleman lines, plus Ed's confirmed family
facts and corrections (one brother James Richard, county dog catcher/park
ranger, Descanso smokejumper story unproven). Updated December 26, 2026 with
Ed's Crawford County breadcrumbs: Frederick Waldo Graham of Meadville (father
of John Bernard and Frederick), Frederick Graham and his son Thomas (probable
Linesville candidate Fredrick A. Graham, 1916–1968), Clarence and Lucy Nelson
of Dicksonburg/Linesville, Mike and Margaret's marriage, Mike at the
Pymatuning spillway, and the confirmed 1950 San Diego household. Next records:
Pennsylvania birth certificates (Frederick 1916, John 1918, Dorothy 1918),
Fredrick Graham's 1968 death certificate, Crawford County Historical Society.

Updated December 26, 2026 (evening): Romayne (Walters) Shelleman spelling
corrected per Ed (records may show Romaine); Norma Beamer, Martha/Miriam
confirmations, Ruth V. Calvert maiden name, George L. Shelleman and Bertha M.
Hoffman as probable-strong parents of John W., Marcia's children Brenda,
Jaymie, and Charles (living, name only) folded in.
Republished to https://edgv2.github.io/Graham-family-tree/ .

Updated December 26, 2026 (late evening): Ruby M. Ferguson Graham research
(probably 1917–1999, parents Carl Ferguson and Marjorie A. Howard, siblings,
children Beverly/Don Allan/Elaine, Thomas still unknown); 1950 census sheet
detail for John Bernard's household (James Pennsylvania-born, Mike and Marcia
California-born, move west bracketed about 1939–1944); James Richard Graham
probably born June 19, 1938 in Pennsylvania, town unknown; Jaxyn's siblings
Aybrahm Travis Graham, Tyler James Graham (mother Vicki Charissa Heth), Kayli
Jo Starner and Destini Maree Starner (father Tim Starner; Becky and Tim
divorced 2000) added living name/relationship only, no birthdates. Tree space
at 64 people / 167 facts. Republished to
https://edgv2.github.io/Graham-family-tree/ .

Updated December 26, 2026 (night): Ed confirmed from the 1950 census sheet
(Conneaut Township, sheet 19) that Frederick Graham of Linesville is John
Bernard's brother — no longer a probable candidate; household Frederick 33
painter at Viscos Co, Ruby 33, Beverly 9, Don 6, Elaine 1, all
Pennsylvania-born. Elaine's married name "Jury" (Don's obituary only)
flagged unconfirmed by family. Tree space at 64 people / 170 facts.
Republished to https://edgv2.github.io/Graham-family-tree/ .

Updated December 26, 2026 (night): added `tree.html` — a clean, shareable,
full-screen tree-only page (chart + Jaxyn's siblings, pan/zoom, Print / Save
PDF button, no stories or research notes) for sending to family. Linked from
the top nav of `index.html` as "Tree only / full-screen tree". Direct link:
https://edgv2.github.io/Graham-family-tree/tree.html . Note: tree.html carries
its own copy of the pedigree data — update both files when the tree changes.

Updated December 26, 2026 (night): Aybrahm Travis Graham placed at the root
of the tree alongside his brother Jaxyn as co-root (Ed's request) on both
index.html and tree.html; living name/relationship only, no birthdates.

Updated December 26, 2026 (night): removed one extended-family person from
the tree entirely per Ed's direction; do not re-add.

Updated December 26, 2026 (night): Ruby Mae Ferguson Graham Find a Grave
memorial 22503610 (Ed-supplied) family members folded in — parents Carl
Ferguson (1889–1944) and Marjorie Alvira (Howard) Ferguson (1892–1980),
spouse Frederick Alan Graham (1916–1968, WWII S 2/C U.S. Navy, Penn Line
Cemetery Linesville Lot N-25; linked memorial 22503611 duplicates 17951134),
siblings Ruth E. Ferguson Thompson (1914–1989), Pauline Ferguson Dearborn
(1927–2015), Hazel R. Ferguson Gosney (1930–2014). Census siblings
Charles/C. Alton and Carlene J. not linked there — kept, discrepancy flagged.
No children linked on memorial. Aybrahm co-root and prior removal preserved.

Updated December 26, 2026 (night): added `family.html` — the entire
family tree, all known branches (Graham/Nelson, Ferguson, McCord,
Warren/Calvert, Shelleman/Walters, and Seth Edward & Becky's children), grouped
by branch with connector lines, pan/zoom, and Print / Save PDF. Living
relatives name/relationship only; dashed cards are probable/unknown.
Linked as "Entire family tree" from index.html and tree.html nav, and
from the top of the Graham Family Tree space. Note: family.html carries
its own branch data copy to update alongside index.html and tree.html.

Updated December 26, 2026 (late): James Richard Graham's children Hans Corey, Carrie Lynn, Sheri Lynn, and Gay Lynn Graham, plus Amanda Graham (Hans's daughter) and Brenda Graham (Hans's wife), stamped Confirmed (Ed-confirmed). Living name-only.

Updated December 26, 2026 (late): removed the "Direct lineage tree" and
"Full family history" links from family.html at Ed's request, so people
sent the entire-family page are not linked through to tree.html or
index.html. Fit and Print / Save PDF controls remain.

Updated December 26, 2026 (late): Seth Edward Graham display name used on the family trees per his request (person/node labels and Seth Edward & Becky branch); historical "Ed confirmed" provenance wording retained.

Updated December 26, 2026 (late): added `seth.html` (Seth Edward Graham's
lineage only) and `rebecca.html` (Rebecca Graham's lineage only) — clean
chart-only shareable pages with pan/zoom and Print / Save PDF, no links to
index.html, tree.html, family.html, or each other. Each carries its own
pedigree data copy to update alongside the other pages. Living relatives
name/relationship only; dashed cards are probable/unknown.
Seth/Rebecca pages show the entire family lineage on each side (Seth:
Graham/Nelson/Ferguson/McCord + children; Rebecca: Warren/Calvert/
Shelleman/Walters + children), starting with Seth Edward Graham /
Rebecca Graham respectively.
Joshua J. Traxler added Dec 26, 2026: Rebecca's maternal half-brother
(same mother Miriam Shelleman; father not Lloyd Warren, father's name not
assumed), children Daymn Traxler and Lily Traxler, their mother Monica
Hand — all living name-only, Confirmed (Ed-confirmed). Spelling Daymn as
Ed wrote.

Updated December 26, 2026 (late): Jim Graham's children Jimmy Graham, John Graham, and Patience Graham added — living name/relationship only, Confirmed (Ed-confirmed). Mother not stated.
Updated December 26, 2026 (late): Johnny Graham's children Emily Graham, Randi Graham, Amber Graham, and Ashley Graham added — living name/relationship only, Confirmed (Ed-confirmed). Mother not stated.
Updated December 26, 2026 (late): Tim Graham displayed as Tim "Shannon" Graham (goes by Shannon); his children Micah Graham, David Graham, and Tim Graham added — living name/relationship only, Confirmed (Ed-confirmed). Mother not stated.
Updated December 26, 2026 (late): Kathy Graham (Jim's wife, mother of Jimmy/John/Patience) and Mari Knorr Graham (Shannon's wife, mother of Micah/David/Tim) added — living name/relationship only, Confirmed (Ed-confirmed).
Updated December 26, 2026 (late): Marlo Knorr added as mother of Emily and Randi Graham only, never married to Johnny Graham; not assumed mother of Amber/Ashley. Distinct spelling from Mari Knorr Graham. Living name/relationship only, Confirmed (Ed-confirmed).
Updated December 26, 2026 (late): Tiffany Goran, daughter of Tim "Shannon" Graham and Jill Gentry (Gentry her new married name), added — living name/relationship only, Confirmed (Ed-confirmed).
Updated December 26, 2026 (late): Wes Lehman, son of Norma Shelleman (Norma Beamer), added — living name/relationship only, Confirmed (Ed-confirmed).
Updated December 26, 2026 (late): Mark Murtoff and Ruth Murtoff Brown, children of Martha Shelleman Murtoff, added living name/relationship only, Confirmed (Ed-confirmed). Scott Warren linked as Miriam Shelleman's son as well as Lloyd H. Warren's (already in tree, no duplicate), Confirmed (Ed-confirmed).

- Dec 26, 2026: Norman Kahmer added as Ann McCord's son, Margaret Anne Kiehl's brother (Confirmed — Ed-confirmed); father not assumed to be Henry H. McCord; name/relationship only.

Updated December 27, 2026: Henry/Ann McCord research pass.
- Confirmed (Margaret Anne Kiehl's Legacy obituary): her parents were
  Henry H. McCord and Ann McCord, both predeceased her; Margaret was born
  in Annapolis in 1949 and grew up in San Diego/Chula Vista.
- Probable-strong: Henry H. McCord born Nov 20, 1918, Kentucky, died
  Nov 1, 1977, San Diego County, last residence ZIP 92123 San Diego
  (Ancestry California death snippet + SSDI mirror; no SSN published).
  Age 31 at Margaret's birth; Kearny Mesa geography fits. Not proven:
  no direct link yet to Ann, Margaret, Navy service, or real estate.
- Probable candidate: Ann = Anne K. McCord, born Mar 26, 1923, listed by
  Dignity at El Camino Memorial, Sorrento Valley, San Diego; death date
  unknown, before 2017. Aggregator ties to 92123/Chula Vista/Spring
  Valley are leads only. K is not assumed to be Kahmer.
- Ed remembers: Henry was Navy, then real estate; family moved through
  Annapolis, Guam, San Diego, and Norfolk, Virginia; Ann was a California
  women's state champion bowler; Ann's son was Norman Kahmer, father
  unknown.
- Still unknown: Ann's maiden name, their marriage, Henry's Navy rating/
  stations and real-estate firm, Ann's bowling year/event, burials, and
  Norman's details. Ruled out: the Georgia Henry H. McCord and Annie
  Holland.
- index.html Henry/Ann cards and tree.html updated with probable stamps;
  family.html/seth.html McCord branch dates/labels marked probable.
  Living people remain name/relationship only.

Updated December 27, 2026: Henry H. McCord confirmed (Ed-confirmed) — Nov 20, 1918, Kentucky – Nov 1, 1977, San Diego County; stamp upgraded from probable-strong to Confirmed in space and index/family/seth/tree. Ann McCord: Ed believes she was born in Maryland but is not sure — recorded Ed-remembers, uncertain; research check Dec 27, 2026 found no corroborating Maryland birth record for Anne K. McCord b. Mar 26, 1923 (Dignity listing gives no birthplace; maiden name unknown, needed for a birth search). Ann remains probable candidate.

## Update Dec 27, 2026 — John Calvin Graham / Newberry
Ed found FamilySearch GST5-LTT. Added William J. Graham + Lavina Jane Kelty, John Calvin Graham (1857–1951) + Ceccelia Jane Newberry (1858–1940, J.J. Newberry's aunt), John Calvin's siblings, and Frederick Waldo's siblings; Frederick Waldo updated 1886–1967. Probable-strong compiled tree (15 sources, 12 behind sign-in); marriage corroborated by 1888 History of Mercer County.

Updated December 27, 2026: Mercer/Ireland ancestors added — William Graham
+ Mary Ewart (Ireland c.1792; Mary remarried John Patterson, Mercer c.1796;
Patterson children Jane m. Andrew Todd, William P., Robert, Mary A.), James
Graham (Ireland, d. 1828 Mercer) + Jane Patterson (dau. Hugh Patterson,
remarried Samuel Cleland), William J. Graham (b. 11 July 1827 Mercer, farmed
Butler 1862–73 then Mercer, school director, First UP Mercer; d. 1897
Probable unverified) + Lavina J. Kelty (dau. David Kelty & Catherine Fisher;
d. 1924 Probable unverified), children John C., Emma K. m. James Hughes,
Mary J., Clara N., Lewis K., Violet N. Josiah Newbury (b. 6 Nov. 1821
Northumberland, son of James Newbury & Sarah Paul) m. 1844 Jane Todd
(b. 17 May 1824 Mercer, dau. Andrew Todd & Jane Patterson Todd); children
Andrew, Mary A. Cooper, James, John, Celia J., Montrose (machinist, Sharon).
John Calvin + Celia half-second cousins through Mary Ewart; Frederick Waldo
descends from Mary Ewart both sides; J.J. Newberry = Frederick Waldo's first
cousin (also half-third cousin via Mary Ewart), Seth Edward's first cousin
3x removed. Major John Graham m. Clara Shuler — children Major John Jr.
1920–2014, Raymond Eugene, Janice Baker, David, Rebecca R. Schloop
1930–2009 (probable-strong identity); living grandchildren name-only.
Andrew Newbury Graham 11 Feb. 1896–9 Sept. 1977 Youngstown, m. Mary Etta
Shelatree 1922 Butler, children Howard Lamont and Muriel Larue (name-only),
buried Slippery Rock. Montrose Ray probable 26 May 1883–16 Aug. 1908
Findley. Victor Dewey probable candidate Victor D. Graham, Pacific
Grove/Carmel dime store, d. Dec. 1972 — not merged certainty. Frederick
Waldo spouse/death/burial still Unknown; Porterville Fred A. Graham
d. Dec. 1967 conflicting-initial candidate, not merged; next record 1900
Findley census. index.html, family.html, seth.html updated (family/seth/
rebecca standalone, no cross-links; living name-only).

Updated December 27, 2026: living Pennsylvania relatives added from
published obituaries, all Confirmed (obituary) — living name/relationship
only, with a town only where the obituary gives it (Ed's request; no
addresses or phone numbers). Graham side (Don Allan Graham obituary,
Royal-Coleman 2023; Darlene "Dolli" A. Graham obituary, Royal-Coleman
July 10, 2025): Darlene "Dolli" A. (Denham) Graham (1946–2025, Don's
wife), Dean Graham and wife Cindy Graham of Linesville, and Damian
Graham (Don and Darlene's son, died before 2023). Their five
grandchildren and nine great-grandchildren are unnamed in the
obituaries and were not added. Shelleman/Murtoff side (Martha F.
Murtoff obituary, Dugan, February 28, 2026): Doug M. Murtoff (Martha's
husband), Ruth Brown and husband Dave Brown of Gardners, Mark Murtoff
and wife Brenda Murtoff of Gardners, Martha's grandchildren Nathaniel
Brown (wife Jodi), Monica Chilcote (husband James), Selena Brown,
Mackenzie Harclerode (husband David), and Travis Murtoff (which of Ruth
or Mark is each grandchild's parent is not stated, so none is assigned),
and Norma Beamer and husband Donnie Beamer of Biglerville (Donnie is
Norma's husband only, not assumed to be Wes Lehman's father; Wes's town
is not added, and Joshua J. Traxler's town remains unknown). Miriam
Jumper predeceased Martha, as already recorded. Elaine's married name
"Jury" remains unconfirmed by the family and her husband Ted was not
added. index.html, family.html, seth.html (Graham side), and
rebecca.html (Murtoff/Beamer side) updated; tree.html (direct lineage
only) unchanged. Tree space at 125 people / 203 facts.

Updated December 27, 2026: Rebecca-side deep research (Warren/Calvert and
Shelleman). Ruth Virginia Calvert probable-strong 14 Jan. 1924 West Fairview –
9 Apr. 2000 Boiling Springs, parents Probable William Wilson Calvert
(1882–1944) + Florence Mason (dates unknown). William Probable son of
George R. Calvert (prob. 1858 Harrisburg–1917) + Sarah E. Bear/Bair
(prob. 1856 Plainfield–1940 Harrisburg); their probable children Herbert,
William, Silas, Homer, Hugh, Elmer. George R. Probable son of George
Phillips Calvert (June 1834–9 Feb. 1865; Civil War Co. D, PA 20th Cavalry,
probable) + Louisa P. Derstine (b. about 1838, m. 1855 Harrisburg), also
probable son William D. (b. 1859). Harold L. Warren dates/parents unknown,
candidates unproven, no Lord Baltimore link. John W. Shelleman
probable-strong son of George L. Shelleman + Bertha M. Hoffman (1940 Tyrone,
Adams County census group); siblings Bertha Byers (confirmed daughter),
Edgar (1925–2004), George F./"Ben" (unresolved), Goldie R. (b. about 1931),
Grace Turner (unproven). George L.'s parents are a Probable lead only —
William Shelleman (Co. K, 184th PA, d. before 25 Sep 1902) + Emma Caroline
Mickley (1866–1951, Adams County) — dashed/questioned, not confirmed;
Maryland birth for George L. NOT confirmed. Bertha Hoffman and Romayne
Walters parents unknown (Ed spells Romayne; records may show Romaine).
12 new deceased probable people on index/family/rebecca, all dashed; living
name-only; Joshua J. Traxler preserved as Rebecca's maternal half-brother.


Updated December 27, 2026: Elaine Jury deep research. Probable-strong Michigan match: Elaine Graham Jury, wife of Theodore John "Ted" Jury (Mary Lou Jury 2018 obituary, Utica MI; grandchildren Matthew & Andrew Jury), matching Don Allan Graham obituary sister Elaine Jury (Ted) and Elaine Graham age. No primary record yet ties Michigan Elaine to Frederick Alan/Ruby; Ted/Matthew/Andrew added probable living name-only on family/seth/index. No contact details.

Updated December 27, 2026: Civil War ancestors research. Probable-strong:
George Phillips Calvert (Rebecca's 3x great-grandfather), Pvt. Co. D, 20th PA
Cavalry/181st Regiment, mustered 27 Feb. 1864, not on muster-out roll,
reported died 9 Feb. 1865; sons George and William admitted to PA Soldiers'
Orphan Schools, Harrisburg, 7 Sep. 1865. Death place/cause/burial unknown —
NOT stated killed in battle; regiment at New Market/Piedmont/Lynchburg/
Kernstown etc., his personal presence unproven. Next: pension T288/T289,
orphan-school application. William J. Graham and Josiah Newbury probable did
not serve (1888 Mercer sketches silent, farming); same-name traps ruled out
(Wm J. Graham 57th PA d.1864, 85th PA d.1863; Josiah Newbury 1st Sgt Co. B
5th PA Reserves was a Northumberland cousin). Nelson/Bub,
Shelleman/Walters/Hoffman, McCord: no proven Civil War ancestor yet; unlinked
leads Francis Nelson (Gettysburg wounded), William Shelleman (184th PA),
George A. Derstine (Harrisburg, Co. B 10th US Inf., widow pension) NOT added
as ancestors. Todd brothers Hugh/William/Robert and Kelty Arthur/Thomas I.
unknown. Civil War section added to index/family/seth/rebecca as appropriate;
living name-only.

Updated December 27, 2026: added `documents.html` — documents and photos
grouped by person (1950 census sheets for John Bernard Graham and Frederick
Alan Graham households, William Shelleman pension card, solo photos of John
Michael "Mike" Graham, plus linked external sources), each with date and
confidence stamp. On each individual family tree (tree.html, family.html,
seth.html, and rebecca.html), clicking the name/card of a person marked
"Documents" goes straight to that person's section on documents.html
(documents.html#person-...); people without documents keep the
"no documents linked yet" panel. Images are embedded (optimized) in the HTML because the
snapshot push is UTF-8 only; optimized copies also kept locally in
assets/docs/. Group photos with unidentified/living people and photos of
minors are held back from the public page pending Ed's identifications.
Living name-only; no SSN/contact details.
Updated December 27, 2026: John Shelleman correction — Ed confirms memorial brick (3 Bn, 313th Inf, 79th Div) is Rebecca's grandfather and remembers he worked at and retired from Masland's carpet factory, Carlisle (C. H. Masland & Sons; no employee/obituary record found yet). Ed does not believe he is the same as John W. Shelleman in records; identity unresolved. Gettysburg College/professor attribution removed (newspaper paragraph was a different bride's father).
John Shelleman also in CCC service (Ed remembers Dec. 27, 2026); Pine Grove Furnace Camp S-51/Company 329 (1933–1942, later Camp Michaux) in Michaux State Forest per Ed, enrollee record not found.

- Galen E. Niedenfuehr (Dec. 27, 2026): Galen E. Niedenfuehr — Ann McCord's step-father; Ed knows him as his great-grandfather and says he was basically Margaret's father from birth; Army and Air Force, participated in a rescue in the Arctic Circle; pretty high up in the Masons (Ed remembers, Dec. 27, 2026; Ed spelling Neidenfuehr, records Galen E. Niedenfuehr b. Dec. 5, 1915 – d. Jan. 1, 2012 San Diego; wife Margaret; Captain USAFR Alaska 1948; 32nd-degree Sciot/Mason). Ed confirmed he meant Ann's step-father.

Updated December 27, 2026: Lloyd/Harold Warren military research. Lloyd H. Warren Confirmed U.S. Air Force veteran (Dugan obituary); service dates/rank/unit/burial Unknown, no indexed VA BIRLS/Gravesite/Find a Grave entry. Harold L. Warren Probable-strong Harold Leeroy Warren (Oct. 3, 1925 Shippensburg – Apr. 1, 1998), son of Harry Warren + Roxanna Wolf/Wolfe; direct link to Ruth/Lloyd unproven, Lloyd not in indexed 1998 notice; no WWII draft/enlistment/BIRLS record found. Ruth maiden Calvert confirmed (Covert is obituary misprint).

- Galen update Dec. 27, 2026: Ed spelling Neidenfuehr, lived San Diego when passed, wife Margaret (Ann's mother presumably). Records: Galen E. Niedenfuehr Dec. 5, 1915–Jan. 1, 2012 San Diego, Greenwood Memorial Park, Masonic tributes; Captain USAFR Intelligence Officer 72nd Reconnaissance Squadron Alaska 1948; SCIOT Galen Neidenfuehr (32). Margaret Mary Niedenfuehr b. Mar. 21, 1904 Maryland d. Mar. 18, 1988 San Diego County, father Anderson mother Dennis — probable Ann's mother, no SSN recorded.

- Galen Arctic rescue research Dec. 27, 2026: World in Peril (Ken White, 1994; full text archive.org) credits Galen Niedenfuehr as editor/reviewer; photo caption debriefing Capt. Allenby crew after locating Kee Bird crew, bottom row incl. Captain Galen Niedenfuehr, Intelligence Officer 46th Recon Sqdn. Kee Bird F-13 45-21768 forced-landed NW Greenland Feb. 21, 1947, 11 crew; Allenby located/dropped supplies; Cavnar C-54 rescued Feb. 24. No record Galen flew rescue/was aboard; intelligence/debrief at Ladd probable-strong, specific participation Ed-remembers, likely Kee Bird. Clobbered Turkey Dec. 23, 1947 same squadron, no Galen named. Added to index/family/seth/tree and documents.html#person-galen-e-niedenfuehr with stamps/links.

- Harold Leeroy Warren deep pass Dec. 27, 2026: Probable-strong Oct. 3, 1925 Shippensburg–Apr. 1, 1998, son Harry Warren + Roxanna Wolf/Wolfe; probable siblings Grace A. Warren Bowers (1909–1990, marriage to Irvin S. Bowers confirmed via son Irvin W. Junior Bowers obituary) and Oren Charles Warren (1934–1975); Harry/Roxanna vitals/parents/marriage/census Unknown (not in six 1940 township indexes around Shippensburg; borough next). Sibling cluster named Donna/Stephen/Gary Lauver + Sherry/Lloyd/Joe Warren (Donna obituary + Ruth Sentinel obituary index Apr. 10–11, 2000, Boiling Springs age 76); Erdman husband Probable Norman Erdman, Ruth Erdman by Dec. 1998. Ed corrected Dec. 27, 2026: Harold was Lloyd's father, but Harold's brother was Sherry and Joe's dad — Harold is NOT Sherry and Joe's father; which brother still a mystery (Oren Charles Warren only probable brother found, not assigned without a record), Sherry/Joe mother not assumed, Ruth confirmed as Lloyd's mother only. Harold–Ruth marriage record still unproven on paper. WWII: no draft/enlistment/Navy/BIRLS/VA grave/Find a Grave found, Sentinel index no WW II/Vet tag — Still a mystery, not proof of no service; same-name Harold Warrens ruled out.
- Ed correction Dec. 27, 2026 (supersedes earlier Harold entries): Harold Warren was Lloyd H. Warren's father, but Harold's brother was Sherry and Joe Warren's dad — Harold is NOT Sherry and Joe's father. Which brother is still a mystery; Oren Charles Warren (1934–1975) is the only probable brother found so far and is not assigned as their father without a record. Sherry and Joe's mother is not assumed; Ruth Calvert Erdman is confirmed as Lloyd's mother only. Propagated to index, tree, family, rebecca, documents, and the tree space.

- Galen Kee Bird photo Dec. 27, 2026: Ed asked to add the debriefing photo to the tree and documents. Embedded optimized in documents.html under Galen E. Niedenfuehr (doc-galen-kee-bird-debrief-photo; Galen far right facing camera, lighter shirt, holding notebook), linked from index story; tree/family/seth Galen cards note the photo and name-click goes to documents.html#person-galen-e-niedenfuehr. Source: Ken White, World in Peril (1994), p. 102, via Archive.org. Local optimized copy assets/docs/galen-kee-bird-debrief.jpg.

- Collapsible top text Dec. 27, 2026 (Ed's request — text blocks at the top
  made it hard to see the trees): on index/tree/family/seth/rebecca the
  intro/legend/surname-history/Civil War blocks above each tree are now
  native <details> sections, closed by default, tap the labeled bar to open.
  Title, nav, and Fit/Print/Documents controls stay visible; all text,
  links, and stamps preserved inside. In-page anchors into a closed block
  auto-open it; printing expands the blocks and restores them after.
  documents.html unchanged (no tree; person anchors untouched).

- Warren findings folded in Dec. 27, 2026 (supersedes the two Harold
  entries above where they conflict): Ed named the brother — Bruce Warren
  was Sherri (Ed spelling; records Sherry Warren Troupe) and Joe Warren's
  dad (Ed remembers); Harold was Lloyd's father only; Oren Charles not
  assumed. Bruce added as a person on index/tree/family/rebecca/documents
  with no invented dates or marriage to Ruth; no record found yet ties him
  to Harold/Harry/Roxanna/Ruth/Sherri/Joe; "Bruce" may be a middle
  name/nickname. Ruth Calvert Erdman probable-strong mother of all six
  (Donna, Stephen, Gary, Sherri/Sherry, Lloyd, Joe) from her Sentinel
  obituary index Apr. 10–11, 2000 + Donna L. Sholly-Green (1942–2014)
  obituary confirming Donna's parents Donald Lauver + Ruth Calvert Erdman
  and siblings Sherry/Steve/Gary/Lloyd/Joe; Norman Erdman probable-strong
  final husband; Donald Lauver confirmed Donna's father, probable Lauver
  husband (Stephen/Gary father probable only). Sibling group added to
  family/rebecca (living Sherri/Joe name-only); Donna card added to index;
  Ruth/Donna + Bruce sections added to documents.html. Harold obituary
  Sentinel Apr. 3, 1998, only indexed relatives Harry W. Warren, Roxanna
  Wolfe Warren, Ruth R. Warren; Ruth R. (84, obituary indexed Jul. 19,
  2000) is NOT Ruth Calvert — wife or older sister still a mystery, not
  assigned. No WWII vet tag in index (weak negative only). Harold probable
  siblings now Grace A. Warren Bowers (1909–1990), Emma Jane Warren Martin
  Clendening (1920–1993), Oren Charles Warren (1934–1975); parents Harry W.
  + Roxanna Wolfe Warren probable. Next: full Sentinel texts Ruth Apr. 11,
  2000 / Harold Apr. 3, 1998 / Ruth R. Jul. 19, 2000 (GenealogyBank/
  Newspapers.com or CCHS/Gardner microfilm); 1930/1940/1950 census Harry
  Warren household Shippensburg for Bruce; county marriage records
  Bruce/Harold + Ruth. Collapsible top-text toggles preserved, closed by
  default.

- Ed's corrections propagated Dec. 27, 2026 (supersedes Harold/Ruth
  entries above where they conflict): Ruth Virginia (Calvert) Warren
  Erdman's identity and Erdman married name Confirmed (Ed); dates
  probable-strong, parents probable, Norman Erdman as the Erdman husband
  probable-strong. Ruth Confirmed mother of Lloyd, Sherri/Sherry, and Joe
  (Ed: Ruth + Harold = Lloyd; Ruth + Bruce, Harold's brother, =
  Sherri/Joe; marriage not assumed) and of Donna (her obituary);
  Stephen/Gary probable-strong. Harold Leeroy Warren (1925 Shippensburg–
  1998) downgraded to candidate/contested/unproven same-name match for
  Lloyd's father Harold L. Warren — Ed doubts it; Harry W./Roxanna Wolfe,
  Grace, Emma Jane, and Oren are a candidate branch, not Lloyd's proven
  paternal line; Bruce's parents unknown (not Harry/Roxanna's son on any
  record). Candidate obituary preview fragments added (Sentinel Apr. 3,
  1998 p.14): retired Letterkenny Army Depot 1987 after 37 years, NARFE,
  Carlisle Moose Lodge 761, Protestant, 243 E. King fragment, "Surviving
  are a son, Harold…" (possible son Harold not documented, not added).
  Census hunt Dec. 27, 2026 negative: no Harry/Roxanna household
  1910–1950 in free sources, no Bruce household tied to the family;
  Bruce R. Warren b.~1893 Southampton Twp, Franklin County, 1940 is a
  different older man — do not merge. Next: full Sentinel texts (Harold
  Apr. 3, 1998 p.14 survivor list; Ruth Apr. 11, 2000; Ruth R. Jul. 19,
  2000), marriage records Harold+Ruth and Bruce+Ruth, Lloyd's birth
  record, FamilySearch census (free account) Harry/Roxanna + anchors,
  NARA 1950 Harold/Bruce/Harry heads Cumberland/Franklin/Perry, Gardner
  index year-by-year "Warren, Bruce", Grace/Emma Jane survivor lists.
  Collapsible toggles preserved closed by default; family.html documents
  link only; seth/rebecca standalone except documents.
- Bonnie Arndt / Harry Wise added Dec. 27, 2026 (Ed remembers): Bonnie
  Arndt is Ruth Virginia (Calvert) Warren Erdman's daughter; her father
  was Harry Wise (dates unknown). Added to family/rebecca sibling list,
  index Ruth card, and a documents.html Harry Wise section with the 1981
  photo (Kathy Carballo Facebook post Dec. 25, 2015, "1981 I believe";
  Harry Wise seated in red shirt, woman in white and two boys in vests
  with medals unidentified, not guessed; screenshot UI cropped,
  optimized copy assets/docs/harry-wise-1981.jpg, embedded in
  documents.html).
- Bonnie Arndt confirmed living Dec. 27, 2026 (Ed): Becky's aunt,
  Lloyd's sister; name-only on public pages. Woman/boys in Harry Wise
  photo unidentified — Ed has no idea, not pursued.

- Updated December 28–29, 2026: William Shelleman framed portrait supplied
  by Ed Dec. 28 (1832–1902 on the paper, Ed-supplied, memorial unverified
  online) added to documents/tree pages; James Richard Graham photo hunt
  Dec. 28 found no verified photo (same-name portraits ruled out, Ed has
  none, KatandJim outreach declined — do not re-offer). Dec. 29 Shelleman
  census hunt: no 1900 William + Emma household in free sources; Emma
  Caroline Mickley's probable-strong 1951 obituary (seven surviving
  children, fathers unassigned; Ernest/Guy lead years postdate William)
  and Frances (Shellman) Champion as William's probable daughter by an
  earlier wife folded into tree/documents (9 deceased people, mother
  blank where unproven). Dec. 29, 2026: San Diego County closed Ed's
  public-records request for John Michael "Mike" Graham's county
  employment records with no responsive records (retention schedule) —
  Confirmed negative search, noted in the Mike story on index.html.
  Living name-only throughout.

Updated January 1, 2027: added `graham-nelson.html` — a focused tree of just
the Graham line (William Graham & Mary Ewart, Ireland c.1792, through James,
William J., John Calvin, Frederick Waldo, John Bernard, and Mike to Seth Edward
Graham, with Aybrahm and Jaxyn as co-roots) and the Nelson line (Clarence
Nelson, Probable, and Lucy, maiden name Bub unconfirmed, parents of Dorothy
Bertha (Nelson) Graham). Frederick Alan Graham's branch included. Living
relatives name-only. Linked from index.html, tree.html, and family.html nav.
Direct link: https://edgv2.github.io/Graham-family-tree/graham-nelson.html

Updated January 1, 2027: Lesley Kinnard added as mother of Ashley Graham
(Johnny Graham's daughter), Ed-confirmed Jan. 1, 2027. Living
name/relationship only. Free-web search that day found no primary record
proving identity against same-name Ashley Grahams / Lesley Kinnards, so no
dates, places, or other details added. Amber Graham's mother remains
unstated; Marlo Knorr remains mother of Emily and Randi only.

Lesley Kinnard branch search Jan. 1, 2027: variants Kinnard/Kinard/
Kennard/Leslie searched with Graham, Johnny, and Ashley, plus obituary
and FamilySearch checks. No free primary record links a same-name Lesley
to Johnny or Ashley, so no parents or ancestors added and no same-name
candidate merged. Settling records: Ashley's birth record naming her
mother's full/maiden name, a Johnny–Lesley marriage record, or Ed/Johnny
memory of Lesley's parents, hometown, or approximate age.
