# Melbourne (centre)

Pack `au-melbourne-centre` · version 1.1.0 · grille 200 m · Australie › Victoria

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 19 378 |
| dont restreintes (aéroport, militaire, prison) | 175 |
| dont sans chemin (aucune voie à moins de 60 m) | 120 |
| dont en forêt, sans chemin non plus | 4 |
| dont traversées par un cours d'eau, sans chemin non plus | 11 |
| Cellules retirées par le masque d'eau | 393 |
| Villes | 12 |
| Arrondissements et quartiers | 125 |
| Îles | 0 |
| Parcs | 2 990 |
| Repères pratiques | 16 373 |
| Lignes de transport en commun | 495 |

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

## Villes (12)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Hobsons Bay | 2 587 | 135 | 2 452 | 0 | **2 452** | 84 (3 %) | 203 |
| Boroondara | 2 410 | 19 | 2 391 | 0 | **2 391** | 5 (0 %) | 333 |
| Darebin | 2 144 | 10 | 2 134 | 0 | **2 134** |  | 349 |
| Merri-bek | 2 043 | 4 | 2 039 | 0 | **2 039** |  | 298 |
| Moonee Valley | 1 729 | 12 | 1 717 | 57 | **1 660** | 1 (0 %) | 238 |
| Glen Eira | 1 554 | 1 | 1 553 | 0 | **1 553** | 1 (0 %) | 78 |
| Bayside | 1 504 | 17 | 1 487 | 0 | **1 487** | 19 (1 %) | 286 |
| City of Melbourne | 1 511 | 108 | 1 403 | 12 | **1 391** | 6 (0 %) | 409 |
| Maribyrnong | 1 247 | 17 | 1 230 | 48 | **1 182** | 4 (0 %) | 269 |
| Stonnington | 1 026 | 7 | 1 019 | 0 | **1 019** |  | 123 |
| Port Phillip | 844 | 40 | 804 | 0 | **804** |  | 140 |
| Yarra | 790 | 23 | 767 | 0 | **767** |  | 221 |

## Arrondissements et quartiers (125)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Reservoir | darebin-vic | 754 | 2 | 752 | 0 | **752** |  | 70 |
| Altona | hobsons-bay-vic | 667 | 42 | 625 | 0 | **625** | 43 (7 %) | 23 |
| Altona North | hobsons-bay-vic | 567 | 1 | 566 | 0 | **566** | 23 (4 %) | 21 |
| Preston | darebin-vic | 457 | 1 | 456 | 0 | **456** |  | 40 |
| Kew | boroondara-vic | 419 | 11 | 408 | 0 | **408** |  | 67 |
| Keilor East | moonee-valley-vic | 391 | 1 | 390 | 0 | **390** |  | 55 |
| Altona Meadows | hobsons-bay-vic | 424 | 51 | 373 | 0 | **373** | 16 (4 %) | 40 |
| Port Melbourne | city-of-melbourne-vic | 406 | 35 | 371 | 5 | **366** |  | 53 |
| Bentleigh East | glen-eira-vic | 362 | 1 | 361 | 0 | **361** | 1 (0 %) | 17 |
| Balwyn North | boroondara-vic | 359 | 0 | 359 | 0 | **359** |  | 28 |
| Glenroy | merri-bek-vic | 359 | 2 | 357 | 0 | **357** |  | 60 |
| Brighton | bayside-vic | 342 | 7 | 335 | 0 | **335** |  | 55 |
| Glen Iris | boroondara-vic | 326 | 0 | 326 | 0 | **326** |  | 41 |
| Camberwell | boroondara-vic | 312 | 0 | 312 | 0 | **312** |  | 32 |
| Malvern East | stonnington-vic | 312 | 3 | 309 | 0 | **309** |  | 38 |
| Coburg | merri-bek-vic | 273 | 1 | 272 | 0 | **272** |  | 50 |
| Melbourne | city-of-melbourne-vic | 263 | 12 | 251 | 0 | **251** |  | 123 |
| West Melbourne | city-of-melbourne-vic | 271 | 23 | 248 | 0 | **248** | 6 (2 %) | 23 |
| Essendon | moonee-valley-vic | 247 | 0 | 247 | 0 | **247** |  | 22 |
| Northcote | darebin-vic | 242 | 0 | 242 | 0 | **242** |  | 81 |
| Hawthorn | boroondara-vic | 237 | 3 | 234 | 0 | **234** |  | 49 |
| Brighton East | bayside-vic | 231 | 0 | 231 | 0 | **231** | 1 (0 %) | 13 |
| Yarraville | maribyrnong-vic | 227 | 4 | 223 | 0 | **223** |  | 35 |
| Avondale Heights | moonee-valley-vic | 219 | 3 | 216 | 0 | **216** |  | 44 |
| Williamstown | hobsons-bay-vic | 231 | 18 | 213 | 0 | **213** | 1 (0 %) | 27 |
| Fawkner | merri-bek-vic | 211 | 0 | 211 | 0 | **211** |  | 17 |
| Maribyrnong | maribyrnong-vic | 217 | 7 | 210 | 48 | **162** |  | 67 |
| Thornbury | darebin-vic | 208 | 0 | 208 | 0 | **208** |  | 86 |
| Beaumaris | bayside-vic | 205 | 0 | 205 | 0 | **205** |  | 37 |
| Newport | hobsons-bay-vic | 208 | 6 | 202 | 0 | **202** |  | 21 |
| Brunswick | merri-bek-vic | 198 | 0 | 198 | 0 | **198** |  | 31 |
| Pascoe Vale | merri-bek-vic | 198 | 0 | 198 | 0 | **198** |  | 19 |
| Footscray | maribyrnong-vic | 201 | 5 | 196 | 0 | **196** |  | 83 |
| Coburg North | merri-bek-vic | 195 | 1 | 194 | 0 | **194** |  | 37 |
| Bentleigh | glen-eira-vic | 189 | 0 | 189 | 0 | **189** |  | 11 |
| Richmond | yarra-vic | 181 | 3 | 178 | 0 | **178** |  | 34 |
| Balwyn | boroondara-vic | 175 | 0 | 175 | 0 | **175** |  | 30 |
| Surrey Hills | boroondara-vic | 176 | 1 | 175 | 0 | **175** |  | 12 |
| Braybrook | maribyrnong-vic | 173 | 0 | 173 | 0 | **173** |  | 18 |
| Moonee Ponds | moonee-valley-vic | 174 | 1 | 173 | 0 | **173** | 1 (1 %) | 21 |
| Caulfield North | glen-eira-vic | 167 | 0 | 167 | 0 | **167** |  | 4 |
| Toorak | stonnington-vic | 170 | 4 | 166 | 0 | **166** |  | 6 |
| Parkville | city-of-melbourne-vic | 167 | 3 | 164 | 4 | **160** |  | 72 |
| Hampton | bayside-vic | 171 | 8 | 163 | 0 | **163** |  | 10 |
| Kew East | boroondara-vic | 163 | 4 | 159 | 0 | **159** | 5 (3 %) | 38 |
| Airport West | moonee-valley-vic | 157 | 0 | 157 | 0 | **157** |  | 18 |
| Ascot Vale | moonee-valley-vic | 158 | 6 | 152 | 0 | **152** |  | 13 |
| West Footscray | maribyrnong-vic | 151 | 0 | 151 | 0 | **151** |  | 12 |
| Laverton | hobsons-bay-vic | 152 | 1 | 151 | 58 | **93** |  | 16 |
| Sandringham | bayside-vic | 147 | 0 | 147 | 0 | **147** |  | 24 |
| Carnegie | glen-eira-vic | 145 | 0 | 145 | 0 | **145** |  | 7 |
| Highett | bayside-vic | 146 | 1 | 145 | 0 | **145** |  | 12 |
| Strathmore | moonee-valley-vic | 142 | 0 | 142 | 0 | **142** |  | 19 |
| South Yarra | stonnington-vic | 141 | 1 | 140 | 0 | **140** |  | 30 |
| Hawthorn East | boroondara-vic | 140 | 0 | 140 | 0 | **140** |  | 19 |
| Fairfield | yarra-vic | 138 | 6 | 132 | 0 | **132** |  | 19 |
| Caulfield South | glen-eira-vic | 130 | 0 | 130 | 0 | **130** |  | 4 |
| Brunswick West | merri-bek-vic | 129 | 0 | 129 | 0 | **129** |  | 16 |
| St Kilda | port-phillip-vic | 128 | 0 | 128 | 0 | **128** |  | 24 |
| Black Rock | bayside-vic | 128 | 0 | 128 | 0 | **128** | 12 (9 %) | 53 |
| Canterbury | boroondara-vic | 127 | 0 | 127 | 0 | **127** |  | 16 |
| Hadfield | merri-bek-vic | 126 | 0 | 126 | 0 | **126** |  | 6 |
| Pascoe Vale South | merri-bek-vic | 125 | 0 | 125 | 0 | **125** |  | 9 |
| Maidstone | maribyrnong-vic | 125 | 1 | 124 | 0 | **124** | 2 (2 %) | 44 |
| Ashburton | boroondara-vic | 118 | 1 | 117 | 0 | **117** |  | 16 |
| Malvern | stonnington-vic | 116 | 0 | 116 | 0 | **116** |  | 7 |
| Essendon Fields | moonee-valley-vic | 115 | 0 | 115 | 57 | **58** |  | 3 |
| Alphington | yarra-vic | 116 | 3 | 113 | 0 | **113** |  | 40 |
| Flemington | city-of-melbourne-vic | 111 | 1 | 110 | 0 | **110** |  | 12 |
| Murrumbeena | glen-eira-vic | 107 | 0 | 107 | 0 | **107** |  | 9 |
| Spotswood | hobsons-bay-vic | 121 | 14 | 107 | 0 | **107** |  | 23 |
| Elsternwick | glen-eira-vic | 106 | 0 | 106 | 0 | **106** |  | 5 |
| Elwood | port-phillip-vic | 106 | 2 | 104 | 0 | **104** |  | 19 |
| Fitzroy North | yarra-vic | 99 | 0 | 99 | 0 | **99** |  | 38 |
| Albert Park | port-phillip-vic | 113 | 16 | 97 | 0 | **97** |  | 17 |
| North Melbourne | city-of-melbourne-vic | 93 | 0 | 93 | 0 | **93** |  | 20 |
| Brunswick East | merri-bek-vic | 92 | 0 | 92 | 0 | **92** |  | 19 |
| St Kilda East | port-phillip-vic | 91 | 0 | 91 | 0 | **91** |  | 6 |
| Tottenham | maribyrnong-vic | 88 | 0 | 88 | 0 | **88** | 2 (2 %) |  |
| South Melbourne | port-phillip-vic | 87 | 0 | 87 | 0 | **87** |  | 14 |
| Armadale | stonnington-vic | 87 | 0 | 87 | 0 | **87** |  | 8 |
| Kensington | city-of-melbourne-vic | 86 | 1 | 85 | 0 | **85** |  | 49 |
| Ormond | glen-eira-vic | 84 | 0 | 84 | 0 | **84** |  | 3 |
| Oak Park | merri-bek-vic | 82 | 0 | 82 | 0 | **82** |  | 13 |
| Docklands | city-of-melbourne-vic | 107 | 29 | 78 | 0 | **78** |  | 26 |
| Prahran | stonnington-vic | 75 | 0 | 75 | 0 | **75** |  | 12 |
| Niddrie | moonee-valley-vic | 74 | 0 | 74 | 0 | **74** |  | 9 |
| Carlton North | yarra-vic | 73 | 0 | 73 | 0 | **73** |  | 10 |
| East Melbourne | city-of-melbourne-vic | 73 | 1 | 72 | 0 | **72** |  | 28 |
| Carlton | city-of-melbourne-vic | 71 | 0 | 71 | 0 | **71** |  | 24 |
| Williamstown North | hobsons-bay-vic | 71 | 0 | 71 | 0 | **71** | 1 (1 %) | 6 |
| Abbotsford | yarra-vic | 73 | 5 | 68 | 0 | **68** |  | 21 |
| Clifton Hill | yarra-vic | 67 | 1 | 66 | 0 | **66** |  | 13 |
| McKinnon | glen-eira-vic | 63 | 0 | 63 | 0 | **63** |  | 6 |
| Seabrook | hobsons-bay-vic | 63 | 0 | 63 | 0 | **63** |  | 11 |
| Southbank | city-of-melbourne-vic | 65 | 3 | 62 | 3 | **59** |  | 29 |
| Caulfield | glen-eira-vic | 62 | 0 | 62 | 0 | **62** |  |  |
| Aberfeldie | moonee-valley-vic | 62 | 1 | 61 | 0 | **61** |  | 5 |
| Hampton East | bayside-vic | 59 | 1 | 58 | 0 | **58** |  | 4 |
| Fitzroy | yarra-vic | 55 | 0 | 55 | 0 | **55** |  | 14 |
| Collingwood | yarra-vic | 53 | 0 | 53 | 0 | **53** |  | 9 |
| Kingsbury | darebin-vic | 52 | 0 | 52 | 0 | **52** |  | 6 |
| Gowanbrae | merri-bek-vic | 51 | 0 | 51 | 0 | **51** |  | 10 |
| Caulfield East | glen-eira-vic | 50 | 0 | 50 | 0 | **50** |  | 5 |
| Windsor | stonnington-vic | 42 | 0 | 42 | 0 | **42** |  | 6 |
| Essendon West | moonee-valley-vic | 40 | 0 | 40 | 0 | **40** |  | 7 |
| Burnley | yarra-vic | 43 | 4 | 39 | 0 | **39** |  | 34 |
| Seddon | maribyrnong-vic | 37 | 0 | 37 | 0 | **37** |  | 7 |
| Glen Huntly | glen-eira-vic | 37 | 0 | 37 | 0 | **37** |  | 3 |
| Middle Park | port-phillip-vic | 37 | 1 | 36 | 0 | **36** |  | 4 |
| Seaholme | hobsons-bay-vic | 36 | 0 | 36 | 0 | **36** |  | 6 |
| Deepdene | boroondara-vic | 35 | 0 | 35 | 0 | **35** |  | 5 |
| Essendon North | moonee-valley-vic | 32 | 0 | 32 | 0 | **32** |  | 5 |
| Balaclava | port-phillip-vic | 30 | 0 | 30 | 0 | **30** |  | 4 |
| Kingsville | maribyrnong-vic | 29 | 0 | 29 | 0 | **29** |  | 3 |
| Strathmore Heights | moonee-valley-vic | 27 | 0 | 27 | 0 | **27** |  | 4 |
| South Kingsville | hobsons-bay-vic | 27 | 0 | 27 | 0 | **27** |  | 3 |
| Cremorne | yarra-vic | 28 | 2 | 26 | 0 | **26** |  | 5 |
| St Kilda West | port-phillip-vic | 21 | 1 | 20 | 0 | **20** |  | 5 |
| Princes Hill | yarra-vic | 20 | 0 | 20 | 0 | **20** |  | 5 |
| Kooyong | stonnington-vic | 19 | 0 | 19 | 0 | **19** |  | 2 |
| Travancore | moonee-valley-vic | 17 | 0 | 17 | 0 | **17** |  | 7 |
| Ripponlea | port-phillip-vic | 11 | 0 | 11 | 0 | **11** |  | 1 |
| Gardenvale | glen-eira-vic | 10 | 0 | 10 | 0 | **10** |  | 1 |
| South Wharf | city-of-melbourne-vic | 8 | 0 | 8 | 0 | **8** |  | 1 |

## Parcs (2990)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Point Cook Coastal Park ⚠️ | Hobsons Bay › Altona Meadows | 249 |
| Brimbank Park ⚠️ | Keilor East | 149 |
| Maribyrnong Valley Parklands ⚠️ | Keilor East | 133 |
| Yarra Bend Park | Yarra › Fairfield | 85 |
| Parc royal | City of Melbourne › Parkville | 84 |
| Bundoora Park | Darebin › Reservoir | 75 |
| Parc Albert | Port Phillip › Albert Park | 74 |
| Grant Reserve | Hobsons Bay › Altona | 27 |
| Truganina Park | Hobsons Bay › Altona Meadows | 25 |
| Parc de Moonee Valley (88) | Moonee Valley › Avondale Heights | 22 |
| Bois de Darebin (4) | Darebin | 19 |
| Steele Creek Reserve | Moonee Valley › Avondale Heights | 18 |
| Princes Park | City of Melbourne › Carlton North | 16 |
| Fawkner Park | City of Melbourne › South Yarra | 16 |
| Parc de Merri-bek (18) | Merri-bek › Fawkner | 16 |
| Elsternwick Park | Bayside › Brighton | 14 |
| Parc de Merri-bek (56) | Merri-bek › Fawkner | 13 |
| Yarra Park | City of Melbourne › East Melbourne | 12 |
| Koonung Creek Reserve | Boroondara › Balwyn North | 11 |
| Olympic Park | — | 11 |
| Nangak Tamboree Wildlife Sanctuary | Darebin | 11 |
| Parc de Darebin (3) | Darebin › Reservoir | 11 |
| Maribyrnong Valley Parklands (COM) | Keilor East | 11 |
| Jardins Fitzroy | City of Melbourne › East Melbourne | 10 |
| Caulfield Park | Glen Eira › Caulfield North | 10 |
| Dendy Park | Bayside › Brighton East | 10 |
| Newport Lakes Reserve | Hobsons Bay › Newport | 10 |
| Jacana Wetlands | Merri-bek › Glenroy | 10 |
| Jackson Reserve | Merri-bek › Coburg North | 10 |
| J.K Grant Reserve | Hobsons Bay › Altona | 10 |
| Bruce Comben Reserve | Hobsons Bay › Altona Meadows | 10 |
| Parc de City of Melbourne (5) ⚠️ | City of Melbourne › Melbourne | 9 |
| K.P. Hardiman Reserve ⚠️ | Darebin › Kingsbury | 9 |
| Harry Pottage Memorial Reserve ⚠️ | Darebin | 9 |
| Macleay Park ⚠️ | Boroondara › Balwyn North | 9 |
| Caulfield Commons ⚠️ | Glen Eira › Caulfield East | 9 |
| Kings Domain ⚠️ | City of Melbourne › Melbourne | 8 |
| J.C. Donath Reserve ⚠️ | Darebin › Reservoir | 8 |
| Gresswell Habitat Link ⚠️ | Darebin | 8 |
| C.T. Barling Reserve ⚠️ | Darebin › Reservoir | 8 |
| Parc de Banyule (24) ⚠️ | Darebin › Thornbury | 8 |
| H. D. Graham Reserve ⚠️ | Hobsons Bay › Altona Meadows | 8 |
| McIvor Reserve ⚠️ | Maribyrnong › Yarraville | 8 |
| Bois de Darebin (9) ⚠️ | Darebin › Alphington | 8 |
| Parc de Hobsons Bay (29) ⚠️ | Hobsons Bay › Altona Meadows | 8 |
| Bois de Boroondara (56) ⚠️ | Boroondara › Kew | 8 |
| Fairbairn Park ⚠️ | Moonee Valley › Ascot Vale | 7 |
| Boeing Reserve ⚠️ | Moonee Valley › Strathmore Heights | 7 |
| John Cain Memorial Park ⚠️ | Darebin › Thornbury | 7 |
| Fran Street Reserve ⚠️ | Merri-bek › Glenroy | 7 |
| Edwardes Lake Park ⚠️ | Darebin › Reservoir | 7 |
| Darebin Parklands ⚠️ | Darebin › Alphington | 7 |
| AJ Davis Reserve ⚠️ | Moonee Valley › Airport West | 7 |
| Parc de Boroondara (35) ⚠️ | Boroondara › Kew East | 7 |
| Parc de Hobsons Bay (11) ⚠️ | Hobsons Bay › Seabrook | 7 |
| Truganina Explosives Reserve ⚠️ | Hobsons Bay › Altona | 7 |
| Darebin Creek Parklands ⚠️ | Darebin › Preston | 7 |
| Kingsford Smith Ulm Reserve ⚠️ | Merri-bek › Glenroy | 7 |
| Sunshine Railway Line Linear Reserve ⚠️ | Maribyrnong › Braybrook | 7 |
| Jardins Édimbourg ⚠️ | Yarra › Fitzroy North | 6 |
| Cranwell Reserve ⚠️ | Maribyrnong › Braybrook | 6 |
| Westgate Park ⚠️ | City of Melbourne › Port Melbourne | 6 |
| Elwood Park ⚠️ | Port Phillip › Elwood | 6 |
| Grimes Flat ⚠️ | Moonee Valley › Avondale Heights | 6 |
| Gordon Barnard Reserve ⚠️ | Boroondara › Balwyn North | 6 |
| Princes Park (2) ⚠️ | Glen Eira › Caulfield South | 6 |
| Hays Paddock ⚠️ | Boroondara › Kew East | 6 |
| Musca Street Reserve ⚠️ | Boroondara › Balwyn North | 6 |
| Paisley Park ⚠️ | Hobsons Bay › Altona North | 6 |
| Aberfeldie Park ⚠️ | Moonee Valley › Aberfeldie | 6 |
| Newell's Paddocks Wetlands Park ⚠️ | Maribyrnong › Footscray | 6 |
| Footscray Park ⚠️ | Maribyrnong › Footscray | 6 |
| A.B. Shaw Reserve ⚠️ | Hobsons Bay › Altona Meadows | 6 |
| Kew Recreation Reserve ⚠️ | Boroondara › Kew | 6 |
| De Chene Reserve ⚠️ | Merri-bek › Coburg | 6 |
| Koonung Creek Park ⚠️ | Boroondara › Balwyn North | 6 |
| Coburg Lake Reserve ⚠️ | Merri-bek › Coburg North | 6 |
| Doug Grant Reserve ⚠️ | Hobsons Bay › Altona | 6 |
| Parc de Wyndham (99) ⚠️ | — | 6 |
| Parc de Hobsons Bay (17) ⚠️ | Hobsons Bay › Altona Meadows | 6 |
| McCormack Park ⚠️ | Hobsons Bay › Laverton | 6 |
| Burndap Park (2) ⚠️ | Maribyrnong › Maribyrnong | 6 |
| Bois de City of Melbourne (81) ⚠️ | City of Melbourne › Parkville | 6 |
| Parc de Brimbank (122) ⚠️ | Moonee Valley › Avondale Heights | 6 |
| Rosehill Park ⚠️ | Moonee Valley › Keilor East | 5 |
| Merri Park ⚠️ | Darebin › Northcote | 5 |
| Quarries Park ⚠️ | Yarra › Clifton Hill | 5 |
| All Nations Park ⚠️ | Darebin › Northcote | 5 |
| Fritsch Holzer Park ⚠️ | Boroondara › Hawthorn East | 5 |
| Steele Creek Linear Park ⚠️ | Moonee Valley › Niddrie | 5 |
| C.H. Sullivan Memorial Park ⚠️ | Darebin › Reservoir | 5 |
| Pipemaker's Park ⚠️ | Maribyrnong › Maribyrnong | 5 |
| Strathmore Reserve ⚠️ | Moonee Valley › Strathmore | 5 |
| Crofts Reserve ⚠️ | Hobsons Bay › Altona North | 5 |
| Kevin Bartlett Reserve ⚠️ | Yarra › Burnley | 5 |
| Markham Reserve ⚠️ | Boroondara › Ashburton | 5 |
| Carey Sports Complex ⚠️ | — | 5 |
| Henry Turner North Reserve ⚠️ | Maribyrnong › Footscray | 5 |
| Strettle Reserve ⚠️ | Darebin › Thornbury | 5 |
| Stony Creek Reserve ⚠️ | Maribyrnong › Yarraville | 5 |
| Parc de Darebin (26) ⚠️ | Darebin › Reservoir | 5 |
| Parc de Moonee Valley (95) ⚠️ | Moonee Valley › Avondale Heights | 5 |
| Parc de Moonee Valley (99) ⚠️ | Moonee Valley › Avondale Heights | 5 |
| Bois de Boroondara (23) ⚠️ | Boroondara › Kew | 5 |
| Bois de Hobsons Bay (14) ⚠️ | Hobsons Bay › Newport | 5 |
| Jawbone Reserve ⚠️ | Hobsons Bay › Williamstown | 5 |
| Gilpin Park ⚠️ | Merri-bek › Brunswick | 4 |
| Buckley Park ⚠️ | Moonee Valley › Essendon | 4 |
| Darling Gardens ⚠️ | Yarra › Clifton Hill | 4 |
| Newport Park ⚠️ | Hobsons Bay › Newport | 4 |
| Alexandra Gardens ⚠️ | City of Melbourne › Melbourne | 4 |
| Braybrook Park ⚠️ | Maribyrnong › Braybrook | 4 |
| Burnley Park ⚠️ | Yarra › Burnley | 4 |
| Victoria Park (2) ⚠️ | Boroondara › Kew | 4 |
| Stradbroke Park ⚠️ | Boroondara › Kew East | 4 |
| Hislop Reserve ⚠️ | Boroondara › Balwyn North | 4 |
| Point Gellibrand Coastal Heritage Park ⚠️ | Hobsons Bay › Williamstown | 4 |
| Hansen Reserve ⚠️ | Maribyrnong › West Footscray | 4 |
| G.J. Hosken Reserve ⚠️ | Hobsons Bay › Altona North | 4 |
| Maribyrnong Park ⚠️ | Moonee Valley › Moonee Ponds | 4 |
| Lynden Park ⚠️ | Boroondara › Camberwell | 4 |
| J.J. Holland Park ⚠️ | City of Melbourne › Kensington | 4 |
| Beaumaris Reserve ⚠️ | Bayside › Beaumaris | 4 |
| Parc de Moonee Valley (52) ⚠️ | Moonee Valley › Strathmore | 4 |
| Parc de Yarra (9) ⚠️ | Yarra › Clifton Hill | 4 |
| Parc de Darebin (6) ⚠️ | Darebin › Reservoir | 4 |
| Highett Reserve ⚠️ | Highett | 4 |
| Gresswell Hill Nature Conservation Reserve ⚠️ | Darebin | 4 |
| Cruickshank Park ⚠️ | Maribyrnong › Yarraville | 4 |
| PA Burns Reserve ⚠️ | Hobsons Bay › Altona | 4 |
| JL Murphy Reserve ⚠️ | Port Phillip › Port Melbourne | 4 |
| Esplanade Public Park ⚠️ | Hobsons Bay › Williamstown | 4 |
| Stony Creek Park ⚠️ | Hobsons Bay › Spotswood | 4 |
| Sandringham Beach Park Reserve ⚠️ | Bayside › Sandringham | 4 |
| Caroline Chisholm Reserve ⚠️ | — | 4 |
| Parc de Darebin (33) ⚠️ | Darebin | 4 |
| Bois de Boroondara (45) ⚠️ | Boroondara › Kew | 4 |
| Bois de Darebin (152) ⚠️ | Darebin | 4 |
| Carlton Gardens ⚠️ | City of Melbourne › Carlton | 4 |
| Merri Creek ⚠️ | Merri-bek › Coburg North | 4 |
| Parker Reserve (2) ⚠️ | Merri-bek › Coburg North | 4 |
| Jardins Flagstaff ⚠️ | City of Melbourne › West Melbourne | 3 |
| Clifton Park ⚠️ | Merri-bek › Brunswick | 3 |
| St Kilda Botanic Gardens ⚠️ | Port Phillip › St Kilda | 3 |
| Gosch's Paddock ⚠️ | City of Melbourne › Melbourne | 3 |
| Austin Crescent Reserve ⚠️ | Merri-bek › Pascoe Vale | 3 |
| Debneys Park ⚠️ | Moonee Valley › Flemington | 3 |
| Manningham Street Reserve ⚠️ | City of Melbourne › Parkville | 3 |
| Thompson Reserve ⚠️ | Moonee Valley › Avondale Heights | 3 |
| Mayer Park ⚠️ | Darebin › Thornbury | 3 |
| John Pascoe Fawkner Reserve ⚠️ | Merri-bek › Oak Park | 3 |
| Native Flora & Fauna ⚠️ | Bayside | 3 |
| Cheltenham Park ⚠️ | Bayside | 3 |
| Highfield Park ⚠️ | Boroondara › Camberwell | 3 |
| Anderson Park (3) ⚠️ | Boroondara › Hawthorn East | 3 |
| Duncan Mackinnon Reserve ⚠️ | Glen Eira › Murrumbeena | 3 |
| Packer Park ⚠️ | Glen Eira › Carnegie | 3 |
| J.E. Moore Park ⚠️ | Darebin › Reservoir | 3 |
| Angliss Reserve ⚠️ | Maribyrnong › Yarraville | 3 |
| Bailey Reserve ⚠️ | Glen Eira › Bentleigh East | 3 |
| Sir Zelman Cowen Park ⚠️ | Stonnington › Kooyong | 3 |
| Loft Reserve ⚠️ | Hobsons Bay › Newport | 3 |
| George Knott Reserve ⚠️ | Yarra › Clifton Hill | 3 |
| HA Smith Reserve ⚠️ | Boroondara › Hawthorn | 3 |
| Donald Macdonald Reserve ⚠️ | Bayside › Beaumaris | 3 |
| Darling Park ⚠️ | Stonnington › Malvern East | 3 |
| Boyd Park ⚠️ | Glen Eira › Murrumbeena | 3 |
| Parc de Stonnington (12) ⚠️ | Stonnington › Glen Iris | 3 |
| Parc de Stonnington (15) ⚠️ | Stonnington › Glen Iris | 3 |
| Centenary Park ⚠️ | Glen Eira › Bentleigh East | 3 |
| Parc de Hobsons Bay (5) ⚠️ | Hobsons Bay | 3 |
| CB Smith Reserve ⚠️ | Merri-bek › Fawkner | 3 |
| Beaumaris Beach Foreshore Reserve ⚠️ | Bayside › Beaumaris | 3 |
| Apex Park (4) ⚠️ | Hobsons Bay › Altona | 3 |
| Edgars Creek Linear Reserve (2) ⚠️ | Darebin › Reservoir | 3 |
| Parc de Boroondara (44) ⚠️ | Boroondara › Balwyn North | 3 |
| Bois de Bayside (44) ⚠️ | Bayside › Sandringham | 3 |
| Parc de Yarra (26) ⚠️ | Yarra › Richmond | 3 |
| Bois de Yarra (6) ⚠️ | Yarra › Burnley | 3 |
| Bundoora Park (2) ⚠️ | Darebin | 3 |
| Forêt de Bayside (56) ⚠️ | Bayside › Black Rock | 3 |
| Parks Victoria Flying Fox Management Area ⚠️ | Yarra › Fairfield | 3 |
| Riverside Park ⚠️ | Moonee Valley › Aberfeldie | 3 |
| Albert Reserve ⚠️ | Port Phillip › Melbourne | 3 |
| Bois de City of Melbourne (91) ⚠️ | City of Melbourne › Parkville | 3 |
| Parc de Maribyrnong (33) ⚠️ | Maribyrnong › Braybrook | 3 |
| Bois de Darebin (145) ⚠️ | Darebin | 3 |
| Bois de Boroondara (58) ⚠️ | Boroondara › Kew East | 3 |
| Williamstown Linear Reserve ⚠️ | Hobsons Bay › Williamstown | 3 |
| Charles Mutton Reserve ⚠️ | Merri-bek › Fawkner | 3 |
| Bois de Yarra (75) ⚠️ | Yarra › Alphington | 3 |
| Parc de Merri-bek (55) ⚠️ | Merri-bek › Coburg North | 3 |
| Treasury Gardens ⚠️ | City of Melbourne › East Melbourne | 2 |
| Brady Reserve ⚠️ | Merri-bek › Brunswick West | 2 |
| Shore Reserve ⚠️ | Merri-bek › Pascoe Vale South | 2 |
| J H Allan Reserve ⚠️ | Moonee Valley › Keilor East | 2 |
| Mayors Park ⚠️ | Yarra › Clifton Hill | 2 |
| CERES Environment Park ⚠️ | Merri-bek › Brunswick East | 2 |
| Barkly Gardens ⚠️ | Yarra › Richmond | 2 |
| Scovell Reserve ⚠️ | Maribyrnong › Maidstone | 2 |
| Jardin de la Reine Victoria ⚠️ | City of Melbourne › Melbourne | 2 |
| Alma Park East ⚠️ | Port Phillip › St Kilda East | 2 |
| Richards Reserve ⚠️ | Merri-bek › Coburg North | 2 |
| Mont Albert Park ⚠️ | Boroondara › Balwyn | 2 |
| Kelvin Thomson Reserve ⚠️ | Merri-bek › Pascoe Vale South | 2 |
| K.W. Joyce Reserve ⚠️ | Merri-bek › Pascoe Vale | 2 |
| Gavin Park ⚠️ | Merri-bek › Pascoe Vale | 2 |
| S Cole Reserve ⚠️ | Merri-bek › Pascoe Vale | 2 |
| Dights Falls Park ⚠️ | Yarra › Abbotsford | 2 |
| Five Mile Creek Reserve ⚠️ | Moonee Valley › Essendon | 2 |
| Max Johnson Reserve ⚠️ | Moonee Valley › Strathmore | 2 |
| Dobson Reserve ⚠️ | Maribyrnong › Maidstone | 2 |
| Pennell Reserve ⚠️ | Maribyrnong › Braybrook | 2 |
| Canning Street Reserve ⚠️ | Moonee Valley › Avondale Heights | 2 |
| McDonell Park ⚠️ | Darebin › Northcote | 2 |
| St Vincent Gardens ⚠️ | Port Phillip › Albert Park | 2 |
| Cross Keys Reserve ⚠️ | Moonee Valley › Essendon | 2 |
| Garden City Reserve ⚠️ | Port Phillip › Port Melbourne | 2 |
| Doyle Reserve ⚠️ | Moonee Valley › Avondale Heights | 2 |
| Central Park ⚠️ | Stonnington › Malvern East | 2 |
| Border Drive Reserve ⚠️ | Moonee Valley › Keilor East | 2 |
| Sir William Fry Reserve ⚠️ | Highett | 2 |
| Coopers Reserve ⚠️ | Boroondara › Camberwell | 2 |
| Hurlingham Park ⚠️ | Bayside › Brighton East | 2 |
| T.W. Blake Park ⚠️ | Darebin › Preston | 2 |
| Allnutt Park ⚠️ | Glen Eira › McKinnon | 2 |
| McKinnon Reserve ⚠️ | Glen Eira › Bentleigh | 2 |
| Fearon Reserve ⚠️ | Hobsons Bay › Williamstown | 2 |
| Sir Douglas Nicholls Reserve ⚠️ | Darebin › Thornbury | 2 |
| W.R. Ruthven V.C. Reserve ⚠️ | Darebin › Preston | 2 |
| St. James Park ⚠️ | Boroondara › Hawthorn | 2 |
| Belmont Park ⚠️ | Boroondara › Canterbury | 2 |
| Deepdene Park ⚠️ | Boroondara › Deepdene | 2 |
| Balwyn Park ⚠️ | Boroondara › Balwyn | 2 |
| John Gardiner Reserve ⚠️ | Boroondara › Hawthorn | 2 |
| Ardrie Park ⚠️ | Stonnington › Malvern East | 2 |
| East Caulfield Reserve ⚠️ | Glen Eira › Caulfield East | 2 |
| Lewin Reserve ⚠️ | Boroondara › Glen Iris | 2 |
| Como Park ⚠️ | Stonnington › South Yarra | 2 |
| Beenak / McMahon Reserve ⚠️ | Darebin › Reservoir | 2 |
| Beckett Park ⚠️ | Boroondara › Balwyn | 2 |
| Greythorn Park ⚠️ | Boroondara › Balwyn North | 2 |
| A. W. Langshaw Reserve ⚠️ | Hobsons Bay › Altona North | 2 |
| R.J. Cooper Reserve ⚠️ | Hobsons Bay › Altona North | 2 |
| Donald McLean Reserve ⚠️ | Hobsons Bay › Spotswood | 2 |
| A.T.C. Cook Reserve ⚠️ | Merri-bek › Glenroy | 2 |
| H.L.T. Oulton Reserve ⚠️ | Darebin › Preston | 2 |
| E.E. Gunn Reserve ⚠️ | Glen Eira › Ormond | 2 |
| Willison Park ⚠️ | Boroondara › Camberwell | 2 |
| Sir Robert Menzies Reserve ⚠️ | Stonnington › Malvern | 2 |
| Grace Park (2) ⚠️ | Boroondara › Hawthorn | 2 |
| Sparks Reserve ⚠️ | — | 2 |
| L.E. Cotchin Reserve ⚠️ | Darebin › Reservoir | 2 |
| Inner Circle-Janet Millman Reserve ⚠️ | Yarra › Fitzroy North | 2 |
| Inner Circle-Thomas Kidney Reserve ⚠️ | Yarra › Fitzroy North | 2 |
| Turner Reserve ⚠️ | Port Phillip › Port Melbourne | 2 |
| Alphington Park ⚠️ | Yarra › Alphington | 2 |
| Wildlife Reserve ⚠️ | City of Melbourne › West Melbourne | 2 |
| McNish Reserve ⚠️ | Maribyrnong › Yarraville | 2 |
| T.W. Andrews Reserve ⚠️ | Darebin › Reservoir | 2 |
| Kinder Smith Reserve ⚠️ | Maribyrnong › Braybrook | 2 |
| Andrew Street Reserve ⚠️ | Merri-bek › Glenroy | 2 |
| Jones Park ⚠️ | Merri-bek › Brunswick East | 2 |
| Inner Circle Linear Park ⚠️ | Yarra › Carlton North | 2 |
| Kirkdale Park ⚠️ | Merri-bek › Brunswick East | 2 |
| Patterson Reserve ⚠️ | Boroondara › Hawthorn | 2 |
| Parc de City of Melbourne (8) ⚠️ | City of Melbourne › Kensington | 2 |
| Parc de Port Phillip (4) ⚠️ | Port Phillip › Elwood | 2 |
| Point Ormond Reserve ⚠️ | Port Phillip › Elwood | 2 |
| North Melbourne Recreation Reserve ⚠️ | City of Melbourne › North Melbourne | 2 |
| Thompson Reserve (2) ⚠️ | Maribyrnong › Maribyrnong | 2 |
| Village Green (2) ⚠️ | Maribyrnong › Maribyrnong | 2 |
| Birrarung Marr ⚠️ | City of Melbourne › Melbourne | 2 |
| Parc de Stonnington (3) ⚠️ | Stonnington › Malvern East | 2 |
| Glenburn Bend ⚠️ | Stonnington › Glen Iris | 2 |
| WG Cresser Reserve ⚠️ | Hobsons Bay › Seaholme | 2 |
| Ashburton Park ⚠️ | Boroondara › Ashburton | 2 |
| Walter Street Reserve ⚠️ | Moonee Valley › Ascot Vale | 2 |
| Lord Reserve ⚠️ | Glen Eira › Carnegie | 2 |
| Parc de Bayside (12) ⚠️ | Bayside › Brighton | 2 |
| Mackie Road Reserve ⚠️ | Glen Eira › Bentleigh East | 2 |
| Parc de Boroondara (16) ⚠️ | Boroondara › Canterbury | 2 |
| South Surrey Park ⚠️ | Boroondara › Surrey Hills | 2 |
| Hartwell Sports Ground ⚠️ | Boroondara › Glen Iris | 2 |
| Jack Wood Reserve ⚠️ | Maribyrnong › Maribyrnong | 2 |
| Forêt de Boroondara ⚠️ | Boroondara › Kew | 2 |
| Parc de City of Melbourne (26) ⚠️ | City of Melbourne › Flemington | 2 |
| Alma Park West ⚠️ | Port Phillip › St Kilda East | 2 |
| Percy Treyvaud Memorial Park ⚠️ | Stonnington › Malvern East | 2 |
| Parc de City of Melbourne (27) ⚠️ | City of Melbourne › Melbourne | 2 |
| Parc de Boroondara (36) ⚠️ | Boroondara › Balwyn North | 2 |
| Pipeline Reserve ⚠️ | Hobsons Bay › Seabrook | 2 |
| B.T. Connor Reserve ⚠️ | Darebin › Reservoir | 2 |
| Central Gardens ⚠️ | Boroondara › Hawthorn | 2 |
| Back Creek Reserve (3) ⚠️ | Boroondara › Glen Iris | 2 |
| Hopetoun Gardens ⚠️ | Glen Eira › Elsternwick | 2 |
| Clifton Park (2) ⚠️ | Moonee Valley › Aberfeldie | 2 |
| W.K. Larkins Reserve ⚠️ | Darebin › Preston | 2 |
| Parc de Wyndham (45) ⚠️ | — | 2 |
| Bois de Bayside (27) ⚠️ | Bayside › Beaumaris | 2 |
| Green Corridor ⚠️ | Moonee Valley › Niddrie | 2 |
| Steele Creek Linear Park (2) ⚠️ | Moonee Valley › Keilor East | 2 |
| Steele Creek Linear Park (3) ⚠️ | Moonee Valley › Keilor East | 2 |
| Steele Creek Linear Park (4) ⚠️ | Moonee Valley › Keilor East | 2 |
| Bois de Moonee Valley (4) ⚠️ | Moonee Valley › Essendon | 2 |
| Hansen Reserve (2) ⚠️ | Moonee Valley › Airport West | 2 |
| Tate Reserve ⚠️ | Merri-bek › Coburg | 2 |
| Cash Reserve ⚠️ | Merri-bek › Coburg North | 2 |
| Maroondah Aqueduct Linear Reserve ⚠️ | Darebin › Reservoir | 2 |
| Parc de Darebin (13) ⚠️ | Darebin | 2 |
| White Reserve ⚠️ | Port Phillip › Port Melbourne | 2 |
| Parc de Boroondara (45) ⚠️ | Boroondara › Kew | 2 |
| Parc de Boroondara (47) ⚠️ | Boroondara › Balwyn North | 2 |
| Fairview Park ⚠️ | Boroondara › Hawthorn | 2 |
| Parc de Darebin (16) ⚠️ | Darebin | 2 |
| Koonung Reserve (2) ⚠️ | — | 2 |
| Bois de Darebin (6) ⚠️ | Darebin | 2 |
| Shrublands Creek Reserve ⚠️ | Boroondara › Canterbury | 2 |
| Greenwich Reserve ⚠️ | Hobsons Bay › Newport | 2 |
| Parc de Yarra (31) ⚠️ | Yarra › Burnley | 2 |
| Bois de Yarra (12) ⚠️ | Yarra › Abbotsford | 2 |
| Princes Gardens ⚠️ | Stonnington › Prahran | 2 |
| Altona Green Park ⚠️ | Hobsons Bay › Altona Meadows | 2 |
| Maribyrnong Ornamental Plantation and Road Reserve ⚠️ | Maribyrnong › Maribyrnong | 2 |
| Darebin Creek Reserve ⚠️ | Darebin › Reservoir | 2 |
| Rupert Wallace Reserve ⚠️ | Merri-bek › Glenroy | 2 |
| Forêt de Bayside (45) ⚠️ | Bayside | 2 |
| Judith Scott Memorial Park ⚠️ | Darebin › Kingsbury | 2 |
| Bois de City of Melbourne (88) ⚠️ | City of Melbourne › Parkville | 2 |
| Djirri Djirri Reserve ⚠️ | Merri-bek › Glenroy | 2 |
| Bois de Darebin (148) ⚠️ | Darebin | 2 |
| Bracken Creek Commons ⚠️ | Darebin › Northcote | 2 |
| Bois de Boroondara (59) ⚠️ | Boroondara › Glen Iris | 2 |
| Bois de City of Melbourne (100) ⚠️ | City of Melbourne › Parkville | 2 |
| Bois de City of Melbourne (102) ⚠️ | City of Melbourne › Parkville | 2 |
| Denzil Don Reserve ⚠️ | Merri-bek › Brunswick West | 1 |
| Alex S Gillon Oval ⚠️ | Merri-bek › Brunswick | 1 |
| Holbrook Reserve ⚠️ | Merri-bek › Brunswick West | 1 |
| Royal Park ⚠️ | City of Melbourne › Parkville | 1 |
| Fanny Reserve ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Montgomery Reserve ⚠️ | Moonee Valley › Essendon | 1 |
| Queens Park ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Dunstan Reserve ⚠️ | Merri-bek › Brunswick West | 1 |
| Lincoln Park ⚠️ | Moonee Valley › Essendon | 1 |
| Napier Park ⚠️ | Moonee Valley › Strathmore | 1 |
| Bradshaw Reserve ⚠️ | Moonee Valley › Essendon | 1 |
| F W Olver Reserve ⚠️ | Merri-bek › Pascoe Vale South | 1 |
| Morris Reserve ⚠️ | Merri-bek › Pascoe Vale South | 1 |
| W. Mitchell Reserve ⚠️ | Merri-bek › Pascoe Vale South | 1 |
| Brearley Reserve ⚠️ | Merri-bek › Pascoe Vale South | 1 |
| Fleming Park ⚠️ | Merri-bek › Brunswick East | 1 |
| Curtain Square ⚠️ | Yarra › Carlton North | 1 |
| Allard Park ⚠️ | Merri-bek › Brunswick East | 1 |
| Ievers Reserve ⚠️ | City of Melbourne › Parkville | 1 |
| Renfrey Reserve ⚠️ | Port Phillip › St Kilda | 1 |
| Peanut Farm Reserve ⚠️ | Port Phillip › St Kilda | 1 |
| Jewell Station Reserve ⚠️ | Merri-bek › Brunswick | 1 |
| Jardins Catani ⚠️ | Port Phillip › St Kilda West | 1 |
| Gladstone Gardens ⚠️ | Stonnington › Windsor | 1 |
| Parc de Moonee Valley (5) ⚠️ | Moonee Valley › Keilor East | 1 |
| Parc de Moonee Valley (7) ⚠️ | Moonee Valley › Keilor East | 1 |
| Hassett Crescent Walkway ⚠️ | Moonee Valley › Keilor East | 1 |
| Gahan Reserve ⚠️ | Yarra › Abbotsford | 1 |
| Hardy Reserve ⚠️ | Yarra › Princes Hill | 1 |
| University Square ⚠️ | City of Melbourne › Carlton | 1 |
| Johnson Park ⚠️ | Darebin › Northcote | 1 |
| Parc de Whitehorse ⚠️ | Surrey Hills | 1 |
| Travancore Reserve ⚠️ | Moonee Valley › Travancore | 1 |
| Digman Reserve ⚠️ | Hobsons Bay › Newport | 1 |
| Armstrong Reserve ⚠️ | Hobsons Bay › Newport | 1 |
| L.T. Thompson Park ⚠️ | Moonee Valley › Essendon | 1 |
| Chifley Drive Reserve ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Harmony Park ⚠️ | Merri-bek › Coburg | 1 |
| Parc de City of Melbourne (4) ⚠️ | City of Melbourne › Parkville | 1 |
| Esslemont Reserve ⚠️ | Merri-bek › Pascoe Vale | 1 |
| Ormond Park ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Rayner Reserve ⚠️ | Merri-bek › Oak Park | 1 |
| Sewell Reserve ⚠️ | Merri-bek › Glenroy | 1 |
| Victoria Park ⚠️ | Yarra › Abbotsford | 1 |
| Ramsden Street Reserve ⚠️ | Yarra › Clifton Hill | 1 |
| Linear Park Reserve ⚠️ | Yarra › Princes Hill | 1 |
| Woodlands Park ⚠️ | Moonee Valley › Essendon | 1 |
| Parc de Moonee Valley (13) ⚠️ | Moonee Valley › Strathmore | 1 |
| Salmon Reserve ⚠️ | Moonee Valley › Essendon | 1 |
| Port Melbourne Cricket Ground ⚠️ | Port Phillip › Port Melbourne | 1 |
| Collier Reserve ⚠️ | Moonee Valley › Strathmore Heights | 1 |
| Lebanon Reserve ⚠️ | Moonee Valley › Strathmore | 1 |
| Shepherd Gardens ⚠️ | Maribyrnong › Maidstone | 1 |
| Costello Reserve ⚠️ | Maribyrnong › Maidstone | 1 |
| McPherson Field ⚠️ | City of Melbourne › Parkville | 1 |
| Coulson Gardens ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Norma Court Reserve ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Monte Carlo Reserve ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Parc de Moonee Valley (27) ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Heatherlea Crescent Reserve ⚠️ | Moonee Valley › Keilor East | 1 |
| Raeburn Reserve ⚠️ | Merri-bek › Pascoe Vale | 1 |
| Andrews Reserve Picnic Area ⚠️ | Boroondara › Kew | 1 |
| Galatea Point ⚠️ | Boroondara › Kew | 1 |
| Neil Heinze Reserve ⚠️ | Moonee Valley › Essendon West | 1 |
| Batman Park ⚠️ | City of Melbourne › Melbourne | 1 |
| Lagoon Reserve ⚠️ | Port Phillip › Port Melbourne | 1 |
| Edwards Park ⚠️ | Port Phillip › Port Melbourne | 1 |
| G.E. Clarke Reserve ⚠️ | Merri-bek › Glenroy | 1 |
| R. F. Julier Reserve ⚠️ | Port Phillip › Port Melbourne | 1 |
| Jacoby Reserve ⚠️ | Port Phillip › St Kilda West | 1 |
| Batman Park (2) ⚠️ | Darebin › Northcote | 1 |
| Pitcher Park ⚠️ | Darebin › Alphington | 1 |
| Oldis Gardens ⚠️ | Darebin › Northcote | 1 |
| School Park ⚠️ | Port Phillip › Elwood | 1 |
| Hallam Reserve ⚠️ | Merri-bek › Pascoe Vale | 1 |
| Landau Lookout Reserve ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Orrong Park ⚠️ | Stonnington › Prahran | 1 |
| Oak Park Reserve ⚠️ | Merri-bek › Oak Park | 1 |
| Bryant Family Reserve ⚠️ | Merri-bek › Oak Park | 1 |
| Parc de Moonee Valley (34) ⚠️ | Moonee Valley › Keilor East | 1 |
| Quinn Grove Reserve ⚠️ | Moonee Valley › Keilor East | 1 |
| Waverley Park ⚠️ | Stonnington › Malvern East | 1 |
| Thomas Street South Reserve ⚠️ | Bayside › Hampton | 1 |
| Castlefield Reserve ⚠️ | Bayside › Hampton | 1 |
| Alexandra Gardens (2) ⚠️ | Boroondara › Kew | 1 |
| Landcox Park ⚠️ | Bayside › Brighton East | 1 |
| Ray Bramham Gardens ⚠️ | Darebin › Preston | 1 |
| Convent Heritage Gardens ⚠️ | Yarra › Abbotsford | 1 |
| Crispe Park ⚠️ | Darebin › Reservoir | 1 |
| Riversdale Park ⚠️ | Boroondara › Camberwell | 1 |
| Hayes Park ⚠️ | Darebin › Thornbury | 1 |
| Malvern Gardens ⚠️ | Stonnington › Malvern | 1 |
| Cato Park ⚠️ | Boroondara › Hawthorn East | 1 |
| Beaton Reserve ⚠️ | Maribyrnong › Yarraville | 1 |
| Fels Reserve ⚠️ | Maribyrnong › Yarraville | 1 |
| Atkinson Reserve ⚠️ | Darebin › Reservoir | 1 |
| Wright Reserve ⚠️ | Darebin › Reservoir | 1 |
| Colville Reserve ⚠️ | Boroondara › Canterbury | 1 |
| Canterbury Sports Ground ⚠️ | Boroondara › Surrey Hills | 1 |
| Canterbury Gardens ⚠️ | Boroondara › Canterbury | 1 |
| Peverill Park ⚠️ | Stonnington › Malvern East | 1 |
| Minifie Reserve ⚠️ | Boroondara › Balwyn | 1 |
| Wilson Reserve (2) ⚠️ | Bayside › Brighton | 1 |
| Ferndale Park ⚠️ | Boroondara › Glen Iris | 1 |
| Citizens Park ⚠️ | Yarra › Richmond | 1 |
| John August Reserve ⚠️ | Boroondara › Canterbury | 1 |
| Jack Madigan Reserve ⚠️ | Hobsons Bay › Newport | 1 |
| RJ Long Reserve ⚠️ | Hobsons Bay › Williamstown North | 1 |
| Robertson Reserve ⚠️ | Hobsons Bay › Williamstown | 1 |
| Fell Reserve (2) ⚠️ | Hobsons Bay › Seaholme | 1 |
| Parc de Hobsons Bay ⚠️ | Hobsons Bay › Spotswood | 1 |
| A.W. Bond Reserve ⚠️ | Hobsons Bay › Altona North | 1 |
| Parc de Maribyrnong (2) ⚠️ | Maribyrnong › Yarraville | 1 |
| Pritchard Reserve ⚠️ | Maribyrnong › Braybrook | 1 |
| I.W. Dole Reserve ⚠️ | Darebin › Reservoir | 1 |
| Frank Allen Arthur Dunstan Reserve ⚠️ | Darebin › Reservoir | 1 |
| HC Kim Reserve ⚠️ | Hobsons Bay › Seaholme | 1 |
| Lumley Park ⚠️ | Stonnington › Prahran | 1 |
| Liston Street Reserve ⚠️ | Boroondara › Glen Iris | 1 |
| Rothwell Park ⚠️ | Moonee Valley › Ascot Vale | 1 |
| Koornang Park ⚠️ | Glen Eira › Carnegie | 1 |
| Allan Bain Reserve ⚠️ | Yarra › Richmond | 1 |
| Arch Gibson Reserve ⚠️ | Darebin › Kingsbury | 1 |
| Yarraville Gardens ⚠️ | Maribyrnong › Yarraville | 1 |
| Hanmer Reserve ⚠️ | Maribyrnong › Yarraville | 1 |
| Wat Ganbo Park ⚠️ | Darebin › Reservoir | 1 |
| Hillcroft Reserve ⚠️ | Darebin › Reservoir | 1 |
| Rubie Thomson Reserve ⚠️ | Darebin › Northcote | 1 |
| Parc de Moonee Valley (46) ⚠️ | Moonee Valley › Ascot Vale | 1 |
| King William Reserve ⚠️ | Yarra › Fitzroy | 1 |
| Cliff Allison Park ⚠️ | Moonee Valley › Essendon | 1 |
| Brunswick Park ⚠️ | Merri-bek › Brunswick | 1 |
| Yarra Bank Reserve ⚠️ | Boroondara › Hawthorn | 1 |
| Rathmines Road Reserve ⚠️ | Boroondara › Hawthorn East | 1 |
| RK Evans Reserve ⚠️ | Merri-bek › Fawkner | 1 |
| Gervase Avenue Reserve ⚠️ | Merri-bek › Glenroy | 1 |
| Howe Reserve ⚠️ | Port Phillip › Port Melbourne | 1 |
| Parc de Port Phillip (3) ⚠️ | Port Phillip › South Melbourne | 1 |
| Eric Raven Reserve ⚠️ | Boroondara › Glen Iris | 1 |
| Leo Hoffman Reserve ⚠️ | Hobsons Bay › Newport | 1 |
| Bryan Martin Oval ⚠️ | Hobsons Bay › Newport | 1 |
| Brooklyn Reserve ⚠️ | Hobsons Bay | 1 |
| Hanks Baseball Park ⚠️ | Maribyrnong › Yarraville | 1 |
| Coulson Reserve ⚠️ | Yarra › Clifton Hill | 1 |
| Rogers Reserve ⚠️ | Maribyrnong › Maidstone | 1 |
| Cambridge Street Reserve ⚠️ | Maribyrnong › Maidstone | 1 |
| Brisbane Reserve ⚠️ | Moonee Valley › Ascot Vale | 1 |
| F.G. Pike Reserve ⚠️ | Darebin › Reservoir | 1 |
| Reddish Reserve ⚠️ | Merri-bek › Hadfield | 1 |
| Martin Reserve ⚠️ | Merri-bek › Hadfield | 1 |
| H. Swain Reserve ⚠️ | Darebin › Preston | 1 |
| Bartlett Family Reserve ⚠️ | Merri-bek › Pascoe Vale | 1 |
| Glenroy Lions Park ⚠️ | Merri-bek › Hadfield | 1 |
| Delhi Reserve ⚠️ | Moonee Valley › Travancore | 1 |
| Logan Reserve ⚠️ | Hobsons Bay › Altona | 1 |
| Parc de Yarra ⚠️ | Yarra › Richmond | 1 |
| Pleasance Gardens ⚠️ | City of Melbourne › North Melbourne | 1 |
| Sumner Park ⚠️ | Merri-bek › Brunswick East | 1 |
| Point Park ⚠️ | City of Melbourne › Docklands | 1 |
| Chris Gahan Reserve ⚠️ | Stonnington › Windsor | 1 |
| Galada Avenue Reserve ⚠️ | City of Melbourne › Parkville | 1 |
| Roberts Reserve ⚠️ | Merri-bek › Brunswick East | 1 |
| Abrahams Reserve ⚠️ | Merri-bek › Brunswick East | 1 |
| Parc de Port Phillip (6) ⚠️ | Port Phillip › St Kilda | 1 |
| Oak Lawn ⚠️ | City of Melbourne › Melbourne | 1 |
| Forêt de City of Melbourne (15) ⚠️ | City of Melbourne › Melbourne | 1 |
| Forêt de City of Melbourne (18) ⚠️ | City of Melbourne › Melbourne | 1 |
| Forêt de City of Melbourne (22) ⚠️ | City of Melbourne › Melbourne | 1 |
| Forêt de City of Melbourne (37) ⚠️ | City of Melbourne › Melbourne | 1 |
| Bois de City of Melbourne (13) ⚠️ | City of Melbourne › Melbourne | 1 |
| Riverside Reserve ⚠️ | City of Melbourne › Kensington | 1 |
| Maribyrnong Park (2) ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Deighton Park ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Back Creek Reserve (2) ⚠️ | Boroondara › Glen Iris | 1 |
| Bois de Stonnington ⚠️ | Stonnington › Glen Iris | 1 |
| Parc de Boroondara (6) ⚠️ | Boroondara › Glen Iris | 1 |
| Hull Street Reserve ⚠️ | Boroondara › Hawthorn | 1 |
| Lahinch Reserve ⚠️ | Darebin › Preston | 1 |
| Mount Cooper Reserve ⚠️ | Darebin | 1 |
| Derby Reserve ⚠️ | Darebin › Northcote | 1 |
| Homestead Run Reserve ⚠️ | Hobsons Bay › Seabrook | 1 |
| Fairmont Avenue Reserve ⚠️ | Boroondara › Camberwell | 1 |
| Murdoch Street Reserve ⚠️ | Boroondara › Camberwell | 1 |
| Merindah Park ⚠️ | Bayside › Sandringham | 1 |
| John Batman Reserve ⚠️ | Bayside › Sandringham | 1 |
| GL Basterfield Park ⚠️ | Bayside › Hampton East | 1 |
| Marlborough Street Reserve ⚠️ | Glen Eira › Bentleigh East | 1 |
| Parc de City of Melbourne (19) ⚠️ | City of Melbourne › Carlton | 1 |
| Riley Reserve ⚠️ | Glen Eira › Murrumbeena | 1 |
| Boyd Park (2) ⚠️ | Glen Eira › Murrumbeena | 1 |
| Urban Forest ⚠️ | Stonnington › Malvern East | 1 |
| Parc de Hobsons Bay (4) ⚠️ | Hobsons Bay › Altona | 1 |
| Hill 'n' Dale Park ⚠️ | Boroondara › Glen Iris | 1 |
| Parc de Boroondara (9) ⚠️ | Boroondara › Ashburton | 1 |
| Parc de Boroondara (10) ⚠️ | Boroondara › Glen Iris | 1 |
| Gardiner Primary Reserve ⚠️ | Stonnington › Glen Iris | 1 |
| Parc de Bayside ⚠️ | Bayside › Highett | 1 |
| Rosanna Street Reserve ⚠️ | Glen Eira › Carnegie | 1 |
| Parc de Stonnington (14) ⚠️ | Stonnington › Glen Iris | 1 |
| Victoria Road Reserve ⚠️ | Boroondara › Hawthorn East | 1 |
| J.T. Berkley Reserve ⚠️ | Port Phillip › Elwood | 1 |
| Parc de Bayside (5) ⚠️ | Bayside › Brighton | 1 |
| Parc de Bayside (7) ⚠️ | Bayside › Brighton | 1 |
| Little Brighton Reserve ⚠️ | Bayside › Brighton East | 1 |
| Parc de Port Phillip (15) ⚠️ | Port Phillip › Elwood | 1 |
| Parc de Bayside (11) ⚠️ | Bayside › Sandringham | 1 |
| Dorothy Laver Reserve East ⚠️ | Boroondara › Ashburton | 1 |
| Muswell Bend ⚠️ | Stonnington › Glen Iris | 1 |
| Parc de Boroondara (15) ⚠️ | Boroondara › Kew | 1 |
| Parc de City of Melbourne (24) ⚠️ | City of Melbourne › Docklands | 1 |
| Parc de Boroondara (17) ⚠️ | Boroondara › Canterbury | 1 |
| Parc de Boroondara (20) ⚠️ | Boroondara › Deepdene | 1 |
| Parc de Boroondara (23) ⚠️ | Boroondara › Kew | 1 |
| Parc de Boroondara (24) ⚠️ | Boroondara › Kew | 1 |
| Parc de Boroondara (25) ⚠️ | Boroondara › Kew East | 1 |
| Burwood Reserve ⚠️ | Boroondara › Glen Iris | 1 |
| Cyril Letts Reserve ⚠️ | Port Phillip › Port Melbourne | 1 |
| McDonald Reserve ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Bay Road Heathland Sanctuary ⚠️ | Bayside › Sandringham | 1 |
| Banksia Reserve ⚠️ | Bayside › Beaumaris | 1 |
| WF Vale Reserve ⚠️ | Bayside › Beaumaris | 1 |
| Hyde Park ⚠️ | Boroondara › Kew East | 1 |
| Forêt de Boroondara (3) ⚠️ | Boroondara › Kew | 1 |
| Nursery Enclosure ⚠️ | City of Melbourne › Flemington | 1 |
| Campbell Reserve ⚠️ | Merri-bek › Coburg | 1 |
| Carlton Housing Estate ⚠️ | City of Melbourne › Carlton | 1 |
| Parc de Boroondara (30) ⚠️ | Boroondara › Camberwell | 1 |
| Parc de Boroondara (32) ⚠️ | Boroondara › Camberwell | 1 |
| Parc de Hobsons Bay (6) ⚠️ | Hobsons Bay › Williamstown | 1 |
| Bois de Yarra ⚠️ | Yarra › Richmond | 1 |
| Bois de Yarra (2) ⚠️ | Yarra › Richmond | 1 |
| Parc de Yarra (4) ⚠️ | Yarra › Burnley | 1 |
| Smart Street Reserve ⚠️ | Boroondara › Hawthorn | 1 |
| Edwards Reserve ⚠️ | Hobsons Bay › South Kingsville | 1 |
| Loys Paddock ⚠️ | Yarra › Burnley | 1 |
| Parc de Stonnington (23) ⚠️ | Stonnington › South Yarra | 1 |
| Jolimont Reserve ⚠️ | City of Melbourne › East Melbourne | 1 |
| Parc de Darebin (4) ⚠️ | Darebin › Northcote | 1 |
| Grovesland Reserve ⚠️ | Darebin › Northcote | 1 |
| Merri Creek Linear Reserve ⚠️ | Yarra › Fitzroy North | 1 |
| Parc de Darebin (5) ⚠️ | Darebin › Northcote | 1 |
| Merri Creek Reserve ⚠️ | Merri-bek › Fitzroy North | 1 |
| Sandstone Point Reserve ⚠️ | Hobsons Bay › Seabrook | 1 |
| Parc de Boroondara (37) ⚠️ | Boroondara › Kew East | 1 |
| Beaurepaire Reserve ⚠️ | Maribyrnong › Footscray | 1 |
| Parc de Hobsons Bay (9) ⚠️ | Hobsons Bay › Newport | 1 |
| Edgars Creek Reserve ⚠️ | Darebin › Reservoir | 1 |
| Leigh Park ⚠️ | Boroondara › Balwyn North | 1 |
| Parc de Bayside (14) ⚠️ | Bayside › Sandringham | 1 |
| Warburton Road Reserve ⚠️ | Boroondara › Canterbury | 1 |
| Parc de Boroondara (40) ⚠️ | Stonnington › Malvern East | 1 |
| Smiley Crescent Reserve ⚠️ | Moonee Valley › Essendon West | 1 |
| Parc de Bayside (17) ⚠️ | Bayside › Black Rock | 1 |
| Parc de Bayside (18) ⚠️ | Bayside › Beaumaris | 1 |
| A. W. Knight Reserve ⚠️ | Hobsons Bay › Altona Meadows | 1 |
| Royal Avenue Reserve ⚠️ | Bayside › Sandringham | 1 |
| Balcombe Park Reserve ⚠️ | Bayside › Beaumaris | 1 |
| Inner Circle-Mark Street Reserve ⚠️ | Yarra › Fitzroy North | 1 |
| Barry Jones Park ⚠️ | Hobsons Bay › Seabrook | 1 |
| Tooronga Park ⚠️ | Stonnington › Malvern | 1 |
| Clarinda Park ⚠️ | Moonee Valley › Essendon | 1 |
| Hardy Gallagher Reserve ⚠️ | Yarra › Princes Hill | 1 |
| A H Capp Reserve ⚠️ | Darebin › Preston | 1 |
| Bois de Darebin ⚠️ | Merri-bek › Brunswick East | 1 |
| Parc de Hobsons Bay (12) ⚠️ | Hobsons Bay › Seabrook | 1 |
| Warner Reserve (2) ⚠️ | Boroondara › Ashburton | 1 |
| Reservoir Linear Reserve ⚠️ | Darebin › Reservoir | 1 |
| J. S. Grey Reserve ⚠️ | Darebin › Preston | 1 |
| HP Zwar Park ⚠️ | Darebin › Preston | 1 |
| Parc de Hobsons Bay (13) ⚠️ | Hobsons Bay › Seabrook | 1 |
| Kings Business Park ⚠️ | City of Melbourne › Southbank | 1 |
| Gardiners Creek Reserve (2) ⚠️ | Boroondara › Hawthorn East | 1 |
| Armadale Reserve ⚠️ | Stonnington › Armadale | 1 |
| Victory Square ⚠️ | Stonnington › Armadale | 1 |
| Bois de Bayside (28) ⚠️ | Bayside › Beaumaris | 1 |
| Bois de Bayside (34) ⚠️ | Bayside › Black Rock | 1 |
| Parc de Stonnington (24) ⚠️ | Stonnington › Toorak | 1 |
| F Cox Reserve ⚠️ | Merri-bek › Coburg North | 1 |
| Preston City Oval ⚠️ | Darebin › Preston | 1 |
| Sandford Grove Reserve ⚠️ | Maribyrnong › Yarraville | 1 |
| Etzel Street Reserve ⚠️ | Moonee Valley › Airport West | 1 |
| Parc de Moonee Valley (57) ⚠️ | Moonee Valley › Airport West | 1 |
| Ian J McWilliams Park ⚠️ | Moonee Valley › Essendon West | 1 |
| Parc de Merri-bek (23) ⚠️ | Merri-bek | 1 |
| Parc de Moonee Valley (79) ⚠️ | Merri-bek › Oak Park | 1 |
| Windsor Reserve ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Edgars Creek Linear Reserve ⚠️ | Darebin › Reservoir | 1 |
| Burton Crescent Reserve ⚠️ | Maribyrnong › Maribyrnong | 1 |
| KC White Reserve ⚠️ | Hobsons Bay › Williamstown North | 1 |
| Mercantile Parade South Reserve ⚠️ | City of Melbourne › Kensington | 1 |
| Parc de Maribyrnong (15) ⚠️ | Maribyrnong › Maribyrnong | 1 |
| W H Robinson Reserve ⚠️ | Darebin › Preston | 1 |
| Edgars Creek Corridor ⚠️ | Darebin › Reservoir | 1 |
| SJ Clement Reserve ⚠️ | Hobsons Bay › Altona North | 1 |
| Thomas Oval ⚠️ | Stonnington › South Yarra | 1 |
| Bois de Port Phillip (9) ⚠️ | Port Phillip › Port Melbourne | 1 |
| D. N. Duane Reserve ⚠️ | Hobsons Bay | 1 |
| Rowan & Almond Avenue Reserve ⚠️ | Hobsons Bay | 1 |
| Glen Huntly Park ⚠️ | Glen Eira › Caulfield East | 1 |
| Parc de Darebin (14) ⚠️ | Darebin | 1 |
| Bush Reserve ⚠️ | Merri-bek › Coburg | 1 |
| Bois de Darebin (3) ⚠️ | Darebin | 1 |
| Ron Barassi Senior Park ⚠️ | City of Melbourne › Docklands | 1 |
| Toorak Park ⚠️ | Stonnington › Armadale | 1 |
| C.W. Kirkwood Reserve ⚠️ | Darebin › Kingsbury | 1 |
| Parc de Hobsons Bay (16) ⚠️ | Hobsons Bay › Newport | 1 |
| Buckingham Reserve ⚠️ | Port Phillip › Port Melbourne | 1 |
| Parc de Hobsons Bay (18) ⚠️ | Hobsons Bay › Altona Meadows | 1 |
| Bois de Bayside (43) ⚠️ | Bayside › Beaumaris | 1 |
| Mappin Reserve ⚠️ | Maribyrnong › Seddon | 1 |
| J. J. Stewart Reserve ⚠️ | Hobsons Bay › Altona Meadows | 1 |
| Parc de Bayside (28) ⚠️ | Bayside › Sandringham | 1 |
| Bois de Maribyrnong (3) ⚠️ | Maribyrnong › Yarraville | 1 |
| Newquay Central Park ⚠️ | City of Melbourne › Docklands | 1 |
| Weaver Reserve ⚠️ | Hobsons Bay › Altona | 1 |
| G. Dendulk Reserve (2) ⚠️ | Hobsons Bay › Altona | 1 |
| Bois de Boroondara ⚠️ | Boroondara › Kew | 1 |
| Parc de Boroondara (54) ⚠️ | Boroondara › Kew | 1 |
| Parc de Boroondara (55) ⚠️ | Boroondara › Kew | 1 |
| Bois de Hobsons Bay ⚠️ | Hobsons Bay › Altona North | 1 |
| Bois de Bayside (46) ⚠️ | Bayside › Sandringham | 1 |
| Cummings Reserve ⚠️ | Port Phillip › St Kilda West | 1 |
| Bois de Moonee Valley (5) ⚠️ | Moonee Valley › Strathmore | 1 |
| Bois de Bayside (48) ⚠️ | Bayside › Brighton | 1 |
| Napier Waller Reserve ⚠️ | — | 1 |
| Parc de Darebin (19) ⚠️ | Darebin › Reservoir | 1 |
| Cheddar Road East Linear Reserve ⚠️ | Darebin › Reservoir | 1 |
| Cheddar Road East Linear Reserve (2) ⚠️ | Darebin › Reservoir | 1 |
| Parc de Darebin (20) ⚠️ | Darebin › Northcote | 1 |
| Stony Creek Linear Reserve ⚠️ | Maribyrnong › West Footscray | 1 |
| Swaby Square ⚠️ | Maribyrnong › Footscray | 1 |
| Mascoma Street Reserve ⚠️ | Moonee Valley › Strathmore Heights | 1 |
| Mernda Railway Line Linear Reserve ⚠️ | Darebin › Thornbury | 1 |
| Parc de Boroondara (59) ⚠️ | Boroondara › Kew East | 1 |
| Susan Walsh Reserve ⚠️ | Darebin › Fairfield | 1 |
| Bois de Yarra (5) ⚠️ | Yarra › Burnley | 1 |
| Bois de Yarra (7) ⚠️ | Yarra › Burnley | 1 |
| Bois de Yarra (8) ⚠️ | Yarra › Burnley | 1 |
| Bois de Yarra (10) ⚠️ | Yarra › Burnley | 1 |
| Bois de Boroondara (11) ⚠️ | Boroondara › Kew | 1 |
| Bois de Boroondara (12) ⚠️ | Boroondara › Kew | 1 |
| Bois de Bayside (52) ⚠️ | Bayside › Hampton | 1 |
| Parc de Bayside (30) ⚠️ | Bayside | 1 |
| Parc de Moonee Valley (89) ⚠️ | Moonee Valley › Strathmore | 1 |
| Parc de Moonee Valley (90) ⚠️ | Merri-bek › Pascoe Vale | 1 |
| Parc de Yarra (29) ⚠️ | Yarra › Abbotsford | 1 |
| Bois de Bayside (58) ⚠️ | Bayside | 1 |
| Bois de Bayside (59) ⚠️ | Bayside | 1 |
| Bois de Bayside (60) ⚠️ | Bayside | 1 |
| Oakdene Grove Reserve ⚠️ | Hobsons Bay › Altona Meadows | 1 |
| Dickenson Street Walkway ⚠️ | Hobsons Bay › Altona Meadows | 1 |
| Parc de Hobsons Bay (31) ⚠️ | Hobsons Bay › Altona | 1 |
| Buluk Park ⚠️ | City of Melbourne › Docklands | 1 |
| Bois de City of Melbourne (27) ⚠️ | City of Melbourne › Southbank | 1 |
| Parc de City of Melbourne (60) ⚠️ | City of Melbourne › Southbank | 1 |
| Parc de Moonee Valley (93) ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Parc de Moonee Valley (94) ⚠️ | Moonee Valley › Essendon Fields | 1 |
| Parc de Boroondara (64) ⚠️ | Boroondara › Hawthorn | 1 |
| Bois de Moonee Valley (6) ⚠️ | Merri-bek › Oak Park | 1 |
| Bois de Bayside (64) ⚠️ | Bayside › Brighton East | 1 |
| Forêt de City of Melbourne (57) ⚠️ | City of Melbourne › Melbourne | 1 |
| The Wedge ⚠️ | Glen Eira › Caulfield East | 1 |
| Forêt de Bayside (18) ⚠️ | Bayside › Black Rock | 1 |
| Forêt de Bayside (25) ⚠️ | Bayside › Black Rock | 1 |
| Forêt de Bayside (41) ⚠️ | Bayside › Beaumaris | 1 |
| Bois de Yarra (14) ⚠️ | Yarra › Fairfield | 1 |
| Bois de Darebin (17) ⚠️ | Darebin › Northcote | 1 |
| Market Street Park ⚠️ | City of Melbourne › Melbourne | 1 |
| Parc de Merri-bek (37) ⚠️ | Merri-bek › Coburg North | 1 |
| Isaac Little Reserve ⚠️ | Moonee Valley › Flemington | 1 |
| Forêt de Maribyrnong (4) ⚠️ | Maribyrnong › Footscray | 1 |
| Bois de Maribyrnong (9) ⚠️ | Maribyrnong › Footscray | 1 |
| Parc de Hobsons Bay (34) ⚠️ | Hobsons Bay › Altona | 1 |
| Forêt de Bayside (43) ⚠️ | Bayside | 1 |
| Forêt de Bayside (52) ⚠️ | Bayside | 1 |
| Forêt de Bayside (54) ⚠️ | Bayside | 1 |
| Kirrip Park ⚠️ | Port Phillip › South Melbourne | 1 |
| Parc de Merri-bek (47) ⚠️ | Merri-bek › Coburg | 1 |
| Bois de Merri-bek (19) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Merri-bek (20) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Merri-bek (27) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Merri-bek (28) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Merri-bek (30) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Merri-bek (34) ⚠️ | Merri-bek › Glenroy | 1 |
| Bois de Yarra (17) ⚠️ | Yarra › Alphington | 1 |
| Bois de Yarra (22) ⚠️ | Yarra › Alphington | 1 |
| Bois de Yarra (35) ⚠️ | Yarra › Alphington | 1 |
| Parc de Moonee Valley (97) ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Tea Gardens Reserve ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Parc de Moonee Valley (98) ⚠️ | Moonee Valley › Avondale Heights | 1 |
| Bois de Merri-bek (40) ⚠️ | Merri-bek › Coburg North | 1 |
| Bois de Maribyrnong (52) ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Bois de Maribyrnong (53) ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Bois de Maribyrnong (62) ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Bois de Maribyrnong (66) ⚠️ | Maribyrnong › Maribyrnong | 1 |
| Forêt de Boroondara (6) ⚠️ | Boroondara › Kew East | 1 |
| Forêt de Boroondara (12) ⚠️ | Boroondara › Kew East | 1 |
| Forêt de Boroondara (21) ⚠️ | Boroondara › Kew East | 1 |
| Bois de Maribyrnong (73) ⚠️ | Maribyrnong › Maidstone | 1 |
| Bois de Maribyrnong (76) ⚠️ | Maribyrnong › Maidstone | 1 |
| Bois de Maribyrnong (80) ⚠️ | Maribyrnong › Maidstone | 1 |
| Warun Biik ⚠️ | City of Melbourne › Kensington | 1 |
| John Hall Reserve ⚠️ | Darebin | 1 |
| Bois de Yarra (60) ⚠️ | Yarra › Fairfield | 1 |
| Bois de Glen Eira (3) ⚠️ | Glen Eira › Murrumbeena | 1 |
| Bois de Hobsons Bay (16) ⚠️ | Hobsons Bay | 1 |
| Woolhouse Reserve ⚠️ | Darebin › Northcote | 1 |
| Tote Park ⚠️ | Moonee Valley › Moonee Ponds | 1 |
| Parc de Boroondara (79) ⚠️ | Boroondara › Balwyn North | 1 |
| Bois de City of Melbourne (79) ⚠️ | City of Melbourne › Parkville | 1 |
| Bois de City of Melbourne (82) ⚠️ | City of Melbourne › Parkville | 1 |
| Bois de City of Melbourne (83) ⚠️ | City of Melbourne › Parkville | 1 |
| Parc de Bayside (43) ⚠️ | Bayside | 1 |
| Parc de Hobsons Bay (39) ⚠️ | Hobsons Bay › Altona North | 1 |
| Fourth Street Reserve ⚠️ | Bayside › Black Rock | 1 |
| Dublin Avenue Reserve ⚠️ | Moonee Valley › Strathmore | 1 |
| Yubup Park ⚠️ | Merri-bek › Brunswick | 1 |
| Bois de Stonnington (11) ⚠️ | Stonnington › Malvern East | 1 |
| Bois de Stonnington (12) ⚠️ | Stonnington › Malvern East | 1 |
| Bois de City of Melbourne (93) ⚠️ | City of Melbourne › East Melbourne | 1 |
| Bois de Boroondara (40) ⚠️ | Boroondara › Balwyn | 1 |
| Rifle Range Reserve ⚠️ | Hobsons Bay › Williamstown | 1 |
| Bois de Boroondara (46) ⚠️ | Boroondara › Kew | 1 |
| Bois de Boroondara (53) ⚠️ | Boroondara › Hawthorn | 1 |
| Parc de City of Melbourne (91) ⚠️ | City of Melbourne › Southbank | 1 |
| Bois de Darebin (143) ⚠️ | Darebin | 1 |
| Parc de Boroondara (86) ⚠️ | Boroondara › Canterbury | 1 |
| Springthorpe Reserve ⚠️ | Darebin | 1 |
| Parc de Boroondara (90) ⚠️ | Boroondara › Glen Iris | 1 |
| Parc de Bayside (48) ⚠️ | Bayside › Highett | 1 |
| Rockingham Reserve ⚠️ | Boroondara › Kew | 1 |
| Parc de Hobsons Bay (55) ⚠️ | Hobsons Bay › Altona | 1 |
| Bois de Bayside (75) ⚠️ | Bayside | 1 |
| Bois de Bayside (116) ⚠️ | Bayside | 1 |
| Footscray Community Park ⚠️ | Maribyrnong › Footscray | 1 |
| Walsh Reserve ⚠️ | Darebin › Preston | 1 |
| Parc de Stonnington (43) ⚠️ | Stonnington › Malvern East | 1 |
| Parc de Stonnington (45) ⚠️ | Stonnington › Malvern East | 1 |
| Leamington Street Wetlands ⚠️ | Darebin › Reservoir | 1 |
| Quarry Reserve (3) ⚠️ | Hobsons Bay › Williamstown North | 1 |
| Hosken Reserve ⚠️ | Merri-bek › Coburg North | 1 |
| Central Creek Linear Reserve ⚠️ | Darebin › Reservoir | 1 |
| Bois de Yarra (76) ⚠️ | Yarra › Fairfield | 1 |
| Point Park (2) ⚠️ | City of Melbourne › Docklands | 1 |
| Jacobs Reserve ⚠️ | Merri-bek › Brunswick West | 1 |
| Bois de Yarra (77) ⚠️ | Yarra › Alphington | 1 |
| Bois de Bayside (121) ⚠️ | Bayside | 1 |

2 208 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 2962 parc(s) hors de la fenêtre 10–125 cellules (2959 trop petit(s), 3 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 114 |
| airport | 57 |
| prison | 4 |
| **Total déclaré** | **175** |
| dont dans une zone de ce territoire | 175 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Laverton | 58 |
| Essendon Fields | 57 |
| Moonee Valley | 57 |
| Maribyrnong | 48 |
| Maribyrnong | 48 |
| City of Melbourne | 12 |
| Port Melbourne | 5 |
| Parkville | 4 |
| Southbank | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
