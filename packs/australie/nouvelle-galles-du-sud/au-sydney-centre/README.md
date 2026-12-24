# Sydney (centre)

Pack `au-sydney-centre` · version 1.1.0 · grille 200 m · Australie › Nouvelle-Galles du Sud

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 23 414 |
| dont restreintes (aéroport, militaire, prison) | 360 |
| dont sans chemin (aucune voie à moins de 60 m) | 50 |
| dont en forêt, sans chemin non plus | 2 118 |
| dont traversées par un cours d'eau, sans chemin non plus | 4 |
| Cellules retirées par le masque d'eau | 1 437 |
| Villes | 17 |
| Arrondissements et quartiers | 270 |
| Îles | 0 |
| Parcs | 4 525 |
| Repères pratiques | 23 283 |
| Lignes de transport en commun | 604 |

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

## Villes (17)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Northern Beaches | 9 998 | 986 | 9 012 | 0 | **9 012** | 14 (0 %) | 809 |
| Parramatta | 3 041 | 55 | 2 986 | 28 | **2 958** | 8 (0 %) | 604 |
| Bayside | 2 084 | 300 | 1 784 | 270 | **1 514** | 20 (1 %) | 336 |
| Ryde | 1 477 | 11 | 1 466 | 0 | **1 466** |  | 245 |
| Randwick | 1 357 | 51 | 1 306 | 30 | **1 276** | 1 (0 %) | 257 |
| Inner West | 1 276 | 19 | 1 257 | 6 | **1 251** | 1 (0 %) | 375 |
| City of Sydney | 962 | 9 | 953 | 15 | **938** | 1 (0 %) | 493 |
| Willoughby | 809 | 1 | 808 | 0 | **808** |  | 173 |
| Canada Bay | 730 | 3 | 727 | 0 | **727** | 4 (1 %) | 153 |
| Strathfield | 508 | 0 | 508 | 0 | **508** |  | 69 |
| Woollahra | 446 | 1 | 445 | 4 | **441** | 1 (0 %) | 193 |
| North Sydney | 385 | 0 | 385 | 2 | **383** |  | 329 |
| Lane Cove | 379 | 0 | 379 | 0 | **379** |  | 112 |
| Waverley | 340 | 0 | 340 | 0 | **340** |  | 75 |
| Mosman | 320 | 1 | 319 | 5 | **314** |  | 102 |
| Burwood | 261 | 0 | 261 | 0 | **261** |  | 35 |
| Hunters Hill | 200 | 0 | 200 | 0 | **200** |  | 73 |

## Arrondissements et quartiers (270)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Ku-ring-gai Chase | northern-beaches-nsw | 3 294 | 99 | 3 195 | 0 | **3 195** |  | 2 |
| Ingleside | northern-beaches-nsw | 661 | 3 | 658 | 0 | **658** | 10 (2 %) | 24 |
| Belrose | northern-beaches-nsw | 506 | 1 | 505 | 0 | **505** |  | 42 |
| Mascot | bayside-nsw | 429 | 16 | 413 | 276 | **137** |  | 42 |
| Terrey Hills | northern-beaches-nsw | 325 | 0 | 325 | 0 | **325** | 1 (0 %) | 20 |
| Mosman | mosman-nsw | 320 | 1 | 319 | 5 | **314** |  | 102 |
| Carlingford | parramatta-nsw | 310 | 0 | 310 | 0 | **310** |  | 46 |
| Frenchs Forest | northern-beaches-nsw | 301 | 0 | 301 | 0 | **301** |  | 57 |
| Ryde | ryde-nsw | 257 | 0 | 257 | 0 | **257** |  | 43 |
| Epping | parramatta-nsw | 249 | 0 | 249 | 0 | **249** |  | 34 |
| Macquarie Park | ryde-nsw | 248 | 0 | 248 | 0 | **248** |  | 30 |
| Oxford Falls | northern-beaches-nsw | 241 | 0 | 241 | 0 | **241** |  | 3 |
| Strathfield | strathfield-nsw | 234 | 0 | 234 | 0 | **234** |  | 29 |
| Cromer | northern-beaches-nsw | 230 | 1 | 229 | 0 | **229** |  | 43 |
| Allambie Heights | northern-beaches-nsw | 235 | 9 | 226 | 0 | **226** |  | 26 |
| Sydney Olympic Park | parramatta-nsw | 238 | 16 | 222 | 18 | **204** | 1 (0 %) | 132 |
| Maroubra | randwick-nsw | 214 | 3 | 211 | 0 | **211** |  | 35 |
| Marrickville | inner-west-nsw | 213 | 4 | 209 | 0 | **209** |  | 41 |
| Manly | northern-beaches-nsw | 205 | 6 | 199 | 0 | **199** | 1 (1 %) | 28 |
| North Rocks | parramatta-nsw | 199 | 0 | 199 | 0 | **199** |  | 44 |
| Randwick | randwick-nsw | 195 | 2 | 193 | 16 | **177** |  | 21 |
| Avalon Beach | northern-beaches-nsw | 196 | 5 | 191 | 0 | **191** |  | 32 |
| North Parramatta | parramatta-nsw | 192 | 3 | 189 | 0 | **189** |  | 14 |
| Parramatta | parramatta-nsw | 197 | 9 | 188 | 0 | **188** |  | 93 |
| Duffys Forest | northern-beaches-nsw | 189 | 2 | 187 | 0 | **187** | 1 (1 %) | 12 |
| North Ryde | ryde-nsw | 189 | 2 | 187 | 0 | **187** |  | 25 |
| Eastwood | ryde-nsw | 186 | 0 | 186 | 0 | **186** |  | 35 |
| Concord | canada-bay-nsw | 183 | 1 | 182 | 0 | **182** | 4 (2 %) | 26 |
| Chatswood | willoughby-nsw | 179 | 1 | 178 | 0 | **178** |  | 43 |
| Mona Vale | northern-beaches-nsw | 179 | 5 | 174 | 0 | **174** |  | 41 |
| Toongabbie | parramatta-nsw | 175 | 2 | 173 | 0 | **173** |  | 21 |
| Winston Hills | parramatta-nsw | 170 | 0 | 170 | 0 | **170** |  | 28 |
| Forestville | northern-beaches-nsw | 165 | 0 | 165 | 0 | **165** |  | 24 |
| Killarney Heights | northern-beaches-nsw | 158 | 0 | 158 | 0 | **158** |  | 11 |
| Bexley | bayside-nsw | 154 | 0 | 154 | 0 | **154** |  | 18 |
| Northmead | parramatta-nsw | 154 | 0 | 154 | 0 | **154** |  | 16 |
| Warriewood | northern-beaches-nsw | 150 | 6 | 144 | 0 | **144** |  | 43 |
| Ermington | parramatta-nsw | 144 | 0 | 144 | 0 | **144** |  | 30 |
| Marsfield | ryde-nsw | 142 | 0 | 142 | 0 | **142** |  | 24 |
| Matraville | randwick-nsw | 132 | 0 | 132 | 0 | **132** |  | 15 |
| Malabar | randwick-nsw | 133 | 2 | 131 | 14 | **117** |  | 9 |
| Gladesville | ryde-nsw | 130 | 0 | 130 | 0 | **130** |  | 15 |
| Hunters Hill | hunters-hill-nsw | 129 | 0 | 129 | 0 | **129** |  | 33 |
| West Ryde | ryde-nsw | 127 | 0 | 127 | 0 | **127** |  | 18 |
| Ashfield | inner-west-nsw | 126 | 0 | 126 | 0 | **126** |  | 30 |
| Alexandria | city-of-sydney-nsw | 129 | 4 | 125 | 0 | **125** |  | 29 |
| Newport | northern-beaches-nsw | 134 | 9 | 125 | 0 | **125** |  | 27 |
| Rydalmere | parramatta-nsw | 129 | 4 | 125 | 0 | **125** |  | 27 |
| Bayview | northern-beaches-nsw | 129 | 5 | 124 | 0 | **124** | 1 (1 %) | 48 |
| Banksmeadow | bayside-nsw | 125 | 1 | 124 | 0 | **124** | 6 (5 %) | 19 |
| Rosehill | parramatta-nsw | 124 | 2 | 122 | 0 | **122** | 4 (3 %) | 4 |
| Elanora Heights | northern-beaches-nsw | 121 | 1 | 120 | 0 | **120** |  | 16 |
| Dee Why | northern-beaches-nsw | 123 | 11 | 112 | 0 | **112** |  | 14 |
| Seaforth | northern-beaches-nsw | 112 | 0 | 112 | 0 | **112** |  | 30 |
| Sans Souci | bayside-nsw | 171 | 59 | 112 | 0 | **112** |  | 24 |
| Vaucluse | woollahra-nsw | 112 | 1 | 111 | 0 | **111** |  | 32 |
| Strathfield South | strathfield-nsw | 111 | 0 | 111 | 0 | **111** |  | 10 |
| North Narrabeen | northern-beaches-nsw | 111 | 3 | 108 | 0 | **108** |  | 31 |
| Botany | bayside-nsw | 113 | 5 | 108 | 0 | **108** |  | 17 |
| Westmead | parramatta-nsw | 109 | 2 | 107 | 0 | **107** |  | 23 |
| Sydney | city-of-sydney-nsw | 106 | 0 | 106 | 0 | **106** |  | 63 |
| Arncliffe | bayside-nsw | 105 | 1 | 104 | 0 | **104** | 1 (1 %) | 74 |
| Northbridge | willoughby-nsw | 100 | 0 | 100 | 0 | **100** |  | 21 |
| Beacon Hill | northern-beaches-nsw | 100 | 0 | 100 | 0 | **100** |  | 22 |
| Kogarah | bayside-nsw | 100 | 0 | 100 | 0 | **100** |  | 10 |
| Silverwater | parramatta-nsw | 102 | 3 | 99 | 10 | **89** |  | 5 |
| Concord West | canada-bay-nsw | 96 | 0 | 96 | 0 | **96** |  | 11 |
| Leichhardt | inner-west-nsw | 96 | 1 | 95 | 0 | **95** |  | 32 |
| Rose Bay | woollahra-nsw | 95 | 0 | 95 | 0 | **95** | 1 (1 %) | 91 |
| Kensington | randwick-nsw | 96 | 1 | 95 | 0 | **95** |  | 25 |
| Lane Cove | lane-cove-nsw | 94 | 0 | 94 | 0 | **94** |  | 30 |
| Palm Beach | northern-beaches-nsw | 96 | 2 | 94 | 0 | **94** |  | 15 |
| Davidson | northern-beaches-nsw | 92 | 0 | 92 | 0 | **92** |  | 23 |
| Burwood | burwood-nsw | 92 | 0 | 92 | 0 | **92** |  | 11 |
| Artarmon | willoughby-nsw | 91 | 0 | 91 | 0 | **91** |  | 22 |
| Croydon Park | burwood-nsw | 91 | 0 | 91 | 0 | **91** |  | 16 |
| Collaroy | northern-beaches-nsw | 97 | 7 | 90 | 0 | **90** |  | 19 |
| Little Bay | randwick-nsw | 94 | 5 | 89 | 0 | **89** |  | 35 |
| Five Dock | canada-bay-nsw | 90 | 1 | 89 | 0 | **89** |  | 12 |
| Oatlands | parramatta-nsw | 90 | 1 | 89 | 0 | **89** | 1 (1 %) | 12 |
| Rockdale | bayside-nsw | 90 | 2 | 88 | 0 | **88** |  | 14 |
| Haberfield | inner-west-nsw | 88 | 1 | 87 | 0 | **87** |  | 13 |
| Drummoyne | canada-bay-nsw | 87 | 0 | 87 | 0 | **87** |  | 32 |
| Bellevue Hill | woollahra-nsw | 85 | 0 | 85 | 0 | **85** |  | 7 |
| Croydon | burwood-nsw | 85 | 0 | 85 | 0 | **85** |  | 16 |
| Castle Cove | willoughby-nsw | 83 | 0 | 83 | 0 | **83** |  | 16 |
| Brookvale | northern-beaches-nsw | 82 | 0 | 82 | 0 | **82** |  | 3 |
| Lane Cove North | lane-cove-nsw | 81 | 0 | 81 | 0 | **81** |  | 19 |
| Homebush | strathfield-nsw | 80 | 0 | 80 | 0 | **80** |  | 18 |
| Pagewood | bayside-nsw | 79 | 1 | 78 | 0 | **78** | 3 (4 %) | 18 |
| Lilyfield | inner-west-nsw | 77 | 0 | 77 | 0 | **77** |  | 35 |
| Kingsford | randwick-nsw | 76 | 0 | 76 | 0 | **76** |  | 9 |
| Narrabeen | northern-beaches-nsw | 163 | 89 | 74 | 0 | **74** |  | 16 |
| Dulwich Hill | inner-west-nsw | 72 | 0 | 72 | 0 | **72** |  | 26 |
| Rosebery | city-of-sydney-nsw | 70 | 0 | 70 | 0 | **70** |  | 15 |
| Centennial Park | randwick-nsw | 79 | 9 | 70 | 0 | **70** |  | 45 |
| Coogee | randwick-nsw | 70 | 0 | 70 | 0 | **70** |  | 15 |
| Balgowlah | northern-beaches-nsw | 69 | 0 | 69 | 0 | **69** |  | 6 |
| Moore Park | city-of-sydney-nsw | 68 | 0 | 68 | 0 | **68** | 1 (1 %) | 28 |
| Eastlakes | bayside-nsw | 73 | 7 | 66 | 0 | **66** | 2 (3 %) | 13 |
| Dundas Valley | parramatta-nsw | 65 | 0 | 65 | 0 | **65** |  | 14 |
| Lane Cove West | lane-cove-nsw | 64 | 0 | 64 | 0 | **64** |  | 14 |
| Freshwater | northern-beaches-nsw | 64 | 1 | 63 | 0 | **63** |  | 17 |
| Glebe | city-of-sydney-nsw | 62 | 0 | 62 | 0 | **62** |  | 35 |
| Rozelle | inner-west-nsw | 62 | 0 | 62 | 0 | **62** | 1 (2 %) | 28 |
| St Peters | inner-west-nsw | 63 | 1 | 62 | 0 | **62** |  | 9 |
| Greenwich | lane-cove-nsw | 62 | 0 | 62 | 0 | **62** |  | 20 |
| Narraweena | northern-beaches-nsw | 61 | 0 | 61 | 0 | **61** |  | 11 |
| Cremorne | north-sydney-nsw | 60 | 0 | 60 | 0 | **60** |  | 27 |
| Paddington | woollahra-nsw | 59 | 0 | 59 | 5 | **54** |  | 21 |
| La Perouse | randwick-nsw | 60 | 1 | 59 | 0 | **59** |  | 16 |
| Balgowlah Heights | northern-beaches-nsw | 59 | 0 | 59 | 0 | **59** |  | 13 |
| Manly Vale | northern-beaches-nsw | 60 | 1 | 59 | 0 | **59** |  | 12 |
| Cammeray | north-sydney-nsw | 58 | 0 | 58 | 0 | **58** |  | 54 |
| Homebush West | strathfield-nsw | 58 | 0 | 58 | 0 | **58** |  | 11 |
| Camperdown | city-of-sydney-nsw | 56 | 0 | 56 | 0 | **56** |  | 40 |
| Tempe | inner-west-nsw | 67 | 11 | 56 | 0 | **56** |  | 11 |
| Balmain | inner-west-nsw | 56 | 0 | 56 | 0 | **56** |  | 31 |
| North Sydney | north-sydney-nsw | 56 | 0 | 56 | 0 | **56** |  | 36 |
| Willoughby | willoughby-nsw | 56 | 0 | 56 | 0 | **56** |  | 7 |
| Brighton-Le-Sands | bayside-nsw | 57 | 1 | 56 | 0 | **56** |  | 8 |
| Denistone | ryde-nsw | 56 | 0 | 56 | 0 | **56** |  | 10 |
| Telopea | parramatta-nsw | 56 | 0 | 56 | 0 | **56** |  | 14 |
| Port Botany | randwick-nsw | 81 | 26 | 55 | 0 | **55** |  | 1 |
| Annandale | inner-west-nsw | 55 | 1 | 54 | 0 | **54** |  | 22 |
| Newtown | inner-west-nsw | 54 | 0 | 54 | 0 | **54** |  | 25 |
| Castlecrag | willoughby-nsw | 52 | 0 | 52 | 0 | **52** |  | 19 |
| Dundas | parramatta-nsw | 52 | 0 | 52 | 0 | **52** |  | 11 |
| North Curl Curl | northern-beaches-nsw | 53 | 2 | 51 | 0 | **51** |  | 8 |
| Putney | ryde-nsw | 51 | 0 | 51 | 0 | **51** |  | 15 |
| Riverview | lane-cove-nsw | 49 | 0 | 49 | 0 | **49** |  | 10 |
| Bronte | waverley-nsw | 48 | 0 | 48 | 0 | **48** |  | 11 |
| Bexley North | bayside-nsw | 48 | 0 | 48 | 0 | **48** |  | 13 |
| Petersham | inner-west-nsw | 47 | 0 | 47 | 0 | **47** |  | 7 |
| Bilgola Plateau | northern-beaches-nsw | 47 | 0 | 47 | 0 | **47** |  | 6 |
| Collaroy Plateau | northern-beaches-nsw | 47 | 0 | 47 | 0 | **47** |  | 7 |
| Old Toongabbie | parramatta-nsw | 47 | 0 | 47 | 0 | **47** |  | 5 |
| Surry Hills | city-of-sydney-nsw | 46 | 0 | 46 | 0 | **46** |  | 16 |
| Woollahra | woollahra-nsw | 46 | 0 | 46 | 0 | **46** |  | 20 |
| East Ryde | ryde-nsw | 47 | 1 | 46 | 0 | **46** |  | 6 |
| Wollstonecraft | north-sydney-nsw | 45 | 0 | 45 | 0 | **45** |  | 28 |
| Neutral Bay | north-sydney-nsw | 45 | 0 | 45 | 0 | **45** |  | 44 |
| Naremburn | willoughby-nsw | 45 | 0 | 45 | 0 | **45** |  | 9 |
| Summer Hill | inner-west-nsw | 44 | 0 | 44 | 0 | **44** |  | 17 |
| Stanmore | inner-west-nsw | 44 | 0 | 44 | 0 | **44** |  | 8 |
| Fairlight | northern-beaches-nsw | 44 | 0 | 44 | 0 | **44** |  | 1 |
| North Balgowlah | northern-beaches-nsw | 44 | 0 | 44 | 0 | **44** |  | 5 |
| Redfern | city-of-sydney-nsw | 43 | 0 | 43 | 0 | **43** |  | 19 |
| Bondi Beach | waverley-nsw | 43 | 0 | 43 | 0 | **43** |  | 6 |
| South Coogee | randwick-nsw | 44 | 1 | 43 | 0 | **43** |  | 12 |
| Constitution Hill | parramatta-nsw | 44 | 1 | 43 | 0 | **43** |  | 8 |
| North Bondi | waverley-nsw | 42 | 0 | 42 | 0 | **42** |  | 11 |
| North Manly | northern-beaches-nsw | 43 | 1 | 42 | 0 | **42** |  | 9 |
| Waterloo | city-of-sydney-nsw | 40 | 0 | 40 | 0 | **40** |  | 24 |
| Bondi Junction | waverley-nsw | 40 | 0 | 40 | 0 | **40** |  | 10 |
| Monterey | bayside-nsw | 41 | 2 | 39 | 0 | **39** |  | 2 |
| Middle Cove | willoughby-nsw | 38 | 0 | 38 | 0 | **38** |  | 6 |
| Abbotsford | canada-bay-nsw | 38 | 0 | 38 | 0 | **38** |  | 7 |
| Chifley | randwick-nsw | 37 | 0 | 37 | 0 | **37** |  | 9 |
| Dover Heights | waverley-nsw | 36 | 0 | 36 | 0 | **36** |  | 6 |
| Longueville | lane-cove-nsw | 36 | 0 | 36 | 0 | **36** |  | 14 |
| Rhodes | canada-bay-nsw | 36 | 0 | 36 | 0 | **36** |  | 13 |
| North Strathfield | canada-bay-nsw | 36 | 0 | 36 | 0 | **36** |  | 2 |
| Melrose Park | ryde-nsw | 36 | 0 | 36 | 0 | **36** | 1 (3 %) | 3 |
| North Willoughby | willoughby-nsw | 35 | 0 | 35 | 0 | **35** |  | 3 |
| Russell Lea | canada-bay-nsw | 35 | 0 | 35 | 0 | **35** |  | 1 |
| Curl Curl | northern-beaches-nsw | 40 | 5 | 35 | 0 | **35** |  | 4 |
| Wheeler Heights | northern-beaches-nsw | 34 | 0 | 34 | 0 | **34** |  | 3 |
| Pyrmont | city-of-sydney-nsw | 33 | 0 | 33 | 0 | **33** |  | 24 |
| Banksia | bayside-nsw | 33 | 0 | 33 | 0 | **33** |  | 4 |
| Newington | parramatta-nsw | 33 | 0 | 33 | 0 | **33** |  | 13 |
| Darlinghurst | city-of-sydney-nsw | 32 | 0 | 32 | 0 | **32** |  | 15 |
| Chatswood West | willoughby-nsw | 32 | 0 | 32 | 0 | **32** |  | 13 |
| Church Point | northern-beaches-nsw | 33 | 1 | 32 | 0 | **32** |  | 7 |
| Clontarf | northern-beaches-nsw | 32 | 0 | 32 | 0 | **32** |  | 2 |
| Botany Bay | bayside-nsw | 1 267 | 1 235 | 32 | 0 | **32** | 8 (25 %) | 2 |
| Zetland | city-of-sydney-nsw | 31 | 0 | 31 | 0 | **31** |  | 18 |
| Erskineville | city-of-sydney-nsw | 31 | 0 | 31 | 0 | **31** |  | 24 |
| Queens Park | waverley-nsw | 31 | 0 | 31 | 0 | **31** |  | 11 |
| Double Bay | woollahra-nsw | 31 | 0 | 31 | 0 | **31** |  | 7 |
| Bardwell Park | bayside-nsw | 31 | 0 | 31 | 0 | **31** |  | 12 |
| Bondi | waverley-nsw | 30 | 0 | 30 | 0 | **30** |  | 2 |
| Clovelly | randwick-nsw | 30 | 1 | 29 | 0 | **29** |  | 7 |
| St Leonards | willoughby-nsw | 29 | 0 | 29 | 0 | **29** |  | 8 |
| Bardwell Valley | bayside-nsw | 30 | 1 | 29 | 0 | **29** |  | 7 |
| Waverton | north-sydney-nsw | 26 | 0 | 26 | 2 | **24** |  | 31 |
| Crows Nest | north-sydney-nsw | 26 | 0 | 26 | 0 | **26** |  | 12 |
| Denistone East | ryde-nsw | 26 | 0 | 26 | 0 | **26** |  | 9 |
| Enfield | burwood-nsw | 26 | 0 | 26 | 0 | **26** |  | 5 |
| Darling Point | woollahra-nsw | 25 | 0 | 25 | 0 | **25** |  | 9 |
| Phillip Bay | randwick-nsw | 25 | 0 | 25 | 0 | **25** | 1 (4 %) | 4 |
| Camellia | parramatta-nsw | 27 | 2 | 25 | 0 | **25** |  | 3 |
| Harris Park | parramatta-nsw | 24 | 0 | 24 | 0 | **24** |  | 5 |
| Watsons Bay | woollahra-nsw | 23 | 0 | 23 | 4 | **19** |  | 20 |
| Willoughby East | willoughby-nsw | 23 | 0 | 23 | 0 | **23** |  | 2 |
| Wolli Creek | bayside-nsw | 25 | 2 | 23 | 0 | **23** |  | 16 |
| Turrella | bayside-nsw | 24 | 1 | 23 | 0 | **23** |  | 3 |
| Meadowbank | ryde-nsw | 23 | 0 | 23 | 0 | **23** |  | 8 |
| Wentworth Point | parramatta-nsw | 23 | 0 | 23 | 0 | **23** |  | 5 |
| Lewisham | inner-west-nsw | 22 | 0 | 22 | 0 | **22** |  | 6 |
| Waverley | waverley-nsw | 22 | 0 | 22 | 0 | **22** |  | 2 |
| Pittwater | northern-beaches-nsw | 682 | 660 | 22 | 0 | **22** |  | 1 |
| Clyde | parramatta-nsw | 22 | 0 | 22 | 0 | **22** | 1 (5 %) | 1 |
| Potts Point | city-of-sydney-nsw | 22 | 1 | 21 | 10 | **11** |  | 3 |
| Eastgardens | bayside-nsw | 21 | 0 | 21 | 0 | **21** |  | 1 |
| Birchgrove | inner-west-nsw | 20 | 0 | 20 | 0 | **20** |  | 13 |
| Cabarita | canada-bay-nsw | 20 | 0 | 20 | 0 | **20** |  | 8 |
| Ultimo | city-of-sydney-nsw | 19 | 0 | 19 | 0 | **19** |  | 11 |
| Haymarket | city-of-sydney-nsw | 19 | 0 | 19 | 0 | **19** |  | 10 |
| Breakfast Point | canada-bay-nsw | 19 | 0 | 19 | 0 | **19** |  | 6 |
| Chiswick | canada-bay-nsw | 19 | 0 | 19 | 0 | **19** |  | 8 |
| Daceyville | bayside-nsw | 19 | 0 | 19 | 0 | **19** |  | 3 |
| Eveleigh | city-of-sydney-nsw | 18 | 0 | 18 | 0 | **18** |  | 11 |
| Chippendale | city-of-sydney-nsw | 18 | 0 | 18 | 0 | **18** |  | 6 |
| Whale Beach | northern-beaches-nsw | 20 | 2 | 18 | 0 | **18** |  | 3 |
| Scotland Island | northern-beaches-nsw | 19 | 1 | 18 | 0 | **18** |  | 8 |
| Morning Bay | northern-beaches-nsw | 18 | 0 | 18 | 0 | **18** |  |  |
| Kyeemagh | bayside-nsw | 21 | 3 | 18 | 0 | **18** |  | 6 |
| Woolwich | hunters-hill-nsw | 17 | 0 | 17 | 0 | **17** |  | 19 |
| Forest Lodge | city-of-sydney-nsw | 17 | 1 | 16 | 0 | **16** |  | 9 |
| Enmore | inner-west-nsw | 16 | 0 | 16 | 0 | **16** |  | 2 |
| Cremorne Point | north-sydney-nsw | 16 | 0 | 16 | 0 | **16** |  | 22 |
| Lovett Bay | northern-beaches-nsw | 16 | 0 | 16 | 0 | **16** |  |  |
| Queenscliff | northern-beaches-nsw | 17 | 1 | 16 | 0 | **16** |  | 5 |
| Sandringham | bayside-nsw | 16 | 0 | 16 | 0 | **16** |  | 2 |
| Ramsgate | bayside-nsw | 16 | 0 | 16 | 0 | **16** |  | 4 |
| Hillsdale | bayside-nsw | 16 | 0 | 16 | 0 | **16** |  | 3 |
| Tennyson Point | ryde-nsw | 16 | 0 | 16 | 0 | **16** |  | 3 |
| Darlington | city-of-sydney-nsw | 15 | 0 | 15 | 0 | **15** |  | 11 |
| Kirribilli | north-sydney-nsw | 15 | 0 | 15 | 0 | **15** |  | 20 |
| Bilgola Beach | northern-beaches-nsw | 16 | 1 | 15 | 0 | **15** |  | 4 |
| Ramsgate Beach | bayside-nsw | 15 | 0 | 15 | 0 | **15** |  | 2 |
| Woolloomooloo | city-of-sydney-nsw | 14 | 0 | 14 | 0 | **14** |  | 8 |
| Rodd Point | canada-bay-nsw | 14 | 0 | 14 | 0 | **14** |  | 4 |
| Clareville | northern-beaches-nsw | 14 | 0 | 14 | 0 | **14** |  | 5 |
| Cottage Point | northern-beaches-nsw | 14 | 0 | 14 | 0 | **14** |  |  |
| Tamarama | waverley-nsw | 13 | 0 | 13 | 0 | **13** |  | 8 |
| McMahons Point | north-sydney-nsw | 13 | 0 | 13 | 0 | **13** |  | 22 |
| Northwood | lane-cove-nsw | 13 | 0 | 13 | 0 | **13** |  | 3 |
| Point Piper | woollahra-nsw | 12 | 0 | 12 | 0 | **12** |  | 1 |
| Balmain East | inner-west-nsw | 11 | 0 | 11 | 0 | **11** |  | 17 |
| Wareemba | canada-bay-nsw | 11 | 0 | 11 | 0 | **11** |  | 2 |
| Canada Bay | canada-bay-nsw | 12 | 1 | 11 | 0 | **11** |  | 2 |
| Liberty Grove | canada-bay-nsw | 11 | 0 | 11 | 0 | **11** |  | 8 |
| Denistone West | ryde-nsw | 11 | 0 | 11 | 0 | **11** |  | 7 |
| Sydenham | inner-west-nsw | 10 | 0 | 10 | 0 | **10** |  | 8 |
| Edgecliff | woollahra-nsw | 10 | 0 | 10 | 0 | **10** |  | 2 |
| Henley | hunters-hill-nsw | 10 | 0 | 10 | 0 | **10** |  | 3 |
| Mortlake | canada-bay-nsw | 10 | 0 | 10 | 0 | **10** |  | 2 |
| Kurraba Point | north-sydney-nsw | 9 | 0 | 9 | 0 | **9** |  | 10 |
| Great Mackerel Beach | northern-beaches-nsw | 9 | 0 | 9 | 0 | **9** |  |  |
| Elizabeth Bay | city-of-sydney-nsw | 8 | 0 | 8 | 0 | **8** |  | 8 |
| Millers Point | city-of-sydney-nsw | 8 | 0 | 8 | 0 | **8** |  | 10 |
| Huntleys Point | hunters-hill-nsw | 8 | 0 | 8 | 0 | **8** |  | 8 |
| Huntleys Cove | hunters-hill-nsw | 8 | 0 | 8 | 0 | **8** |  | 7 |
| Burwood Heights | burwood-nsw | 8 | 0 | 8 | 0 | **8** |  |  |
| The Rocks | city-of-sydney-nsw | 7 | 0 | 7 | 0 | **7** |  | 6 |
| Milsons Point | north-sydney-nsw | 7 | 0 | 7 | 0 | **7** |  | 7 |
| Linley Point | lane-cove-nsw | 7 | 0 | 7 | 0 | **7** |  | 4 |
| Barangaroo | city-of-sydney-nsw | 7 | 1 | 6 | 0 | **6** |  | 16 |
| Rushcutters Bay | city-of-sydney-nsw | 6 | 0 | 6 | 0 | **6** |  | 3 |
| Lavender Bay | north-sydney-nsw | 6 | 0 | 6 | 0 | **6** |  | 16 |
| Currawong Beach | northern-beaches-nsw | 6 | 0 | 6 | 0 | **6** |  |  |
| Coasters Retreat | northern-beaches-nsw | 6 | 0 | 6 | 0 | **6** |  |  |
| Elvina Bay | northern-beaches-nsw | 6 | 0 | 6 | 0 | **6** |  |  |
| Dolls Point | bayside-nsw | 6 | 0 | 6 | 0 | **6** |  |  |
| Beaconsfield | city-of-sydney-nsw | 5 | 0 | 5 | 0 | **5** |  | 4 |
| McCarrs Creek | northern-beaches-nsw | 5 | 0 | 5 | 0 | **5** |  |  |
| Dawes Point | city-of-sydney-nsw | 3 | 0 | 3 | 0 | **3** |  | 6 |
| Middle Harbour | northern-beaches-nsw | 257 | 257 | 0 | 0 | **0** |  |  |

## Parcs (4525)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Northern Beaches (337) ⚠️ | Northern Beaches › Ku-ring-gai Chase | 3 846 |
| Bois de Northern Beaches (333) ⚠️ | Northern Beaches › Ingleside | 887 |
| Bois de Ku-ring-gai (175) ⚠️ | Ryde › Macquarie Park | 395 |
| Bois de Northern Beaches (334) | Northern Beaches › Killarney Heights | 123 |
| Bois de Northern Beaches (344) | Northern Beaches › Allambie Heights | 114 |
| Bidjigal Reserve | Parramatta › North Rocks | 106 |
| Bois de Northern Beaches (341) | Northern Beaches › Frenchs Forest | 75 |
| Centennial Park | Randwick › Centennial Park | 58 |
| Bois de Willoughby (24) | Willoughby › Castle Cove | 43 |
| Bois de Northern Beaches (3) | Northern Beaches › Ingleside | 32 |
| Bois de Northern Beaches (343) | Northern Beaches › Manly | 30 |
| Bois de Mosman (47) | Mosman › Mosman | 28 |
| Parc de Parramatta (26) | Parramatta › Sydney Olympic Park | 27 |
| Bois de Northern Beaches (336) | Northern Beaches › Manly | 23 |
| Bicentennial Park (3) | Parramatta › Sydney Olympic Park | 23 |
| Allenby Falls Park | Northern Beaches › Allambie Heights | 23 |
| Bois de Ku-ring-gai (4) | — | 22 |
| Bois de Northern Beaches (12) | Northern Beaches › Balgowlah Heights | 22 |
| Lake Parramatta Reserve (2) | Parramatta › North Parramatta | 22 |
| Callan Park | Inner West › Lilyfield | 22 |
| Parramatta Park | Parramatta › Parramatta | 22 |
| Bois de Ryde (16) | Parramatta › Epping | 20 |
| Bois de Willoughby (44) | Willoughby › Middle Cove | 20 |
| Heffron Park | Randwick › Maroubra | 17 |
| Bois de Northern Beaches (300) | Northern Beaches › Narrabeen | 17 |
| Headland Park | Mosman › Mosman | 17 |
| Bois de Northern Beaches (113) | Northern Beaches › Bayview | 16 |
| Parc de Parramatta (126) | Parramatta › Toongabbie | 15 |
| Bois de Northern Beaches (6) | Northern Beaches › Manly | 14 |
| Sydney Park | City of Sydney › Alexandria | 14 |
| Parc de Northern Beaches (3) | Northern Beaches › North Curl Curl | 13 |
| Bois de Ryde (19) | Ryde › Ryde | 13 |
| Bois de Northern Beaches (99) | Northern Beaches › Ingleside | 13 |
| Governor Phillip Park (2) | Northern Beaches › Palm Beach | 13 |
| Bois de Northern Beaches (346) | Northern Beaches › Palm Beach | 13 |
| Bois de Parramatta | Parramatta › Telopea | 12 |
| Sir Joseph Banks Park | Bayside › Botany | 12 |
| Parc de Parramatta (17) | Parramatta › North Parramatta | 12 |
| Bois de Northern Beaches (30) | Northern Beaches › Forestville | 12 |
| Ashton Park | Mosman › Mosman | 12 |
| Hunts Creek Reserve | Parramatta › Carlingford | 11 |
| Yaralla Estate | Canada Bay › Concord West | 11 |
| Bois de Northern Beaches (43) | Northern Beaches › Frenchs Forest | 11 |
| George Kendall Riverside Park | Parramatta › Ermington | 11 |
| Bois de Mosman (46) | Mosman › Mosman | 11 |
| Bois de Parramatta (227) | Parramatta › Northmead | 11 |
| McKay Reserve | Northern Beaches › Palm Beach | 10 |
| Mowbray Park | Willoughby › Lane Cove North | 10 |
| Bois de Ryde (26) | Ryde › North Ryde | 10 |
| Bois de Northern Beaches (101) | Northern Beaches › Ingleside | 10 |
| Blackman Park | Lane Cove › Lane Cove West | 10 |
| Bois de Willoughby (69) | Willoughby › Lane Cove North | 10 |
| Bois de Northern Beaches (340) | Northern Beaches › Ingleside | 10 |
| Parc de Northern Beaches ⚠️ | Northern Beaches › Warriewood | 9 |
| Bois de Canterbury-Bankstown (10) ⚠️ | Bayside › Bardwell Park | 9 |
| Parc de City of Sydney (25) ⚠️ | City of Sydney › Moore Park | 9 |
| Parc de Parramatta (106) ⚠️ | Parramatta › Sydney Olympic Park | 9 |
| Bois de Northern Beaches (332) ⚠️ | Northern Beaches › Manly | 9 |
| Bois de Willoughby (68) ⚠️ | Willoughby › Northbridge | 9 |
| Boronia Park (3) ⚠️ | Hunters Hill › Hunters Hill | 9 |
| Queens Park ⚠️ | Waverley › Queens Park | 8 |
| Bois de Parramatta (26) ⚠️ | Parramatta › Northmead | 8 |
| Bois de Northern Beaches (45) ⚠️ | Northern Beaches › Frenchs Forest | 8 |
| Flat Rock Gully ⚠️ | Willoughby › Cammeray | 8 |
| Nielsen Park ⚠️ | Woollahra › Vaucluse | 7 |
| Bois de Ryde (3) ⚠️ | Ryde › East Ryde | 7 |
| Meadowbank Park ⚠️ | Ryde › Meadowbank | 7 |
| Bois de Northern Beaches (105) ⚠️ | Northern Beaches › Ingleside | 7 |
| Parc de Parramatta (101) ⚠️ | Parramatta › Sydney Olympic Park | 7 |
| Upjohn Park ⚠️ | Parramatta › Rydalmere | 7 |
| Angophora Reserve (2) ⚠️ | Northern Beaches › Avalon Beach | 7 |
| Bois de Bayside (139) ⚠️ | Bayside › Botany | 7 |
| Civic Avenue Reserve ⚠️ | Bayside › Kogarah | 6 |
| Bois de Northern Beaches ⚠️ | Northern Beaches › Bilgola Beach | 6 |
| Tempe Reserve ⚠️ | Inner West › Tempe | 6 |
| Scarborough Park ⚠️ | Bayside › Kogarah | 6 |
| Bois de Hunters Hill (4) ⚠️ | Hunters Hill › Hunters Hill | 6 |
| Hudson District Park (East) ⚠️ | Strathfield › Strathfield | 6 |
| Bois de Ryde (4) ⚠️ | Ryde › North Ryde | 6 |
| Watergate Reserve ⚠️ | Willoughby › Castlecrag | 6 |
| Bois de Hunters Hill (6) ⚠️ | Hunters Hill › Hunters Hill | 6 |
| Greenwood Park ⚠️ | Ryde › Marsfield | 6 |
| Mason Park ⚠️ | Strathfield › Homebush | 6 |
| Majors Bay Reserve ⚠️ | Canada Bay › Concord | 6 |
| Bois de Canada Bay (8) ⚠️ | Canada Bay › Concord West | 6 |
| Bois de Lane Cove (24) ⚠️ | Lane Cove › Lane Cove West | 6 |
| Bois de Northern Beaches (328) ⚠️ | Northern Beaches › Cromer | 6 |
| Hyde Park ⚠️ | City of Sydney › Sydney | 6 |
| Blaxland Riverside Park ⚠️ | Parramatta › Sydney Olympic Park | 6 |
| St Leonards Park ⚠️ | North Sydney › North Sydney | 5 |
| Nolan Reserve ⚠️ | Northern Beaches › Manly Vale | 5 |
| Bois de North Sydney ⚠️ | North Sydney › Wollstonecraft | 5 |
| Waverley Park ⚠️ | Waverley › Bondi Junction | 5 |
| Mutch Park ⚠️ | Bayside › Pagewood | 5 |
| Batten Reserve ⚠️ | Lane Cove › Lane Cove North | 5 |
| Cowells Lane Reserve ⚠️ | Parramatta › Ermington | 5 |
| Bois de Canterbury-Bankstown (14) ⚠️ | — | 5 |
| Parc de Bayside (14) ⚠️ | Bayside › Ramsgate | 5 |
| Bois de Parramatta (27) ⚠️ | Parramatta › Rydalmere | 5 |
| Pembroke Park (2) ⚠️ | Ryde › Marsfield | 5 |
| Bois de Northern Beaches (106) ⚠️ | Northern Beaches › Ingleside | 5 |
| Bois de Northern Beaches (115) ⚠️ | Northern Beaches › Mona Vale | 5 |
| Bois de Ryde (38) ⚠️ | Ryde › Eastwood | 5 |
| Tempe Lands ⚠️ | Inner West › Tempe | 5 |
| Bois de Parramatta (143) ⚠️ | Parramatta › Rosehill | 5 |
| Bois de Ryde (57) ⚠️ | Ryde › East Ryde | 5 |
| Gore Creek Reserve ⚠️ | Lane Cove › Greenwich | 5 |
| St Lukes Park ⚠️ | Canada Bay › Concord | 5 |
| Cooper Park ⚠️ | Woollahra › Woollahra | 5 |
| Rushcutters Bay Park ⚠️ | Woollahra › Darling Point | 4 |
| Vaucluse House ⚠️ | Woollahra › Vaucluse | 4 |
| Moore Park ⚠️ | City of Sydney › Moore Park | 4 |
| Bois de Lane Cove ⚠️ | Lane Cove › Lane Cove West | 4 |
| Bois de Northern Beaches (4) ⚠️ | Northern Beaches › North Narrabeen | 4 |
| Cox Park ⚠️ | Parramatta › Carlingford | 4 |
| Galaringi Reserve ⚠️ | Parramatta › Carlingford | 4 |
| Ponds Creek Reserve ⚠️ | Parramatta › Dundas Valley | 4 |
| Hyde Park North ⚠️ | City of Sydney › Sydney | 4 |
| Five Dock Park ⚠️ | Canada Bay › Five Dock | 4 |
| Timbrell Park ⚠️ | Canada Bay › Five Dock | 4 |
| Bardwell Creek Reserve ⚠️ | Bayside › Bexley | 4 |
| Barton Park ⚠️ | Bayside › Banksia | 4 |
| Bois de Willoughby (3) ⚠️ | Willoughby › Chatswood | 4 |
| Bois de Lane Cove (13) ⚠️ | Lane Cove › Greenwich | 4 |
| Lane Cove Bushland Park ⚠️ | Lane Cove › Greenwich | 4 |
| Katandra Bushland Sanctuary ⚠️ | Northern Beaches › Ingleside | 4 |
| Bois de Randwick (8) ⚠️ | Randwick › Centennial Park | 4 |
| Waterloo Park (3) ⚠️ | Ryde › Marsfield | 4 |
| Waterworth Park ⚠️ | — | 4 |
| Bois de Parramatta (6) ⚠️ | Parramatta › Carlingford | 4 |
| Domain Crescent Precinct ⚠️ | City of Sydney › Sydney | 4 |
| North Ryde Common ⚠️ | Ryde › North Ryde | 4 |
| Tania Park ⚠️ | Northern Beaches › Balgowlah Heights | 4 |
| Aquatic Reserve ⚠️ | Northern Beaches › Frenchs Forest | 4 |
| Bois de Northern Beaches (34) ⚠️ | Northern Beaches › Brookvale | 4 |
| Rozelle Parklands ⚠️ | Inner West › Lilyfield | 4 |
| Lucknow Park ⚠️ | Ryde › Marsfield | 4 |
| Marri Badoo Reserve ⚠️ | Parramatta › Rydalmere | 4 |
| Ferndale Park ⚠️ | Willoughby › Chatswood | 4 |
| Bois de Woollahra (85) ⚠️ | Woollahra › Woollahra | 4 |
| Schaefer Park ⚠️ | Parramatta › Rydalmere | 4 |
| The Domain ⚠️ | City of Sydney › Sydney | 4 |
| Bois de Parramatta (175) ⚠️ | Parramatta › Northmead | 4 |
| Bois de Northern Beaches (268) ⚠️ | Northern Beaches › Ingleside | 4 |
| Parc de Parramatta (125) ⚠️ | Parramatta › Parramatta | 4 |
| Rowland Reserve ⚠️ | Northern Beaches › Mona Vale | 4 |
| Bois de North Sydney (178) ⚠️ | North Sydney › Cremorne | 4 |
| Prince Alfred Park ⚠️ | City of Sydney › Surry Hills | 3 |
| Lyne Park ⚠️ | Woollahra › Rose Bay | 3 |
| Airey Park ⚠️ | Strathfield › Homebush | 3 |
| Cromer Park ⚠️ | Northern Beaches › Cromer | 3 |
| Mays Hill ⚠️ | Parramatta › Parramatta | 3 |
| Doyle Ground ⚠️ | Parramatta › North Parramatta | 3 |
| Artarmon Reserve ⚠️ | Willoughby › Artarmon | 3 |
| Turimetta Headland Reserve ⚠️ | Northern Beaches › Warriewood | 3 |
| David Thomas Playing Fields ⚠️ | Northern Beaches › Manly Vale | 3 |
| Graham Reserve ⚠️ | Northern Beaches › Manly | 3 |
| Bois de Ryde ⚠️ | Ryde › Ryde | 3 |
| Belmore Park (2) ⚠️ | Parramatta › North Parramatta | 3 |
| North Rocks Park ⚠️ | Parramatta › Carlingford | 3 |
| Flora and Ritchie Roberts Reserve ⚠️ | Northern Beaches › Curl Curl | 3 |
| Darvall Park ⚠️ | Ryde › Denistone | 3 |
| Santa Rosa Park ⚠️ | Ryde › Ryde | 3 |
| Bicentennial Park ⚠️ | Bayside › Rockdale | 3 |
| Parc de Bayside (2) ⚠️ | Bayside › Brighton-Le-Sands | 3 |
| Parc de Canada Bay (6) ⚠️ | Canada Bay › Concord West | 3 |
| Equestrian Park ⚠️ | Bayside › Sans Souci | 3 |
| Quakers Hat Park ⚠️ | Mosman › Mosman | 3 |
| Balmoral Park ⚠️ | Mosman › Mosman | 3 |
| Bois de Ryde (2) ⚠️ | Ryde › Chatswood West | 3 |
| Croydon Park ⚠️ | Croydon Park | 3 |
| Henley Park (2) ⚠️ | Burwood › Enfield | 3 |
| Bronte Park ⚠️ | Waverley › Bronte | 3 |
| Fred Spurway Park ⚠️ | Parramatta › Carlingford | 3 |
| Gladesville Reserve ⚠️ | Hunters Hill › Henley | 3 |
| Arthur Byrne Reserve ⚠️ | Randwick › Maroubra | 3 |
| Bois de Mosman (2) ⚠️ | Mosman › Mosman | 3 |
| Bois de Northern Beaches (13) ⚠️ | Northern Beaches › Seaforth | 3 |
| Drummoyne Park ⚠️ | Canada Bay › Drummoyne | 3 |
| Queen Elizabeth Park ⚠️ | Canada Bay › Concord | 3 |
| Leichhardt Park ⚠️ | Inner West › Lilyfield | 3 |
| Bois de Hunters Hill (5) ⚠️ | Hunters Hill › Woolwich | 3 |
| Campbell Park ⚠️ | Canada Bay › Chiswick | 3 |
| Tennyson Park ⚠️ | Lane Cove › Lane Cove | 3 |
| Parc de Ryde (6) ⚠️ | Ryde › East Ryde | 3 |
| Lake Parramatta Reserve ⚠️ | Parramatta › North Parramatta | 3 |
| Jim Walsh Park ⚠️ | Ryde › Eastwood | 3 |
| Edna Hunt Sanctuary ⚠️ | Parramatta › Epping | 3 |
| Jones Park ⚠️ | Parramatta › Parramatta | 3 |
| Parc de City of Sydney (24) ⚠️ | City of Sydney › Moore Park | 3 |
| Bois de Cumberland (4) ⚠️ | Strathfield › Strathfield | 3 |
| Rowland Park ⚠️ | Bayside › Daceyville | 3 |
| Third Settlement Reserve ⚠️ | Parramatta › Old Toongabbie | 3 |
| Latham Park ⚠️ | Randwick › South Coogee | 3 |
| Bois de Northern Beaches (22) ⚠️ | Northern Beaches › Allambie Heights | 3 |
| Bois de Northern Beaches (25) ⚠️ | Northern Beaches › North Curl Curl | 3 |
| Bois de Northern Beaches (26) ⚠️ | Northern Beaches › Dee Why | 3 |
| Bois de Northern Beaches (31) ⚠️ | Northern Beaches › Collaroy | 3 |
| Bois de Parramatta (25) ⚠️ | Parramatta › Winston Hills | 3 |
| Bilarong Reserve ⚠️ | Northern Beaches › North Narrabeen | 3 |
| Bois de Mosman (10) ⚠️ | Mosman › Mosman | 3 |
| Bois de Northern Beaches (53) ⚠️ | Northern Beaches › Balgowlah | 3 |
| Randwick Environment Park ⚠️ | Randwick › Randwick | 3 |
| Hallstrom Park ⚠️ | Willoughby › Willoughby | 3 |
| Bois de Parramatta (34) ⚠️ | Parramatta | 3 |
| Parc de Parramatta (69) ⚠️ | Parramatta › Carlingford | 3 |
| Boondah Reserve ⚠️ | Northern Beaches › Warriewood | 3 |
| Nareen Park ⚠️ | Northern Beaches › North Narrabeen | 3 |
| Fern Creek Wildlife Protection Area ⚠️ | Northern Beaches › Warriewood | 3 |
| Mathews Street Reserve ⚠️ | Northern Beaches › Davidson | 3 |
| Bois de Ryde (24) ⚠️ | Ryde › Denistone | 3 |
| Dundas Park ⚠️ | Parramatta › Dundas Valley | 3 |
| Careel Bay Ovals ⚠️ | Northern Beaches › Avalon Beach | 3 |
| Bois de Northern Beaches (120) ⚠️ | Northern Beaches › Ingleside | 3 |
| Bois de Parramatta (97) ⚠️ | Parramatta › Northmead | 3 |
| Parc de Parramatta (100) ⚠️ | Parramatta › Sydney Olympic Park | 3 |
| Parc de Parramatta (102) ⚠️ | Parramatta › Sydney Olympic Park | 3 |
| Parc de Parramatta (103) ⚠️ | Parramatta › Sydney Olympic Park | 3 |
| Bois de Northern Beaches (136) ⚠️ | Northern Beaches › Beacon Hill | 3 |
| Astrolabe Park ⚠️ | Bayside › Pagewood | 3 |
| Bois de Randwick (47) ⚠️ | Randwick › La Perouse | 3 |
| Bois de Parramatta (180) ⚠️ | Parramatta › North Rocks | 3 |
| Bois de Northern Beaches (281) ⚠️ | Northern Beaches › Bilgola Beach | 3 |
| Bois de Parramatta (221) ⚠️ | Parramatta › Rydalmere | 3 |
| Morrison Bay Park ⚠️ | Ryde › Putney | 3 |
| Kellys Bush ⚠️ | Hunters Hill › Woolwich | 3 |
| Balls Head Reserve ⚠️ | North Sydney › Waverton | 3 |
| Bois de North Sydney (172) ⚠️ | North Sydney › Wollstonecraft | 3 |
| Cabarita Park ⚠️ | Canada Bay › Cabarita | 3 |
| Birchgrove Park ⚠️ | Inner West › Birchgrove | 3 |
| Riverglade Reserve ⚠️ | Hunters Hill › Huntleys Cove | 3 |
| Cintra Park Tennis and Sports Centre ⚠️ | Canada Bay › Concord | 3 |
| Domain Yurong Precinct ⚠️ | City of Sydney › Sydney | 3 |
| Tulich Reserve ⚠️ | Northern Beaches › Dee Why | 3 |
| Yarra Bay Bicentennial Park ⚠️ | Randwick › Phillip Bay | 3 |
| Wentworth Park ⚠️ | City of Sydney › Glebe | 3 |
| Parc de Blacktown (273) ⚠️ | Toongabbie | 3 |
| Parc de Canada Bay (33) ⚠️ | Canada Bay › Breakfast Point | 3 |
| Lakeside Park (3) ⚠️ | Northern Beaches › North Narrabeen | 3 |
| Bois de North Sydney (175) ⚠️ | North Sydney › Waverton | 3 |
| Booralee Park ⚠️ | Bayside › Botany | 2 |
| Karl Brown Reserve ⚠️ | Northern Beaches › Terrey Hills | 2 |
| Christison Park ⚠️ | Woollahra › Vaucluse | 2 |
| Strickland House Estate ⚠️ | Woollahra › Vaucluse | 2 |
| Tunks Park ⚠️ | North Sydney › Cammeray | 2 |
| Clifton Gardens Reserve ⚠️ | Mosman › Mosman | 2 |
| Keirle Park ⚠️ | Northern Beaches › Manly | 2 |
| Old Saleyards Reserve ⚠️ | Parramatta › North Parramatta | 2 |
| Bois de Northern Beaches (2) ⚠️ | Northern Beaches › Newport | 2 |
| Winnereremy Bay Foreshore Reserve ⚠️ | Northern Beaches › Mona Vale | 2 |
| Stapleton Park (2) ⚠️ | Northern Beaches › Avalon Beach | 2 |
| Kitchener Park ⚠️ | Northern Beaches › Mona Vale | 2 |
| Stringybark Reserve ⚠️ | Lane Cove › Lane Cove North | 2 |
| Miller Reserve ⚠️ | Northern Beaches › Manly Vale | 2 |
| Parc de Northern Beaches (4) ⚠️ | Northern Beaches › Seaforth | 2 |
| Denistone Park ⚠️ | Ryde › Denistone | 2 |
| Rydalmere Park ⚠️ | Parramatta › Rydalmere | 2 |
| Bois de Mosman ⚠️ | Mosman › Mosman | 2 |
| Kensington Park ⚠️ | Randwick › Kensington | 2 |
| Parc de Canada Bay (2) ⚠️ | Canada Bay › Chiswick | 2 |
| Murray Farm Park ⚠️ | Parramatta › Carlingford | 2 |
| Wellings Reserve ⚠️ | Northern Beaches › Balgowlah | 2 |
| Lionel Bowen Park ⚠️ | Bayside › Mascot | 2 |
| Rapanea Community Forest ⚠️ | Parramatta › Dundas Valley | 2 |
| The Gap ⚠️ | Woollahra › Watsons Bay | 2 |
| Lawry Plunkett Reserve ⚠️ | Mosman › Mosman | 2 |
| Rawson Park ⚠️ | Mosman › Mosman | 2 |
| Hyde Park South ⚠️ | City of Sydney › Sydney | 2 |
| Robson Park ⚠️ | Inner West › Haberfield | 2 |
| Enmore Park ⚠️ | Inner West › Marrickville | 2 |
| Jellicoe Park ⚠️ | Bayside › Pagewood | 2 |
| Berry Island Reserve ⚠️ | North Sydney › Wollstonecraft | 2 |
| Henson Park ⚠️ | Inner West › Marrickville | 2 |
| Sir Thomas Mitchell Reserve ⚠️ | Parramatta › Dundas Valley | 2 |
| Ashfield Park ⚠️ | Inner West › Ashfield | 2 |
| Yeo Park ⚠️ | Inner West › Ashfield | 2 |
| Parriwi Park ⚠️ | Mosman › Mosman | 2 |
| Rosherville Reserve ⚠️ | Mosman › Mosman | 2 |
| Mackey Park ⚠️ | Inner West › Marrickville | 2 |
| Steel Park ⚠️ | Inner West › Marrickville | 2 |
| H J Mahony Memorial Reserve ⚠️ | Inner West › Marrickville | 2 |
| Waterloo Park ⚠️ | City of Sydney › Waterloo | 2 |
| Marsfield Park ⚠️ | Ryde › Marsfield | 2 |
| Mort Bay Park ⚠️ | Inner West › Birchgrove | 2 |
| Fry's Reserve ⚠️ | Bayside › Kogarah | 2 |
| Rothwell Park ⚠️ | Canada Bay › Concord | 2 |
| Goddard Park ⚠️ | Canada Bay › Concord | 2 |
| Bicentennial Reserve ⚠️ | Willoughby › Naremburn | 2 |
| Beauchamp Park ⚠️ | Willoughby › Chatswood | 2 |
| Bois de Ryde (5) ⚠️ | Ryde › Macquarie Park | 2 |
| Parc de Ryde (4) ⚠️ | Ryde › North Ryde | 2 |
| Bois de Willoughby (4) ⚠️ | Willoughby › Chatswood | 2 |
| Bois de Willoughby (11) ⚠️ | North Sydney › Cammeray | 2 |
| Bois de Willoughby (13) ⚠️ | Willoughby › Artarmon | 2 |
| Sirius Park ⚠️ | Mosman › Mosman | 2 |
| Warraroon Reserve ⚠️ | Lane Cove › Longueville | 2 |
| Bois de Inner West (2) ⚠️ | Inner West › Lilyfield | 2 |
| Bois de Lane Cove (7) ⚠️ | Lane Cove › Lane Cove West | 2 |
| Willoughby Park ⚠️ | Willoughby › Willoughby East | 2 |
| Wallumatta Nature Reserve ⚠️ | Ryde › North Ryde | 2 |
| Gannam Park ⚠️ | Ryde › Ryde | 2 |
| Bois de Lane Cove (20) ⚠️ | Lane Cove › Lane Cove | 2 |
| Yanung Reserve ⚠️ | Parramatta | 2 |
| Lees Park ⚠️ | — | 2 |
| Silverwater Park ⚠️ | Parramatta › Silverwater | 2 |
| Wilson Park (2) ⚠️ | Parramatta › Sydney Olympic Park | 2 |
| Elizabeth Park ⚠️ | Northern Beaches › Scotland Island | 2 |
| James Meehan Reserve ⚠️ | Northern Beaches › Dee Why | 2 |
| Hunts Creek Reserve (2) ⚠️ | Parramatta › North Rocks | 2 |
| Burrows Park ⚠️ | Randwick › Clovelly | 2 |
| Ismay Reserve ⚠️ | Strathfield › Homebush | 2 |
| Lionel Watts Park ⚠️ | Northern Beaches › Frenchs Forest | 2 |
| Cook Park ⚠️ | Bayside › Sans Souci | 2 |
| Lough Playing Fields ⚠️ | Woollahra › Double Bay | 2 |
| Bois de Bayside (6) ⚠️ | Bayside › Bexley North | 2 |
| Hawthorne Street Natural Area ⚠️ | Bayside › Ramsgate | 2 |
| West Epping Park ⚠️ | Parramatta › Epping | 2 |
| Bressington Park ⚠️ | Strathfield › Homebush | 2 |
| Brookvale Park ⚠️ | Northern Beaches › Brookvale | 2 |
| Bois de Parramatta (13) ⚠️ | Parramatta › Sydney Olympic Park | 2 |
| Artarmon Park ⚠️ | Willoughby › Artarmon | 2 |
| Fullers Park ⚠️ | Willoughby › Chatswood West | 2 |
| Don Moore Reserve ⚠️ | Parramatta › North Rocks | 2 |
| Coral Sea Park ⚠️ | Randwick › Maroubra | 2 |
| Naremburn Park ⚠️ | Willoughby › Naremburn | 2 |
| Caber Park ⚠️ | Parramatta › Winston Hills | 2 |
| Forestville Park ⚠️ | Northern Beaches › Forestville | 2 |
| Parc de Northern Beaches (22) ⚠️ | Northern Beaches › North Curl Curl | 2 |
| Bois de Ryde (20) ⚠️ | Ryde › Ryde | 2 |
| Cook Park (4) ⚠️ | Bayside › Kyeemagh | 2 |
| Jindabyne Reserve ⚠️ | Northern Beaches › Frenchs Forest | 2 |
| Valencia Park ⚠️ | Toongabbie | 2 |
| Beacon Hill Reserve ⚠️ | Northern Beaches › Beacon Hill | 2 |
| Bois de Northern Beaches (36) ⚠️ | Northern Beaches › Collaroy | 2 |
| Bois de Northern Beaches (49) ⚠️ | Northern Beaches › Belrose | 2 |
| Bois de Northern Beaches (52) ⚠️ | Northern Beaches › Belrose | 2 |
| Brays Bay Reserve ⚠️ | Canada Bay › Rhodes | 2 |
| Nagle Park ⚠️ | Randwick › Maroubra | 2 |
| Jack Vanny Reserve ⚠️ | Randwick › Maroubra | 2 |
| Bois de Canada Bay (4) ⚠️ | Canada Bay › Concord West | 2 |
| Forsyth Park (3) ⚠️ | Parramatta › Epping | 2 |
| Somerset Park ⚠️ | Ryde › Marsfield | 2 |
| Northmead Reserve ⚠️ | Parramatta › Northmead | 2 |
| Parc de Parramatta (50) ⚠️ | Parramatta › Rydalmere | 2 |
| Speers Road Reserve ⚠️ | Parramatta › North Rocks | 2 |
| Epworth Park ⚠️ | Northern Beaches › Elanora Heights | 2 |
| Parc de Northern Beaches (34) ⚠️ | Northern Beaches › Mona Vale | 2 |
| Betty Morrison Reserve ⚠️ | Northern Beaches › Newport | 2 |
| Bois de Northern Beaches (63) ⚠️ | Northern Beaches › Cromer | 2 |
| Kerry Reserve ⚠️ | Northern Beaches › Beacon Hill | 2 |
| Coutts Crescent Bushland Reserve ⚠️ | Northern Beaches › Collaroy | 2 |
| Whale Beach Reserve ⚠️ | Northern Beaches › Whale Beach | 2 |
| Bert Payne Park ⚠️ | Northern Beaches › Newport | 2 |
| Bois de Northern Beaches (80) ⚠️ | Northern Beaches › Church Point | 2 |
| Parc de Northern Beaches (50) ⚠️ | Northern Beaches › Belrose | 2 |
| Bois de Parramatta (35) ⚠️ | Parramatta › Carlingford | 2 |
| Brush Farm Park ⚠️ | Ryde › Eastwood | 2 |
| Ford Park ⚠️ | Strathfield › Strathfield South | 2 |
| Begnell Field ⚠️ | Strathfield › Strathfield South | 2 |
| Parc de Ryde (21) ⚠️ | Ryde › Eastwood | 2 |
| Barton Park (2) ⚠️ | Parramatta › North Parramatta | 2 |
| Bexley Park ⚠️ | Bayside › Bexley | 2 |
| Barwon Park ⚠️ | Randwick › Matraville | 2 |
| Bois de Canada Bay (6) ⚠️ | Canada Bay › Concord | 2 |
| Bois de Hunters Hill (20) ⚠️ | Hunters Hill › Huntleys Cove | 2 |
| Bois de Bayside (16) ⚠️ | Bayside › Bardwell Park | 2 |
| Shepherd Parade Reserve ⚠️ | Bayside › Bardwell Valley | 2 |
| Forêt de Parramatta (2) ⚠️ | Parramatta › Winston Hills | 2 |
| Wangal Park ⚠️ | Burwood › Croydon | 2 |
| Rockdale Park ⚠️ | Bayside › Rockdale | 2 |
| Orphan School Creek ⚠️ | City of Sydney › Camperdown | 2 |
| Bois de Randwick (28) ⚠️ | Randwick › La Perouse | 2 |
| Parc de Parramatta (90) ⚠️ | Parramatta › Sydney Olympic Park | 2 |
| Bois de Northern Beaches (117) ⚠️ | Northern Beaches › Ingleside | 2 |
| Bois de Northern Beaches (119) ⚠️ | Northern Beaches › Ingleside | 2 |
| Sierra Place Reserve ⚠️ | Winston Hills | 2 |
| Bois de Mosman (13) ⚠️ | Mosman › Mosman | 2 |
| Bois de Northern Beaches (143) ⚠️ | Northern Beaches › Elanora Heights | 2 |
| Villa Maria Reserve ⚠️ | Hunters Hill › Hunters Hill | 2 |
| Bois de Randwick (45) ⚠️ | Randwick › Chifley | 2 |
| Bois de Randwick (49) ⚠️ | Randwick › La Perouse | 2 |
| Bois de Woollahra (95) ⚠️ | Woollahra › Vaucluse | 2 |
| Bois de Parramatta (177) ⚠️ | Parramatta › North Rocks | 2 |
| Bois de Parramatta (179) ⚠️ | Parramatta › Carlingford | 2 |
| Bois de Northern Beaches (172) ⚠️ | Northern Beaches › Belrose | 2 |
| Bois de Northern Beaches (174) ⚠️ | Northern Beaches › Newport | 2 |
| Bois de Inner West (64) ⚠️ | Inner West › Lilyfield | 2 |
| Bois de Northern Beaches (309) ⚠️ | Northern Beaches › Balgowlah Heights | 2 |
| Bois de Northern Beaches (329) ⚠️ | Northern Beaches › Narrabeen | 2 |
| Memorial Park (3) ⚠️ | Ryde › Meadowbank | 2 |
| Cahill Park ⚠️ | Bayside › Wolli Creek | 2 |
| Halliday Park ⚠️ | Canada Bay › Five Dock | 2 |
| Bradfield Park ⚠️ | North Sydney › Milsons Point | 2 |
| Cromwell Park ⚠️ | Randwick › Malabar | 2 |
| Victoria Park (5) ⚠️ | City of Sydney › Camperdown | 2 |
| Hodgson Park (3) ⚠️ | Lane Cove › Riverview | 2 |
| Burns Bay Reserve ⚠️ | Lane Cove › Riverview | 2 |
| Magdala Park ⚠️ | Ryde › North Ryde | 2 |
| Manns Point Park ⚠️ | Lane Cove › Greenwich | 2 |
| Greenwich Point Reserve ⚠️ | Lane Cove › Greenwich | 2 |
| Federal Park ⚠️ | City of Sydney › Annandale | 2 |
| Bicentennial Park (2) ⚠️ | City of Sydney › Annandale | 2 |
| Spit West Reserve ⚠️ | Mosman › Mosman | 2 |
| Banjo Paterson Park ⚠️ | Ryde › Gladesville | 2 |
| Marrickville Park ⚠️ | Inner West › Marrickville | 2 |
| Davidson Park Reserve ⚠️ | Northern Beaches › Forestville | 2 |
| Bois de Parramatta (226) ⚠️ | Parramatta › Sydney Olympic Park | 2 |
| Parc de Blacktown (283) ⚠️ | Toongabbie | 2 |
| Girraween Park ⚠️ | Toongabbie | 2 |
| Jirramba Reserve (2) ⚠️ | Toongabbie | 2 |
| Gibbons Reserve ⚠️ | Parramatta › Toongabbie | 2 |
| Bois de Hunters Hill (31) ⚠️ | Hunters Hill › Henley | 2 |
| Parramatta River Regional Park ⚠️ | Hunters Hill › Gladesville | 2 |
| Cremorne Reserve ⚠️ | North Sydney › Cremorne Point | 2 |
| Bois de Woollahra (118) ⚠️ | Woollahra › Vaucluse | 2 |
| Barangaroo Reserve ⚠️ | City of Sydney › Barangaroo | 2 |
| Horse Paddock ⚠️ | Hunters Hill › Woolwich | 2 |
| Brightmore Reserve ⚠️ | North Sydney › Cremorne | 2 |
| Ollie Webb Reserve ⚠️ | Parramatta › Parramatta | 1 |
| Milson Park ⚠️ | North Sydney › Kirribilli | 1 |
| Kurraba Point Reserve ⚠️ | North Sydney › Kurraba Point | 1 |
| Camperdown Memorial Rest Park ⚠️ | Inner West › Newtown | 1 |
| Phillip Park ⚠️ | City of Sydney › Sydney | 1 |
| Frog Hollow Reserve ⚠️ | City of Sydney › Surry Hills | 1 |
| Belmore Park ⚠️ | City of Sydney › Haymarket | 1 |
| Redfern Park ⚠️ | City of Sydney › Redfern | 1 |
| Newport Park ⚠️ | Northern Beaches › Newport | 1 |
| Brennan Park ⚠️ | North Sydney › Wollstonecraft | 1 |
| Beach Paddock ⚠️ | Woollahra › Vaucluse | 1 |
| Steyne Park ⚠️ | Woollahra › Double Bay | 1 |
| First Fleet Park ⚠️ | City of Sydney › The Rocks | 1 |
| Green Park (2) ⚠️ | North Sydney › Cammeray | 1 |
| Hudson District Park (West) ⚠️ | Strathfield › Strathfield | 1 |
| Rosedale Reserve ⚠️ | Croydon Park | 1 |
| Ted Mack Civic Park ⚠️ | North Sydney › North Sydney | 1 |
| Epping Oval ⚠️ | — | 1 |
| M.J. Bennett Reserve ⚠️ | Westmead | 1 |
| Chatswood Park ⚠️ | Willoughby › Chatswood | 1 |
| Stony Range Regional Botanic Garden ⚠️ | Northern Beaches › Dee Why | 1 |
| Wingala Reserve ⚠️ | Northern Beaches › North Curl Curl | 1 |
| Wentworth Common ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Arthur Phillip Park ⚠️ | Parramatta › Northmead | 1 |
| Strathfield Park ⚠️ | Strathfield › Strathfield | 1 |
| Salt Pan Cove Reserve ⚠️ | Northern Beaches › Newport | 1 |
| Algona Reserve ⚠️ | Northern Beaches › Bilgola Plateau | 1 |
| Crown of Newport Reserve ⚠️ | Northern Beaches › Newport | 1 |
| Stapleton Park ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Palmgrove Park ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Dunbar Park ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Iluka Park ⚠️ | Northern Beaches › Palm Beach | 1 |
| Jamieson Park ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Parc de Inner West (5) ⚠️ | Inner West › Balmain | 1 |
| Parc de Inner West (6) ⚠️ | Inner West › Rozelle | 1 |
| Cathy Freeman Park ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Flockhart Park ⚠️ | Burwood › Croydon Park | 1 |
| Parc de Ryde ⚠️ | Ryde › Macquarie Park | 1 |
| Max Ruddock Reserve ⚠️ | Parramatta › Winston Hills | 1 |
| Rainbow Farm Reserve ⚠️ | Parramatta › Carlingford | 1 |
| Kingsdene Oval ⚠️ | Parramatta › Carlingford | 1 |
| John Wearn Reserve ⚠️ | Parramatta › Carlingford | 1 |
| Burnside Gollan Reserve ⚠️ | Parramatta › Oatlands | 1 |
| Ryde Park ⚠️ | Ryde › Ryde | 1 |
| Village Park ⚠️ | Northern Beaches › Mona Vale | 1 |
| Bilgola Plateau Park ⚠️ | Northern Beaches › Bilgola Plateau | 1 |
| Breakfast Point Village Green ⚠️ | Canada Bay › Breakfast Point | 1 |
| Ivanhoe Park ⚠️ | Northern Beaches › Manly | 1 |
| Parc de Parramatta ⚠️ | Parramatta › Epping | 1 |
| Boronia Park ⚠️ | Parramatta › Epping | 1 |
| Acacia Park ⚠️ | Parramatta › Telopea | 1 |
| Sturt Park ⚠️ | Parramatta › Telopea | 1 |
| Hews Reserve ⚠️ | Northern Beaches › Belrose | 1 |
| Buffalo Creek Reserve ⚠️ | Hunters Hill › Hunters Hill | 1 |
| Waterloo Green ⚠️ | City of Sydney › Waterloo | 1 |
| William Wade Park ⚠️ | Parramatta › Telopea | 1 |
| Red Hill Reserve ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Storey Park ⚠️ | Canada Bay › Five Dock | 1 |
| Henry Lawson Park ⚠️ | Canada Bay › Abbotsford | 1 |
| Werrell Reserve ⚠️ | Canada Bay › Abbotsford | 1 |
| Bois de Northern Beaches (5) ⚠️ | Northern Beaches › Clontarf | 1 |
| Elkington Park ⚠️ | Inner West › Balmain | 1 |
| St John's Church Grounds ⚠️ | Inner West › Ashfield | 1 |
| Bois de Bayside ⚠️ | Bayside › Mascot | 1 |
| Elliott Reserve ⚠️ | Strathfield › Strathfield South | 1 |
| Eccles Park ⚠️ | Parramatta › Ermington | 1 |
| Moore Park (2) ⚠️ | Ryde › Eastwood | 1 |
| Parc de Northern Beaches (6) ⚠️ | Northern Beaches › Manly | 1 |
| Weaver Park ⚠️ | North Sydney › Cremorne | 1 |
| Observatory Hill Park ⚠️ | City of Sydney › Millers Point | 1 |
| Blues Point Reserve (3) ⚠️ | North Sydney › McMahons Point | 1 |
| Tonbridge Street Reserve ⚠️ | Bayside › Ramsgate | 1 |
| AS Tanner Reserve ⚠️ | Bayside › Monterey | 1 |
| Memorial Park ⚠️ | Bayside › Brighton-Le-Sands | 1 |
| Lance Studdert Reserve ⚠️ | Bayside › Kyeemagh | 1 |
| Rockdale Womens Sportsfields ⚠️ | Bayside › Rockdale | 1 |
| Southern Cross Drive Reserve ⚠️ | City of Sydney › Rosebery | 1 |
| Lachlan Reserve ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Parramatta (2) ⚠️ | Parramatta › Telopea | 1 |
| Tingira Memorial Park ⚠️ | Woollahra › Rose Bay | 1 |
| Parc de Waverley (2) ⚠️ | Waverley › Bondi Beach | 1 |
| Signal Hill Reserve ⚠️ | Woollahra › Vaucluse | 1 |
| Hunter Park ⚠️ | Mosman › Mosman | 1 |
| Wyargine Reserve ⚠️ | Mosman › Mosman | 1 |
| Little Ashton Park ⚠️ | Mosman › Mosman | 1 |
| Ray Park ⚠️ | Parramatta › Carlingford | 1 |
| McMullen Avenue Park ⚠️ | Parramatta › Carlingford | 1 |
| Cleves Park ⚠️ | Ryde › Putney | 1 |
| Jack Shanahan Park ⚠️ | Inner West › Dulwich Hill | 1 |
| Vice Chancellor's Oval ⚠️ | City of Sydney › Eveleigh | 1 |
| Bois de Hunters Hill ⚠️ | Hunters Hill › Hunters Hill | 1 |
| Nield Park ⚠️ | Canada Bay › Rodd Point | 1 |
| Charles Kernan Reserve ⚠️ | City of Sydney › Darlington | 1 |
| Parc de Parramatta (7) ⚠️ | Parramatta | 1 |
| Keith Smith Park ⚠️ | Burwood › Croydon | 1 |
| Sanctuary Island ⚠️ | Northern Beaches › Narrabeen | 1 |
| Jacka Park ⚠️ | Northern Beaches › Freshwater | 1 |
| Redfern Community Centre Open Space ⚠️ | City of Sydney › Redfern | 1 |
| Pioneers Memorial Park ⚠️ | Inner West › Leichhardt | 1 |
| Parc de Bayside (5) ⚠️ | Bayside › Botany | 1 |
| Parc de Bayside (6) ⚠️ | Bayside › Botany | 1 |
| Dudley Page Reserve ⚠️ | Waverley › Dover Heights | 1 |
| Camperdown Park ⚠️ | Inner West › Camperdown | 1 |
| O’Dea Reserve ⚠️ | Inner West › Camperdown | 1 |
| Noel Seiffert Reserve ⚠️ | Bayside › Sans Souci | 1 |
| Grace Campbell Reserve ⚠️ | Bayside › Hillsdale | 1 |
| Snape Park ⚠️ | Randwick › Maroubra | 1 |
| Gaiarine Gardens ⚠️ | Bayside › Pagewood | 1 |
| Blackwattle Bay Park ⚠️ | City of Sydney › Glebe | 1 |
| Dunningham Park (2) ⚠️ | Randwick › Coogee | 1 |
| Quarry Reserve ⚠️ | Randwick › South Coogee | 1 |
| Caffyn Park ⚠️ | Waverley › Dover Heights | 1 |
| Rodney Reserve ⚠️ | Waverley › Dover Heights | 1 |
| Grant Reserve ⚠️ | Randwick › Coogee | 1 |
| Gore Hill Park ⚠️ | Willoughby › St Leonards | 1 |
| Pioneer Park ⚠️ | Ryde › Marsfield | 1 |
| Forsyth Park (2) ⚠️ | North Sydney › Neutral Bay | 1 |
| North Goldstein Reserve ⚠️ | Randwick › Coogee | 1 |
| Raleigh Park ⚠️ | Randwick › Kensington | 1 |
| Clive Park ⚠️ | Willoughby › Northbridge | 1 |
| Arlington Recreation Reserve ⚠️ | Inner West › Dulwich Hill | 1 |
| Algie Park ⚠️ | Inner West › Haberfield | 1 |
| Centenary Park ⚠️ | Inner West › Croydon | 1 |
| Mascot Memorial Park ⚠️ | Bayside › Mascot | 1 |
| L'Estrange Park ⚠️ | Bayside › Mascot | 1 |
| Turruwul Park ⚠️ | City of Sydney › Rosebery | 1 |
| Betts Park ⚠️ | Hunters Hill › Huntleys Point | 1 |
| Ryan Park ⚠️ | Inner West › Stanmore | 1 |
| Green Bans Park ⚠️ | City of Sydney › Erskineville | 1 |
| Parc de Bayside (9) ⚠️ | Bayside › Bexley North | 1 |
| Coolibah Reserve ⚠️ | Bayside › Bardwell Park | 1 |
| Pratten Park Bowling Club ⚠️ | Inner West › Ashfield | 1 |
| Burwood Park ⚠️ | Burwood › Burwood | 1 |
| Clontarf Reserve ⚠️ | Northern Beaches › Clontarf | 1 |
| Dickson Park ⚠️ | Waverley › Bondi | 1 |
| War Memorial Park ⚠️ | Inner West › Leichhardt | 1 |
| Fontenoy Park ⚠️ | Ryde › Macquarie Park | 1 |
| Wadim Bill Jegorow Reserve ⚠️ | Inner West › Haberfield | 1 |
| Yarranabbe Park ⚠️ | Woollahra › Darling Point | 1 |
| Salton Reserve ⚠️ | Canada Bay › Drummoyne | 1 |
| Taplin Park ⚠️ | Canada Bay › Drummoyne | 1 |
| Parc de Strathfield ⚠️ | Strathfield | 1 |
| Blair Park ⚠️ | Burwood › Croydon | 1 |
| Tumbalong Park ⚠️ | City of Sydney › Sydney | 1 |
| Warren Park (2) ⚠️ | Inner West › Marrickville | 1 |
| Yarra Recreation Reserve ⚠️ | Randwick › Phillip Bay | 1 |
| Broomham Park ⚠️ | Willoughby › Northbridge | 1 |
| Northbridge Park ⚠️ | Willoughby › Northbridge | 1 |
| Bois de Inner West ⚠️ | Inner West › Tempe | 1 |
| Alison Playground ⚠️ | Inner West › Dulwich Hill | 1 |
| Pidding Park ⚠️ | Ryde › Ryde | 1 |
| Seaforth Park ⚠️ | Bayside › Bexley | 1 |
| North Ryde Park ⚠️ | Ryde › North Ryde | 1 |
| Hogben Park ⚠️ | Kogarah | 1 |
| Parc de Bayside (10) ⚠️ | Bayside › Sans Souci | 1 |
| Silver Jubilee Park ⚠️ | Bayside › Bardwell Valley | 1 |
| Arncliffe Park ⚠️ | Bayside › Arncliffe | 1 |
| Parc de North Sydney (14) ⚠️ | North Sydney › Waverton | 1 |
| Edwards Park ⚠️ | Canada Bay › Concord | 1 |
| Jessie Stewart Reserve ⚠️ | Canada Bay › Concord | 1 |
| Alexandria Park ⚠️ | City of Sydney › Alexandria | 1 |
| Parc de Mosman (5) ⚠️ | Mosman › Mosman | 1 |
| George Gollan Reserve ⚠️ | Parramatta › Oatlands | 1 |
| Thomson Park ⚠️ | Willoughby › Artarmon | 1 |
| Coolaroo Park ⚠️ | Willoughby › Chatswood | 1 |
| Bois de Willoughby (8) ⚠️ | Willoughby › Chatswood | 1 |
| Berry Island Reserve (2) ⚠️ | North Sydney › Wollstonecraft | 1 |
| Charish Park ⚠️ | Lane Cove › Lane Cove | 1 |
| Bois de North Sydney (5) ⚠️ | North Sydney › Cremorne | 1 |
| Bois de Lane Cove (3) ⚠️ | Lane Cove › Lane Cove | 1 |
| Bois de Hunters Hill (7) ⚠️ | Hunters Hill › Hunters Hill | 1 |
| Bois de Ryde (10) ⚠️ | Ryde › North Ryde | 1 |
| Bois de Ryde (11) ⚠️ | Ryde › Chatswood West | 1 |
| Bois de Lane Cove (16) ⚠️ | Lane Cove › Lane Cove | 1 |
| Wharf Road Reserve ⚠️ | Lane Cove › Longueville | 1 |
| Bois de Lane Cove (17) ⚠️ | Lane Cove › Lane Cove | 1 |
| Osborne Park ⚠️ | Lane Cove › Lane Cove | 1 |
| Bois de Ryde (12) ⚠️ | Ryde › North Ryde | 1 |
| Brereton Park ⚠️ | Ryde › East Ryde | 1 |
| Bois de Ryde (13) ⚠️ | Ryde › Ryde | 1 |
| Bois de Willoughby (14) ⚠️ | Willoughby › Artarmon | 1 |
| Christie Park ⚠️ | Ryde › Macquarie Park | 1 |
| Monash Park ⚠️ | Ryde › Gladesville | 1 |
| Wills Reserve ⚠️ | Randwick › Kensington | 1 |
| Allambie Heights Oval ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Gilbert Park ⚠️ | Northern Beaches › Manly | 1 |
| Muston Park ⚠️ | Willoughby › Chatswood | 1 |
| St Aloysius Oval ⚠️ | Willoughby › North Willoughby | 1 |
| Boden Reserve ⚠️ | Strathfield › Strathfield | 1 |
| Catherine Park ⚠️ | Northern Beaches › Scotland Island | 1 |
| Parc de Northern Beaches (8) ⚠️ | Northern Beaches › Collaroy | 1 |
| Deakin Park ⚠️ | Parramatta › Silverwater | 1 |
| Cooke Park ⚠️ | Strathfield › Strathfield South | 1 |
| Griffith Park ⚠️ | Northern Beaches › Collaroy | 1 |
| Parc de Ryde (8) ⚠️ | Ryde › Marsfield | 1 |
| Bois de Ryde (17) ⚠️ | Ryde › Marsfield | 1 |
| Maze Park ⚠️ | Ryde › West Ryde | 1 |
| Perry Park ⚠️ | City of Sydney › Alexandria | 1 |
| Yamble Reserve ⚠️ | Ryde › Ryde | 1 |
| Seville Reserve ⚠️ | Parramatta › North Rocks | 1 |
| Parc de Parramatta (18) ⚠️ | Parramatta › North Rocks | 1 |
| Tillman Park ⚠️ | Inner West › Tempe | 1 |
| Sydenham Green (2) ⚠️ | Inner West › Sydenham | 1 |
| Tuckwell Park ⚠️ | Ryde › Macquarie Park | 1 |
| Pratten Park ⚠️ | Inner West › Ashfield | 1 |
| Sherwin Park ⚠️ | Parramatta › North Parramatta | 1 |
| Experiment Farm Reserve ⚠️ | Parramatta › Parramatta | 1 |
| Hambledon Cottage Reserve ⚠️ | Parramatta › Parramatta | 1 |
| Sanders Park ⚠️ | Willoughby › Willoughby | 1 |
| Jack Mundey Reserve ⚠️ | Bayside › Eastlakes | 1 |
| John Curtin Memorial Reserve ⚠️ | Bayside › Mascot | 1 |
| Anzac Park (3) ⚠️ | Ryde › West Ryde | 1 |
| Parc de Strathfield (2) ⚠️ | Strathfield › Strathfield | 1 |
| Parc de Northern Beaches (12) ⚠️ | Northern Beaches › Collaroy | 1 |
| Frazer Reserve ⚠️ | Northern Beaches › Collaroy | 1 |
| Bois de Northern Beaches (15) ⚠️ | Northern Beaches › Collaroy | 1 |
| Parc de Northern Beaches (14) ⚠️ | Northern Beaches › Collaroy | 1 |
| Sydney Smith Park ⚠️ | Westmead | 1 |
| Embarkation Park ⚠️ | City of Sydney › Potts Point | 1 |
| Dawes Point Reserve ⚠️ | City of Sydney › Dawes Point | 1 |
| Parc de Bayside (12) ⚠️ | Bayside › Bexley North | 1 |
| Bois de Northern Beaches (16) ⚠️ | Northern Beaches › Terrey Hills | 1 |
| Cavan Green ⚠️ | Parramatta › Eastwood | 1 |
| Bieler Park ⚠️ | Randwick › Randwick | 1 |
| Somerville Park ⚠️ | Parramatta › Eastwood | 1 |
| Williams Reserve ⚠️ | Parramatta › Dundas | 1 |
| Collett Park ⚠️ | Parramatta › Parramatta | 1 |
| Pine Tree Park ⚠️ | Parramatta › Carlingford | 1 |
| Harold West Reserve ⚠️ | Parramatta › Carlingford | 1 |
| Parc de Parramatta (24) ⚠️ | Parramatta › North Rocks | 1 |
| Passmore Reserve ⚠️ | Northern Beaches › Manly Vale | 1 |
| Burrows Park (2) ⚠️ | Ryde › Ryde | 1 |
| Eastwood Park ⚠️ | Ryde › Eastwood | 1 |
| McCarthy Reserve ⚠️ | Bayside › Rockdale | 1 |
| Vimera Reserve ⚠️ | Parramatta › Epping | 1 |
| Mays Hill Reserve ⚠️ | Parramatta | 1 |
| Bois de Canada Bay ⚠️ | Canada Bay › Liberty Grove | 1 |
| Bois de Parramatta (11) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Bayside (9) ⚠️ | Bayside › Bardwell Park | 1 |
| Bois de Bayside (10) ⚠️ | Bayside › Bardwell Park | 1 |
| Bois de North Sydney (11) ⚠️ | North Sydney › Cammeray | 1 |
| Bois de North Sydney (13) ⚠️ | North Sydney › Cammeray | 1 |
| Forest Park ⚠️ | Parramatta › Epping | 1 |
| Claydon Reserve ⚠️ | Sans Souci | 1 |
| Rhodes Street Reserve ⚠️ | Bayside › Hillsdale | 1 |
| Quandong Reserve ⚠️ | Ryde › Macquarie Park | 1 |
| Frenchs Forest Showground ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Truman Reserve ⚠️ | Northern Beaches › Cromer | 1 |
| Bois de Northern Beaches (17) ⚠️ | Northern Beaches › Cromer | 1 |
| Beverley Job Park ⚠️ | Northern Beaches › Narraweena | 1 |
| Anderson Park (4) ⚠️ | North Sydney › Neutral Bay | 1 |
| Jackett Reserve ⚠️ | Burwood › Burwood | 1 |
| Woodstock Park ⚠️ | Burwood › Burwood | 1 |
| Marlow St Reserve ⚠️ | Willoughby › Artarmon | 1 |
| Coreen Reserve ⚠️ | Northern Beaches › Terrey Hills | 1 |
| Brucke Miller reserve ⚠️ | Parramatta › Ermington | 1 |
| Helene Park ⚠️ | Ryde › Meadowbank | 1 |
| Valerie Park ⚠️ | Ryde › Denistone | 1 |
| Parc de Mosman (6) ⚠️ | Mosman › Mosman | 1 |
| Jubilee Park (3) ⚠️ | Parramatta › Parramatta | 1 |
| Chambers Park ⚠️ | Canada Bay › Chiswick | 1 |
| Cleland Park ⚠️ | Willoughby › Artarmon | 1 |
| Kangaroo Park ⚠️ | Northern Beaches › Manly | 1 |
| Fullers Park (2) ⚠️ | — | 1 |
| Bundilla Forest ⚠️ | Parramatta › Winston Hills | 1 |
| Hammers Road Reserve ⚠️ | Parramatta › Northmead | 1 |
| Outlook Park ⚠️ | Ryde › Eastwood | 1 |
| Leon Lachal Reserve ⚠️ | Bayside › Eastlakes | 1 |
| Patanga Park ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Tristram Road Reserve ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Brentwood Reserve ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Bellevue Park ⚠️ | Woollahra › Bellevue Hill | 1 |
| Woollahra Park ⚠️ | Woollahra › Rose Bay | 1 |
| Parc de City of Sydney (28) ⚠️ | City of Sydney › Redfern | 1 |
| Norma Park ⚠️ | Northern Beaches › Palm Beach | 1 |
| Adventure Park ⚠️ | Ryde › Ryde | 1 |
| Bois de North Sydney (17) ⚠️ | North Sydney › Neutral Bay | 1 |
| Bark Huts Park ⚠️ | Strathfield › Strathfield South | 1 |
| Illoura Reserve (3) ⚠️ | Inner West › Balmain East | 1 |
| One Tree Hill Reserve ⚠️ | Parramatta › Winston Hills | 1 |
| Gaerloch Reserve ⚠️ | Waverley › Tamarama | 1 |
| Bois de Ryde (18) ⚠️ | Ryde › Meadowbank | 1 |
| Bois de Willoughby (17) ⚠️ | Willoughby › Northbridge | 1 |
| Foveaux Park ⚠️ | Parramatta › Parramatta | 1 |
| Winston Hills Lions Park ⚠️ | Parramatta › Winston Hills | 1 |
| Sweetacres Park ⚠️ | City of Sydney › Rosebery | 1 |
| Granny Smith Memorial Park ⚠️ | Ryde › Eastwood | 1 |
| Thomas Wemys Park ⚠️ | Parramatta › Ermington | 1 |
| Little Manly Point ⚠️ | Northern Beaches › Manly | 1 |
| Gumbooyah Reserve ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Ted Jackson Reserve ⚠️ | Northern Beaches › Dee Why | 1 |
| Kendall Reserve (2) ⚠️ | Bayside › Sans Souci | 1 |
| Parc de Willoughby (6) ⚠️ | Willoughby › Willoughby | 1 |
| Parc de Northern Beaches (17) ⚠️ | Northern Beaches › Belrose | 1 |
| Munnumba Reserve ⚠️ | Northern Beaches › Belrose | 1 |
| Parc de Northern Beaches (18) ⚠️ | Northern Beaches › Belrose | 1 |
| Wyatt Reserve ⚠️ | Northern Beaches › Belrose | 1 |
| Bois de Parramatta (16) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Northern Beaches (27) ⚠️ | Northern Beaches › Forestville | 1 |
| Bois de Willoughby (18) ⚠️ | Willoughby › Northbridge | 1 |
| Keep Reserve ⚠️ | Willoughby › Northbridge | 1 |
| Parc de Ryde (9) ⚠️ | Ryde › Denistone | 1 |
| Broad Bent Reserve ⚠️ | Willoughby | 1 |
| Fingleton Reserve ⚠️ | Waverley › Bondi Junction | 1 |
| Bois de Parramatta (18) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Parc de Parramatta (30) ⚠️ | Parramatta › Ermington | 1 |
| Parc de Bayside (17) ⚠️ | Bayside › Bexley | 1 |
| Kilpack Park (2) ⚠️ | Parramatta › Dundas Valley | 1 |
| Lauren Park ⚠️ | Ryde › Ryde | 1 |
| Pavich Reserve Park ⚠️ | Northern Beaches › Mona Vale | 1 |
| Bois de City of Sydney (11) ⚠️ | City of Sydney › Sydney | 1 |
| Smalls Park ⚠️ | Ryde › Ryde | 1 |
| Parc de Northern Beaches (25) ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Avalon Beach Reserve ⚠️ | Northern Beaches › Avalon Beach | 1 |
| North Narrabeen Beach Reserve ⚠️ | Northern Beaches › Narrabeen | 1 |
| River Foreshore Reserve ⚠️ | Parramatta › Parramatta | 1 |
| Parc de Bayside (19) ⚠️ | Bayside › Wolli Creek | 1 |
| Pamela Crescent Reserve ⚠️ | Northern Beaches › Bayview | 1 |
| Dunlop Reserve ⚠️ | Canada Bay › Drummoyne | 1 |
| Phoenix Park ⚠️ | Canada Bay › Rhodes | 1 |
| Bois de Inner West (5) ⚠️ | Inner West › Lilyfield | 1 |
| Goroka Park ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Berry Reserve ⚠️ | Northern Beaches › Narrabeen | 1 |
| Queens Wharf Park ⚠️ | Parramatta › Parramatta | 1 |
| Milson Park (2) ⚠️ | Parramatta › Westmead | 1 |
| Shannons Paddock ⚠️ | Parramatta › Westmead | 1 |
| Parc de Canterbury-Bankstown (50) ⚠️ | Croydon Park | 1 |
| Bois de Northern Beaches (41) ⚠️ | Northern Beaches › Queenscliff | 1 |
| Bois de Northern Beaches (46) ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Bayview Park ⚠️ | Canada Bay › Concord | 1 |
| Peppercorn Park (2) ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Bois de Inner West (14) ⚠️ | Inner West › Lilyfield | 1 |
| Gledhill Reserve ⚠️ | Northern Beaches › Balgowlah Heights | 1 |
| Bois de Willoughby (25) ⚠️ | Willoughby › Chatswood | 1 |
| Bois de Willoughby (26) ⚠️ | Willoughby › Chatswood | 1 |
| Robin Thomas Reserve ⚠️ | Parramatta › Parramatta | 1 |
| Manly Dam Picnic Area ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Bois de Northern Beaches (50) ⚠️ | Northern Beaches › Belrose | 1 |
| Apex Park (2) ⚠️ | Northern Beaches › Mona Vale | 1 |
| Whitney Reserve ⚠️ | Northern Beaches › Mona Vale | 1 |
| Parc de Northern Beaches (27) ⚠️ | Northern Beaches › Mona Vale | 1 |
| View Street Reserve ⚠️ | Hunters Hill › Woolwich | 1 |
| Henley Playground ⚠️ | Lane Cove › Lane Cove West | 1 |
| Kissing Point Park ⚠️ | Ryde › Putney | 1 |
| Rhodes Park ⚠️ | Canada Bay › Concord West | 1 |
| Lovedale Place ⚠️ | Canada Bay › Concord West | 1 |
| McIlwaine Park ⚠️ | Canada Bay › Rhodes | 1 |
| Harry Noble Reserve ⚠️ | City of Sydney › Erskineville | 1 |
| Old Kings Parade Ground ⚠️ | Parramatta › Parramatta | 1 |
| Parc de Bayside (24) ⚠️ | Bayside › Eastlakes | 1 |
| Bois de Parramatta (33) ⚠️ | Parramatta › Epping | 1 |
| Reg Coady Reserve ⚠️ | Inner West › Haberfield | 1 |
| Woomera Reserve ⚠️ | Randwick › Little Bay | 1 |
| Dence Park ⚠️ | Parramatta › Epping | 1 |
| Weerona Reserve ⚠️ | Ryde › Marsfield | 1 |
| Forsyth Park (4) ⚠️ | Randwick › Clovelly | 1 |
| Parc de Parramatta (42) ⚠️ | Parramatta › Epping | 1 |
| Parc de Parramatta (43) ⚠️ | Parramatta › Epping | 1 |
| Parc de Parramatta (44) ⚠️ | Parramatta › Carlingford | 1 |
| New Settlers Park ⚠️ | Parramatta › Oatlands | 1 |
| Parc de Parramatta (52) ⚠️ | Parramatta › Ermington | 1 |
| Lockyer Reserve ⚠️ | Parramatta › Ermington | 1 |
| Parc de Parramatta (56) ⚠️ | Parramatta › Ermington | 1 |
| Lachlan Macquarie Park ⚠️ | Parramatta › Dundas Valley | 1 |
| Valley View Reserve (2) ⚠️ | Northern Beaches › Warriewood | 1 |
| Narroy Park ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Woorarra Lookout Reserve ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Koorangi Reserve ⚠️ | Northern Beaches › Elanora Heights | 1 |
| Kundibah Reserve ⚠️ | Northern Beaches › Elanora Heights | 1 |
| Irrawong Reserve ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Newport Heights Reserve ⚠️ | Northern Beaches › Bilgola Plateau | 1 |
| Bois de Northern Beaches (56) ⚠️ | Northern Beaches › Elanora Heights | 1 |
| Bois de Northern Beaches (57) ⚠️ | Northern Beaches › Cromer | 1 |
| Washington Avenue Reserve ⚠️ | Northern Beaches › Cromer | 1 |
| Bois de Northern Beaches (58) ⚠️ | Northern Beaches › Cromer | 1 |
| Bois de Northern Beaches (59) ⚠️ | Northern Beaches › Cromer | 1 |
| Gilles Reserve ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Parc de Northern Beaches (44) ⚠️ | Northern Beaches › Manly Vale | 1 |
| Bois de Northern Beaches (74) ⚠️ | Northern Beaches › Balgowlah Heights | 1 |
| Bois de Canada Bay (5) ⚠️ | Canada Bay › Five Dock | 1 |
| Porter Reserve ⚠️ | Northern Beaches › Newport | 1 |
| McCarrs Creek Foreshore Reserve ⚠️ | Northern Beaches › Church Point | 1 |
| Minkara Reserve ⚠️ | Northern Beaches › Bayview | 1 |
| Parc de Northern Beaches (51) ⚠️ | Northern Beaches › Belrose | 1 |
| Opala Reserve ⚠️ | Northern Beaches › Belrose | 1 |
| Bois de Northern Beaches (81) ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Bois de Northern Beaches (84) ⚠️ | Northern Beaches › Davidson | 1 |
| Trenerry Reserve ⚠️ | Randwick › Coogee | 1 |
| Munda Street Reserve ⚠️ | Randwick › Randwick | 1 |
| Quarry Green ⚠️ | City of Sydney › Ultimo | 1 |
| Parc de Randwick (14) ⚠️ | Randwick › Maroubra | 1 |
| Bois de Randwick (14) ⚠️ | Woollahra › Woollahra | 1 |
| Parc de Parramatta (77) ⚠️ | Parramatta › Epping | 1 |
| Bois de City of Sydney (17) ⚠️ | City of Sydney › Moore Park | 1 |
| Popplewell Park ⚠️ | Randwick › South Coogee | 1 |
| Lambert Park (2) ⚠️ | Ryde › Eastwood | 1 |
| Bois de Ryde (25) ⚠️ | Ryde › Denistone | 1 |
| Dean Reserve ⚠️ | Strathfield › Strathfield South | 1 |
| Bois de Lane Cove (23) ⚠️ | Lane Cove › Lane Cove West | 1 |
| Charles Heath Reserve ⚠️ | Canada Bay › Five Dock | 1 |
| Harold Park ⚠️ | City of Sydney › Forest Lodge | 1 |
| Paine Reserve ⚠️ | Randwick › Randwick | 1 |
| Bois de Strathfield (4) ⚠️ | Strathfield | 1 |
| Parc de Inner West (34) ⚠️ | Inner West › Lewisham | 1 |
| Parc de Strathfield (4) ⚠️ | Strathfield › Strathfield | 1 |
| Forêt de Canada Bay (2) ⚠️ | Canada Bay › Cabarita | 1 |
| Bois de Canada Bay (12) ⚠️ | Canada Bay › Drummoyne | 1 |
| Bois de Hunters Hill (21) ⚠️ | Hunters Hill › Huntleys Point | 1 |
| Bremner Park ⚠️ | Ryde › Gladesville | 1 |
| Bois de Bayside (13) ⚠️ | Bayside › Turrella | 1 |
| Bois de Bayside (18) ⚠️ | Bayside › Mascot | 1 |
| Bois de Bayside (22) ⚠️ | Bayside › Arncliffe | 1 |
| Parc de Strathfield (6) ⚠️ | Strathfield › Strathfield South | 1 |
| Rhoker Reserve ⚠️ | Northern Beaches › Duffys Forest | 1 |
| Parc de Inner West (60) ⚠️ | Inner West › Rozelle | 1 |
| East Esplanade Park ⚠️ | Northern Beaches › Manly | 1 |
| Bois de Northern Beaches (94) ⚠️ | Northern Beaches › Belrose | 1 |
| Bois de Parramatta (37) ⚠️ | Parramatta › Rydalmere | 1 |
| Berry Reserve (2) ⚠️ | Northern Beaches › Narrabeen | 1 |
| Clementson Park ⚠️ | Waverley › Bondi Junction | 1 |
| Bois de The Hills Shire (26) ⚠️ | Winston Hills | 1 |
| Parc de City of Sydney (51) ⚠️ | City of Sydney › Eveleigh | 1 |
| Parc de Randwick (30) ⚠️ | Randwick › Little Bay | 1 |
| Bois de Parramatta (38) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Wooroona Reserve ⚠️ | Bayside › Arncliffe | 1 |
| Bois de Ryde (32) ⚠️ | Ryde › Macquarie Park | 1 |
| Bois de Randwick (15) ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Parramatta (42) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Parc de Northern Beaches (65) ⚠️ | Northern Beaches › Warriewood | 1 |
| Warriewood Valley Sportsgound ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Bois de Northern Beaches (98) ⚠️ | Northern Beaches › Ingleside | 1 |
| Beattie Park ⚠️ | Ryde › Denistone East | 1 |
| Canal Reserve ⚠️ | City of Sydney › Forest Lodge | 1 |
| Bois de Northern Beaches (102) ⚠️ | Northern Beaches › Ingleside | 1 |
| Bois de Northern Beaches (103) ⚠️ | Northern Beaches › Ingleside | 1 |
| Bois de Northern Beaches (104) ⚠️ | Northern Beaches › Ingleside | 1 |
| Bois de Randwick (17) ⚠️ | Randwick › La Perouse | 1 |
| Bois de Parramatta (45) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (47) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (50) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Shearwater Reserve ⚠️ | Northern Beaches › Warriewood | 1 |
| Gwarra Reserve ⚠️ | Northern Beaches › Forestville | 1 |
| Bois de Parramatta (60) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Castle Cove Park ⚠️ | Willoughby › Castle Cove | 1 |
| Bois de Parramatta (61) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (64) ⚠️ | Canada Bay › Sydney Olympic Park | 1 |
| Bois de Canada Bay (18) ⚠️ | Canada Bay › Sydney Olympic Park | 1 |
| Bois de Parramatta (66) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (74) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Hitchcock Park ⚠️ | Northern Beaches › Avalon Beach | 1 |
| Bois de Parramatta (93) ⚠️ | Parramatta | 1 |
| Bois de Northern Beaches (109) ⚠️ | Northern Beaches › Warriewood | 1 |
| Bois de Northern Beaches (112) ⚠️ | Northern Beaches › Ingleside | 1 |
| Bois de Northern Beaches (114) ⚠️ | Northern Beaches › Bayview | 1 |
| Bois de Northern Beaches (116) ⚠️ | Northern Beaches › Ingleside | 1 |
| Bois de Northern Beaches (118) ⚠️ | Northern Beaches › Ingleside | 1 |
| Parabianga Reserve ⚠️ | Parramatta | 1 |
| Lighthouse Reserve ⚠️ | Woollahra › Vaucluse | 1 |
| Butterscotch Park ⚠️ | City of Sydney › Rosebery | 1 |
| Parc de Parramatta (96) ⚠️ | Parramatta › Parramatta | 1 |
| Reid Park (2) ⚠️ | Parramatta › Rydalmere | 1 |
| Bois de Parramatta (105) ⚠️ | Parramatta › Parramatta | 1 |
| Bois de Northern Beaches (122) ⚠️ | Northern Beaches › Collaroy | 1 |
| Bois de Parramatta (115) ⚠️ | Parramatta › Parramatta | 1 |
| Parc de Northern Beaches (73) ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Maroa Reserve ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Parc de Canada Bay (24) ⚠️ | Canada Bay › North Strathfield | 1 |
| Bois de Ryde (39) ⚠️ | Ryde › Denistone | 1 |
| Bois de Ryde (40) ⚠️ | Ryde › Denistone | 1 |
| Inglis Park ⚠️ | Randwick › Randwick | 1 |
| Bois de Parramatta (119) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (126) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Northern Beaches (124) ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Bois de Woollahra (5) ⚠️ | Woollahra › Rose Bay | 1 |
| Bois de Woollahra (11) ⚠️ | Woollahra › Rose Bay | 1 |
| Bois de Woollahra (39) ⚠️ | Woollahra › Rose Bay | 1 |
| Bois de Woollahra (50) ⚠️ | Woollahra › Rose Bay | 1 |
| Bois de Woollahra (79) ⚠️ | Woollahra › Rose Bay | 1 |
| Bois de City of Sydney (29) ⚠️ | City of Sydney › Moore Park | 1 |
| Bois de Inner West (21) ⚠️ | Inner West › Marrickville | 1 |
| Bois de Bayside (93) ⚠️ | Bayside › Banksmeadow | 1 |
| Thomas Hogan Reserve ⚠️ | Waverley › Bondi Beach | 1 |
| Bois de Parramatta (134) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Parc de Parramatta (104) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Parc de Parramatta (105) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Northern Beaches (125) ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Bois de Northern Beaches (127) ⚠️ | Northern Beaches › Allambie Heights | 1 |
| Bardon Park ⚠️ | Randwick › Coogee | 1 |
| Bois de Parramatta (136) ⚠️ | Parramatta › Epping | 1 |
| Bois de Strathfield (5) ⚠️ | Strathfield › Homebush West | 1 |
| Bois de City of Sydney (32) ⚠️ | City of Sydney › Moore Park | 1 |
| Tarban Creek Reserve ⚠️ | Hunters Hill › Hunters Hill | 1 |
| Parc de Hunters Hill (2) ⚠️ | Hunters Hill › Gladesville | 1 |
| Bois de Randwick (40) ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Northern Beaches (141) ⚠️ | Northern Beaches › Warriewood | 1 |
| Parc de Inner West (76) ⚠️ | Inner West › St Peters | 1 |
| Bois de Northern Beaches (145) ⚠️ | Northern Beaches › Elanora Heights | 1 |
| Bois de Northern Beaches (147) ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Bois de Northern Beaches (150) ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Bois de Northern Beaches (153) ⚠️ | Northern Beaches › Warriewood | 1 |
| Bois de Northern Beaches (154) ⚠️ | Northern Beaches › North Narrabeen | 1 |
| Bois de Northern Beaches (159) ⚠️ | Northern Beaches › Beacon Hill | 1 |
| Parc de Bayside (48) ⚠️ | Bayside › Ramsgate Beach | 1 |
| Clareville Park ⚠️ | Bayside › Sans Souci | 1 |
| Bois de City of Sydney (37) ⚠️ | City of Sydney › Alexandria | 1 |
| Bois de City of Sydney (38) ⚠️ | City of Sydney › Alexandria | 1 |
| Bois de City of Sydney (40) ⚠️ | City of Sydney › Alexandria | 1 |
| Bois de City of Sydney (45) ⚠️ | City of Sydney › Alexandria | 1 |
| Bois de City of Sydney (48) ⚠️ | City of Sydney › Alexandria | 1 |
| Bois de Mosman (14) ⚠️ | Mosman › Mosman | 1 |
| Bois de Parramatta (140) ⚠️ | Parramatta › North Parramatta | 1 |
| Bois de Parramatta (141) ⚠️ | Parramatta › Northmead | 1 |
| Ingleside Chase Reserve ⚠️ | Northern Beaches › Warriewood | 1 |
| Roly Poly Hill ⚠️ | Ryde › Denistone | 1 |
| Parc de City of Sydney (76) ⚠️ | City of Sydney › Camperdown | 1 |
| Hartman Hill Reserve ⚠️ | Lane Cove › Lane Cove | 1 |
| Eveleigh Green ⚠️ | City of Sydney › Eveleigh | 1 |
| Ivanhoe Reserve ⚠️ | Ryde › Marsfield | 1 |
| Bois de Inner West (41) ⚠️ | Inner West › Tempe | 1 |
| Bois de Willoughby (45) ⚠️ | Willoughby › Artarmon | 1 |
| Edgehill Street Reserve ⚠️ | Bayside | 1 |
| Harriette Street Road Reserve ⚠️ | North Sydney › Neutral Bay | 1 |
| Bois de Randwick (52) ⚠️ | Randwick › La Perouse | 1 |
| Bois de Strathfield (6) ⚠️ | Strathfield | 1 |
| Bois de Strathfield (7) ⚠️ | Strathfield › Strathfield | 1 |
| Bois de Strathfield (8) ⚠️ | Strathfield › Strathfield | 1 |
| Bois de Strathfield (10) ⚠️ | Strathfield › Strathfield | 1 |
| Bois de Randwick (70) ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Waverley (9) ⚠️ | Waverley › Queens Park | 1 |
| Bois de Woollahra (100) ⚠️ | Woollahra › Paddington | 1 |
| Bicentennial Park East ⚠️ | Bayside › Brighton-Le-Sands | 1 |
| Bois de Bayside (112) ⚠️ | Bayside › Rockdale | 1 |
| Bois de Inner West (43) ⚠️ | Inner West › Rozelle | 1 |
| Haberfield Gardens ⚠️ | Inner West › Haberfield | 1 |
| Bois de Woollahra (104) ⚠️ | Woollahra › Watsons Bay | 1 |
| Bois de North Sydney (43) ⚠️ | North Sydney › McMahons Point | 1 |
| Elaroo Avenue Reserve ⚠️ | Randwick › La Perouse | 1 |
| Bois de Lane Cove (34) ⚠️ | Lane Cove › St Leonards | 1 |
| Bois de Parramatta (178) ⚠️ | Parramatta › Northmead | 1 |
| Maria Reserve ⚠️ | Strathfield › Strathfield South | 1 |
| Sangrado Reserve ⚠️ | Northern Beaches › Seaforth | 1 |
| Bois de Bayside (118) ⚠️ | Bayside › Botany Bay | 1 |
| Bois de Inner West (51) ⚠️ | Inner West › Marrickville | 1 |
| Bois de Inner West (53) ⚠️ | Inner West › Marrickville | 1 |
| Bois de Northern Beaches (171) ⚠️ | Northern Beaches › Belrose | 1 |
| Eve Street Reserve ⚠️ | Bayside › Arncliffe | 1 |
| Bois de Northern Beaches (189) ⚠️ | Northern Beaches › Seaforth | 1 |
| Bois de Ryde (52) ⚠️ | Ryde › Macquarie Park | 1 |
| Bois de Inner West (61) ⚠️ | Inner West › St Peters | 1 |
| Wonga Reserve ⚠️ | North Sydney › Cremorne | 1 |
| Bois de Northern Beaches (210) ⚠️ | Northern Beaches › Bayview | 1 |
| Forbes Street Reserve ⚠️ | City of Sydney › Woolloomooloo | 1 |
| Thistle Park ⚠️ | Ryde › Ryde | 1 |
| Bois de Inner West (65) ⚠️ | Inner West › Lilyfield | 1 |
| Bois de Willoughby (48) ⚠️ | Willoughby › Chatswood | 1 |
| Bois de Northern Beaches (216) ⚠️ | Northern Beaches › Frenchs Forest | 1 |
| Bois de Northern Beaches (221) ⚠️ | Northern Beaches › Bayview | 1 |
| Bois de Northern Beaches (240) ⚠️ | Northern Beaches › Bayview | 1 |
| Bois de Northern Beaches (249) ⚠️ | Northern Beaches › Belrose | 1 |
| Bois de Waverley (19) ⚠️ | Waverley › Bronte | 1 |
| Bois de Bayside (128) ⚠️ | Bayside › Banksmeadow | 1 |
| Bois de Northern Beaches (260) ⚠️ | Northern Beaches › Davidson | 1 |
| Bois de Inner West (81) ⚠️ | Inner West › Leichhardt | 1 |
| Bois de Northern Beaches (263) ⚠️ | Northern Beaches › Seaforth | 1 |
| Bois de Northern Beaches (271) ⚠️ | Northern Beaches › Terrey Hills | 1 |
| Bois de Northern Beaches (274) ⚠️ | Northern Beaches › Terrey Hills | 1 |
| Bois de Northern Beaches (282) ⚠️ | Northern Beaches › Bilgola Beach | 1 |
| Grant Park ⚠️ | Burwood › Enfield | 1 |
| Bois de Inner West (85) ⚠️ | Inner West › Newtown | 1 |
| Bois de City of Sydney (122) ⚠️ | City of Sydney › Moore Park | 1 |
| Bois de Parramatta (191) ⚠️ | Parramatta › Oatlands | 1 |
| Bois de Parramatta (205) ⚠️ | Parramatta › North Rocks | 1 |
| Bois de Parramatta (209) ⚠️ | Parramatta › North Rocks | 1 |
| Bois de Parramatta (218) ⚠️ | Parramatta › North Rocks | 1 |
| Bois de Willoughby (50) ⚠️ | Willoughby › Castle Cove | 1 |
| Bois de Northern Beaches (294) ⚠️ | Northern Beaches › Cromer | 1 |
| Bois de Northern Beaches (297) ⚠️ | Northern Beaches › Cromer | 1 |
| Oxford Falls Peace Park ⚠️ | Northern Beaches › Oxford Falls | 1 |
| Bois de North Sydney (76) ⚠️ | North Sydney › Waverton | 1 |
| Bois de Northern Beaches (307) ⚠️ | Northern Beaches › Seaforth | 1 |
| Parc de Northern Beaches (92) ⚠️ | Northern Beaches › Scotland Island | 1 |
| Bois de Bayside (137) ⚠️ | Bayside › Eastlakes | 1 |
| Bois de North Sydney (94) ⚠️ | North Sydney › Wollstonecraft | 1 |
| Bois de North Sydney (97) ⚠️ | North Sydney › Neutral Bay | 1 |
| Bois de North Sydney (106) ⚠️ | North Sydney › Cremorne | 1 |
| Bois de Mosman (27) ⚠️ | Mosman › Mosman | 1 |
| Bois de North Sydney (133) ⚠️ | North Sydney › Neutral Bay | 1 |
| Parc de North Sydney (37) ⚠️ | North Sydney › Cammeray | 1 |
| Bois de Northern Beaches (317) ⚠️ | Northern Beaches › Duffys Forest | 1 |
| Maple Tree Road Reserve ⚠️ | Parramatta › Westmead | 1 |
| Bois de Randwick (106) ⚠️ | Randwick › Maroubra | 1 |
| Bois de Ryde (55) ⚠️ | Ryde › Macquarie Park | 1 |
| Bois de Inner West (99) ⚠️ | Inner West › Lilyfield | 1 |
| Bois de Randwick (110) ⚠️ | Randwick › Chifley | 1 |
| Little Lost Library Park ⚠️ | Ryde › Macquarie Park | 1 |
| Bois de North Sydney (145) ⚠️ | North Sydney › Cammeray | 1 |
| Parc de North Sydney (47) ⚠️ | North Sydney › Neutral Bay | 1 |
| Bois de North Sydney (159) ⚠️ | North Sydney › Wollstonecraft | 1 |
| Bois de Parramatta (224) ⚠️ | Parramatta › Epping | 1 |
| Gilchrist Park (2) ⚠️ | Bayside › Bexley North | 1 |
| Riverine Park ⚠️ | Bayside › Arncliffe | 1 |
| Cook Park (7) ⚠️ | Bayside › Sans Souci | 1 |
| Bennelong Park ⚠️ | Ryde › Putney | 1 |
| Parc de Canada Bay (32) ⚠️ | Canada Bay › Mortlake | 1 |
| Sawmillers Reserve ⚠️ | North Sydney › McMahons Point | 1 |
| Waverton Park ⚠️ | North Sydney › Waverton | 1 |
| Tambourine Bay Reserve ⚠️ | Lane Cove › Riverview | 1 |
| Lysaght Park ⚠️ | Canada Bay › Chiswick | 1 |
| Quarantine Reserve ⚠️ | Canada Bay › Abbotsford | 1 |
| Lovetts Reserve ⚠️ | Lane Cove › Lane Cove West | 1 |
| Cunninghams Reach ⚠️ | Lane Cove › Linley Point | 1 |
| Clarkes Point Reserve ⚠️ | Hunters Hill › Woolwich | 1 |
| Wistaria Gardens ⚠️ | Parramatta › Westmead | 1 |
| Gardiner Park ⚠️ | Bayside › Banksia | 1 |
| Cohen Park ⚠️ | Inner West › Annandale | 1 |
| Jubilee Park (4) ⚠️ | City of Sydney › Glebe | 1 |
| Looking Glass Bay Park ⚠️ | Ryde › Gladesville | 1 |
| Glades Bay Park ⚠️ | Ryde › Gladesville | 1 |
| Domain Tarpeian Precinct ⚠️ | City of Sydney › Sydney | 1 |
| Middle Creek Reserve ⚠️ | Northern Beaches › Cromer | 1 |
| Trumper Park ⚠️ | Woollahra › Paddington | 1 |
| Frenchmans Bay Reserve ⚠️ | Randwick › La Perouse | 1 |
| Anzac Avenue Reserve ⚠️ | Northern Beaches › Collaroy | 1 |
| Parc de Blacktown (285) ⚠️ | — | 1 |
| Binalong Park ⚠️ | Parramatta › Old Toongabbie | 1 |
| Caloola Reserve ⚠️ | Parramatta › Constitution Hill | 1 |
| Parc de Canada Bay (35) ⚠️ | Canada Bay › Cabarita | 1 |
| Allan Cunningham Reserve ⚠️ | Parramatta › Dundas Valley | 1 |
| Pierre de Coubertin Park ⚠️ | Parramatta › Newington | 1 |
| Coronation Reserve (2) ⚠️ | Burwood | 1 |
| Bois de Northern Beaches (338) ⚠️ | Northern Beaches › Beacon Hill | 1 |
| O.H. Reid Memorial Park ⚠️ | Willoughby › Chatswood West | 1 |
| Parc de Parramatta (127) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Parramatta (228) ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Haslam Creek Flats ⚠️ | Parramatta › Sydney Olympic Park | 1 |
| Bois de Northern Beaches (342) ⚠️ | Northern Beaches › Warriewood | 1 |
| Pine Grove ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Lane Cove (40) ⚠️ | Lane Cove › Greenwich | 1 |
| Parc de Northern Beaches (96) ⚠️ | Northern Beaches › Belrose | 1 |
| Bois de Northern Beaches (345) ⚠️ | Northern Beaches › Cromer | 1 |
| Bois de Randwick (111) ⚠️ | Randwick › Centennial Park | 1 |
| Bois de Randwick (112) ⚠️ | Randwick › Matraville | 1 |

3 465 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 4475 parc(s) hors de la fenêtre 10–125 cellules (4472 trop petit(s), 3 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 276 |
| military | 60 |
| prison | 24 |
| **Total déclaré** | **360** |
| dont dans une zone de ce territoire | 360 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Mascot | 276 |
| Bayside | 270 |
| Randwick | 30 |
| Parramatta | 28 |
| Sydney Olympic Park | 18 |
| Randwick | 16 |
| City of Sydney | 15 |
| Malabar | 14 |
| Potts Point | 10 |
| Silverwater | 10 |
| Inner West | 6 |
| Paddington | 5 |
| Mosman | 5 |
| Mosman | 5 |
| Watsons Bay | 4 |
| Woollahra | 4 |
| Waverton | 2 |
| North Sydney | 2 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
