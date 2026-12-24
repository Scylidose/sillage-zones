# New York

Pack `us-new-york` · version 1.1.0 · grille 200 m · États-Unis › New York

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 33 358 |
| dont restreintes (aéroport, militaire, prison) | 936 |
| dont sans chemin (aucune voie à moins de 60 m) | 62 |
| dont en forêt, sans chemin non plus | 57 |
| dont traversées par un cours d'eau, sans chemin non plus | 17 |
| Cellules retirées par le masque d'eau | 703 |
| Villes | 5 |
| Arrondissements et quartiers | 262 |
| Îles | 0 |
| Parcs | 2 016 |
| Repères pratiques | 44 454 |
| Lignes de transport en commun | 790 |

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

## Villes (5)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Queens | 12 295 | 219 | 12 076 | 816 | **11 260** | 5 (0 %) | 611 |
| Brooklyn | 7 805 | 141 | 7 664 | 29 | **7 635** | 12 (0 %) | 473 |
| Staten Island | 6 546 | 189 | 6 357 | 18 | **6 339** | 41 (1 %) | 193 |
| Bronx | 4 840 | 107 | 4 733 | 73 | **4 660** | 3 (0 %) | 306 |
| Manhattan | 2 572 | 47 | 2 525 | 0 | **2 525** | 1 (0 %) | 423 |

## Arrondissements et quartiers (262)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| New Springville-Willowbrook-Bulls Head-Travis | staten-island | 847 | 43 | 804 | 0 | **804** | 31 (4 %) | 18 |
| John F. Kennedy International Airport | queens | 792 | 8 | 784 | 697 | **87** |  |  |
| Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | staten-island | 752 | 12 | 740 | 0 | **740** |  | 15 |
| Annadale-Huguenot-Prince's Bay-Woodrow | staten-island | 728 | 17 | 711 | 0 | **711** |  | 33 |
| Tottenville-Charleston | staten-island | 509 | 5 | 504 | 9 | **495** | 4 (1 %) | 12 |
| Great Kills-Eltingville | staten-island | 470 | 1 | 469 | 0 | **469** |  | 16 |
| Pelham Bay Park | bronx | 402 | 39 | 363 | 0 | **363** | 1 (0 %) | 1 |
| Mariner's Harbor-Arlington-Graniteville | staten-island | 363 | 7 | 356 | 0 | **356** | 4 (1 %) | 11 |
| West New Brighton-Silver Lake-Grymes Hill | staten-island | 342 | 8 | 334 | 0 | **334** |  | 11 |
| South Ozone Park | queens | 331 | 0 | 331 | 0 | **331** |  | 8 |
| Grasmere-Arrochar-South Beach-Dongan Hills | staten-island | 323 | 9 | 314 | 0 | **314** |  | 11 |
| Westerleigh-Castleton Corners | staten-island | 313 | 1 | 312 | 0 | **312** |  | 9 |
| St. Albans | queens | 302 | 0 | 302 | 0 | **302** |  | 9 |
| Canarsie | brooklyn | 286 | 1 | 285 | 0 | **285** |  | 7 |
| Bayside | queens | 284 | 1 | 283 | 0 | **283** |  | 9 |
| Queens Village | queens | 282 | 0 | 282 | 0 | **282** |  | 13 |
| Douglaston-Little Neck | queens | 278 | 2 | 276 | 0 | **276** |  | 16 |
| College Point | queens | 276 | 9 | 267 | 0 | **267** |  | 10 |
| Arden Heights-Rossville | staten-island | 268 | 2 | 266 | 0 | **266** |  | 6 |
| Throgs Neck-Schuylerville | bronx | 269 | 5 | 264 | 0 | **264** |  | 9 |
| Sheepshead Bay-Manhattan Beach-Gerritsen Beach | brooklyn | 257 | 1 | 256 | 0 | **256** |  | 14 |
| Breezy Point-Belle Harbor-Rockaway Park-Broad Channel | queens | 271 | 17 | 254 | 0 | **254** |  | 12 |
| Riverdale-Spuyten Duyvil | bronx | 249 | 0 | 249 | 0 | **249** | 1 (0 %) | 21 |
| Bay Ridge | brooklyn | 248 | 1 | 247 | 0 | **247** |  | 15 |
| Carroll Gardens-Cobble Hill-Gowanus-Red Hook | brooklyn | 245 | 3 | 242 | 0 | **242** | 2 (1 %) | 22 |
| Far Rockaway-Bayswater | queens | 241 | 0 | 241 | 0 | **241** |  | 19 |
| New Dorp-Midland Beach | staten-island | 245 | 5 | 240 | 0 | **240** |  | 8 |
| Maspeth | queens | 237 | 0 | 237 | 0 | **237** |  | 18 |
| Marine Park-Mill Basin-Bergen Beach | brooklyn | 236 | 0 | 236 | 0 | **236** |  | 9 |
| Forest Hills | queens | 236 | 0 | 236 | 0 | **236** |  | 20 |
| Astoria (North)-Ditmars-Steinway | queens | 236 | 1 | 235 | 0 | **235** |  | 20 |
| Springfield Gardens (South)-Brookville | queens | 234 | 5 | 229 | 0 | **229** |  | 5 |
| Eastchester-Edenwald-Baychester | bronx | 230 | 3 | 227 | 0 | **227** |  | 7 |
| Auburndale | queens | 227 | 0 | 227 | 0 | **227** |  | 7 |
| Murray Hill-Broadway Flushing | queens | 226 | 0 | 226 | 0 | **226** |  | 14 |
| Bellerose | queens | 224 | 0 | 224 | 0 | **224** |  | 17 |
| Flatlands | brooklyn | 220 | 0 | 220 | 0 | **220** |  | 9 |
| Freshkills Park (North) | staten-island | 270 | 50 | 220 | 0 | **220** |  | 1 |
| Jacob Riis Park-Fort Tilden-Breezy Point Tip | queens | 221 | 2 | 219 | 0 | **219** |  | 4 |
| Oakwood-Richmondtown | staten-island | 224 | 5 | 219 | 0 | **219** |  | 4 |
| Barren Island-Floyd Bennett Field | brooklyn | 218 | 2 | 216 | 7 | **209** |  | 3 |
| East Williamsburg | brooklyn | 215 | 0 | 215 | 0 | **215** | 2 (1 %) | 14 |
| Whitestone-Beechhurst | queens | 213 | 1 | 212 | 0 | **212** |  | 15 |
| Howard Beach-Lindenwood | queens | 209 | 1 | 208 | 0 | **208** |  | 6 |
| Van Cortlandt Park | bronx | 207 | 5 | 202 | 0 | **202** |  | 1 |
| Rockaway Beach-Arverne-Edgemere | queens | 205 | 4 | 201 | 0 | **201** | 1 (0 %) | 16 |
| Sunset Park (West) | brooklyn | 201 | 3 | 198 | 0 | **198** | 6 (3 %) | 9 |
| Bensonhurst | brooklyn | 198 | 0 | 198 | 0 | **198** |  | 7 |
| Flushing Meadows-Corona Park | queens | 226 | 29 | 197 | 0 | **197** |  | 3 |
| Sunnyside | queens | 196 | 0 | 196 | 0 | **196** |  | 28 |
| Jamaica | queens | 190 | 0 | 190 | 0 | **190** |  | 10 |
| Baisley Park | queens | 193 | 3 | 190 | 0 | **190** |  | 4 |
| East New York-New Lots | brooklyn | 189 | 0 | 189 | 0 | **189** |  | 12 |
| Glen Oaks-Floral Park-New Hyde Park | queens | 185 | 0 | 185 | 0 | **185** |  | 11 |
| Coney Island-Sea Gate | brooklyn | 190 | 6 | 184 | 0 | **184** | 1 (1 %) | 15 |
| Hunts Point | bronx | 181 | 1 | 180 | 0 | **180** |  | 10 |
| Freshkills Park (South) | staten-island | 196 | 16 | 180 | 0 | **180** | 1 (1 %) | 2 |
| Rosedale | queens | 186 | 7 | 179 | 0 | **179** | 1 (1 %) | 3 |
| Elmhurst | queens | 175 | 0 | 175 | 0 | **175** |  | 18 |
| Mott Haven-Port Morris | bronx | 171 | 0 | 171 | 0 | **171** |  | 19 |
| Ridgewood | queens | 171 | 0 | 171 | 0 | **171** |  | 6 |
| Marine Park-Plumb Island | brooklyn | 172 | 2 | 170 | 0 | **170** |  | 3 |
| Jamaica Bay (East) | queens | 281 | 112 | 169 | 0 | **169** | 2 (1 %) | 2 |
| Bedford-Stuyvesant (East) | brooklyn | 166 | 0 | 166 | 0 | **166** |  | 20 |
| Borough Park | brooklyn | 163 | 0 | 163 | 0 | **163** |  | 4 |
| Laurelton | queens | 163 | 0 | 163 | 0 | **163** |  | 1 |
| Wakefield-Woodlawn | bronx | 163 | 2 | 161 | 0 | **161** |  | 2 |
| Jamaica Estates-Holliswood | queens | 160 | 0 | 160 | 0 | **160** |  | 4 |
| Oakland Gardens-Hollis Hills | queens | 159 | 0 | 159 | 0 | **159** |  | 9 |
| Bay Terrace-Clearview | queens | 158 | 1 | 157 | 0 | **157** |  | 4 |
| Jackson Heights | queens | 156 | 0 | 156 | 0 | **156** |  | 30 |
| Flushing-Willets Point | queens | 158 | 5 | 153 | 0 | **153** |  | 14 |
| South Jamaica | queens | 153 | 0 | 153 | 0 | **153** |  | 5 |
| Bedford-Stuyvesant (West) | brooklyn | 149 | 0 | 149 | 0 | **149** |  | 12 |
| Pomonok-Electchester-Hillcrest | queens | 146 | 0 | 146 | 0 | **146** |  | 6 |
| Rosebank-Shore Acres-Park Hill | staten-island | 146 | 1 | 145 | 0 | **145** |  | 9 |
| Port Richmond | staten-island | 145 | 0 | 145 | 0 | **145** |  | 7 |
| Crown Heights (North) | brooklyn | 143 | 0 | 143 | 0 | **143** |  | 4 |
| Gravesend (East)-Homecrest | brooklyn | 142 | 0 | 142 | 0 | **142** |  | 9 |
| Williamsbridge-Olinville | bronx | 144 | 2 | 142 | 0 | **142** |  | 4 |
| Middle Village | queens | 140 | 0 | 140 | 0 | **140** |  | 3 |
| Greenpoint | brooklyn | 142 | 3 | 139 | 0 | **139** |  | 19 |
| Gravesend (West) | brooklyn | 140 | 1 | 139 | 0 | **139** |  | 6 |
| Pelham Bay-Country Club-City Island | bronx | 143 | 4 | 139 | 0 | **139** |  | 5 |
| Springfield Gardens (North)-Rochdale Village | queens | 139 | 0 | 139 | 0 | **139** |  | 5 |
| Castle Hill-Unionport | bronx | 137 | 0 | 137 | 0 | **137** |  | 7 |
| Bronx Park | bronx | 141 | 4 | 137 | 0 | **137** |  | 2 |
| Kew Gardens Hills | queens | 137 | 0 | 137 | 0 | **137** |  | 28 |
| Fresh Meadows-Utopia | queens | 134 | 0 | 134 | 0 | **134** |  | 10 |
| Midwood | brooklyn | 132 | 0 | 132 | 0 | **132** |  | 4 |
| Cambria Heights | queens | 132 | 0 | 132 | 0 | **132** |  | 6 |
| Soundview-Bruckner-Bronx River | bronx | 133 | 2 | 131 | 0 | **131** |  | 7 |
| Central Park | manhattan | 157 | 27 | 130 | 0 | **130** |  | 5 |
| Woodside | queens | 128 | 0 | 128 | 0 | **128** |  | 20 |
| Highland Park-Cypress Hills Cemeteries (North) | queens | 129 | 1 | 128 | 0 | **128** |  | 1 |
| East New York-City Line | brooklyn | 128 | 1 | 127 | 0 | **127** |  | 9 |
| East Flushing | queens | 127 | 0 | 127 | 0 | **127** |  | 3 |
| Mapleton-Midwood (West) | brooklyn | 126 | 0 | 126 | 0 | **126** |  | 4 |
| Brownsville | brooklyn | 126 | 0 | 126 | 0 | **126** |  | 17 |
| Soundview-Clason Point | bronx | 123 | 1 | 122 | 0 | **122** |  | 9 |
| Glendale | queens | 122 | 0 | 122 | 0 | **122** |  | 4 |
| LaGuardia Airport | queens | 122 | 1 | 121 | 119 | **2** |  | 1 |
| Pelham Gardens | bronx | 120 | 0 | 120 | 0 | **120** |  | 5 |
| Richmond Hill | queens | 120 | 0 | 120 | 0 | **120** |  | 1 |
| East Elmhurst | queens | 119 | 0 | 119 | 0 | **119** |  | 15 |
| Dyker Heights | brooklyn | 115 | 0 | 115 | 0 | **115** |  | 5 |
| Jamaica Hills-Briarwood | queens | 115 | 0 | 115 | 0 | **115** |  | 6 |
| Williamsburg | brooklyn | 114 | 0 | 114 | 0 | **114** |  | 35 |
| Chelsea-Hudson Yards | manhattan | 120 | 6 | 114 | 0 | **114** |  | 17 |
| East New York (North) | brooklyn | 113 | 0 | 113 | 0 | **113** |  | 6 |
| East Flatbush-Rugby | brooklyn | 113 | 0 | 113 | 0 | **113** |  | 4 |
| Queensbridge-Ravenswood-Dutch Kills | queens | 113 | 0 | 113 | 0 | **113** |  | 12 |
| Morris Park | bronx | 112 | 0 | 112 | 0 | **112** |  | 3 |
| Bushwick (East) | brooklyn | 111 | 0 | 111 | 0 | **111** |  | 9 |
| Spring Creek-Starrett City | brooklyn | 112 | 1 | 111 | 0 | **111** |  | 3 |
| Queensboro Hill | queens | 111 | 0 | 111 | 0 | **111** |  | 4 |
| Concourse-Concourse Village | bronx | 110 | 0 | 110 | 0 | **110** |  | 9 |
| Madison | brooklyn | 109 | 0 | 109 | 0 | **109** |  | 3 |
| Long Island City-Hunters Point | queens | 109 | 0 | 109 | 0 | **109** |  | 22 |
| Astoria (East)-Woodside (North) | queens | 108 | 0 | 108 | 0 | **108** |  | 8 |
| Alley Pond Park | queens | 110 | 2 | 108 | 0 | **108** |  | 1 |
| East Harlem (North) | manhattan | 108 | 1 | 107 | 0 | **107** |  | 17 |
| St. George-New Brighton | staten-island | 108 | 1 | 107 | 0 | **107** |  | 10 |
| Co-op City | bronx | 118 | 13 | 105 | 0 | **105** |  |  |
| Park Slope | brooklyn | 104 | 0 | 104 | 0 | **104** |  | 5 |
| Prospect Park | brooklyn | 111 | 7 | 104 | 0 | **104** |  | 5 |
| Gravesend (South) | brooklyn | 103 | 0 | 103 | 0 | **103** | 1 (1 %) | 3 |
| Upper West Side (Central) | manhattan | 102 | 0 | 102 | 0 | **102** |  | 9 |
| Hollis | queens | 101 | 0 | 101 | 0 | **101** |  | 4 |
| Flatbush | brooklyn | 100 | 0 | 100 | 0 | **100** |  | 4 |
| Ozone Park | queens | 100 | 0 | 100 | 0 | **100** | 1 (1 %) | 8 |
| Washington Heights (North) | manhattan | 100 | 1 | 99 | 0 | **99** |  | 10 |
| Downtown Brooklyn-DUMBO-Boerum Hill | brooklyn | 98 | 0 | 98 | 0 | **98** |  | 23 |
| Prospect Lefferts Gardens-Wingate | brooklyn | 97 | 0 | 97 | 0 | **97** |  | 5 |
| Midtown-Times Square | manhattan | 97 | 0 | 97 | 0 | **97** |  | 14 |
| Randall's Island | manhattan | 98 | 1 | 97 | 0 | **97** |  | 2 |
| Tompkinsville-Stapleton-Clifton-Fox Hills | staten-island | 100 | 3 | 97 | 0 | **97** |  | 5 |
| Bushwick (West) | brooklyn | 96 | 0 | 96 | 0 | **96** |  | 7 |
| East Flatbush-Farragut | brooklyn | 96 | 0 | 96 | 0 | **96** |  | 3 |
| Woodhaven | queens | 96 | 0 | 96 | 0 | **96** |  | 3 |
| Cypress Hills | brooklyn | 95 | 0 | 95 | 0 | **95** |  | 3 |
| Great Kills Park | staten-island | 97 | 2 | 95 | 0 | **95** | 1 (1 %) | 1 |
| Corona | queens | 94 | 0 | 94 | 0 | **94** |  | 11 |
| Forest Park | queens | 95 | 1 | 94 | 0 | **94** |  | 1 |
| Harlem (North) | manhattan | 91 | 0 | 91 | 0 | **91** |  | 17 |
| Flatbush (West)-Ditmas Park-Parkville | brooklyn | 90 | 0 | 90 | 0 | **90** |  | 1 |
| Washington Heights (South) | manhattan | 87 | 0 | 87 | 0 | **87** |  | 8 |
| Green-Wood Cemetery | brooklyn | 85 | 0 | 85 | 0 | **85** |  | 1 |
| Ferry Point Park-St. Raymond Cemetery | bronx | 87 | 2 | 85 | 0 | **85** |  | 1 |
| Cunningham Park | queens | 84 | 0 | 84 | 0 | **84** |  | 2 |
| Bedford Park | bronx | 100 | 17 | 83 | 0 | **83** |  | 3 |
| Financial District-Battery Park City | manhattan | 83 | 0 | 83 | 0 | **83** |  | 36 |
| Upper East Side-Lenox Hill-Roosevelt Island | manhattan | 83 | 0 | 83 | 0 | **83** |  | 22 |
| Astoria (Central) | queens | 83 | 0 | 83 | 0 | **83** |  | 2 |
| Ocean Hill | brooklyn | 82 | 0 | 82 | 0 | **82** |  | 8 |
| East Flatbush-Erasmus | brooklyn | 82 | 0 | 82 | 0 | **82** |  | 1 |
| University Heights (South)-Morris Heights | bronx | 82 | 0 | 82 | 0 | **82** |  | 19 |
| Kew Gardens | queens | 82 | 0 | 82 | 0 | **82** |  | 4 |
| Bath Beach | brooklyn | 82 | 1 | 81 | 0 | **81** |  | 3 |
| Rego Park | queens | 81 | 0 | 81 | 0 | **81** |  | 7 |
| Crown Heights (South) | brooklyn | 80 | 0 | 80 | 0 | **80** |  | 3 |
| Upper East Side-Carnegie Hill | manhattan | 80 | 0 | 80 | 0 | **80** |  | 2 |
| Sunset Park (Central) | brooklyn | 79 | 0 | 79 | 0 | **79** |  | 2 |
| East Village | manhattan | 78 | 0 | 78 | 0 | **78** |  | 15 |
| Shirley Chisholm State Park | brooklyn | 75 | 1 | 74 | 0 | **74** |  | 1 |
| University Heights (North)-Fordham | bronx | 74 | 0 | 74 | 0 | **74** |  | 12 |
| Woodlawn Cemetery | bronx | 74 | 0 | 74 | 0 | **74** |  |  |
| Hell's Kitchen | manhattan | 75 | 2 | 73 | 0 | **73** |  | 9 |
| Rikers Island | bronx | 74 | 1 | 73 | 73 | **0** |  |  |
| East Flatbush-Remsen Village | brooklyn | 72 | 0 | 72 | 0 | **72** |  | 2 |
| Ozone Park (North) | queens | 72 | 0 | 72 | 0 | **72** |  | 7 |
| Fort Greene | brooklyn | 71 | 0 | 71 | 0 | **71** |  | 13 |
| Melrose | bronx | 71 | 0 | 71 | 0 | **71** |  | 8 |
| Kensington | brooklyn | 70 | 0 | 70 | 0 | **70** |  | 1 |
| East Harlem (South) | manhattan | 69 | 0 | 69 | 0 | **69** |  | 14 |
| Belmont | bronx | 68 | 0 | 68 | 0 | **68** |  | 12 |
| Hamilton Heights-Sugar Hill | manhattan | 68 | 0 | 68 | 0 | **68** |  | 8 |
| Lower East Side | manhattan | 67 | 0 | 67 | 0 | **67** |  | 21 |
| Morningside Heights | manhattan | 67 | 0 | 67 | 0 | **67** |  | 13 |
| South Richmond Hill | queens | 67 | 0 | 67 | 0 | **67** |  | 3 |
| Pelham Parkway-Van Nest | bronx | 64 | 0 | 64 | 0 | **64** |  | 3 |
| Allerton | bronx | 64 | 0 | 64 | 0 | **64** |  | 2 |
| Murray Hill-Kips Bay | manhattan | 64 | 0 | 64 | 0 | **64** |  | 21 |
| Norwood | bronx | 63 | 0 | 63 | 0 | **63** |  | 3 |
| Upper West Side-Lincoln Square | manhattan | 64 | 1 | 63 | 0 | **63** |  | 16 |
| Longwood | bronx | 62 | 0 | 62 | 0 | **62** |  | 17 |
| Tremont | bronx | 62 | 0 | 62 | 0 | **62** |  | 11 |
| Westchester Square | bronx | 62 | 0 | 62 | 0 | **62** |  | 1 |
| Windsor Terrace-South Slope | brooklyn | 61 | 0 | 61 | 0 | **61** |  | 9 |
| Crotona Park East | bronx | 63 | 2 | 61 | 0 | **61** |  | 10 |
| Midtown South-Flatiron-Union Square | manhattan | 61 | 0 | 61 | 0 | **61** |  | 8 |
| South Williamsburg | brooklyn | 60 | 0 | 60 | 0 | **60** |  | 17 |
| Clinton Hill | brooklyn | 59 | 0 | 59 | 0 | **59** |  | 7 |
| Calvary & Mount Zion Cemeteries | queens | 58 | 0 | 58 | 0 | **58** |  |  |
| Harlem (South) | manhattan | 57 | 0 | 57 | 0 | **57** |  | 6 |
| Inwood | manhattan | 57 | 0 | 57 | 0 | **57** | 1 (2 %) | 5 |
| North Corona | queens | 57 | 0 | 57 | 0 | **57** |  | 3 |
| Upper East Side-Yorkville | manhattan | 57 | 1 | 56 | 0 | **56** |  | 7 |
| Brighton Beach | brooklyn | 55 | 0 | 55 | 0 | **55** |  | 8 |
| Morrisania | bronx | 55 | 0 | 55 | 0 | **55** |  | 14 |
| Mount Eden-Claremont (West) | bronx | 55 | 0 | 55 | 0 | **55** |  | 10 |
| SoHo-Little Italy-Hudson Square | manhattan | 56 | 1 | 55 | 0 | **55** |  | 14 |
| East Midtown-Turtle Bay | manhattan | 54 | 0 | 54 | 0 | **54** |  | 11 |
| Highbridge | bronx | 53 | 0 | 53 | 0 | **53** |  | 3 |
| West Village | manhattan | 55 | 2 | 53 | 0 | **53** |  | 21 |
| Upper West Side-Manhattan Valley | manhattan | 53 | 0 | 53 | 0 | **53** |  | 10 |
| Jamaica Bay (West) | brooklyn | 157 | 106 | 51 | 0 | **51** |  | 1 |
| Kingsbridge-Marble Hill | bronx | 51 | 0 | 51 | 0 | **51** |  | 2 |
| Hutchinson Metro Center | bronx | 51 | 0 | 51 | 0 | **51** |  | 2 |
| Mount Hope | bronx | 50 | 0 | 50 | 0 | **50** |  | 12 |
| Tribeca-Civic Center | manhattan | 51 | 3 | 48 | 0 | **48** |  | 13 |
| The Battery-Governors Island-Ellis Island-Liberty Island | manhattan | 49 | 1 | 48 | 0 | **48** |  | 2 |
| Sunset Park (East)-Borough Park (West) | brooklyn | 47 | 0 | 47 | 0 | **47** |  | 3 |
| Kingsbridge Heights-Van Cortlandt Village | bronx | 47 | 0 | 47 | 0 | **47** |  | 10 |
| Spring Creek Park | queens | 48 | 1 | 47 | 0 | **47** |  | 1 |
| McGuire Fields | brooklyn | 46 | 0 | 46 | 0 | **46** |  | 2 |
| Canarsie Park & Pier | brooklyn | 47 | 1 | 46 | 0 | **46** |  | 2 |
| West Farms | bronx | 46 | 0 | 46 | 0 | **46** |  | 11 |
| Chinatown-Two Bridges | manhattan | 46 | 0 | 46 | 0 | **46** |  | 19 |
| Manhattanville-West Harlem | manhattan | 44 | 0 | 44 | 0 | **44** |  | 8 |
| Old Astoria-Hallets Point | queens | 44 | 0 | 44 | 0 | **44** |  | 3 |
| Miller Field | staten-island | 44 | 0 | 44 | 0 | **44** |  | 1 |
| Kissena Park | queens | 45 | 2 | 43 | 0 | **43** |  | 1 |
| Prospect Heights | brooklyn | 42 | 0 | 42 | 0 | **42** |  | 4 |
| Greenwich Village | manhattan | 42 | 0 | 42 | 0 | **42** |  | 8 |
| Brooklyn Heights | brooklyn | 41 | 0 | 41 | 0 | **41** |  | 8 |
| Dyker Beach Park | brooklyn | 41 | 0 | 41 | 1 | **40** |  | 2 |
| Inwood Hill Park | manhattan | 41 | 0 | 41 | 0 | **41** |  | 1 |
| Claremont Village-Claremont (East) | bronx | 39 | 0 | 39 | 0 | **39** |  | 6 |
| Mount Hebron & Cedar Grove Cemeteries | queens | 39 | 0 | 39 | 0 | **39** |  |  |
| Fort Wadsworth | staten-island | 40 | 1 | 39 | 9 | **30** |  | 2 |
| Parkchester | bronx | 38 | 0 | 38 | 0 | **38** |  | 7 |
| Brooklyn Navy Yard | brooklyn | 37 | 0 | 37 | 0 | **37** |  |  |
| Sunnyside Yards (South) | queens | 36 | 0 | 36 | 0 | **36** |  | 1 |
| Rockaway Community Park | queens | 37 | 1 | 36 | 0 | **36** |  | 1 |
| Fort Hamilton | brooklyn | 35 | 0 | 35 | 21 | **14** |  | 1 |
| St. John Cemetery | queens | 35 | 0 | 35 | 0 | **35** |  |  |
| Highland Park-Cypress Hills Cemeteries (South) | brooklyn | 33 | 0 | 33 | 0 | **33** |  |  |
| Highbridge Park | manhattan | 32 | 0 | 32 | 0 | **32** |  | 3 |
| Mount Olivet & All Faiths Cemeteries | queens | 32 | 0 | 32 | 0 | **32** |  |  |
| Fordham Heights | bronx | 30 | 0 | 30 | 0 | **30** |  | 1 |
| Soundview Park | bronx | 32 | 2 | 30 | 0 | **30** |  | 1 |
| Gramercy | manhattan | 30 | 0 | 30 | 0 | **30** |  | 4 |
| Crotona Park | bronx | 28 | 1 | 27 | 0 | **27** |  | 1 |
| Fort Totten | queens | 28 | 2 | 26 | 0 | **26** |  | 1 |
| Stuyvesant Town-Peter Cooper Village | manhattan | 23 | 0 | 23 | 0 | **23** |  | 5 |
| The Evergreens Cemetery | brooklyn | 22 | 0 | 22 | 0 | **22** |  |  |
| Middle Village Cemetery | queens | 22 | 0 | 22 | 0 | **22** |  |  |
| Montefiore Cemetery | queens | 22 | 0 | 22 | 0 | **22** |  |  |
| St. Michael's Cemetery | queens | 18 | 0 | 18 | 0 | **18** |  | 1 |
| Hart Island | bronx | 18 | 1 | 17 | 0 | **17** |  |  |
| Sunnyside Yards (North) | queens | 17 | 0 | 17 | 0 | **17** |  |  |
| Calvert Vaux Park | brooklyn | 16 | 0 | 16 | 0 | **16** |  | 2 |
| Holy Cross Cemetery | brooklyn | 16 | 0 | 16 | 0 | **16** |  |  |
| Snug Harbor | staten-island | 14 | 0 | 14 | 0 | **14** |  | 1 |
| Yankee Stadium-Macombs Dam Park | bronx | 12 | 0 | 12 | 0 | **12** |  | 2 |
| Astoria Park | queens | 12 | 0 | 12 | 0 | **12** |  | 1 |
| Claremont Park | bronx | 10 | 0 | 10 | 0 | **10** |  | 1 |
| Lincoln Terrace Park | brooklyn | 5 | 0 | 5 | 0 | **5** |  | 1 |
| North & South Brother Islands | bronx | 3 | 0 | 3 | 0 | **3** | 1 (33 %) |  |
| United Nations | manhattan | 3 | 0 | 3 | 0 | **3** |  | 1 |
| Hoffman & Swinburne Islands | staten-island | 2 | 0 | 2 | 0 | **2** |  |  |

## Parcs (2016)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Freshkills Park ⚠️ | Staten Island › Freshkills Park (North) | 356 |
| Pelham Bay Park ⚠️ | Bronx › Pelham Bay Park | 353 |
| Jamaica Bay Wildlife Refuge ⚠️ | Queens › Jamaica Bay (East) | 223 |
| Floyd Bennett Field ⚠️ | Brooklyn › Barren Island-Floyd Bennett Field | 220 |
| Van Cortlandt Park ⚠️ | Bronx › Van Cortlandt Park | 194 |
| Flushing Meadows-Corona Park ⚠️ | Queens › Flushing Meadows-Corona Park | 189 |
| Bronx Park ⚠️ | Bronx › Bronx Park | 126 |
| Central Park | Manhattan › Central Park | 122 |
| Alley Pond Park | Queens › Alley Pond Park | 107 |
| Marine Park | Brooklyn › Marine Park-Plumb Island | 107 |
| La Tourette Park | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 103 |
| Forest Park | Queens › Forest Park | 98 |
| Great Kills Park (2) | Staten Island › Great Kills Park | 96 |
| Fort Tilden | Queens › Jacob Riis Park-Fort Tilden-Breezy Point Tip | 83 |
| Cunningham Park (2) | Queens › Cunningham Park | 79 |
| Prospect Park | Brooklyn › Prospect Park | 75 |
| Shirley Chisholm State Park | Brooklyn › Shirley Chisholm State Park | 71 |
| Breezy Point Tip | Queens › Jacob Riis Park-Fort Tilden-Breezy Point Tip | 56 |
| Jacob Riis Park | Queens › Jacob Riis Park-Fort Tilden-Breezy Point Tip | 49 |
| Willowbrook Park | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 45 |
| Spring Creek Park | Queens › Spring Creek Park | 44 |
| Clay Pit Ponds State Park Preserve | Staten Island › Tottenville-Charleston | 44 |
| Blue Heron Park | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 44 |
| Brookfield Park | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 43 |
| Randalls Island Park | Manhattan › Randall's Island | 38 |
| Idlewild Park | Queens › Springfield Gardens (South)-Brookville | 38 |
| Wolfe's Pond Park | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 37 |
| Dyker Beach Park | Brooklyn › Dyker Beach Park | 35 |
| Rockaway Community Park | Queens › Rockaway Community Park | 35 |
| Sweet Bay Magnolia Preserve | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 35 |
| Clove Lakes Park | Staten Island › Westerleigh-Castleton Corners | 32 |
| Arden Woods | Staten Island › Arden Heights-Rossville | 31 |
| Governors Island | Manhattan › The Battery-Governors Island-Ellis Island-Liberty Island | 31 |
| Inwood Hill Park | Manhattan › Inwood Hill Park | 31 |
| Saw Mill Creek Wetland | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 30 |
| Miller Field | Staten Island › Miller Field | 29 |
| Fort Wadsworth | Staten Island › Fort Wadsworth | 29 |
| Soundview Park | Bronx › Soundview Park | 29 |
| Parc de Staten Island (11) | Staten Island › Fort Wadsworth | 29 |
| Blood Root Valley | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 29 |
| Highbridge Park | Manhattan › Highbridge Park | 28 |
| Conference House Park | Staten Island › Tottenville-Charleston | 27 |
| Great Kills Park | Staten Island › Oakwood-Richmondtown | 27 |
| Fort Washington Park | Manhattan › Washington Heights (North) | 27 |
| Bloomingdale Park | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 26 |
| Highland Park | Queens › Highland Park-Cypress Hills Cemeteries (North) | 25 |
| Kissena Park | Queens › Kissena Park | 25 |
| Cunningham Park | Queens › Cunningham Park | 24 |
| Mount Loretto Unique Area | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 24 |
| Bergen Beach | Brooklyn › McGuire Fields | 24 |
| Canarsie Park | Brooklyn › Canarsie Park & Pier | 24 |
| Ocean Breeze Park | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 23 |
| Crotona Park | Bronx › Crotona Park | 23 |
| Long Pond Park | Staten Island › Tottenville-Charleston | 22 |
| Ferry Point Park | Bronx › Ferry Point Park-St. Raymond Cemetery | 22 |
| Baisley Pond Park | Queens › Baisley Park | 20 |
| Spring Creek Park (2) | Brooklyn › East New York-City Line | 20 |
| Richmond Parkway | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 19 |
| Paerdegat Basin Park | Brooklyn › Marine Park-Mill Basin-Bergen Beach | 18 |
| Hook Creek Wildlife Sanctuary | Queens › Rosedale | 17 |
| McGuire Fields | Brooklyn › McGuire Fields | 17 |
| High Rock Park | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 16 |
| Riverside Park (2) | Manhattan › Morningside Heights | 16 |
| New Creek Bluebelt | Staten Island › New Dorp-Midland Beach | 16 |
| Brookville Park | Queens › Springfield Gardens (South)-Brookville | 15 |
| Piping Plover Protected area | Queens › Jacob Riis Park-Fort Tilden-Breezy Point Tip | 15 |
| Bronx River Parkway | Bronx › Williamsbridge-Olinville | 15 |
| Lemon Creek Park | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 15 |
| Wards Island Park | Manhattan › Randall's Island | 14 |
| Kissena Corridor Park (2) | Queens › Queensboro Hill | 14 |
| Island of Meadows | Staten Island › Freshkills Park (South) | 14 |
| Snug Harbor Cultural Center and Botanical Garden | Staten Island › Snug Harbor | 13 |
| Mariner's Marsh Park | Staten Island › Mariner's Harbor-Arlington-Graniteville | 13 |
| Fort Tryon Park | Manhattan › Washington Heights (North) | 13 |
| Arbutus Creek Bluebelt (2) | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 13 |
| Riverside Park (3) | Manhattan › Upper West Side (Central) | 13 |
| Calvert Vaux Park | Brooklyn › Calvert Vaux Park | 13 |
| Brooklyn Bridge Park | Manhattan › Financial District-Battery Park City | 12 |
| Pelham Parkway | Bronx › Morris Park | 12 |
| Leif Ericson Drive | Brooklyn › Bath Beach | 12 |
| Plumb Beach | Brooklyn › Marine Park-Plumb Island | 12 |
| Reed's Basket Willow Swamp Park | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 12 |
| Jamaica Bay Park | Queens › Far Rockaway-Bayswater | 12 |
| Old Place Creek Tidal Wetlands Area | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 12 |
| Silver Lake Park | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 11 |
| Midland Beach | Staten Island › New Dorp-Midland Beach | 11 |
| Riverside Park | Manhattan › Hamilton Heights-Sugar Hill | 11 |
| Fairview Park | Staten Island › Tottenville-Charleston | 11 |
| Fort Totten Park | Queens › Fort Totten | 11 |
| Leif Ericson Drive (3) | Brooklyn › Sheepshead Bay-Manhattan Beach-Gerritsen Beach | 11 |
| Mill Creek Bluebelt | Staten Island › Tottenville-Charleston | 10 |
| Juniper Valley Park | Queens › Middle Village | 10 |
| Moshulu Parkway | Bronx › Norwood | 10 |
| North Mount Loretto State Forest | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 10 |
| Canarsie Pier | Brooklyn › Canarsie Park & Pier | 10 |
| Lemon Creek Tidal Wetlands Area | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 10 |
| Deere Park ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 9 |
| Crocheron Park ⚠️ | Queens › Bayside | 9 |
| Todt Hill Woods ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 9 |
| Roy Wilkins Park ⚠️ | Queens › St. Albans | 9 |
| Fresh Creek Nature Preserve ⚠️ | Brooklyn › Spring Creek-Starrett City | 9 |
| Goethals Pond Complex State Tidal Wetland ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 9 |
| Hudson River Park ⚠️ | Manhattan › Chelsea-Hudson Yards | 9 |
| Saint Mary's Park ⚠️ | Bronx › Mott Haven-Port Morris | 8 |
| Four Sparrow Marsh ⚠️ | Brooklyn › Barren Island-Floyd Bennett Field | 8 |
| Hybrid Oak Woods Park ⚠️ | Staten Island › Tottenville-Charleston | 8 |
| Red Hook Park ⚠️ | Brooklyn › Carroll Gardens-Cobble Hill-Gowanus-Red Hook | 8 |
| South Beach Wetlands ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 8 |
| Claremont Park ⚠️ | Bronx › Claremont Park | 7 |
| Pugsley Creek Park ⚠️ | Bronx › Soundview-Clason Point | 7 |
| Shore Road Park ⚠️ | Brooklyn › Bay Ridge | 7 |
| Manhattan Beach Park ⚠️ | Brooklyn › Sheepshead Bay-Manhattan Beach-Gerritsen Beach | 7 |
| John V. Lindsay East River Park ⚠️ | Manhattan › East Village | 7 |
| Astoria Park ⚠️ | Queens › Astoria Park | 7 |
| Rookery ⚠️ | Brooklyn › Jamaica Bay (West) | 7 |
| Richmond Creek Bluebelt ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 7 |
| Kissena Corridor Park ⚠️ | Queens › Auburndale | 6 |
| Meredith Woods ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 6 |
| Goodhue Park ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 6 |
| Prospect Park Parade Ground ⚠️ | Brooklyn › Prospect Park | 6 |
| Riverbank State Park ⚠️ | Manhattan › Hamilton Heights-Sugar Hill | 6 |
| Seton Falls Park ⚠️ | Bronx › Eastchester-Edenwald-Baychester | 6 |
| Parc de Queens (9) ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 6 |
| Hutchinson River Parkway ⚠️ | Bronx › Hutchinson Metro Center | 6 |
| Queens County Farm Museum ⚠️ | Queens › Bellerose | 6 |
| Kaiser Park ⚠️ | Brooklyn › Coney Island-Sea Gate | 6 |
| Arverne East Nature Preserve ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 6 |
| Arlington Marsh Park ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 6 |
| Udall's Cove And Ravine Natural Resource Area ⚠️ | Queens › Douglaston-Little Neck | 6 |
| Sweet Brook Bluebelt (4) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 6 |
| Parc de Bronx (32) ⚠️ | Bronx › Soundview-Bruckner-Bronx River | 6 |
| Park Village's ⚠️ | Staten Island › Arden Heights-Rossville | 5 |
| Morningside Park ⚠️ | Manhattan › Morningside Heights | 5 |
| Hermon A MacNeil Park ⚠️ | Queens › College Point | 5 |
| Sunset Park ⚠️ | Brooklyn › Sunset Park (Central) | 5 |
| Dubos Point Wildlife Sanctuary ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 5 |
| Riverdale Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 5 |
| Saint Francis Woodlands ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 5 |
| Owl Hollow Fields ⚠️ | Staten Island › Freshkills Park (South) | 5 |
| South Beach ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 5 |
| McCarren Park ⚠️ | Brooklyn › Williamsburg | 5 |
| Macombs Dam Park ⚠️ | Bronx › Yankee Stadium-Macombs Dam Park | 5 |
| Riverside Park South ⚠️ | Manhattan › Upper West Side-Lincoln Square | 5 |
| Fort Greene Park ⚠️ | Brooklyn › Fort Greene | 4 |
| King Fisher Park ⚠️ | Staten Island › Great Kills-Eltingville | 4 |
| Serpentine Art and Nature Commons ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 4 |
| Neck Creek Preserve ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 4 |
| Owl’s Head Park ⚠️ | Brooklyn › Bay Ridge | 4 |
| Little Bay Park ⚠️ | Queens › Whitestone-Beechhurst | 4 |
| Parc de Manhattan (7) ⚠️ | Manhattan › Upper West Side (Central) | 4 |
| Springfield Park ⚠️ | Queens › Springfield Gardens (South)-Brookville | 4 |
| Harlem River Drive Park ⚠️ | Manhattan › East Harlem (North) | 4 |
| Riverdale Park (3) ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 4 |
| Broad Channel American Park ⚠️ | Queens › Breezy Point-Belle Harbor-Rockaway Park-Broad Channel | 4 |
| Roberto Clemente State Park ⚠️ | Bronx › University Heights (South)-Morris Heights | 4 |
| Bensonhurst Park ⚠️ | Brooklyn › Bath Beach | 4 |
| Michaelis-Bayswater Park ⚠️ | Queens › Far Rockaway-Bayswater | 4 |
| Six Diamonds Park ⚠️ | Brooklyn › Calvert Vaux Park | 4 |
| Seidenburg Park ⚠️ | Staten Island › Great Kills-Eltingville | 4 |
| Cedar Grove Park ⚠️ | Staten Island › New Dorp-Midland Beach | 4 |
| Starlight Park ⚠️ | Bronx › Crotona Park East | 4 |
| Bunker Ponds Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 4 |
| Historic Richmond Town ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 4 |
| Reverend T. Wendell Foster Park ⚠️ | Bronx › Yankee Stadium-Macombs Dam Park | 4 |
| Battery Park ⚠️ | Manhattan › The Battery-Governors Island-Ellis Island-Liberty Island | 3 |
| Gantry Plaza State Park (2) ⚠️ | Queens › Long Island City-Hunters Point | 3 |
| Father Macris Park ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 3 |
| Eibs Pond Park ⚠️ | Staten Island › Rosebank-Shore Acres-Park Hill | 3 |
| Decker Farm ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 3 |
| Jones Woods Park ⚠️ | Staten Island › St. George-New Brighton | 3 |
| Queensbridge Park ⚠️ | Queens › Queensbridge-Ravenswood-Dutch Kills | 3 |
| Carl Schurz Park ⚠️ | Manhattan › Upper East Side-Yorkville | 3 |
| Flushing Fields ⚠️ | Queens › Murray Hill-Broadway Flushing | 3 |
| Vernam Barbadoes Peninsula ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 3 |
| Lincoln Terrace Park / Arthur S. Somers Park ⚠️ | Brooklyn › Lincoln Terrace Park | 3 |
| Marcus Garvey Memorial Park ⚠️ | Manhattan › East Harlem (North) | 3 |
| Frank M. Charles Memorial Park ⚠️ | Queens › Howard Beach-Lindenwood | 3 |
| Rufus King Park ⚠️ | Queens › Jamaica | 3 |
| Raoul Wallenberg Forest ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 3 |
| Williamsbridge Oval ⚠️ | Bronx › Norwood | 3 |
| Nelson A. Rockefeller Park ⚠️ | Manhattan › Financial District-Battery Park City | 3 |
| Sharrotts Shoreline ⚠️ | Staten Island › Tottenville-Charleston | 3 |
| Udell's Cove ⚠️ | Queens › Douglaston-Little Neck | 3 |
| Leif Ericson Drive (2) ⚠️ | Brooklyn › Gravesend (West) | 3 |
| Parc de Queens (105) ⚠️ | Queens › Far Rockaway-Bayswater | 3 |
| Ocean Breeze ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 3 |
| Franz Sigel Park ⚠️ | Bronx › Concourse-Concourse Village | 3 |
| Aqueduct Walk ⚠️ | Bronx › University Heights (South)-Morris Heights | 3 |
| Breukelen Ballfields ⚠️ | Brooklyn › Canarsie | 3 |
| Leif Ericson Park ⚠️ | Brooklyn › Bay Ridge | 3 |
| Butler Manor Woods ⚠️ | Staten Island › Tottenville-Charleston | 3 |
| Bayswater Point State Park ⚠️ | Queens › Far Rockaway-Bayswater | 3 |
| Shooters Island ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 3 |
| Columbus Park ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 2 |
| Bryant Park ⚠️ | Manhattan › Midtown-Times Square | 2 |
| Madison Square Park ⚠️ | Manhattan › Midtown South-Flatiron-Union Square | 2 |
| Washington Square Park ⚠️ | Manhattan › Greenwich Village | 2 |
| Frank Golden Park ⚠️ | Queens › College Point | 2 |
| Tompkins Square Park ⚠️ | Manhattan › East Village | 2 |
| Bowne Park ⚠️ | Queens › Murray Hill-Broadway Flushing | 2 |
| Marsha P. Johnson State Park ⚠️ | Brooklyn › Williamsburg | 2 |
| Monsignor McGolrick Park ⚠️ | Brooklyn › Greenpoint | 2 |
| Arthur von Briesen Park ⚠️ | Staten Island › Rosebank-Shore Acres-Park Hill | 2 |
| Last Chance Pond Park ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 2 |
| Heritage Park ⚠️ | Staten Island › Port Richmond | 2 |
| Northerleigh Park ⚠️ | Staten Island › Westerleigh-Castleton Corners | 2 |
| Old Town Playground ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 2 |
| Seaside Nature Park ⚠️ | Staten Island › Great Kills-Eltingville | 2 |
| Egbertville Ravine ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 2 |
| Arbutus Creek Bluebelt ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 2 |
| Coffey Park ⚠️ | Brooklyn › Carroll Gardens-Cobble Hill-Gowanus-Red Hook | 2 |
| Commodore Barry Park ⚠️ | Brooklyn › Fort Greene | 2 |
| Isham Park ⚠️ | Manhattan › Inwood | 2 |
| Thomas Jefferson Park ⚠️ | Manhattan › East Harlem (North) | 2 |
| Jackie Robinson Park ⚠️ | Manhattan › Hamilton Heights-Sugar Hill | 2 |
| Elmjack Little League ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 2 |
| College Point Fields ⚠️ | Queens › College Point | 2 |
| Bayside Athletic Field ⚠️ | Queens › Auburndale | 2 |
| John Golden Park ⚠️ | Queens › Bayside | 2 |
| Gwen Ifill Park ⚠️ | Queens › Springfield Gardens (North)-Rochdale Village | 2 |
| Mill Pond Park ⚠️ | Bronx › Concourse-Concourse Village | 2 |
| Barretto Point Park ⚠️ | Bronx › Hunts Point | 2 |
| Captain Tilly Park ⚠️ | Queens › Jamaica Hills-Briarwood | 2 |
| Walter Gladwin Park ⚠️ | Bronx › Tremont | 2 |
| University Woods Park ⚠️ | Bronx › University Heights (South)-Morris Heights | 2 |
| Elmhurst Park ⚠️ | Queens › Elmhurst | 2 |
| St. James Park ⚠️ | Bronx › University Heights (North)-Fordham | 2 |
| Harris Park ⚠️ | Bronx › Bedford Park | 2 |
| Broad Channel Wetlands ⚠️ | Queens › Breezy Point-Belle Harbor-Rockaway Park-Broad Channel | 2 |
| Long Island Motor Parkway ⚠️ | Queens › Oakland Gardens-Hollis Hills | 2 |
| Parc de Queens (55) ⚠️ | Queens › Flushing Meadows-Corona Park | 2 |
| St. John's Park ⚠️ | Brooklyn › Crown Heights (North) | 2 |
| Bush Terminal Park ⚠️ | Brooklyn › Sunset Park (West) | 2 |
| Jerome Park ⚠️ | Bronx › Bedford Park | 2 |
| Parc de Bronx (5) ⚠️ | Bronx › Soundview-Clason Point | 2 |
| Joseph F. Mafera Park ⚠️ | Queens › Ridgewood | 2 |
| Starrett City Park ⚠️ | Brooklyn › Spring Creek-Starrett City | 2 |
| O'Donohue Park ⚠️ | Queens › Far Rockaway-Bayswater | 2 |
| Lemon Creek - Sandy Brook Bluebelt (6) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 2 |
| Castle Hill Park ⚠️ | Bronx › Soundview-Clason Point | 2 |
| Asser Levy Park ⚠️ | Brooklyn › Coney Island-Sea Gate | 2 |
| Memorial Field Park ⚠️ | Queens › Douglaston-Little Neck | 2 |
| Sara D. Roosevelt Park ⚠️ | Manhattan › Lower East Side | 2 |
| Sweet Brook Bluebelt (2) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 2 |
| Sweet Brook Bluebelt (3) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 2 |
| Lemon Creek - Sandy Brook Bluebelt (7) ⚠️ | Staten Island › Arden Heights-Rossville | 2 |
| Betsy Head Park ⚠️ | Brooklyn › Brownsville | 2 |
| Wood Duck Pond Bluebelt ⚠️ | Staten Island › Great Kills-Eltingville | 2 |
| Kings Bay Field ⚠️ | Brooklyn › Sheepshead Bay-Manhattan Beach-Gerritsen Beach | 2 |
| Tudor Park ⚠️ | Queens › Ozone Park | 2 |
| Walt Whitman Park ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Maritcha R. Lyons Park ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Dr. Gertrude B. Kelly Playground ⚠️ | Manhattan › Chelsea-Hudson Yards | 1 |
| Chelsea Park ⚠️ | Manhattan › Chelsea-Hudson Yards | 1 |
| Chelsea Waterside Park ⚠️ | Manhattan › Chelsea-Hudson Yards | 1 |
| Washington Market Park ⚠️ | Manhattan › Tribeca-Civic Center | 1 |
| Harvey Park ⚠️ | Queens › Whitestone-Beechhurst | 1 |
| Francis Lewis Park ⚠️ | Queens › Whitestone-Beechhurst | 1 |
| Raymond O'Conner Park ⚠️ | Queens › Bayside | 1 |
| Gantry Plaza State Park ⚠️ | Queens › Long Island City-Hunters Point | 1 |
| Murray Playground ⚠️ | Queens › Long Island City-Hunters Point | 1 |
| Rainey Park ⚠️ | Queens › Queensbridge-Ravenswood-Dutch Kills | 1 |
| Joe Sabba Park ⚠️ | Queens › Sunnyside | 1 |
| Mount Prospect Park ⚠️ | Brooklyn › Prospect Park | 1 |
| Asser Levy Playground ⚠️ | Manhattan › Murray Hill-Kips Bay | 1 |
| Allison Pond Park ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 1 |
| Arbutus Woods Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Wegener Park ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Laredo Avenue Parcel ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Graniteville Swamp Park ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 1 |
| Parc de Staten Island ⚠️ | Staten Island › New Dorp-Midland Beach | 1 |
| Hero Park ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 1 |
| Walker Park ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 1 |
| Rev. Dr. Maggie Howard Playground ⚠️ | Staten Island › Tompkinsville-Stapleton-Clifton-Fox Hills | 1 |
| Alice Austen House and Park ⚠️ | Staten Island › Rosebank-Shore Acres-Park Hill | 1 |
| Corporal Thompson Park ⚠️ | Staten Island › Port Richmond | 1 |
| Faber Park ⚠️ | Staten Island › Port Richmond | 1 |
| Westwood Park ⚠️ | Staten Island › Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights | 1 |
| Ingram Woods ⚠️ | Staten Island › Westerleigh-Castleton Corners | 1 |
| Austin J. McDonald Playground ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 1 |
| Nicholas Lia Memorial Park ⚠️ | Staten Island › St. George-New Brighton | 1 |
| Clove's Tail ⚠️ | Staten Island › Westerleigh-Castleton Corners | 1 |
| Gerard P. Dugan Park ⚠️ | Staten Island › Oakwood-Richmondtown | 1 |
| Terrace Playground ⚠️ | Staten Island › West New Brighton-Silver Lake-Grymes Hill | 1 |
| Sobel Court Park ⚠️ | Staten Island › Rosebank-Shore Acres-Park Hill | 1 |
| Bobbie Lewis Jr. Playground ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 1 |
| Naples Playground ⚠️ | Staten Island › Grasmere-Arrochar-South Beach-Dongan Hills | 1 |
| Double Nickel Playground ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Lemon Creek - Sandy Brook Bluebelt (2) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Lemon Creek - Sandy Brook Bluebelt (5) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Joseph Manna Park ⚠️ | Staten Island › Mariner's Harbor-Arlington-Graniteville | 1 |
| Parc de Bronx ⚠️ | Bronx › Soundview-Clason Point | 1 |
| Parc de Bronx (2) ⚠️ | Bronx › Soundview-Clason Point | 1 |
| Lafayette Avenue Park ⚠️ | Bronx › Hunts Point | 1 |
| Macri Triangle ⚠️ | Brooklyn › East Williamsburg | 1 |
| Parc de Staten Island (2) ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 1 |
| Brower Park ⚠️ | Brooklyn › Crown Heights (North) | 1 |
| McKinley Park ⚠️ | Brooklyn › Dyker Heights | 1 |
| Seth Low Playground ⚠️ | Brooklyn › Bensonhurst | 1 |
| Gorman Memorial Park ⚠️ | Manhattan › Washington Heights (North) | 1 |
| Pratt Playground ⚠️ | Brooklyn › Clinton Hill | 1 |
| Parc de Manhattan (2) ⚠️ | Manhattan › Upper East Side-Lenox Hill-Roosevelt Island | 1 |
| Corlears Hook Park ⚠️ | Manhattan › Lower East Side | 1 |
| Wallenberg Playground ⚠️ | Manhattan › Highbridge Park | 1 |
| Jacob H. Schiff Playground ⚠️ | Manhattan › Manhattanville-West Harlem | 1 |
| Saint Nicholas Park ⚠️ | Manhattan › Manhattanville-West Harlem | 1 |
| Parc de Manhattan (5) ⚠️ | Manhattan › Upper East Side-Lenox Hill-Roosevelt Island | 1 |
| James Madison Plaza ⚠️ | Manhattan › Chinatown-Two Bridges | 1 |
| Underwood Park ⚠️ | Brooklyn › Clinton Hill | 1 |
| Herbert Von King Park ⚠️ | Brooklyn › Bedford-Stuyvesant (West) | 1 |
| Leavitts Park ⚠️ | Queens › Flushing-Willets Point | 1 |
| Powell's Cove Park ⚠️ | Queens › College Point | 1 |
| Whitestone Playground ⚠️ | Queens › Whitestone-Beechhurst | 1 |
| Grover Cleveland Playground ⚠️ | Queens › Ridgewood | 1 |
| Pier 84 ⚠️ | Manhattan › Hell's Kitchen | 1 |
| Brigadier General Charles Young Triangle ⚠️ | Manhattan › Harlem (North) | 1 |
| Brigadier General Charles Young Playground ⚠️ | Manhattan › Harlem (North) | 1 |
| Abraham Lincoln Playground ⚠️ | Manhattan › East Harlem (North) | 1 |
| Robert F. Wagner Jr. Park ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| The Esplanade ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| Travers Park ⚠️ | Queens › Jackson Heights | 1 |
| Ravenswood Playground ⚠️ | Queens › Queensbridge-Ravenswood-Dutch Kills | 1 |
| Hamilton Fish Park ⚠️ | Manhattan › Lower East Side | 1 |
| Maria Hernandez Park ⚠️ | Brooklyn › Bushwick (West) | 1 |
| Thursby Basin Park ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 1 |
| Crescent Beach Park (2) ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Bayview Terrace Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Brant Point Wildlife Sanctuary ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 1 |
| Hoyt Playground ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 1 |
| Brooklyn Commons ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Oracle Playground ⚠️ | Brooklyn › Fort Greene | 1 |
| Parc de Brooklyn ⚠️ | Brooklyn › Sheepshead Bay-Manhattan Beach-Gerritsen Beach | 1 |
| John Paul Jones Park ⚠️ | Brooklyn › Bay Ridge | 1 |
| Quaker Parrot Park at the Dust Bowl ⚠️ | Brooklyn › Dyker Heights | 1 |
| Jacob Joffe Fields ⚠️ | Brooklyn › Flatlands | 1 |
| Glenwood Playground ⚠️ | Brooklyn › Flatlands | 1 |
| Cuyler Gore Park ⚠️ | Brooklyn › Fort Greene | 1 |
| Betty Carter Park ⚠️ | Brooklyn › Fort Greene | 1 |
| McLaughlin Park ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| The Queen Elizabeth II September 11th Garden ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| J. Hood Wright Park ⚠️ | Manhattan › Washington Heights (South) | 1 |
| Ralph Demarco Park ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 1 |
| Fort Hamilton Athletic Field ⚠️ | Brooklyn › Bay Ridge | 1 |
| 132nd Street Block Association Park ⚠️ | Manhattan › Harlem (North) | 1 |
| Wagner Houses Pool ⚠️ | Manhattan › East Harlem (North) | 1 |
| Martin Luther King Playground ⚠️ | Manhattan › Harlem (South) | 1 |
| Playground 103 ⚠️ | Manhattan › East Harlem (South) | 1 |
| Saint Michael's Playground ⚠️ | Queens › Astoria (East)-Woodside (North) | 1 |
| Corona Plaza ⚠️ | Queens › Corona | 1 |
| Southpoint Park ⚠️ | Manhattan › Upper East Side-Lenox Hill-Roosevelt Island | 1 |
| Parc de Queens (4) ⚠️ | Queens › Queensbridge-Ravenswood-Dutch Kills | 1 |
| Spuyten Duyvil Shorefront Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Spuyten Duyvil Playground ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Gravesend Park ⚠️ | Brooklyn › Mapleton-Midwood (West) | 1 |
| Cypress Hills Playground ⚠️ | Brooklyn › East New York-City Line | 1 |
| Sutter Avenue Ballfield ⚠️ | Brooklyn › East New York (North) | 1 |
| Marconi Park ⚠️ | Queens › South Jamaica | 1 |
| Major Mark Park ⚠️ | Queens › Jamaica | 1 |
| Harvard Playground ⚠️ | Queens › Jamaica | 1 |
| Redstorm Field ⚠️ | Queens › Pomonok-Electchester-Hillcrest | 1 |
| Crispus Attucks Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (West) | 1 |
| Nostrand Playground ⚠️ | Brooklyn › East Flatbush-Farragut | 1 |
| Olivia Park ⚠️ | Queens › Forest Hills | 1 |
| Jesse Owens Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (East) | 1 |
| Hinton Park ⚠️ | Queens › North Corona | 1 |
| Joseph Austin Playground ⚠️ | Queens › Jamaica Hills-Briarwood | 1 |
| Arverne Playground ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 1 |
| Julius Richman "Echo" Park ⚠️ | Bronx › Mount Hope | 1 |
| Van Nest Memorial Square ⚠️ | Bronx › Pelham Parkway-Van Nest | 1 |
| Aqueduct Walk (West 181st to West 183rd) ⚠️ | Bronx › University Heights (South)-Morris Heights | 1 |
| Barrier Park ⚠️ | Queens › Forest Hills | 1 |
| Poe Park ⚠️ | Bronx › University Heights (North)-Fordham | 1 |
| Bicentennial Veterans Memorial Park ⚠️ | Bronx › Throgs Neck-Schuylerville | 1 |
| Irving Square Park ⚠️ | Brooklyn › Bushwick (East) | 1 |
| Gilbert Ramirez Playground ⚠️ | Brooklyn › East Williamsburg | 1 |
| Pulaski Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (East) | 1 |
| Blackwell Park ⚠️ | Manhattan › Upper East Side-Lenox Hill-Roosevelt Island | 1 |
| Parc de Queens (8) ⚠️ | Queens › Far Rockaway-Bayswater | 1 |
| Seagirt Avenue Wetlands ⚠️ | Queens › Far Rockaway-Bayswater | 1 |
| Beach 108th Street Esplanade ⚠️ | Queens › Breezy Point-Belle Harbor-Rockaway Park-Broad Channel | 1 |
| Tanahey Playground ⚠️ | Manhattan › Chinatown-Two Bridges | 1 |
| Tribute Park ⚠️ | Queens › Breezy Point-Belle Harbor-Rockaway Park-Broad Channel | 1 |
| Parc de Manhattan (17) ⚠️ | Manhattan › Upper West Side-Lincoln Square | 1 |
| Haggerty Park ⚠️ | Queens › Hollis | 1 |
| Daniel M O'Connell Playground ⚠️ | Queens › St. Albans | 1 |
| Ruppert Park ⚠️ | Manhattan › Upper East Side-Yorkville | 1 |
| Marcy Green South ⚠️ | Brooklyn › Williamsburg | 1 |
| Rodney Park South ⚠️ | Brooklyn › South Williamsburg | 1 |
| Sarah J.S. Tompkins Garnet Playground ⚠️ | Brooklyn › South Williamsburg | 1 |
| Helen Marshall Playground ⚠️ | Queens › East Elmhurst | 1 |
| Sunnyside Gardens Park ⚠️ | Queens › Sunnyside | 1 |
| Hunter’s Point South Waterfront Park ⚠️ | Queens › Long Island City-Hunters Point | 1 |
| Park of the Americas ⚠️ | Queens › Corona | 1 |
| Frank Principe Park ⚠️ | Queens › Maspeth | 1 |
| Hull Triangle ⚠️ | Queens › Maspeth | 1 |
| Crowley Playground ⚠️ | Queens › Elmhurst | 1 |
| Rachel Carson Playground ⚠️ | Queens › Queensboro Hill | 1 |
| Judge Moses Weinstein Playground ⚠️ | Queens › Kew Gardens Hills | 1 |
| Saint Michael's Park ⚠️ | Queens › St. Michael's Cemetery | 1 |
| Randall Playground ⚠️ | Bronx › Castle Hill-Unionport | 1 |
| Parc de Manhattan (29) ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| Ditmars Park ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 1 |
| Utopia Playground ⚠️ | Queens › Fresh Meadows-Utopia | 1 |
| City Hall Park ⚠️ | Manhattan › Tribeca-Civic Center | 1 |
| Vinmont Veteran Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Ewen Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Fort Independence Park ⚠️ | Bronx › Bedford Park | 1 |
| Haffen Park ⚠️ | Bronx › Eastchester-Edenwald-Baychester | 1 |
| Norton Basin Natural Resource Area ⚠️ | Queens › Far Rockaway-Bayswater | 1 |
| Arden Heights Woods ⚠️ | Staten Island › Arden Heights-Rossville | 1 |
| Harding Park ⚠️ | Bronx › Soundview-Clason Point | 1 |
| Parc de Bronx (6) ⚠️ | Bronx › Kingsbridge Heights-Van Cortlandt Village | 1 |
| Rochdale Park ⚠️ | Queens › Springfield Gardens (North)-Rochdale Village | 1 |
| Playground One-Forty ⚠️ | Queens › Baisley Park | 1 |
| Doctor Charles R Drew Memorial Park ⚠️ | Queens › Baisley Park | 1 |
| Frederick B. Judge Playground ⚠️ | Queens › South Ozone Park | 1 |
| Montbellier Park ⚠️ | Queens › Laurelton | 1 |
| Tribeca Tower Courtyard ⚠️ | Manhattan › Tribeca-Civic Center | 1 |
| Dry Dock Playground ⚠️ | Manhattan › East Village | 1 |
| Brust Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Detective Keith L Williams Park ⚠️ | Queens › South Jamaica | 1 |
| Parc de Queens (59) ⚠️ | Queens › Sunnyside | 1 |
| John J. Carty Park ⚠️ | Brooklyn › Bay Ridge | 1 |
| Fountain of Youth Playground ⚠️ | Bronx › Melrose | 1 |
| Oak Grove ⚠️ | Queens › Fresh Meadows-Utopia | 1 |
| Forest Close Park ⚠️ | Queens › Forest Hills | 1 |
| Laurelton Parkway West Playground ⚠️ | Queens › Cambria Heights | 1 |
| Bay Terrace Playground ⚠️ | Queens › Bay Terrace-Clearview | 1 |
| Lieutenant Joseph Petrosino Park ⚠️ | Brooklyn › Bensonhurst | 1 |
| Parc de Manhattan (35) ⚠️ | Manhattan › Washington Heights (South) | 1 |
| DiGilio Playground ⚠️ | Brooklyn › Borough Park | 1 |
| Willow Lake Playground ⚠️ | Queens › Forest Hills | 1 |
| "Uncle" Vito E. Maranzano Glendale Playground ⚠️ | Queens › Glendale | 1 |
| Evergreen Park ⚠️ | Queens › Ridgewood | 1 |
| Russell Sage Playground ⚠️ | Queens › Forest Hills | 1 |
| West Playground ⚠️ | Brooklyn › Gravesend (South) | 1 |
| Robert E Venable Park ⚠️ | Brooklyn › East New York-City Line | 1 |
| Julio Carballo Field ⚠️ | Bronx › Hunts Point | 1 |
| Bridge Park ⚠️ | Bronx › University Heights (South)-Morris Heights | 1 |
| Linnaeus Park ⚠️ | Queens › Bayside | 1 |
| McDonald Playground ⚠️ | Brooklyn › Gravesend (East)-Homecrest | 1 |
| Tall Oak Playground ⚠️ | Queens › Oakland Gardens-Hollis Hills | 1 |
| Lafayette Gardens Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (West) | 1 |
| Sternberg Park ⚠️ | Brooklyn › East Williamsburg | 1 |
| Ehrenreich-Austin Playground ⚠️ | Queens › Forest Hills | 1 |
| Marcy Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (West) | 1 |
| Pomonok Playground ⚠️ | Queens › Pomonok-Electchester-Hillcrest | 1 |
| Rosemary's Playground ⚠️ | Queens › Ridgewood | 1 |
| Bath Beach Park ⚠️ | Brooklyn › Bath Beach | 1 |
| Homecrest Playground ⚠️ | Brooklyn › Sheepshead Bay-Manhattan Beach-Gerritsen Beach | 1 |
| Nehemiah Park ⚠️ | Brooklyn › Brownsville | 1 |
| Linden Park ⚠️ | Brooklyn › East New York-New Lots | 1 |
| Houston Playground ⚠️ | Brooklyn › Brownsville | 1 |
| London Planetree Playground ⚠️ | Queens › Ozone Park (North) | 1 |
| Beach 17th Street Park ⚠️ | Queens › Far Rockaway-Bayswater | 1 |
| Rockaway Boardwalk ⚠️ | Queens › Far Rockaway-Bayswater | 1 |
| Benjamin Cardozo Playground ⚠️ | Queens › Rockaway Beach-Arverne-Edgemere | 1 |
| Cedar Grove Playground ⚠️ | Queens › Kew Gardens Hills | 1 |
| Nassau Mall South ⚠️ | Queens › Douglaston-Little Neck | 1 |
| Parc de Queens (66) ⚠️ | Queens › Bayside | 1 |
| Turtle Reintroduction Site ⚠️ | Brooklyn › Barren Island-Floyd Bennett Field | 1 |
| Lion's Pride Park ⚠️ | Brooklyn › East New York-New Lots | 1 |
| Thomas Boyland Park ⚠️ | Brooklyn › Bushwick (East) | 1 |
| Livonia Park ⚠️ | Brooklyn › Brownsville | 1 |
| Harry Maze Playground ⚠️ | Brooklyn › East Flatbush-Rugby | 1 |
| Domino Park ⚠️ | Brooklyn › Williamsburg | 1 |
| Delphin H. Greene Playground ⚠️ | Queens › Cambria Heights | 1 |
| Cooper Park ⚠️ | Brooklyn › East Williamsburg | 1 |
| Banner Avenue Triangle ⚠️ | Brooklyn › Brighton Beach | 1 |
| Brandt Park ⚠️ | Bronx › University Heights (South)-Morris Heights | 1 |
| Parc de Brooklyn (21) ⚠️ | Brooklyn › Park Slope | 1 |
| Police Officer Hilario Serrano Playground ⚠️ | Bronx › Castle Hill-Unionport | 1 |
| Parc de Queens (77) ⚠️ | Queens › Jamaica Bay (East) | 1 |
| Friends Field ⚠️ | Brooklyn › Mapleton-Midwood (West) | 1 |
| Scarangella Park ⚠️ | Brooklyn › Gravesend (West) | 1 |
| Ida Court Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Sweet Brook Bluebelt ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Playground One Twenty Five CXXV ⚠️ | Manhattan › Morningside Heights | 1 |
| Parc de Staten Island (3) ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Martinez Playground ⚠️ | Brooklyn › East Williamsburg | 1 |
| Lefferts Playground ⚠️ | Queens › South Ozone Park | 1 |
| Andrew Freedman House Gardens ⚠️ | Bronx › Concourse-Concourse Village | 1 |
| Parc de Manhattan (47) ⚠️ | Manhattan › Murray Hill-Kips Bay | 1 |
| Parc de Brooklyn (25) ⚠️ | Brooklyn › Clinton Hill | 1 |
| Italian American Organizations of Queens Soccer ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 1 |
| Parc de Queens (88) ⚠️ | Queens › Flushing Meadows-Corona Park | 1 |
| Gansevoort Peninsula ⚠️ | Manhattan › West Village | 1 |
| Gemini Fields ⚠️ | Queens › Howard Beach-Lindenwood | 1 |
| Reiff Playground ⚠️ | Queens › Maspeth | 1 |
| Commander Eugene S Sarsfield Playground ⚠️ | Brooklyn › Flatlands | 1 |
| Morgan Playground ⚠️ | Bronx › Claremont Village-Claremont (East) | 1 |
| Arcilla Playground ⚠️ | Bronx › Concourse-Concourse Village | 1 |
| Parc de Manhattan (49) ⚠️ | Manhattan › Upper East Side-Lenox Hill-Roosevelt Island | 1 |
| Pulaski Park ⚠️ | Bronx › Mott Haven-Port Morris | 1 |
| Governor Smith Playground ⚠️ | Bronx › Melrose | 1 |
| Parc de Staten Island (5) ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 1 |
| Mazzei Playground ⚠️ | Bronx › Allerton | 1 |
| Gouverneur Morris Playground ⚠️ | Bronx › Claremont Village-Claremont (East) | 1 |
| Parc de Queens (96) ⚠️ | Queens › Whitestone-Beechhurst | 1 |
| Parc de Bronx (22) ⚠️ | Bronx › West Farms | 1 |
| Printers Park ⚠️ | Bronx › Longwood | 1 |
| Fox Park ⚠️ | Bronx › Longwood | 1 |
| Al Quiñones Playground ⚠️ | Bronx › Longwood | 1 |
| Carlos J Lozada Playground ⚠️ | Bronx › Mott Haven-Port Morris | 1 |
| Hamilton-Metz Field ⚠️ | Brooklyn › Prospect Lefferts Gardens-Wingate | 1 |
| Hallets Cove Playground (2) ⚠️ | Queens › Old Astoria-Hallets Point | 1 |
| Mellett Playground ⚠️ | Brooklyn › Gravesend (East)-Homecrest | 1 |
| Breininger Park ⚠️ | Queens › Bellerose | 1 |
| Will Cintron Soccer Fields ⚠️ | Bronx › Throgs Neck-Schuylerville | 1 |
| Hempstead Bench Spread ⚠️ | Queens › Queens Village | 1 |
| Gun Hill Playground ⚠️ | Bronx › Williamsbridge-Olinville | 1 |
| PFC Norton Playground ⚠️ | Brooklyn › Madison | 1 |
| Rappaport Playground ⚠️ | Brooklyn › Sunset Park (East)-Borough Park (West) | 1 |
| Sperandeo Brothers Playground ⚠️ | Brooklyn › Cypress Hills | 1 |
| Golconda Playground ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Douglaston Club ⚠️ | Queens › Douglaston-Little Neck | 1 |
| Ethan Allen Playground ⚠️ | Brooklyn › East New York-New Lots | 1 |
| Heckscher Playground ⚠️ | Brooklyn › Bushwick (East) | 1 |
| Orloff Plaza Train Park ⚠️ | Bronx › Kingsbridge Heights-Van Cortlandt Village | 1 |
| Prospect Playground ⚠️ | Bronx › Tremont | 1 |
| Clark Playground ⚠️ | Bronx › Mott Haven-Port Morris | 1 |
| Nansen Park ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 1 |
| Stephen A Rudd Playground ⚠️ | Brooklyn › Bushwick (East) | 1 |
| Seton Park ⚠️ | Bronx › Riverdale-Spuyten Duyvil | 1 |
| Imagination Playground ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| Ampere Playground ⚠️ | Queens › Ozone Park (North) | 1 |
| Rocket Park ⚠️ | Queens › Ozone Park | 1 |
| Neptune Playground ⚠️ | Brooklyn › Coney Island-Sea Gate | 1 |
| Parc de Manhattan (67) ⚠️ | Manhattan › Upper East Side-Yorkville | 1 |
| Pier 42 ⚠️ | Manhattan › Lower East Side | 1 |
| Castle Hill Little League Field ⚠️ | Bronx › Westchester Square | 1 |
| Havemeyer Playground ⚠️ | Bronx › Castle Hill-Unionport | 1 |
| Public Square and Gardens ⚠️ | Manhattan › Chelsea-Hudson Yards | 1 |
| Malt Drive ⚠️ | Queens › Long Island City-Hunters Point | 1 |
| Parc de Queens (116) ⚠️ | Queens › Fresh Meadows-Utopia | 1 |
| Wilson Playground ⚠️ | Brooklyn › Canarsie | 1 |
| John Street ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Main Street ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Harry Chapin Playground ⚠️ | Brooklyn › Brooklyn Heights | 1 |
| Pier 1 ⚠️ | Manhattan › Financial District-Battery Park City | 1 |
| Woodruff Playground ⚠️ | Brooklyn › East New York-City Line | 1 |
| Bankside (2) ⚠️ | Bronx › Mott Haven-Port Morris | 1 |
| Neck Creek Bluebelt ⚠️ | Staten Island › New Springville-Willowbrook-Bulls Head-Travis | 1 |
| Sheltering Arms Playground ⚠️ | Manhattan › Manhattanville-West Harlem | 1 |
| Beaver Noll Park ⚠️ | Brooklyn › Bushwick (West) | 1 |
| Willis Playground ⚠️ | Bronx › Mott Haven-Port Morris | 1 |
| Castle Hill Playground ⚠️ | Bronx › Parkchester | 1 |
| Springfield Park North ⚠️ | Queens › Springfield Gardens (South)-Brookville | 1 |
| Aqueduct Walk (Morten to West Burnside) ⚠️ | Bronx › University Heights (South)-Morris Heights | 1 |
| Aqueduct Walk (West 183rd to West Fordham) ⚠️ | Bronx › University Heights (North)-Fordham | 1 |
| Conrad Grauer Field ⚠️ | Bronx › Kingsbridge Heights-Van Cortlandt Village | 1 |
| Concert Grove ⚠️ | Brooklyn › Prospect Park | 1 |
| Public Plaza (2) ⚠️ | Brooklyn › Williamsburg | 1 |
| Locust Manor Playground ⚠️ | Queens › St. Albans | 1 |
| Playground 80 ⚠️ | Queens › Glen Oaks-Floral Park-New Hyde Park | 1 |
| Tiffany Playground ⚠️ | Bronx › Longwood | 1 |
| El-Shabazz Playground ⚠️ | Brooklyn › Bedford-Stuyvesant (East) | 1 |
| Creedmoor Soccer Fields ⚠️ | Queens › Bellerose | 1 |
| Parc de Queens (159) ⚠️ | Queens › Astoria (North)-Ditmars-Steinway | 1 |
| Landing Lights Park ⚠️ | Queens › Jackson Heights | 1 |
| Union Square Park ⚠️ | Manhattan › Midtown South-Flatiron-Union Square | 1 |
| Stuyvesant Square ⚠️ | Manhattan › Gramercy | 1 |
| Theodore Roosevelt Park ⚠️ | Manhattan › Upper West Side (Central) | 1 |
| United Nations Garden ⚠️ | Manhattan › United Nations | 1 |
| Huguenot Ponds Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Kingdom Pond Park ⚠️ | Staten Island › Annadale-Huguenot-Prince's Bay-Woodrow | 1 |
| Under The K Bridge Park ⚠️ | Brooklyn › East Williamsburg | 1 |
| Crescent Beach Park (3) ⚠️ | Staten Island › Great Kills-Eltingville | 1 |
| Sherman Creek ⚠️ | Manhattan › Inwood | 1 |
| Concrete Plant Park ⚠️ | Bronx › Crotona Park East | 1 |
| Archie Spigner Park ⚠️ | Queens › St. Albans | 1 |
| Century Playground ⚠️ | Brooklyn › Coney Island-Sea Gate | 1 |
| East River Waterfront Esplanade ⚠️ | Manhattan › Chinatown-Two Bridges | 1 |
| Trinity Park ⚠️ | Brooklyn › Downtown Brooklyn-DUMBO-Boerum Hill | 1 |
| Long Island College Hospital Park ⚠️ | Brooklyn › Carroll Gardens-Cobble Hill-Gowanus-Red Hook | 1 |
| Overlook Park ⚠️ | Queens › East Elmhurst | 1 |
| Kelly Park Playground ⚠️ | Brooklyn › Gravesend (East)-Homecrest | 1 |
| Mill Rock Park ⚠️ | Manhattan › Upper East Side-Yorkville | 1 |
| Chelsea Waterside Park (2) ⚠️ | Manhattan › Chelsea-Hudson Yards | 1 |

1 437 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1927 parc(s) hors de la fenêtre 10–125 cellules (1920 trop petit(s), 7 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 821 |
| prison | 82 |
| military | 38 |
| **Total déclaré** | **941** |
| dont dans une zone de ce territoire | 936 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Queens | 816 |
| John F. Kennedy International Airport | 697 |
| LaGuardia Airport | 119 |
| Rikers Island | 73 |
| Bronx | 73 |
| Brooklyn | 29 |
| Fort Hamilton | 21 |
| Staten Island | 18 |
| Tottenville-Charleston | 9 |
| Fort Wadsworth | 9 |
| Barren Island-Floyd Bennett Field | 7 |
| Dyker Beach Park | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
