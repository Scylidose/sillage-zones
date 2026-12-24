# Ottawa

Pack `on-ottawa` · version 1.1.0 · grille 200 m · Canada › Ontario › Ottawa

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 140 179 |
| dont restreintes (aéroport, militaire, prison) | 1 394 |
| dont sans chemin (aucune voie à moins de 60 m) | 29 587 |
| dont en forêt, sans chemin non plus | 28 463 |
| dont traversées par un cours d'eau, sans chemin non plus | 7 917 |
| Cellules retirées par le masque d'eau | 5 810 |
| Villes | 1 |
| Arrondissements et quartiers | 24 |
| Îles | 0 |
| Parcs | 1 216 |
| Repères pratiques | 13 046 |
| Lignes de transport en commun | 357 |

Une cellule appartenant à plusieurs zones (un arrondissement *et* sa ville) n'est comptée qu'une fois dans le total du territoire, mais apparaît dans chacune des zones ci-dessous.

« Retirées par le masque d'eau » est mesuré au moment du rognage, par `build_water_mask.py`. Il ne peut pas être recalculé depuis le pack : les frontières y sont déjà découpées sur la rive, donc ces cellules sont hors des polygones et un recomptage les trouverait toutes à zéro — ce qui se lirait, à tort, comme « pas d'eau ici ».

### Lire les colonnes

| Colonne | Ce que c'est |
|---|---|
| **Brut** | cellules du polygone d'origine, avant toute exclusion |
| **Eau** | parmi elles, retirées par le masque d'eau — elles n'appartiennent à aucune zone |
| **Sans eau** | ce que publie `cell-totals.json` |
| **Restr.** | parmi elles, dans un aéroport, une zone militaire ou une prison |
| **Comptées** | le dénominateur réel de l'app : sans eau − restreintes |
| **Sans chemin** | parmi les comptées, celles qu'aucune voie n'approche à moins de 60 m, hors bois et hors cours d'eau — l'utilisateur peut les marquer inaccessibles zone par zone, elles restent comptées tant qu'il ne le fait pas |

Les cellules boisées et celles que traverse un cours d'eau forment deux autres catégories, marquables de la même façon et comptées dans le résumé ci-dessus. Toutes trois exigent la même chose — aucune voie à moins de 60 m — et sont disjointes : une cellule desservie par un sentier reste accessible, quoi qu'elle contienne.

## Villes (1)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ottawa | 145 989 | 5 810 | 140 179 | 1 394 | **138 785** | 29 587 (21 %) | 1209 |

## Arrondissements et quartiers (24)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| West Carleton-March | ottawa | 38 521 | 2 295 | 36 226 | 42 | **36 184** | 8 543 (24 %) | 39 |
| Rideau-Jock | ottawa | 36 528 | 718 | 35 810 | 22 | **35 788** | 8 411 (24 %) | 93 |
| Osgoode | ottawa | 31 124 | 289 | 30 835 | 17 | **30 818** | 8 424 (27 %) | 45 |
| Orléans South-Navan | ottawa | 9 978 | 31 | 9 947 | 0 | **9 947** | 2 526 (25 %) | 43 |
| Gloucester-Southgate | ottawa | 4 022 | 15 | 4 007 | 510 | **3 497** | 336 (10 %) | 63 |
| Knoxdale-Merivale | ottawa | 2 396 | 36 | 2 360 | 0 | **2 360** | 385 (16 %) | 42 |
| Orléans East-Cumberland | ottawa | 2 792 | 465 | 2 327 | 0 | **2 327** | 193 (8 %) | 51 |
| College | ottawa | 2 325 | 7 | 2 318 | 0 | **2 318** | 187 (8 %) | 60 |
| Bay | ottawa | 3 315 | 1 209 | 2 106 | 732 | **1 374** | 91 (7 %) | 40 |
| Riverside South-Findlay Creek | ottawa | 1 736 | 37 | 1 699 | 42 | **1 657** | 268 (16 %) | 41 |
| Orléans West-Innes | ottawa | 1 603 | 74 | 1 529 | 0 | **1 529** | 94 (6 %) | 54 |
| Barrhaven West | ottawa | 1 399 | 26 | 1 373 | 0 | **1 373** | 57 (4 %) | 58 |
| Kanata North | ottawa | 1 327 | 21 | 1 306 | 0 | **1 306** | 31 (2 %) | 78 |
| Stittsville | ottawa | 1 297 | 12 | 1 285 | 0 | **1 285** | 23 (2 %) | 77 |
| River | ottawa | 1 210 | 57 | 1 153 | 0 | **1 153** | 2 (0 %) | 53 |
| Alta Vista | ottawa | 1 027 | 4 | 1 023 | 9 | **1 014** | 9 (1 %) | 38 |
| Kanata South | ottawa | 843 | 3 | 840 | 0 | **840** |  | 57 |
| Beacon Hill-Cyrville | ottawa | 982 | 142 | 840 | 0 | **840** | 1 (0 %) | 41 |
| Rideau-Rockcliffe | ottawa | 925 | 107 | 818 | 20 | **798** |  | 35 |
| Barrhaven East | ottawa | 698 | 30 | 668 | 0 | **668** | 6 (1 %) | 51 |
| Capital | ottawa | 551 | 50 | 501 | 0 | **501** |  | 44 |
| Kitchissippi | ottawa | 595 | 97 | 498 | 0 | **498** |  | 33 |
| Rideau-Vanier | ottawa | 457 | 40 | 417 | 0 | **417** |  | 37 |
| Somerset | ottawa | 336 | 45 | 291 | 0 | **291** |  | 36 |

## Parcs (1216)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Marlborough Forest ⚠️ | Ottawa › Rideau-Jock | 4 379 |
| Burnt Lands Provincial Park ⚠️ | Ottawa › West Carleton-March | 170 |
| South March Highlands Conservation Forest ⚠️ | Ottawa › West Carleton-March | 144 |
| Torbolton Forest | Ottawa › West Carleton-March | 93 |
| Bruce Pit | Ottawa › Knoxdale-Merivale | 87 |
| Fitzroy Provincial Park | Ottawa › West Carleton-March | 83 |
| Wesley Clover Parks | Ottawa › Bay | 48 |
| Morris Island Conservation Area | Ottawa › West Carleton-March | 45 |
| Hurdman Park | Ottawa › Capital | 33 |
| Monk Environmental Park | Ottawa › Kanata North | 33 |
| Rideau River Provincial Park | Ottawa › Rideau-Jock | 31 |
| Monaghan Forest Park | Ottawa › Rideau-Jock | 30 |
| Conroy Pit | Ottawa › Gloucester-Southgate | 29 |
| Baxter Conservation Area | Ottawa › Rideau-Jock | 27 |
| Sheila McKee Memorial Park | Ottawa › West Carleton-March | 24 |
| Rockcliffe Park | Ottawa › Rideau-Rockcliffe | 21 |
| Petrie Island Park | Ottawa › Orléans East-Cumberland | 20 |
| Walter Baker Park | Ottawa › Kanata South | 20 |
| Parliament Hill | Ottawa › Somerset | 19 |
| Britannia Park | Ottawa › Bay | 19 |
| Cumberland Village Heritage Museum | Ottawa › Orléans East-Cumberland | 18 |
| Beryl Gaffney Park | Ottawa › Barrhaven West | 18 |
| Mooney's Bay Park | Ottawa › River | 17 |
| Millennium Sports Park | Ottawa › Orléans South-Navan | 17 |
| Rideau Hall | Ottawa › Rideau-Rockcliffe | 15 |
| Dominion Arboretum | Ottawa › River | 14 |
| Nepean Creek Park | Ottawa › Knoxdale-Merivale | 13 |
| Stonebridge Trail | Ottawa › Barrhaven West | 12 |
| Brewer Park | Ottawa › Capital | 11 |
| Hog's Back Park | Ottawa › River | 10 |
| Vincent Massey Park | Ottawa › River | 10 |
| Andy Shields Park | Ottawa › Osgoode | 10 |
| Hornets Nest Park ⚠️ | Ottawa › Orléans West-Innes | 9 |
| Andrew Haydon Park ⚠️ | Ottawa › Bay | 9 |
| Carp Fair Grounds ⚠️ | Ottawa › West Carleton-March | 8 |
| Lynda Lane Park ⚠️ | Ottawa › Alta Vista | 8 |
| River Road Park ⚠️ | Ottawa › Rideau-Rockcliffe | 8 |
| David Bartlett Park ⚠️ | Ottawa › Rideau-Jock | 8 |
| Craig Henry Park ⚠️ | Ottawa › Knoxdale-Merivale | 7 |
| Hampton Park ⚠️ | Ottawa › Kitchissippi | 7 |
| Cardinal Creek Community Park ⚠️ | Ottawa › Orléans East-Cumberland | 7 |
| Shefford Sports Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 7 |
| Fletcher Wildlife Gardens ⚠️ | Ottawa › River | 7 |
| Parc de Ottawa (52) ⚠️ | Ottawa › Alta Vista | 7 |
| Pinecrest Recreation Complex and Park ⚠️ | Ottawa › College | 6 |
| Ledbury Park ⚠️ | Ottawa › River | 6 |
| Heart's Desire Forest ⚠️ | Ottawa › Barrhaven East | 6 |
| Commissioners Park ⚠️ | Ottawa › Capital | 6 |
| Kars Recreation Centre ⚠️ | Ottawa › Rideau-Jock | 6 |
| Navan Centennial Park ⚠️ | Ottawa › Orléans South-Navan | 6 |
| Diamond Jubilee Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 6 |
| Heritage Park ⚠️ | Ottawa › Orléans West-Innes | 6 |
| Rick Lytle Park ⚠️ | Ottawa › West Carleton-March | 6 |
| George Nelms Sports Park ⚠️ | Ottawa › Osgoode | 6 |
| Parc de Ottawa (62) ⚠️ | Ottawa › Orléans South-Navan | 6 |
| Fallingbrook Park ⚠️ | Ottawa › Orléans East-Cumberland | 6 |
| Centrepointe Park ⚠️ | Ottawa › College | 5 |
| Ski Hill Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 5 |
| Alexander Grove Park ⚠️ | Ottawa › Stittsville | 5 |
| Leitrim Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 5 |
| Lytle Park ⚠️ | Ottawa › Barrhaven West | 5 |
| Dick Bell Park ⚠️ | Ottawa › Bay | 5 |
| Claudette Cain Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 5 |
| Chapman Mills Conservation Area ⚠️ | Ottawa › Barrhaven East | 5 |
| Beaverpond Park ⚠️ | Ottawa › Kanata North | 5 |
| Stuemer Park ⚠️ | Ottawa › Orléans East-Cumberland | 5 |
| Ken Ross Park ⚠️ | Ottawa › Barrhaven East | 5 |
| Ben Franklin Park East ⚠️ | Ottawa › Knoxdale-Merivale | 4 |
| Clarke Fields Park ⚠️ | Ottawa › Barrhaven West | 4 |
| Parc de Ottawa ⚠️ | Ottawa › Knoxdale-Merivale | 4 |
| Linton Park ⚠️ | Ottawa › River | 4 |
| McCarthy Park ⚠️ | Ottawa › River | 4 |
| Riverwood Park ⚠️ | Ottawa › River | 4 |
| Richelieu Park ⚠️ | Ottawa › Rideau-Vanier | 4 |
| Frank Ryan Park ⚠️ | Ottawa › Bay | 4 |
| Whitehaven / George C. Brown Park ⚠️ | Ottawa › Bay | 4 |
| Jasmine Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 4 |
| Loyola Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 4 |
| Parc de Ottawa (3) ⚠️ | Ottawa › Rideau-Vanier | 4 |
| W.A. Taylor Conservation Area ⚠️ | Ottawa › Osgoode | 4 |
| Alfred Taylor Recreation Facility - North Gower ⚠️ | Ottawa › Rideau-Jock | 4 |
| Centennial Park ⚠️ | Ottawa › Rideau-Jock | 4 |
| McKendry Park ⚠️ | Ottawa › Osgoode | 4 |
| Carlington Park ⚠️ | Ottawa › River | 4 |
| Bruff Park ⚠️ | Ottawa › Gloucester-Southgate | 4 |
| LeBreton Flats Park ⚠️ | Ottawa › Somerset | 4 |
| Richmond Lions Community Park ⚠️ | Ottawa › Rideau-Jock | 4 |
| Deevy Pines Park ⚠️ | Ottawa › Kanata South | 4 |
| New Edinburgh Park ⚠️ | Ottawa › Rideau-Rockcliffe | 4 |
| Kristina Kiss Park ⚠️ | Ottawa › Kanata South | 4 |
| Parc de Ottawa (31) ⚠️ | Ottawa › Gloucester-Southgate | 4 |
| Parc de Ottawa (32) ⚠️ | Ottawa › Gloucester-Southgate | 4 |
| Ottawa Business Park ⚠️ | Ottawa › Gloucester-Southgate | 4 |
| Barrington Park ⚠️ | Ottawa › Orléans West-Innes | 4 |
| Hidden Lake Park ⚠️ | Ottawa › West Carleton-March | 4 |
| W.C. Levesque Fields ⚠️ | Ottawa › Barrhaven West | 4 |
| Beaverbrook Park ⚠️ | Ottawa › Kanata North | 4 |
| Bill Teron Park ⚠️ | Ottawa › Kanata North | 4 |
| Canadensis ⚠️ | Ottawa › River | 4 |
| Parc de Ottawa (53) ⚠️ | Ottawa › Knoxdale-Merivale | 4 |
| Ray Friel Park ⚠️ | Ottawa › Orléans East-Cumberland | 4 |
| Weybridge Park ⚠️ | Ottawa › Barrhaven West | 3 |
| Gilbey Park ⚠️ | Ottawa › Knoxdale-Merivale | 3 |
| Ben Franklin Park West ⚠️ | Ottawa › Knoxdale-Merivale | 3 |
| Leslie Park ⚠️ | Ottawa › College | 3 |
| Clarke Memorial Centre ⚠️ | Ottawa › Capital | 3 |
| Billings Estate Museum ⚠️ | Ottawa › Alta Vista | 3 |
| Parc de Ottawa (2) ⚠️ | Ottawa › Capital | 3 |
| Science Museum Park ⚠️ | Ottawa › Alta Vista | 3 |
| Sawmill Creek Pool Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Marcel Lalande Park ⚠️ | Ottawa › Orléans East-Cumberland | 3 |
| North Vineyard Park ⚠️ | Ottawa › Orléans West-Innes | 3 |
| Queenswood Ridge Park ⚠️ | Ottawa › Orléans East-Cumberland | 3 |
| Jeanne d'Arc Park ⚠️ | Ottawa › Orléans West-Innes | 3 |
| Windsor Park Ottawa ⚠️ | Ottawa › Capital | 3 |
| Brantwood Park ⚠️ | Ottawa › Capital | 3 |
| Steve MacLean Park ⚠️ | Ottawa › Knoxdale-Merivale | 3 |
| Cattail Creek Park ⚠️ | Ottawa › Kanata South | 3 |
| Whalen Park ⚠️ | Ottawa › Kanata North | 3 |
| Trillium Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 3 |
| Hewitt Park ⚠️ | Ottawa › Kanata South | 3 |
| Clarence Maheral Park ⚠️ | Ottawa › Kanata South | 3 |
| Hazeldean Woods Park (Tamblin Park) ⚠️ | Ottawa › Kanata South | 3 |
| Rickey Place Park ⚠️ | Ottawa › Kanata South | 3 |
| Elizabeth Manley Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Tauvette Park ⚠️ | Ottawa › Orléans West-Innes | 3 |
| Gil-O-Julien Park ⚠️ | Ottawa › Rideau-Rockcliffe | 3 |
| Strathcona Park ⚠️ | Ottawa › Rideau-Vanier | 3 |
| Parc de Ottawa (4) ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Coronation Park ⚠️ | Ottawa › Alta Vista | 3 |
| Pinhey's Point Park ⚠️ | Ottawa › West Carleton-March | 3 |
| Gardenway Park ⚠️ | Ottawa › Orléans East-Cumberland | 3 |
| Heatherington Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Bethune Park ⚠️ | Ottawa › Kanata North | 3 |
| Eccolands Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Valleystream Park ⚠️ | Ottawa › College | 3 |
| Canterbury Park ⚠️ | Ottawa › Alta Vista | 3 |
| Nimiq Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 3 |
| Greenboro Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Peace Park ⚠️ | Ottawa › Osgoode | 3 |
| Osgoode Community Centre ⚠️ | Ottawa › Osgoode | 3 |
| Carroll Homestead Community Park ⚠️ | Ottawa › West Carleton-March | 3 |
| Lansdowne Park ⚠️ | Ottawa › Capital | 3 |
| Portobello Park ⚠️ | Ottawa › Orléans South-Navan | 3 |
| Half Moon Bay Park ⚠️ | Ottawa › Barrhaven West | 3 |
| Bannockburn Park ⚠️ | Ottawa › West Carleton-March | 3 |
| WRENS Way (2) ⚠️ | Ottawa › Alta Vista | 3 |
| Tallwood Woods ⚠️ | Ottawa › College | 3 |
| Dunrobin Community Centre ⚠️ | Ottawa › West Carleton-March | 3 |
| Constance Buckham's Bay Community Centre Park ⚠️ | Ottawa › West Carleton-March | 3 |
| Trevor Vance Park ⚠️ | Ottawa › West Carleton-March | 3 |
| Goulbourn Recreation Complex ⚠️ | Ottawa › Stittsville | 3 |
| River's Bend Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 3 |
| Harold Barnhart Park ⚠️ | Ottawa › Osgoode | 3 |
| Strandherd Ultimate Fields ⚠️ | Ottawa › Barrhaven West | 3 |
| North Sawmill Creek Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Fawn Meadow Park ⚠️ | Ottawa › Gloucester-Southgate | 3 |
| Riverain Park ⚠️ | Ottawa › Rideau-Vanier | 3 |
| Parc de Ottawa (47) ⚠️ | Ottawa › Barrhaven East | 3 |
| Major's Hill Park ⚠️ | Ottawa › Rideau-Vanier | 3 |
| Parc de Ottawa (60) ⚠️ | Ottawa › Barrhaven West | 3 |
| Coyote Trail Park ⚠️ | Ottawa › Orléans East-Cumberland | 3 |
| Fitzroy Harbour Community Centre and Campbell Bicentennial Park ⚠️ | Ottawa › West Carleton-March | 3 |
| Bilberry Park ⚠️ | Ottawa › Orléans West-Innes | 3 |
| Terry Fox Participark ⚠️ | Ottawa › Orléans West-Innes | 3 |
| Bronson Park ⚠️ | Ottawa › Somerset | 3 |
| Raoul Wallenberg Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Arlington Woods Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Kilbirnie Park ⚠️ | Ottawa › Barrhaven West | 2 |
| Grovehurst Park ⚠️ | Ottawa › Barrhaven East | 2 |
| Walkley Albion Park ⚠️ | Ottawa › River | 2 |
| Heron-Walkley Park ⚠️ | Ottawa › Alta Vista | 2 |
| Uplands Riverside Park ⚠️ | Ottawa › River | 2 |
| Uplands Park ⚠️ | Ottawa › River | 2 |
| Paul Landry Park ⚠️ | Ottawa › River | 2 |
| Trappers Park ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Black Rapid Lock ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Des Pionniers Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| W.C. Bowes Park ⚠️ | Ottawa › Kanata North | 2 |
| Watters Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| Marsha Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| London Terrace Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Village Green Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Weston Park ⚠️ | Ottawa › Alta Vista | 2 |
| Rabbi Bulka Kindness Park ⚠️ | Ottawa › Alta Vista | 2 |
| R. George Pushman Park ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Kilreen Park ⚠️ | Ottawa › College | 2 |
| Elmhurst Park ⚠️ | Ottawa › Bay | 2 |
| Morrison Park ⚠️ | Ottawa › College | 2 |
| Barnabe Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Carrière Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Briargreen Park ⚠️ | Ottawa › College | 2 |
| Charing Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Father Richard Ward Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Décarie Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| General Burns Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Isaiah Scharfe Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Eastvale Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 2 |
| McKellar Park ⚠️ | Ottawa › Bay | 2 |
| Grenfell Glen Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Medhurst Park ⚠️ | Ottawa › Knoxdale-Merivale | 2 |
| Neill Nesbitt Park ⚠️ | Ottawa › Barrhaven East | 2 |
| Russell Boyd Park ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Calzavara Family Park ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Reid Park ⚠️ | Ottawa › Kitchissippi | 2 |
| Moloughney Park ⚠️ | Ottawa › Barrhaven West | 2 |
| Sheffield Glen Park ⚠️ | Ottawa › Alta Vista | 2 |
| Greenbriar Park ⚠️ | Ottawa › West Carleton-March | 2 |
| St. Paul's Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Ken Steele Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 2 |
| Kingsview Park ⚠️ | Ottawa › Rideau-Vanier | 2 |
| Overbrook Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Gow Park ⚠️ | Ottawa › Kanata North | 2 |
| Feed Mill Creek Park ⚠️ | Ottawa › Stittsville | 2 |
| Kinburn Community Centre Park ⚠️ | Ottawa › West Carleton-March | 2 |
| City Centre Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 2 |
| Kenmore Bicentennial Park ⚠️ | Ottawa › Osgoode | 2 |
| Mowat Farm Park ⚠️ | Ottawa › Barrhaven West | 2 |
| Palmerston Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 2 |
| Stanley Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Lynwood Park ⚠️ | Ottawa › College | 2 |
| Terry Fox Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| St. François Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Roy Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Walter Upton-Collins Park ⚠️ | Ottawa › Osgoode | 2 |
| Windsor Park Gloucester ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Insmill Park ⚠️ | Ottawa › Kanata North | 2 |
| Bordeleau Park ⚠️ | Ottawa › Rideau-Vanier | 2 |
| Valin Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| Ornamental Gardens ⚠️ | Ottawa › River | 2 |
| Scisson's Park ⚠️ | Ottawa › Kanata South | 2 |
| Shirleys Bay ⚠️ | Ottawa › Bay | 2 |
| Wilfred Murray Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| Parc de Ottawa (14) ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Karsh Park ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Provence Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Stonecrest Park ⚠️ | Ottawa › Barrhaven East | 2 |
| Utman Park ⚠️ | Ottawa › Barrhaven East | 2 |
| Greenpointe Park ⚠️ | Ottawa › Barrhaven East | 2 |
| Richcraft Recreation Complex ⚠️ | Ottawa › Kanata North | 2 |
| J.J. Clarke Park ⚠️ | Ottawa › Kanata South | 2 |
| Norm Childs Park ⚠️ | Ottawa › Osgoode | 2 |
| Munster North Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Robinson Field ⚠️ | Ottawa › Rideau-Vanier | 2 |
| Kings Grant Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Faircrest Heights Park ⚠️ | Ottawa › Alta Vista | 2 |
| Heron Park ⚠️ | Ottawa › Capital | 2 |
| West Houlahan Park ⚠️ | Ottawa › Barrhaven West | 2 |
| South River Drive Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Cardinal Farm Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Vista Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Larkin Park ⚠️ | Ottawa › Barrhaven West | 2 |
| Maplewood Park ⚠️ | Ottawa › Kanata South | 2 |
| Walden Park ⚠️ | Ottawa › Kanata North | 2 |
| Jim Malone Park ⚠️ | Ottawa › Kanata North | 2 |
| WRENS Way ⚠️ | Ottawa › Alta Vista | 2 |
| Moffatt Farm Veterans Park ⚠️ | Ottawa › River | 2 |
| Harold Diceman Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Niven's Woods Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 2 |
| Ottawa Business Park (2) ⚠️ | Ottawa › Gloucester-Southgate | 2 |
| Louis Perrault Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Hiawatha Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Voyageur Park (2) ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Mystery Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Marcel Bériault Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Chapman Mills West, South Forest ⚠️ | Ottawa › Barrhaven East | 2 |
| Henri-Rocque Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Hog's Back Locks Park ⚠️ | Ottawa › River | 2 |
| Lincoln Heights Park ⚠️ | Ottawa › Bay | 2 |
| Bellevue Manor Park ⚠️ | Ottawa › River | 2 |
| Rossignol Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| Sheperds Grove Park ⚠️ | Ottawa › West Carleton-March | 2 |
| Langstaff Drive Soccer Fields ⚠️ | Ottawa › West Carleton-March | 2 |
| Diefenbunker Baseball Diamond ⚠️ | Ottawa › West Carleton-March | 2 |
| Poole Creek Pathway (West) ⚠️ | Ottawa › Stittsville | 2 |
| Green's Creek Sliding Hill ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Aquaview Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Bluegrass Park ⚠️ | Ottawa › Kanata South | 2 |
| Rideau Country Estates South Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Hope Cloutier Park ⚠️ | Ottawa › Kanata South | 2 |
| Watt's Creek Park ⚠️ | Ottawa › Kanata South | 2 |
| Katimavik Woods ⚠️ | Ottawa › Kanata South | 2 |
| Valleyland (2) ⚠️ | Ottawa › Rideau-Jock | 2 |
| Anne Robinson Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Chris Bracken Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Osgoode Nature Reserve ⚠️ | Ottawa › Osgoode | 2 |
| MacDonald Gardens Park ⚠️ | Ottawa › Rideau-Vanier | 2 |
| Somerton Park ⚠️ | Ottawa › Kanata North | 2 |
| Stanley Park (2) ⚠️ | Ottawa › Osgoode | 2 |
| John Gooch Park ⚠️ | Ottawa › Kanata North | 2 |
| Meadowbrook Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Bell Arena Park ⚠️ | Ottawa › College | 2 |
| NCC Aubrey Moodie Park ⚠️ | Ottawa › College | 2 |
| Brucelands Park ⚠️ | Ottawa › College | 2 |
| Dumaurier Park ⚠️ | Ottawa › Bay | 2 |
| Orlando Park Annex ⚠️ | Ottawa › Alta Vista | 2 |
| Grasshopper Hill/Kilborn Park ⚠️ | Ottawa › Alta Vista | 2 |
| Springhurst Park (2) ⚠️ | Ottawa › Capital | 2 |
| Bathgate Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Greely Village Park ⚠️ | Ottawa › Osgoode | 2 |
| Don Boudria Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Eugène Martineau Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Boothfield Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 2 |
| Parc de Ottawa (48) ⚠️ | Ottawa › Somerset | 2 |
| Patrick Dugas Park ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Richmond Conservation Area ⚠️ | Ottawa › Rideau-Jock | 2 |
| Parc de Ottawa (59) ⚠️ | Ottawa › Orléans South-Navan | 2 |
| Parc de Ottawa (65) ⚠️ | Ottawa › Barrhaven West | 2 |
| Rouncey Park ⚠️ | Ottawa › Stittsville | 2 |
| Bert Dowler Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 2 |
| Bradley-Craig Park ⚠️ | Ottawa › Stittsville | 2 |
| François Dupont Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| St-Laurent Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Vernon Recreation Centre ⚠️ | Ottawa › Osgoode | 2 |
| Parc de Ottawa (75) ⚠️ | Ottawa › Capital | 2 |
| Barrett Farm Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 2 |
| Long Island Locks ⚠️ | Ottawa › Osgoode | 2 |
| Riverchase Park ⚠️ | Ottawa › Kanata North | 2 |
| Future Mieshimin Park ⚠️ | Ottawa › Rideau-Rockcliffe | 2 |
| Babe McRae Park ⚠️ | Ottawa › Rideau-Jock | 2 |
| Apollo Crater Park ⚠️ | Ottawa › Orléans East-Cumberland | 2 |
| Pierre Rocque Park ⚠️ | Ottawa › Orléans West-Innes | 2 |
| Burnett Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Redpine Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Bateman Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Mulligan Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Totteridge Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Tierney Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Cindy Mitchell Park ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Parc André Laurendeau Park ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Four Seasons Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Redpath Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Ernie Calcutt Park ⚠️ | Ottawa › River | 1 |
| Arnott Park ⚠️ | Ottawa › River | 1 |
| Cahill Park ⚠️ | Ottawa › River | 1 |
| Banner Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Thornecliffe Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Kinsella Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Queenswood Heights Centennial Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Alcide Trudeau Park (Vars) ⚠️ | Ottawa › Osgoode | 1 |
| Optimiste Park ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Manor Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Sandalwood Park ⚠️ | Ottawa › Alta Vista | 1 |
| Nault Park ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Alda Burt Park ⚠️ | Ottawa › Alta Vista | 1 |
| Hemlock Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Forbes Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Playfair Park ⚠️ | Ottawa › Alta Vista | 1 |
| Sharel Park ⚠️ | Ottawa › Alta Vista | 1 |
| Robert Andrew Russell Park ⚠️ | Ottawa › Alta Vista | 1 |
| Hutton Park ⚠️ | Ottawa › Alta Vista | 1 |
| Kaladar Park ⚠️ | Ottawa › Capital | 1 |
| Pauline Vanier Park ⚠️ | Ottawa › River | 1 |
| Owl Park ⚠️ | Ottawa › River | 1 |
| Agincourt Park ⚠️ | Ottawa › College | 1 |
| Mohawk Park ⚠️ | Ottawa › College | 1 |
| Marlene Catterall Park ⚠️ | Ottawa › Bay | 1 |
| Navaho Park ⚠️ | Ottawa › College | 1 |
| Plouffe Park ⚠️ | Ottawa › Somerset | 1 |
| Jack Purcell Park ⚠️ | Ottawa › Somerset | 1 |
| Laroche Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Manordale Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Roundhay Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Joe Jamieson Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Eleanor Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Carleton Heights Park ⚠️ | Ottawa › River | 1 |
| Ainsley Park ⚠️ | Ottawa › College | 1 |
| Elmridge Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| David Shentow Park ⚠️ | Ottawa › Bay | 1 |
| La Vérendrye Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Roland Michener Park ⚠️ | Ottawa › Kanata North | 1 |
| Westboro Kiwanis Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Craig Park ⚠️ | Ottawa › Kanata North | 1 |
| Beaton Park ⚠️ | Ottawa › Kanata South | 1 |
| Tanglewood Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Olmstead Park ⚠️ | Ottawa › College | 1 |
| Vanessa Gilles Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Bearbrook Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Woodhill Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Agnes Purdy Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Meadowbrook Park (Gloucester) ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Cedarcroft Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Hawthorne Park ⚠️ | Ottawa › Alta Vista | 1 |
| Fairmont Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Cummings Park (Gloucester) ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Trojan Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Appaloosa Park ⚠️ | Ottawa › Kanata South | 1 |
| Pony Park ⚠️ | Ottawa › Kanata South | 1 |
| Helen Redpath Thomson Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Jules Morin Park ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Meadowvale Terrace Park ⚠️ | Ottawa › River | 1 |
| Clare Gardens Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Barry Mullen Park ⚠️ | Ottawa › Bay | 1 |
| Blackburn Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Rooney Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Casgrain Park ⚠️ | Ottawa › Kanata North | 1 |
| Sandwell Green Park ⚠️ | Ottawa › Kanata North | 1 |
| Grassy Plains Park ⚠️ | Ottawa › Kanata South | 1 |
| Huntsman Park ⚠️ | Ottawa › Kanata South | 1 |
| Meadowbreeze Park ⚠️ | Ottawa › Kanata South | 1 |
| Dogwood Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Osgoode Village Park ⚠️ | Ottawa › Osgoode | 1 |
| Joella Park ⚠️ | Ottawa › Osgoode | 1 |
| Notre-Dame-des-Champs Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Yves Chénier Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Harkness Park ⚠️ | Ottawa › Osgoode | 1 |
| Aladdin Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Old Tenth Line Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Ravine Park (Cumberland) ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Caserta Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Ruth Wildgen Park ⚠️ | Ottawa › Bay | 1 |
| Woodburn Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Marchand Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Wyldwood Park ⚠️ | Ottawa › Stittsville | 1 |
| Fringewood Park ⚠️ | Ottawa › Stittsville | 1 |
| Scala Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Bayshore Park ⚠️ | Ottawa › Bay | 1 |
| Bob Mitchell Park ⚠️ | Ottawa › College | 1 |
| Alexander Park ⚠️ | Ottawa › River | 1 |
| Greenlawn Park ⚠️ | Ottawa › College | 1 |
| Ogilvie North Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Lexington Park ⚠️ | Ottawa › River | 1 |
| Dorey Park ⚠️ | Ottawa › Kanata South | 1 |
| Capital Park ⚠️ | Ottawa › Capital | 1 |
| Parkway Park ⚠️ | Ottawa › College | 1 |
| Okanagan Park ⚠️ | Ottawa › College | 1 |
| Pineglen Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Westcliffe Park ⚠️ | Ottawa › College | 1 |
| Williams Park ⚠️ | Ottawa › College | 1 |
| Corkstown Park ⚠️ | Ottawa › Bay | 1 |
| Ed Hollyer Park ⚠️ | Ottawa › Kanata North | 1 |
| Confederation Park ⚠️ | Ottawa › Somerset | 1 |
| Jill Brown Park ⚠️ | Ottawa › Bay | 1 |
| Parc de Ottawa (6) ⚠️ | Ottawa › Stittsville | 1 |
| McNabb Park ⚠️ | Ottawa › Somerset | 1 |
| W.J. Bell Rotary Peace Park ⚠️ | Ottawa › Stittsville | 1 |
| Paul Lindsay Park ⚠️ | Ottawa › Stittsville | 1 |
| West Ridge Park A ⚠️ | Ottawa › Stittsville | 1 |
| Trustee M. Curry Park ⚠️ | Ottawa › Stittsville | 1 |
| Fisher Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Mariah Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Queensway Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Morgan's Grant Woods Park ⚠️ | Ottawa › Kanata North | 1 |
| Mountain Meadows Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Flannery Green ⚠️ | Ottawa › River | 1 |
| Marble Park ⚠️ | Ottawa › River | 1 |
| Palmadeo Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Cresthaven Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Berry Glen Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Mary Durling Park ⚠️ | Ottawa › Stittsville | 1 |
| Par-La-Ville Park ⚠️ | Ottawa › Stittsville | 1 |
| Pioneer Plains Park ⚠️ | Ottawa › Stittsville | 1 |
| Forestglade Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Judy Laughton Park ⚠️ | Ottawa › Kanata North | 1 |
| Bracken Field ⚠️ | Ottawa › Rideau-Jock | 1 |
| Blue Willow Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Silverbirch Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Longleaf Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Celebration Park ⚠️ | Ottawa › River | 1 |
| Parc de Ottawa (13) ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Winterwood Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Raven Park ⚠️ | Ottawa › River | 1 |
| Rideauview Park (2) ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Stinson Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Watters Woods ⚠️ | Ottawa › Barrhaven East | 1 |
| March Central Community Centre and Park ⚠️ | Ottawa › West Carleton-March | 1 |
| McCormick Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Nepean Heritage Walk ⚠️ | Ottawa › College | 1 |
| Pine Vista Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Springhurst Park ⚠️ | Ottawa › Capital | 1 |
| Cobble Hill Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Water Dragon Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Tiger Lily Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Balena Park ⚠️ | Ottawa › Alta Vista | 1 |
| Turtle Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Billings Park ⚠️ | Ottawa › Alta Vista | 1 |
| Bradley Ridge Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Sawyer's Meadow Park ⚠️ | Ottawa › Kanata South | 1 |
| Brookshire Park ⚠️ | Ottawa › Kanata North | 1 |
| Donoghue Memorial Park ⚠️ | Ottawa › College | 1 |
| Sylvia Holden Park ⚠️ | Ottawa › Capital | 1 |
| Sieveright Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Parc de Ottawa (20) ⚠️ | Ottawa › Kanata North | 1 |
| Millstone Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Victoria Park ⚠️ | Ottawa › Osgoode | 1 |
| Rosehill Park ⚠️ | Ottawa › Stittsville | 1 |
| Upcountry Park ⚠️ | Ottawa › Stittsville | 1 |
| Kittiwake Park ⚠️ | Ottawa › Stittsville | 1 |
| Watershield Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Parc de Ottawa (25) ⚠️ | Ottawa › Somerset | 1 |
| Billy Bishop Park ⚠️ | Ottawa › Kanata North | 1 |
| Hunt Club Gate Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Pheasant Run Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Trend Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Andy Moffitt Trail ⚠️ | Ottawa › Barrhaven East | 1 |
| Mattawa Park ⚠️ | Ottawa › Kanata South | 1 |
| Brian Parsons Park ⚠️ | Ottawa › Kanata South | 1 |
| Guinness Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Rideau Canoe Club ⚠️ | Ottawa › River | 1 |
| Whittle-Winter Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Rowe Park ⚠️ | Ottawa › Kanata South | 1 |
| Davis Park ⚠️ | Ottawa › Kanata South | 1 |
| Sewell Park ⚠️ | Ottawa › Kanata South | 1 |
| McGibbon Park ⚠️ | Ottawa › Kanata South | 1 |
| Young's Pond Park ⚠️ | Ottawa › Kanata South | 1 |
| Coyote Run Park ⚠️ | Ottawa › Stittsville | 1 |
| Stonegate Park ⚠️ | Ottawa › Kanata South | 1 |
| Juanita Snelgrove Park ⚠️ | Ottawa › Kanata North | 1 |
| Parc de Ottawa (26) ⚠️ | Ottawa › Kanata North | 1 |
| Jim Malone Park (2) ⚠️ | Ottawa › Kanata North | 1 |
| Sindy Hooper Park ⚠️ | Ottawa › Kanata North | 1 |
| Shetland Park ⚠️ | Ottawa › Kanata South | 1 |
| Parc de Ottawa (27) ⚠️ | Ottawa › River | 1 |
| Proudmore Romina Park ⚠️ | Ottawa › Kanata South | 1 |
| Parc de Ottawa (28) ⚠️ | Ottawa › College | 1 |
| Parc de Ottawa (29) ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Parc de Ottawa (34) ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Dr. John Hopps Park ⚠️ | Ottawa › Rideau-Rockcliffe | 1 |
| Cancer Survivors Park ⚠️ | Ottawa › Alta Vista | 1 |
| Chapel Hill Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Racette Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Big Bird Park (2) ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Beauclaire Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Gérald Poulin Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Chapman Mills West, North Forest ⚠️ | Ottawa › Barrhaven East | 1 |
| Mancini Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Parc de Ottawa (36) ⚠️ | Ottawa › Barrhaven West | 1 |
| Hibiscus Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Glandriel Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Hillside Estates Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Boisdale Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Parc de Ottawa (37) ⚠️ | Ottawa › Somerset | 1 |
| Joseph Laflamme Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Bella Vista Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Barnett Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Valleyland ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Sandpiper Cove Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Lalande Conservation Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Yves Richer Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Galetta Park ⚠️ | Ottawa › West Carleton-March | 1 |
| Saddlebrook Park ⚠️ | Ottawa › West Carleton-March | 1 |
| Jensen Court Park ⚠️ | Ottawa › West Carleton-March | 1 |
| Glen Park ⚠️ | Ottawa › Orléans West-Innes | 1 |
| Willand Lane Woods ⚠️ | Ottawa › West Carleton-March | 1 |
| Harwood Park ⚠️ | Ottawa › West Carleton-March | 1 |
| Weatherly Park ⚠️ | Ottawa › West Carleton-March | 1 |
| Klondike Road Park ⚠️ | Ottawa › Kanata North | 1 |
| Poole Creek Pathway (East) ⚠️ | Ottawa › Stittsville | 1 |
| Ruisseau Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Ludger Landry Park ⚠️ | Ottawa › Osgoode | 1 |
| Ouellette Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Fairmile West Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Rideau Country Estates Centre Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Ravine Park (Kanata) ⚠️ | Ottawa › Kanata South | 1 |
| Jock River Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Chanonhouse Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Escarpment Park (Chimo) ⚠️ | Ottawa › Kanata South | 1 |
| Gordon Scharf Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Jock River Landing ⚠️ | Ottawa › Barrhaven East | 1 |
| Millers Point Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| George McLean Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Hilltop Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Van Vliet Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| White Horse Park ⚠️ | Ottawa › Osgoode | 1 |
| Weslock Park ⚠️ | Ottawa › Kanata North | 1 |
| Neilson Park ⚠️ | Ottawa › Kanata North | 1 |
| Varley Park ⚠️ | Ottawa › Kanata North | 1 |
| Beechcliffe Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Country Place Finger Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Cedardale Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Spratt Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Blair Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Gospel Oak Park ⚠️ | Ottawa › Barrhaven East | 1 |
| Greely West Park ⚠️ | Ottawa › Osgoode | 1 |
| Josie Anselmo Memorial Park ⚠️ | Ottawa › Osgoode | 1 |
| Remic Beach Complex ⚠️ | Ottawa › Kitchissippi | 1 |
| Ottawa Rowing Club ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Shirley's Brook Park ⚠️ | Ottawa › Kanata North | 1 |
| Pebble Trail Woods Park ⚠️ | Ottawa › Osgoode | 1 |
| Tanmount Park ⚠️ | Ottawa › Kanata North | 1 |
| Fentiman Park (3) ⚠️ | Ottawa › Kanata North | 1 |
| Shirley's Brook Park (2) ⚠️ | Ottawa › Kanata North | 1 |
| Old March Town Hall Park ⚠️ | Ottawa › Kanata North | 1 |
| Terry Carisse Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Russvern Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Edward Kidd Parkette ⚠️ | Ottawa › Rideau-Jock | 1 |
| Edward Craig Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Farmstead Ridge Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Parkland ⚠️ | Ottawa › Rideau-Jock | 1 |
| Tom Schonberg Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Judge Park ⚠️ | Ottawa › Bay | 1 |
| Colonnade Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Uplands Pathway Network ⚠️ | Ottawa › River | 1 |
| Meadowlands Park ⚠️ | Ottawa › River | 1 |
| Taylor Park ⚠️ | Ottawa › Osgoode | 1 |
| Echo Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Sutherland Drive Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Blue Rock Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Pike Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Athans Park ⚠️ | Ottawa › Gloucester-Southgate | 1 |
| Orlando Park ⚠️ | Ottawa › Alta Vista | 1 |
| Bruce Timmermans Park ⚠️ | Ottawa › Capital | 1 |
| Sandy Hill Arena ⚠️ | Ottawa › Rideau-Vanier | 1 |
| Rideau Veterans Home Memorial Park ⚠️ | Ottawa › Alta Vista | 1 |
| Stonehenge Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Whiterock Park ⚠️ | Ottawa › Beacon Hill-Cyrville | 1 |
| Van Rens Park ⚠️ | Ottawa › Osgoode | 1 |
| Pindigen Park ⚠️ | Ottawa › Somerset | 1 |
| Orchard Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Mark Yakabuski Park ⚠️ | Ottawa › Stittsville | 1 |
| Littlerock Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Albert Argue Black Park ⚠️ | Ottawa › Stittsville | 1 |
| River Mist Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Parc de Ottawa (51) ⚠️ | Ottawa › Somerset | 1 |
| Howard A. Maguire Park ⚠️ | Ottawa › Stittsville | 1 |
| Parc de Ottawa (57) ⚠️ | Ottawa › Stittsville | 1 |
| Healey's Heath Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Parc de Ottawa (58) ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Parc de Ottawa (61) ⚠️ | Ottawa › Barrhaven West | 1 |
| Parc de Ottawa (64) ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Parc de Ottawa (66) ⚠️ | Ottawa › Capital | 1 |
| August Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Parc de Ottawa (69) ⚠️ | Ottawa › Stittsville | 1 |
| Clarity Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Black Raven Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Memorial Grove Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Mantha Park ⚠️ | Ottawa › Orléans East-Cumberland | 1 |
| Rubicon Park ⚠️ | Ottawa › Stittsville | 1 |
| Mahoney Creek Storm Management Area ⚠️ | Ottawa › Stittsville | 1 |
| Sindy Hooper Park (2) ⚠️ | Ottawa › Kanata North | 1 |
| Eden Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Meynell Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Elevation Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Parc de Ottawa (73) ⚠️ | Ottawa › Kanata North | 1 |
| Bob Mills Park ⚠️ | Ottawa › Stittsville | 1 |
| Station Parkette ⚠️ | Ottawa › Barrhaven East | 1 |
| Dowitcher Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Atrium Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Goldfinch Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Chorus Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Lt. Col. Roland Ashman Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Cappamore Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Watercolours Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Montmère Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Whooping Crane Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Dun Skipper Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Miikana Park ⚠️ | Ottawa › Riverside South-Findlay Creek | 1 |
| Flagstaff Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Moo Meadows Park ⚠️ | Ottawa › Kanata North | 1 |
| Eureka Park ⚠️ | Ottawa › Kanata North | 1 |
| Metric Park ⚠️ | Ottawa › Stittsville | 1 |
| Bate Island Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Brown Natural Area ⚠️ | Ottawa › Rideau-Jock | 1 |
| Checkerspot Park ⚠️ | Ottawa › Rideau-Jock | 1 |
| Fisher Heights Park ⚠️ | Ottawa › Knoxdale-Merivale | 1 |
| Houlahan Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Malvern Park ⚠️ | Ottawa › Barrhaven West | 1 |
| Patterson's Creek Park ⚠️ | Ottawa › Capital | 1 |
| Byron Linear Tramway Park ⚠️ | Ottawa › Kitchissippi | 1 |
| Lakeridge Park ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Parc de Ottawa (88) ⚠️ | Ottawa › Orléans South-Navan | 1 |
| Parc de Ottawa (89) ⚠️ | Ottawa › Somerset | 1 |

554 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1187 parc(s) hors de la fenêtre 10–125 cellules (1184 trop petit(s), 3 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 940 |
| airport | 474 |
| prison | 0 |
| **Total déclaré** | **1 414** |
| dont dans une zone de ce territoire | 1 394 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Ottawa | 1 394 |
| Bay | 732 |
| Gloucester-Southgate | 510 |
| Riverside South-Findlay Creek | 42 |
| West Carleton-March | 42 |
| Rideau-Jock | 22 |
| Rideau-Rockcliffe | 20 |
| Osgoode | 17 |
| Alta Vista | 9 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
