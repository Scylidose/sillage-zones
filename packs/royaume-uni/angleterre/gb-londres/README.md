# Londres

Pack `gb-londres` · version 1.1.0 · grille 200 m · Royaume-Uni › Angleterre

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 100 070 |
| dont restreintes (aéroport, militaire, prison) | 1 009 |
| dont sans chemin (aucune voie à moins de 60 m) | 2 517 |
| dont en forêt, sans chemin non plus | 346 |
| dont traversées par un cours d'eau, sans chemin non plus | 165 |
| Cellules retirées par le masque d'eau | 2 674 |
| Villes | 33 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 14 557 |
| Repères pratiques | 60 635 |
| Lignes de transport en commun | 2 028 |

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

## Villes (33)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Bromley | 9 621 | 27 | 9 594 | 115 | **9 479** | 566 (6 %) | 1195 |
| Hillingdon | 7 471 | 179 | 7 292 | 738 | **6 554** | 211 (3 %) | 968 |
| Havering | 7 399 | 211 | 7 188 | 12 | **7 176** | 705 (10 %) | 930 |
| Barnet | 5 620 | 18 | 5 602 | 6 | **5 596** | 148 (3 %) | 1285 |
| Croydon | 5 531 | 4 | 5 527 | 30 | **5 497** | 98 (2 %) | 567 |
| Enfield | 5 340 | 249 | 5 091 | 0 | **5 091** | 218 (4 %) | 652 |
| Bexley | 4 132 | 252 | 3 880 | 0 | **3 880** | 37 (1 %) | 440 |
| Richmond upon Thames | 3 770 | 156 | 3 614 | 0 | **3 614** | 17 (0 %) | 1172 |
| Redbridge | 3 651 | 43 | 3 608 | 0 | **3 608** | 124 (3 %) | 297 |
| Ealing | 3 584 | 33 | 3 551 | 0 | **3 551** | 37 (1 %) | 385 |
| Hounslow | 3 640 | 100 | 3 540 | 22 | **3 518** | 53 (2 %) | 462 |
| Harrow | 3 267 | 7 | 3 260 | 0 | **3 260** | 84 (3 %) | 168 |
| Greenwich | 3 246 | 224 | 3 022 | 43 | **2 979** | 6 (0 %) | 588 |
| Sutton | 2 806 | 16 | 2 790 | 0 | **2 790** | 67 (2 %) | 372 |
| Brent | 2 791 | 23 | 2 768 | 0 | **2 768** | 5 (0 %) | 173 |
| Merton | 2 418 | 14 | 2 404 | 0 | **2 404** | 7 (0 %) | 390 |
| Waltham Forest | 2 513 | 142 | 2 371 | 0 | **2 371** | 4 (0 %) | 321 |
| Kingston upon Thames | 2 388 | 19 | 2 369 | 0 | **2 369** | 52 (2 %) | 389 |
| Barking and Dagenham | 2 438 | 142 | 2 296 | 0 | **2 296** | 50 (2 %) | 179 |
| Lewisham | 2 264 | 12 | 2 252 | 0 | **2 252** | 2 (0 %) | 594 |
| Newham | 2 484 | 250 | 2 234 | 33 | **2 201** | 1 (0 %) | 354 |
| Wandsworth | 2 269 | 69 | 2 200 | 4 | **2 196** | 9 (0 %) | 350 |
| Haringey | 1 908 | 14 | 1 894 | 0 | **1 894** | 6 (0 %) | 351 |
| Southwark | 1 932 | 77 | 1 855 | 0 | **1 855** | 10 (1 %) | 242 |
| Lambeth | 1 752 | 33 | 1 719 | 0 | **1 719** |  | 229 |
| Camden | 1 408 | 11 | 1 397 | 0 | **1 397** |  | 172 |
| Westminster | 1 420 | 65 | 1 355 | 3 | **1 352** |  | 243 |
| Tower Hamlets | 1 394 | 161 | 1 233 | 0 | **1 233** |  | 373 |
| Hackney | 1 226 | 30 | 1 196 | 0 | **1 196** |  | 185 |
| Hammersmith and Fulham | 1 112 | 54 | 1 058 | 3 | **1 055** |  | 128 |
| Islington | 954 | 2 | 952 | 0 | **952** |  | 169 |
| Kensington and Chelsea | 798 | 19 | 779 | 0 | **779** |  | 76 |
| City of London | 200 | 18 | 182 | 0 | **182** |  | 21 |

## Parcs (14557)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Richmond Park ⚠️ | Richmond upon Thames | 547 |
| Bushy Park ⚠️ | Richmond upon Thames | 267 |
| Hampstead Heath ⚠️ | Camden | 190 |
| Wimbledon Common (2) ⚠️ | Merton | 170 |
| Wimbledon Common ⚠️ | Merton | 169 |
| Putney Heath ⚠️ | Wandsworth | 140 |
| Hampton Court Park ⚠️ | Richmond upon Thames | 127 |
| Trent Park | Enfield | 124 |
| Old Deer Park | Richmond upon Thames | 88 |
| Scadbury Park | Bromley | 85 |
| Harmondsworth Moor | Hillingdon | 83 |
| Hyde Park | Westminster | 83 |
| Bois de Merton (239) | Merton | 83 |
| Hornchurch Country Park | Havering | 81 |
| Mitcham Common | Merton | 80 |
| Park Wood | Hillingdon | 76 |
| The Regent's Park | Westminster | 76 |
| Fryent Country Park | Brent | 72 |
| Fairlop Waters Country Park | Redbridge | 66 |
| Queen Elizabeth Olympic Park | Newham | 66 |
| Stockley Country Park | Hillingdon | 66 |
| Happy Valley | Croydon | 64 |
| Kensington Gardens | Westminster | 63 |
| Beckenham Place Park | Lewisham | 63 |
| Petts Wood | Bromley | 59 |
| Hackney Marshes | Hackney | 59 |
| Hayes Common (2) | Bromley | 58 |
| Monken Hadley Common (2) | Barnet | 58 |
| Blackheath | Lewisham | 56 |
| Bois de Bromley (906) | Bromley | 55 |
| Victoria Park (4) | Tower Hamlets | 53 |
| Crofton Wood | Bromley | 52 |
| Central Park (3) | Barking and Dagenham | 52 |
| Footscray Meadows | Bexley | 51 |
| Wandsworth Common | Wandsworth | 51 |
| Alexandra Park (2) | Haringey | 50 |
| Copse Wood | Hillingdon | 50 |
| Ingrebourne Hill | Havering | 50 |
| Bois de Enfield (25) | Enfield | 49 |
| Gunnersbury Park | Hounslow | 48 |
| Claybury Park | Redbridge | 48 |
| Battersea Park | Wandsworth | 47 |
| Greenwich Park | Greenwich | 46 |
| Wanstead Park | Redbridge | 45 |
| Forêt de Redbridge (5) | Redbridge | 45 |
| Wormwood Scrubs | Hammersmith and Fulham | 45 |
| Scratchwood Park | Barnet | 44 |
| Clapham Common | Wandsworth | 43 |
| Bois de Bromley (913) | Bromley | 43 |
| Crystal Palace Park | Bromley | 42 |
| Parc de Havering (9) | Havering | 42 |
| Parc de Havering (13) | Havering | 42 |
| Park Wood (3) | Bromley | 42 |
| Bretons Park | Havering | 41 |
| Danson Park | Bexley | 41 |
| St Pancras and Islington Cemetery | Barnet | 40 |
| Lesnes Abbey Woods | Bexley | 40 |
| Kings Wood | Croydon | 40 |
| Forêt de Waltham Forest (28) | Waltham Forest | 40 |
| Birch (Selsdon) | Croydon | 38 |
| Lloyd Park | Croydon | 38 |
| Bedfords Park | Havering | 38 |
| Bois de Croydon (418) | Croydon | 38 |
| Beddington Park | Sutton | 37 |
| Harrow Lodge Park | Havering | 37 |
| North Marsh | Hackney | 37 |
| Roding Valley Park | Redbridge | 37 |
| Whitewebbs Wood | Enfield | 37 |
| South Norwood Country Park | Croydon | 36 |
| Dagnam Park | Havering | 36 |
| Hanworth Park | Hounslow | 35 |
| Farthing Downs | Croydon | 35 |
| Brockwell Park | Lambeth | 35 |
| Tooting Bec Common | Wandsworth | 35 |
| Joydens Wood | Bexley | 34 |
| Mad Bess' Wood | Hillingdon | 34 |
| Woolwich Common | Greenwich | 34 |
| Barnes Common (2) | Richmond upon Thames | 34 |
| Bois de Camden (63) | Camden | 34 |
| Addington Hills | Croydon | 33 |
| Roundshaw Downs | Sutton | 33 |
| Minet Country Park | Hillingdon | 33 |
| Coulsdon Common | Croydon | 33 |
| Folkes Lane Wood | Havering | 33 |
| Osterley Park | Hounslow | 33 |
| Beam Parklands | Barking and Dagenham | 33 |
| Kenley Common | Croydon | 32 |
| Ham Common | Richmond upon Thames | 32 |
| In Wood (2) | Croydon | 31 |
| Grovelands Park | Enfield | 30 |
| Finsbury Park | Haringey | 29 |
| Cranford Country Park | Hillingdon | 29 |
| Havering Country Park | Havering | 29 |
| Wanstead Flats (2) | Redbridge | 29 |
| Bois de Croydon (410) | Croydon | 29 |
| Valentines Park | Redbridge | 29 |
| Horsenden Hill Open Space (2) | Ealing | 28 |
| Stanmore Common | Harrow | 28 |
| Oxleas Wood | Greenwich | 28 |
| Mayesbrook Park | Barking and Dagenham | 27 |
| Bedfont Lakes Country Park. | Hounslow | 27 |
| Stanmore Country Park | Harrow | 27 |
| Ham Common Woods | Richmond upon Thames | 27 |
| Harrow Weald Common | Harrow | 27 |
| Bostall Woods | Greenwich | 26 |
| Bois de Bromley (11) | Bromley | 26 |
| Bois de Harrow (97) | Harrow | 26 |
| Tottenham Marshes | Haringey | 26 |
| Burgess Park | Southwark | 26 |
| Purley Way Playing Fields | Croydon | 25 |
| Riddlesdown | Croydon | 25 |
| Sudbrook Park | Richmond upon Thames | 25 |
| Gladstone Park | Brent | 25 |
| Enfield Playing Fields | Enfield | 24 |
| Bois de Bromley (15) | Bromley | 24 |
| Bonnetts Wood | Havering | 24 |
| Horsenden Hill Open Space | Ealing | 24 |
| Bayhurst Wood | Hillingdon | 23 |
| King George's Playing Fields (2) | Barnet | 23 |
| Cuckoo Wood | Bromley | 23 |
| Hainault Recreation Ground | Redbridge | 23 |
| West Hendon Playing Fields | Barnet | 22 |
| Morden Park | Merton | 22 |
| Croham Hurst | Croydon | 21 |
| Oak Hill Park | Barnet | 21 |
| Bois de Croydon (427) | Croydon | 21 |
| Elmstead Wood | Bromley | 21 |
| Morden Hall Park | Merton | 20 |
| West Ham Park | Newham | 20 |
| Eastbrookend Country Park | Barking and Dagenham | 20 |
| Crane Park (2) | Hounslow | 20 |
| New Hill | Croydon | 20 |
| Bois de Waltham Forest (200) | Waltham Forest | 20 |
| Parc de Hillingdon (56) | Hillingdon | 20 |
| Streatham Common | Lambeth | 19 |
| Dulwich Park | Southwark | 19 |
| Bois de Bromley (30) | Bromley | 19 |
| Jubilee Country Park | Bromley | 19 |
| Gilbert's Slade | Waltham Forest | 19 |
| Mile End Park | Tower Hamlets | 19 |
| Bois de Enfield (488) | Enfield | 19 |
| Bois de Redbridge (214) | Redbridge | 19 |
| Bois de Waltham Forest (211) | Waltham Forest | 19 |
| Shepherdleas Wood | Greenwich | 18 |
| Highgate Wood | Haringey | 18 |
| Bois de Richmond upon Thames (128) | Richmond upon Thames | 18 |
| Chiswick House and Grounds | Hounslow | 18 |
| Park Wood (4) | Hillingdon | 18 |
| Beckton District Park | Newham | 18 |
| Primrose Hill | Camden | 17 |
| Tyler's Common | Havering | 17 |
| Wanstead Flats | Redbridge | 17 |
| Pearsons Wood | Hillingdon | 17 |
| Lake Farm Country Park | Hillingdon | 17 |
| Cely Woods | Havering | 17 |
| Barnet Wood | Bromley | 17 |
| Marble Hill Park | Richmond upon Thames | 17 |
| Chalk Wood | Bexley | 17 |
| Pauls Cray Hill Park | Bromley | 17 |
| Bois de Merton (238) | Merton | 17 |
| Beam Valley Country Park | Barking and Dagenham | 17 |
| Bois de Camden (62) | Camden | 17 |
| Lake Wood | Bromley | 16 |
| Barking Park | Barking and Dagenham | 16 |
| East Sheen Common | Richmond upon Thames | 16 |
| Avery Hill Park | Greenwich | 16 |
| Bois de Havering (63) | Havering | 16 |
| Newyears Wood | Bromley | 16 |
| Parc de Hounslow (25) | Hounslow | 16 |
| Southwark Park | Southwark | 16 |
| Highgate Wood (2) | Haringey | 16 |
| Bois de Croydon (425) | Croydon | 16 |
| Chislehurst Common | Bromley | 16 |
| St Paul's Cray Common | Bromley | 16 |
| Oakwood Park | Enfield | 15 |
| Clissold Park | Hackney | 15 |
| Oaks Park | Sutton | 15 |
| Rectory Park | Ealing | 15 |
| Goddington Park | Bromley | 15 |
| Sidmouth Wood | Richmond upon Thames | 15 |
| Leitrim Park | Hounslow | 15 |
| Parc de Barnet (12) | Barnet | 15 |
| Brook Farm Open Space | Barnet | 15 |
| Southmere Park | Bexley | 15 |
| The Green Park | Westminster | 15 |
| Bois de Croydon (412) | Croydon | 15 |
| Ladywell Fields | Lewisham | 15 |
| Millfields Park | Hackney | 15 |
| Sunnyhill Park | Barnet | 14 |
| Arrandene Open Space | Barnet | 14 |
| Pymmes Park | Enfield | 14 |
| Larkswood | Waltham Forest | 14 |
| Birthday Woods | Bromley | 14 |
| Harold Court Woods | Havering | 14 |
| Lordship Recreation Ground | Haringey | 14 |
| Albany Park | Enfield | 14 |
| Holland Park | Kensington and Chelsea | 14 |
| Jack Wood | Greenwich | 14 |
| Barn Elms Sports Centre | Richmond upon Thames | 14 |
| Norman Park | Bromley | 14 |
| Bois de Bromley (144) | Bromley | 14 |
| Pitshanger Park | Ealing | 14 |
| Bois de Hillingdon (93) | Hillingdon | 14 |
| Bois de Havering (113) | Havering | 14 |
| Elthorne Waterside (Elthorne Rough) | Ealing | 14 |
| Bois de Richmond upon Thames (529) | Richmond upon Thames | 14 |
| Bois de Wandsworth (197) | Wandsworth | 14 |
| Bois de Bromley (903) | Bromley | 14 |
| Peckham Rye Park | Southwark | 14 |
| Leyton Jubilee Park | Waltham Forest | 14 |
| Bois de Richmond upon Thames (1001) | Richmond upon Thames | 14 |
| Bois de Croydon (426) | Croydon | 14 |
| Nut Wood | Barnet | 14 |
| Barn Hill Open Space | Brent | 14 |
| Broomfield Park | Enfield | 13 |
| Central Park | Havering | 13 |
| Kemnal Wood | Bromley | 13 |
| Threehalfpenny Wood | Croydon | 13 |
| Bourne Wood | Bromley | 13 |
| Bois de Bromley (24) | Bromley | 13 |
| Hilly Fields | Enfield | 13 |
| Parc de Enfield (12) | Enfield | 13 |
| Ashburton Playing Fields | Croydon | 13 |
| Avenue Park | Hounslow | 13 |
| Goodmayes Park | Redbridge | 13 |
| Bois de Havering (53) | Havering | 13 |
| Whitelands Wood | Bromley | 13 |
| Bois de Richmond upon Thames (15) | Richmond upon Thames | 13 |
| Bois de Southwark (71) | Southwark | 13 |
| Woodpiece | Bromley | 13 |
| Bois de Richmond upon Thames (54) | Richmond upon Thames | 13 |
| Jubilee Park (2) | Enfield | 13 |
| Berwick Glades | Havering | 13 |
| Bois de Camden (61) | Camden | 13 |
| Bois de Wandsworth (198) | Wandsworth | 13 |
| Peckham Rye Common | Southwark | 13 |
| Bois de Bromley (911) | Bromley | 13 |
| Hilly Fields (2) | Lewisham | 13 |
| Tooting Graveney Common | Wandsworth | 13 |
| Durants Park | Enfield | 12 |
| Wimbledon Park | Wandsworth | 12 |
| Lampton Park | Hounslow | 12 |
| Pear Tree Park | Ealing | 12 |
| Jewels Wood | Bromley | 12 |
| Well Wood | Bromley | 12 |
| Hackney Downs | Hackney | 12 |
| Queen’s Wood | Haringey | 12 |
| Islip Manor Meadows | Ealing | 12 |
| Kenton Recreation Ground | Harrow | 12 |
| Canons Park | Harrow | 12 |
| Chiswick Rugby Football Club | Hounslow | 12 |
| Roundshaw Park Playing Fields | Sutton | 12 |
| Boston Manor Park | Hounslow | 12 |
| Hillingdon Court Park | Hillingdon | 12 |
| Eltham Park South | Greenwich | 12 |
| Poulter Park | Sutton | 12 |
| Richardson Evans Memorial Playing Fields | Wandsworth | 12 |
| Ramus Wood | Bromley | 12 |
| Bedfont Lakes South Side. (2) | Hounslow | 12 |
| Rosehill Park | Sutton | 12 |
| Cannon Hill Common | Merton | 12 |
| Cudham Frith | Bromley | 12 |
| Bois de Havering (717) | Havering | 12 |
| Putney Lower Common | Wandsworth | 12 |
| Birch Wood (5) | Croydon | 12 |
| Bois de Bexley (346) | Bexley | 12 |
| Clitterhouse Playing Fields | Barnet | 11 |
| Hawkhurst Wood | Croydon | 11 |
| Devil's Den Woods | Croydon | 11 |
| The Pitts | Hounslow | 11 |
| Rammey Marsh | Enfield | 11 |
| Perivale Park | Ealing | 11 |
| Franks Park | Bexley | 11 |
| Palewell Fields and Common | Richmond upon Thames | 11 |
| Parc de Bexley (3) | Bexley | 11 |
| Forêt de Barnet (12) | Barnet | 11 |
| Bush Wood | Redbridge | 11 |
| Sutcliffe Park | Greenwich | 11 |
| Plumstead Common | Greenwich | 11 |
| Winns Common | Greenwich | 11 |
| Spring Park | Bromley | 11 |
| St. James's Park | Westminster | 11 |
| Harvington Estate | Bromley | 11 |
| Forêt de Waltham Forest (10) | Waltham Forest | 11 |
| Edlmann Memorial Wood | Bromley | 11 |
| Bois de Hillingdon (608) | Hillingdon | 11 |
| Forster Memorial Park | Lewisham | 11 |
| Bois de Richmond upon Thames (1004) | Richmond upon Thames | 11 |
| King George's Park (3) | Wandsworth | 11 |
| South Norwood Lake | Croydon | 11 |
| Harold Wood Park | Havering | 11 |
| Bois de Bromley (916) | Bromley | 11 |
| Copthall Playing Fields | Barnet | 10 |
| Bois de Hillingdon (21) | Hillingdon | 10 |
| Bois de Redbridge (10) | Redbridge | 10 |
| Roe Green Park | Brent | 10 |
| Edgwarebury Park | Barnet | 10 |
| Brent River Park | Brent | 10 |
| Bois de Richmond upon Thames (19) | Richmond upon Thames | 10 |
| Great Oaks | Kingston upon Thames | 10 |
| Gattons Plantation | Bexley | 10 |
| Clayhall Park | Redbridge | 10 |
| Shrewsbury Park | Greenwich | 10 |
| South Marsh | Hackney | 10 |
| Leyton Marsh | Waltham Forest | 10 |
| Crossway Park | Bexley | 10 |
| Bois de Hounslow (60) | Hounslow | 10 |
| Bois de Croydon (262) | Croydon | 10 |
| Bois de Croydon (268) | Croydon | 10 |
| Hockenden Wood | Bromley | 10 |
| Bois de Hillingdon (376) | Hillingdon | 10 |
| Willet Memorial Wood | Bromley | 10 |
| Bois de Barnet (126) | Barnet | 10 |
| Ealing Common | Ealing | 10 |
| Bois de Barnet (227) | Barnet | 10 |
| Castlewood | Greenwich | 10 |
| Bois de Barnet (229) | Barnet | 10 |
| Archers Wood | Enfield | 10 |
| The Waterhouse Plantation | Richmond upon Thames | 10 |
| Bois de Waltham Forest (212) | Waltham Forest | 10 |
| Coppetts Wood Local Nature Reserve ⚠️ | Barnet | 9 |
| Hendon Park ⚠️ | Barnet | 9 |
| Mountsfield Park ⚠️ | Lewisham | 9 |
| Queens Park ⚠️ | Brent | 9 |
| Roundwood Park ⚠️ | Brent | 9 |
| Lords Bushes and Knighton Wood ⚠️ | Redbridge | 9 |
| Whitings Hill Open Space ⚠️ | Barnet | 9 |
| Downham Fields ⚠️ | Lewisham | 9 |
| Bois de Bromley (19) ⚠️ | Bromley | 9 |
| North Cray Woods ⚠️ | Bexley | 9 |
| Bois de Harrow (3) ⚠️ | Harrow | 9 |
| Bishops Wood ⚠️ | Hillingdon | 9 |
| Barnet Playing Fields ⚠️ | Barnet | 9 |
| Springfield Park ⚠️ | Hackney | 9 |
| Sir Joseph Hood Memorial Playing Fields ⚠️ | Merton | 9 |
| Northala Fields ⚠️ | Ealing | 9 |
| Ray Park ⚠️ | Redbridge | 9 |
| Lloyd Park (2) ⚠️ | Waltham Forest | 9 |
| Forêt de Brent ⚠️ | Brent | 9 |
| Bois de Harrow (11) ⚠️ | Harrow | 9 |
| Old Dagenham Park ⚠️ | Barking and Dagenham | 9 |
| East Marsh ⚠️ | Hackney | 9 |
| Seven Kings Park ⚠️ | Redbridge | 9 |
| Arnos Park ⚠️ | Enfield | 9 |
| Cannizaro Park ⚠️ | Merton | 9 |
| Charlton Park ⚠️ | Greenwich | 9 |
| Spring Wood (2) ⚠️ | Havering | 9 |
| Padmall Wood ⚠️ | Bromley | 9 |
| Mollards Wood ⚠️ | Bromley | 9 |
| Ruskin Park ⚠️ | Lambeth | 9 |
| Berwick Woods ⚠️ | Havering | 9 |
| Bois de Wandsworth (106) ⚠️ | Wandsworth | 9 |
| Holwood Park ⚠️ | Bromley | 9 |
| Bois de Wandsworth (200) ⚠️ | Wandsworth | 9 |
| Mabley Green ⚠️ | Hackney | 9 |
| Kennington Park (2) ⚠️ | Lambeth | 9 |
| Rowdown Wood ⚠️ | Croydon | 9 |
| Bois de Enfield (490) ⚠️ | Enfield | 9 |
| Bois de Havering (720) ⚠️ | Havering | 9 |
| Goresbrook Park ⚠️ | Barking and Dagenham | 9 |
| Coldfall Wood ⚠️ | Haringey | 8 |
| Walpole Park ⚠️ | Ealing | 8 |
| Forêt de Redbridge ⚠️ | Redbridge | 8 |
| Duck Wood ⚠️ | Havering | 8 |
| Golders Hill Park ⚠️ | Barnet | 8 |
| Bois de Bromley (12) ⚠️ | Bromley | 8 |
| Bois de Bromley (17) ⚠️ | Bromley | 8 |
| Cheam Recreation Ground ⚠️ | Sutton | 8 |
| Ruxley Wood ⚠️ | Bromley | 8 |
| Pear Wood ⚠️ | Harrow | 8 |
| Woodcock Park ⚠️ | Brent | 8 |
| Montrose Playing Fields ⚠️ | Barnet | 8 |
| One Tree Hill Open Space ⚠️ | Brent | 8 |
| Castle Green ⚠️ | Barking and Dagenham | 8 |
| Upminster Hall Playing Fields ⚠️ | Havering | 8 |
| Bois de Hillingdon (11) ⚠️ | Hillingdon | 8 |
| Hampton Common ⚠️ | Richmond upon Thames | 8 |
| Duppas Hill Recreation Ground ⚠️ | Croydon | 8 |
| The Highams Park ⚠️ | Waltham Forest | 8 |
| Bridgwater Road Fields ⚠️ | Hillingdon | 8 |
| Sydenham Hill Wood ⚠️ | Southwark | 8 |
| Bois de Sutton (18) ⚠️ | Sutton | 8 |
| Forêt de Redbridge (4) ⚠️ | Redbridge | 8 |
| Poverest Park ⚠️ | Bromley | 8 |
| Parc de Hillingdon (14) ⚠️ | Hillingdon | 8 |
| Bois de Ealing (4) ⚠️ | Ealing | 8 |
| Kelsey Park ⚠️ | Bromley | 8 |
| St. Chad's Park ⚠️ | Barking and Dagenham | 8 |
| Parc de Redbridge (2) ⚠️ | Redbridge | 8 |
| Bois de Richmond upon Thames (31) ⚠️ | Richmond upon Thames | 8 |
| Bois de Kingston upon Thames (13) ⚠️ | Kingston upon Thames | 8 |
| Arkley Open Space ⚠️ | Barnet | 8 |
| Bursted Woods ⚠️ | Bexley | 8 |
| Paddington Recreation Ground ⚠️ | Westminster | 8 |
| Bois de Merton (37) ⚠️ | Merton | 8 |
| Bois de Croydon (94) ⚠️ | Croydon | 8 |
| Brook Wood ⚠️ | Bromley | 8 |
| Claybury Wood ⚠️ | Redbridge | 8 |
| Hospital Hill Wood ⚠️ | Redbridge | 8 |
| Bois de Croydon (100) ⚠️ | Croydon | 8 |
| Bois de Bromley (220) ⚠️ | Bromley | 8 |
| Bois de Bromley (229) ⚠️ | Bromley | 8 |
| Saw Pit Plantation ⚠️ | Richmond upon Thames | 8 |
| Bois de Havering (128) ⚠️ | Havering | 8 |
| Chandos Recreation Ground ⚠️ | Harrow | 8 |
| Parc de Bexley (12) ⚠️ | Bexley | 8 |
| Rosehill Park East ⚠️ | Sutton | 8 |
| Raphael Park ⚠️ | Havering | 8 |
| Pevensey Road Nature Reserve and Little Park ⚠️ | Hounslow | 8 |
| Bois de Hillingdon (479) ⚠️ | Hillingdon | 8 |
| Crofton Heath ⚠️ | Bromley | 8 |
| Russia Dock Woodland ⚠️ | Southwark | 8 |
| Bois de Hackney (93) ⚠️ | Hackney | 8 |
| Foxley Wood ⚠️ | Croydon | 8 |
| Bois de Croydon (419) ⚠️ | Croydon | 8 |
| Bois de Hounslow (315) ⚠️ | Hounslow | 8 |
| Bois de Richmond upon Thames (1003) ⚠️ | Richmond upon Thames | 8 |
| Bois de Enfield (489) ⚠️ | Enfield | 8 |
| Dulwich Wood ⚠️ | Southwark | 8 |
| Maryon Park ⚠️ | Greenwich | 8 |
| Highbury Fields ⚠️ | Islington | 8 |
| Chinbrook Meadows ⚠️ | Lewisham | 8 |
| Whetstone Stray ⚠️ | Barnet | 7 |
| Friary Park ⚠️ | Barnet | 7 |
| Hatter's Wood ⚠️ | Havering | 7 |
| Bishop's Park ⚠️ | Hammersmith and Fulham | 7 |
| London Fields ⚠️ | Hackney | 7 |
| Carshalton Park ⚠️ | Sutton | 7 |
| Figges Marsh ⚠️ | Merton | 7 |
| Norwood Grove ⚠️ | Croydon | 7 |
| Scrogginhall Wood ⚠️ | Bromley | 7 |
| Knowlehill Wood ⚠️ | Bromley | 7 |
| Crown Wood ⚠️ | Bromley | 7 |
| Great Molloms Wood ⚠️ | Bromley | 7 |
| Darrick Wood ⚠️ | Bromley | 7 |
| Long Coppice ⚠️ | Bromley | 7 |
| Haynes Park ⚠️ | Havering | 7 |
| Mill Hill Park (2) ⚠️ | Barnet | 7 |
| Brunswick Park (2) ⚠️ | Barnet | 7 |
| Barham Park ⚠️ | Brent | 7 |
| Waterlow Park ⚠️ | Camden | 7 |
| Norwood Park ⚠️ | Lambeth | 7 |
| Norbury Park ⚠️ | Croydon | 7 |
| Bois de Enfield (28) ⚠️ | Enfield | 7 |
| Ravenscourt Park ⚠️ | Hammersmith and Fulham | 7 |
| Forêt de Redbridge (3) ⚠️ | Redbridge | 7 |
| Maryon Wilson Park ⚠️ | Greenwich | 7 |
| Mudchute Park & Farm ⚠️ | Tower Hamlets | 7 |
| WaterWorks Centre Field ⚠️ | Waltham Forest | 7 |
| Ravenor Park ⚠️ | Ealing | 7 |
| Grangewood Park ⚠️ | Croydon | 7 |
| King Edward VII Park ⚠️ | Brent | 7 |
| Little Ilford Park ⚠️ | Newham | 7 |
| Bois de Harrow (4) ⚠️ | Harrow | 7 |
| Spankers Hill Wood ⚠️ | Richmond upon Thames | 7 |
| The Alders (2) ⚠️ | Hillingdon | 7 |
| Summerhouse Hill Wood ⚠️ | Lewisham | 7 |
| Valence Park ⚠️ | Barking and Dagenham | 7 |
| Bois de Richmond upon Thames (21) ⚠️ | Richmond upon Thames | 7 |
| South Park (2) ⚠️ | Redbridge | 7 |
| Bois de Enfield (86) ⚠️ | Enfield | 7 |
| The Closes Recreation Ground ⚠️ | Hillingdon | 7 |
| Dowding Park ⚠️ | Hillingdon | 7 |
| Tugmutton Common ⚠️ | Bromley | 7 |
| Bois de Barnet (12) ⚠️ | Barnet | 7 |
| Mitchley Wood ⚠️ | Croydon | 7 |
| Oxleas Meadow ⚠️ | Greenwich | 7 |
| Bois de Croydon (86) ⚠️ | Croydon | 7 |
| Leafy Grove ⚠️ | Bromley | 7 |
| Rise Park ⚠️ | Havering | 7 |
| Bois de Bromley (158) ⚠️ | Bromley | 7 |
| Parc de Richmond upon Thames (6) ⚠️ | Richmond upon Thames | 7 |
| Bois de Ealing (16) ⚠️ | Ealing | 7 |
| Southall Park ⚠️ | Ealing | 7 |
| Bois de Croydon (200) ⚠️ | Croydon | 7 |
| North Downs Park ⚠️ | Croydon | 7 |
| Parc de Croydon (12) ⚠️ | Croydon | 7 |
| Donkey Wood ⚠️ | Hounslow | 7 |
| Bois de Havering (159) ⚠️ | Havering | 7 |
| Birchmere Park ⚠️ | Greenwich | 7 |
| Bois de Bromley (514) ⚠️ | Bromley | 7 |
| Marnham Fields ⚠️ | Ealing | 7 |
| Bois de Barnet (83) ⚠️ | Barnet | 7 |
| Feltham Marshalling Yards Nature Reserve ⚠️ | Hounslow | 7 |
| Bois de Hillingdon (226) ⚠️ | Hillingdon | 7 |
| Roundabout Wood ⚠️ | Bromley | 7 |
| Springfield Park (2) ⚠️ | Wandsworth | 7 |
| Bois de Enfield (312) ⚠️ | Enfield | 7 |
| Bois de Croydon (416) ⚠️ | Croydon | 7 |
| High Wood (2) ⚠️ | Bromley | 7 |
| Horsenden Wood ⚠️ | Ealing | 7 |
| Bois de Greenwich (455) ⚠️ | Greenwich | 7 |
| James's Wood ⚠️ | Bromley | 7 |
| Pool River Linear Park ⚠️ | Lewisham | 7 |
| Bois de Hillingdon (754) ⚠️ | Hillingdon | 7 |
| Bois de Bromley (910) ⚠️ | Bromley | 7 |
| Bois de Hillingdon (757) ⚠️ | Hillingdon | 7 |
| Bois de Southwark (104) ⚠️ | Southwark | 7 |
| Bois de Redbridge (215) ⚠️ | Redbridge | 7 |
| Bethune Park ⚠️ | Barnet | 6 |
| Hampstead Cemetery ⚠️ | Camden | 6 |
| Sevenacre Plantation ⚠️ | Havering | 6 |
| Montagu Recreation Ground ⚠️ | Enfield | 6 |
| Alexandra Park ⚠️ | Harrow | 6 |
| Bois de Lewisham (2) ⚠️ | Lewisham | 6 |
| Bexley Woods ⚠️ | Bexley | 6 |
| Lily's Wood ⚠️ | Bromley | 6 |
| Dukes Meadows ⚠️ | Hounslow | 6 |
| Redlees Park ⚠️ | Hounslow | 6 |
| Cheam Park ⚠️ | Sutton | 6 |
| Bruce Castle Park ⚠️ | Haringey | 6 |
| Hoblingwell Wood ⚠️ | Bromley | 6 |
| Haggerston Park ⚠️ | Hackney | 6 |
| Chelsfield Hill Wood ⚠️ | Bromley | 6 |
| Sanderstead Plantation ⚠️ | Croydon | 6 |
| Watling Park ⚠️ | Barnet | 6 |
| Harrow Recreation Ground ⚠️ | Harrow | 6 |
| West Harrow Recreation Ground ⚠️ | Harrow | 6 |
| Sydenham Wells Park ⚠️ | Lewisham | 6 |
| Alexandra Park (3) ⚠️ | Kingston upon Thames | 6 |
| Bois de Merton (3) ⚠️ | Merton | 6 |
| Brazil Mill Woods ⚠️ | Hounslow | 6 |
| Millwall Park ⚠️ | Tower Hamlets | 6 |
| Acton Park ⚠️ | Ealing | 6 |
| Bois de Enfield (36) ⚠️ | Enfield | 6 |
| North Acton Playing Fields ⚠️ | Ealing | 6 |
| Upper Norwood Recreation Ground ⚠️ | Croydon | 6 |
| Aylands Open Space ⚠️ | Enfield | 6 |
| Collingwood Recreation Ground ⚠️ | Sutton | 6 |
| Central Park (4) ⚠️ | Newham | 6 |
| Bois de Sutton (17) ⚠️ | Sutton | 6 |
| Canning Town Recreation Ground ⚠️ | Newham | 6 |
| Wick Woodland ⚠️ | Hackney | 6 |
| Beverley Park ⚠️ | Kingston upon Thames | 6 |
| Loxford Park ⚠️ | Redbridge | 6 |
| Bois de Sutton (21) ⚠️ | Sutton | 6 |
| Barn Elms Playing Fields ⚠️ | Richmond upon Thames | 6 |
| Barra Hall Park ⚠️ | Hillingdon | 6 |
| Milne Park ⚠️ | Croydon | 6 |
| Muswell Hill Playing Fields ⚠️ | Haringey | 6 |
| Lyttelton Playing Fields ⚠️ | Barnet | 6 |
| King George's Playing Fields ⚠️ | Havering | 6 |
| Stoney Wood ⚠️ | Barnet | 6 |
| Parc de Kingston upon Thames (3) ⚠️ | Kingston upon Thames | 6 |
| Bois de Hillingdon (51) ⚠️ | Hillingdon | 6 |
| Beech Wood ⚠️ | Barnet | 6 |
| Shirley Heath ⚠️ | Croydon | 6 |
| Parc de Havering (8) ⚠️ | Havering | 6 |
| Hornfair Park ⚠️ | Greenwich | 6 |
| Barnes Common ⚠️ | Richmond upon Thames | 6 |
| Bois de Croydon (90) ⚠️ | Croydon | 6 |
| Bois de Kensington and Chelsea (25) ⚠️ | Kensington and Chelsea | 6 |
| Ninhams Wood ⚠️ | Bromley | 6 |
| Chase Lodge Playing Field ⚠️ | Barnet | 6 |
| Pot Kiln Wood ⚠️ | Havering | 6 |
| Piles Wood ⚠️ | Croydon | 6 |
| Addington Vale ⚠️ | Croydon | 6 |
| Sparrows Den ⚠️ | Bromley | 6 |
| Bois de Richmond upon Thames (83) ⚠️ | Richmond upon Thames | 6 |
| Bois de Hounslow (56) ⚠️ | Hounslow | 6 |
| Bois de Richmond upon Thames (132) ⚠️ | Richmond upon Thames | 6 |
| Bois de Richmond upon Thames (165) ⚠️ | Richmond upon Thames | 6 |
| Forêt de Waltham Forest (9) ⚠️ | Waltham Forest | 6 |
| South Wood ⚠️ | Camden | 6 |
| Bois de Hounslow (106) ⚠️ | Hounslow | 6 |
| Belair Park ⚠️ | Southwark | 6 |
| Bois de Hillingdon (429) ⚠️ | Hillingdon | 6 |
| Downhills Park ⚠️ | Haringey | 6 |
| Sparrow Wood ⚠️ | Bromley | 6 |
| Garden Wood (2) ⚠️ | Bromley | 6 |
| Martens Grove ⚠️ | Bexley | 6 |
| The Woodland Gardens ⚠️ | Richmond upon Thames | 6 |
| Kennel Wood ⚠️ | Croydon | 6 |
| Bessingby Playing Fields ⚠️ | Hillingdon | 6 |
| Rising Sun Woods ⚠️ | Waltham Forest | 6 |
| Forêt de Waltham Forest (30) ⚠️ | Waltham Forest | 6 |
| Pinner Wood ⚠️ | Harrow | 6 |
| Mottingham Sports Ground / Foxes Field ⚠️ | Bromley | 6 |
| Wandsworth Park ⚠️ | Wandsworth | 6 |
| Bois de Wandsworth (206) ⚠️ | Wandsworth | 6 |
| Hadley Green ⚠️ | Barnet | 6 |
| Greenway (2) ⚠️ | Newham | 6 |
| Bush Hill Park ⚠️ | Enfield | 5 |
| Enfield Town Park ⚠️ | Enfield | 5 |
| Grove Farm local nature reserve (2) ⚠️ | Ealing | 5 |
| Preston Park ⚠️ | Brent | 5 |
| Hurlingham Park ⚠️ | Hammersmith and Fulham | 5 |
| The Osiers ⚠️ | Havering | 5 |
| Foxburrow Wood ⚠️ | Havering | 5 |
| Spring Wood ⚠️ | Havering | 5 |
| Enfield Island Village Play Area ⚠️ | Enfield | 5 |
| Blythe Hill Fields ⚠️ | Lewisham | 5 |
| Lesnes Abbey Park ⚠️ | Bexley | 5 |
| Bois de Bexley (7) ⚠️ | Bexley | 5 |
| Loampits Shaw ⚠️ | Bromley | 5 |
| Bois de Bromley (3) ⚠️ | Bromley | 5 |
| Charm Wood ⚠️ | Bromley | 5 |
| Bois de Bromley (5) ⚠️ | Bromley | 5 |
| Horniman Museum and Gardens ⚠️ | Lewisham | 5 |
| Bullers Wood ⚠️ | Bromley | 5 |
| Oakdene Park ⚠️ | Barnet | 5 |
| Harrow Weald Recreation Ground ⚠️ | Harrow | 5 |
| Walker Ground ⚠️ | Enfield | 5 |
| Parc de Harrow (2) ⚠️ | Harrow | 5 |
| Bois de Enfield (23) ⚠️ | Enfield | 5 |
| Parc de Harrow (5) ⚠️ | Harrow | 5 |
| Purley Beeches ⚠️ | Croydon | 5 |
| One Tree Hill ⚠️ | Southwark | 5 |
| Rowley Green Common ⚠️ | Barnet | 5 |
| Abbey Green ⚠️ | Barking and Dagenham | 5 |
| Ashburton Park ⚠️ | Croydon | 5 |
| Glade Lane Canalside Park ⚠️ | Ealing | 5 |
| Bedfont Park ⚠️ | Hounslow | 5 |
| Parc de Hounslow (10) ⚠️ | Hounslow | 5 |
| Thames Barrier Park ⚠️ | Newham | 5 |
| Blondin Park ⚠️ | Ealing | 5 |
| Mansfield Park ⚠️ | Waltham Forest | 5 |
| Windsor Open Space ⚠️ | Barnet | 5 |
| Bois de Hillingdon (14) ⚠️ | Hillingdon | 5 |
| Ludlow Road Open Space ⚠️ | Hounslow | 5 |
| Raleigh Park ⚠️ | Hounslow | 5 |
| Brent Lodge Park (Bunny Park) ⚠️ | Ealing | 5 |
| New Southgate Recreation Ground ⚠️ | Barnet | 5 |
| Whitbread Playing Fields ⚠️ | Redbridge | 5 |
| Croydon Road Recreation Ground ⚠️ | Bromley | 5 |
| The Green (2) ⚠️ | Redbridge | 5 |
| Parc de Hillingdon (12) ⚠️ | Hillingdon | 5 |
| Plashet Park ⚠️ | Newham | 5 |
| Pond Plantation ⚠️ | Richmond upon Thames | 5 |
| Treebox Wood ⚠️ | Richmond upon Thames | 5 |
| Park Wood (2) ⚠️ | Bromley | 5 |
| Cherry Tree Wood ⚠️ | Barnet | 5 |
| Bois de Harrow (8) ⚠️ | Harrow | 5 |
| Hayes End Community Park ⚠️ | Hillingdon | 5 |
| Bois de Hackney ⚠️ | Hackney | 5 |
| Queen Elizabeth's Plantation ⚠️ | Richmond upon Thames | 5 |
| Bois de Bromley (56) ⚠️ | Bromley | 5 |
| Forêt de Barnet (15) ⚠️ | Barnet | 5 |
| Forêt de Barnet (18) ⚠️ | Barnet | 5 |
| Forêt de Barnet (24) ⚠️ | Barnet | 5 |
| Byng Road Playing Fields ⚠️ | Barnet | 5 |
| Bois de Kingston upon Thames (16) ⚠️ | Kingston upon Thames | 5 |
| Bois de Haringey (16) ⚠️ | Haringey | 5 |
| Bois de Westminster (12) ⚠️ | Westminster | 5 |
| Bois de Richmond upon Thames (40) ⚠️ | Richmond upon Thames | 5 |
| Parc de Sutton (61) ⚠️ | Sutton | 5 |
| Heathfield ⚠️ | Croydon | 5 |
| Spring Farm Park ⚠️ | Havering | 5 |
| Parc de Havering (10) ⚠️ | Havering | 5 |
| Addington Park ⚠️ | Croydon | 5 |
| Bois de Hillingdon (69) ⚠️ | Hillingdon | 5 |
| Bois de Wandsworth (17) ⚠️ | Wandsworth | 5 |
| Bois de Greenwich (10) ⚠️ | Greenwich | 5 |
| Bois de Hillingdon (76) ⚠️ | Hillingdon | 5 |
| Bois de Barking and Dagenham (8) ⚠️ | Barking and Dagenham | 5 |
| Bois de Croydon (95) ⚠️ | Croydon | 5 |
| South Park (3) ⚠️ | Bromley | 5 |
| Lime Tree Park ⚠️ | Ealing | 5 |
| Bois de Havering (81) ⚠️ | Havering | 5 |
| Bois de Harrow (30) ⚠️ | Harrow | 5 |
| Bois de Havering (93) ⚠️ | Havering | 5 |
| Bois de Havering (94) ⚠️ | Havering | 5 |
| Sanderstead Recreation Ground ⚠️ | Croydon | 5 |
| Great Bartletts Woods ⚠️ | Greenwich | 5 |
| Forêt de Bromley (24) ⚠️ | Bromley | 5 |
| Bois de Bromley (219) ⚠️ | Bromley | 5 |
| Forêt de Harrow (12) ⚠️ | Harrow | 5 |
| Bois de Camden (7) ⚠️ | Camden | 5 |
| Bois de Havering (104) ⚠️ | Havering | 5 |
| Bois de Hounslow (34) ⚠️ | Hounslow | 5 |
| Bois de Greenwich (26) ⚠️ | Greenwich | 5 |
| Jubilee Meadow and Blackberry Corner ⚠️ | Ealing | 5 |
| Bois de Havering (133) ⚠️ | Havering | 5 |
| Forêt de Havering (38) ⚠️ | Havering | 5 |
| Weaver's Fields ⚠️ | Tower Hamlets | 5 |
| Parc de Sutton (78) ⚠️ | Sutton | 5 |
| Bois de Croydon (261) ⚠️ | Croydon | 5 |
| Addington Vale (2) ⚠️ | Croydon | 5 |
| Upminster Park ⚠️ | Havering | 5 |
| Top Shaw ⚠️ | Croydon | 5 |
| Mellows Park ⚠️ | Sutton | 5 |
| Newton Park West ⚠️ | Harrow | 5 |
| Bois de Wandsworth (122) ⚠️ | Wandsworth | 5 |
| Long Meadow (2) ⚠️ | Kingston upon Thames | 5 |
| Prince of Wales Open Space ⚠️ | Enfield | 5 |
| Bois de Richmond upon Thames (275) ⚠️ | Richmond upon Thames | 5 |
| Bois de Richmond upon Thames (276) ⚠️ | Richmond upon Thames | 5 |
| Lowfield Wood ⚠️ | Havering | 5 |
| Hale Field Park ⚠️ | Hillingdon | 5 |
| Bois de Hillingdon (465) ⚠️ | Hillingdon | 5 |
| Stock Wells ⚠️ | Bromley | 5 |
| Bois de Havering (486) ⚠️ | Havering | 5 |
| Bois de Richmond upon Thames (957) ⚠️ | Richmond upon Thames | 5 |
| White Shaw ⚠️ | Bromley | 5 |
| Rouse Wood ⚠️ | Bromley | 5 |
| Leeson's Wood ⚠️ | Bromley | 5 |
| Perrett's Field ⚠️ | Sutton | 5 |
| Bois de Westminster (113) ⚠️ | Westminster | 5 |
| Bois de Croydon (413) ⚠️ | Croydon | 5 |
| Bois de Bromley (904) ⚠️ | Bromley | 5 |
| Bois de Croydon (417) ⚠️ | Croydon | 5 |
| Bois de Greenwich (456) ⚠️ | Greenwich | 5 |
| Forêt de Waltham Forest (29) ⚠️ | Waltham Forest | 5 |
| Bois de Richmond upon Thames (1000) ⚠️ | Richmond upon Thames | 5 |
| Bois de Hounslow (316) ⚠️ | Hounslow | 5 |
| Forêt de Hillingdon (66) ⚠️ | Hillingdon | 5 |
| Bois de Barnet (230) ⚠️ | Barnet | 5 |
| Stumpshill Wood ⚠️ | Lewisham | 5 |
| Brent Park ⚠️ | Barnet | 5 |
| The Glebelands ⚠️ | Barnet | 5 |
| Bois de Hillingdon (763) ⚠️ | Hillingdon | 5 |
| Down Lane Park ⚠️ | Haringey | 5 |
| Bois de Sutton (227) ⚠️ | Sutton | 5 |
| Stephens House & Grounds ⚠️ | Barnet | 4 |
| Victoria Recreation Ground ⚠️ | Barnet | 4 |
| Big Wood ⚠️ | Barnet | 4 |
| Lammas Park ⚠️ | Ealing | 4 |
| Craig Park ⚠️ | Enfield | 4 |
| Stanley Park ⚠️ | Sutton | 4 |
| Forêt de Barnet ⚠️ | Barnet | 4 |
| Parc de Enfield (7) ⚠️ | Enfield | 4 |
| South Park ⚠️ | Hammersmith and Fulham | 4 |
| Barkingside Recreation Ground ⚠️ | Redbridge | 4 |
| Chestnuts Park ⚠️ | Haringey | 4 |
| Forêt de Redbridge (2) ⚠️ | Redbridge | 4 |
| Tatem Park ⚠️ | Enfield | 4 |
| Priory Park ⚠️ | Haringey | 4 |
| Larch Wood ⚠️ | Havering | 4 |
| Bois de Havering (24) ⚠️ | Havering | 4 |
| Bower Wood ⚠️ | Havering | 4 |
| Bois de Havering (27) ⚠️ | Havering | 4 |
| Bois de Havering (29) ⚠️ | Havering | 4 |
| Lamorbey Park ⚠️ | Bexley | 4 |
| Woodcroft Park ⚠️ | Barnet | 4 |
| Whitefoot Lane Playing Fields ⚠️ | Lewisham | 4 |
| Ponders End Park ⚠️ | Enfield | 4 |
| Deptford Park ⚠️ | Lewisham | 4 |
| Hylands Park ⚠️ | Havering | 4 |
| Parc de Havering ⚠️ | Havering | 4 |
| Elm Wood ⚠️ | Ealing | 4 |
| Thornbury Park ⚠️ | Hounslow | 4 |
| Larkhall Park ⚠️ | Lambeth | 4 |
| Beaversfield Park ⚠️ | Hounslow | 4 |
| Bois de Bromley ⚠️ | Bromley | 4 |
| Griff's Wood ⚠️ | Bromley | 4 |
| Pimlico Wood ⚠️ | Bromley | 4 |
| Bois de Bromley (25) ⚠️ | Bromley | 4 |
| Thompson Wood ⚠️ | Bromley | 4 |
| Hill Wood ⚠️ | Ealing | 4 |
| Bois de Bexley (12) ⚠️ | Bexley | 4 |
| Bois de Bexley (13) ⚠️ | Bexley | 4 |
| Cayton Green Park ⚠️ | Ealing | 4 |
| Hangingspring Wood ⚠️ | Bromley | 4 |
| Well Street Common ⚠️ | Hackney | 4 |
| Kneller Gardens ⚠️ | Richmond upon Thames | 4 |
| Bois de Bromley (26) ⚠️ | Bromley | 4 |
| Bois de Bromley (27) ⚠️ | Bromley | 4 |
| Islip Manor Park ⚠️ | Ealing | 4 |
| Centenary Park ⚠️ | Harrow | 4 |
| Clothworkers Wood ⚠️ | Greenwich | 4 |
| Markfield Park ⚠️ | Haringey | 4 |
| Pinner Village Gardens ⚠️ | Harrow | 4 |
| Tottenhall Recreation Ground ⚠️ | Enfield | 4 |
| Bois de Croydon (6) ⚠️ | Croydon | 4 |
| Long Lane Wood ⚠️ | Croydon | 4 |
| Betts Park ⚠️ | Bromley | 4 |
| Roundshaw Park ⚠️ | Sutton | 4 |
| Hanworth Park House ⚠️ | Hounslow | 4 |
| Earl of Jersey's Field ⚠️ | Ealing | 4 |
| Cottons Park ⚠️ | Havering | 4 |
| Glebelands Playing Fields Sport Zone ⚠️ | Hounslow | 4 |
| Bois de Redbridge (7) ⚠️ | Redbridge | 4 |
| Forêt de Waltham Forest ⚠️ | Waltham Forest | 4 |
| Wandle Park (2) ⚠️ | Croydon | 4 |
| Bois de Sutton (2) ⚠️ | Sutton | 4 |
| Little Wormwood Scrubs ⚠️ | Hammersmith and Fulham | 4 |
| Bois de Sutton (8) ⚠️ | Sutton | 4 |
| Bois de Hounslow (5) ⚠️ | Hounslow | 4 |
| Green Lane Recreation Ground ⚠️ | Kingston upon Thames | 4 |
| Baron Fields ⚠️ | Merton | 4 |
| Mayflower Park ⚠️ | Sutton | 4 |
| Gooseley Playing Field ⚠️ | Newham | 4 |
| Forêt de Hillingdon (4) ⚠️ | Hillingdon | 4 |
| Lord Halsbury Memorial Playing Field ⚠️ | Ealing | 4 |
| Heavers Meadow ⚠️ | Croydon | 4 |
| Parc de Hillingdon (10) ⚠️ | Hillingdon | 4 |
| Ten Acres ⚠️ | Hillingdon | 4 |
| The Gorse ⚠️ | Hillingdon | 4 |
| Forêt de Hillingdon (6) ⚠️ | Hillingdon | 4 |
| Parc de Hillingdon (11) ⚠️ | Hillingdon | 4 |
| Parc de Enfield (15) ⚠️ | Enfield | 4 |
| Grassmeade Recreation Ground ⚠️ | Bromley | 4 |
| Wanstead Flats (3) ⚠️ | Waltham Forest | 4 |
| Bois de Hillingdon (30) ⚠️ | Hillingdon | 4 |
| Cator Park ⚠️ | Bromley | 4 |
| Manor House Gardens ⚠️ | Lewisham | 4 |
| Prince Charles' Spinney ⚠️ | Richmond upon Thames | 4 |
| Jubilee Plantation ⚠️ | Richmond upon Thames | 4 |
| Ham Cross Plantation ⚠️ | Richmond upon Thames | 4 |
| Mostyn Gardens ⚠️ | Merton | 4 |
| Silk Stream Park ⚠️ | Barnet | 4 |
| Biggin Woods ⚠️ | Croydon | 4 |
| Church House Gardens ⚠️ | Bromley | 4 |
| Queenscroft Recreation Ground ⚠️ | Greenwich | 4 |
| Friern Park ⚠️ | Barnet | 4 |
| Bois de Hillingdon (43) ⚠️ | Hillingdon | 4 |
| Petersham Common Woods ⚠️ | Richmond upon Thames | 4 |
| Bois de Bexley (25) ⚠️ | Bexley | 4 |
| Bois de Hillingdon (45) ⚠️ | Hillingdon | 4 |
| Bois de Bromley (64) ⚠️ | Bromley | 4 |
| Bois de Enfield (46) ⚠️ | Enfield | 4 |
| Bois de Barnet (5) ⚠️ | Barnet | 4 |
| Bois de Richmond upon Thames (12) ⚠️ | Richmond upon Thames | 4 |
| Grange Park ⚠️ | Croydon | 4 |
| Bois de Southwark (29) ⚠️ | Southwark | 4 |
| Bois de Brent (11) ⚠️ | Brent | 4 |
| Warrender Park ⚠️ | Hillingdon | 4 |
| Hoe Lane Space ⚠️ | Enfield | 4 |
| Whitings Hill Wood ⚠️ | Barnet | 4 |
| Arkley Rise Estate Open Space ⚠️ | Barnet | 4 |
| Arkley Lane Open Space ⚠️ | Barnet | 4 |
| Wandle Meadow Nature Park ⚠️ | Merton | 4 |
| Russell Park (2) ⚠️ | Bexley | 4 |
| King George V Park ⚠️ | Newham | 4 |
| Bois de Westminster (11) ⚠️ | Westminster | 4 |
| Parc de Richmond upon Thames (3) ⚠️ | Richmond upon Thames | 4 |
| Biggin Hill Recreation Ground ⚠️ | Bromley | 4 |
| Forêt de Barnet (73) ⚠️ | Barnet | 4 |
| Three Kings Piece ⚠️ | Merton | 4 |
| Royal Victoria Gardens ⚠️ | Newham | 4 |
| Langdon Park (2) ⚠️ | Richmond upon Thames | 4 |
| Thornton Heath Recreation Ground ⚠️ | Croydon | 4 |
| Aveling Fields ⚠️ | Waltham Forest | 4 |
| Crouch End Open Space ⚠️ | Haringey | 4 |
| Bois de Greenwich (9) ⚠️ | Greenwich | 4 |
| Brockley Nature Reserve ⚠️ | Lewisham | 4 |
| The Gravel Pits ⚠️ | Hillingdon | 4 |
| Bois de Hillingdon (79) ⚠️ | Hillingdon | 4 |
| Forêt de Barnet (203) ⚠️ | Barnet | 4 |
| Bois de Redbridge (37) ⚠️ | Redbridge | 4 |
| Bois de Barking and Dagenham (9) ⚠️ | Barking and Dagenham | 4 |
| Leaves Green ⚠️ | Bromley | 4 |
| Wyatts Farm Open Space ⚠️ | Barnet | 4 |
| Forêt de Barnet (368) ⚠️ | Barnet | 4 |
| Sheen Wood ⚠️ | Richmond upon Thames | 4 |
| High Beeches ⚠️ | Bromley | 4 |
| Forêt de Bromley (22) ⚠️ | Bromley | 4 |
| Bois de Kingston upon Thames (32) ⚠️ | Kingston upon Thames | 4 |
| Bois de Croydon (179) ⚠️ | Croydon | 4 |
| Gallions Reach Park ⚠️ | Greenwich | 4 |
| Morley Park ⚠️ | Merton | 4 |
| Bois de Havering (91) ⚠️ | Havering | 4 |
| Bois de Croydon (192) ⚠️ | Croydon | 4 |
| Bois de Bromley (223) ⚠️ | Bromley | 4 |
| Bois de Haringey (39) ⚠️ | Haringey | 4 |
| Bois de Richmond upon Thames (63) ⚠️ | Richmond upon Thames | 4 |
| Forêt de Havering (14) ⚠️ | Havering | 4 |
| Parc de Greenwich (11) ⚠️ | Greenwich | 4 |
| Bois de Havering (115) ⚠️ | Havering | 4 |
| Bois de Havering (136) ⚠️ | Havering | 4 |
| Bois de Havering (149) ⚠️ | Havering | 4 |
| Horn Park ⚠️ | Greenwich | 4 |
| Bois de Havering (160) ⚠️ | Havering | 4 |
| Montesole Playing Fields ⚠️ | Harrow | 4 |
| Church Lane Recreation Ground ⚠️ | Brent | 4 |
| Shenstone Park ⚠️ | Bexley | 4 |
| Richmal Crompton Fields ⚠️ | Bromley | 4 |
| Forêt de Havering (39) ⚠️ | Havering | 4 |
| Bois de Bexley (63) ⚠️ | Bexley | 4 |
| Ansley Berry Shaw ⚠️ | Croydon | 4 |
| Woodland Way ⚠️ | Bexley | 4 |
| The Grove (2) ⚠️ | Sutton | 4 |
| Lattice Coppice ⚠️ | Bromley | 4 |
| Bois de Bromley (385) ⚠️ | Bromley | 4 |
| Bois de Bromley (478) ⚠️ | Bromley | 4 |
| Lordfield Shaw ⚠️ | Bromley | 4 |
| Bois de Merton (119) ⚠️ | Merton | 4 |
| Feltham Park ⚠️ | Hounslow | 4 |
| St. Paul's Cray Recreation Ground ⚠️ | Bromley | 4 |
| Bois de Bexley (108) ⚠️ | Bexley | 4 |
| Udney Park Playing Fields ⚠️ | Richmond upon Thames | 4 |
| Parc de Harrow (17) ⚠️ | Hillingdon | 4 |
| Bois de Redbridge (114) ⚠️ | Redbridge | 4 |
| Bois de Harrow (61) ⚠️ | Harrow | 4 |
| Bois de Hillingdon (161) ⚠️ | Hillingdon | 4 |
| Bois de Bexley (143) ⚠️ | Bexley | 4 |
| Bois de Bexley (146) ⚠️ | Bexley | 4 |
| Bois de Richmond upon Thames (447) ⚠️ | Richmond upon Thames | 4 |
| Bois de Richmond upon Thames (689) ⚠️ | Richmond upon Thames | 4 |
| Parc de Hillingdon (41) ⚠️ | Hillingdon | 4 |
| Bois de Hillingdon (481) ⚠️ | Hillingdon | 4 |
| Rockpit Wood ⚠️ | Bromley | 4 |
| Bois de Bexley (238) ⚠️ | Bexley | 4 |
| Bois de Hounslow (269) ⚠️ | Hounslow | 4 |
| Bois de Barking and Dagenham (57) ⚠️ | Barking and Dagenham | 4 |
| Bois de Bromley (767) ⚠️ | Bromley | 4 |
| Haydon Hall Park ⚠️ | Hillingdon | 4 |
| Sparrow Common ⚠️ | Bromley | 4 |
| Snotsdale Wood ⚠️ | Bromley | 4 |
| Ladies Wood ⚠️ | Bromley | 4 |
| Bois de Havering (661) ⚠️ | Havering | 4 |
| Bois de Sutton (134) ⚠️ | Sutton | 4 |
| Ash Plantation ⚠️ | Lewisham | 4 |
| Denham Lock Wood ⚠️ | Hillingdon | 4 |
| Bois de Croydon (411) ⚠️ | Croydon | 4 |
| Figgs Wood ⚠️ | Croydon | 4 |
| Bois de Harrow (96) ⚠️ | Harrow | 4 |
| Forêt de Westminster (14) ⚠️ | Westminster | 4 |
| Bois de Westminster (117) ⚠️ | Westminster | 4 |
| Leg O'Mutton Nature Reserve ⚠️ | Richmond upon Thames | 4 |
| Bois de Newham (239) ⚠️ | Newham | 4 |
| Bois de Tower Hamlets (132) ⚠️ | Tower Hamlets | 4 |
| Bois de Richmond upon Thames (999) ⚠️ | Richmond upon Thames | 4 |
| Bois de Hounslow (314) ⚠️ | Hounslow | 4 |
| Kew Green ⚠️ | Richmond upon Thames | 4 |
| The "Western Wilderness" ⚠️ | Hounslow | 4 |
| Bois de Bromley (907) ⚠️ | Bromley | 4 |
| Cowley Recreation Ground ⚠️ | Hillingdon | 4 |
| Max Roach Park ⚠️ | Lambeth | 4 |
| Cator Park (2) ⚠️ | Greenwich | 4 |
| Bois de Greenwich (457) ⚠️ | Greenwich | 4 |
| Bois de Greenwich (458) ⚠️ | Greenwich | 4 |
| Oldchurch Park ⚠️ | Havering | 4 |
| The Scope ⚠️ | Wandsworth | 4 |
| Forêt de Camden (9) ⚠️ | Camden | 4 |
| Beaulieu Heights ⚠️ | Croydon | 4 |
| Parc de Enfield (2) ⚠️ | Enfield | 3 |
| Isleworth Ait ⚠️ | Hounslow | 3 |
| Glebelands Playing Fields Park ⚠️ | Hounslow | 3 |
| Carlisle Park ⚠️ | Richmond upon Thames | 3 |
| Hampton Court Green ⚠️ | Richmond upon Thames | 3 |
| Parc de Enfield (5) ⚠️ | Enfield | 3 |
| Church Fields ⚠️ | Harrow | 3 |
| Bois de Enfield (4) ⚠️ | Enfield | 3 |
| Bois de Enfield (10) ⚠️ | Enfield | 3 |
| Plumridge Wood ⚠️ | Enfield | 3 |
| Bois de Enfield (11) ⚠️ | Enfield | 3 |
| Monken Hadley Common ⚠️ | Barnet | 3 |
| Cheyne Walk ⚠️ | Enfield | 3 |
| Mandeville Parkway ⚠️ | Ealing | 3 |
| Bois de Havering (3) ⚠️ | Havering | 3 |
| Bois de Havering (17) ⚠️ | Havering | 3 |
| Bois de Havering (20) ⚠️ | Havering | 3 |
| Bois de Havering (22) ⚠️ | Havering | 3 |
| Nursery Wood ⚠️ | Havering | 3 |
| Bois de Havering (26) ⚠️ | Havering | 3 |
| Fairy Hill Park ⚠️ | Greenwich | 3 |
| King George V Playing Fields ⚠️ | Barnet | 3 |
| Myatt's Fields Park ⚠️ | Lambeth | 3 |
| Maybank Open Space ⚠️ | Brent | 3 |
| Parc de Hillingdon ⚠️ | Hillingdon | 3 |
| Uxbridge Common ⚠️ | Hillingdon | 3 |
| Parc de Lewisham (2) ⚠️ | Lewisham | 3 |
| Falcon Park ⚠️ | Wandsworth | 3 |
| Spring Park Wood ⚠️ | Croydon | 3 |
| Latchmere Rec ⚠️ | Kingston upon Thames | 3 |
| Grove Wood ⚠️ | Harrow | 3 |
| Mayow Park ⚠️ | Lewisham | 3 |
| Bois de Bexley (6) ⚠️ | Bexley | 3 |
| Bois de Bexley (8) ⚠️ | Bexley | 3 |
| Bittern's Field ⚠️ | Ealing | 3 |
| High Broom Wood ⚠️ | Bromley | 3 |
| Lord's Wood ⚠️ | Bromley | 3 |
| Foxburrow Wood (2) ⚠️ | Bromley | 3 |
| Broomcocks Wood ⚠️ | Bromley | 3 |
| Bois de Bromley (13) ⚠️ | Bromley | 3 |
| Little Molloms Wood ⚠️ | Bromley | 3 |
| Bois de Bromley (22) ⚠️ | Bromley | 3 |
| Churchfield Wood ⚠️ | Bexley | 3 |
| Cottenham Park ⚠️ | Merton | 3 |
| Bois de Merton ⚠️ | Merton | 3 |
| Burton Court ⚠️ | Kensington and Chelsea | 3 |
| Crane Park ⚠️ | Richmond upon Thames | 3 |
| Mazzard's Wood ⚠️ | Bromley | 3 |
| Covet Wood ⚠️ | Bromley | 3 |
| Forêt de Havering ⚠️ | Havering | 3 |
| Byron Recreation Ground ⚠️ | Harrow | 3 |
| Pinkwell Park ⚠️ | Hillingdon | 3 |
| Geraldine Mary Harmsworth Park ⚠️ | Southwark | 3 |
| Parc de Hillingdon (2) ⚠️ | Hillingdon | 3 |
| Mill Hill Park ⚠️ | Barnet | 3 |
| Selsdon Recreation Ground ⚠️ | Croydon | 3 |
| Barnet Gate Wood (2) ⚠️ | Barnet | 3 |
| Stanmore Marsh North ⚠️ | Harrow | 3 |
| Moormead Park ⚠️ | Richmond upon Thames | 3 |
| Bois de Croydon (4) ⚠️ | Croydon | 3 |
| Wandle Park ⚠️ | Merton | 3 |
| Cundy Park ⚠️ | Newham | 3 |
| Whitehorse Meadow ⚠️ | Croydon | 3 |
| South Norwood Recreation Ground ⚠️ | Croydon | 3 |
| Cheney Row Park ⚠️ | Waltham Forest | 3 |
| Caledonian Park ⚠️ | Islington | 3 |
| Greatfields Park ⚠️ | Barking and Dagenham | 3 |
| Forêt de Barnet (6) ⚠️ | Barnet | 3 |
| Coulsdon Memorial Ground ⚠️ | Croydon | 3 |
| Bois de Barnet ⚠️ | Barnet | 3 |
| Bois de Croydon (9) ⚠️ | Croydon | 3 |
| Bois de Hillingdon (12) ⚠️ | Hillingdon | 3 |
| Pinner Memorial Park ⚠️ | Harrow | 3 |
| Parc de Hounslow (9) ⚠️ | Hounslow | 3 |
| Long Wood ⚠️ | Hounslow | 3 |
| Southfield Recreation Ground ⚠️ | Ealing | 3 |
| Alexandra Millennium Green ⚠️ | Kingston upon Thames | 3 |
| Lawns Park ⚠️ | Havering | 3 |
| Forêt de Barnet (7) ⚠️ | Barnet | 3 |
| Hainault Lodge Nature Reserve ⚠️ | Redbridge | 3 |
| Butcher's Grove ⚠️ | Kingston upon Thames | 3 |
| Ridgeway Park ⚠️ | Waltham Forest | 3 |
| Bois de Croydon (10) ⚠️ | Croydon | 3 |
| Stoneyfields Park ⚠️ | Barnet | 3 |
| Bois de Hillingdon (15) ⚠️ | Hillingdon | 3 |
| Bois de Merton (4) ⚠️ | Merton | 3 |
| Brook Common ⚠️ | Hillingdon | 3 |
| Parc de Barnet (2) ⚠️ | Barnet | 3 |
| Bartlett Park ⚠️ | Tower Hamlets | 3 |
| Wellfield Plantation ⚠️ | Sutton | 3 |
| Holmesdale Tunnel Open Space ⚠️ | Enfield | 3 |
| Shaftesbury Park ⚠️ | Bromley | 3 |
| Coppermill Fields ⚠️ | Waltham Forest | 3 |
| Victoria Park ⚠️ | Barnet | 3 |
| Stratford Park ⚠️ | Newham | 3 |
| The Lawns ⚠️ | Croydon | 3 |
| Fishponds Park ⚠️ | Kingston upon Thames | 3 |
| Horsenden Farm Wood ⚠️ | Ealing | 3 |
| Barnes Green ⚠️ | Richmond upon Thames | 3 |
| Bois de Wandsworth (6) ⚠️ | Wandsworth | 3 |
| Bedfont Lakes Country Park ⚠️ | Hounslow | 3 |
| Yeading Brook Meadows ⚠️ | Ealing | 3 |
| Canbury Gardens ⚠️ | Kingston upon Thames | 3 |
| Dundonald Recreation Ground ⚠️ | Merton | 3 |
| Churchfields Recreation Ground ⚠️ | Bromley | 3 |
| Heathbrook Park ⚠️ | Wandsworth | 3 |
| Priory Park (2) ⚠️ | Newham | 3 |
| Crane Park (3) ⚠️ | Richmond upon Thames | 3 |
| Bois de Harrow (5) ⚠️ | Harrow | 3 |
| Shaftesbury Playing Fields ⚠️ | Harrow | 3 |
| Bois de Harrow (7) ⚠️ | Harrow | 3 |
| Waring Park ⚠️ | Bexley | 3 |
| Little Wood (2) ⚠️ | Bromley | 3 |
| Whyte's Woodland ⚠️ | Bromley | 3 |
| Pimp Hall Park ⚠️ | Waltham Forest | 3 |
| Bois de Richmond upon Thames (5) ⚠️ | Richmond upon Thames | 3 |
| Swakeleys Park ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (37) ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (40) ⚠️ | Hillingdon | 3 |
| Bois de Harrow (9) ⚠️ | Harrow | 3 |
| Cleveland Park ⚠️ | Ealing | 3 |
| Bois de Brent ⚠️ | Brent | 3 |
| Bois de Brent (3) ⚠️ | Brent | 3 |
| Bois de Brent (4) ⚠️ | Brent | 3 |
| Highgrove Woods ⚠️ | Hillingdon | 3 |
| Westow Park ⚠️ | Croydon | 3 |
| Well Hall Pleasaunce ⚠️ | Greenwich | 3 |
| Bois de Enfield (52) ⚠️ | Enfield | 3 |
| New Beckton Park ⚠️ | Newham | 3 |
| Bois de Richmond upon Thames (30) ⚠️ | Richmond upon Thames | 3 |
| Plumstead Gardens ⚠️ | Greenwich | 3 |
| Priory Gardens ⚠️ | Bromley | 3 |
| Hemmings Wood ⚠️ | Barnet | 3 |
| Two Storm Wood ⚠️ | Richmond upon Thames | 3 |
| Parc de Sutton (10) ⚠️ | Sutton | 3 |
| Shoreditch Park ⚠️ | Hackney | 3 |
| Parc de Barking and Dagenham (5) ⚠️ | Barking and Dagenham | 3 |
| Parc de Greenwich (5) ⚠️ | Greenwich | 3 |
| Bois de Haringey (15) ⚠️ | Haringey | 3 |
| Sheen Cross Wood ⚠️ | Richmond upon Thames | 3 |
| White Lodge Plantations ⚠️ | Richmond upon Thames | 3 |
| Parc de Sutton (45) ⚠️ | Sutton | 3 |
| Elthorne Park (2) ⚠️ | Ealing | 3 |
| Stepney Green Park ⚠️ | Tower Hamlets | 3 |
| Forêt de Havering (8) ⚠️ | Havering | 3 |
| Ravensbury Park ⚠️ | Merton | 3 |
| Green Lane Sports Ground ⚠️ | Croydon | 3 |
| Bois de Merton (39) ⚠️ | Merton | 3 |
| Friern Bridge Open Space ⚠️ | Barnet | 3 |
| Forêt de Barnet (199) ⚠️ | Barnet | 3 |
| Bois de Croydon (68) ⚠️ | Croydon | 3 |
| Bois de Croydon (72) ⚠️ | Croydon | 3 |
| Bois de Sutton (29) ⚠️ | Sutton | 3 |
| Bois de Richmond upon Thames (47) ⚠️ | Richmond upon Thames | 3 |
| Bois de Richmond upon Thames (49) ⚠️ | Wandsworth | 3 |
| Bois de Merton (48) ⚠️ | Merton | 3 |
| Bois de Sutton (30) ⚠️ | Sutton | 3 |
| Bois de Bromley (82) ⚠️ | Bromley | 3 |
| South Hill Wood ⚠️ | Bromley | 3 |
| Jugs Hill ⚠️ | Bromley | 3 |
| Bois de Bromley (83) ⚠️ | Bromley | 3 |
| Bois de Greenwich (13) ⚠️ | Greenwich | 3 |
| Bois de Harrow (15) ⚠️ | Harrow | 3 |
| Bois de Ealing (5) ⚠️ | Ealing | 3 |
| Forêt de Barnet (202) ⚠️ | Barnet | 3 |
| Bois de Harrow (19) ⚠️ | Harrow | 3 |
| Bois de Havering (61) ⚠️ | Havering | 3 |
| Bois de Havering (62) ⚠️ | Havering | 3 |
| Bois de Bromley (94) ⚠️ | Bromley | 3 |
| Bois de Bromley (107) ⚠️ | Bromley | 3 |
| Colyers Wood ⚠️ | Bromley | 3 |
| Elmfield Wood ⚠️ | Bromley | 3 |
| Bois de Bromley (118) ⚠️ | Bromley | 3 |
| Forêt de Tower Hamlets (3) ⚠️ | Tower Hamlets | 3 |
| Bois de Bromley (153) ⚠️ | Bromley | 3 |
| Highwood Park ⚠️ | Barnet | 3 |
| High Wood ⚠️ | Barnet | 3 |
| Forêt de Barnet (276) ⚠️ | Barnet | 3 |
| Forêt de Barnet (323) ⚠️ | Barnet | 3 |
| Forêt de Barnet (328) ⚠️ | Barnet | 3 |
| Rushgrove Park ⚠️ | Barnet | 3 |
| Bois de Barnet (26) ⚠️ | Barnet | 3 |
| Forêt de Barnet (493) ⚠️ | Barnet | 3 |
| Shirley Church Recreation Ground ⚠️ | Croydon | 3 |
| King George's Field (3) ⚠️ | Richmond upon Thames | 3 |
| Parc de Kingston upon Thames (6) ⚠️ | Kingston upon Thames | 3 |
| Farthing Downs Tree Belt ⚠️ | Croydon | 3 |
| Homefield Spring ⚠️ | Bromley | 3 |
| Bois de Croydon (130) ⚠️ | Croydon | 3 |
| Bois de Croydon (163) ⚠️ | Croydon | 3 |
| Forêt de Havering (13) ⚠️ | Havering | 3 |
| Parc de Ealing (5) ⚠️ | Ealing | 3 |
| Bois de Ealing (44) ⚠️ | Ealing | 3 |
| Cuckoo Park ⚠️ | Ealing | 3 |
| Priors Field ⚠️ | Ealing | 3 |
| Parc de Brent (10) ⚠️ | Brent | 3 |
| Brentham Meadows ⚠️ | Ealing | 3 |
| Parc de Bexley (4) ⚠️ | Bexley | 3 |
| Rydon's Wood ⚠️ | Croydon | 3 |
| Bois de Croydon (178) ⚠️ | Croydon | 3 |
| Bois de Havering (74) ⚠️ | Havering | 3 |
| Bois de Croydon (183) ⚠️ | Croydon | 3 |
| Dukes Green ⚠️ | Hounslow | 3 |
| Bois de Havering (92) ⚠️ | Havering | 3 |
| Bois de Havering (97) ⚠️ | Havering | 3 |
| Bois de Harrow (32) ⚠️ | Harrow | 3 |
| Corrigan Recreation Ground ⚠️ | Sutton | 3 |
| Parc de Merton (22) ⚠️ | Merton | 3 |
| Forêt de Harrow (11) ⚠️ | Harrow | 3 |
| Bois de Havering (102) ⚠️ | Havering | 3 |
| Bois de Enfield (104) ⚠️ | Enfield | 3 |
| Forêt de Havering (16) ⚠️ | Havering | 3 |
| Forêt de Havering (17) ⚠️ | Havering | 3 |
| Forêt de Havering (19) ⚠️ | Havering | 3 |
| Forêt de Havering (20) ⚠️ | Havering | 3 |
| Blake Park Recreation Ground ⚠️ | Bromley | 3 |
| Parkfields Recreation Ground ⚠️ | Croydon | 3 |
| Bois de Havering (114) ⚠️ | Havering | 3 |
| Bois de Wandsworth (30) ⚠️ | Wandsworth | 3 |
| Forêt de Waltham Forest (7) ⚠️ | Waltham Forest | 3 |
| Bois de Ealing (105) ⚠️ | Ealing | 3 |
| Willow Tree Open Space ⚠️ | Hillingdon | 3 |
| Whittington Park ⚠️ | Islington | 3 |
| Bois de Havering (137) ⚠️ | Havering | 3 |
| Parc de Greenwich (15) ⚠️ | Greenwich | 3 |
| Parc de Havering (14) ⚠️ | Havering | 3 |
| Bois de Havering (148) ⚠️ | Havering | 3 |
| Bois de Enfield (119) ⚠️ | Enfield | 3 |
| Bois de Waltham Forest (51) ⚠️ | Waltham Forest | 3 |
| Bois de Kingston upon Thames (69) ⚠️ | Kingston upon Thames | 3 |
| Bois de Kingston upon Thames (75) ⚠️ | Kingston upon Thames | 3 |
| Walthamstow Marsh ⚠️ | Waltham Forest | 3 |
| Bois de Havering (158) ⚠️ | Havering | 3 |
| Airfield Wood ⚠️ | Havering | 3 |
| Great Oaks (2) ⚠️ | Kingston upon Thames | 3 |
| Foots Cray Recreation Ground ⚠️ | Bexley | 3 |
| Bois de Waltham Forest (103) ⚠️ | Waltham Forest | 3 |
| Coney Green ⚠️ | Hillingdon | 3 |
| Bois de Bexley (47) ⚠️ | Bexley | 3 |
| Bois de Hounslow (51) ⚠️ | Hounslow | 3 |
| Bois de Hounslow (53) ⚠️ | Hounslow | 3 |
| Bois de Bromley (274) ⚠️ | Bromley | 3 |
| Bois de Bromley (276) ⚠️ | Bromley | 3 |
| Bois de Bexley (85) ⚠️ | Bexley | 3 |
| Bois de Richmond upon Thames (131) ⚠️ | Richmond upon Thames | 3 |
| Parc de Bexley (13) ⚠️ | Bexley | 3 |
| Parc de Havering (18) ⚠️ | Havering | 3 |
| Parc de Bexley (15) ⚠️ | Bexley | 3 |
| Bois de Bromley (304) ⚠️ | Bromley | 3 |
| Kingswood Shaw ⚠️ | Croydon | 3 |
| Castlehill Ruffs ⚠️ | Croydon | 3 |
| Christchurch Green ⚠️ | Redbridge | 3 |
| Silver Jubilee Park ⚠️ | Brent | 3 |
| Bois de Merton (115) ⚠️ | Merton | 3 |
| Bois de Merton (117) ⚠️ | Merton | 3 |
| Bois de Richmond upon Thames (166) ⚠️ | Richmond upon Thames | 3 |
| Farnborough Common ⚠️ | Bromley | 3 |
| Bois de Hounslow (66) ⚠️ | Hounslow | 3 |
| Blenheim Park ⚠️ | Hounslow | 3 |
| Bois de Sutton (88) ⚠️ | Sutton | 3 |
| Forêt de Waltham Forest (11) ⚠️ | Waltham Forest | 3 |
| Forêt de Hillingdon (22) ⚠️ | Hillingdon | 3 |
| Bois de Hackney (36) ⚠️ | Hackney | 3 |
| Bois de Newham (40) ⚠️ | Newham | 3 |
| Bois de Wandsworth (121) ⚠️ | Wandsworth | 3 |
| Bois de Wandsworth (123) ⚠️ | Wandsworth | 3 |
| Abbey Wood Public Open Space ⚠️ | Havering | 3 |
| Long Meadow (3) ⚠️ | Hillingdon | 3 |
| Bois de Croydon (288) ⚠️ | Croydon | 3 |
| Riverside Gardens (3) ⚠️ | Bromley | 3 |
| White Hart Lane Recreation Ground ⚠️ | Haringey | 3 |
| Ham Creek Wood (2) ⚠️ | Newham | 3 |
| Mount Tyndal ⚠️ | Camden | 3 |
| Rohais Wood and The Pightle ⚠️ | Ealing | 3 |
| Hog's Back Open Space ⚠️ | Hillingdon | 3 |
| Montesole Playing Fields (Dingles Wood) ⚠️ | Harrow | 3 |
| Bois de Harrow (62) ⚠️ | Harrow | 3 |
| Hurstleigh Gardens Open Space ⚠️ | Redbridge | 3 |
| Forêt de Barnet (839) ⚠️ | Barnet | 3 |
| Bois de Havering (398) ⚠️ | Havering | 3 |
| Bois de Hillingdon (268) ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (343) ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (405) ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (432) ⚠️ | Hillingdon | 3 |
| Hollyoak Wood Park ⚠️ | Bexley | 3 |
| Bois de Hillingdon (519) ⚠️ | Hillingdon | 3 |
| Parc de Bexley (20) ⚠️ | Bexley | 3 |
| Foxburrow Wood (3) ⚠️ | Bromley | 3 |
| Old Alders ⚠️ | Bromley | 3 |
| Ashen Grove ⚠️ | Bromley | 3 |
| Bushy Clump ⚠️ | Bromley | 3 |
| Harmony Wood ⚠️ | Greenwich | 3 |
| West Wickham Common ⚠️ | Bromley | 3 |
| Bullers Wood (2) ⚠️ | Bromley | 3 |
| Great Thrift ⚠️ | Bromley | 3 |
| Bois de Hillingdon (548) ⚠️ | Hillingdon | 3 |
| Bois de Hillingdon (550) ⚠️ | Hillingdon | 3 |
| Bois de Havering (474) ⚠️ | Havering | 3 |
| Bois de Croydon (353) ⚠️ | Croydon | 3 |
| Forêt de Havering (80) ⚠️ | Havering | 3 |
| Bois de Enfield (223) ⚠️ | Enfield | 3 |
| Bois de Ealing (177) ⚠️ | Ealing | 3 |
| Bois de Haringey (128) ⚠️ | Haringey | 3 |
| Ridgeway Views Woodland Gardens ⚠️ | Barnet | 3 |
| Bois de Havering (517) ⚠️ | Havering | 3 |
| Bois de Lambeth (79) ⚠️ | Lambeth | 3 |
| Fir Wood ⚠️ | Havering | 3 |
| Bois de Havering (570) ⚠️ | Havering | 3 |
| Bois de Havering (571) ⚠️ | Havering | 3 |
| Bois de Harrow (87) ⚠️ | Harrow | 3 |
| Gumping Common ⚠️ | Bromley | 3 |
| Church End Plantation ⚠️ | Bromley | 3 |
| Sow Wood ⚠️ | Bromley | 3 |
| Bois de Hounslow (305) ⚠️ | Hounslow | 3 |
| Bois de Hounslow (306) ⚠️ | Hounslow | 3 |
| Bois de Enfield (387) ⚠️ | Enfield | 3 |
| Bois de Greenwich (367) ⚠️ | Greenwich | 3 |
| Bois de Camden (54) ⚠️ | Camden | 3 |
| Forêt de Barnet (879) ⚠️ | Barnet | 3 |
| Bois de Westminster (118) ⚠️ | Westminster | 3 |
| Bois de Barking and Dagenham (107) ⚠️ | Barking and Dagenham | 3 |
| Bois de Ealing (188) ⚠️ | Ealing | 3 |
| Stoke Newington Common ⚠️ | Hackney | 3 |
| Bois de Merton (240) ⚠️ | Merton | 3 |
| Joeland's Wood ⚠️ | Bromley | 3 |
| Lower Marvels Wood ⚠️ | Bromley | 3 |
| Bois de Hounslow (317) ⚠️ | Hounslow | 3 |
| King's Stairs Gardens ⚠️ | Southwark | 3 |
| Bois de Barnet (228) ⚠️ | Barnet | 3 |
| Pond Wood (2) ⚠️ | Bromley | 3 |
| Bois de Hounslow (318) ⚠️ | Hounslow | 3 |
| Eaglesfield Park ⚠️ | Greenwich | 3 |
| Vauxhall Park ⚠️ | Lambeth | 3 |
| Bois de Westminster (120) ⚠️ | Westminster | 3 |
| Bois de Barnet (232) ⚠️ | Barnet | 3 |
| Grove Park Nature Reserve ⚠️ | Lewisham | 3 |
| Forêt de Havering (84) ⚠️ | Havering | 3 |
| Forêt de Havering (85) ⚠️ | Havering | 3 |
| Heston Park ⚠️ | Hounslow | 3 |
| Bois de Westminster (121) ⚠️ | Westminster | 3 |
| Reservoir Wood ⚠️ | Redbridge | 3 |
| Bois de Merton (243) ⚠️ | Merton | 3 |
| Eel Brook Common ⚠️ | Hammersmith and Fulham | 3 |
| Totteridge Common ⚠️ | Barnet | 3 |
| Lewisham Park ⚠️ | Lewisham | 2 |
| Russell Square ⚠️ | Camden | 2 |
| Hatherop Park ⚠️ | Richmond upon Thames | 2 |
| Bois de Wandsworth (2) ⚠️ | Wandsworth | 2 |
| Bois de Enfield (8) ⚠️ | Enfield | 2 |
| Duncan's Wood ⚠️ | Enfield | 2 |
| Ash Wood ⚠️ | Enfield | 2 |
| Bois de Enfield (12) ⚠️ | Enfield | 2 |
| Parc de Enfield (6) ⚠️ | Enfield | 2 |
| Bois de Enfield (16) ⚠️ | Enfield | 2 |
| Parc de Barnet ⚠️ | Barnet | 2 |
| Stationers Park ⚠️ | Haringey | 2 |
| Hammersmith Park ⚠️ | Hammersmith and Fulham | 2 |
| St. John's Gardens ⚠️ | Hounslow | 2 |
| Victoria Embankment Gardens ⚠️ | Westminster | 2 |
| Vauxhall Pleasure Gardens ⚠️ | Lambeth | 2 |
| Victoria Tower Gardens ⚠️ | Westminster | 2 |
| Archbishop's Park ⚠️ | Lambeth | 2 |
| Bois de Havering (4) ⚠️ | Havering | 2 |
| Bois de Havering (11) ⚠️ | Havering | 2 |
| Bois de Havering (13) ⚠️ | Havering | 2 |
| Bois de Havering (16) ⚠️ | Havering | 2 |
| Little Hatter's Wood ⚠️ | Havering | 2 |
| Bois de Havering (25) ⚠️ | Havering | 2 |
| Bois de Havering (28) ⚠️ | Havering | 2 |
| Tench Pond Plantation ⚠️ | Havering | 2 |
| Childs Hill Park ⚠️ | Barnet | 2 |
| Soham Lane Open Space ⚠️ | Enfield | 2 |
| Durnsford Road Recreation Ground ⚠️ | Merton | 2 |
| Parc de Enfield (9) ⚠️ | Enfield | 2 |
| Downham Park ⚠️ | Lewisham | 2 |
| Parc de Bromley ⚠️ | Bromley | 2 |
| Shillington Park ⚠️ | Wandsworth | 2 |
| York Gardens ⚠️ | Wandsworth | 2 |
| Old Courthouse Recreation Ground ⚠️ | Barnet | 2 |
| Codham Hall Wood (2) ⚠️ | Havering | 2 |
| Talacre Gardens ⚠️ | Camden | 2 |
| Dinton Field ⚠️ | Kingston upon Thames | 2 |
| Oval Plantation ⚠️ | Richmond upon Thames | 2 |
| Terrace Field ⚠️ | Richmond upon Thames | 2 |
| Terrace Gardens ⚠️ | Richmond upon Thames | 2 |
| Jersey Gardens ⚠️ | Hounslow | 2 |
| Lodge Farm Park ⚠️ | Havering | 2 |
| Inwood Park ⚠️ | Hounslow | 2 |
| Belvue Park ⚠️ | Ealing | 2 |
| Bois de Bexley (3) ⚠️ | Bexley | 2 |
| Bois de Bexley (4) ⚠️ | Bexley | 2 |
| Warren Wood ⚠️ | Bexley | 2 |
| Brent Meadow ⚠️ | Ealing | 2 |
| Park Lane Recreation Ground ⚠️ | Havering | 2 |
| Cooper's Wood ⚠️ | Bromley | 2 |
| Fisher's Wood ⚠️ | Bromley | 2 |
| Bradmanshill Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (2) ⚠️ | Bromley | 2 |
| Bois de Bromley (4) ⚠️ | Bromley | 2 |
| Kynaston Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (7) ⚠️ | Bromley | 2 |
| Bois de Bromley (8) ⚠️ | Bromley | 2 |
| Bois de Bromley (9) ⚠️ | Bromley | 2 |
| Bois de Bromley (16) ⚠️ | Bromley | 2 |
| Mill Hill ⚠️ | Bromley | 2 |
| Bois de Bromley (20) ⚠️ | Bromley | 2 |
| Newstead Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (23) ⚠️ | Bromley | 2 |
| Sands Spinney ⚠️ | Bexley | 2 |
| The Alders ⚠️ | Bexley | 2 |
| Garden Shaw ⚠️ | Bexley | 2 |
| Parc de Hounslow (3) ⚠️ | Hounslow | 2 |
| Garratt Green ⚠️ | Wandsworth | 2 |
| Wrythe Recreation Ground ⚠️ | Sutton | 2 |
| Seears Park ⚠️ | Sutton | 2 |
| Elthorne Park ⚠️ | Islington | 2 |
| St. Andrew's Park ⚠️ | Havering | 2 |
| Murray Park ⚠️ | Richmond upon Thames | 2 |
| Russell Park ⚠️ | Haringey | 2 |
| Abbey Recreation Ground ⚠️ | Merton | 2 |
| Craneford Way ⚠️ | Richmond upon Thames | 2 |
| Highland's Wood ⚠️ | Bromley | 2 |
| Forêt de Harrow (2) ⚠️ | Harrow | 2 |
| Big Wood (2) ⚠️ | Sutton | 2 |
| Deadman's Grove ⚠️ | Hillingdon | 2 |
| Scarlet Spring ⚠️ | Hillingdon | 2 |
| Chiswick Back Common ⚠️ | Hounslow | 2 |
| Gunnersbury Triangle Local Nature Reserve ⚠️ | Hounslow | 2 |
| Benhill Recreation Ground ⚠️ | Sutton | 2 |
| Lyndhurst Park ⚠️ | Barnet | 2 |
| Bois de Enfield (24) ⚠️ | Enfield | 2 |
| Royston Park ⚠️ | Sutton | 2 |
| Bois de Haringey (3) ⚠️ | Haringey | 2 |
| Bois de Islington ⚠️ | Islington | 2 |
| Bois de Islington (3) ⚠️ | Haringey | 2 |
| Park Hill Recreation Ground ⚠️ | Croydon | 2 |
| Warwick Wood ⚠️ | Havering | 2 |
| Bois de Croydon (2) ⚠️ | Croydon | 2 |
| Bethnal Green Gardens ⚠️ | Tower Hamlets | 2 |
| Mossy Hill Shaw ⚠️ | Croydon | 2 |
| Bois de Greenwich (2) ⚠️ | Greenwich | 2 |
| Bois de Greenwich (4) ⚠️ | Greenwich | 2 |
| Meath Gardens ⚠️ | Tower Hamlets | 2 |
| Parc de Harrow (3) ⚠️ | Harrow | 2 |
| Bois de Hillingdon (10) ⚠️ | Hillingdon | 2 |
| Convent Wood ⚠️ | Croydon | 2 |
| South Croydon Recreation Ground ⚠️ | Croydon | 2 |
| Spa Wood ⚠️ | Croydon | 2 |
| Wilford Road Recreation Ground ⚠️ | Croydon | 2 |
| Crease Park ⚠️ | Bromley | 2 |
| Bois de Croydon (8) ⚠️ | Croydon | 2 |
| Bois de Bromley (31) ⚠️ | Bromley | 2 |
| Forêt de Barnet (5) ⚠️ | Barnet | 2 |
| Wormholt Park ⚠️ | Hammersmith and Fulham | 2 |
| Forêt de Havering (6) ⚠️ | Havering | 2 |
| Wapping Woods ⚠️ | Tower Hamlets | 2 |
| Woodridge Nature Reserve ⚠️ | Barnet | 2 |
| Old Lyonian Association Sports Ground ⚠️ | Harrow | 2 |
| Ducketts Common ⚠️ | Haringey | 2 |
| Pollards Hill ⚠️ | Croydon | 2 |
| Southend Park ⚠️ | Lewisham | 2 |
| Hervey Road Playing Field ⚠️ | Greenwich | 2 |
| Parc de Havering (2) ⚠️ | Havering | 2 |
| Glebelands Open Space ⚠️ | Hounslow | 2 |
| Bois de Sutton ⚠️ | Sutton | 2 |
| Dartmouth Park ⚠️ | Islington | 2 |
| Bois de Havering (49) ⚠️ | Havering | 2 |
| St James Park ⚠️ | Waltham Forest | 2 |
| Chase Lane Park ⚠️ | Waltham Forest | 2 |
| Heathfield Recreation Ground ⚠️ | Richmond upon Thames | 2 |
| Bois de Kingston upon Thames (2) ⚠️ | Kingston upon Thames | 2 |
| Bolton's Lane Open Space ⚠️ | Hillingdon | 2 |
| Parc de Barking and Dagenham (3) ⚠️ | Barking and Dagenham | 2 |
| Higham Hill Recreation Ground ⚠️ | Waltham Forest | 2 |
| Wilderness Island ⚠️ | Sutton | 2 |
| Bois de Hillingdon (13) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (18) ⚠️ | Hillingdon | 2 |
| Bois de Hounslow (3) ⚠️ | Hounslow | 2 |
| Bois de Sutton (3) ⚠️ | Sutton | 2 |
| Limes Green ⚠️ | Sutton | 2 |
| Bois de Ealing ⚠️ | Ealing | 2 |
| Hanger Hill Park ⚠️ | Ealing | 2 |
| Hanger Hill Wood ⚠️ | Ealing | 2 |
| Trinity Way Open Space ⚠️ | Ealing | 2 |
| Grosvenor Park ⚠️ | Hounslow | 2 |
| Forêt de Enfield ⚠️ | Enfield | 2 |
| Parc de Newham (3) ⚠️ | Newham | 2 |
| Bois de Hounslow (4) ⚠️ | Hounslow | 2 |
| King Edward Memorial Park ⚠️ | Tower Hamlets | 2 |
| Tentelow Wood ⚠️ | Ealing | 2 |
| Victoria Park (2) ⚠️ | Barnet | 2 |
| Parc de Sutton (5) ⚠️ | Sutton | 2 |
| Sutton Green ⚠️ | Sutton | 2 |
| Greenshaw Wood ⚠️ | Sutton | 2 |
| Alexandra Recreation Ground ⚠️ | Bromley | 2 |
| Smiths Farm ⚠️ | Ealing | 2 |
| Brampton Park ⚠️ | Newham | 2 |
| Bois de Sutton (16) ⚠️ | Sutton | 2 |
| Parc de Barnet (4) ⚠️ | Barnet | 2 |
| Parc de Barnet (5) ⚠️ | Barnet | 2 |
| Woodford Green ⚠️ | Redbridge | 2 |
| Dulwich Upper Wood ⚠️ | Southwark | 2 |
| Forêt de Hillingdon (3) ⚠️ | Hillingdon | 2 |
| Greenford Lagoons ⚠️ | Ealing | 2 |
| Bois de Ealing (2) ⚠️ | Ealing | 2 |
| Peabody Hill Wood ⚠️ | Lambeth | 2 |
| Elmhurst Gardens ⚠️ | Redbridge | 2 |
| Hillcreste Estate Woodland ⚠️ | Lewisham | 2 |
| Parc de Hillingdon (8) ⚠️ | Hillingdon | 2 |
| Langthorne Park ⚠️ | Waltham Forest | 2 |
| Keir Hardie Park ⚠️ | Newham | 2 |
| Brookmill Park ⚠️ | Lewisham | 2 |
| Fordham Park ⚠️ | Lewisham | 2 |
| Bois de Croydon (13) ⚠️ | Croydon | 2 |
| Daubeney Fields ⚠️ | Hackney | 2 |
| Folkestone Gardens ⚠️ | Lewisham | 2 |
| Springfield Gardens ⚠️ | Ealing | 2 |
| Brenchley Gardens ⚠️ | Southwark | 2 |
| Bois de Hillingdon (24) ⚠️ | Hillingdon | 2 |
| Quainton Street Open Space ⚠️ | Brent | 2 |
| St Mary Magdalene Gardens ⚠️ | Islington | 2 |
| Bittacy Hill Park ⚠️ | Barnet | 2 |
| The Mill Field ⚠️ | Barnet | 2 |
| Moreton Green ⚠️ | Merton | 2 |
| Bois de Hillingdon (28) ⚠️ | Hillingdon | 2 |
| Bois de Redbridge (15) ⚠️ | Redbridge | 2 |
| Deer Park ⚠️ | Richmond upon Thames | 2 |
| Duchess' Wood ⚠️ | Richmond upon Thames | 2 |
| Newlands Wood ⚠️ | Harrow | 2 |
| Bois de Harrow (6) ⚠️ | Harrow | 2 |
| Highgate Woods Fields ⚠️ | Haringey | 2 |
| Lincoln's Inn Fields ⚠️ | Camden | 2 |
| Barking Road Recreation Ground ⚠️ | Newham | 2 |
| Wray Crescent ⚠️ | Islington | 2 |
| Bois de Sutton (22) ⚠️ | Sutton | 2 |
| Bois de Southwark (12) ⚠️ | Southwark | 2 |
| Grahame Park Open Space ⚠️ | Barnet | 2 |
| Bois de Merton (22) ⚠️ | Merton | 2 |
| Star Park ⚠️ | Newham | 2 |
| Forêt de Barnet (10) ⚠️ | Barnet | 2 |
| Edgwarebury Park Community Woodland ⚠️ | Barnet | 2 |
| Kings Meadow ⚠️ | Bromley | 2 |
| John Innes Park ⚠️ | Merton | 2 |
| Bois de Bromley (37) ⚠️ | Bromley | 2 |
| Bois de Merton (23) ⚠️ | Merton | 2 |
| Forêt de Barnet (11) ⚠️ | Barnet | 2 |
| Bois de Barnet (4) ⚠️ | Barnet | 2 |
| Hermit Road Recreational Ground ⚠️ | Newham | 2 |
| Grove Hall Park ⚠️ | Tower Hamlets | 2 |
| Burnell Avenue Open Space ⚠️ | Kingston upon Thames | 2 |
| Parc de Hillingdon (13) ⚠️ | Hillingdon | 2 |
| Home Park ⚠️ | Lewisham | 2 |
| Bois de Hillingdon (34) ⚠️ | Hillingdon | 2 |
| Bois de Redbridge (23) ⚠️ | Redbridge | 2 |
| Bois de Hillingdon (42) ⚠️ | Hillingdon | 2 |
| Bois de Lewisham (6) ⚠️ | Lewisham | 2 |
| Hartington Park ⚠️ | Haringey | 2 |
| Bois de Richmond upon Thames (10) ⚠️ | Richmond upon Thames | 2 |
| Northbrook Park ⚠️ | Lewisham | 2 |
| Forêt de Barnet (13) ⚠️ | Barnet | 2 |
| Bois de Hillingdon (49) ⚠️ | Hillingdon | 2 |
| Bois de Redbridge (24) ⚠️ | Redbridge | 2 |
| Fassnidge Park ⚠️ | Hillingdon | 2 |
| Bois de Richmond upon Thames (11) ⚠️ | Richmond upon Thames | 2 |
| Turner's Wood ⚠️ | Barnet | 2 |
| Brickfield Gardens ⚠️ | Tower Hamlets | 2 |
| Coronation Plantation (2) ⚠️ | Richmond upon Thames | 2 |
| Bury Lodge Park ⚠️ | Enfield | 2 |
| Bleakfield Shaw ⚠️ | Croydon | 2 |
| Coram's Fields ⚠️ | Camden | 2 |
| Parklands ⚠️ | Havering | 2 |
| Cranham Brickfields ⚠️ | Havering | 2 |
| Bois de Westminster (5) ⚠️ | Westminster | 2 |
| Northway Gardens ⚠️ | Barnet | 2 |
| Bois de Redbridge (26) ⚠️ | Redbridge | 2 |
| Bois de Bromley (68) ⚠️ | Bromley | 2 |
| Bois de Bromley (70) ⚠️ | Bromley | 2 |
| Bois de Bromley (72) ⚠️ | Bromley | 2 |
| Bois de Hounslow (9) ⚠️ | Hounslow | 2 |
| Bois de Southwark (35) ⚠️ | Southwark | 2 |
| Bois de Brent (10) ⚠️ | Brent | 2 |
| Haydons Road Recreation Ground ⚠️ | Merton | 2 |
| Montpelier Park ⚠️ | Ealing | 2 |
| Bois de Kingston upon Thames (12) ⚠️ | Kingston upon Thames | 2 |
| Parc de Hillingdon (17) ⚠️ | Hillingdon | 2 |
| Bois de Hounslow (19) ⚠️ | Hounslow | 2 |
| Normand Park ⚠️ | Hammersmith and Fulham | 2 |
| Bois de Merton (26) ⚠️ | Merton | 2 |
| Bois de Merton (30) ⚠️ | Merton | 2 |
| Bois de Greenwich (7) ⚠️ | Greenwich | 2 |
| Sage Wents ⚠️ | Bromley | 2 |
| Imperial Park ⚠️ | Hammersmith and Fulham | 2 |
| Bois de Merton (31) ⚠️ | Merton | 2 |
| Rowley Lodge Field ⚠️ | Barnet | 2 |
| Arkley Lane Pastures ⚠️ | Barnet | 2 |
| Gattons Wood ⚠️ | Bexley | 2 |
| Bois de Hillingdon (54) ⚠️ | Hillingdon | 2 |
| Channelsea Path ⚠️ | Newham | 2 |
| York House Gardens (2) ⚠️ | Richmond upon Thames | 2 |
| Bois de Westminster (10) ⚠️ | Westminster | 2 |
| Addiscombe Recreation Ground ⚠️ | Croydon | 2 |
| The Paddock ⚠️ | Haringey | 2 |
| Kimpton Linear Park ⚠️ | Sutton | 2 |
| Cuckold Haven Nature Reserve ⚠️ | Newham | 2 |
| North Sheen Recreation Ground ⚠️ | Richmond upon Thames | 2 |
| Bois de Kingston upon Thames (24) ⚠️ | Kingston upon Thames | 2 |
| Bois de Kingston upon Thames (25) ⚠️ | Kingston upon Thames | 2 |
| Parc de Bromley (4) ⚠️ | Bromley | 2 |
| Parc de Barnet (13) ⚠️ | Barnet | 2 |
| Forêt de Barnet (67) ⚠️ | Barnet | 2 |
| Hendon Park Wood ⚠️ | Barnet | 2 |
| Kilburn Grange Park ⚠️ | Camden | 2 |
| Paddington Street Gardens South ⚠️ | Westminster | 2 |
| Haling Grove ⚠️ | Croydon | 2 |
| Forêt de Barnet (107) ⚠️ | Barnet | 2 |
| Eastcote House Gardens ⚠️ | Hillingdon | 2 |
| Norbury Hall Park ⚠️ | Croydon | 2 |
| Bois de Lambeth (14) ⚠️ | Lambeth | 2 |
| Bois de Hillingdon (59) ⚠️ | Hillingdon | 2 |
| Parc de Merton (17) ⚠️ | Merton | 2 |
| Forêt de Havering (9) ⚠️ | Havering | 2 |
| Bois de Kingston upon Thames (27) ⚠️ | Kingston upon Thames | 2 |
| Bois de Croydon (36) ⚠️ | Croydon | 2 |
| Victoria Park (3) ⚠️ | Kingston upon Thames | 2 |
| Bois de Barnet (17) ⚠️ | Barnet | 2 |
| Bois de Croydon (67) ⚠️ | Croydon | 2 |
| Coombes Wood ⚠️ | Croydon | 2 |
| Bois de Croydon (69) ⚠️ | Croydon | 2 |
| Bois de Southwark (67) ⚠️ | Southwark | 2 |
| Bois de Wandsworth (15) ⚠️ | Wandsworth | 2 |
| Battersea Woods ⚠️ | Wandsworth | 2 |
| Lady Jane's Wood ⚠️ | Merton | 2 |
| Bois de Richmond upon Thames (48) ⚠️ | Richmond upon Thames | 2 |
| Bois de Merton (45) ⚠️ | Merton | 2 |
| Bois de Richmond upon Thames (50) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (51) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (52) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (53) ⚠️ | Richmond upon Thames | 2 |
| Bois de Hounslow (24) ⚠️ | Hounslow | 2 |
| Bois de Croydon (93) ⚠️ | Croydon | 2 |
| Foxes Wood ⚠️ | Croydon | 2 |
| Bois de Bromley (81) ⚠️ | Bromley | 2 |
| Pinewoods ⚠️ | Croydon | 2 |
| Bois de Hounslow (25) ⚠️ | Hounslow | 2 |
| Bois de Hillingdon (73) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (77) ⚠️ | Hillingdon | 2 |
| Bois de Harrow (14) ⚠️ | Harrow | 2 |
| Bois de Harrow (16) ⚠️ | Harrow | 2 |
| Bois de Harrow (17) ⚠️ | Harrow | 2 |
| Bois de Harrow (18) ⚠️ | Harrow | 2 |
| Secondary Woodland ⚠️ | Redbridge | 2 |
| Brent River Park (2) ⚠️ | Ealing | 2 |
| Bois de Bromley (96) ⚠️ | Bromley | 2 |
| Bois de Bromley (99) ⚠️ | Bromley | 2 |
| Bois de Bromley (101) ⚠️ | Bromley | 2 |
| Woodcock Grove ⚠️ | Bromley | 2 |
| Kingston Road Recreation Ground ⚠️ | Kingston upon Thames | 2 |
| Bois de Ealing (9) ⚠️ | Ealing | 2 |
| Bois de Bromley (152) ⚠️ | Bromley | 2 |
| Bois de Havering (66) ⚠️ | Havering | 2 |
| Bois de Bromley (157) ⚠️ | Bromley | 2 |
| Bois de Bromley (162) ⚠️ | Bromley | 2 |
| Gravel Pit Wood ⚠️ | Barnet | 2 |
| Forêt de Barnet (236) ⚠️ | Barnet | 2 |
| Forêt de Harrow (8) ⚠️ | Harrow | 2 |
| Forêt de Barnet (242) ⚠️ | Barnet | 2 |
| Elstree Open Space ⚠️ | Barnet | 2 |
| Forêt de Barnet (246) ⚠️ | Barnet | 2 |
| Forêt de Barnet (261) ⚠️ | Barnet | 2 |
| Driver's Hill Park ⚠️ | Barnet | 2 |
| Forêt de Barnet (264) ⚠️ | Barnet | 2 |
| Forêt de Barnet (271) ⚠️ | Barnet | 2 |
| Forêt de Barnet (278) ⚠️ | Barnet | 2 |
| Forêt de Barnet (287) ⚠️ | Barnet | 2 |
| Parc de Barnet (20) ⚠️ | Barnet | 2 |
| Forêt de Barnet (356) ⚠️ | Barnet | 2 |
| Forêt de Barnet (365) ⚠️ | Barnet | 2 |
| Forêt de Barnet (418) ⚠️ | Barnet | 2 |
| Forêt de Barnet (600) ⚠️ | Barnet | 2 |
| Forêt de Barnet (601) ⚠️ | Barnet | 2 |
| Forêt de Barnet (700) ⚠️ | Barnet | 2 |
| Forêt de Barnet (767) ⚠️ | Barnet | 2 |
| Bois de Bromley (171) ⚠️ | Bromley | 2 |
| Bois de Bromley (176) ⚠️ | Bromley | 2 |
| Bois de Bromley (182) ⚠️ | Bromley | 2 |
| Bois de Brent (15) ⚠️ | Brent | 2 |
| Bois de Havering (73) ⚠️ | Havering | 2 |
| Parc de Richmond upon Thames (5) ⚠️ | Richmond upon Thames | 2 |
| Broom Road Recreation Ground ⚠️ | Richmond upon Thames | 2 |
| Bois de Croydon (118) ⚠️ | Croydon | 2 |
| Bois de Croydon (121) ⚠️ | Croydon | 2 |
| Broom Wood ⚠️ | Bromley | 2 |
| Lower Brooms Wood ⚠️ | Bromley | 2 |
| Upper Brooms Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (187) ⚠️ | Bromley | 2 |
| Bois de Richmond upon Thames (58) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (59) ⚠️ | Richmond upon Thames | 2 |
| Bois de Lewisham (25) ⚠️ | Lewisham | 2 |
| Kangles Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (190) ⚠️ | Bromley | 2 |
| Bois de Merton (52) ⚠️ | Merton | 2 |
| Bois de Merton (61) ⚠️ | Merton | 2 |
| Bois de Merton (70) ⚠️ | Merton | 2 |
| Bois de Croydon (139) ⚠️ | Croydon | 2 |
| Bois de Croydon (146) ⚠️ | Croydon | 2 |
| Bois de Croydon (154) ⚠️ | Croydon | 2 |
| Bois de Croydon (156) ⚠️ | Croydon | 2 |
| Bois de Croydon (158) ⚠️ | Croydon | 2 |
| Bois de Ealing (13) ⚠️ | Ealing | 2 |
| Bois de Ealing (26) ⚠️ | Ealing | 2 |
| Bois de Ealing (40) ⚠️ | Ealing | 2 |
| Dormers Wells Moated Manor ⚠️ | Ealing | 2 |
| Bois de Kingston upon Thames (33) ⚠️ | Kingston upon Thames | 2 |
| Bois de Ealing (49) ⚠️ | Ealing | 2 |
| Medlar Fields ⚠️ | Ealing | 2 |
| Parc de Brent (11) ⚠️ | Brent | 2 |
| Bois de Havering (77) ⚠️ | Havering | 2 |
| Bois de Croydon (182) ⚠️ | Croydon | 2 |
| Bois de Brent (30) ⚠️ | Brent | 2 |
| Tenterden Sports Ground ⚠️ | Brent | 2 |
| Rosedale Park ⚠️ | Hillingdon | 2 |
| Eton Grove Open Space ⚠️ | Brent | 2 |
| Bois de Havering (98) ⚠️ | Havering | 2 |
| Bois de Havering (99) ⚠️ | Havering | 2 |
| Bois de Havering (100) ⚠️ | Havering | 2 |
| Fallen Oak Field ⚠️ | Croydon | 2 |
| Parc de Greenwich (9) ⚠️ | Greenwich | 2 |
| Ruffet ⚠️ | Sutton | 2 |
| Forêt de Bromley (25) ⚠️ | Bromley | 2 |
| Bois de Croydon (207) ⚠️ | Croydon | 2 |
| Bois de Croydon (214) ⚠️ | Croydon | 2 |
| Bois de Croydon (217) ⚠️ | Croydon | 2 |
| Bois de Waltham Forest (44) ⚠️ | Waltham Forest | 2 |
| Bois de Hounslow (29) ⚠️ | Hounslow | 2 |
| Forêt de Hillingdon (20) ⚠️ | Hillingdon | 2 |
| Forêt de Harrow (14) ⚠️ | Harrow | 2 |
| Bois de Havering (101) ⚠️ | Havering | 2 |
| Bois de Croydon (226) ⚠️ | Croydon | 2 |
| Forêt de Havering (15) ⚠️ | Havering | 2 |
| Forêt de Havering (31) ⚠️ | Havering | 2 |
| Forêt de Havering (35) ⚠️ | Havering | 2 |
| Bois de Merton (75) ⚠️ | Merton | 2 |
| Parc de Greenwich (10) ⚠️ | Greenwich | 2 |
| Parc de Ealing (19) ⚠️ | Ealing | 2 |
| Bois de Newham (22) ⚠️ | Newham | 2 |
| Bois de Hounslow (35) ⚠️ | Hounslow | 2 |
| Bois de Ealing (108) ⚠️ | Ealing | 2 |
| Trumpers Field ⚠️ | Ealing | 2 |
| Bois de Ealing (114) ⚠️ | Ealing | 2 |
| Bears Wood Scout Campsite ⚠️ | Croydon | 2 |
| Bois de Brent (35) ⚠️ | Brent | 2 |
| Bois de Havering (118) ⚠️ | Havering | 2 |
| Bois de Havering (119) ⚠️ | Havering | 2 |
| Bois de Havering (120) ⚠️ | Havering | 2 |
| Bois de Westminster (70) ⚠️ | Westminster | 2 |
| Bois de Croydon (240) ⚠️ | Croydon | 2 |
| Bois de Havering (130) ⚠️ | Havering | 2 |
| Horseshoe Thicket ⚠️ | Waltham Forest | 2 |
| Bois de Havering (135) ⚠️ | Havering | 2 |
| Bois de Hackney (20) ⚠️ | Hackney | 2 |
| Bois de Havering (146) ⚠️ | Havering | 2 |
| Bois de Havering (151) ⚠️ | Havering | 2 |
| Bois de Enfield (120) ⚠️ | Enfield | 2 |
| Bois de Waltham Forest (50) ⚠️ | Waltham Forest | 2 |
| Bois de Kingston upon Thames (67) ⚠️ | Kingston upon Thames | 2 |
| Bois de Kingston upon Thames (74) ⚠️ | Kingston upon Thames | 2 |
| Bois de Lambeth (24) ⚠️ | Lambeth | 2 |
| Bois de Sutton (61) ⚠️ | Sutton | 2 |
| Parc de Kingston upon Thames (13) ⚠️ | Kingston upon Thames | 2 |
| Parc de Greenwich (17) ⚠️ | Greenwich | 2 |
| Wynford Park ⚠️ | Greenwich | 2 |
| Bois de Havering (161) ⚠️ | Havering | 2 |
| Bois de Waltham Forest (82) ⚠️ | Waltham Forest | 2 |
| Bois de Waltham Forest (87) ⚠️ | Waltham Forest | 2 |
| Bois de Kingston upon Thames (79) ⚠️ | Kingston upon Thames | 2 |
| Bois de Lewisham (35) ⚠️ | Lewisham | 2 |
| Bois de Bexley (38) ⚠️ | Bexley | 2 |
| Bois de Richmond upon Thames (84) ⚠️ | Richmond upon Thames | 2 |
| Bois de Westminster (75) ⚠️ | Westminster | 2 |
| Uxbridge Alderglade ⚠️ | Hillingdon | 2 |
| Bois de Waltham Forest (93) ⚠️ | Waltham Forest | 2 |
| Bois de Waltham Forest (94) ⚠️ | Waltham Forest | 2 |
| Woodside Park ⚠️ | Haringey | 2 |
| Parc de Richmond upon Thames (16) ⚠️ | Richmond upon Thames | 2 |
| Franks Wood ⚠️ | Havering | 2 |
| Bois de Hounslow (46) ⚠️ | Hounslow | 2 |
| Bois de Harrow (39) ⚠️ | Harrow | 2 |
| Bois de Bexley (46) ⚠️ | Bexley | 2 |
| Bois de Richmond upon Thames (92) ⚠️ | Richmond upon Thames | 2 |
| Bigs Hill Wood ⚠️ | Bexley | 2 |
| Bois de Bexley (48) ⚠️ | Bexley | 2 |
| Bois de Sutton (71) ⚠️ | Sutton | 2 |
| Bois de Hounslow (52) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (57) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (59) ⚠️ | Hounslow | 2 |
| Bois de Hillingdon (129) ⚠️ | Hillingdon | 2 |
| Bois de Bexley (70) ⚠️ | Bexley | 2 |
| Bansome Wood ⚠️ | Bromley | 2 |
| Abbey Hill Park ⚠️ | Bexley | 2 |
| Bois de Bromley (270) ⚠️ | Bromley | 2 |
| Bois de Bromley (273) ⚠️ | Bromley | 2 |
| Bois de Bromley (275) ⚠️ | Bromley | 2 |
| Bois de Bromley (282) ⚠️ | Bromley | 2 |
| Bois de Croydon (265) ⚠️ | Croydon | 2 |
| Bois de Enfield (152) ⚠️ | Enfield | 2 |
| Bois de Ealing (131) ⚠️ | Ealing | 2 |
| Howbury Lane Open Space ⚠️ | Bexley | 2 |
| Bois de Richmond upon Thames (127) ⚠️ | Richmond upon Thames | 2 |
| Bois de Havering (175) ⚠️ | Havering | 2 |
| Parc de Barking and Dagenham (27) ⚠️ | Barking and Dagenham | 2 |
| Parc de Redbridge (8) ⚠️ | Redbridge | 2 |
| Parc de Bexley (14) ⚠️ | Bexley | 2 |
| Bois de Hounslow (63) ⚠️ | Hounslow | 2 |
| Bois de Brent (44) ⚠️ | Brent | 2 |
| Parc de Barnet (30) ⚠️ | Barnet | 2 |
| Buttercup Field ⚠️ | Barnet | 2 |
| Walden Recreation Ground ⚠️ | Bromley | 2 |
| Chislehurst Recreation Ground ⚠️ | Bromley | 2 |
| Bois de Bromley (444) ⚠️ | Bromley | 2 |
| Bois de Bromley (457) ⚠️ | Bromley | 2 |
| Bois de Richmond upon Thames (160) ⚠️ | Richmond upon Thames | 2 |
| Bois de Merton (114) ⚠️ | Merton | 2 |
| Bois de Merton (116) ⚠️ | Merton | 2 |
| Bois de Richmond upon Thames (168) ⚠️ | Richmond upon Thames | 2 |
| Parc de Greenwich (21) ⚠️ | Greenwich | 2 |
| Bois de Bromley (507) ⚠️ | Bromley | 2 |
| Parc de Merton (46) ⚠️ | Merton | 2 |
| Bois de Barking and Dagenham (24) ⚠️ | Barking and Dagenham | 2 |
| Bois de Bromley (515) ⚠️ | Bromley | 2 |
| Parc de Harrow (16) ⚠️ | Harrow | 2 |
| Bois de Havering (317) ⚠️ | Havering | 2 |
| Bois de Hounslow (70) ⚠️ | Hounslow | 2 |
| Parc de Bromley (20) ⚠️ | Bromley | 2 |
| Stevens Park ⚠️ | Bexley | 2 |
| Bois de Richmond upon Thames (230) ⚠️ | Richmond upon Thames | 2 |
| Bethune Nature Reserve ⚠️ | Barnet | 2 |
| Bois de Merton (135) ⚠️ | Merton | 2 |
| Bois de Wandsworth (118) ⚠️ | Wandsworth | 2 |
| Bois de Wandsworth (120) ⚠️ | Wandsworth | 2 |
| Bois de Kingston upon Thames (148) ⚠️ | Kingston upon Thames | 2 |
| Bois de Kingston upon Thames (159) ⚠️ | Kingston upon Thames | 2 |
| Bois de Merton (154) ⚠️ | Merton | 2 |
| Bois de Merton (161) ⚠️ | Merton | 2 |
| Bois de Merton (173) ⚠️ | Merton | 2 |
| Forêt de Havering (41) ⚠️ | Havering | 2 |
| Forêt de Havering (43) ⚠️ | Havering | 2 |
| Bois de Havering (344) ⚠️ | Havering | 2 |
| Bois de Kingston upon Thames (168) ⚠️ | Kingston upon Thames | 2 |
| Bois de Hackney (39) ⚠️ | Hackney | 2 |
| Bois de Kingston upon Thames (178) ⚠️ | Kingston upon Thames | 2 |
| Bois de Kingston upon Thames (180) ⚠️ | Kingston upon Thames | 2 |
| Bois de Merton (193) ⚠️ | Merton | 2 |
| Bois de Bromley (540) ⚠️ | Bromley | 2 |
| Riverside gardens ⚠️ | Bromley | 2 |
| Parish Wood ⚠️ | Bexley | 2 |
| Bois de Newham (43) ⚠️ | Newham | 2 |
| Bois de Redbridge (86) ⚠️ | Redbridge | 2 |
| Bois de Redbridge (94) ⚠️ | Redbridge | 2 |
| Forêt de Redbridge (13) ⚠️ | Redbridge | 2 |
| North Wood ⚠️ | Camden | 2 |
| Bois de Lewisham (145) ⚠️ | Lewisham | 2 |
| Bois de Richmond upon Thames (271) ⚠️ | Richmond upon Thames | 2 |
| Jubilee Meadow ⚠️ | Richmond upon Thames | 2 |
| Bois de Ealing (142) ⚠️ | Ealing | 2 |
| Bois de Richmond upon Thames (283) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (284) ⚠️ | Richmond upon Thames | 2 |
| Bois de Hillingdon (162) ⚠️ | Hillingdon | 2 |
| Bois de Lambeth (59) ⚠️ | Lambeth | 2 |
| Bois de Havering (366) ⚠️ | Havering | 2 |
| Bois de Richmond upon Thames (362) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (364) ⚠️ | Richmond upon Thames | 2 |
| Bois de Hounslow (91) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (99) ⚠️ | Hounslow | 2 |
| Bois de Richmond upon Thames (470) ⚠️ | Richmond upon Thames | 2 |
| Bois de Richmond upon Thames (525) ⚠️ | Richmond upon Thames | 2 |
| Bois de Hounslow (102) ⚠️ | Hounslow | 2 |
| Parc de Hounslow (41) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (107) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (126) ⚠️ | Hounslow | 2 |
| Ranelagh Gardens ⚠️ | Kensington and Chelsea | 2 |
| Bois de Hounslow (156) ⚠️ | Hounslow | 2 |
| Bois de Hounslow (158) ⚠️ | Richmond upon Thames | 2 |
| Havelock Recreation Ground ⚠️ | Bromley | 2 |
| Thomas Gamuel Park ⚠️ | Waltham Forest | 2 |
| Dawson's Hill Park ⚠️ | Southwark | 2 |
| Bois de Bromley (551) ⚠️ | Bromley | 2 |
| Chelsfield Woods ⚠️ | Bromley | 2 |
| Parc de Greenwich (26) ⚠️ | Greenwich | 2 |
| Bois de Havering (394) ⚠️ | Havering | 2 |
| Bois de Hillingdon (256) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (263) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (267) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (272) ⚠️ | Hillingdon | 2 |
| Parc de Havering (28) ⚠️ | Havering | 2 |
| Bois de Hillingdon (358) ⚠️ | Hillingdon | 2 |
| Forêt de Lewisham (4) ⚠️ | Lewisham | 2 |
| Bois de Lewisham (150) ⚠️ | Lewisham | 2 |
| Bois de Camden (27) ⚠️ | Camden | 2 |
| Memorial Park ⚠️ | Waltham Forest | 2 |
| Bois de Hillingdon (399) ⚠️ | Hillingdon | 2 |
| Michael Frost Park ⚠️ | Hillingdon | 2 |
| Bois de Richmond upon Thames (904) ⚠️ | Richmond upon Thames | 2 |
| Bois de Hillingdon (460) ⚠️ | Hillingdon | 2 |
| Bois de Bromley (577) ⚠️ | Bromley | 2 |
| Bois de Hillingdon (466) ⚠️ | Hillingdon | 2 |
| Marlborough Park ⚠️ | Bexley | 2 |
| Parc de Brent (18) ⚠️ | Brent | 2 |
| Bois de Hillingdon (516) ⚠️ | Hillingdon | 2 |
| Wennington Green ⚠️ | Tower Hamlets | 2 |
| Bois de Greenwich (79) ⚠️ | Greenwich | 2 |
| Bois de Haringey (117) ⚠️ | Haringey | 2 |
| Beaver's Wood ⚠️ | Bromley | 2 |
| Bois de Bromley (582) ⚠️ | Bromley | 2 |
| Clay Wood ⚠️ | Bromley | 2 |
| Ice House Wood ⚠️ | Bromley | 2 |
| Abbey Wood Park ⚠️ | Greenwich | 2 |
| The Warren ⚠️ | Bromley | 2 |
| Shellem Wood ⚠️ | Bromley | 2 |
| Bois de Barnet (100) ⚠️ | Barnet | 2 |
| Thornet Wood ⚠️ | Bromley | 2 |
| Bois de Croydon (339) ⚠️ | Croydon | 2 |
| Bourne Park ⚠️ | Croydon | 2 |
| Forêt de Barnet (856) ⚠️ | Barnet | 2 |
| The Warren (2) ⚠️ | Bexley | 2 |
| Bois de Newham (170) ⚠️ | Newham | 2 |
| Bois de Hounslow (225) ⚠️ | Hounslow | 2 |
| Bois de Havering (416) ⚠️ | Havering | 2 |
| Bois de Havering (455) ⚠️ | Havering | 2 |
| Bois de Havering (464) ⚠️ | Havering | 2 |
| Bois de Havering (468) ⚠️ | Havering | 2 |
| Bois de Havering (470) ⚠️ | Havering | 2 |
| Catlin's Lane Open Space ⚠️ | Hillingdon | 2 |
| Bois de Croydon (347) ⚠️ | Croydon | 2 |
| Bois de Barnet (111) ⚠️ | Barnet | 2 |
| Bois de Barnet (114) ⚠️ | Barnet | 2 |
| Bois de Barnet (115) ⚠️ | Barnet | 2 |
| Fielder's Field ⚠️ | Havering | 2 |
| River Side Walk ⚠️ | Barnet | 2 |
| Bois de Havering (478) ⚠️ | Havering | 2 |
| Bois de Havering (480) ⚠️ | Havering | 2 |
| Bois de Havering (490) ⚠️ | Havering | 2 |
| Bois de Havering (492) ⚠️ | Havering | 2 |
| Bois de Havering (495) ⚠️ | Havering | 2 |
| Bois de Lewisham (202) ⚠️ | Lewisham | 2 |
| Forêt de Havering (71) ⚠️ | Havering | 2 |
| Forêt de Havering (72) ⚠️ | Havering | 2 |
| Forêt de Havering (73) ⚠️ | Havering | 2 |
| Bois de Havering (503) ⚠️ | Havering | 2 |
| Claremont Park ⚠️ | Barnet | 2 |
| Bois de Barnet (136) ⚠️ | Barnet | 2 |
| Bois de Redbridge (145) ⚠️ | Redbridge | 2 |
| Bois de Hounslow (256) ⚠️ | Hounslow | 2 |
| Bois de Bromley (726) ⚠️ | Bromley | 2 |
| Bois de Bromley (737) ⚠️ | Bromley | 2 |
| Bois de Enfield (247) ⚠️ | Enfield | 2 |
| Bois de Waltham Forest (168) ⚠️ | Waltham Forest | 2 |
| Bois de Enfield (259) ⚠️ | Enfield | 2 |
| Bois de Enfield (271) ⚠️ | Enfield | 2 |
| Bois de Hillingdon (601) ⚠️ | Hillingdon | 2 |
| Crane Meadows ⚠️ | Hillingdon | 2 |
| Cheyne Walk Open Space ⚠️ | Enfield | 2 |
| Bois de Hillingdon (606) ⚠️ | Hillingdon | 2 |
| Bois de Wandsworth (188) ⚠️ | Wandsworth | 2 |
| Bois de Havering (565) ⚠️ | Havering | 2 |
| Long Wood (2) ⚠️ | Havering | 2 |
| Bois de Greenwich (219) ⚠️ | Greenwich | 2 |
| Bois de Bexley (267) ⚠️ | Bexley | 2 |
| Bois de Kingston upon Thames (265) ⚠️ | Kingston upon Thames | 2 |
| Bois de Kingston upon Thames (266) ⚠️ | Kingston upon Thames | 2 |
| Blacklands ⚠️ | Bromley | 2 |
| Knowl Wood ⚠️ | Bromley | 2 |
| Bois de Bexley (274) ⚠️ | Bexley | 2 |
| Bois de Westminster (109) ⚠️ | Westminster | 2 |
| Broomfieldbank Shaw ⚠️ | Bromley | 2 |
| Chalkpit Wood ⚠️ | Bromley | 2 |
| Bois de Richmond upon Thames (962) ⚠️ | Richmond upon Thames | 2 |
| Bois de Redbridge (196) ⚠️ | Redbridge | 2 |
| Bois de Hillingdon (640) ⚠️ | Hillingdon | 2 |
| Bois de Haringey (159) ⚠️ | Haringey | 2 |
| Bois de Hillingdon (680) ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (685) ⚠️ | Hillingdon | 2 |
| Bois de Richmond upon Thames (965) ⚠️ | Richmond upon Thames | 2 |
| Forêt de Wandsworth (11) ⚠️ | Wandsworth | 2 |
| Forêt de Wandsworth (12) ⚠️ | Wandsworth | 2 |
| Bois de Sutton (107) ⚠️ | Sutton | 2 |
| Bois de Hounslow (304) ⚠️ | Hounslow | 2 |
| Bois de Enfield (342) ⚠️ | Enfield | 2 |
| Bois de Redbridge (204) ⚠️ | Redbridge | 2 |
| Bois de Redbridge (206) ⚠️ | Redbridge | 2 |
| Bois de Redbridge (207) ⚠️ | Redbridge | 2 |
| Bois de Enfield (398) ⚠️ | Enfield | 2 |
| Bois de Barnet (207) ⚠️ | Barnet | 2 |
| Bois de Enfield (459) ⚠️ | Enfield | 2 |
| Bois de Greenwich (378) ⚠️ | Greenwich | 2 |
| East Barnet Old Grammarians Playing Field ⚠️ | Barnet | 2 |
| Grange Playing Fields ⚠️ | Barnet | 2 |
| Bois de Merton (237) ⚠️ | Merton | 2 |
| Bois de Richmond upon Thames (993) ⚠️ | Richmond upon Thames | 2 |
| Bois de Bromley (889) ⚠️ | Bromley | 2 |
| Forêt de Enfield (68) ⚠️ | Enfield | 2 |
| Bois de Camden (52) ⚠️ | Camden | 2 |
| Bois de Camden (55) ⚠️ | Camden | 2 |
| Bois de Barnet (220) ⚠️ | Barnet | 2 |
| The Spinney (2) ⚠️ | Sutton | 2 |
| Forêt de Barnet (881) ⚠️ | Barnet | 2 |
| Bois de Westminster (114) ⚠️ | Westminster | 2 |
| Bois de Westminster (115) ⚠️ | Westminster | 2 |
| Bois de Bromley (905) ⚠️ | Bromley | 2 |
| Bois de Croydon (414) ⚠️ | Croydon | 2 |
| Bois de Croydon (421) ⚠️ | Croydon | 2 |
| Richmond Green ⚠️ | Richmond upon Thames | 2 |
| Bois de Kingston upon Thames (303) ⚠️ | Kingston upon Thames | 2 |
| Bois de Wandsworth (201) ⚠️ | Wandsworth | 2 |
| Garthorne Road Nature Reserve ⚠️ | Lewisham | 2 |
| Hawksmoor Park ⚠️ | Greenwich | 2 |
| Bois de Hounslow (313) ⚠️ | Hounslow | 2 |
| Bois de Haringey (233) ⚠️ | Haringey | 2 |
| Bois de Hillingdon (751) ⚠️ | Hillingdon | 2 |
| New River Walk ⚠️ | Islington | 2 |
| Bois de Richmond upon Thames (1002) ⚠️ | Richmond upon Thames | 2 |
| Victory Park ⚠️ | Newham | 2 |
| Rush Common (3) ⚠️ | Lambeth | 2 |
| Queen's Park Gardens ⚠️ | Westminster | 2 |
| Bois de Wandsworth (204) ⚠️ | Wandsworth | 2 |
| Hainault Forest (2) ⚠️ | Havering | 2 |
| Belfry Avenue Open Space ⚠️ | Hillingdon | 2 |
| Bois de Hillingdon (755) ⚠️ | Hillingdon | 2 |
| The Tarn ⚠️ | Greenwich | 2 |
| Bois de Bexley (347) ⚠️ | Bexley | 2 |
| Bois de Islington (22) ⚠️ | Islington | 2 |
| Bois de Bexley (348) ⚠️ | Bexley | 2 |
| Bois de Croydon (428) ⚠️ | Croydon | 2 |
| Belmont Lane Open Space ⚠️ | Bromley | 2 |
| Bois de Barnet (231) ⚠️ | Barnet | 2 |
| Barnet Hill Common ⚠️ | Barnet | 2 |
| Swan Lane Open Space ⚠️ | Barnet | 2 |
| The Canons ⚠️ | Merton | 2 |
| Bois de Hillingdon (762) ⚠️ | Hillingdon | 2 |
| Bois de Enfield (491) ⚠️ | Enfield | 2 |
| Forêt de Havering (88) ⚠️ | Havering | 2 |
| Barnard Park ⚠️ | Islington | 2 |
| Canal Plantation ⚠️ | Richmond upon Thames | 2 |
| Bois de Southwark (105) ⚠️ | Southwark | 2 |
| Bois de Barnet (235) ⚠️ | Barnet | 2 |
| Forêt de Barnet (884) ⚠️ | Barnet | 2 |
| Bois de Barnet (236) ⚠️ | Barnet | 2 |
| Bois de Bromley (914) ⚠️ | Bromley | 2 |
| Parc de Enfield ⚠️ | Enfield | 1 |
| Parc de Enfield (3) ⚠️ | Enfield | 1 |
| School Playing Fields ⚠️ | Lewisham | 1 |
| Tavistock Square ⚠️ | Camden | 1 |
| The Pleasance ⚠️ | Wandsworth | 1 |
| Parc de Enfield (4) ⚠️ | Enfield | 1 |
| Grove Farm local nature reserve ⚠️ | Ealing | 1 |
| Bellingham Green ⚠️ | Lewisham | 1 |
| Grosvenor Square ⚠️ | Westminster | 1 |
| Leicester Square ⚠️ | Westminster | 1 |
| Bois de Enfield ⚠️ | Enfield | 1 |
| Bois de Enfield (3) ⚠️ | Enfield | 1 |
| Bois de Enfield (6) ⚠️ | Enfield | 1 |
| Home Plantation ⚠️ | Enfield | 1 |
| Bois de Enfield (9) ⚠️ | Enfield | 1 |
| Bois de Enfield (13) ⚠️ | Enfield | 1 |
| Horse Close Wood ⚠️ | Wandsworth | 1 |
| Brooke Wood ⚠️ | Enfield | 1 |
| Bois de Enfield (15) ⚠️ | Enfield | 1 |
| Ludgrove Playing Field ⚠️ | Barnet | 1 |
| Cormorant Island ⚠️ | Waltham Forest | 1 |
| Heron Island ⚠️ | Waltham Forest | 1 |
| Parsons Green ⚠️ | Hammersmith and Fulham | 1 |
| Shepherds Bush Green ⚠️ | Hammersmith and Fulham | 1 |
| Gordon Square ⚠️ | Camden | 1 |
| Golden Square ⚠️ | Westminster | 1 |
| Whitehall Garden ⚠️ | Westminster | 1 |
| Bois de Redbridge (2) ⚠️ | Redbridge | 1 |
| Parc de Redbridge ⚠️ | Redbridge | 1 |
| Lowlands Recreation Ground ⚠️ | Harrow | 1 |
| The Grove Open Space ⚠️ | Harrow | 1 |
| Bois de Havering ⚠️ | Havering | 1 |
| Foreberry Wood North ⚠️ | Havering | 1 |
| Bois de Havering (7) ⚠️ | Havering | 1 |
| Bois de Enfield (18) ⚠️ | Enfield | 1 |
| Bois de Enfield (19) ⚠️ | Enfield | 1 |
| Straights Plantation ⚠️ | Havering | 1 |
| Bois de Havering (12) ⚠️ | Havering | 1 |
| Sage Wood ⚠️ | Havering | 1 |
| Shoulder of Mutton Wood ⚠️ | Havering | 1 |
| Sandpits Plantation ⚠️ | Havering | 1 |
| Bois de Havering (30) ⚠️ | Havering | 1 |
| Garratt Lane Old Burial Ground ⚠️ | Wandsworth | 1 |
| Sturgess Park ⚠️ | Barnet | 1 |
| St James's Square Gardens ⚠️ | Westminster | 1 |
| Parc de Merton ⚠️ | Merton | 1 |
| Island Gardens ⚠️ | Tower Hamlets | 1 |
| Jubilee Gardens ⚠️ | Lambeth | 1 |
| Garratt Park ⚠️ | Wandsworth | 1 |
| Ridding Lane Open Space ⚠️ | Ealing | 1 |
| Bois de Bexley ⚠️ | Bexley | 1 |
| Parc de Enfield (8) ⚠️ | Enfield | 1 |
| Parc de Enfield (10) ⚠️ | Enfield | 1 |
| William Parnell Park ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Enfield (22) ⚠️ | Enfield | 1 |
| Painters Lane Open Space ⚠️ | Enfield | 1 |
| Pepys Park ⚠️ | Lewisham | 1 |
| St Francis Park ⚠️ | Southwark | 1 |
| Bois de Havering (35) ⚠️ | Havering | 1 |
| Bois de Havering (36) ⚠️ | Havering | 1 |
| Bois de Havering (37) ⚠️ | Havering | 1 |
| Fred Wells Gardens ⚠️ | Wandsworth | 1 |
| Mortlake Green ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames ⚠️ | Richmond upon Thames | 1 |
| Holly Grove Shrubbery ⚠️ | Southwark | 1 |
| Bois de Harrow ⚠️ | Harrow | 1 |
| Butlers Green ⚠️ | Brent | 1 |
| Bois de Bexley (2) ⚠️ | Bexley | 1 |
| Bois de Bexley (5) ⚠️ | Bexley | 1 |
| Bois de Bexley (10) ⚠️ | Bexley | 1 |
| Islington Green ⚠️ | Islington | 1 |
| Strakes Shaw ⚠️ | Bromley | 1 |
| Fuller's Wood ⚠️ | Bromley | 1 |
| Cupola Wood ⚠️ | Bromley | 1 |
| Long Shaw ⚠️ | Bromley | 1 |
| Baldwin Shaw ⚠️ | Bromley | 1 |
| Parc de Enfield (11) ⚠️ | Enfield | 1 |
| St Mary's Field ⚠️ | Sutton | 1 |
| Black Bush Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (14) ⚠️ | Bromley | 1 |
| The Rookery ⚠️ | Bromley | 1 |
| Bois de Bromley (21) ⚠️ | Bromley | 1 |
| Withins Wood ⚠️ | Bromley | 1 |
| Silverhall Park ⚠️ | Hounslow | 1 |
| Coronation Gardens ⚠️ | Waltham Forest | 1 |
| Conolly Dell ⚠️ | Ealing | 1 |
| Rosemary Gardens ⚠️ | Islington | 1 |
| Jersey Gardens (2) ⚠️ | Hounslow | 1 |
| The Grove ⚠️ | Bexley | 1 |
| Rutland Shaw ⚠️ | Bexley | 1 |
| Bois de Bexley (14) ⚠️ | Bexley | 1 |
| Bois de Bexley (15) ⚠️ | Bexley | 1 |
| Bois de Waltham Forest (4) ⚠️ | Waltham Forest | 1 |
| Bois de Bexley (18) ⚠️ | Bexley | 1 |
| Parc de Hounslow (5) ⚠️ | Hounslow | 1 |
| Bois de Merton (2) ⚠️ | Merton | 1 |
| Manor Park ⚠️ | Sutton | 1 |
| Lucas Gardens ⚠️ | Southwark | 1 |
| St Giles' Churchyard ⚠️ | Southwark | 1 |
| Parc de Hackney ⚠️ | Hackney | 1 |
| Belgrave Open Space ⚠️ | Tower Hamlets | 1 |
| Waltheof Gardens ⚠️ | Haringey | 1 |
| Woodhouse Open Space ⚠️ | Barnet | 1 |
| Mereway Nature Reserve ⚠️ | Richmond upon Thames | 1 |
| Bois de Bromley (28) ⚠️ | Bromley | 1 |
| Bois de Bromley (29) ⚠️ | Bromley | 1 |
| Furzefield ⚠️ | Hillingdon | 1 |
| Telegraph Hill Lower Park ⚠️ | Lewisham | 1 |
| Penge Recreation Ground ⚠️ | Bromley | 1 |
| St. Martin's Gardens ⚠️ | Camden | 1 |
| Temple grounds ⚠️ | Merton | 1 |
| Little Woodcote Wood ⚠️ | Sutton | 1 |
| Forêt de Hillingdon ⚠️ | Hillingdon | 1 |
| Parc de Hillingdon (3) ⚠️ | Hillingdon | 1 |
| Acton Green ⚠️ | Ealing | 1 |
| Camberwell Green ⚠️ | Southwark | 1 |
| Rounds Wood ⚠️ | Bromley | 1 |
| Bois de Haringey (6) ⚠️ | Haringey | 1 |
| Telegraph Hill Upper Park ⚠️ | Lewisham | 1 |
| Barnet Gate Wood ⚠️ | Barnet | 1 |
| Bois de Waltham Forest (10) ⚠️ | — | 1 |
| Heather Park Open Space ⚠️ | Brent | 1 |
| Hounslow Heath Open Space ⚠️ | Richmond upon Thames | 1 |
| Bois de Greenwich ⚠️ | Greenwich | 1 |
| Carlton Square Gardens ⚠️ | Tower Hamlets | 1 |
| Mid Summer Children's Park ⚠️ | Hounslow | 1 |
| Abbotts Park ⚠️ | Waltham Forest | 1 |
| George Green ⚠️ | Redbridge | 1 |
| Parc de Harrow (4) ⚠️ | Harrow | 1 |
| Priestmead Recreation Ground ⚠️ | Harrow | 1 |
| Stonegrove Park ⚠️ | Barnet | 1 |
| Bois de Enfield (26) ⚠️ | Enfield | 1 |
| Parc de Wandsworth (7) ⚠️ | Wandsworth | 1 |
| Colliers Wood Recreation Ground ⚠️ | Merton | 1 |
| Parc de Newham ⚠️ | Newham | 1 |
| Whitehorse Road Recreation Ground ⚠️ | Croydon | 1 |
| Museum Gardens ⚠️ | Tower Hamlets | 1 |
| Beaumont Square Gardens ⚠️ | Tower Hamlets | 1 |
| Bois de Wandsworth (4) ⚠️ | Wandsworth | 1 |
| Bois de Enfield (27) ⚠️ | Enfield | 1 |
| Parc de Enfield (14) ⚠️ | Enfield | 1 |
| Glade Wood ⚠️ | Croydon | 1 |
| Central Park (2) ⚠️ | Greenwich | 1 |
| Paradise Park ⚠️ | Islington | 1 |
| Parc de Hounslow (7) ⚠️ | Hounslow | 1 |
| East Greenwich Pleasaunce ⚠️ | Greenwich | 1 |
| St. Dunstan's Churchyard ⚠️ | Tower Hamlets | 1 |
| Bois de Haringey (8) ⚠️ | Haringey | 1 |
| Forêt de Havering (2) ⚠️ | Havering | 1 |
| Forêt de Havering (3) ⚠️ | Havering | 1 |
| Forêt de Havering (5) ⚠️ | Havering | 1 |
| Bois de Enfield (32) ⚠️ | Enfield | 1 |
| Avondale Park ⚠️ | Kensington and Chelsea | 1 |
| Hampton Village Green ⚠️ | Richmond upon Thames | 1 |
| Chester Road Park ⚠️ | Hounslow | 1 |
| Causeway ⚠️ | Hounslow | 1 |
| Sir John McDougall Gardens ⚠️ | Tower Hamlets | 1 |
| Forêt de Harrow (5) ⚠️ | Harrow | 1 |
| Railway Fields Nature Reserve ⚠️ | Haringey | 1 |
| Salisbury Row ⚠️ | Southwark | 1 |
| Colindale Park ⚠️ | Barnet | 1 |
| Eardley Road Sidings Nature Reserve ⚠️ | Lambeth | 1 |
| Oakleigh Way Recreation Ground ⚠️ | Merton | 1 |
| Acton Green Common ⚠️ | Ealing | 1 |
| Homefield Recreation Ground North ⚠️ | Hounslow | 1 |
| Ravenscroft Park ⚠️ | Tower Hamlets | 1 |
| Carville Hall Park North ⚠️ | Hounslow | 1 |
| Foreberry Wood South ⚠️ | Havering | 1 |
| Nursery Row Park ⚠️ | Southwark | 1 |
| Dickerage Recreation Ground ⚠️ | Kingston upon Thames | 1 |
| Parc de Hounslow (11) ⚠️ | Hounslow | 1 |
| Ravenscroft Park (2) ⚠️ | Barnet | 1 |
| Bois de Barking and Dagenham (2) ⚠️ | Barking and Dagenham | 1 |
| Bois de Havering (43) ⚠️ | Havering | 1 |
| Platford Green ⚠️ | Havering | 1 |
| Bois de Havering (46) ⚠️ | Havering | 1 |
| Bois de Havering (47) ⚠️ | Havering | 1 |
| Bois de Havering (48) ⚠️ | Havering | 1 |
| Cantelowes Gardens ⚠️ | Camden | 1 |
| Parc de Sutton (3) ⚠️ | Sutton | 1 |
| Bois de Havering (50) ⚠️ | Havering | 1 |
| Bois de Havering (51) ⚠️ | Havering | 1 |
| Parc de Havering (3) ⚠️ | Havering | 1 |
| Grafton Square ⚠️ | Lambeth | 1 |
| Parc de Richmond upon Thames ⚠️ | Richmond upon Thames | 1 |
| Radnor Gardens ⚠️ | Richmond upon Thames | 1 |
| Wapping Gardens ⚠️ | Tower Hamlets | 1 |
| St John's Churchyard ⚠️ | Tower Hamlets | 1 |
| Basing Hill Park ⚠️ | Barnet | 1 |
| Parc de Harrow (7) ⚠️ | Harrow | 1 |
| Blagdon Road Recreation Ground ⚠️ | Kingston upon Thames | 1 |
| Berkeley Meadows ⚠️ | Hillingdon | 1 |
| William Byrd Park ⚠️ | Hillingdon | 1 |
| Parc de Barking and Dagenham (2) ⚠️ | Barking and Dagenham | 1 |
| Central Woodland Copse ⚠️ | Hammersmith and Fulham | 1 |
| Braybrook Woods ⚠️ | Hammersmith and Fulham | 1 |
| Goldington Crescent Gardens ⚠️ | Camden | 1 |
| Bois de Kingston upon Thames (4) ⚠️ | Kingston upon Thames | 1 |
| Drayton Green ⚠️ | Ealing | 1 |
| St George's Gardens ⚠️ | Camden | 1 |
| Parc de Sutton (4) ⚠️ | Sutton | 1 |
| Belsize Wood ⚠️ | Camden | 1 |
| Parc de Hounslow (17) ⚠️ | Hounslow | 1 |
| Bois de Hillingdon (16) ⚠️ | Hillingdon | 1 |
| Bois de Enfield (33) ⚠️ | Enfield | 1 |
| Elthorne Park Extension ⚠️ | Ealing | 1 |
| Dale Park ⚠️ | Sutton | 1 |
| Parc de Barnet (3) ⚠️ | Barnet | 1 |
| Wesley Playing Fields ⚠️ | Ealing | 1 |
| Parc de Kensington and Chelsea ⚠️ | Kensington and Chelsea | 1 |
| Bois de Sutton (9) ⚠️ | Sutton | 1 |
| Parc de Hounslow (18) ⚠️ | Hounslow | 1 |
| Nursery Green ⚠️ | Richmond upon Thames | 1 |
| Cambridge Gardens ⚠️ | Richmond upon Thames | 1 |
| Meanwhile Gardens ⚠️ | Kensington and Chelsea | 1 |
| Parc de Tower Hamlets (4) ⚠️ | Tower Hamlets | 1 |
| Langdon Park ⚠️ | Tower Hamlets | 1 |
| Parc de Hillingdon (6) ⚠️ | Hillingdon | 1 |
| Dean Park ⚠️ | Hillingdon | 1 |
| Furnivall Gardens ⚠️ | Hammersmith and Fulham | 1 |
| Carville Hall Park South ⚠️ | Hounslow | 1 |
| Ropemakers Fields ⚠️ | Tower Hamlets | 1 |
| Homefield Recreation Ground South ⚠️ | Hounslow | 1 |
| Columbia Avenue Recreation Ground ⚠️ | Hillingdon | 1 |
| Allens Garden ⚠️ | Hackney | 1 |
| Piermont Green ⚠️ | Southwark | 1 |
| Kynaston Gardens ⚠️ | Hackney | 1 |
| Sidmouth Park ⚠️ | Waltham Forest | 1 |
| St George's Gardens (2) ⚠️ | Tower Hamlets | 1 |
| St John's Park ⚠️ | Tower Hamlets | 1 |
| Oakland Wood ⚠️ | Croydon | 1 |
| Parc de Sutton (6) ⚠️ | Sutton | 1 |
| Parc de Islington (3) ⚠️ | Islington | 1 |
| Bois de Sutton (10) ⚠️ | Sutton | 1 |
| Bois de Redbridge (9) ⚠️ | Redbridge | 1 |
| Birch Wood ⚠️ | Ealing | 1 |
| Bernie Spain Gardens (South Park) ⚠️ | Lambeth | 1 |
| Wolf Fields Park ⚠️ | Ealing | 1 |
| Elm Wood (2) ⚠️ | Ealing | 1 |
| Horsenden Lower Thrifts Field ⚠️ | Ealing | 1 |
| St. Matthew's Church Gardens ⚠️ | Lambeth | 1 |
| Parc de Tower Hamlets (6) ⚠️ | Tower Hamlets | 1 |
| Parc de Hillingdon (7) ⚠️ | Hillingdon | 1 |
| Fox Hill Playing Field ⚠️ | Bromley | 1 |
| Stambourne Woodland Walk ⚠️ | Croydon | 1 |
| Bois de Lewisham (3) ⚠️ | Lewisham | 1 |
| Churchfields ⚠️ | Redbridge | 1 |
| Bois de Croydon (12) ⚠️ | Croydon | 1 |
| Bois de Sutton (19) ⚠️ | Sutton | 1 |
| Ainslie Wood ⚠️ | Waltham Forest | 1 |
| Chandos Road Open Space ⚠️ | Newham | 1 |
| Parc de Sutton (8) ⚠️ | Sutton | 1 |
| Luxmore Gardens ⚠️ | Lewisham | 1 |
| Homerton Grove ⚠️ | Hackney | 1 |
| Windmill Gardens ⚠️ | Lambeth | 1 |
| Lyle Park ⚠️ | Newham | 1 |
| Britannia Village Green ⚠️ | Newham | 1 |
| Bois de Hounslow (6) ⚠️ | Hounslow | 1 |
| Parc de Hillingdon (9) ⚠️ | Hillingdon | 1 |
| Bermondsey Spa Gardens ⚠️ | Southwark | 1 |
| Tabard Gardens ⚠️ | Southwark | 1 |
| Parc de Southwark (4) ⚠️ | Southwark | 1 |
| Friars Gardens ⚠️ | Ealing | 1 |
| Rush Common ⚠️ | Lambeth | 1 |
| Sunray Gardens ⚠️ | Southwark | 1 |
| Addiscombe Railway Park ⚠️ | Croydon | 1 |
| Brunswick Park (3) ⚠️ | Southwark | 1 |
| Rochester Terrace Gardens ⚠️ | Camden | 1 |
| Petersham Lodge Woods ⚠️ | Richmond upon Thames | 1 |
| Cossall Park ⚠️ | Southwark | 1 |
| Pedlar's Park (2) ⚠️ | Lambeth | 1 |
| Cumberland Market ⚠️ | Camden | 1 |
| Leader's Gardens ⚠️ | Wandsworth | 1 |
| Parc de Islington (6) ⚠️ | Islington | 1 |
| The Glade ⚠️ | Havering | 1 |
| Brimmington Park ⚠️ | Southwark | 1 |
| Parc de Merton (3) ⚠️ | Merton | 1 |
| The Woodlands ⚠️ | Ealing | 1 |
| Gibbons Recreation Ground ⚠️ | Brent | 1 |
| Forêt de Harrow (6) ⚠️ | Harrow | 1 |
| Parc de Brent (3) ⚠️ | Brent | 1 |
| Bois de Enfield (38) ⚠️ | Enfield | 1 |
| Long Bolstead Recreation Ground ⚠️ | Merton | 1 |
| Bois de Enfield (39) ⚠️ | Enfield | 1 |
| Bois de Enfield (40) ⚠️ | Enfield | 1 |
| Laycock Green ⚠️ | Islington | 1 |
| Parc de Brent (5) ⚠️ | Brent | 1 |
| Bois de Hillingdon (26) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (27) ⚠️ | Hillingdon | 1 |
| Wood Green Common ⚠️ | Haringey | 1 |
| Barnsbury Square ⚠️ | Islington | 1 |
| Millennium Green ⚠️ | Tower Hamlets | 1 |
| Bois de Merton (6) ⚠️ | Merton | 1 |
| Shadwell Wood ⚠️ | Merton | 1 |
| Bois de Merton (7) ⚠️ | Merton | 1 |
| Lavender Park ⚠️ | Merton | 1 |
| Horniman Triangle ⚠️ | Lewisham | 1 |
| Bois de Bromley (33) ⚠️ | Bromley | 1 |
| Plaistow Park ⚠️ | Newham | 1 |
| Jack Cornwell Park ⚠️ | Waltham Forest | 1 |
| Christ Church Garden ⚠️ | Southwark | 1 |
| Moorhall Recreation Ground ⚠️ | Hillingdon | 1 |
| Ashain Spring ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (29) ⚠️ | Hillingdon | 1 |
| Dell ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (31) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (32) ⚠️ | Hillingdon | 1 |
| Parc de Southwark (6) ⚠️ | Southwark | 1 |
| Barley Lane Recreation Ground ⚠️ | Redbridge | 1 |
| Forêt de Camden (3) ⚠️ | Camden | 1 |
| Bois de Barnet (2) ⚠️ | Barnet | 1 |
| Parc de Islington (10) ⚠️ | Islington | 1 |
| Bingfield Park ⚠️ | Islington | 1 |
| Barnsbury Wood ⚠️ | Islington | 1 |
| Parc de Islington (22) ⚠️ | Islington | 1 |
| Calypso Gardens ⚠️ | Southwark | 1 |
| Bois de Southwark (3) ⚠️ | Southwark | 1 |
| Stanley Culross Open Space ⚠️ | Haringey | 1 |
| Guy Street Park ⚠️ | Southwark | 1 |
| Stave Hill Ecology Park ⚠️ | Southwark | 1 |
| Uphall Recreation Ground ⚠️ | Redbridge | 1 |
| Harefield Village Green ⚠️ | Hillingdon | 1 |
| Bois de Southwark (6) ⚠️ | Southwark | 1 |
| Bois de Southwark (9) ⚠️ | Southwark | 1 |
| St Mary's Churchyard Hornsey ⚠️ | Haringey | 1 |
| Bois de Southwark (11) ⚠️ | Southwark | 1 |
| Bois de Southwark (15) ⚠️ | Southwark | 1 |
| Gibbet Wood ⚠️ | Richmond upon Thames | 1 |
| Victory Plantation ⚠️ | Richmond upon Thames | 1 |
| St Mark's Churchyard ⚠️ | Lambeth | 1 |
| Bois de Croydon (14) ⚠️ | Croydon | 1 |
| Parc de Bromley (3) ⚠️ | Bromley | 1 |
| Claremont Gardens ⚠️ | Kingston upon Thames | 1 |
| Bois de Merton (15) ⚠️ | Merton | 1 |
| Bois de Merton (18) ⚠️ | Merton | 1 |
| Bois de Merton (20) ⚠️ | Merton | 1 |
| Bois de Merton (21) ⚠️ | Merton | 1 |
| Parc de Hammersmith and Fulham (3) ⚠️ | Hammersmith and Fulham | 1 |
| Arlington Square ⚠️ | Islington | 1 |
| St Luke's Garden ⚠️ | Islington | 1 |
| Radnor Street Open Space ⚠️ | Islington | 1 |
| Pullens Open Space ⚠️ | Southwark | 1 |
| South Park Gardens ⚠️ | Merton | 1 |
| Princes Park ⚠️ | Barnet | 1 |
| Bois de Lambeth (5) ⚠️ | Lambeth | 1 |
| Bank's Shaw ⚠️ | Bromley | 1 |
| Bois de Bromley (35) ⚠️ | Bromley | 1 |
| Bois de Bromley (36) ⚠️ | Bromley | 1 |
| Logshill Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (40) ⚠️ | Bromley | 1 |
| Bois de Bromley (41) ⚠️ | Bromley | 1 |
| Bois de Bromley (42) ⚠️ | Bromley | 1 |
| Bois de Bromley (43) ⚠️ | Bromley | 1 |
| Lefevre Park ⚠️ | Tower Hamlets | 1 |
| Frank Banfield Park ⚠️ | Hammersmith and Fulham | 1 |
| The Walled Garden ⚠️ | Hackney | 1 |
| St Luke's Gardens ⚠️ | Kensington and Chelsea | 1 |
| Mount Street Gardens ⚠️ | Westminster | 1 |
| Parc de Greenwich ⚠️ | Greenwich | 1 |
| Bois de Bromley (48) ⚠️ | Bromley | 1 |
| Long Meadow ⚠️ | Southwark | 1 |
| Paignton Park ⚠️ | Haringey | 1 |
| Bois de Richmond upon Thames (3) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (6) ⚠️ | Richmond upon Thames | 1 |
| Parc de Tower Hamlets (8) ⚠️ | Tower Hamlets | 1 |
| Shoulder of Mutton Green ⚠️ | Bexley | 1 |
| Parc de Hillingdon (15) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (36) ⚠️ | Hillingdon | 1 |
| Willersley Park ⚠️ | Bexley | 1 |
| Bois de Bexley (23) ⚠️ | Bexley | 1 |
| Parc de Bexley (2) ⚠️ | Bexley | 1 |
| Parc de Camden (2) ⚠️ | Camden | 1 |
| Bois de Newham ⚠️ | Newham | 1 |
| Bois de Newham (4) ⚠️ | Newham | 1 |
| Greenhill Gardens ⚠️ | Barnet | 1 |
| Kenninghall Open Space ⚠️ | Enfield | 1 |
| River Pool Walkway Open Space ⚠️ | Bromley | 1 |
| Bayonne Road Open Space ⚠️ | Hammersmith and Fulham | 1 |
| Sherrins Farm Open Space ⚠️ | Brent | 1 |
| Rotary Field ⚠️ | Croydon | 1 |
| Cornmill Gardens ⚠️ | Lewisham | 1 |
| Edward Square ⚠️ | Islington | 1 |
| Royston Playing Field ⚠️ | Bromley | 1 |
| Bramley Road Open Space ⚠️ | Ealing | 1 |
| Lammas Enclosure ⚠️ | Ealing | 1 |
| Bois de Hounslow (8) ⚠️ | Hounslow | 1 |
| Upper Pepys Park ⚠️ | Lewisham | 1 |
| Parc de Kingston upon Thames (2) ⚠️ | Kingston upon Thames | 1 |
| Bois de Bromley (57) ⚠️ | Bromley | 1 |
| Bois de Bromley (58) ⚠️ | Bromley | 1 |
| Newington Gardens ⚠️ | Southwark | 1 |
| Bois de Richmond upon Thames (9) ⚠️ | Richmond upon Thames | 1 |
| Dickens' Fields ⚠️ | Southwark | 1 |
| Bois de Bromley (59) ⚠️ | Bromley | 1 |
| Bois de Bromley (60) ⚠️ | Bromley | 1 |
| Forêt de Hillingdon (8) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (61) ⚠️ | Bromley | 1 |
| Bois de Bromley (62) ⚠️ | Bromley | 1 |
| Parc de Barnet (6) ⚠️ | Barnet | 1 |
| Bois de Brent (2) ⚠️ | Brent | 1 |
| Bois de Brent (5) ⚠️ | Brent | 1 |
| Bois de Brent (7) ⚠️ | Brent | 1 |
| Leybourne Road Park ⚠️ | Brent | 1 |
| Parc de Barnet (7) ⚠️ | Barnet | 1 |
| Bois de Hillingdon (46) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (47) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (48) ⚠️ | Hillingdon | 1 |
| Bois de Croydon (19) ⚠️ | Croydon | 1 |
| Totteridge Park ⚠️ | Barnet | 1 |
| Bois de Enfield (47) ⚠️ | Enfield | 1 |
| Birdbrook Nature Reserve ⚠️ | Greenwich | 1 |
| Kidbrooke Green Park ⚠️ | Greenwich | 1 |
| King George's Park ⚠️ | Southwark | 1 |
| Bois de Enfield (54) ⚠️ | Enfield | 1 |
| Forêt de Redbridge (6) ⚠️ | Redbridge | 1 |
| Bois de Haringey (11) ⚠️ | Haringey | 1 |
| Bois de Barnet (6) ⚠️ | Barnet | 1 |
| Bois de Barnet (7) ⚠️ | Barnet | 1 |
| Poplar Recreation Ground ⚠️ | Tower Hamlets | 1 |
| Leven Road Open Space ⚠️ | Tower Hamlets | 1 |
| Braithwaite Park ⚠️ | Tower Hamlets | 1 |
| Wilbury Open Space ⚠️ | Enfield | 1 |
| Newington Green ⚠️ | Islington | 1 |
| Bois de Hackney (2) ⚠️ | Hackney | 1 |
| Coronation Plantation ⚠️ | Richmond upon Thames | 1 |
| Shandy Park ⚠️ | Tower Hamlets | 1 |
| Parc de Newham (13) ⚠️ | Newham | 1 |
| Parc de Newham (14) ⚠️ | Newham | 1 |
| Charlotte Turner Gardens ⚠️ | Greenwich | 1 |
| Bois de Westminster (3) ⚠️ | Westminster | 1 |
| Bois de Westminster (4) ⚠️ | Westminster | 1 |
| Parc de Lewisham (4) ⚠️ | Lewisham | 1 |
| Tower Bridge Piazza ⚠️ | Tower Hamlets | 1 |
| Paterson Park ⚠️ | Southwark | 1 |
| Duke's Woodland ⚠️ | Hounslow | 1 |
| Bois de Westminster (6) ⚠️ | Westminster | 1 |
| The Glens ⚠️ | Havering | 1 |
| Bois de Hackney (3) ⚠️ | Hackney | 1 |
| Manor Park (2) ⚠️ | Lewisham | 1 |
| Pickhurst Green ⚠️ | Bromley | 1 |
| Bois de Redbridge (29) ⚠️ | Redbridge | 1 |
| Forêt de Barnet (19) ⚠️ | Barnet | 1 |
| Bois de Barnet (9) ⚠️ | Barnet | 1 |
| Forêt de Barnet (22) ⚠️ | Barnet | 1 |
| Forêt de Barnet (23) ⚠️ | Barnet | 1 |
| Forêt de Barnet (25) ⚠️ | Barnet | 1 |
| Forêt de Barnet (26) ⚠️ | Barnet | 1 |
| Highlands Gardens ⚠️ | Barnet | 1 |
| Bois de Wandsworth (7) ⚠️ | Wandsworth | 1 |
| Bois de Southwark (45) ⚠️ | Southwark | 1 |
| Bois de Southwark (50) ⚠️ | Southwark | 1 |
| Bois de Southwark (52) ⚠️ | Southwark | 1 |
| Bois de Enfield (60) ⚠️ | Enfield | 1 |
| Parc de Redbridge (4) ⚠️ | Redbridge | 1 |
| Bois de Brent (8) ⚠️ | Brent | 1 |
| Parc de Hillingdon (16) ⚠️ | Hillingdon | 1 |
| Lambeth Walk Doorstep Green ⚠️ | Lambeth | 1 |
| Pelier Park ⚠️ | Southwark | 1 |
| Bois de Hammersmith and Fulham (7) ⚠️ | Hammersmith and Fulham | 1 |
| Martin Bell's Wood ⚠️ | Hammersmith and Fulham | 1 |
| Faraday Gardens ⚠️ | Southwark | 1 |
| Tresham Gardens ⚠️ | Westminster | 1 |
| Hampstead Green ⚠️ | Camden | 1 |
| Bois de Kingston upon Thames (10) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (14) ⚠️ | Kingston upon Thames | 1 |
| Bois de Southwark (55) ⚠️ | Southwark | 1 |
| Forêt de Hackney ⚠️ | Hackney | 1 |
| Bois de Hounslow (13) ⚠️ | Hounslow | 1 |
| Rotary Gardens ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (21) ⚠️ | Hounslow | 1 |
| South Kilburn Open Space ⚠️ | Brent | 1 |
| Parc de Sutton (9) ⚠️ | Sutton | 1 |
| Vestry Green ⚠️ | Merton | 1 |
| Bois de Merton (27) ⚠️ | Merton | 1 |
| Bois de Merton (28) ⚠️ | Merton | 1 |
| Bois de Bromley (76) ⚠️ | Bromley | 1 |
| Old Paradise Gardens ⚠️ | Lambeth | 1 |
| Bois de Enfield (80) ⚠️ | Enfield | 1 |
| Bois de Enfield (85) ⚠️ | Enfield | 1 |
| Aragon Gardens ⚠️ | Lewisham | 1 |
| Bois de Richmond upon Thames (32) ⚠️ | Richmond upon Thames | 1 |
| Bois de Greenwich (8) ⚠️ | Bexley | 1 |
| Parc de Enfield (19) ⚠️ | Enfield | 1 |
| Forêt de Barnet (32) ⚠️ | Barnet | 1 |
| Forêt de Barnet (40) ⚠️ | Barnet | 1 |
| Forêt de Barnet (41) ⚠️ | Barnet | 1 |
| Forêt de Barnet (46) ⚠️ | Barnet | 1 |
| Forêt de Barnet (47) ⚠️ | Barnet | 1 |
| Forêt de Barnet (48) ⚠️ | Barnet | 1 |
| Forêt de Barnet (49) ⚠️ | Barnet | 1 |
| Forêt de Barnet (51) ⚠️ | Barnet | 1 |
| Bois de Croydon (26) ⚠️ | Croydon | 1 |
| Bois de Barnet (10) ⚠️ | Barnet | 1 |
| Bois de Kingston upon Thames (15) ⚠️ | Kingston upon Thames | 1 |
| Montefiore Gardens ⚠️ | Wandsworth | 1 |
| Rush Common Woodland Walk ⚠️ | Lambeth | 1 |
| Threecorner Grove ⚠️ | Croydon | 1 |
| Leyton Square ⚠️ | Southwark | 1 |
| Bois de Hillingdon (50) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (52) ⚠️ | Hillingdon | 1 |
| Connaught Recreation Ground ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (53) ⚠️ | Hillingdon | 1 |
| community woodland ⚠️ | Merton | 1 |
| Greenway ⚠️ | Newham | 1 |
| Brunswick Park (4) ⚠️ | Barnet | 1 |
| Parc de Islington (37) ⚠️ | Islington | 1 |
| Forêt de Barnet (52) ⚠️ | Barnet | 1 |
| Forêt de Barnet (53) ⚠️ | Barnet | 1 |
| Bois de Westminster (13) ⚠️ | Westminster | 1 |
| Bois de Westminster (17) ⚠️ | Westminster | 1 |
| Bois de Westminster (21) ⚠️ | Westminster | 1 |
| Bois de Westminster (23) ⚠️ | Westminster | 1 |
| Bois de Westminster (29) ⚠️ | Westminster | 1 |
| Bois de Kensington and Chelsea (14) ⚠️ | Kensington and Chelsea | 1 |
| Bois de Westminster (39) ⚠️ | Westminster | 1 |
| Bois de Westminster (40) ⚠️ | Westminster | 1 |
| Bois de Westminster (42) ⚠️ | Westminster | 1 |
| Bois de Kensington and Chelsea (18) ⚠️ | Kensington and Chelsea | 1 |
| Bois de Westminster (53) ⚠️ | Westminster | 1 |
| Bois de Westminster (56) ⚠️ | Westminster | 1 |
| Grenfell Park ⚠️ | Havering | 1 |
| Archibald Open Space ⚠️ | Tower Hamlets | 1 |
| Bois de Newham (11) ⚠️ | Newham | 1 |
| Bois de Hillingdon (56) ⚠️ | Hillingdon | 1 |
| Woodcroft Wildspace ⚠️ | Enfield | 1 |
| Hillside Gardens Park ⚠️ | Lambeth | 1 |
| Kings Farm Plantation ⚠️ | Richmond upon Thames | 1 |
| Bois de Merton (34) ⚠️ | Merton | 1 |
| Bois de Richmond upon Thames (34) ⚠️ | Richmond upon Thames | 1 |
| Conduit Wood ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (35) ⚠️ | Richmond upon Thames | 1 |
| Kidney Wood ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (36) ⚠️ | Richmond upon Thames | 1 |
| Queen Mother's Copse ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (37) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (38) ⚠️ | Richmond upon Thames | 1 |
| Bois de Waltham Forest (21) ⚠️ | Waltham Forest | 1 |
| Parc de Lewisham (5) ⚠️ | Lewisham | 1 |
| Forêt de Barnet (55) ⚠️ | Barnet | 1 |
| Parc de Sutton (20) ⚠️ | Sutton | 1 |
| Forêt de Barnet (56) ⚠️ | Barnet | 1 |
| Forêt de Barnet (58) ⚠️ | Barnet | 1 |
| Forêt de Barnet (60) ⚠️ | Barnet | 1 |
| Forêt de Barnet (61) ⚠️ | Barnet | 1 |
| Forêt de Barnet (62) ⚠️ | Barnet | 1 |
| Forêt de Barnet (63) ⚠️ | Barnet | 1 |
| Forêt de Barnet (64) ⚠️ | Barnet | 1 |
| Forêt de Barnet (70) ⚠️ | Barnet | 1 |
| Parc de Barnet (15) ⚠️ | Barnet | 1 |
| Forêt de Barnet (74) ⚠️ | Barnet | 1 |
| Parc de Barnet (16) ⚠️ | Barnet | 1 |
| Forêt de Barnet (75) ⚠️ | Barnet | 1 |
| Bois de Barnet (13) ⚠️ | Barnet | 1 |
| Jubilee Wood ⚠️ | Kingston upon Thames | 1 |
| Maygrove Peace Park ⚠️ | Camden | 1 |
| Parc de Sutton (55) ⚠️ | Sutton | 1 |
| Parc de Sutton (59) ⚠️ | Sutton | 1 |
| Forêt de Barnet (81) ⚠️ | Barnet | 1 |
| Forêt de Barnet (89) ⚠️ | Barnet | 1 |
| Alder Wood (2) ⚠️ | Havering | 1 |
| Surrey Square Park ⚠️ | Southwark | 1 |
| Forêt de Barnet (97) ⚠️ | Barnet | 1 |
| Forêt de Barnet (104) ⚠️ | Barnet | 1 |
| Bois de Lambeth (7) ⚠️ | Lambeth | 1 |
| Owens Field ⚠️ | Islington | 1 |
| Bois de Islington (5) ⚠️ | Islington | 1 |
| Bois de Waltham Forest (22) ⚠️ | Waltham Forest | 1 |
| Sayes Court Park ⚠️ | Lewisham | 1 |
| Little Green ⚠️ | Richmond upon Thames | 1 |
| Parc de Wandsworth (11) ⚠️ | Wandsworth | 1 |
| Parc de Wandsworth (13) ⚠️ | Wandsworth | 1 |
| Parc de Lambeth (5) ⚠️ | Lambeth | 1 |
| Forêt de Havering (7) ⚠️ | Havering | 1 |
| Bois de Croydon (33) ⚠️ | Croydon | 1 |
| Bois de Croydon (40) ⚠️ | Croydon | 1 |
| Bois de Croydon (41) ⚠️ | Croydon | 1 |
| Bridgehouse Meadows ⚠️ | Lewisham | 1 |
| Millers Pond ⚠️ | Croydon | 1 |
| Bois de Bromley (79) ⚠️ | Bromley | 1 |
| Bois de Croydon (44) ⚠️ | Croydon | 1 |
| Parc de Southwark (14) ⚠️ | Southwark | 1 |
| Oakdale Play Area ⚠️ | Redbridge | 1 |
| Bois de Sutton (26) ⚠️ | Sutton | 1 |
| Bois de Sutton (28) ⚠️ | Sutton | 1 |
| New Barnet Reservoir ⚠️ | Barnet | 1 |
| Bois de Waltham Forest (26) ⚠️ | Waltham Forest | 1 |
| Jolly's Green ⚠️ | Tower Hamlets | 1 |
| Diamond Jubilee Gardens ⚠️ | Richmond upon Thames | 1 |
| Valley Road playing fields ⚠️ | Lambeth | 1 |
| Bois de Lewisham (19) ⚠️ | Lewisham | 1 |
| Bois de Lewisham (21) ⚠️ | Lewisham | 1 |
| Eltham Common ⚠️ | Greenwich | 1 |
| Forêt de Barnet (121) ⚠️ | Barnet | 1 |
| Bois de Haringey (23) ⚠️ | Haringey | 1 |
| Bois de Merton (36) ⚠️ | Merton | 1 |
| Bois de Croydon (46) ⚠️ | Merton | 1 |
| Bois de Croydon (47) ⚠️ | Croydon | 1 |
| Bois de Croydon (48) ⚠️ | Croydon | 1 |
| Bois de Croydon (50) ⚠️ | Croydon | 1 |
| Bois de Croydon (57) ⚠️ | Croydon | 1 |
| Bois de Croydon (64) ⚠️ | Croydon | 1 |
| Parc de Havering (7) ⚠️ | Havering | 1 |
| Bois de Haringey (28) ⚠️ | Haringey | 1 |
| Parc de Barking and Dagenham (22) ⚠️ | Barking and Dagenham | 1 |
| Bois de Havering (57) ⚠️ | Havering | 1 |
| Bois de Havering (59) ⚠️ | Havering | 1 |
| Forêt de Barnet (128) ⚠️ | Barnet | 1 |
| Coronation Gardens (2) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (13) ⚠️ | Wandsworth | 1 |
| Parc de Wandsworth (16) ⚠️ | Wandsworth | 1 |
| Oak Lane Open Space ⚠️ | Barnet | 1 |
| Forêt de Barnet (136) ⚠️ | Barnet | 1 |
| Reed Pond Walk Copse ⚠️ | Havering | 1 |
| Bois de Westminster (63) ⚠️ | Westminster | 1 |
| Forêt de Barnet (138) ⚠️ | Barnet | 1 |
| Forêt de Barnet (141) ⚠️ | Barnet | 1 |
| Forêt de Barnet (142) ⚠️ | Barnet | 1 |
| Forêt de Barnet (143) ⚠️ | Barnet | 1 |
| Halliwick Recreation Ground ⚠️ | Barnet | 1 |
| Forêt de Barnet (154) ⚠️ | Barnet | 1 |
| Forêt de Barnet (157) ⚠️ | Barnet | 1 |
| Forêt de Barnet (159) ⚠️ | Barnet | 1 |
| Bois de Hillingdon (63) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (64) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (68) ⚠️ | Hillingdon | 1 |
| Forêt de Barnet (187) ⚠️ | Barnet | 1 |
| Bois de Tower Hamlets (4) ⚠️ | Tower Hamlets | 1 |
| Forêt de Barnet (191) ⚠️ | Barnet | 1 |
| Bois de Hillingdon (71) ⚠️ | Hillingdon | 1 |
| Bois de Southwark (66) ⚠️ | Southwark | 1 |
| Bois de Merton (44) ⚠️ | Merton | 1 |
| Forêt de Tower Hamlets ⚠️ | Tower Hamlets | 1 |
| The Spinney ⚠️ | Barnet | 1 |
| Forêt de Enfield (14) ⚠️ | Enfield | 1 |
| Forêt de Enfield (16) ⚠️ | Enfield | 1 |
| Ragged Grove ⚠️ | Croydon | 1 |
| Bois de Croydon (73) ⚠️ | Croydon | 1 |
| Bois de Croydon (74) ⚠️ | Croydon | 1 |
| Bois de Croydon (78) ⚠️ | Croydon | 1 |
| Bois de Croydon (79) ⚠️ | Croydon | 1 |
| Bois de Southwark (70) ⚠️ | Southwark | 1 |
| Bois de Richmond upon Thames (46) ⚠️ | Richmond upon Thames | 1 |
| Warren Plantation ⚠️ | Richmond upon Thames | 1 |
| Bois de Kingston upon Thames (30) ⚠️ | Kingston upon Thames | 1 |
| Bois de Wandsworth (16) ⚠️ | Wandsworth | 1 |
| Bois de Merton (47) ⚠️ | Merton | 1 |
| Bois de Croydon (85) ⚠️ | Croydon | 1 |
| Bois de Croydon (91) ⚠️ | Croydon | 1 |
| Bois de Bexley (26) ⚠️ | Bexley | 1 |
| Bois de Greenwich (12) ⚠️ | Greenwich | 1 |
| Bois de Bexley (29) ⚠️ | Bexley | 1 |
| Bois de Hillingdon (72) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (26) ⚠️ | Hounslow | 1 |
| Bois de Hillingdon (74) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (78) ⚠️ | Hillingdon | 1 |
| Bois de Brent (14) ⚠️ | Brent | 1 |
| Lincoln Island ⚠️ | Redbridge | 1 |
| Bois de Redbridge (35) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (36) ⚠️ | Redbridge | 1 |
| Bois de Barking and Dagenham (6) ⚠️ | Barking and Dagenham | 1 |
| Bois de Barking and Dagenham (7) ⚠️ | Barking and Dagenham | 1 |
| Bois de Sutton (35) ⚠️ | Sutton | 1 |
| Cathall Green ⚠️ | Waltham Forest | 1 |
| Bois de Bromley (88) ⚠️ | Bromley | 1 |
| Bois de Bromley (92) ⚠️ | Bromley | 1 |
| Bois de Bromley (100) ⚠️ | Bromley | 1 |
| Bois de Bromley (102) ⚠️ | Bromley | 1 |
| Bois de Bromley (103) ⚠️ | Bromley | 1 |
| Elmers End Recreation Ground ⚠️ | Bromley | 1 |
| Parc de Tower Hamlets (37) ⚠️ | Tower Hamlets | 1 |
| Bois de Bromley (106) ⚠️ | Bromley | 1 |
| Bois de Bromley (110) ⚠️ | Bromley | 1 |
| Bois de Bromley (114) ⚠️ | Bromley | 1 |
| Bois de Bromley (115) ⚠️ | Bromley | 1 |
| Bois de Sutton (39) ⚠️ | Sutton | 1 |
| Manor House Grounds (Phoola Walla Park) ⚠️ | Ealing | 1 |
| Holly Road Garden ⚠️ | Richmond upon Thames | 1 |
| Parc de Ealing ⚠️ | Ealing | 1 |
| Bois de Bromley (124) ⚠️ | Bromley | 1 |
| Bois de Bromley (126) ⚠️ | Bromley | 1 |
| Bois de Bromley (129) ⚠️ | Bromley | 1 |
| Bois de Bromley (131) ⚠️ | Bromley | 1 |
| Bois de Bromley (136) ⚠️ | Bromley | 1 |
| Bois de Bromley (150) ⚠️ | Bromley | 1 |
| Bois de Bromley (151) ⚠️ | Bromley | 1 |
| Bois de Havering (65) ⚠️ | Havering | 1 |
| Forêt de Bromley ⚠️ | Bromley | 1 |
| Forêt de Bromley (4) ⚠️ | Bromley | 1 |
| Forêt de Bromley (8) ⚠️ | Bromley | 1 |
| Bois de Bromley (160) ⚠️ | Bromley | 1 |
| Forêt de Bromley (18) ⚠️ | Bromley | 1 |
| Bois de Bromley (164) ⚠️ | Bromley | 1 |
| Bois de Bromley (165) ⚠️ | Bromley | 1 |
| Bois de Bromley (166) ⚠️ | Bromley | 1 |
| Forêt de Barnet (204) ⚠️ | Barnet | 1 |
| Forêt de Barnet (209) ⚠️ | Barnet | 1 |
| Scratchwood Park (2) ⚠️ | Barnet | 1 |
| Forêt de Barnet (219) ⚠️ | Barnet | 1 |
| Forêt de Barnet (226) ⚠️ | Barnet | 1 |
| Forêt de Barnet (230) ⚠️ | Barnet | 1 |
| Forêt de Barnet (233) ⚠️ | Barnet | 1 |
| Forêt de Barnet (234) ⚠️ | Barnet | 1 |
| Forêt de Barnet (235) ⚠️ | Barnet | 1 |
| Jutsums Park ⚠️ | Havering | 1 |
| Forêt de Barnet (245) ⚠️ | Barnet | 1 |
| Bois de Barnet (21) ⚠️ | Barnet | 1 |
| Forêt de Barnet (247) ⚠️ | Barnet | 1 |
| Forêt de Barnet (249) ⚠️ | Barnet | 1 |
| Forêt de Barnet (255) ⚠️ | Barnet | 1 |
| Forêt de Barnet (256) ⚠️ | Barnet | 1 |
| Forêt de Barnet (273) ⚠️ | Barnet | 1 |
| Forêt de Barnet (275) ⚠️ | Barnet | 1 |
| Forêt de Barnet (277) ⚠️ | Barnet | 1 |
| Forêt de Barnet (286) ⚠️ | Barnet | 1 |
| Forêt de Barnet (288) ⚠️ | Barnet | 1 |
| Forêt de Barnet (293) ⚠️ | Barnet | 1 |
| Forêt de Barnet (294) ⚠️ | Barnet | 1 |
| Forêt de Barnet (295) ⚠️ | Barnet | 1 |
| Forêt de Barnet (296) ⚠️ | Barnet | 1 |
| Forêt de Barnet (297) ⚠️ | Barnet | 1 |
| Forêt de Barnet (304) ⚠️ | Barnet | 1 |
| Forêt de Barnet (313) ⚠️ | Barnet | 1 |
| Forêt de Barnet (315) ⚠️ | Barnet | 1 |
| Forêt de Barnet (316) ⚠️ | Barnet | 1 |
| Forêt de Barnet (318) ⚠️ | Barnet | 1 |
| Forêt de Barnet (325) ⚠️ | Barnet | 1 |
| Forêt de Barnet (331) ⚠️ | Barnet | 1 |
| Forêt de Barnet (347) ⚠️ | Barnet | 1 |
| Forêt de Barnet (360) ⚠️ | Barnet | 1 |
| Forêt de Barnet (364) ⚠️ | Barnet | 1 |
| Forêt de Barnet (366) ⚠️ | Barnet | 1 |
| Forêt de Barnet (371) ⚠️ | Barnet | 1 |
| Forêt de Barnet (373) ⚠️ | Barnet | 1 |
| Westway Garden ⚠️ | Kensington and Chelsea | 1 |
| Forêt de Barnet (376) ⚠️ | Barnet | 1 |
| Forêt de Barnet (426) ⚠️ | Barnet | 1 |
| Forêt de Barnet (435) ⚠️ | Barnet | 1 |
| Forêt de Barnet (436) ⚠️ | Barnet | 1 |
| Forêt de Barnet (447) ⚠️ | Barnet | 1 |
| Forêt de Barnet (460) ⚠️ | Barnet | 1 |
| Forêt de Barnet (471) ⚠️ | Barnet | 1 |
| Forêt de Barnet (543) ⚠️ | Barnet | 1 |
| Forêt de Barnet (609) ⚠️ | Barnet | 1 |
| Forêt de Barnet (623) ⚠️ | Barnet | 1 |
| Forêt de Barnet (672) ⚠️ | Barnet | 1 |
| Forêt de Barnet (674) ⚠️ | Barnet | 1 |
| Forêt de Barnet (680) ⚠️ | Barnet | 1 |
| Malcolm Park ⚠️ | Barnet | 1 |
| Forêt de Barnet (685) ⚠️ | Barnet | 1 |
| Forêt de Barnet (686) ⚠️ | Barnet | 1 |
| Forêt de Barnet (716) ⚠️ | Barnet | 1 |
| Bois de Barnet (31) ⚠️ | Barnet | 1 |
| Forêt de Barnet (732) ⚠️ | Barnet | 1 |
| Forêt de Barnet (733) ⚠️ | Barnet | 1 |
| Forêt de Barnet (734) ⚠️ | Barnet | 1 |
| Teck Plantation ⚠️ | Richmond upon Thames | 1 |
| Forêt de Barnet (764) ⚠️ | Barnet | 1 |
| Forêt de Barnet (780) ⚠️ | Barnet | 1 |
| Forêt de Barnet (782) ⚠️ | Barnet | 1 |
| Forêt de Barnet (810) ⚠️ | Barnet | 1 |
| Forêt de Barnet (814) ⚠️ | Barnet | 1 |
| Parc de Barnet (23) ⚠️ | Barnet | 1 |
| Bois de Croydon (96) ⚠️ | Croydon | 1 |
| Parc de Brent (8) ⚠️ | Brent | 1 |
| Parc de Greenwich (8) ⚠️ | Greenwich | 1 |
| King George's Field (2) ⚠️ | Greenwich | 1 |
| Bois de Croydon (99) ⚠️ | Croydon | 1 |
| Parc de Croydon (5) ⚠️ | Croydon | 1 |
| Wells Shaw ⚠️ | Croydon | 1 |
| Bois de Bromley (183) ⚠️ | Bromley | 1 |
| Bois de Richmond upon Thames (55) ⚠️ | Richmond upon Thames | 1 |
| Rowan Road Recreation Ground ⚠️ | Merton | 1 |
| Bois de Croydon (103) ⚠️ | Croydon | 1 |
| Bois de Croydon (107) ⚠️ | Croydon | 1 |
| Wapping Rose Gardens ⚠️ | Tower Hamlets | 1 |
| Parc de Richmond upon Thames (7) ⚠️ | Richmond upon Thames | 1 |
| Bois de Croydon (114) ⚠️ | Croydon | 1 |
| Parc de Croydon (6) ⚠️ | Croydon | 1 |
| Bois de Croydon (117) ⚠️ | Croydon | 1 |
| Bois de Bromley (185) ⚠️ | Bromley | 1 |
| Bois de Bromley (186) ⚠️ | Bromley | 1 |
| Bois de Bromley (188) ⚠️ | Bromley | 1 |
| Bois de Bromley (189) ⚠️ | Bromley | 1 |
| Bois de Waltham Forest (28) ⚠️ | Waltham Forest | 1 |
| Hook Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (192) ⚠️ | Bromley | 1 |
| Bois de Wandsworth (18) ⚠️ | Wandsworth | 1 |
| Bois de Croydon (126) ⚠️ | Croydon | 1 |
| Bois de Croydon (127) ⚠️ | Croydon | 1 |
| Bois de Croydon (129) ⚠️ | Croydon | 1 |
| Bois de Bromley (195) ⚠️ | Bromley | 1 |
| Bois de Merton (50) ⚠️ | Merton | 1 |
| Bois de Merton (53) ⚠️ | Merton | 1 |
| Bois de Merton (56) ⚠️ | Merton | 1 |
| Bois de Merton (57) ⚠️ | Merton | 1 |
| Bois de Merton (60) ⚠️ | Merton | 1 |
| Bois de Merton (62) ⚠️ | Merton | 1 |
| Parc de Islington (41) ⚠️ | Islington | 1 |
| Lordship Wood ⚠️ | Haringey | 1 |
| Jerry Reddins Shaw ⚠️ | Bromley | 1 |
| Bois de Croydon (131) ⚠️ | Croydon | 1 |
| Frith Wood ⚠️ | Croydon | 1 |
| Bois de Croydon (135) ⚠️ | Croydon | 1 |
| Bois de Croydon (140) ⚠️ | Croydon | 1 |
| Bois de Croydon (141) ⚠️ | Croydon | 1 |
| Bois de Croydon (142) ⚠️ | Croydon | 1 |
| Bois de Croydon (157) ⚠️ | Croydon | 1 |
| Bois de Croydon (161) ⚠️ | Croydon | 1 |
| Bois de Croydon (162) ⚠️ | Croydon | 1 |
| Waddon Ponds ⚠️ | Croydon | 1 |
| Bois de Ealing (11) ⚠️ | Ealing | 1 |
| Bois de Ealing (20) ⚠️ | Ealing | 1 |
| Bois de Ealing (23) ⚠️ | Ealing | 1 |
| Bois de Ealing (27) ⚠️ | Ealing | 1 |
| Bois de Ealing (28) ⚠️ | Ealing | 1 |
| Bridge Farm ⚠️ | Ealing | 1 |
| Parc de Ealing (4) ⚠️ | Ealing | 1 |
| Bois de Ealing (32) ⚠️ | Ealing | 1 |
| Bois de Ealing (38) ⚠️ | Ealing | 1 |
| Bois de Ealing (41) ⚠️ | Ealing | 1 |
| Bois de Ealing (42) ⚠️ | Ealing | 1 |
| Bois de Bromley (202) ⚠️ | Bromley | 1 |
| Bois de Bromley (203) ⚠️ | Bromley | 1 |
| Bois de Bromley (204) ⚠️ | Bromley | 1 |
| Bois de Ealing (46) ⚠️ | Ealing | 1 |
| Bois de Ealing (54) ⚠️ | Ealing | 1 |
| Parc de Ealing (8) ⚠️ | Ealing | 1 |
| Bois de Ealing (56) ⚠️ | Ealing | 1 |
| Bois de Ealing (61) ⚠️ | Ealing | 1 |
| Westerly Ware ⚠️ | Richmond upon Thames | 1 |
| Bois de Haringey (31) ⚠️ | Haringey | 1 |
| Bois de Bromley (211) ⚠️ | Bromley | 1 |
| Bois de Ealing (66) ⚠️ | Ealing | 1 |
| Bois de Ealing (68) ⚠️ | Ealing | 1 |
| Bois de Ealing (70) ⚠️ | Ealing | 1 |
| Bois de Ealing (74) ⚠️ | Ealing | 1 |
| Bois de Ealing (75) ⚠️ | Ealing | 1 |
| Cann Hall Park ⚠️ | Waltham Forest | 1 |
| Bois de Ealing (77) ⚠️ | Ealing | 1 |
| Bois de Ealing (81) ⚠️ | Ealing | 1 |
| Bois de Ealing (85) ⚠️ | Ealing | 1 |
| Brompton Park ⚠️ | Hammersmith and Fulham | 1 |
| Stevenage Park ⚠️ | Hammersmith and Fulham | 1 |
| Parc de Hillingdon (19) ⚠️ | Hillingdon | 1 |
| King George's Field (4) ⚠️ | Croydon | 1 |
| Bois de Croydon (171) ⚠️ | Croydon | 1 |
| St Paul's Park ⚠️ | Islington | 1 |
| Kirkdale Green ⚠️ | Lewisham | 1 |
| Bois de Hillingdon (86) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (87) ⚠️ | Hillingdon | 1 |
| Bois de Kingston upon Thames (34) ⚠️ | Kingston upon Thames | 1 |
| Elmwood Park ⚠️ | Brent | 1 |
| Bois de Brent (21) ⚠️ | Brent | 1 |
| Bois de Brent (25) ⚠️ | Brent | 1 |
| Bois de Brent (29) ⚠️ | Brent | 1 |
| Bois de Harrow (24) ⚠️ | Harrow | 1 |
| Oaken Shaw ⚠️ | Croydon | 1 |
| Parc de Lewisham (6) ⚠️ | Lewisham | 1 |
| Cranleigh Wood ⚠️ | Ealing | 1 |
| Parc de Croydon (7) ⚠️ | Croydon | 1 |
| Bois de Kingston upon Thames (35) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (36) ⚠️ | Kingston upon Thames | 1 |
| Parc de Newham (20) ⚠️ | Newham | 1 |
| Tile Kiln Lane Open Space ⚠️ | Enfield | 1 |
| Bois de Havering (75) ⚠️ | Havering | 1 |
| Bois de Croydon (185) ⚠️ | Croydon | 1 |
| Bois de Croydon (186) ⚠️ | Croydon | 1 |
| Bois de Ealing (96) ⚠️ | Ealing | 1 |
| Parc de Newham (21) ⚠️ | Newham | 1 |
| Bois de Havering (83) ⚠️ | Havering | 1 |
| Parc de Havering (11) ⚠️ | Havering | 1 |
| Bois de Havering (84) ⚠️ | Havering | 1 |
| Parc de Camden (3) ⚠️ | Camden | 1 |
| Clayponds Recreation Ground ⚠️ | Hounslow | 1 |
| Parc de Westminster (12) ⚠️ | Westminster | 1 |
| Bois de Havering (89) ⚠️ | Havering | 1 |
| Botanic Gardens ⚠️ | Hillingdon | 1 |
| Bois de Merton (73) ⚠️ | Merton | 1 |
| Parc de Bexley (5) ⚠️ | Bexley | 1 |
| Parc de Harrow (11) ⚠️ | Harrow | 1 |
| Bois de Haringey (35) ⚠️ | Haringey | 1 |
| Bois de Haringey (37) ⚠️ | Haringey | 1 |
| Bois de Haringey (38) ⚠️ | Haringey | 1 |
| Forêt de Hillingdon (16) ⚠️ | Hillingdon | 1 |
| Bois de Bexley (31) ⚠️ | Bexley | 1 |
| Bois de Bexley (32) ⚠️ | Bexley | 1 |
| Bois de Havering (95) ⚠️ | Havering | 1 |
| Bois de Croydon (190) ⚠️ | Croydon | 1 |
| Bois de Croydon (193) ⚠️ | Croydon | 1 |
| Pratts Bottom Village Green ⚠️ | Bromley | 1 |
| Bois de Redbridge (38) ⚠️ | Redbridge | 1 |
| Bois de Croydon (196) ⚠️ | Croydon | 1 |
| Bois de Bromley (213) ⚠️ | Bromley | 1 |
| Bois de Croydon (198) ⚠️ | Croydon | 1 |
| Parc de Brent (12) ⚠️ | Brent | 1 |
| Bois de Greenwich (21) ⚠️ | Greenwich | 1 |
| Parc de Croydon (9) ⚠️ | Croydon | 1 |
| Parc de Merton (23) ⚠️ | Merton | 1 |
| Bois de Greenwich (24) ⚠️ | Greenwich | 1 |
| Bois de Hounslow (28) ⚠️ | Hounslow | 1 |
| Bois de Hammersmith and Fulham (13) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Sutton (48) ⚠️ | Sutton | 1 |
| Bois de Croydon (213) ⚠️ | Croydon | 1 |
| Bois de Croydon (215) ⚠️ | Croydon | 1 |
| Bois de Croydon (216) ⚠️ | Croydon | 1 |
| Bois de Hackney (12) ⚠️ | Hackney | 1 |
| Bois de Hillingdon (88) ⚠️ | Hillingdon | 1 |
| Build Up Hackney ⚠️ | Hackney | 1 |
| Sumatra Road Open Space ⚠️ | Camden | 1 |
| Udney Hall Gardens ⚠️ | Richmond upon Thames | 1 |
| Bois de Croydon (221) ⚠️ | Croydon | 1 |
| Dovecote Gardens ⚠️ | Richmond upon Thames | 1 |
| Forêt de Hillingdon (18) ⚠️ | Hillingdon | 1 |
| Forêt de Hillingdon (19) ⚠️ | Hillingdon | 1 |
| Watts Common Open Space ⚠️ | Hillingdon | 1 |
| Forêt de Hillingdon (21) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (99) ⚠️ | Hillingdon | 1 |
| Holland Garden ⚠️ | Merton | 1 |
| Bois de Richmond upon Thames (60) ⚠️ | Richmond upon Thames | 1 |
| Hollickwood Park ⚠️ | Haringey | 1 |
| Bois de Haringey (40) ⚠️ | Haringey | 1 |
| Forêt de Harrow (10) ⚠️ | Harrow | 1 |
| Bois de Harrow (34) ⚠️ | Harrow | 1 |
| Bois de Harrow (35) ⚠️ | Harrow | 1 |
| Bois de Westminster (69) ⚠️ | Westminster | 1 |
| Devonshire Road Nature Reserve ⚠️ | Lewisham | 1 |
| Fishponds Park (2) ⚠️ | Kingston upon Thames | 1 |
| Bois de Wandsworth (27) ⚠️ | Wandsworth | 1 |
| Bois de Lewisham (28) ⚠️ | Lewisham | 1 |
| Bois de Wandsworth (29) ⚠️ | Wandsworth | 1 |
| Bishop's Meadow ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hillingdon (105) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (107) ⚠️ | Hillingdon | 1 |
| Bois de Croydon (227) ⚠️ | Croydon | 1 |
| Bois de Bromley (227) ⚠️ | Bromley | 1 |
| Bois de Croydon (228) ⚠️ | Croydon | 1 |
| Bois de Croydon (229) ⚠️ | Croydon | 1 |
| Bois de Bromley (228) ⚠️ | Bromley | 1 |
| Bois de Lambeth (18) ⚠️ | Lambeth | 1 |
| Forêt de Barnet (828) ⚠️ | Barnet | 1 |
| Forêt de Barnet (829) ⚠️ | Barnet | 1 |
| Bois de Kingston upon Thames (40) ⚠️ | Kingston upon Thames | 1 |
| Bois de Enfield (98) ⚠️ | Enfield | 1 |
| Bois de Enfield (99) ⚠️ | Enfield | 1 |
| Bois de Enfield (103) ⚠️ | Enfield | 1 |
| Bois de Enfield (105) ⚠️ | Enfield | 1 |
| Wyck Gardens ⚠️ | Lambeth | 1 |
| Riverside Park ⚠️ | Enfield | 1 |
| Mile Long Plantation ⚠️ | Havering | 1 |
| Parc de Tower Hamlets (45) ⚠️ | Tower Hamlets | 1 |
| Forêt de Havering (18) ⚠️ | Havering | 1 |
| Forêt de Havering (22) ⚠️ | Havering | 1 |
| Forêt de Havering (23) ⚠️ | Havering | 1 |
| Forêt de Havering (24) ⚠️ | Havering | 1 |
| Forêt de Havering (25) ⚠️ | Havering | 1 |
| Forêt de Havering (26) ⚠️ | Havering | 1 |
| Forêt de Havering (27) ⚠️ | Havering | 1 |
| Bois de Hounslow (30) ⚠️ | Hounslow | 1 |
| Forêt de Havering (36) ⚠️ | Havering | 1 |
| Bois de Hounslow (32) ⚠️ | Hounslow | 1 |
| Bois de Croydon (234) ⚠️ | Croydon | 1 |
| Bois de Bromley (233) ⚠️ | Bromley | 1 |
| Bois de Bromley (234) ⚠️ | Bromley | 1 |
| Bois de Bromley (240) ⚠️ | Bromley | 1 |
| Bois de Bromley (246) ⚠️ | Bromley | 1 |
| Bois de Croydon (236) ⚠️ | Croydon | 1 |
| Forêt de Havering (37) ⚠️ | Havering | 1 |
| Parc de Islington (43) ⚠️ | Islington | 1 |
| Parc de Bexley (6) ⚠️ | Bexley | 1 |
| Montpelier Park Woodland ⚠️ | Ealing | 1 |
| Bois de Wandsworth (31) ⚠️ | Wandsworth | 1 |
| Parc de Richmond upon Thames (10) ⚠️ | Richmond upon Thames | 1 |
| Bois de Newham (24) ⚠️ | Newham | 1 |
| Northern Lagoon ⚠️ | Newham | 1 |
| Bois de Newham (28) ⚠️ | Newham | 1 |
| Bois de Newham (29) ⚠️ | Newham | 1 |
| Bois de Merton (76) ⚠️ | Merton | 1 |
| Bois de Kingston upon Thames (46) ⚠️ | Kingston upon Thames | 1 |
| Bois de Merton (77) ⚠️ | Merton | 1 |
| Parc de Bromley (7) ⚠️ | Bromley | 1 |
| Bois de Tower Hamlets (12) ⚠️ | Tower Hamlets | 1 |
| Park Road Green ⚠️ | Hillingdon | 1 |
| Forêt de Waltham Forest (6) ⚠️ | Waltham Forest | 1 |
| Bois de Hounslow (36) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (38) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (39) ⚠️ | Hounslow | 1 |
| Broomfield Hill Wood ⚠️ | Richmond upon Thames | 1 |
| Bois de Ealing (106) ⚠️ | Ealing | 1 |
| Bois de Hounslow (40) ⚠️ | Hounslow | 1 |
| Bois de Ealing (107) ⚠️ | Ealing | 1 |
| Bois de Ealing (109) ⚠️ | Ealing | 1 |
| Bois de Redbridge (42) ⚠️ | Redbridge | 1 |
| Parc de Kingston upon Thames (9) ⚠️ | Kingston upon Thames | 1 |
| Bois de Ealing (115) ⚠️ | Ealing | 1 |
| Bois de Ealing (116) ⚠️ | Ealing | 1 |
| Bois de Ealing (117) ⚠️ | Ealing | 1 |
| Parc de Greenwich (12) ⚠️ | Greenwich | 1 |
| Canal Park ⚠️ | Tower Hamlets | 1 |
| Bois de Wandsworth (36) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (41) ⚠️ | Wandsworth | 1 |
| Bois de Brent (37) ⚠️ | Brent | 1 |
| Bois de Havering (122) ⚠️ | Havering | 1 |
| Bois de Havering (124) ⚠️ | Havering | 1 |
| All Saints Church ⚠️ | Tower Hamlets | 1 |
| Bois de Havering (127) ⚠️ | Havering | 1 |
| Forêt de Enfield (30) ⚠️ | Enfield | 1 |
| Rockliffe Gardens ⚠️ | Greenwich | 1 |
| The Fortification ⚠️ | Redbridge | 1 |
| Bois de Redbridge (43) ⚠️ | Redbridge | 1 |
| Bois de Croydon (239) ⚠️ | Croydon | 1 |
| Broomhill Common ⚠️ | Bromley | 1 |
| Bois de Croydon (241) ⚠️ | Croydon | 1 |
| Bois de Croydon (243) ⚠️ | Croydon | 1 |
| Castlehaven Community Park ⚠️ | Camden | 1 |
| Bois de Richmond upon Thames (71) ⚠️ | Richmond upon Thames | 1 |
| Lewis Cubitt Park ⚠️ | Camden | 1 |
| Bois de Havering (131) ⚠️ | Havering | 1 |
| Bois de Havering (134) ⚠️ | Havering | 1 |
| Bois de Croydon (244) ⚠️ | Croydon | 1 |
| Parc de Greenwich (14) ⚠️ | Greenwich | 1 |
| Bois de Havering (141) ⚠️ | Havering | 1 |
| Bois de Havering (142) ⚠️ | Havering | 1 |
| Parc de Havering (15) ⚠️ | Havering | 1 |
| Forty Tree Green ⚠️ | Westminster | 1 |
| Cody Dock ⚠️ | Newham | 1 |
| Parc de Redbridge (5) ⚠️ | Redbridge | 1 |
| Violet Hill Park ⚠️ | Westminster | 1 |
| Potters Fields Park ⚠️ | Southwark | 1 |
| Bois de Sutton (54) ⚠️ | Sutton | 1 |
| Bois de Haringey (54) ⚠️ | Haringey | 1 |
| Bois de Wandsworth (44) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (45) ⚠️ | Wandsworth | 1 |
| Bois de Waltham Forest (54) ⚠️ | Waltham Forest | 1 |
| Bois de Wandsworth (52) ⚠️ | Wandsworth | 1 |
| Bois de Waltham Forest (65) ⚠️ | Waltham Forest | 1 |
| Parc de Camden (5) ⚠️ | Camden | 1 |
| Bois de Merton (84) ⚠️ | Merton | 1 |
| Bois de Richmond upon Thames (77) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (78) ⚠️ | Richmond upon Thames | 1 |
| Bois de Wandsworth (55) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (56) ⚠️ | Wandsworth | 1 |
| Hook Leisure Gardens ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (55) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (60) ⚠️ | Kingston upon Thames | 1 |
| Merritt Gardens Park ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (65) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (68) ⚠️ | Kingston upon Thames | 1 |
| Evelyn Green ⚠️ | Lewisham | 1 |
| Bois de Sutton (57) ⚠️ | Sutton | 1 |
| Bois de Enfield (124) ⚠️ | Enfield | 1 |
| Bois de Wandsworth (58) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (60) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (62) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (73) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (77) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (83) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (89) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (93) ⚠️ | Wandsworth | 1 |
| Forêt de Wandsworth (2) ⚠️ | Wandsworth | 1 |
| Berrylands Park ⚠️ | Kingston upon Thames | 1 |
| Terrace Gardens (2) ⚠️ | Richmond upon Thames | 1 |
| Bois de Enfield (128) ⚠️ | Enfield | 1 |
| Bois de Hillingdon (115) ⚠️ | Hillingdon | 1 |
| Moseshill Shaw ⚠️ | Croydon | 1 |
| Bois de Barnet (38) ⚠️ | Barnet | 1 |
| Bois de Westminster (74) ⚠️ | Westminster | 1 |
| St. John's Wood Church Grounds ⚠️ | Westminster | 1 |
| Bois de Waltham Forest (69) ⚠️ | Waltham Forest | 1 |
| Bois de Richmond upon Thames (82) ⚠️ | Richmond upon Thames | 1 |
| Bois de Enfield (131) ⚠️ | Enfield | 1 |
| Bois de Lewisham (34) ⚠️ | Lewisham | 1 |
| Bois de Greenwich (33) ⚠️ | Greenwich | 1 |
| Bois de Lambeth (29) ⚠️ | Lambeth | 1 |
| Bois de Croydon (249) ⚠️ | Croydon | 1 |
| Bois de Croydon (252) ⚠️ | Croydon | 1 |
| Bois de Havering (156) ⚠️ | Havering | 1 |
| Pinewood ⚠️ | Havering | 1 |
| Flightway Wood ⚠️ | Havering | 1 |
| Bois de Ealing (126) ⚠️ | Ealing | 1 |
| Bois de Waltham Forest (84) ⚠️ | Waltham Forest | 1 |
| Bois de Hillingdon (121) ⚠️ | Hillingdon | 1 |
| Parc de Greenwich (18) ⚠️ | Greenwich | 1 |
| Bois de Tower Hamlets (15) ⚠️ | Tower Hamlets | 1 |
| Folly Lane Playground ⚠️ | Waltham Forest | 1 |
| Bois de Kingston upon Thames (78) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (85) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (87) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (115) ⚠️ | Kingston upon Thames | 1 |
| Parc de Enfield (22) ⚠️ | Enfield | 1 |
| Marvels Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (252) ⚠️ | Bromley | 1 |
| Bois de Bexley (41) ⚠️ | Bexley | 1 |
| Bois de Bromley (253) ⚠️ | Bromley | 1 |
| Forêt de Greenwich (3) ⚠️ | Greenwich | 1 |
| Parc de Lewisham (12) ⚠️ | Lewisham | 1 |
| Bois de Southwark (79) ⚠️ | Southwark | 1 |
| Bois de Enfield (136) ⚠️ | Enfield | 1 |
| Bois de Enfield (137) ⚠️ | Enfield | 1 |
| Bois de Hillingdon (124) ⚠️ | Hillingdon | 1 |
| Bois de Waltham Forest (95) ⚠️ | Waltham Forest | 1 |
| Bois de Enfield (139) ⚠️ | — | 1 |
| Vicarage Gardens ⚠️ | Wandsworth | 1 |
| Parc de Barnet (26) ⚠️ | Barnet | 1 |
| Tooting Gardens ⚠️ | Wandsworth | 1 |
| Bois de Bromley (256) ⚠️ | Bromley | 1 |
| Parc de Waltham Forest (23) ⚠️ | Waltham Forest | 1 |
| Parc de Newham (23) ⚠️ | Newham | 1 |
| Chalkhill Park ⚠️ | Brent | 1 |
| Bois de Waltham Forest (109) ⚠️ | Waltham Forest | 1 |
| Parc de Hillingdon (25) ⚠️ | Hillingdon | 1 |
| Kitchener Park ⚠️ | Waltham Forest | 1 |
| The Wood ⚠️ | Kingston upon Thames | 1 |
| Milton Court ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (44) ⚠️ | Hounslow | 1 |
| Finchley Memorial Hospital Communal Space ⚠️ | Barnet | 1 |
| Bois de Barnet (43) ⚠️ | Barnet | 1 |
| Bois de Sutton (63) ⚠️ | Sutton | 1 |
| Bois de Sutton (64) ⚠️ | Sutton | 1 |
| Bois de Sutton (65) ⚠️ | Sutton | 1 |
| Bois de Hounslow (45) ⚠️ | Hounslow | 1 |
| Royal Wharf Gardens ⚠️ | Newham | 1 |
| Parc de Islington (44) ⚠️ | Islington | 1 |
| Hayes Common ⚠️ | Bromley | 1 |
| Charlottenburg Park ⚠️ | Lewisham | 1 |
| Bois de Harrow (36) ⚠️ | Harrow | 1 |
| Bois de Harrow (37) ⚠️ | Harrow | 1 |
| Bois de Harrow (38) ⚠️ | Harrow | 1 |
| Bois de Barnet (46) ⚠️ | Barnet | 1 |
| Bois de Barnet (47) ⚠️ | Barnet | 1 |
| Bois de Harrow (42) ⚠️ | Harrow | 1 |
| Bois de Harrow (48) ⚠️ | Harrow | 1 |
| Bois de Harrow (49) ⚠️ | Harrow | 1 |
| Bois de Barnet (54) ⚠️ | Barnet | 1 |
| Bois de Sutton (68) ⚠️ | Sutton | 1 |
| Bois de Enfield (142) ⚠️ | Enfield | 1 |
| Bois de Richmond upon Thames (89) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (98) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (112) ⚠️ | Richmond upon Thames | 1 |
| Watercress Park ⚠️ | Sutton | 1 |
| Lennox Estate Green ⚠️ | Wandsworth | 1 |
| Bois de Havering (164) ⚠️ | Havering | 1 |
| Woodgate Avenue Playground ⚠️ | Kingston upon Thames | 1 |
| Bois de Greenwich (34) ⚠️ | Greenwich | 1 |
| Armada Green Park ⚠️ | Newham | 1 |
| Kings Park Play Area ⚠️ | Havering | 1 |
| Forêt de Croydon (4) ⚠️ | Croydon | 1 |
| Bois de Hillingdon (125) ⚠️ | Hillingdon | 1 |
| Woodcote Village Green ⚠️ | Croydon | 1 |
| Parc de Westminster (17) ⚠️ | Westminster | 1 |
| Parc de Westminster (18) ⚠️ | Westminster | 1 |
| Loughborough Park ⚠️ | Lambeth | 1 |
| Bois de Merton (95) ⚠️ | Merton | 1 |
| Parc de Sutton (76) ⚠️ | Sutton | 1 |
| Bois de Sutton (72) ⚠️ | Sutton | 1 |
| Watermans Park ⚠️ | Hounslow | 1 |
| Parc de Southwark (22) ⚠️ | Southwark | 1 |
| Bois de Barnet (55) ⚠️ | Barnet | 1 |
| Bois de Richmond upon Thames (121) ⚠️ | Richmond upon Thames | 1 |
| Bois de Barnet (57) ⚠️ | Barnet | 1 |
| Bois de Barnet (66) ⚠️ | Barnet | 1 |
| Bois de Sutton (76) ⚠️ | Sutton | 1 |
| Bois de Sutton (78) ⚠️ | Sutton | 1 |
| Chiddingfold ⚠️ | Barnet | 1 |
| George Hill Open Space ⚠️ | Merton | 1 |
| Bois de Sutton (80) ⚠️ | Sutton | 1 |
| Bois de Sutton (83) ⚠️ | Sutton | 1 |
| Bois de Hounslow (55) ⚠️ | Hounslow | 1 |
| Historic Orchard ⚠️ | Hounslow | 1 |
| Bois de Hounslow (58) ⚠️ | Hounslow | 1 |
| Bourne Spring Wood ⚠️ | Bexley | 1 |
| Bois de Sutton (84) ⚠️ | Sutton | 1 |
| Parc de Merton (32) ⚠️ | Merton | 1 |
| Bois de Merton (97) ⚠️ | Merton | 1 |
| Bois de Merton (98) ⚠️ | Merton | 1 |
| Bois de Merton (102) ⚠️ | Merton | 1 |
| Bois de Westminster (76) ⚠️ | Westminster | 1 |
| Patrick Park ⚠️ | Barking and Dagenham | 1 |
| Bois de Haringey (61) ⚠️ | Haringey | 1 |
| Bois de Greenwich (39) ⚠️ | Greenwich | 1 |
| Bois de Bexley (56) ⚠️ | Bexley | 1 |
| Bois de Bexley (58) ⚠️ | Bexley | 1 |
| Bois de Bexley (62) ⚠️ | Bexley | 1 |
| Bois de Bexley (68) ⚠️ | Bexley | 1 |
| Bois de Bexley (69) ⚠️ | Bexley | 1 |
| Black Clump ⚠️ | Bexley | 1 |
| Birch Wood (2) ⚠️ | Bromley | 1 |
| Walk Wood ⚠️ | Bromley | 1 |
| Bois de Redbridge (65) ⚠️ | Redbridge | 1 |
| Bois de Bromley (265) ⚠️ | Bromley | 1 |
| Bois de Bexley (79) ⚠️ | Bexley | 1 |
| Bois de Bexley (82) ⚠️ | Bexley | 1 |
| Bois de Bromley (272) ⚠️ | Bromley | 1 |
| Child's Wood ⚠️ | Bromley | 1 |
| Parkland Walk Local Nature Reserve ⚠️ | Haringey | 1 |
| Bois de Barnet (70) ⚠️ | Barnet | 1 |
| Bois de Lewisham (42) ⚠️ | Lewisham | 1 |
| Bois de Bromley (285) ⚠️ | Bromley | 1 |
| Bois de Bromley (286) ⚠️ | Bromley | 1 |
| Bois de Bromley (288) ⚠️ | Bromley | 1 |
| Bois de Croydon (263) ⚠️ | Croydon | 1 |
| Bois de Croydon (264) ⚠️ | Croydon | 1 |
| Bois de Haringey (69) ⚠️ | Haringey | 1 |
| Bois de Enfield (147) ⚠️ | Enfield | 1 |
| Bois de Haringey (70) ⚠️ | Haringey | 1 |
| Bois de Enfield (150) ⚠️ | Enfield | 1 |
| Bois de Enfield (153) ⚠️ | Enfield | 1 |
| Parc de Hackney (9) ⚠️ | Hackney | 1 |
| Bois de Brent (40) ⚠️ | Brent | 1 |
| Bois de Bexley (93) ⚠️ | Bexley | 1 |
| Bois de Bexley (97) ⚠️ | Bexley | 1 |
| Gilmore Estate open space ⚠️ | Lewisham | 1 |
| Bois de Lambeth (35) ⚠️ | Lambeth | 1 |
| Bois de Greenwich (45) ⚠️ | Greenwich | 1 |
| Bois de Bexley (101) ⚠️ | Bexley | 1 |
| Streatham Vale Park ⚠️ | Lambeth | 1 |
| Bois de Croydon (273) ⚠️ | Croydon | 1 |
| Bois de Croydon (274) ⚠️ | Croydon | 1 |
| Peter Pan's Park ⚠️ | Lewisham | 1 |
| Bois de Redbridge (66) ⚠️ | Redbridge | 1 |
| Forêt de Redbridge (7) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (67) ⚠️ | Redbridge | 1 |
| Forêt de Redbridge (9) ⚠️ | Redbridge | 1 |
| Bois de Richmond upon Thames (129) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (130) ⚠️ | Richmond upon Thames | 1 |
| Malan Square ⚠️ | Havering | 1 |
| Bois de Havering (226) ⚠️ | Havering | 1 |
| Bois de Richmond upon Thames (138) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (133) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (299) ⚠️ | Bromley | 1 |
| Bois de Brent (41) ⚠️ | Brent | 1 |
| Bois de Brent (42) ⚠️ | Brent | 1 |
| Bois de Bromley (311) ⚠️ | Bromley | 1 |
| Rowberry Mead ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Croydon (279) ⚠️ | Croydon | 1 |
| Parc de Barnet (29) ⚠️ | Barnet | 1 |
| Bois de Bromley (318) ⚠️ | Bromley | 1 |
| Bois de Bromley (320) ⚠️ | Bromley | 1 |
| Bois de Hackney (35) ⚠️ | Hackney | 1 |
| Bois de Bromley (324) ⚠️ | Bromley | 1 |
| Bois de Richmond upon Thames (151) ⚠️ | Richmond upon Thames | 1 |
| Parc de Kingston upon Thames (15) ⚠️ | Kingston upon Thames | 1 |
| Bois de Richmond upon Thames (156) ⚠️ | Richmond upon Thames | 1 |
| Bois de Lewisham (53) ⚠️ | Lewisham | 1 |
| Creekmouth Open Space ⚠️ | Barking and Dagenham | 1 |
| Bois de Bromley (332) ⚠️ | Bromley | 1 |
| Twickenham Green ⚠️ | Richmond upon Thames | 1 |
| McAndrew's Recreation Ground ⚠️ | Bromley | 1 |
| Bois de Bromley (334) ⚠️ | Bromley | 1 |
| Bois de Bromley (338) ⚠️ | Bromley | 1 |
| Bois de Bromley (345) ⚠️ | Bromley | 1 |
| Bois de Bromley (355) ⚠️ | Bromley | 1 |
| Bois de Bromley (365) ⚠️ | Bromley | 1 |
| Bois de Bromley (369) ⚠️ | Bromley | 1 |
| Bois de Bromley (370) ⚠️ | Bromley | 1 |
| Bois de Bromley (383) ⚠️ | Bromley | 1 |
| Bois de Bromley (386) ⚠️ | Bromley | 1 |
| Bois de Bromley (390) ⚠️ | Bromley | 1 |
| Bois de Bromley (391) ⚠️ | Bromley | 1 |
| Bois de Bromley (393) ⚠️ | Bromley | 1 |
| Bois de Bromley (399) ⚠️ | Bromley | 1 |
| Bois de Bromley (401) ⚠️ | Bromley | 1 |
| Chapman's Green ⚠️ | Haringey | 1 |
| Bois de Bromley (414) ⚠️ | Bromley | 1 |
| Bois de Bromley (416) ⚠️ | Bromley | 1 |
| Bois de Merton (105) ⚠️ | Merton | 1 |
| Southern Park ⚠️ | Greenwich | 1 |
| Bois de Bromley (431) ⚠️ | Bromley | 1 |
| Bois de Bromley (443) ⚠️ | Bromley | 1 |
| Bois de Bromley (446) ⚠️ | Bromley | 1 |
| Bois de Bromley (455) ⚠️ | Bromley | 1 |
| Bois de Bromley (458) ⚠️ | Bromley | 1 |
| Bois de Richmond upon Thames (163) ⚠️ | Richmond upon Thames | 1 |
| Bois de Bromley (475) ⚠️ | Bromley | 1 |
| Hazel Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (484) ⚠️ | Bromley | 1 |
| Bois de Croydon (284) ⚠️ | Bromley | 1 |
| Parc de Merton (45) ⚠️ | Merton | 1 |
| Bois de Merton (113) ⚠️ | Merton | 1 |
| Bois de Merton (120) ⚠️ | Merton | 1 |
| St Mary's Glebe ⚠️ | Merton | 1 |
| Parc de Greenwich (20) ⚠️ | Greenwich | 1 |
| Douglas House Meadow ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (167) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (172) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (177) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (178) ⚠️ | Richmond upon Thames | 1 |
| Bois de Bromley (488) ⚠️ | Bromley | 1 |
| Bois de Tower Hamlets (22) ⚠️ | Tower Hamlets | 1 |
| Bois de Richmond upon Thames (190) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (201) ⚠️ | Richmond upon Thames | 1 |
| Jackass Shaw ⚠️ | Bromley | 1 |
| Willifield Green ⚠️ | Barnet | 1 |
| Parc de Newham (26) ⚠️ | Newham | 1 |
| Tump 53 Nature Reserve ⚠️ | Greenwich | 1 |
| Stocker's Lake Local Nature Reserve ⚠️ | Hillingdon | 1 |
| Bois de Richmond upon Thames (204) ⚠️ | Richmond upon Thames | 1 |
| Bois de Bromley (501) ⚠️ | Bromley | 1 |
| Parc de Bromley (14) ⚠️ | Bromley | 1 |
| Hollydale Recreation Grounds ⚠️ | Bromley | 1 |
| Bois de Greenwich (47) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (50) ⚠️ | Greenwich | 1 |
| Bois de Bromley (506) ⚠️ | Bromley | 1 |
| Bois de Merton (124) ⚠️ | Merton | 1 |
| Bois de Lambeth (37) ⚠️ | Lambeth | 1 |
| Bois de Bromley (508) ⚠️ | Bromley | 1 |
| Parc de Lambeth (30) ⚠️ | Lambeth | 1 |
| Bois de Bromley (512) ⚠️ | Bromley | 1 |
| Parc de Haringey (19) ⚠️ | Haringey | 1 |
| Parc de Havering (23) ⚠️ | Havering | 1 |
| Parc de Kingston upon Thames (18) ⚠️ | Kingston upon Thames | 1 |
| Bois de Enfield (161) ⚠️ | Enfield | 1 |
| Bois de Kingston upon Thames (143) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (144) ⚠️ | Kingston upon Thames | 1 |
| Bois de Newham (39) ⚠️ | Newham | 1 |
| Bois de Harrow (54) ⚠️ | Harrow | 1 |
| Bois de Harrow (56) ⚠️ | Harrow | 1 |
| Bois de Havering (306) ⚠️ | Havering | 1 |
| Bois de Havering (309) ⚠️ | Havering | 1 |
| The Cedars ⚠️ | Harrow | 1 |
| Bois de Richmond upon Thames (209) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (212) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (215) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (217) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (220) ⚠️ | Richmond upon Thames | 1 |
| Bois de Enfield (165) ⚠️ | Enfield | 1 |
| Bois de Havering (313) ⚠️ | Havering | 1 |
| Bois de Hammersmith and Fulham (15) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Southwark (83) ⚠️ | Southwark | 1 |
| Bois de Southwark (84) ⚠️ | Southwark | 1 |
| Newyears Green Covert ⚠️ | Hillingdon | 1 |
| Bois de Bromley (516) ⚠️ | Bromley | 1 |
| Bois de Bromley (518) ⚠️ | Bromley | 1 |
| Butts Farm Estate Park ⚠️ | Hounslow | 1 |
| Bois de Hounslow (69) ⚠️ | Hounslow | 1 |
| Bois de Lewisham (108) ⚠️ | Lewisham | 1 |
| Bois de Merton (129) ⚠️ | Merton | 1 |
| Parc de Wandsworth (56) ⚠️ | Wandsworth | 1 |
| Parc de Wandsworth (57) ⚠️ | Wandsworth | 1 |
| Bois de Bexley (104) ⚠️ | Bexley | 1 |
| Parc de Hillingdon (31) ⚠️ | Hillingdon | 1 |
| Mayflower Park (2) ⚠️ | Southwark | 1 |
| Bois de Bexley (106) ⚠️ | Bexley | 1 |
| Parc de Kingston upon Thames (24) ⚠️ | Kingston upon Thames | 1 |
| Bois de Richmond upon Thames (229) ⚠️ | Richmond upon Thames | 1 |
| Bois de Bexley (107) ⚠️ | Bexley | 1 |
| Bois de Merton (133) ⚠️ | Merton | 1 |
| Bois de Havering (336) ⚠️ | Havering | 1 |
| Parc de Havering (24) ⚠️ | Havering | 1 |
| Bois de Enfield (168) ⚠️ | Enfield | 1 |
| Parc de Merton (54) ⚠️ | Merton | 1 |
| Parc de Tower Hamlets (76) ⚠️ | Tower Hamlets | 1 |
| Bois de Merton (143) ⚠️ | Merton | 1 |
| Bois de Merton (146) ⚠️ | Merton | 1 |
| Bois de Bromley (526) ⚠️ | Bromley | 1 |
| Parc de Westminster (27) ⚠️ | Westminster | 1 |
| Bois de Wandsworth (115) ⚠️ | Wandsworth | 1 |
| Bois de Merton (147) ⚠️ | Merton | 1 |
| Bois de Kingston upon Thames (152) ⚠️ | Kingston upon Thames | 1 |
| Bois de Merton (148) ⚠️ | Merton | 1 |
| Bois de Kingston upon Thames (157) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (158) ⚠️ | Kingston upon Thames | 1 |
| Bois de Greenwich (53) ⚠️ | Greenwich | 1 |
| Bois de Merton (153) ⚠️ | Merton | 1 |
| Bois de Merton (155) ⚠️ | Merton | 1 |
| Bois de Merton (159) ⚠️ | Merton | 1 |
| Bois de Merton (165) ⚠️ | Merton | 1 |
| Bois de Croydon (287) ⚠️ | Croydon | 1 |
| Bois de Camden (17) ⚠️ | Camden | 1 |
| Bois de Lewisham (116) ⚠️ | Lewisham | 1 |
| Bois de Merton (168) ⚠️ | Merton | 1 |
| Bois de Richmond upon Thames (239) ⚠️ | Richmond upon Thames | 1 |
| Bois de Merton (174) ⚠️ | Merton | 1 |
| Bois de Bromley (534) ⚠️ | Bromley | 1 |
| Forêt de Havering (42) ⚠️ | Havering | 1 |
| Forêt de Havering (44) ⚠️ | Havering | 1 |
| Forêt de Havering (45) ⚠️ | Havering | 1 |
| Bois de Bromley (536) ⚠️ | Bromley | 1 |
| Parc de Bromley (21) ⚠️ | Bromley | 1 |
| Parc de Bromley (22) ⚠️ | Bromley | 1 |
| Southwood ⚠️ | Kingston upon Thames | 1 |
| Angel Walk ⚠️ | Enfield | 1 |
| Half Moon Plantation ⚠️ | Richmond upon Thames | 1 |
| Bois de Kingston upon Thames (174) ⚠️ | Kingston upon Thames | 1 |
| Rowan Park informal recreation area ⚠️ | Merton | 1 |
| Parc de Croydon (19) ⚠️ | Croydon | 1 |
| Bois de Havering (347) ⚠️ | Havering | 1 |
| Bois de Kingston upon Thames (181) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (182) ⚠️ | Kingston upon Thames | 1 |
| Abbey Wood ⚠️ | Havering | 1 |
| Bois de Southwark (87) ⚠️ | Southwark | 1 |
| Bois de Richmond upon Thames (249) ⚠️ | Richmond upon Thames | 1 |
| Forêt de Hounslow ⚠️ | Hounslow | 1 |
| Bois de Sutton (89) ⚠️ | Sutton | 1 |
| Bois de Ealing (135) ⚠️ | Ealing | 1 |
| Forêt de Kingston upon Thames ⚠️ | Kingston upon Thames | 1 |
| Bois de Bexley (110) ⚠️ | Bexley | 1 |
| Bois de Lambeth (49) ⚠️ | Lambeth | 1 |
| Westcombe Woodlands ⚠️ | Greenwich | 1 |
| Bois de Havering (349) ⚠️ | Havering | 1 |
| Bois de Havering (350) ⚠️ | Havering | 1 |
| Bois de Havering (351) ⚠️ | Havering | 1 |
| Bois de Havering (353) ⚠️ | Havering | 1 |
| Bois de Croydon (290) ⚠️ | Croydon | 1 |
| Bois de Croydon (295) ⚠️ | Croydon | 1 |
| Bois de Hounslow (72) ⚠️ | Hounslow | 1 |
| Crossway Green ⚠️ | Hillingdon | 1 |
| Bois de Enfield (169) ⚠️ | Enfield | 1 |
| Bois de Merton (194) ⚠️ | Merton | 1 |
| Bois de Enfield (170) ⚠️ | Enfield | 1 |
| Bois de Greenwich (54) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (55) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (56) ⚠️ | Greenwich | 1 |
| Bois de Hounslow (73) ⚠️ | Hounslow | 1 |
| Bois de Lewisham (134) ⚠️ | Lewisham | 1 |
| Bois de Hillingdon (147) ⚠️ | Hillingdon | 1 |
| Forêt de Hillingdon (24) ⚠️ | Hillingdon | 1 |
| Forêt de Havering (51) ⚠️ | Havering | 1 |
| Bois de Bexley (113) ⚠️ | Bexley | 1 |
| Parc de Lambeth (34) ⚠️ | Lambeth | 1 |
| Oakmore Gardens ⚠️ | Bromley | 1 |
| Bois de Kingston upon Thames (195) ⚠️ | Kingston upon Thames | 1 |
| Bois de Richmond upon Thames (250) ⚠️ | Richmond upon Thames | 1 |
| Bois de Wandsworth (128) ⚠️ | Wandsworth | 1 |
| Parc de Tower Hamlets (77) ⚠️ | Tower Hamlets | 1 |
| Parc de Wandsworth (67) ⚠️ | Wandsworth | 1 |
| Bois de Waltham Forest (127) ⚠️ | Waltham Forest | 1 |
| Parc de Newham (28) ⚠️ | Newham | 1 |
| Ham Creek Wood ⚠️ | Newham | 1 |
| Bois de Redbridge (83) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (84) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (90) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (95) ⚠️ | Redbridge | 1 |
| Bois de Havering (357) ⚠️ | Havering | 1 |
| Bois de Croydon (301) ⚠️ | Croydon | 1 |
| Bois de Havering (363) ⚠️ | Havering | 1 |
| Bois de Greenwich (60) ⚠️ | Greenwich | 1 |
| Bois de Waltham Forest (128) ⚠️ | Waltham Forest | 1 |
| Bois de Haringey (76) ⚠️ | Haringey | 1 |
| Bois de Newham (51) ⚠️ | Newham | 1 |
| Bois de Barking and Dagenham (30) ⚠️ | Barking and Dagenham | 1 |
| Bois de Newham (53) ⚠️ | Newham | 1 |
| Bois de Richmond upon Thames (257) ⚠️ | Richmond upon Thames | 1 |
| Forêt de Enfield (33) ⚠️ | Enfield | 1 |
| Beech Mount ⚠️ | Camden | 1 |
| Bois de Kingston upon Thames (198) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (200) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (201) ⚠️ | Kingston upon Thames | 1 |
| Bois de Merton (212) ⚠️ | Merton | 1 |
| Norwood Green ⚠️ | Ealing | 1 |
| Bois de Camden (18) ⚠️ | Camden | 1 |
| Bois de Camden (20) ⚠️ | Camden | 1 |
| Bois de Greenwich (61) ⚠️ | Greenwich | 1 |
| Bois de Enfield (178) ⚠️ | Enfield | 1 |
| Bois de Bromley (545) ⚠️ | Bromley | 1 |
| Bois de Kingston upon Thames (204) ⚠️ | Kingston upon Thames | 1 |
| Bois de Enfield (179) ⚠️ | Enfield | 1 |
| Bois de Bexley (119) ⚠️ | Bexley | 1 |
| Bois de Newham (56) ⚠️ | Newham | 1 |
| Frithwood Park ⚠️ | Hillingdon | 1 |
| Bois de Lewisham (148) ⚠️ | Lewisham | 1 |
| Parc de Hillingdon (35) ⚠️ | Hillingdon | 1 |
| Bois de Newham (93) ⚠️ | Newham | 1 |
| Bois de Kingston upon Thames (207) ⚠️ | Kingston upon Thames | 1 |
| Bois de Hillingdon (159) ⚠️ | Hillingdon | 1 |
| Bois de Harrow (64) ⚠️ | Harrow | 1 |
| Bois de Kingston upon Thames (218) ⚠️ | Kingston upon Thames | 1 |
| Bois de Haringey (78) ⚠️ | Haringey | 1 |
| Bois de Westminster (80) ⚠️ | Westminster | 1 |
| Bois de Richmond upon Thames (281) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (282) ⚠️ | Richmond upon Thames | 1 |
| Bois de Westminster (82) ⚠️ | Westminster | 1 |
| Bois de Haringey (82) ⚠️ | Haringey | 1 |
| Bois de Lambeth (55) ⚠️ | Lambeth | 1 |
| Knights Gardens ⚠️ | Hillingdon | 1 |
| Bois de Croydon (307) ⚠️ | Croydon | 1 |
| Bois de Bexley (136) ⚠️ | Bexley | 1 |
| Forêt de Ealing (8) ⚠️ | Ealing | 1 |
| Forêt de Ealing (9) ⚠️ | Ealing | 1 |
| Bois de Hillingdon (164) ⚠️ | Hillingdon | 1 |
| Bois de Newham (104) ⚠️ | Newham | 1 |
| Bois de Newham (108) ⚠️ | Newham | 1 |
| Bois de Bexley (145) ⚠️ | Bexley | 1 |
| Bois de Hillingdon (165) ⚠️ | Hillingdon | 1 |
| Bois de Wandsworth (134) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (135) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (136) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (138) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (144) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (147) ⚠️ | Wandsworth | 1 |
| Bois de Wandsworth (169) ⚠️ | Wandsworth | 1 |
| Bois de Westminster (83) ⚠️ | Westminster | 1 |
| Parc de Redbridge (18) ⚠️ | Redbridge | 1 |
| Bois de Bexley (150) ⚠️ | Bexley | 1 |
| Bois de Wandsworth (176) ⚠️ | Wandsworth | 1 |
| Parc de Lewisham (19) ⚠️ | Lewisham | 1 |
| Bois de Tower Hamlets (51) ⚠️ | Tower Hamlets | 1 |
| Bois de Barnet (82) ⚠️ | Barnet | 1 |
| Bastable Green ⚠️ | Barking and Dagenham | 1 |
| Bois de Tower Hamlets (54) ⚠️ | Tower Hamlets | 1 |
| Bois de Tower Hamlets (60) ⚠️ | Tower Hamlets | 1 |
| Bois de Tower Hamlets (61) ⚠️ | Tower Hamlets | 1 |
| Bois de Tower Hamlets (62) ⚠️ | Hackney | 1 |
| Bois de Richmond upon Thames (288) ⚠️ | Richmond upon Thames | 1 |
| Bois de Havering (370) ⚠️ | Havering | 1 |
| Bois de Hounslow (86) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (318) ⚠️ | Richmond upon Thames | 1 |
| Parc de Richmond upon Thames (21) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (321) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (322) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (327) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (328) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (338) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (348) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (375) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (92) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (97) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (411) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (451) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (452) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (481) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (484) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (485) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (488) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (490) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (504) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (512) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (513) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (514) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (528) ⚠️ | Richmond upon Thames | 1 |
| Bois de Kingston upon Thames (224) ⚠️ | Kingston upon Thames | 1 |
| Crane Park - Willow Way ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (549) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (559) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (568) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (589) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (134) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (139) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (613) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (215) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (146) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (620) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (628) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (629) ⚠️ | Richmond upon Thames | 1 |
| Orleans House Gardens ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (647) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (655) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (181) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (686) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (695) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (708) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (713) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (740) ⚠️ | Richmond upon Thames | 1 |
| Grove Gardens ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (758) ⚠️ | Richmond upon Thames | 1 |
| Parc de Merton (67) ⚠️ | Merton | 1 |
| Jolly Farmers Open Space ⚠️ | Bexley | 1 |
| Bois de Richmond upon Thames (802) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (809) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (185) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (187) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (839) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (217) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (218) ⚠️ | Hillingdon | 1 |
| Bois de Richmond upon Thames (858) ⚠️ | Richmond upon Thames | 1 |
| Bois de Brent (45) ⚠️ | Brent | 1 |
| Bois de Bromley (548) ⚠️ | Bromley | 1 |
| Bois de Bromley (549) ⚠️ | Bromley | 1 |
| Bois de Bromley (553) ⚠️ | Bromley | 1 |
| Bois de Newham (119) ⚠️ | Newham | 1 |
| Bois de Richmond upon Thames (863) ⚠️ | Richmond upon Thames | 1 |
| Bois de Westminster (88) ⚠️ | Westminster | 1 |
| Bois de Hillingdon (231) ⚠️ | Hillingdon | 1 |
| Bois de Haringey (90) ⚠️ | Haringey | 1 |
| Bois de Croydon (309) ⚠️ | Croydon | 1 |
| Cooks Wood ⚠️ | Hillingdon | 1 |
| Bois de Richmond upon Thames (874) ⚠️ | Richmond upon Thames | 1 |
| Bois de Newham (144) ⚠️ | Newham | 1 |
| Bois de Hillingdon (233) ⚠️ | Hillingdon | 1 |
| Bois de Havering (399) ⚠️ | Havering | 1 |
| Bois de Tower Hamlets (64) ⚠️ | Tower Hamlets | 1 |
| Eythorne Park ⚠️ | Lambeth | 1 |
| Bois de Hillingdon (244) ⚠️ | Hillingdon | 1 |
| Bois de Camden (26) ⚠️ | Camden | 1 |
| Bois de Redbridge (124) ⚠️ | Redbridge | 1 |
| Bois de Southwark (91) ⚠️ | Southwark | 1 |
| Bois de Hillingdon (260) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (261) ⚠️ | Hillingdon | 1 |
| Bois de Enfield (191) ⚠️ | Enfield | 1 |
| Forêt de Hillingdon (55) ⚠️ | Hillingdon | 1 |
| Parc de Richmond upon Thames (27) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (291) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (334) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (558) ⚠️ | Bromley | 1 |
| Bois de Hillingdon (335) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (336) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (339) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (354) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (356) ⚠️ | Hillingdon | 1 |
| Bois de Richmond upon Thames (890) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (360) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (366) ⚠️ | Hillingdon | 1 |
| Bois de Hammersmith and Fulham (20) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hammersmith and Fulham (23) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Bromley (563) ⚠️ | Bromley | 1 |
| Bois de Hammersmith and Fulham (25) ⚠️ | Hammersmith and Fulham | 1 |
| Dews Farm Sand Pits ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (384) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (566) ⚠️ | Bromley | 1 |
| Bois de Hillingdon (388) ⚠️ | Hillingdon | 1 |
| Bois de Barnet (88) ⚠️ | Barnet | 1 |
| Bois de Hammersmith and Fulham (33) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hillingdon (391) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (392) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (397) ⚠️ | Hillingdon | 1 |
| Bois de Greenwich (68) ⚠️ | Greenwich | 1 |
| Bois de Hillingdon (406) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (408) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (415) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (419) ⚠️ | Hillingdon | 1 |
| Barnet Countryside Centre ⚠️ | Barnet | 1 |
| Yeading Brook at Warren Park ⚠️ | Hillingdon | 1 |
| Warrren Park ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (425) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (426) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (430) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (431) ⚠️ | Hillingdon | 1 |
| Church Hill Wood ⚠️ | Bromley | 1 |
| Bois de Richmond upon Thames (901) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (905) ⚠️ | Richmond upon Thames | 1 |
| Eskdale Open space ⚠️ | Ealing | 1 |
| Bois de Greenwich (69) ⚠️ | Greenwich | 1 |
| Tommy's Park ⚠️ | Southwark | 1 |
| Bois de Bromley (570) ⚠️ | Bromley | 1 |
| Bois de Newham (153) ⚠️ | Newham | 1 |
| Bois de Newham (157) ⚠️ | Newham | 1 |
| Bois de Richmond upon Thames (929) ⚠️ | Richmond upon Thames | 1 |
| Bois de Richmond upon Thames (930) ⚠️ | Richmond upon Thames | 1 |
| Bois de Waltham Forest (133) ⚠️ | Waltham Forest | 1 |
| Bois de Harrow (68) ⚠️ | Harrow | 1 |
| Bois de Haringey (91) ⚠️ | Haringey | 1 |
| Bois de Lambeth (74) ⚠️ | Lambeth | 1 |
| The Rookery (2) ⚠️ | Lambeth | 1 |
| Bois de Hillingdon (456) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (457) ⚠️ | Hillingdon | 1 |
| Bois de Bexley (156) ⚠️ | Bexley | 1 |
| Unigate Wood (2) ⚠️ | Lambeth | 1 |
| Hollyoak Wood ⚠️ | Bexley | 1 |
| Bois de Richmond upon Thames (943) ⚠️ | Richmond upon Thames | 1 |
| Parc de Newham (31) ⚠️ | Newham | 1 |
| Bois de Greenwich (74) ⚠️ | Greenwich | 1 |
| Bois de Merton (224) ⚠️ | Merton | 1 |
| Bois de Merton (225) ⚠️ | Merton | 1 |
| Bois de Merton (227) ⚠️ | Merton | 1 |
| Bois de Hillingdon (464) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (573) ⚠️ | Bromley | 1 |
| Bois de Redbridge (126) ⚠️ | Redbridge | 1 |
| Bois de Bromley (579) ⚠️ | Bromley | 1 |
| Bois de Hillingdon (468) ⚠️ | Hillingdon | 1 |
| Parc de Tower Hamlets (89) ⚠️ | Tower Hamlets | 1 |
| Bois de Hillingdon (469) ⚠️ | Hillingdon | 1 |
| Bois de Sutton (97) ⚠️ | Sutton | 1 |
| Bois de Hillingdon (475) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (476) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (491) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (503) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (504) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (505) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (506) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (508) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (511) ⚠️ | Hillingdon | 1 |
| Frays Island ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (517) ⚠️ | Hillingdon | 1 |
| Parc de Sutton (85) ⚠️ | Sutton | 1 |
| Bois de Kensington and Chelsea (38) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hounslow (191) ⚠️ | Hounslow | 1 |
| Alexandra Road Park ⚠️ | Camden | 1 |
| Forêt de Hounslow (4) ⚠️ | Hounslow | 1 |
| Bois de Hounslow (194) ⚠️ | Hounslow | 1 |
| Bois de Lewisham (152) ⚠️ | Lewisham | 1 |
| Bois de Bexley (172) ⚠️ | Bexley | 1 |
| Bois de Bexley (173) ⚠️ | Bexley | 1 |
| Bois de Bexley (174) ⚠️ | Bexley | 1 |
| Bois de Greenwich (78) ⚠️ | Greenwich | 1 |
| Bois de Ealing (167) ⚠️ | Ealing | 1 |
| Parc de Hammersmith and Fulham (13) ⚠️ | Hammersmith and Fulham | 1 |
| Exhibition Park ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hillingdon (527) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (529) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (531) ⚠️ | Hillingdon | 1 |
| Canal Walk (2) ⚠️ | Waltham Forest | 1 |
| Bois de Bexley (178) ⚠️ | Bexley | 1 |
| Bois de Greenwich (81) ⚠️ | Greenwich | 1 |
| Rush Common Woodland Walk (2) ⚠️ | Lambeth | 1 |
| Bois de Bexley (185) ⚠️ | Bexley | 1 |
| Bois de Newham (166) ⚠️ | Newham | 1 |
| Parc de Newham (32) ⚠️ | Newham | 1 |
| Bois de Hillingdon (538) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (539) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (544) ⚠️ | Hillingdon | 1 |
| Mint Street Park ⚠️ | Southwark | 1 |
| Compton Gardens ⚠️ | Tower Hamlets | 1 |
| Bois de Hounslow (195) ⚠️ | Hounslow | 1 |
| West Norwood Health & Leisure Centre Grounds ⚠️ | Lambeth | 1 |
| Bois de Hounslow (215) ⚠️ | Hounslow | 1 |
| Parc de Bexley (21) ⚠️ | Bexley | 1 |
| Bois de Bexley (192) ⚠️ | Bexley | 1 |
| Parc de Bexley (22) ⚠️ | Bexley | 1 |
| Bois de Camden (30) ⚠️ | Camden | 1 |
| Northgate Park ⚠️ | Barking and Dagenham | 1 |
| Chelsfield Green ⚠️ | Bromley | 1 |
| Bois de Greenwich (93) ⚠️ | Greenwich | 1 |
| Parc de Sutton (86) ⚠️ | Sutton | 1 |
| Bois de Greenwich (94) ⚠️ | Greenwich | 1 |
| Bois de Haringey (109) ⚠️ | Haringey | 1 |
| Bois de Waltham Forest (137) ⚠️ | Waltham Forest | 1 |
| Hoblands Wood ⚠️ | Bromley | 1 |
| Partridge Shaw ⚠️ | Bromley | 1 |
| Bois de Greenwich (106) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (108) ⚠️ | Greenwich | 1 |
| Bois de Enfield (212) ⚠️ | Enfield | 1 |
| Bois de Waltham Forest (138) ⚠️ | Waltham Forest | 1 |
| Bois de Waltham Forest (143) ⚠️ | Waltham Forest | 1 |
| Bois de Waltham Forest (145) ⚠️ | Waltham Forest | 1 |
| Bois de Waltham Forest (146) ⚠️ | Waltham Forest | 1 |
| Bois de Haringey (126) ⚠️ | Haringey | 1 |
| Bois de Barnet (96) ⚠️ | Barnet | 1 |
| Altash Gardens ⚠️ | Greenwich | 1 |
| Bois de Lewisham (166) ⚠️ | Lewisham | 1 |
| Bois de Bromley (585) ⚠️ | Bromley | 1 |
| Bois de Bromley (586) ⚠️ | Bromley | 1 |
| Perry Street Shaw ⚠️ | Bromley | 1 |
| Bois de Bromley (596) ⚠️ | Bromley | 1 |
| Bois de Bromley (600) ⚠️ | Bromley | 1 |
| Bois de Bromley (609) ⚠️ | Bromley | 1 |
| Bois de Greenwich (132) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (133) ⚠️ | Greenwich | 1 |
| Bois de Barnet (99) ⚠️ | Barnet | 1 |
| Bois de Barnet (101) ⚠️ | Barnet | 1 |
| Bois de Bexley (203) ⚠️ | Bexley | 1 |
| Bois de Greenwich (142) ⚠️ | Greenwich | 1 |
| Bois de Bromley (627) ⚠️ | Bromley | 1 |
| Young Alders ⚠️ | Bromley | 1 |
| Bois de Barnet (102) ⚠️ | Barnet | 1 |
| Bois de Bexley (212) ⚠️ | Bexley | 1 |
| Parc de Bexley (23) ⚠️ | Bexley | 1 |
| Bois de Bromley (657) ⚠️ | Bromley | 1 |
| Blackbrook Wood ⚠️ | Bromley | 1 |
| Sydney Shaw ⚠️ | Bromley | 1 |
| Little Thrift ⚠️ | Bromley | 1 |
| Towncourt Wood ⚠️ | Bromley | 1 |
| Bois de Bromley (667) ⚠️ | Bromley | 1 |
| Bois de Harrow (71) ⚠️ | — | 1 |
| Bois de Harrow (74) ⚠️ | Harrow | 1 |
| Bois de Croydon (332) ⚠️ | Croydon | 1 |
| Bois de Croydon (334) ⚠️ | Croydon | 1 |
| Bois de Croydon (336) ⚠️ | Croydon | 1 |
| Bois de Croydon (340) ⚠️ | Croydon | 1 |
| Bois de Croydon (341) ⚠️ | Croydon | 1 |
| Bois de Hillingdon (547) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (549) ⚠️ | Hillingdon | 1 |
| Bois de Greenwich (169) ⚠️ | Greenwich | 1 |
| Forêt de Barnet (855) ⚠️ | Barnet | 1 |
| Bois de Hillingdon (552) ⚠️ | Hillingdon | 1 |
| Barnardo's Village Green ⚠️ | Redbridge | 1 |
| Bois de Redbridge (132) ⚠️ | Redbridge | 1 |
| Craneford Way Wild Park ⚠️ | Richmond upon Thames | 1 |
| Bois de Bexley (232) ⚠️ | Bexley | 1 |
| Bois de Hillingdon (555) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (558) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (560) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (561) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (226) ⚠️ | Hounslow | 1 |
| Bois de Havering (410) ⚠️ | Havering | 1 |
| Memorial Woodland ⚠️ | Havering | 1 |
| Bois de Havering (415) ⚠️ | Havering | 1 |
| Bois de Newham (172) ⚠️ | Newham | 1 |
| Bois de Newham (174) ⚠️ | Newham | 1 |
| Bois de Newham (176) ⚠️ | Newham | 1 |
| Bois de Havering (417) ⚠️ | Havering | 1 |
| Bois de Westminster (95) ⚠️ | Westminster | 1 |
| Bois de Westminster (96) ⚠️ | Westminster | 1 |
| Bois de Newham (189) ⚠️ | Newham | 1 |
| Bois de Hammersmith and Fulham (37) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hammersmith and Fulham (38) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hammersmith and Fulham (43) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Hounslow (237) ⚠️ | Hounslow | 1 |
| Bois de Croydon (345) ⚠️ | Croydon | 1 |
| Bois de Sutton (100) ⚠️ | Sutton | 1 |
| Bois de Havering (422) ⚠️ | Havering | 1 |
| Bois de Havering (423) ⚠️ | Havering | 1 |
| Bois de Havering (425) ⚠️ | Havering | 1 |
| Bois de Havering (427) ⚠️ | Havering | 1 |
| Bois de Havering (434) ⚠️ | Havering | 1 |
| Bois de Havering (435) ⚠️ | Havering | 1 |
| Bois de Havering (436) ⚠️ | Havering | 1 |
| Bois de Havering (437) ⚠️ | Havering | 1 |
| Bois de Havering (440) ⚠️ | Havering | 1 |
| Bois de Newham (195) ⚠️ | Newham | 1 |
| Bois de Havering (459) ⚠️ | Havering | 1 |
| Bois de Havering (465) ⚠️ | Havering | 1 |
| Bois de Enfield (217) ⚠️ | Enfield | 1 |
| Bois de Enfield (218) ⚠️ | Enfield | 1 |
| Bois de Bexley (237) ⚠️ | Bexley | 1 |
| Bois de Richmond upon Thames (951) ⚠️ | Richmond upon Thames | 1 |
| Bois de Croydon (346) ⚠️ | Croydon | 1 |
| Bois de Hounslow (240) ⚠️ | Hounslow | 1 |
| Bois de Bromley (699) ⚠️ | Bromley | 1 |
| Bois de Bromley (702) ⚠️ | Bromley | 1 |
| Bois de Lewisham (197) ⚠️ | Lewisham | 1 |
| Bois de Bromley (703) ⚠️ | Bromley | 1 |
| Bois de Bromley (704) ⚠️ | Bromley | 1 |
| Bois de Bromley (705) ⚠️ | Bromley | 1 |
| Bois de Barking and Dagenham (53) ⚠️ | Barking and Dagenham | 1 |
| Bois de Kingston upon Thames (260) ⚠️ | Kingston upon Thames | 1 |
| Saint Mary's Garden ⚠️ | Greenwich | 1 |
| Bois de Croydon (365) ⚠️ | Croydon | 1 |
| Bois de Barnet (116) ⚠️ | Barnet | 1 |
| Bois de Barnet (119) ⚠️ | Barnet | 1 |
| Bois de Greenwich (180) ⚠️ | Greenwich | 1 |
| Bois de Havering (477) ⚠️ | Havering | 1 |
| Parc de Barking and Dagenham (33) ⚠️ | Barking and Dagenham | 1 |
| Bois de Tower Hamlets (74) ⚠️ | Tower Hamlets | 1 |
| Parc de Greenwich (31) ⚠️ | Greenwich | 1 |
| Bois de Barnet (127) ⚠️ | Barnet | 1 |
| Bois de Westminster (98) ⚠️ | Camden | 1 |
| Bois de Hammersmith and Fulham (44) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Enfield (220) ⚠️ | Enfield | 1 |
| Bois de Bromley (720) ⚠️ | Bromley | 1 |
| Bois de Bromley (722) ⚠️ | Bromley | 1 |
| Bois de Ealing (174) ⚠️ | Ealing | 1 |
| Bois de Ealing (176) ⚠️ | Ealing | 1 |
| Forêt de Havering (65) ⚠️ | Havering | 1 |
| Forêt de Lambeth (5) ⚠️ | Lambeth | 1 |
| Bois de Havering (485) ⚠️ | Havering | 1 |
| Bois de Havering (487) ⚠️ | Havering | 1 |
| Bois de Havering (493) ⚠️ | Havering | 1 |
| Bois de Havering (497) ⚠️ | Havering | 1 |
| Bois de Havering (498) ⚠️ | Havering | 1 |
| Bois de Havering (499) ⚠️ | Havering | 1 |
| Bois de Greenwich (184) ⚠️ | Greenwich | 1 |
| Bois de Newham (209) ⚠️ | Newham | 1 |
| Forêt de Havering (68) ⚠️ | Havering | 1 |
| Forêt de Havering (70) ⚠️ | Havering | 1 |
| Forêt de Havering (74) ⚠️ | Havering | 1 |
| Forêt de Havering (75) ⚠️ | Havering | 1 |
| Forêt de Havering (78) ⚠️ | Havering | 1 |
| Bois de Havering (504) ⚠️ | Havering | 1 |
| Cheyne Walk (2) ⚠️ | Enfield | 1 |
| Bois de Greenwich (190) ⚠️ | Greenwich | 1 |
| Exploratory Park Brent Cross ⚠️ | Barnet | 1 |
| Parc de Bexley (24) ⚠️ | Bexley | 1 |
| Parc de Greenwich (33) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (197) ⚠️ | Greenwich | 1 |
| Bois de Barnet (137) ⚠️ | Barnet | 1 |
| Bois de Redbridge (144) ⚠️ | Redbridge | 1 |
| Bois de Ealing (178) ⚠️ | Ealing | 1 |
| Bois de Greenwich (201) ⚠️ | Greenwich | 1 |
| Bois de Hillingdon (576) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (577) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (261) ⚠️ | Hounslow | 1 |
| Bois de Enfield (227) ⚠️ | Enfield | 1 |
| Bois de Enfield (244) ⚠️ | Enfield | 1 |
| Bois de Redbridge (150) ⚠️ | Redbridge | 1 |
| Bois de Bromley (727) ⚠️ | Bromley | 1 |
| Bois de Bromley (731) ⚠️ | Bromley | 1 |
| Bois de Bromley (732) ⚠️ | Bromley | 1 |
| Bois de Camden (37) ⚠️ | Camden | 1 |
| Bois de Hillingdon (580) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (263) ⚠️ | Hounslow | 1 |
| Bois de Hillingdon (586) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (266) ⚠️ | Hounslow | 1 |
| Bois de Hillingdon (591) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (738) ⚠️ | Bromley | 1 |
| Parc de Barking and Dagenham (36) ⚠️ | Barking and Dagenham | 1 |
| Bois de Brent (48) ⚠️ | Brent | 1 |
| Bois de Hillingdon (597) ⚠️ | Hillingdon | 1 |
| Bois de Merton (233) ⚠️ | Merton | 1 |
| Bois de Haringey (142) ⚠️ | Haringey | 1 |
| Bois de Haringey (144) ⚠️ | Haringey | 1 |
| Forêt de Lewisham (6) ⚠️ | Lewisham | 1 |
| Bois de Harrow (82) ⚠️ | Harrow | 1 |
| Hornsey Park ⚠️ | Haringey | 1 |
| Bois de Hounslow (267) ⚠️ | Hounslow | 1 |
| Forêt de Hounslow (13) ⚠️ | Hounslow | 1 |
| Bois de Hillingdon (598) ⚠️ | Hillingdon | 1 |
| Bois de Havering (510) ⚠️ | Havering | 1 |
| Bois de Havering (513) ⚠️ | Havering | 1 |
| Bois de Wandsworth (184) ⚠️ | Wandsworth | 1 |
| Parc de Haringey (29) ⚠️ | Haringey | 1 |
| Bois de Waltham Forest (167) ⚠️ | Waltham Forest | 1 |
| Bois de Waltham Forest (172) ⚠️ | Waltham Forest | 1 |
| Bois de Enfield (260) ⚠️ | Enfield | 1 |
| Bois de Enfield (263) ⚠️ | Enfield | 1 |
| Bois de Enfield (269) ⚠️ | Enfield | 1 |
| Bois de Enfield (270) ⚠️ | Enfield | 1 |
| Bois de Enfield (274) ⚠️ | Enfield | 1 |
| Bois de Enfield (276) ⚠️ | Enfield | 1 |
| Bois de Enfield (279) ⚠️ | Enfield | 1 |
| Bois de Barnet (162) ⚠️ | Barnet | 1 |
| Bois de Waltham Forest (175) ⚠️ | Waltham Forest | 1 |
| Bois de Enfield (284) ⚠️ | Enfield | 1 |
| Bois de Lambeth (77) ⚠️ | Lambeth | 1 |
| Bois de Camden (45) ⚠️ | Camden | 1 |
| Forêt de Ealing (36) ⚠️ | Ealing | 1 |
| Bois de Newham (218) ⚠️ | Newham | 1 |
| Bois de Bromley (745) ⚠️ | Bromley | 1 |
| Bois de Havering (526) ⚠️ | Havering | 1 |
| Bois de Havering (542) ⚠️ | Havering | 1 |
| Bois de Bexley (252) ⚠️ | Bexley | 1 |
| Hill Grove ⚠️ | Bexley | 1 |
| Eastcote Gardens ⚠️ | Bexley | 1 |
| Bois de Havering (561) ⚠️ | Havering | 1 |
| Bois de Havering (562) ⚠️ | Havering | 1 |
| Bois de Harrow (85) ⚠️ | Harrow | 1 |
| Bois de Havering (567) ⚠️ | Havering | 1 |
| Bois de Bexley (263) ⚠️ | Bexley | 1 |
| Bois de Waltham Forest (180) ⚠️ | Waltham Forest | 1 |
| Bois de Havering (568) ⚠️ | Havering | 1 |
| Bois de Havering (569) ⚠️ | Havering | 1 |
| Bois de Newham (220) ⚠️ | Newham | 1 |
| Bois de Harrow (86) ⚠️ | Harrow | 1 |
| Bois de Hounslow (278) ⚠️ | Hounslow | 1 |
| Bois de Ealing (182) ⚠️ | Ealing | 1 |
| Bois de Hammersmith and Fulham (46) ⚠️ | Hammersmith and Fulham | 1 |
| Bois de Bexley (270) ⚠️ | Bexley | 1 |
| Bois de Kingston upon Thames (262) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (271) ⚠️ | Kingston upon Thames | 1 |
| Parc de Brent (23) ⚠️ | Brent | 1 |
| Bois de Hillingdon (610) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (761) ⚠️ | Bromley | 1 |
| Bois de Bromley (763) ⚠️ | Bromley | 1 |
| Bois de Bromley (765) ⚠️ | Bromley | 1 |
| Bois de Havering (574) ⚠️ | Havering | 1 |
| Bois de Kingston upon Thames (274) ⚠️ | Kingston upon Thames | 1 |
| Parc de Hillingdon (49) ⚠️ | Hillingdon | 1 |
| Bois de Hounslow (294) ⚠️ | Hounslow | 1 |
| Bois de Barking and Dagenham (71) ⚠️ | Barking and Dagenham | 1 |
| Bois de Barking and Dagenham (74) ⚠️ | Barking and Dagenham | 1 |
| Bois de Westminster (106) ⚠️ | Westminster | 1 |
| Raisins Hill Open Space ⚠️ | Hillingdon | 1 |
| Bois de Newham (224) ⚠️ | Newham | 1 |
| Bois de Barnet (168) ⚠️ | Barnet | 1 |
| Bois de Barnet (169) ⚠️ | Barnet | 1 |
| Bois de Bromley (796) ⚠️ | Bromley | 1 |
| Broadstreet Green ⚠️ | Bromley | 1 |
| Bois de Lewisham (312) ⚠️ | Lewisham | 1 |
| Burnt Gorse ⚠️ | Bromley | 1 |
| Chapman's Heath ⚠️ | Bromley | 1 |
| Bois de Hillingdon (627) ⚠️ | Hillingdon | 1 |
| Forêt de Barking and Dagenham ⚠️ | Barking and Dagenham | 1 |
| Bois de Barnet (175) ⚠️ | Barnet | 1 |
| Bois de Enfield (302) ⚠️ | Enfield | 1 |
| Bois de Enfield (305) ⚠️ | Enfield | 1 |
| Bois de Greenwich (285) ⚠️ | Greenwich | 1 |
| Bois de Hounslow (297) ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (961) ⚠️ | Richmond upon Thames | 1 |
| Bois de Bromley (819) ⚠️ | Bromley | 1 |
| Bois de Hillingdon (632) ⚠️ | Hillingdon | 1 |
| Parc de Hillingdon (50) ⚠️ | Hillingdon | 1 |
| Forêt de Bromley (30) ⚠️ | Bromley | 1 |
| Bois de Redbridge (187) ⚠️ | Redbridge | 1 |
| Bois de Hillingdon (633) ⚠️ | Hillingdon | 1 |
| Raveners Spring ⚠️ | Hillingdon | 1 |
| Highbones ⚠️ | Hillingdon | 1 |
| Bois de Enfield (314) ⚠️ | Enfield | 1 |
| Bois de Bexley (304) ⚠️ | Bexley | 1 |
| Bois de Bexley (305) ⚠️ | Bexley | 1 |
| Bois de Hillingdon (643) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (645) ⚠️ | Hillingdon | 1 |
| Bois de Bexley (312) ⚠️ | Bexley | 1 |
| Bois de Bexley (318) ⚠️ | Bexley | 1 |
| Hatch End Riverside Park ⚠️ | Harrow | 1 |
| Rainsborough Avenue Embankments ⚠️ | Lewisham | 1 |
| Bois de Enfield (316) ⚠️ | Enfield | 1 |
| Bois de Enfield (322) ⚠️ | Enfield | 1 |
| Bois de Hounslow (300) ⚠️ | Hounslow | 1 |
| Bois de Greenwich (296) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (298) ⚠️ | Greenwich | 1 |
| Bois de Croydon (402) ⚠️ | Croydon | 1 |
| Bois de Hillingdon (665) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (672) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (681) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (689) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (694) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (696) ⚠️ | Hillingdon | 1 |
| Bois de Barnet (195) ⚠️ | Barnet | 1 |
| Woodcote Green ⚠️ | Sutton | 1 |
| Bois de Havering (582) ⚠️ | Havering | 1 |
| Bois de Lewisham (422) ⚠️ | Lewisham | 1 |
| Forêt de Wandsworth (6) ⚠️ | Wandsworth | 1 |
| Bois de Richmond upon Thames (971) ⚠️ | Richmond upon Thames | 1 |
| Bois de Haringey (166) ⚠️ | Haringey | 1 |
| Bois de Sutton (110) ⚠️ | Sutton | 1 |
| Bois de Hillingdon (702) ⚠️ | Hillingdon | 1 |
| Bois de Haringey (167) ⚠️ | Haringey | 1 |
| Bois de Enfield (335) ⚠️ | Enfield | 1 |
| Bois de Enfield (336) ⚠️ | Enfield | 1 |
| Bois de Enfield (341) ⚠️ | Enfield | 1 |
| Bois de Enfield (352) ⚠️ | Enfield | 1 |
| Bois de Bexley (338) ⚠️ | Bexley | 1 |
| Bois de Redbridge (202) ⚠️ | Redbridge | 1 |
| Bois de Barnet (200) ⚠️ | Barnet | 1 |
| b ⚠️ | Westminster | 1 |
| Bois de Redbridge (203) ⚠️ | Redbridge | 1 |
| Bois de Redbridge (208) ⚠️ | Redbridge | 1 |
| Bois de Havering (605) ⚠️ | Havering | 1 |
| Bois de Havering (653) ⚠️ | Havering | 1 |
| Bois de Hillingdon (713) ⚠️ | Hillingdon | 1 |
| Bois de Redbridge (209) ⚠️ | Redbridge | 1 |
| Norman's Wood ⚠️ | Bexley | 1 |
| Cavey's Spring ⚠️ | Bexley | 1 |
| Pearson's Wood ⚠️ | Bexley | 1 |
| Bois de Tower Hamlets (103) ⚠️ | Tower Hamlets | 1 |
| Forêt de Enfield (62) ⚠️ | Enfield | 1 |
| Forêt de Enfield (66) ⚠️ | Enfield | 1 |
| Panoramic Park ⚠️ | Barnet | 1 |
| Bois de Enfield (391) ⚠️ | Enfield | 1 |
| Bois de Enfield (403) ⚠️ | Enfield | 1 |
| Birch Wood (4) ⚠️ | Bromley | 1 |
| Forêt de Bromley (31) ⚠️ | Bromley | 1 |
| Bois de Enfield (405) ⚠️ | Enfield | 1 |
| Bois de Enfield (423) ⚠️ | Enfield | 1 |
| Parc de Enfield (35) ⚠️ | Enfield | 1 |
| Bois de Haringey (207) ⚠️ | Haringey | 1 |
| Bois de Hackney (56) ⚠️ | Hackney | 1 |
| Bois de Greenwich (356) ⚠️ | Greenwich | 1 |
| Bois de Bexley (340) ⚠️ | Bexley | 1 |
| Bois de Hackney (63) ⚠️ | Hackney | 1 |
| Bois de Hackney (69) ⚠️ | Hackney | 1 |
| Bois de Haringey (228) ⚠️ | Haringey | 1 |
| Bois de Waltham Forest (202) ⚠️ | Waltham Forest | 1 |
| Bois de Barnet (201) ⚠️ | Barnet | 1 |
| Bois de Bromley (849) ⚠️ | Bromley | 1 |
| Bois de Barnet (202) ⚠️ | Barnet | 1 |
| Forêt de Barnet (873) ⚠️ | Barnet | 1 |
| Forêt de Barnet (875) ⚠️ | Barnet | 1 |
| Forêt de Barnet (876) ⚠️ | Barnet | 1 |
| Bois de Barnet (208) ⚠️ | Barnet | 1 |
| Bois de Barnet (209) ⚠️ | Barnet | 1 |
| Forêt de Barnet (878) ⚠️ | Barnet | 1 |
| Bois de Enfield (458) ⚠️ | Enfield | 1 |
| Bois de Enfield (460) ⚠️ | Enfield | 1 |
| Bois de Greenwich (365) ⚠️ | Greenwich | 1 |
| Bois de Richmond upon Thames (976) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hounslow (308) ⚠️ | Hounslow | 1 |
| Bois de Greenwich (379) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (385) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (389) ⚠️ | Greenwich | 1 |
| Bois de Bromley (871) ⚠️ | Bromley | 1 |
| Bois de Havering (671) ⚠️ | Havering | 1 |
| Bois de Havering (691) ⚠️ | Havering | 1 |
| Bois de Havering (696) ⚠️ | Havering | 1 |
| Bois de Hounslow (310) ⚠️ | Hounslow | 1 |
| Bois de Ealing (187) ⚠️ | Ealing | 1 |
| Bois de Lambeth (82) ⚠️ | Lambeth | 1 |
| Bois de Bromley (880) ⚠️ | Bromley | 1 |
| Bois de Bromley (882) ⚠️ | Bromley | 1 |
| Bois de Havering (709) ⚠️ | Havering | 1 |
| Bois de Greenwich (402) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (415) ⚠️ | Greenwich | 1 |
| Bois de Newham (237) ⚠️ | Newham | 1 |
| Bois de Lewisham (463) ⚠️ | Lewisham | 1 |
| Bois de Barnet (212) ⚠️ | Barnet | 1 |
| Bois de Richmond upon Thames (989) ⚠️ | Richmond upon Thames | 1 |
| Bois de Sutton (135) ⚠️ | Sutton | 1 |
| Bois de Kingston upon Thames (297) ⚠️ | Kingston upon Thames | 1 |
| Bois de Kingston upon Thames (299) ⚠️ | Kingston upon Thames | 1 |
| Parc de Camden (15) ⚠️ | Camden | 1 |
| Bois de Brent (81) ⚠️ | Brent | 1 |
| Bois de Barnet (214) ⚠️ | Barnet | 1 |
| Bois de Barnet (215) ⚠️ | Barnet | 1 |
| Bois de Harrow (90) ⚠️ | Harrow | 1 |
| Parc de Richmond upon Thames (30) ⚠️ | Richmond upon Thames | 1 |
| Bois de Hillingdon (726) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (737) ⚠️ | Hillingdon | 1 |
| Bois de Hillingdon (739) ⚠️ | Hillingdon | 1 |
| Bois de Bromley (890) ⚠️ | Bromley | 1 |
| Bois de Camden (49) ⚠️ | Camden | 1 |
| Bois de Camden (51) ⚠️ | Camden | 1 |
| Bois de Camden (53) ⚠️ | Camden | 1 |
| Bois de Camden (59) ⚠️ | Camden | 1 |
| Parc de Hillingdon (54) ⚠️ | Hillingdon | 1 |
| Bois de Sutton (143) ⚠️ | Sutton | 1 |
| Bois de Sutton (186) ⚠️ | Sutton | 1 |
| Bois de Brent (84) ⚠️ | Brent | 1 |
| Bois de Westminster (111) ⚠️ | Westminster | 1 |
| Bois de Greenwich (439) ⚠️ | Greenwich | 1 |
| Bois de Greenwich (440) ⚠️ | Greenwich | 1 |
| Bois de Sutton (198) ⚠️ | Sutton | 1 |
| Bois de Sutton (214) ⚠️ | Sutton | 1 |
| Bois de Sutton (218) ⚠️ | Sutton | 1 |
| Bois de Sutton (219) ⚠️ | Sutton | 1 |
| Forêt de Southwark (8) ⚠️ | Southwark | 1 |
| Parc de Hillingdon (55) ⚠️ | Hillingdon | 1 |
| Forêt de Richmond upon Thames (14) ⚠️ | Richmond upon Thames | 1 |
| Forêt de Kingston upon Thames (3) ⚠️ | Kingston upon Thames | 1 |
| Forêt de Kingston upon Thames (7) ⚠️ | Kingston upon Thames | 1 |
| Bois de Barking and Dagenham (104) ⚠️ | Barking and Dagenham | 1 |
| Bois de Barking and Dagenham (106) ⚠️ | Barking and Dagenham | 1 |
| Bois de Barnet (221) ⚠️ | Barnet | 1 |
| Bois de Enfield (473) ⚠️ | Enfield | 1 |
| Bois de Bromley (895) ⚠️ | Bromley | 1 |
| Bois de Bromley (896) ⚠️ | Bromley | 1 |
| Parc de Bromley (25) ⚠️ | Bromley | 1 |
| Bois de Bromley (901) ⚠️ | Bromley | 1 |
| Bois de Bexley (344) ⚠️ | Bexley | 1 |
| Bois de Waltham Forest (207) ⚠️ | Waltham Forest | 1 |
| Bois de Enfield (477) ⚠️ | Enfield | 1 |
| Bois de Enfield (481) ⚠️ | Enfield | 1 |
| Bois de Enfield (485) ⚠️ | Enfield | 1 |
| Warwick Gardens ⚠️ | Southwark | 1 |
| Bois de Enfield (487) ⚠️ | Enfield | 1 |
| Sir Francis Barker Recreation Ground ⚠️ | Kingston upon Thames | 1 |
| Bois de Camden (60) ⚠️ | Camden | 1 |
| Bois de Redbridge (212) ⚠️ | Redbridge | 1 |
| Bois de Lambeth (83) ⚠️ | Croydon | 1 |
| Forêt de Barnet (882) ⚠️ | Barnet | 1 |
| Bois de Croydon (415) ⚠️ | Croydon | 1 |
| Bois de Ealing (189) ⚠️ | Ealing | 1 |
| Bois de Ealing (190) ⚠️ | Ealing | 1 |
| Wood End Wireless Station ⚠️ | Ealing | 1 |
| Dog Kennel Hill Wood ⚠️ | Southwark | 1 |
| Waye Avenue Park ⚠️ | Hounslow | 1 |
| Sylvia Avenue Open Space ⚠️ | Harrow | 1 |
| Bois de Wandsworth (199) ⚠️ | Wandsworth | 1 |
| Bois de Croydon (423) ⚠️ | Croydon | 1 |
| Bois de Haringey (232) ⚠️ | Haringey | 1 |
| Bois de Havering (718) ⚠️ | Havering | 1 |
| Bois de Brent (93) ⚠️ | Brent | 1 |
| Foxburrow Wood (4) ⚠️ | Havering | 1 |
| Butts Wood ⚠️ | Greenwich | 1 |
| Bois de Wandsworth (202) ⚠️ | Wandsworth | 1 |
| Bolingbroke Green ⚠️ | Wandsworth | 1 |
| Parc de Hounslow (50) ⚠️ | Hounslow | 1 |
| Bois de Merton (241) ⚠️ | Merton | 1 |
| Rushfield Shaw ⚠️ | Bromley | 1 |
| Bois de Wandsworth (203) ⚠️ | Wandsworth | 1 |
| Margaret McMillan Park ⚠️ | Lewisham | 1 |
| Bois de Lambeth (84) ⚠️ | Lambeth | 1 |
| Bois de Bexley (345) ⚠️ | Bexley | 1 |
| Avenue Gardens ⚠️ | Haringey | 1 |
| College Garden ⚠️ | Westminster | 1 |
| Knotts Green ⚠️ | Waltham Forest | 1 |
| Bois de Hillingdon (752) ⚠️ | Hillingdon | 1 |
| Downham Woodland Walk ⚠️ | Lewisham | 1 |
| Bois de Bromley (909) ⚠️ | Bromley | 1 |
| Westbourne Green Open Space ⚠️ | Westminster | 1 |
| Bois de Kingston upon Thames (305) ⚠️ | Kingston upon Thames | 1 |
| Bois de Redbridge (213) ⚠️ | Redbridge | 1 |
| Drapers Field ⚠️ | Waltham Forest | 1 |
| Parc de Hillingdon (57) ⚠️ | Hillingdon | 1 |
| Gallions Park ⚠️ | Greenwich | 1 |
| Bernie Spain Gardens ⚠️ | Lambeth | 1 |
| Forêt de Enfield (69) ⚠️ | Enfield | 1 |
| Wayside Green Open Space ⚠️ | Bromley | 1 |
| Forest Lane Park ⚠️ | Newham | 1 |
| Goshill Wood ⚠️ | Bromley | 1 |
| Bunhill Fields Burial Ground ⚠️ | Islington | 1 |
| Beckton Corridor ⚠️ | Newham | 1 |
| Slade Gardens ⚠️ | Lambeth | 1 |
| Gorne Wood ⚠️ | Lewisham | 1 |
| Kennington Open Space ⚠️ | Southwark | 1 |
| Bois de Richmond upon Thames (1005) ⚠️ | Richmond upon Thames | 1 |
| Bois de Barnet (233) ⚠️ | Barnet | 1 |
| Parc de Westminster (37) ⚠️ | Westminster | 1 |
| Forêt de Redbridge (19) ⚠️ | Redbridge | 1 |
| Bois de Haringey (234) ⚠️ | Haringey | 1 |
| Tower Gardens Park ⚠️ | Haringey | 1 |
| Bois de Hounslow (319) ⚠️ | Hounslow | 1 |
| Central Park West ⚠️ | Barking and Dagenham | 1 |
| Bois de Kensington and Chelsea (47) ⚠️ | Kensington and Chelsea | 1 |
| Turnham Green ⚠️ | Hounslow | 1 |
| Bois de Richmond upon Thames (1006) ⚠️ | Richmond upon Thames | 1 |
| North Pole Open Space ⚠️ | Hammersmith and Fulham | 1 |
| Forêt de Havering (90) ⚠️ | Havering | 1 |
| Bois de Havering (719) ⚠️ | Havering | 1 |
| Bois de Waltham Forest (210) ⚠️ | Waltham Forest | 1 |
| Petherton Green ⚠️ | Islington | 1 |
| Oxhey Woods Local Nature Reserve ⚠️ | Harrow | 1 |
| Bois de Ealing (191) ⚠️ | Ealing | 1 |

10 404 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 14244 parc(s) hors de la fenêtre 10–125 cellules (14237 trop petit(s), 7 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 925 |
| military | 48 |
| prison | 37 |
| **Total déclaré** | **1 010** |
| dont dans une zone de ce territoire | 1 009 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Hillingdon | 738 |
| Bromley | 115 |
| Greenwich | 43 |
| Newham | 33 |
| Croydon | 30 |
| Hounslow | 22 |
| Havering | 12 |
| Barnet | 6 |
| Wandsworth | 4 |
| Westminster | 3 |
| Hammersmith and Fulham | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
