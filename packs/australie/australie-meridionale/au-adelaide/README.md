# Adélaïde

Pack `au-adelaide` · version 1.1.0 · grille 200 m · Australie › Australie-Méridionale

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 87 207 |
| dont restreintes (aéroport, militaire, prison) | 968 |
| dont sans chemin (aucune voie à moins de 60 m) | 18 310 |
| dont en forêt, sans chemin non plus | 1 383 |
| dont traversées par un cours d'eau, sans chemin non plus | 3 648 |
| Cellules retirées par le masque d'eau | 1 664 |
| Villes | 19 |
| Arrondissements et quartiers | 467 |
| Îles | 0 |
| Parcs | 2 994 |
| Repères pratiques | 10 073 |
| Lignes de transport en commun | 201 |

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

## Villes (19)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Adelaide Hills | 29 604 | 324 | 29 280 | 53 | **29 227** | 8 272 (28 %) | 381 |
| Onkaparinga | 19 497 | 221 | 19 276 | 22 | **19 254** | 5 805 (30 %) | 616 |
| Playford | 11 958 | 1 | 11 957 | 73 | **11 884** | 2 993 (25 %) | 240 |
| Salisbury | 6 201 | 784 | 5 417 | 608 | **4 809** | 547 (11 %) | 255 |
| Tea Tree Gully | 3 545 | 56 | 3 489 | 0 | **3 489** | 277 (8 %) | 272 |
| Port Adelaide Enfield | 3 528 | 124 | 3 404 | 10 | **3 394** | 93 (3 %) | 169 |
| Mitcham | 2 827 | 5 | 2 822 | 0 | **2 822** | 88 (3 %) | 130 |
| Marion | 2 092 | 12 | 2 080 | 7 | **2 073** | 42 (2 %) | 167 |
| Charles Sturt | 2 117 | 74 | 2 043 | 0 | **2 043** | 11 (1 %) | 234 |
| Gawler | 1 506 | 3 | 1 503 | 0 | **1 503** | 164 (11 %) | 27 |
| West Torrens | 1 397 | 12 | 1 385 | 190 | **1 195** | 17 (1 %) | 79 |
| Burnside | 1 033 | 0 | 1 033 | 0 | **1 033** | 1 (0 %) | 64 |
| Campbelltown | 902 | 3 | 899 | 0 | **899** |  | 68 |
| City of Adelaide | 571 | 10 | 561 | 0 | **561** |  | 92 |
| Norwood Payneham & St Peters | 558 | 1 | 557 | 0 | **557** |  | 63 |
| Unley | 537 | 0 | 537 | 5 | **532** |  | 34 |
| Holdfast Bay | 569 | 33 | 536 | 0 | **536** |  | 63 |
| Prospect | 293 | 0 | 293 | 0 | **293** |  | 18 |
| Walkerville | 134 | 1 | 133 | 0 | **133** |  | 12 |

## Arrondissements et quartiers (467)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Kersbrook | adelaide-hills-sa | 2 885 | 78 | 2 807 | 0 | **2 807** | 411 (15 %) | 15 |
| McLaren Vale | onkaparinga-sa | 2 191 | 6 | 2 185 | 0 | **2 185** | 738 (34 %) | 35 |
| Woodside | adelaide-hills-sa | 2 141 | 6 | 2 135 | 53 | **2 082** | 947 (45 %) | 6 |
| Birdwood | adelaide-hills-sa | 1 676 | 8 | 1 668 | 0 | **1 668** | 878 (53 %) | 5 |
| Kangarilla | onkaparinga-sa | 1 649 | 17 | 1 632 | 0 | **1 632** | 756 (46 %) | 8 |
| Mount Torrens | adelaide-hills-sa | 1 555 | 6 | 1 549 | 0 | **1 549** | 814 (53 %) | 4 |
| Cudlee Creek | adelaide-hills-sa | 1 503 | 20 | 1 483 | 0 | **1 483** | 478 (32 %) | 11 |
| Forreston | adelaide-hills-sa | 1 323 | 4 | 1 319 | 0 | **1 319** | 462 (35 %) | 1 |
| Clarendon | onkaparinga-sa | 1 223 | 4 | 1 219 | 0 | **1 219** | 547 (45 %) |  |
| Balhannah | adelaide-hills-sa | 1 160 | 10 | 1 150 | 0 | **1 150** | 421 (37 %) | 8 |
| Montacute | adelaide-hills-sa | 1 103 | 0 | 1 103 | 0 | **1 103** | 45 (4 %) | 12 |
| Virginia | playford-sa | 1 094 | 0 | 1 094 | 0 | **1 094** | 292 (27 %) | 9 |
| Yattalunga | playford-sa | 1 062 | 2 | 1 060 | 0 | **1 060** | 167 (16 %) | 1 |
| McLaren Flat | onkaparinga-sa | 1 050 | 4 | 1 046 | 0 | **1 046** | 514 (49 %) | 18 |
| Lobethal | adelaide-hills-sa | 1 043 | 8 | 1 035 | 0 | **1 035** | 306 (30 %) | 19 |
| Oakbank | adelaide-hills-sa | 1 004 | 5 | 999 | 0 | **999** | 542 (54 %) |  |
| Onkaparinga Hills | onkaparinga-sa | 983 | 0 | 983 | 0 | **983** | 343 (35 %) | 12 |
| Waterloo Corner | playford-sa | 963 | 1 | 962 | 0 | **962** | 297 (31 %) |  |
| Gumeracha | adelaide-hills-sa | 958 | 4 | 954 | 0 | **954** | 372 (39 %) | 24 |
| Charleston | adelaide-hills-sa | 921 | 0 | 921 | 0 | **921** | 447 (49 %) |  |
| Sellicks Hill | onkaparinga-sa | 925 | 11 | 914 | 0 | **914** | 237 (26 %) | 15 |
| Gould Creek | playford-sa | 891 | 20 | 871 | 0 | **871** | 241 (28 %) |  |
| One Tree Hill | playford-sa | 854 | 1 | 853 | 0 | **853** | 265 (31 %) | 6 |
| Uleybury | playford-sa | 818 | 0 | 818 | 0 | **818** | 301 (37 %) |  |
| Lenswood | adelaide-hills-sa | 814 | 8 | 806 | 0 | **806** | 305 (38 %) | 19 |
| Willunga | onkaparinga-sa | 801 | 3 | 798 | 0 | **798** | 305 (38 %) | 10 |
| Dry Creek | salisbury-sa | 990 | 227 | 763 | 0 | **763** | 218 (29 %) | 2 |
| Humbug Scrub | playford-sa | 760 | 2 | 758 | 0 | **758** | 72 (9 %) | 1 |
| Blewitt Springs | onkaparinga-sa | 721 | 2 | 719 | 0 | **719** | 264 (37 %) | 18 |
| Edinburgh | salisbury-sa | 696 | 6 | 690 | 444 | **246** | 15 (6 %) | 5 |
| Kenton Valley | adelaide-hills-sa | 675 | 6 | 669 | 0 | **669** | 212 (32 %) | 72 |
| Buckland Park | playford-sa | 1 964 | 1 301 | 663 | 0 | **663** | 398 (60 %) |  |
| Dorset Vale | adelaide-hills-sa | 743 | 90 | 653 | 0 | **653** | 126 (19 %) | 1 |
| Cherry Gardens | onkaparinga-sa | 637 | 2 | 635 | 0 | **635** | 289 (46 %) |  |
| Sampson Flat | playford-sa | 622 | 1 | 621 | 0 | **621** | 91 (15 %) | 1 |
| Paracombe | adelaide-hills-sa | 628 | 16 | 612 | 0 | **612** | 243 (40 %) | 6 |
| Riverlea Park | playford-sa | 605 | 0 | 605 | 0 | **605** | 328 (54 %) | 4 |
| Golden Grove | tea-tree-gully-sa | 618 | 18 | 600 | 0 | **600** | 56 (9 %) | 44 |
| Penfield Gardens | playford-sa | 557 | 0 | 557 | 0 | **557** | 232 (42 %) |  |
| Inglewood | adelaide-hills-sa | 559 | 3 | 556 | 0 | **556** | 206 (37 %) |  |
| Belair | mitcham-sa | 555 | 2 | 553 | 0 | **553** |  | 7 |
| Willunga South | onkaparinga-sa | 534 | 1 | 533 | 0 | **533** | 257 (48 %) | 2 |
| Angle Vale | playford-sa | 521 | 0 | 521 | 0 | **521** | 77 (15 %) | 13 |
| Aldinga Beach | onkaparinga-sa | 546 | 34 | 512 | 0 | **512** | 65 (13 %) | 20 |
| Kuitpo | onkaparinga-sa | 507 | 6 | 501 | 0 | **501** | 134 (27 %) | 27 |
| Aldinga | onkaparinga-sa | 503 | 6 | 497 | 12 | **485** | 181 (37 %) |  |
| Whites Valley | onkaparinga-sa | 490 | 1 | 489 | 0 | **489** | 176 (36 %) |  |
| Mylor | adelaide-hills-sa | 487 | 5 | 482 | 0 | **482** | 81 (17 %) | 7 |
| Morphett Vale | onkaparinga-sa | 480 | 3 | 477 | 0 | **477** |  | 64 |
| The Range | onkaparinga-sa | 468 | 2 | 466 | 0 | **466** | 320 (69 %) |  |
| Basket Range | adelaide-hills-sa | 427 | 0 | 427 | 0 | **427** | 30 (7 %) | 16 |
| Happy Valley | onkaparinga-sa | 484 | 58 | 426 | 0 | **426** | 2 (0 %) | 67 |
| St Kilda | salisbury-sa | 906 | 498 | 408 | 40 | **368** | 148 (40 %) |  |
| Crafers West | adelaide-hills-sa | 398 | 1 | 397 | 0 | **397** | 16 (4 %) | 20 |
| Chandlers Hill | onkaparinga-sa | 391 | 1 | 390 | 0 | **390** | 119 (31 %) |  |
| Upper Hermitage | adelaide-hills-sa | 390 | 0 | 390 | 0 | **390** | 102 (26 %) | 2 |
| Carey Gully | adelaide-hills-sa | 384 | 1 | 383 | 0 | **383** | 42 (11 %) | 7 |
| Adelaide | city-of-adelaide-sa | 389 | 7 | 382 | 0 | **382** |  | 58 |
| Tatachilla | onkaparinga-sa | 378 | 0 | 378 | 0 | **378** | 152 (40 %) | 3 |
| Penfield | playford-sa | 378 | 0 | 378 | 41 | **337** | 116 (34 %) |  |
| Forest Range | adelaide-hills-sa | 382 | 5 | 377 | 0 | **377** | 76 (20 %) | 12 |
| Bibaringa | playford-sa | 376 | 0 | 376 | 0 | **376** | 52 (14 %) |  |
| Hallett Cove | marion-sa | 370 | 4 | 366 | 0 | **366** | 16 (4 %) | 26 |
| Cleland | adelaide-hills-sa | 363 | 1 | 362 | 0 | **362** |  | 2 |
| Lonsdale | onkaparinga-sa | 366 | 8 | 358 | 0 | **358** | 25 (7 %) | 1 |
| Chain Of Ponds | adelaide-hills-sa | 355 | 10 | 345 | 0 | **345** | 40 (12 %) | 2 |
| Coromandel East | onkaparinga-sa | 339 | 0 | 339 | 0 | **339** | 152 (45 %) |  |
| Bradbury | adelaide-hills-sa | 337 | 3 | 334 | 0 | **334** | 91 (27 %) |  |
| Bolivar | salisbury-sa | 378 | 56 | 322 | 0 | **322** | 128 (40 %) |  |
| Flagstaff Hill | onkaparinga-sa | 318 | 1 | 317 | 0 | **317** | 4 (1 %) | 33 |
| Mount George | adelaide-hills-sa | 306 | 2 | 304 | 0 | **304** | 38 (12 %) | 7 |
| Highbury | tea-tree-gully-sa | 301 | 2 | 299 | 0 | **299** | 30 (10 %) | 20 |
| Horsnell Gully | adelaide-hills-sa | 300 | 1 | 299 | 0 | **299** | 20 (7 %) | 6 |
| Aldgate | adelaide-hills-sa | 299 | 2 | 297 | 0 | **297** | 4 (1 %) | 3 |
| Millbrook | adelaide-hills-sa | 353 | 58 | 295 | 0 | **295** | 40 (14 %) |  |
| Upper Sturt | adelaide-hills-sa | 292 | 0 | 292 | 0 | **292** | 47 (16 %) |  |
| Norton Summit | adelaide-hills-sa | 287 | 2 | 285 | 0 | **285** | 29 (10 %) | 6 |
| Greenwith | tea-tree-gully-sa | 286 | 4 | 282 | 0 | **282** | 13 (5 %) | 25 |
| Paralowie | salisbury-sa | 279 | 0 | 279 | 0 | **279** |  | 23 |
| Lower Hermitage | adelaide-hills-sa | 274 | 1 | 273 | 0 | **273** | 103 (38 %) | 3 |
| Adelaide Airport | west-torrens-sa | 269 | 0 | 269 | 190 | **79** |  | 2 |
| Ironbank | adelaide-hills-sa | 268 | 0 | 268 | 0 | **268** | 92 (34 %) |  |
| O'Halloran Hill | marion-sa | 265 | 2 | 263 | 0 | **263** | 12 (5 %) | 5 |
| Parafield Gardens | salisbury-sa | 263 | 0 | 263 | 0 | **263** |  | 31 |
| Blakeview | playford-sa | 259 | 0 | 259 | 0 | **259** | 53 (20 %) | 24 |
| Wingfield | port-adelaide-enfield-sa | 259 | 2 | 257 | 0 | **257** | 4 (2 %) |  |
| Woodcroft | onkaparinga-sa | 257 | 1 | 256 | 0 | **256** | 6 (2 %) | 24 |
| Stirling | adelaide-hills-sa | 255 | 0 | 255 | 0 | **255** | 4 (2 %) | 9 |
| Brown Hill Creek | mitcham-sa | 254 | 0 | 254 | 0 | **254** | 11 (4 %) | 4 |
| Hillier | gawler-sa | 253 | 0 | 253 | 0 | **253** | 65 (26 %) | 1 |
| Salisbury East | salisbury-sa | 253 | 0 | 253 | 0 | **253** |  | 14 |
| Cherryville | adelaide-hills-sa | 253 | 0 | 253 | 0 | **253** | 2 (1 %) | 5 |
| Ashton | adelaide-hills-sa | 248 | 0 | 248 | 0 | **248** | 25 (10 %) | 10 |
| Maslin Beach | onkaparinga-sa | 249 | 6 | 243 | 0 | **243** | 71 (29 %) | 2 |
| Kudla | gawler-sa | 236 | 0 | 236 | 0 | **236** | 39 (17 %) |  |
| Cromer | adelaide-hills-sa | 235 | 0 | 235 | 0 | **235** | 57 (24 %) | 1 |
| Bridgewater | adelaide-hills-sa | 235 | 0 | 235 | 0 | **235** | 20 (9 %) | 3 |
| Sellicks Beach | onkaparinga-sa | 238 | 7 | 231 | 0 | **231** | 23 (10 %) | 8 |
| Athelstone | campbelltown-sa | 230 | 0 | 230 | 0 | **230** |  | 14 |
| Aberfoyle Park | onkaparinga-sa | 225 | 0 | 225 | 0 | **225** | 1 (0 %) | 35 |
| Mawson Lakes | salisbury-sa | 231 | 7 | 224 | 5 | **219** |  | 47 |
| Crafers | adelaide-hills-sa | 222 | 0 | 222 | 0 | **222** | 1 (0 %) | 9 |
| Scott Creek | adelaide-hills-sa | 212 | 1 | 211 | 0 | **211** | 35 (17 %) |  |
| Gawler East | gawler-sa | 208 | 0 | 208 | 0 | **208** | 8 (4 %) | 2 |
| Burton | salisbury-sa | 211 | 4 | 207 | 0 | **207** | 15 (7 %) | 6 |
| Pooraka | salisbury-sa | 201 | 0 | 201 | 0 | **201** |  | 14 |
| Heathfield | adelaide-hills-sa | 202 | 2 | 200 | 0 | **200** | 21 (10 %) | 4 |
| North Adelaide | city-of-adelaide-sa | 192 | 3 | 189 | 0 | **189** |  | 34 |
| Prospect | prospect-sa | 189 | 0 | 189 | 0 | **189** |  | 16 |
| MacDonald Park | playford-sa | 188 | 0 | 188 | 0 | **188** | 43 (23 %) |  |
| Hawthorndene | mitcham-sa | 186 | 0 | 186 | 0 | **186** | 37 (20 %) | 4 |
| Munno Para | playford-sa | 186 | 1 | 185 | 0 | **185** | 24 (13 %) | 23 |
| Summertown | adelaide-hills-sa | 186 | 1 | 185 | 0 | **185** | 12 (6 %) | 14 |
| Port Adelaide | port-adelaide-enfield-sa | 224 | 41 | 183 | 0 | **183** | 7 (4 %) | 7 |
| Craigmore | playford-sa | 181 | 0 | 181 | 0 | **181** |  | 36 |
| Evanston Park | gawler-sa | 176 | 0 | 176 | 0 | **176** | 2 (1 %) | 7 |
| Woodforde | adelaide-hills-sa | 175 | 0 | 175 | 0 | **175** |  | 3 |
| Seaton | charles-sturt-sa | 173 | 0 | 173 | 0 | **173** | 2 (1 %) | 13 |
| Rostrevor | campbelltown-sa | 172 | 0 | 172 | 0 | **172** | 11 (6 %) | 12 |
| Munno Para Downs | playford-sa | 169 | 0 | 169 | 0 | **169** | 31 (18 %) |  |
| Ingle Farm | salisbury-sa | 168 | 0 | 168 | 0 | **168** |  | 17 |
| Salisbury | salisbury-sa | 168 | 1 | 167 | 0 | **167** |  | 17 |
| Evanston South | gawler-sa | 167 | 1 | 166 | 0 | **166** | 39 (23 %) | 4 |
| Parafield | salisbury-sa | 165 | 1 | 164 | 136 | **28** |  |  |
| West Beach | west-torrens-sa | 174 | 10 | 164 | 0 | **164** | 11 (7 %) | 13 |
| Hope Valley | tea-tree-gully-sa | 185 | 22 | 163 | 0 | **163** | 7 (4 %) | 15 |
| Blackwood | mitcham-sa | 160 | 0 | 160 | 0 | **160** |  | 7 |
| Coromandel Valley | onkaparinga-sa | 160 | 0 | 160 | 0 | **160** | 16 (10 %) | 10 |
| Tea Tree Gully | tea-tree-gully-sa | 160 | 1 | 159 | 0 | **159** | 11 (7 %) | 10 |
| Salisbury North | salisbury-sa | 156 | 0 | 156 | 0 | **156** |  | 17 |
| Wynn Vale | tea-tree-gully-sa | 158 | 2 | 156 | 0 | **156** |  | 33 |
| Castambul | adelaide-hills-sa | 164 | 8 | 156 | 0 | **156** | 18 (12 %) |  |
| Reynella | onkaparinga-sa | 155 | 0 | 155 | 0 | **155** | 2 (1 %) | 11 |
| Noarlunga Downs | onkaparinga-sa | 158 | 3 | 155 | 0 | **155** | 3 (2 %) | 9 |
| Houghton | adelaide-hills-sa | 154 | 0 | 154 | 0 | **154** | 13 (8 %) | 2 |
| Piccadilly | adelaide-hills-sa | 154 | 0 | 154 | 0 | **154** | 31 (20 %) | 6 |
| Eden Hills | mitcham-sa | 153 | 0 | 153 | 0 | **153** |  | 5 |
| Andrews Farm | playford-sa | 149 | 2 | 147 | 0 | **147** |  | 18 |
| Munno Para West | playford-sa | 142 | 0 | 142 | 0 | **142** | 10 (7 %) | 8 |
| Gulfview Heights | salisbury-sa | 139 | 0 | 139 | 0 | **139** | 11 (8 %) | 8 |
| Old Noarlunga | onkaparinga-sa | 138 | 2 | 136 | 0 | **136** | 2 (1 %) | 2 |
| Grange | charles-sturt-sa | 136 | 1 | 135 | 0 | **135** | 6 (4 %) | 20 |
| Osborne | port-adelaide-enfield-sa | 187 | 52 | 135 | 0 | **135** | 4 (3 %) | 3 |
| Greenhill | adelaide-hills-sa | 135 | 0 | 135 | 0 | **135** | 9 (7 %) |  |
| Magill | campbelltown-sa | 134 | 0 | 134 | 0 | **134** |  | 7 |
| Craigburn Farm | mitcham-sa | 136 | 2 | 134 | 0 | **134** |  | 11 |
| Regency Park | port-adelaide-enfield-sa | 135 | 1 | 134 | 0 | **134** |  |  |
| Gepps Cross | port-adelaide-enfield-sa | 135 | 1 | 134 | 0 | **134** | 4 (3 %) | 3 |
| Elizabeth South | playford-sa | 133 | 0 | 133 | 0 | **133** |  | 11 |
| Gillman | port-adelaide-enfield-sa | 135 | 3 | 132 | 0 | **132** | 3 (2 %) | 2 |
| West Lakes | charles-sturt-sa | 165 | 34 | 131 | 0 | **131** | 1 (1 %) | 29 |
| Sheidow Park | marion-sa | 131 | 0 | 131 | 0 | **131** |  | 16 |
| Port Noarlunga South | onkaparinga-sa | 139 | 8 | 131 | 0 | **131** | 1 (1 %) | 6 |
| Verdun | adelaide-hills-sa | 131 | 0 | 131 | 0 | **131** | 19 (15 %) | 9 |
| Uraidla | adelaide-hills-sa | 129 | 0 | 129 | 0 | **129** | 26 (20 %) | 3 |
| Paradise | campbelltown-sa | 130 | 2 | 128 | 0 | **128** |  | 6 |
| Campbelltown | campbelltown-sa | 128 | 1 | 127 | 0 | **127** |  | 18 |
| Mount Crawford | adelaide-hills-sa | 151 | 24 | 127 | 0 | **127** | 25 (20 %) |  |
| Salisbury Heights | salisbury-sa | 126 | 0 | 126 | 0 | **126** | 3 (2 %) | 6 |
| Modbury | tea-tree-gully-sa | 125 | 0 | 125 | 0 | **125** |  | 8 |
| Evanston Gardens | gawler-sa | 125 | 2 | 123 | 0 | **123** | 10 (8 %) | 5 |
| Modbury Heights | tea-tree-gully-sa | 123 | 0 | 123 | 0 | **123** |  | 20 |
| Christie Downs | onkaparinga-sa | 122 | 0 | 122 | 0 | **122** |  | 24 |
| Seaford Rise | onkaparinga-sa | 123 | 2 | 121 | 0 | **121** |  | 23 |
| Davoren Park | playford-sa | 121 | 0 | 121 | 0 | **121** |  | 9 |
| Para Hills | salisbury-sa | 121 | 0 | 121 | 0 | **121** |  | 11 |
| Trott Park | marion-sa | 119 | 0 | 119 | 0 | **119** | 12 (10 %) | 13 |
| Teringie | adelaide-hills-sa | 119 | 0 | 119 | 0 | **119** | 16 (13 %) | 3 |
| Elizabeth Downs | playford-sa | 118 | 0 | 118 | 0 | **118** |  | 17 |
| Marino | marion-sa | 120 | 3 | 117 | 0 | **117** |  | 6 |
| Hillbank | playford-sa | 117 | 0 | 117 | 0 | **117** |  | 6 |
| North Haven | port-adelaide-enfield-sa | 133 | 17 | 116 | 0 | **116** | 1 (1 %) | 4 |
| Lockleys | west-torrens-sa | 115 | 0 | 115 | 0 | **115** | 5 (4 %) | 4 |
| Outer Harbor | port-adelaide-enfield-sa | 123 | 9 | 114 | 0 | **114** | 8 (7 %) | 1 |
| Seaford | onkaparinga-sa | 118 | 6 | 112 | 0 | **112** |  | 11 |
| Seaford Meadows | onkaparinga-sa | 114 | 5 | 109 | 10 | **99** |  | 17 |
| Valley View | salisbury-sa | 109 | 0 | 109 | 0 | **109** |  | 11 |
| Willaston | gawler-sa | 108 | 0 | 108 | 0 | **108** |  | 2 |
| Christies Beach | onkaparinga-sa | 108 | 1 | 107 | 0 | **107** |  | 20 |
| Kilburn | port-adelaide-enfield-sa | 107 | 0 | 107 | 0 | **107** | 1 (1 %) | 5 |
| Modbury North | tea-tree-gully-sa | 107 | 0 | 107 | 0 | **107** |  | 15 |
| Glenelg North | holdfast-bay-sa | 122 | 17 | 105 | 0 | **105** |  | 13 |
| Salisbury Downs | salisbury-sa | 105 | 0 | 105 | 0 | **105** |  | 5 |
| Banksia Park | tea-tree-gully-sa | 105 | 0 | 105 | 0 | **105** | 7 (7 %) | 8 |
| Henley Beach | charles-sturt-sa | 112 | 9 | 103 | 0 | **103** |  | 10 |
| Gawler South | gawler-sa | 102 | 0 | 102 | 0 | **102** | 3 (3 %) | 1 |
| Onkaparinga Heights | onkaparinga-sa | 102 | 0 | 102 | 0 | **102** | 27 (26 %) | 1 |
| Para Hills West | salisbury-sa | 102 | 0 | 102 | 0 | **102** |  | 7 |
| St Agnes | tea-tree-gully-sa | 102 | 0 | 102 | 0 | **102** | 1 (1 %) | 10 |
| Taperoo | port-adelaide-enfield-sa | 116 | 15 | 101 | 0 | **101** | 4 (4 %) | 3 |
| Longwood | adelaide-hills-sa | 100 | 0 | 100 | 0 | **100** | 12 (12 %) | 1 |
| Evanston | gawler-sa | 94 | 0 | 94 | 0 | **94** | 4 (4 %) | 3 |
| Bedford Park | mitcham-sa | 96 | 2 | 94 | 0 | **94** |  | 17 |
| Edinburgh North | playford-sa | 94 | 0 | 94 | 0 | **94** | 8 (9 %) |  |
| Elizabeth Vale | playford-sa | 94 | 0 | 94 | 0 | **94** |  | 9 |
| Globe Derby Park | salisbury-sa | 99 | 5 | 94 | 0 | **94** |  |  |
| Klemzig | port-adelaide-enfield-sa | 93 | 0 | 93 | 0 | **93** |  | 6 |
| Windsor Gardens | port-adelaide-enfield-sa | 93 | 1 | 92 | 0 | **92** |  | 9 |
| Somerton Park | holdfast-bay-sa | 92 | 1 | 91 | 0 | **91** |  | 4 |
| Bellevue Heights | mitcham-sa | 91 | 0 | 91 | 0 | **91** |  | 5 |
| Edwardstown | marion-sa | 90 | 0 | 90 | 0 | **90** |  | 2 |
| Moana | onkaparinga-sa | 97 | 7 | 90 | 0 | **90** |  | 7 |
| Port Noarlunga | onkaparinga-sa | 96 | 6 | 90 | 0 | **90** |  | 7 |
| Elizabeth East | playford-sa | 90 | 0 | 90 | 0 | **90** |  | 7 |
| Elizabeth Park | playford-sa | 91 | 1 | 90 | 0 | **90** |  | 14 |
| Direk | salisbury-sa | 90 | 0 | 90 | 0 | **90** | 6 (7 %) | 1 |
| Huntfield Heights | onkaparinga-sa | 89 | 0 | 89 | 0 | **89** |  | 10 |
| Seaview Downs | marion-sa | 88 | 0 | 88 | 0 | **88** |  | 6 |
| Findon | charles-sturt-sa | 87 | 0 | 87 | 0 | **87** |  | 7 |
| Fairview Park | tea-tree-gully-sa | 87 | 0 | 87 | 0 | **87** | 5 (6 %) | 10 |
| Fulham Gardens | charles-sturt-sa | 86 | 0 | 86 | 0 | **86** |  | 14 |
| Largs North | port-adelaide-enfield-sa | 102 | 16 | 86 | 0 | **86** | 3 (3 %) | 3 |
| Enfield | port-adelaide-enfield-sa | 86 | 0 | 86 | 0 | **86** |  | 9 |
| Hackham | onkaparinga-sa | 85 | 0 | 85 | 0 | **85** |  | 6 |
| Largs Bay | port-adelaide-enfield-sa | 90 | 5 | 85 | 0 | **85** | 1 (1 %) | 3 |
| Old Reynella | onkaparinga-sa | 84 | 0 | 84 | 0 | **84** |  | 11 |
| Pasadena | mitcham-sa | 83 | 0 | 83 | 0 | **83** |  | 13 |
| Redwood Park | tea-tree-gully-sa | 83 | 0 | 83 | 0 | **83** |  | 12 |
| Newton | campbelltown-sa | 82 | 0 | 82 | 0 | **82** |  | 4 |
| Flinders Park | charles-sturt-sa | 82 | 1 | 81 | 0 | **81** |  | 3 |
| Seacliff Park | marion-sa | 82 | 1 | 81 | 0 | **81** | 2 (2 %) | 4 |
| Mount Osmond | burnside-sa | 80 | 0 | 80 | 0 | **80** |  | 2 |
| Norwood | norwood-payneham-st-peters-sa | 79 | 0 | 79 | 0 | **79** |  | 9 |
| Northfield | port-adelaide-enfield-sa | 79 | 0 | 79 | 7 | **72** | 1 (1 %) | 7 |
| Mitchell Park | marion-sa | 78 | 0 | 78 | 0 | **78** |  | 11 |
| Port Willunga | onkaparinga-sa | 84 | 6 | 78 | 0 | **78** | 2 (3 %) | 2 |
| Smithfield | playford-sa | 77 | 0 | 77 | 15 | **62** |  | 4 |
| Salisbury South | salisbury-sa | 78 | 1 | 77 | 0 | **77** | 2 (3 %) | 1 |
| Warradale | marion-sa | 76 | 0 | 76 | 0 | **76** |  | 4 |
| Oaklands Park | marion-sa | 76 | 0 | 76 | 7 | **69** |  | 6 |
| Dernancourt | tea-tree-gully-sa | 78 | 2 | 76 | 0 | **76** |  | 7 |
| Marion | marion-sa | 75 | 0 | 75 | 0 | **75** |  | 8 |
| Ridgehaven | tea-tree-gully-sa | 75 | 0 | 75 | 0 | **75** |  | 11 |
| Hackham West | onkaparinga-sa | 74 | 0 | 74 | 0 | **74** |  | 12 |
| Oakden | port-adelaide-enfield-sa | 74 | 0 | 74 | 0 | **74** |  | 8 |
| Blair Athol | port-adelaide-enfield-sa | 74 | 0 | 74 | 0 | **74** |  | 5 |
| Morphettville | marion-sa | 74 | 1 | 73 | 0 | **73** |  | 9 |
| Torrensville | west-torrens-sa | 74 | 1 | 73 | 0 | **73** |  | 3 |
| Semaphore Park | charles-sturt-sa | 82 | 10 | 72 | 0 | **72** | 1 (1 %) | 5 |
| Vista | tea-tree-gully-sa | 71 | 0 | 71 | 0 | **71** |  | 1 |
| Leawood Gardens | mitcham-sa | 70 | 0 | 70 | 0 | **70** |  | 3 |
| Elizabeth | playford-sa | 70 | 0 | 70 | 0 | **70** |  | 3 |
| Cavan | salisbury-sa | 70 | 0 | 70 | 0 | **70** |  |  |
| Glengowrie | marion-sa | 69 | 0 | 69 | 0 | **69** |  | 5 |
| Plympton | west-torrens-sa | 69 | 0 | 69 | 0 | **69** |  | 5 |
| Kidman Park | charles-sturt-sa | 69 | 1 | 68 | 0 | **68** |  | 10 |
| Mitcham | mitcham-sa | 68 | 0 | 68 | 0 | **68** |  | 5 |
| Eyre | playford-sa | 68 | 0 | 68 | 0 | **68** | 6 (9 %) | 7 |
| Holden Hill | tea-tree-gully-sa | 68 | 0 | 68 | 0 | **68** |  | 7 |
| Mile End | west-torrens-sa | 68 | 0 | 68 | 0 | **68** |  | 5 |
| Burnside | burnside-sa | 67 | 0 | 67 | 0 | **67** |  | 2 |
| Waterfall Gully | burnside-sa | 67 | 0 | 67 | 0 | **67** |  |  |
| St Marys | mitcham-sa | 67 | 0 | 67 | 0 | **67** |  | 8 |
| Gilles Plains | port-adelaide-enfield-sa | 67 | 0 | 67 | 0 | **67** |  | 10 |
| Yatala Vale | tea-tree-gully-sa | 67 | 0 | 67 | 0 | **67** | 2 (3 %) |  |
| Elizabeth North | playford-sa | 66 | 0 | 66 | 0 | **66** |  | 5 |
| West Lakes Shore | charles-sturt-sa | 68 | 3 | 65 | 0 | **65** |  | 17 |
| Panorama | mitcham-sa | 65 | 0 | 65 | 0 | **65** |  | 8 |
| Urrbrae | mitcham-sa | 65 | 0 | 65 | 0 | **65** |  |  |
| Novar Gardens | west-torrens-sa | 66 | 1 | 65 | 0 | **65** | 2 (3 %) | 10 |
| Seaford Heights | onkaparinga-sa | 66 | 2 | 64 | 0 | **64** | 12 (19 %) | 2 |
| West Croydon | charles-sturt-sa | 63 | 0 | 63 | 0 | **63** |  | 4 |
| O'Sullivan Beach | onkaparinga-sa | 67 | 4 | 63 | 0 | **63** |  | 10 |
| Croydon Park | port-adelaide-enfield-sa | 63 | 0 | 63 | 0 | **63** |  | 4 |
| Royal Park | charles-sturt-sa | 62 | 0 | 62 | 0 | **62** |  | 4 |
| Walkley Heights | salisbury-sa | 62 | 0 | 62 | 0 | **62** |  | 6 |
| Brooklyn Park | west-torrens-sa | 62 | 0 | 62 | 0 | **62** |  | 4 |
| Surrey Downs | tea-tree-gully-sa | 61 | 0 | 61 | 0 | **61** |  | 12 |
| Brighton | holdfast-bay-sa | 61 | 1 | 60 | 0 | **60** |  | 8 |
| South Plympton | marion-sa | 60 | 0 | 60 | 0 | **60** |  | 3 |
| Clearview | port-adelaide-enfield-sa | 60 | 0 | 60 | 0 | **60** |  | 4 |
| Broadview | port-adelaide-enfield-sa | 60 | 0 | 60 | 0 | **60** |  |  |
| Beaumont | burnside-sa | 58 | 0 | 58 | 0 | **58** |  | 3 |
| Unley | unley-sa | 58 | 0 | 58 | 0 | **58** |  | 5 |
| Marble Hill | adelaide-hills-sa | 59 | 1 | 58 | 0 | **58** | 1 (2 %) | 3 |
| Woodville South | charles-sturt-sa | 56 | 0 | 56 | 0 | **56** |  | 1 |
| Colonel Light Gardens | mitcham-sa | 56 | 0 | 56 | 0 | **56** |  | 8 |
| Torrens Park | mitcham-sa | 56 | 0 | 56 | 0 | **56** |  |  |
| Hectorville | campbelltown-sa | 55 | 0 | 55 | 0 | **55** |  | 5 |
| Beverley | charles-sturt-sa | 55 | 0 | 55 | 0 | **55** |  | 1 |
| Salisbury Park | salisbury-sa | 55 | 0 | 55 | 0 | **55** |  | 3 |
| Tranmere | campbelltown-sa | 54 | 0 | 54 | 0 | **54** |  | 3 |
| Pennington | charles-sturt-sa | 54 | 0 | 54 | 0 | **54** |  | 6 |
| St Peters | norwood-payneham-st-peters-sa | 55 | 1 | 54 | 0 | **54** |  | 7 |
| Smithfield Plains | playford-sa | 54 | 0 | 54 | 0 | **54** |  | 3 |
| Parkside | unley-sa | 53 | 0 | 53 | 0 | **53** |  | 5 |
| Woodville North | charles-sturt-sa | 52 | 0 | 52 | 0 | **52** |  | 2 |
| Lightsview | port-adelaide-enfield-sa | 52 | 0 | 52 | 0 | **52** |  | 12 |
| North Plympton | west-torrens-sa | 52 | 0 | 52 | 0 | **52** |  | 4 |
| Skye | burnside-sa | 51 | 0 | 51 | 0 | **51** |  | 2 |
| Glenelg East | holdfast-bay-sa | 51 | 0 | 51 | 0 | **51** |  | 6 |
| Darlington | marion-sa | 51 | 0 | 51 | 0 | **51** |  | 3 |
| Para Vista | salisbury-sa | 51 | 0 | 51 | 0 | **51** |  | 5 |
| Salisbury Plain | salisbury-sa | 51 | 0 | 51 | 0 | **51** |  | 2 |
| Stonyfell | burnside-sa | 50 | 0 | 50 | 0 | **50** | 1 (2 %) | 3 |
| Melrose Park | mitcham-sa | 50 | 0 | 50 | 0 | **50** |  | 8 |
| Reynella East | onkaparinga-sa | 51 | 1 | 50 | 0 | **50** |  | 5 |
| Ottoway | port-adelaide-enfield-sa | 50 | 0 | 50 | 0 | **50** |  | 3 |
| Fulham | west-torrens-sa | 51 | 1 | 50 | 0 | **50** |  | 7 |
| Richmond | west-torrens-sa | 50 | 0 | 50 | 0 | **50** |  | 1 |
| Brahma Lodge | salisbury-sa | 49 | 0 | 49 | 0 | **49** |  | 3 |
| Fullarton | unley-sa | 49 | 0 | 49 | 0 | **49** |  | 3 |
| Glen Osmond | burnside-sa | 48 | 0 | 48 | 0 | **48** |  | 3 |
| Netherby | mitcham-sa | 47 | 0 | 47 | 0 | **47** | 1 (2 %) | 1 |
| Elizabeth Grove | playford-sa | 47 | 0 | 47 | 0 | **47** |  | 2 |
| Rosewater | port-adelaide-enfield-sa | 47 | 0 | 47 | 0 | **47** |  | 2 |
| Semaphore | port-adelaide-enfield-sa | 48 | 2 | 46 | 0 | **46** |  | 4 |
| Walkerville | walkerville-sa | 46 | 0 | 46 | 0 | **46** |  | 6 |
| Woodville West | charles-sturt-sa | 45 | 0 | 45 | 0 | **45** |  | 1 |
| Plympton Park | marion-sa | 45 | 0 | 45 | 0 | **45** |  | 2 |
| Glenalta | mitcham-sa | 45 | 0 | 45 | 0 | **45** |  | 5 |
| Ferryden Park | port-adelaide-enfield-sa | 45 | 0 | 45 | 0 | **45** |  | 4 |
| Camden Park | west-torrens-sa | 45 | 0 | 45 | 0 | **45** |  | 2 |
| North Brighton | holdfast-bay-sa | 46 | 2 | 44 | 0 | **44** |  | 3 |
| Hove | holdfast-bay-sa | 45 | 1 | 44 | 0 | **44** |  | 6 |
| Wattle Park | burnside-sa | 43 | 0 | 43 | 0 | **43** |  | 7 |
| Glenside | burnside-sa | 43 | 0 | 43 | 0 | **43** |  | 11 |
| Cheltenham | charles-sturt-sa | 43 | 0 | 43 | 0 | **43** |  | 1 |
| Woodville | charles-sturt-sa | 43 | 0 | 43 | 0 | **43** |  | 2 |
| Myrtle Bank | unley-sa | 43 | 0 | 43 | 0 | **43** |  | 2 |
| Felixstow | norwood-payneham-st-peters-sa | 42 | 0 | 42 | 0 | **42** |  | 5 |
| Noarlunga Centre | onkaparinga-sa | 42 | 0 | 42 | 0 | **42** |  | 3 |
| Angle Park | port-adelaide-enfield-sa | 42 | 0 | 42 | 0 | **42** |  | 2 |
| Malvern | unley-sa | 42 | 0 | 42 | 0 | **42** |  |  |
| Henley Beach South | charles-sturt-sa | 47 | 6 | 41 | 0 | **41** |  | 3 |
| Kensington Gardens | burnside-sa | 40 | 0 | 40 | 0 | **40** |  | 1 |
| Kensington Park | burnside-sa | 40 | 0 | 40 | 0 | **40** |  | 2 |
| Toorak Gardens | burnside-sa | 40 | 0 | 40 | 0 | **40** |  |  |
| Brompton | charles-sturt-sa | 40 | 0 | 40 | 0 | **40** |  | 17 |
| Kilkenny | charles-sturt-sa | 40 | 0 | 40 | 0 | **40** |  | 1 |
| Gawler | gawler-sa | 40 | 0 | 40 | 0 | **40** |  | 2 |
| Tonsley | marion-sa | 40 | 0 | 40 | 0 | **40** |  | 7 |
| Park Holme | marion-sa | 40 | 0 | 40 | 0 | **40** |  | 7 |
| Marden | norwood-payneham-st-peters-sa | 40 | 0 | 40 | 0 | **40** |  | 8 |
| Hillcrest | port-adelaide-enfield-sa | 40 | 0 | 40 | 0 | **40** |  | 8 |
| Mansfield Park | port-adelaide-enfield-sa | 40 | 0 | 40 | 0 | **40** |  | 2 |
| Sturt | marion-sa | 39 | 0 | 39 | 0 | **39** |  | 5 |
| Glandore | marion-sa | 39 | 0 | 39 | 0 | **39** |  | 3 |
| Daw Park | mitcham-sa | 39 | 0 | 39 | 0 | **39** |  | 1 |
| Hawthorn | mitcham-sa | 39 | 0 | 39 | 0 | **39** |  | 5 |
| Greenacres | port-adelaide-enfield-sa | 39 | 0 | 39 | 3 | **36** |  | 5 |
| Wayville | unley-sa | 39 | 0 | 39 | 0 | **39** |  | 1 |
| Underdale | west-torrens-sa | 39 | 0 | 39 | 0 | **39** |  | 1 |
| Glenelg | holdfast-bay-sa | 45 | 7 | 38 | 0 | **38** |  | 6 |
| South Brighton | holdfast-bay-sa | 38 | 0 | 38 | 0 | **38** |  | 1 |
| Kingswood | mitcham-sa | 38 | 0 | 38 | 0 | **38** |  |  |
| Netley | west-torrens-sa | 38 | 0 | 38 | 0 | **38** |  | 5 |
| Athol Park | charles-sturt-sa | 37 | 0 | 37 | 0 | **37** |  | 1 |
| Seacombe Gardens | marion-sa | 37 | 0 | 37 | 0 | **37** |  | 5 |
| Ascot Park | marion-sa | 37 | 0 | 37 | 0 | **37** |  | 4 |
| Dover Gardens | marion-sa | 37 | 0 | 37 | 0 | **37** |  | 5 |
| Millswood | unley-sa | 37 | 0 | 37 | 0 | **37** |  | 6 |
| Vale Park | walkerville-sa | 37 | 0 | 37 | 0 | **37** |  | 1 |
| Marleston | west-torrens-sa | 37 | 0 | 37 | 0 | **37** |  | 3 |
| Hazelwood Park | burnside-sa | 36 | 0 | 36 | 0 | **36** |  | 6 |
| Albert Park | charles-sturt-sa | 36 | 0 | 36 | 0 | **36** |  | 2 |
| Tennyson | charles-sturt-sa | 39 | 3 | 36 | 0 | **36** |  | 11 |
| Seacliff | holdfast-bay-sa | 39 | 3 | 36 | 0 | **36** |  | 6 |
| Cumberland Park | mitcham-sa | 36 | 0 | 36 | 0 | **36** |  | 1 |
| Thebarton | west-torrens-sa | 36 | 0 | 36 | 0 | **36** |  | 7 |
| Clovelly Park | marion-sa | 35 | 0 | 35 | 0 | **35** |  | 5 |
| Northgate | port-adelaide-enfield-sa | 36 | 1 | 35 | 0 | **35** |  | 10 |
| Glenunga | burnside-sa | 34 | 0 | 34 | 0 | **34** |  | 2 |
| St Clair | charles-sturt-sa | 35 | 1 | 34 | 0 | **34** |  | 10 |
| Westbourne Park | mitcham-sa | 34 | 0 | 34 | 0 | **34** |  | 1 |
| Clarence Gardens | mitcham-sa | 34 | 0 | 34 | 0 | **34** |  | 2 |
| Glynde | norwood-payneham-st-peters-sa | 34 | 0 | 34 | 0 | **34** |  |  |
| Alberton | port-adelaide-enfield-sa | 34 | 0 | 34 | 0 | **34** |  | 3 |
| Green Fields | salisbury-sa | 34 | 0 | 34 | 0 | **34** |  |  |
| Hindmarsh | charles-sturt-sa | 33 | 0 | 33 | 0 | **33** |  |  |
| Seacombe Heights | marion-sa | 33 | 0 | 33 | 0 | **33** |  | 4 |
| Lower Mitcham | mitcham-sa | 33 | 0 | 33 | 0 | **33** |  | 2 |
| Birkenhead | port-adelaide-enfield-sa | 39 | 6 | 33 | 0 | **33** |  | 1 |
| Woodville Gardens | port-adelaide-enfield-sa | 33 | 0 | 33 | 0 | **33** |  | 1 |
| Springfield | mitcham-sa | 32 | 0 | 32 | 0 | **32** |  | 1 |
| Payneham | norwood-payneham-st-peters-sa | 32 | 0 | 32 | 0 | **32** |  | 2 |
| Unley Park | unley-sa | 32 | 0 | 32 | 0 | **32** |  | 2 |
| Clarence Park | unley-sa | 32 | 0 | 32 | 0 | **32** |  | 1 |
| Gawler West | gawler-sa | 31 | 0 | 31 | 0 | **31** |  |  |
| Goodwood | unley-sa | 31 | 0 | 31 | 0 | **31** |  | 4 |
| Kurralta Park | west-torrens-sa | 31 | 0 | 31 | 0 | **31** |  | 1 |
| Rosslyn Park | burnside-sa | 30 | 0 | 30 | 0 | **30** |  | 1 |
| Linden Park | burnside-sa | 30 | 0 | 30 | 0 | **30** |  | 4 |
| Clapham | mitcham-sa | 30 | 0 | 30 | 0 | **30** |  | 1 |
| Queenstown | port-adelaide-enfield-sa | 30 | 0 | 30 | 0 | **30** |  | 2 |
| Allenby Gardens | charles-sturt-sa | 29 | 0 | 29 | 0 | **29** |  | 6 |
| Woodville Park | charles-sturt-sa | 29 | 0 | 29 | 0 | **29** |  |  |
| Nailsworth | prospect-sa | 29 | 0 | 29 | 0 | **29** |  | 1 |
| Dudley Park | port-adelaide-enfield-sa | 28 | 0 | 28 | 0 | **28** |  | 2 |
| Semaphore South | port-adelaide-enfield-sa | 28 | 1 | 27 | 0 | **27** | 1 (4 %) | 1 |
| Black Forest | unley-sa | 27 | 0 | 27 | 0 | **27** |  | 2 |
| Medindie | walkerville-sa | 27 | 0 | 27 | 0 | **27** |  | 2 |
| St Georges | burnside-sa | 26 | 0 | 26 | 0 | **26** |  |  |
| Mile End South | west-torrens-sa | 26 | 0 | 26 | 0 | **26** |  | 1 |
| Leabrook | burnside-sa | 25 | 0 | 25 | 0 | **25** |  | 3 |
| Glenelg South | holdfast-bay-sa | 28 | 3 | 25 | 0 | **25** |  | 2 |
| Auldana | burnside-sa | 24 | 0 | 24 | 0 | **24** |  | 2 |
| Beulah Park | burnside-sa | 24 | 0 | 24 | 0 | **24** |  | 1 |
| Tusmore | burnside-sa | 24 | 0 | 24 | 0 | **24** |  | 1 |
| Welland | charles-sturt-sa | 24 | 0 | 24 | 0 | **24** |  |  |
| Hendon | charles-sturt-sa | 24 | 0 | 24 | 0 | **24** |  | 3 |
| Firle | norwood-payneham-st-peters-sa | 24 | 0 | 24 | 0 | **24** |  | 4 |
| Hyde Park | unley-sa | 24 | 0 | 24 | 0 | **24** |  |  |
| Highgate | unley-sa | 24 | 0 | 24 | 0 | **24** |  |  |
| Dulwich | burnside-sa | 23 | 0 | 23 | 0 | **23** |  | 1 |
| Renown Park | charles-sturt-sa | 23 | 0 | 23 | 0 | **23** |  | 3 |
| Croydon | charles-sturt-sa | 23 | 0 | 23 | 0 | **23** |  | 4 |
| Kent Town | norwood-payneham-st-peters-sa | 23 | 0 | 23 | 0 | **23** |  | 1 |
| Trinity Gardens | norwood-payneham-st-peters-sa | 23 | 0 | 23 | 0 | **23** |  | 1 |
| Keswick | west-torrens-sa | 23 | 0 | 23 | 5 | **18** |  | 1 |
| West Hindmarsh | charles-sturt-sa | 22 | 0 | 22 | 0 | **22** |  | 4 |
| Royston Park | norwood-payneham-st-peters-sa | 22 | 0 | 22 | 0 | **22** |  | 1 |
| Peterhead | port-adelaide-enfield-sa | 25 | 3 | 22 | 0 | **22** |  | 1 |
| Manningham | port-adelaide-enfield-sa | 22 | 0 | 22 | 0 | **22** |  | 3 |
| Keswick Terminal | west-torrens-sa | 22 | 0 | 22 | 0 | **22** |  |  |
| Rose Park | burnside-sa | 21 | 0 | 21 | 0 | **21** |  | 2 |
| Stepney | norwood-payneham-st-peters-sa | 21 | 0 | 21 | 0 | **21** |  | 1 |
| Hampstead Gardens | port-adelaide-enfield-sa | 21 | 0 | 21 | 0 | **21** |  | 1 |
| Collinswood | prospect-sa | 21 | 0 | 21 | 0 | **21** |  | 1 |
| Maylands | norwood-payneham-st-peters-sa | 20 | 0 | 20 | 0 | **20** |  | 2 |
| St Morris | norwood-payneham-st-peters-sa | 20 | 0 | 20 | 0 | **20** |  | 2 |
| Kensington | norwood-payneham-st-peters-sa | 20 | 0 | 20 | 0 | **20** |  | 5 |
| Port Gawler | playford-sa | 455 | 435 | 20 | 0 | **20** | 17 (85 %) |  |
| Ethelton | port-adelaide-enfield-sa | 20 | 0 | 20 | 0 | **20** |  |  |
| Cowandilla | west-torrens-sa | 20 | 0 | 20 | 0 | **20** |  | 1 |
| Erindale | burnside-sa | 19 | 0 | 19 | 0 | **19** |  | 1 |
| Reid | gawler-sa | 19 | 0 | 19 | 0 | **19** |  |  |
| Hackney | norwood-payneham-st-peters-sa | 19 | 0 | 19 | 0 | **19** |  | 12 |
| Joslin | norwood-payneham-st-peters-sa | 18 | 0 | 18 | 0 | **18** |  |  |
| Payneham South | norwood-payneham-st-peters-sa | 18 | 0 | 18 | 0 | **18** |  |  |
| Gilberton | walkerville-sa | 19 | 1 | 18 | 0 | **18** |  | 3 |
| Lynton | mitcham-sa | 17 | 0 | 17 | 0 | **17** |  |  |
| Evandale | norwood-payneham-st-peters-sa | 17 | 0 | 17 | 0 | **17** |  | 1 |
| Forestville | unley-sa | 17 | 0 | 17 | 0 | **17** |  | 2 |
| Ridleyton | charles-sturt-sa | 16 | 0 | 16 | 0 | **16** |  | 5 |
| Kingston Park | holdfast-bay-sa | 17 | 2 | 15 | 0 | **15** |  | 8 |
| Devon Park | port-adelaide-enfield-sa | 15 | 0 | 15 | 0 | **15** |  |  |
| Sefton Park | port-adelaide-enfield-sa | 15 | 0 | 15 | 0 | **15** |  |  |
| Hilton | west-torrens-sa | 15 | 0 | 15 | 0 | **15** |  | 1 |
| Bowden | charles-sturt-sa | 13 | 0 | 13 | 0 | **13** |  | 7 |
| New Port | port-adelaide-enfield-sa | 20 | 7 | 13 | 0 | **13** |  | 1 |
| Exeter | port-adelaide-enfield-sa | 13 | 0 | 13 | 0 | **13** |  | 1 |
| Everard Park | unley-sa | 13 | 0 | 13 | 0 | **13** |  | 1 |
| West Richmond | west-torrens-sa | 13 | 0 | 13 | 0 | **13** |  |  |
| Hahndorf | adelaide-hills-sa | 17 | 4 | 13 | 0 | **13** | 3 (23 %) |  |
| College Park | norwood-payneham-st-peters-sa | 12 | 0 | 12 | 0 | **12** |  | 2 |
| Hay Valley | adelaide-hills-sa | 12 | 0 | 12 | 0 | **12** | 6 (50 %) |  |
| Fitzroy | prospect-sa | 11 | 0 | 11 | 0 | **11** |  |  |
| Heathpool | norwood-payneham-st-peters-sa | 10 | 0 | 10 | 0 | **10** |  |  |
| Ashford | west-torrens-sa | 10 | 0 | 10 | 0 | **10** |  |  |
| Eastwood | burnside-sa | 9 | 0 | 9 | 0 | **9** |  | 1 |
| Frewville | burnside-sa | 9 | 0 | 9 | 0 | **9** |  |  |
| Marryatville | norwood-payneham-st-peters-sa | 9 | 0 | 9 | 0 | **9** |  |  |
| Kings Park | unley-sa | 9 | 0 | 9 | 0 | **9** |  |  |
| Southwark | west-torrens-sa | 9 | 0 | 9 | 0 | **9** |  |  |
| Ovingham | charles-sturt-sa | 8 | 0 | 8 | 0 | **8** |  | 1 |
| Glanville | port-adelaide-enfield-sa | 8 | 0 | 8 | 0 | **8** |  | 1 |
| Medindie Gardens | prospect-sa | 6 | 0 | 6 | 0 | **6** |  |  |
| Thorngate | prospect-sa | 4 | 0 | 4 | 0 | **4** |  |  |
| Tungkillo | adelaide-hills-sa | 2 | 0 | 2 | 0 | **2** |  |  |
| Brukunga | adelaide-hills-sa | 1 | 0 | 1 | 0 | **1** |  |  |
| Harrogate | adelaide-hills-sa | 3 | 2 | 1 | 0 | **1** |  |  |
| Concordia | gawler-sa | 1 | 1 | 0 | 0 | **0** |  |  |
| Pages Flat | onkaparinga-sa | 0 | 0 | 0 | 0 | **0** |  |  |
| Mount Barker Junction | adelaide-hills-sa | 0 | 0 | 0 | 0 | **0** |  |  |
| Littlehampton | adelaide-hills-sa | 0 | 0 | 0 | 0 | **0** |  |  |
| Chapel Hill | adelaide-hills-sa | 3 | 3 | 0 | 0 | **0** |  |  |

## Parcs (2994)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Mount Crawford Forest Reserve ⚠️ | Adelaide Hills › Kersbrook | 1 029 |
| Bois de Adelaide Hills (247) ⚠️ | Adelaide Hills › Cudlee Creek | 703 |
| Cleland National Park ⚠️ | Adelaide Hills › Cleland | 387 |
| Bois de Adelaide Hills (32) ⚠️ | Adelaide Hills › Montacute | 354 |
| Belair National Park ⚠️ | Mitcham › Belair | 306 |
| Bois de Adelaide Hills ⚠️ | Adelaide Hills › Montacute | 284 |
| Bois de Adelaide Hills (246) ⚠️ | Adelaide Hills › Montacute | 231 |
| Morialta Conservation Park ⚠️ | Adelaide Hills › Woodforde | 218 |
| Forestry sa ⚠️ | Adelaide Hills › Chain Of Ponds | 216 |
| Bois de Adelaide Hills (244) ⚠️ | Adelaide Hills › Forest Range | 212 |
| Bois de Adelaide Hills (59) ⚠️ | Adelaide Hills › Horsnell Gully | 146 |
| Forêt de Adelaide Hills (55) ⚠️ | Adelaide Hills › Dorset Vale | 128 |
| Bois de Tea Tree Gully (10) ⚠️ | Tea Tree Gully › Tea Tree Gully | 126 |
| Bois de Playford | Playford › Humbug Scrub | 118 |
| Forêt de Adelaide Hills | Adelaide Hills › Forreston | 112 |
| Bois de Adelaide Hills (33) | Adelaide Hills › Montacute | 106 |
| Bois de Mitcham (11) | Mitcham › Craigburn Farm | 103 |
| Bois de Adelaide Hills (63) | Adelaide Hills › Crafers West | 79 |
| Bois de Adelaide Hills (248) | Adelaide Hills › Cherryville | 70 |
| Bois de Onkaparinga | Onkaparinga › Blewitt Springs | 63 |
| Bois de Adelaide Hills (55) | Adelaide Hills › Longwood | 56 |
| Horsnell Gully Conservation Park | Adelaide Hills › Horsnell Gully | 52 |
| Forêt de Onkaparinga (37) | Onkaparinga › Sellicks Hill | 52 |
| Waite Conservation Reserve | Mitcham › Brown Hill Creek | 48 |
| Bois de Adelaide Hills (211) | Adelaide Hills › Kersbrook | 47 |
| Bois de Onkaparinga (54) | Onkaparinga › Kuitpo | 46 |
| Bois de Adelaide Hills (62) | Adelaide Hills › Mount Torrens | 43 |
| Porter Scrub Conservation Park | Adelaide Hills › Kenton Valley | 40 |
| Bois de Adelaide Hills (10) | Adelaide Hills › Basket Range | 40 |
| Forêt de Onkaparinga (42) | Onkaparinga › Willunga | 38 |
| Bois de Adelaide Hills (245) | Adelaide Hills › Carey Gully | 38 |
| Bois de Adelaide Hills (4) | Adelaide Hills › Montacute | 37 |
| Bois de Adelaide Hills (7) | Adelaide Hills › Mount George | 37 |
| Kenneth Stirling Conservation Park - Wottons Scrub | Adelaide Hills › Mount George | 35 |
| Bois de Adelaide Hills (34) | Adelaide Hills › Basket Range | 34 |
| Bois de Onkaparinga (50) | Onkaparinga › Kangarilla | 34 |
| Forêt de Onkaparinga (70) | Onkaparinga › Kuitpo | 34 |
| Bois de Mitcham (10) | Mitcham › Blackwood | 34 |
| Forêt de Adelaide Hills (39) | Adelaide Hills › Cudlee Creek | 33 |
| Victoria Park/ Pakapakanthi (Park 16) | City of Adelaide › Adelaide | 28 |
| Parc de City of Adelaide (18) | City of Adelaide › North Adelaide | 27 |
| Forêt de Adelaide Hills (34) | Adelaide Hills › Kenton Valley | 25 |
| Wilfred Taylor Reserve | Onkaparinga › Morphett Vale | 25 |
| Bois de Adelaide Hills (43) | Adelaide Hills › Crafers West | 25 |
| Bois de Adelaide Hills (37) | Adelaide Hills › Mount George | 24 |
| Bois de Onkaparinga (69) | Onkaparinga › Flagstaff Hill | 24 |
| Bois de Mitcham (17) | Mitcham › Eden Hills | 22 |
| Bois de Adelaide Hills (6) | Adelaide Hills › Montacute | 21 |
| Tangari Regional Park | Onkaparinga › Woodcroft | 20 |
| Forêt de Onkaparinga (71) | Onkaparinga › Kuitpo | 20 |
| Bois de Adelaide Hills (177) | Adelaide Hills › Horsnell Gully | 20 |
| Forêt de Onkaparinga (49) | Onkaparinga › Kangarilla | 19 |
| Forêt de Onkaparinga (72) | Onkaparinga › Kuitpo | 19 |
| Roachdale Reserve | Adelaide Hills › Kersbrook | 18 |
| Manning Flora Reserve (No.HA109) Heritage Agreement | Onkaparinga › McLaren Flat | 18 |
| Bois de Adelaide Hills (148) | Adelaide Hills › Kenton Valley | 18 |
| Harry Bowey Reserve | Salisbury › Salisbury Park | 18 |
| Bois de Adelaide Hills (82) | Adelaide Hills › Basket Range | 17 |
| Randell Park | Mitcham › Mitcham | 17 |
| Cromer Conservation Park | Adelaide Hills › Cromer | 16 |
| Bois de Adelaide Hills (40) | Adelaide Hills › Carey Gully | 16 |
| Bois de Adelaide Hills (181) | Adelaide Hills › Ashton | 16 |
| Forêt de Adelaide Hills (10) | Adelaide Hills › Cherryville | 15 |
| Forêt de Adelaide Hills (33) | Adelaide Hills › Cudlee Creek | 15 |
| Tangari Regional Park (2) | Onkaparinga › Woodcroft | 14 |
| Parc de Campbelltown | Campbelltown › Windsor Gardens | 14 |
| Forêt de Onkaparinga (79) | Onkaparinga › Kuitpo | 14 |
| Cobbler Creek Reserve | Tea Tree Gully › Greenwith | 14 |
| Walkley Heights Reserve | Salisbury › Walkley Heights | 14 |
| Bois de Adelaide Hills (85) | Adelaide Hills › Norton Summit | 14 |
| Bois de Mitcham (6) | Mitcham › Bellevue Heights | 14 |
| Bois de Adelaide Hills (214) | Adelaide Hills › Kersbrook | 14 |
| Lefevre Park / Nantu Wama (Park 6) | City of Adelaide › North Adelaide | 14 |
| Bois de Adelaide Hills (8) | Adelaide Hills › Mount George | 13 |
| Bois de Onkaparinga (36) | Onkaparinga › Sellicks Hill | 13 |
| Wadmore Park (Pulyonna Wirra) | Campbelltown › Athelstone | 13 |
| Bois de Adelaide Hills (96) | Adelaide Hills › Teringie | 13 |
| Golden Wattle Park / Mirnu Wirra (Park 21W) | City of Adelaide › Adelaide | 12 |
| Veale Park / Waylu Yarta (Park 21) | City of Adelaide › Adelaide | 12 |
| Parc de West Torrens (9) | West Torrens › Fulham | 12 |
| Forêt de Onkaparinga (15) | Onkaparinga › Happy Valley | 12 |
| Forêt de Onkaparinga (41) | Onkaparinga › Willunga | 12 |
| Bois de Onkaparinga (40) | Onkaparinga › McLaren Flat | 12 |
| Bois de Onkaparinga (51) | Onkaparinga › Kuitpo | 12 |
| Bois de Onkaparinga (55) | Onkaparinga › Kuitpo | 12 |
| Bois de Campbelltown | Campbelltown › Rostrevor | 12 |
| Forêt de Adelaide Hills (72) | Adelaide Hills › Gumeracha | 12 |
| Bois de Tea Tree Gully (8) | Tea Tree Gully › Highbury | 12 |
| Bois de Playford (14) | Playford › Virginia | 12 |
| Carriageway Park / Tuthangga (Park 17) | City of Adelaide › Adelaide | 12 |
| Ellis Park / Tampawardli (Park 24) | City of Adelaide › Adelaide | 11 |
| Forêt de Adelaide Hills (2) | Adelaide Hills › Chain Of Ponds | 11 |
| Forêt de Onkaparinga (69) | Onkaparinga › Kuitpo | 11 |
| Forêt de Onkaparinga (74) | Onkaparinga › Kuitpo | 11 |
| Clonlea Park | Gawler › Willaston | 11 |
| Bois de Adelaide Hills (89) | Adelaide Hills › Aldgate | 11 |
| Bois de Onkaparinga (70) | Onkaparinga › Flagstaff Hill | 11 |
| Bois de Mitcham (8) | Mitcham › Bellevue Heights | 11 |
| Bois de Onkaparinga (71) | Onkaparinga › Happy Valley | 11 |
| Bois de Playford (23) | Playford › Elizabeth Downs | 11 |
| G S Kingston Park / Wirrarninthi (Park 23) | City of Adelaide › Adelaide | 11 |
| Bois de Adelaide Hills (9) | Adelaide Hills › Mylor | 10 |
| Bois de Adelaide Hills (24) | Adelaide Hills › Cudlee Creek | 10 |
| Bois de Adelaide Hills (25) | Adelaide Hills › Basket Range | 10 |
| Bois de Onkaparinga (39) | Onkaparinga › Happy Valley | 10 |
| Bois de Onkaparinga (42) | Onkaparinga › Blewitt Springs | 10 |
| Parc de Onkaparinga (44) | Onkaparinga › Lonsdale | 10 |
| Bois de Onkaparinga (52) | Onkaparinga › Kuitpo | 10 |
| Hart Road Wetlands | Onkaparinga › Aldinga Beach | 10 |
| Bois de Adelaide Hills (95) | Adelaide Hills › Mylor | 10 |
| Bois de Adelaide Hills (105) | Adelaide Hills › Kenton Valley | 10 |
| Bois de Mitcham (7) | Mitcham › Bedford Park | 10 |
| Little Para Linear Park | Salisbury › Paralowie | 10 |
| Gladys Elphick Park (Park 25) ⚠️ | City of Adelaide › Adelaide | 9 |
| Parc de Onkaparinga (12) ⚠️ | Onkaparinga › Reynella East | 9 |
| Forêt de Onkaparinga (38) ⚠️ | Onkaparinga › Willunga South | 9 |
| Forêt de Adelaide Hills (74) ⚠️ | Adelaide Hills › Gumeracha | 9 |
| Bullrush Park / Warnpangga (Park 10) ⚠️ | City of Adelaide › North Adelaide | 9 |
| Blue Gum Park / Kurangga (Park 20) ⚠️ | City of Adelaide › Adelaide | 9 |
| Botanic Park ⚠️ | City of Adelaide › Adelaide | 9 |
| Elder Park / Tarntanya Wama (Park 26) ⚠️ | City of Adelaide › North Adelaide | 9 |
| Pelzer Park / Pityarilla (Park 19) ⚠️ | City of Adelaide › Adelaide | 8 |
| Woorabinda Bushland Reserves ⚠️ | Adelaide Hills › Stirling | 8 |
| Bois de Adelaide Hills (12) ⚠️ | Adelaide Hills › Lenswood | 8 |
| Bois de Adelaide Hills (18) ⚠️ | Adelaide Hills › Cleland | 8 |
| Forêt de Onkaparinga (46) ⚠️ | Onkaparinga › Kuitpo | 8 |
| Bois de Adelaide Hills (35) ⚠️ | Adelaide Hills › Cherryville | 8 |
| Parc de Tea Tree Gully (35) ⚠️ | Tea Tree Gully › Modbury Heights | 8 |
| Minkara Park ⚠️ | Onkaparinga › Happy Valley | 8 |
| Biodiversity Park ⚠️ | Port Adelaide Enfield › Outer Harbor | 8 |
| Bois de Adelaide Hills (88) ⚠️ | Adelaide Hills › Balhannah | 8 |
| McHarg Reserve ⚠️ | Onkaparinga › Happy Valley | 8 |
| Bois de Adelaide Hills (173) ⚠️ | Adelaide Hills › Forest Range | 8 |
| Jubilee Park (3) ⚠️ | Playford › Elizabeth Park | 8 |
| Parc de Salisbury (148) ⚠️ | Salisbury › Paralowie | 8 |
| Cobbler Creek Reserve West ⚠️ | Tea Tree Gully › Greenwith | 7 |
| Oaklands Wetland and Reserve ⚠️ | Marion › Oaklands Park | 7 |
| Fremont Park ⚠️ | Playford › Elizabeth Park | 7 |
| Linear Park ⚠️ | Norwood Payneham & St Peters › Felixstow | 7 |
| Bois de Onkaparinga (18) ⚠️ | Onkaparinga › Happy Valley | 7 |
| Forêt de Adelaide Hills (42) ⚠️ | Adelaide Hills › Mylor | 7 |
| Parc de Onkaparinga (45) ⚠️ | Onkaparinga › Christie Downs | 7 |
| Parc de Tea Tree Gully (36) ⚠️ | Tea Tree Gully › Wynn Vale | 7 |
| Hessing Crescent Reserve ⚠️ | Marion › Trott Park | 7 |
| Bois de Onkaparinga (68) ⚠️ | Onkaparinga › Flagstaff Hill | 7 |
| Bois de Adelaide Hills (180) ⚠️ | Adelaide Hills › Horsnell Gully | 7 |
| Bois de Adelaide Hills (186) ⚠️ | Adelaide Hills › Ashton | 7 |
| Bois de Adelaide Hills (190) ⚠️ | Adelaide Hills › Paracombe | 7 |
| Parc de Playford (111) ⚠️ | Playford › Elizabeth | 7 |
| Craigmore Park East ⚠️ | Playford › Craigmore | 7 |
| Kensington Gardens Reserve ⚠️ | Burnside › Kensington Gardens | 6 |
| Hazelwood Park ⚠️ | Burnside › Hazelwood Park | 6 |
| Cobbler Creek Reserve East ⚠️ | Tea Tree Gully › Golden Grove | 6 |
| Parc de Norwood Payneham & St Peters (4) ⚠️ | Norwood Payneham & St Peters › Marden | 6 |
| Forêt de Adelaide Hills (28) ⚠️ | Adelaide Hills › Cudlee Creek | 6 |
| Forêt de Adelaide Hills (38) ⚠️ | Adelaide Hills › Cudlee Creek | 6 |
| Bois de Onkaparinga (12) ⚠️ | Onkaparinga › McLaren Flat | 6 |
| Bois de Onkaparinga (37) ⚠️ | Onkaparinga › McLaren Vale | 6 |
| Bois de Adelaide Hills (31) ⚠️ | Adelaide Hills › Lenswood | 6 |
| Forêt de Onkaparinga (76) ⚠️ | Onkaparinga › Kuitpo | 6 |
| Parc de Salisbury (43) ⚠️ | Salisbury › Salisbury East | 6 |
| Pooraka Triangle Park ⚠️ | Salisbury › Pooraka | 6 |
| Glade Crescent Reserve ⚠️ | Marion › Hallett Cove | 6 |
| Bois de Mitcham (9) ⚠️ | Mitcham › Bedford Park | 6 |
| Parc de Onkaparinga (315) ⚠️ | Onkaparinga › Happy Valley | 6 |
| Bois de Playford (15) ⚠️ | Playford › Angle Vale | 6 |
| Forêt de Adelaide Hills (81) ⚠️ | Adelaide Hills › Kersbrook | 6 |
| Thorndon Park ⚠️ | Campbelltown › Paradise | 6 |
| Red Gum Park / Karrawirra (Park 12) ⚠️ | City of Adelaide › North Adelaide | 6 |
| John E Brown Park (Park 27A) ⚠️ | City of Adelaide › North Adelaide | 6 |
| Josie Agius Park / Wikaparntu Wirra (Park 22) ⚠️ | City of Adelaide › Adelaide | 5 |
| Bois de Adelaide Hills (3) ⚠️ | Adelaide Hills › Montacute | 5 |
| Kersbrook Soldiers Memorial Park ⚠️ | Adelaide Hills › Kersbrook | 5 |
| Parc de Norwood Payneham & St Peters (6) ⚠️ | Walkerville › Walkerville | 5 |
| Bois de Adelaide Hills (11) ⚠️ | Adelaide Hills › Forest Range | 5 |
| Bois de Onkaparinga (7) ⚠️ | Onkaparinga › McLaren Vale | 5 |
| Forêt de Onkaparinga (19) ⚠️ | Onkaparinga › Happy Valley | 5 |
| Bois de Onkaparinga (16) ⚠️ | Onkaparinga › Happy Valley | 5 |
| Bois de Onkaparinga (33) ⚠️ | Onkaparinga › McLaren Vale | 5 |
| Forêt de Onkaparinga (31) ⚠️ | Onkaparinga › Willunga | 5 |
| Forêt de Onkaparinga (33) ⚠️ | Onkaparinga › Sellicks Hill | 5 |
| Forêt de Onkaparinga (51) ⚠️ | Onkaparinga › Kuitpo | 5 |
| Bois de Adelaide Hills (41) ⚠️ | Adelaide Hills › Carey Gully | 5 |
| Forêt de Onkaparinga (75) ⚠️ | Onkaparinga › Kuitpo | 5 |
| Parc de Marion (25) ⚠️ | Marion › Hallett Cove | 5 |
| Bois de Mitcham (3) ⚠️ | Mitcham › Brown Hill Creek | 5 |
| Goldenfields Reserve ⚠️ | Tea Tree Gully › Golden Grove | 5 |
| Parc de Salisbury (44) ⚠️ | Salisbury › Valley View | 5 |
| Parc de Salisbury (48) ⚠️ | Salisbury › Pooraka | 5 |
| Hausler Reserve ⚠️ | Salisbury › Gulfview Heights | 5 |
| Parc de Onkaparinga (191) ⚠️ | Onkaparinga › Morphett Vale | 5 |
| Parc de Onkaparinga (214) ⚠️ | Onkaparinga › Onkaparinga Hills | 5 |
| Parc de Marion (61) ⚠️ | Marion › Hallett Cove | 5 |
| Parc de Onkaparinga (280) ⚠️ | Onkaparinga › Flagstaff Hill | 5 |
| Unnamed (No.HA1317) Heritage Agreement ⚠️ | Adelaide Hills › Gumeracha | 5 |
| Bois de Adelaide Hills (111) ⚠️ | Adelaide Hills › Gumeracha | 5 |
| Bois de Adelaide Hills (183) ⚠️ | Adelaide Hills › Summertown | 5 |
| Bois de Adelaide Hills (189) ⚠️ | Adelaide Hills › Montacute | 5 |
| Bois de Burnside (6) ⚠️ | Burnside › Skye | 5 |
| Bois de Adelaide Hills (194) ⚠️ | Adelaide Hills › Teringie | 5 |
| Bois de Adelaide Hills (195) ⚠️ | Adelaide Hills › Norton Summit | 5 |
| Bois de Adelaide Hills (197) ⚠️ | Adelaide Hills › Ashton | 5 |
| Thalassa Park ⚠️ | Onkaparinga › Aberfoyle Park | 5 |
| Bois de Adelaide Hills (249) ⚠️ | Adelaide Hills › Lobethal | 5 |
| Denise Norton Park / Pardipardinyilla (Park 2) ⚠️ | City of Adelaide › North Adelaide | 5 |
| Uley Reserve West ⚠️ | Playford › Elizabeth Downs | 5 |
| King Rodney Park / Ityamai-itpina (Park 15) ⚠️ | City of Adelaide › Adelaide | 4 |
| Warriparinga ⚠️ | Marion › Bedford Park | 4 |
| Bois de Adelaide Hills (2) ⚠️ | Adelaide Hills › Montacute | 4 |
| Bois de Adelaide Hills (5) ⚠️ | Adelaide Hills › Montacute | 4 |
| Fairbanks Drive Reserve ⚠️ | Salisbury › Paralowie | 4 |
| Forêt de Adelaide Hills (9) ⚠️ | Adelaide Hills › Norton Summit | 4 |
| Bois de Onkaparinga (2) ⚠️ | Onkaparinga › Blewitt Springs | 4 |
| Bois de Adelaide Hills (30) ⚠️ | Adelaide Hills › Crafers | 4 |
| Forêt de Onkaparinga (34) ⚠️ | Onkaparinga › Sellicks Hill | 4 |
| Forêt de Onkaparinga (44) ⚠️ | Onkaparinga › Happy Valley | 4 |
| Frank Smith Park ⚠️ | Onkaparinga › Coromandel Valley | 4 |
| Forêt de Adelaide Hills (41) ⚠️ | Adelaide Hills › Mylor | 4 |
| Bois de Onkaparinga (41) ⚠️ | Onkaparinga › Kangarilla | 4 |
| Parc de Norwood Payneham & St Peters (14) ⚠️ | Norwood Payneham & St Peters › Hackney | 4 |
| Bois de Onkaparinga (44) ⚠️ | Onkaparinga › Blewitt Springs | 4 |
| Bois de Onkaparinga (45) ⚠️ | Onkaparinga › Kangarilla | 4 |
| Bois de Adelaide Hills (44) ⚠️ | Adelaide Hills › Crafers West | 4 |
| Forêt de Onkaparinga (64) ⚠️ | Onkaparinga › Kuitpo | 4 |
| Forêt de Onkaparinga (66) ⚠️ | Onkaparinga › Kuitpo | 4 |
| Parc de Onkaparinga (71) ⚠️ | Onkaparinga › Christies Beach | 4 |
| Bois de Adelaide Hills (74) ⚠️ | Adelaide Hills › Crafers West | 4 |
| Sherwood Reserve ⚠️ | Tea Tree Gully › Redwood Park | 4 |
| Parc de Tea Tree Gully (42) ⚠️ | Tea Tree Gully › Ridgehaven | 4 |
| Parc de Tea Tree Gully (45) ⚠️ | Tea Tree Gully › Modbury | 4 |
| Parc de Tea Tree Gully (46) ⚠️ | Tea Tree Gully › Modbury | 4 |
| Tilley Reserve ⚠️ | Tea Tree Gully › Surrey Downs | 4 |
| Forêt de Tea Tree Gully ⚠️ | Tea Tree Gully › Highbury | 4 |
| Parc de Marion (45) ⚠️ | Marion › Sheidow Park | 4 |
| Parc de Onkaparinga (98) ⚠️ | Onkaparinga › Happy Valley | 4 |
| Parc de Onkaparinga (100) ⚠️ | Onkaparinga › Old Reynella | 4 |
| Parc de Onkaparinga (107) ⚠️ | Onkaparinga › Morphett Vale | 4 |
| Parc de Onkaparinga (165) ⚠️ | Onkaparinga › Morphett Vale | 4 |
| Parc de Onkaparinga (211) ⚠️ | Onkaparinga › Noarlunga Downs | 4 |
| Parc de Onkaparinga (275) ⚠️ | Onkaparinga › Flagstaff Hill | 4 |
| Parc de Onkaparinga (284) ⚠️ | Onkaparinga › Flagstaff Hill | 4 |
| Bois de Burnside (2) ⚠️ | Burnside › Mount Osmond | 4 |
| Parc de Mitcham (27) ⚠️ | Mitcham › Craigburn Farm | 4 |
| Bois de Tea Tree Gully (9) ⚠️ | Tea Tree Gully › Highbury | 4 |
| Bois de Adelaide Hills (200) ⚠️ | Adelaide Hills › Basket Range | 4 |
| Bunyip Gully ⚠️ | Playford › Craigmore | 4 |
| Forêt de Salisbury (6) ⚠️ | Salisbury › Edinburgh | 4 |
| Bois de Onkaparinga (80) ⚠️ | Onkaparinga › Happy Valley | 4 |
| Forêt de Adelaide Hills (78) ⚠️ | Adelaide Hills › Kersbrook | 4 |
| Parc de Tea Tree Gully (150) ⚠️ | Tea Tree Gully › Modbury North | 4 |
| Parc de Tea Tree Gully (151) ⚠️ | Tea Tree Gully › Modbury North | 4 |
| Hender Reserve ⚠️ | Adelaide Hills › Heathfield | 4 |
| Forêt de Mitcham (3) ⚠️ | Mitcham › Bedford Park | 4 |
| Bois de Playford (36) ⚠️ | Playford › Craigmore | 4 |
| Peppermint Park / Wita Wirra (Park 18) ⚠️ | City of Adelaide › Adelaide | 3 |
| Rymill Park / Murlawirrapurka (Park 14) ⚠️ | City of Adelaide › Adelaide | 3 |
| Bois de Burnside ⚠️ | Burnside › Stonyfell | 3 |
| Parc de Norwood Payneham & St Peters (2) ⚠️ | Norwood Payneham & St Peters › St Peters | 3 |
| Park 4 ⚠️ | City of Adelaide › North Adelaide | 3 |
| Angrove Conservation Park ⚠️ | Tea Tree Gully › Tea Tree Gully | 3 |
| CC Hood Reserve ⚠️ | Mitcham › Panorama | 3 |
| Bois de City of Adelaide (2) ⚠️ | City of Adelaide › North Adelaide | 3 |
| Jenkins Reserve ⚠️ | Salisbury › Salisbury Park | 3 |
| Forêt de Onkaparinga ⚠️ | Onkaparinga › McLaren Vale | 3 |
| Forêt de Onkaparinga (2) ⚠️ | Onkaparinga › McLaren Vale | 3 |
| Bois de Onkaparinga (5) ⚠️ | Onkaparinga › McLaren Vale | 3 |
| Bois de Onkaparinga (6) ⚠️ | Onkaparinga › Blewitt Springs | 3 |
| Forêt de Adelaide Hills (31) ⚠️ | Adelaide Hills › Cudlee Creek | 3 |
| Bois de Onkaparinga (17) ⚠️ | Onkaparinga › Happy Valley | 3 |
| Bois de Onkaparinga (31) ⚠️ | Onkaparinga › McLaren Vale | 3 |
| Forêt de Mitcham ⚠️ | Mitcham › Hawthorndene | 3 |
| Bois de Adelaide Hills (27) ⚠️ | Adelaide Hills › Crafers | 3 |
| Bois de Onkaparinga (46) ⚠️ | Onkaparinga › McLaren Flat | 3 |
| Bois de Onkaparinga (47) ⚠️ | Onkaparinga › Blewitt Springs | 3 |
| Bois de Onkaparinga (49) ⚠️ | Onkaparinga › Blewitt Springs | 3 |
| Forêt de Adelaide Hills (47) ⚠️ | Adelaide Hills › Lenswood | 3 |
| Bois de Adelaide Hills (36) ⚠️ | Adelaide Hills › Carey Gully | 3 |
| Bois de Adelaide Hills (38) ⚠️ | Adelaide Hills › Piccadilly | 3 |
| Puddle Lane North Reserve ⚠️ | Playford › Andrews Farm | 3 |
| Forêt de Onkaparinga (68) ⚠️ | Onkaparinga › Kuitpo | 3 |
| Bois de Adelaide Hills (61) ⚠️ | Adelaide Hills › Mylor | 3 |
| Forêt de Adelaide Hills (56) ⚠️ | Adelaide Hills › Mount Torrens | 3 |
| Parc de Onkaparinga (80) ⚠️ | Onkaparinga › Aldinga Beach | 3 |
| Forêt de Onkaparinga (83) ⚠️ | Onkaparinga › Willunga | 3 |
| Elliot Goodger Memorial Park ⚠️ | Gawler › Willaston | 3 |
| Forêt de Onkaparinga (85) ⚠️ | Onkaparinga › Willunga | 3 |
| Evelyn Halliday Reserve ⚠️ | Adelaide Hills › Stirling | 3 |
| Bois de Adelaide Hills (67) ⚠️ | Adelaide Hills › Crafers | 3 |
| The Stables Reserve ⚠️ | Tea Tree Gully › Golden Grove | 3 |
| Parc de Tea Tree Gully (55) ⚠️ | Tea Tree Gully › St Agnes | 3 |
| Parc de Tea Tree Gully (58) ⚠️ | Tea Tree Gully › St Agnes | 3 |
| Pine Reserve ⚠️ | Onkaparinga › Aberfoyle Park | 3 |
| Hendrie Street Reserve ⚠️ | Marion › Park Holme | 3 |
| Parc de Tea Tree Gully (91) ⚠️ | Tea Tree Gully › Tea Tree Gully | 3 |
| Angle Vale Community Sports Centre ⚠️ | Playford › Angle Vale | 3 |
| Parc de Onkaparinga (118) ⚠️ | Onkaparinga › Christie Downs | 3 |
| Parc de Onkaparinga (121) ⚠️ | Onkaparinga › Morphett Vale | 3 |
| Parc de Onkaparinga (151) ⚠️ | Onkaparinga › Hackham | 3 |
| Parc de Onkaparinga (167) ⚠️ | Onkaparinga › Hackham West | 3 |
| Hugh Johnson Boulevard Reserve ⚠️ | Marion › Sheidow Park | 3 |
| Parc de Onkaparinga (194) ⚠️ | Onkaparinga › Morphett Vale | 3 |
| Eyre Sports Park ⚠️ | Playford › Eyre | 3 |
| Parc de Playford (16) ⚠️ | Playford › Elizabeth South | 3 |
| Parc de Holdfast Bay (19) ⚠️ | Holdfast Bay › Glenelg North | 3 |
| Craigburn Park Reserve ⚠️ | Mitcham › Craigburn Farm | 3 |
| Windmill Reserve ⚠️ | Adelaide Hills › Woodforde | 3 |
| Angove Conservation Park ⚠️ | Tea Tree Gully › Tea Tree Gully | 3 |
| Bois de Adelaide Hills (116) ⚠️ | Adelaide Hills › Kenton Valley | 3 |
| Bois de Adelaide Hills (119) ⚠️ | Adelaide Hills › Kenton Valley | 3 |
| Forêt de Adelaide Hills (68) ⚠️ | Adelaide Hills › Kenton Valley | 3 |
| Bois de Adelaide Hills (174) ⚠️ | Adelaide Hills › Forest Range | 3 |
| Parc de Onkaparinga (316) ⚠️ | Onkaparinga › Aldinga Beach | 3 |
| Bois de Adelaide Hills (191) ⚠️ | Adelaide Hills › Lenswood | 3 |
| Bois de Mitcham (13) ⚠️ | Mitcham › Mitcham | 3 |
| Bois de Onkaparinga (74) ⚠️ | Onkaparinga › Happy Valley | 3 |
| Bois de Onkaparinga (79) ⚠️ | Onkaparinga › Happy Valley | 3 |
| Bois de Adelaide Hills (213) ⚠️ | Adelaide Hills › Kersbrook | 3 |
| Forêt de Adelaide Hills (77) ⚠️ | Adelaide Hills › Kersbrook | 3 |
| Patterson Court Reserve ⚠️ | Salisbury › Paralowie | 3 |
| Parc de Salisbury (153) ⚠️ | Salisbury › Salisbury Downs | 3 |
| Brian Coward Reserve ⚠️ | Playford › Elizabeth Downs | 3 |
| Craigmore Park Central ⚠️ | Playford › Craigmore | 3 |
| Parc de Playford (110) ⚠️ | Playford › Elizabeth Park | 3 |
| Bois de Playford (25) ⚠️ | Playford › Craigmore | 3 |
| Parc de Playford (117) ⚠️ | Playford › Elizabeth Downs | 3 |
| Bois de Playford (33) ⚠️ | Playford › Elizabeth Downs | 3 |
| Brougham Gardens / Tantutitingga (Park 29) ⚠️ | City of Adelaide › North Adelaide | 3 |
| Boundary Park ⚠️ | Salisbury › Elizabeth Vale | 3 |
| Carisbrooke Reserve ⚠️ | Salisbury › Salisbury Park | 3 |
| Parc de Playford (139) ⚠️ | Playford › One Tree Hill | 3 |
| Bois de Playford (35) ⚠️ | Playford › Craigmore | 3 |
| Bois de Playford (40) ⚠️ | Playford › Blakeview | 3 |
| Bell Yett Reserve ⚠️ | Burnside › Wattle Park | 2 |
| Roy Marten Park ⚠️ | Port Adelaide Enfield › Taperoo | 2 |
| Kensington Oval ⚠️ | Burnside › Kensington Park | 2 |
| Northgate Reserve ⚠️ | Port Adelaide Enfield › Northgate | 2 |
| Mitchell Park Reserve ⚠️ | Marion › Mitchell Park | 2 |
| Golden Grove Dog Park ⚠️ | Tea Tree Gully › Golden Grove | 2 |
| Josiah Mitton Reserve ⚠️ | Charles Sturt › Brompton | 2 |
| Weigall Oval ⚠️ | West Torrens › Plympton | 2 |
| Jack Watkins Memorial Reserve ⚠️ | Port Adelaide Enfield › Kilburn | 2 |
| Lines Reserve ⚠️ | Charles Sturt › Grange | 2 |
| Towpath Reserve ⚠️ | Charles Sturt › Tennyson | 2 |
| Parc de Charles Sturt (3) ⚠️ | Charles Sturt › Grange | 2 |
| St Marys Park ⚠️ | Mitcham › St Marys | 2 |
| Largs North Reserve ⚠️ | Port Adelaide Enfield › Largs North | 2 |
| Parc de Charles Sturt (13) ⚠️ | Charles Sturt › Henley Beach South | 2 |
| Collins Reserve ⚠️ | Charles Sturt › Kidman Park | 2 |
| Sunningdale Reserve ⚠️ | Charles Sturt › Fulham Gardens | 2 |
| Mortlock Park ⚠️ | Mitcham › Colonel Light Gardens | 2 |
| Parc de Onkaparinga (9) ⚠️ | Onkaparinga › Seaford | 2 |
| Pasadena Reserve ⚠️ | Mitcham › Pasadena | 2 |
| Bragg Park / Ngampa Yarta (Park 5) ⚠️ | City of Adelaide › North Adelaide | 2 |
| Parc de Gawler ⚠️ | Gawler › Gawler East | 2 |
| Cadell Street Reserve ⚠️ | Marion › Seaview Downs | 2 |
| Forsyth Reserve ⚠️ | Onkaparinga › Hackham | 2 |
| Lockleys Oval ⚠️ | West Torrens › Lockleys | 2 |
| Fountain Valley Reserve ⚠️ | Onkaparinga › Happy Valley | 2 |
| Parc de Salisbury (17) ⚠️ | Salisbury › Salisbury East | 2 |
| Ngampa Yerta ⚠️ | City of Adelaide › North Adelaide | 2 |
| Parc de Charles Sturt (21) ⚠️ | Charles Sturt › Woodville North | 2 |
| Pitman Park ⚠️ | Salisbury › Salisbury | 2 |
| Prettejohn Reserve ⚠️ | Salisbury › Para Hills | 2 |
| Balmoral Reserve ⚠️ | Tea Tree Gully › Dernancourt | 2 |
| Le Fevre Recreation Reserve ⚠️ | Port Adelaide Enfield › Osborne | 2 |
| Forêt de Adelaide Hills (4) ⚠️ | Adelaide Hills › Balhannah | 2 |
| Forêt de Adelaide Hills (7) ⚠️ | Adelaide Hills › Basket Range | 2 |
| Forêt de Adelaide Hills (11) ⚠️ | Adelaide Hills › Montacute | 2 |
| Forêt de Adelaide Hills (13) ⚠️ | Adelaide Hills › Basket Range | 2 |
| Forêt de Adelaide Hills (18) ⚠️ | Adelaide Hills › Paracombe | 2 |
| Forêt de Onkaparinga (3) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Forêt de Adelaide Hills (20) ⚠️ | Adelaide Hills › Lenswood | 2 |
| Forêt de Adelaide Hills (24) ⚠️ | Adelaide Hills › Lenswood | 2 |
| Bois de Onkaparinga (3) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Forêt de Onkaparinga (8) ⚠️ | Onkaparinga › McLaren Flat | 2 |
| Forêt de Adelaide Hills (35) ⚠️ | Adelaide Hills › Forest Range | 2 |
| Bois de Onkaparinga (10) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Bois de Onkaparinga (13) ⚠️ | Onkaparinga › McLaren Flat | 2 |
| Bois de Onkaparinga (14) ⚠️ | Onkaparinga › Blewitt Springs | 2 |
| Bois de Adelaide Hills (13) ⚠️ | Adelaide Hills › Lenswood | 2 |
| Forêt de Onkaparinga (18) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Forêt de Onkaparinga (23) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Forêt de Onkaparinga (24) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Bois de Onkaparinga (20) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Bois de Onkaparinga (27) ⚠️ | Onkaparinga › Blewitt Springs | 2 |
| Bois de Onkaparinga (32) ⚠️ | Onkaparinga › McLaren Flat | 2 |
| Forêt de Onkaparinga (28) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Dunns Reserve ⚠️ | Mitcham › Glenalta | 2 |
| Bois de Onkaparinga (38) ⚠️ | Onkaparinga › Kangarilla | 2 |
| Forêt de Onkaparinga (45) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Forêt de Onkaparinga (50) ⚠️ | Onkaparinga › Kuitpo | 2 |
| Parc de Onkaparinga (33) ⚠️ | Onkaparinga › McLaren Vale | 2 |
| Parc de Norwood Payneham & St Peters (15) ⚠️ | Norwood Payneham & St Peters › Hackney | 2 |
| Forêt de Onkaparinga (53) ⚠️ | Onkaparinga › Blewitt Springs | 2 |
| Bois de Onkaparinga (43) ⚠️ | Onkaparinga › Blewitt Springs | 2 |
| Bois de Onkaparinga (48) ⚠️ | Onkaparinga › Blewitt Springs | 2 |
| Forêt de Adelaide Hills (43) ⚠️ | Adelaide Hills › Forest Range | 2 |
| Forêt de Adelaide Hills (48) ⚠️ | Adelaide Hills › Carey Gully | 2 |
| Bois de Adelaide Hills (42) ⚠️ | Adelaide Hills › Carey Gully | 2 |
| Parc de Onkaparinga (35) ⚠️ | Onkaparinga › Huntfield Heights | 2 |
| Forêt de Adelaide Hills (51) ⚠️ | Adelaide Hills › Basket Range | 2 |
| Forêt de Adelaide Hills (53) ⚠️ | Adelaide Hills › Marble Hill | 2 |
| Parc de Marion (16) ⚠️ | Marion › Trott Park | 2 |
| Parc de Onkaparinga (43) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (46) ⚠️ | Onkaparinga › Christies Beach | 2 |
| Parc de Onkaparinga (50) ⚠️ | Onkaparinga › Huntfield Heights | 2 |
| Bois de Tea Tree Gully ⚠️ | Tea Tree Gully › Greenwith | 2 |
| Bois de Onkaparinga (56) ⚠️ | Onkaparinga › Kuitpo | 2 |
| Forêt de Adelaide Hills (57) ⚠️ | Adelaide Hills › Mount Torrens | 2 |
| Parc de Onkaparinga (55) ⚠️ | Onkaparinga › Seaford | 2 |
| Karingal Reserve ⚠️ | Onkaparinga › Port Noarlunga South | 2 |
| Parc de Onkaparinga (65) ⚠️ | Onkaparinga › Christies Beach | 2 |
| Pavana Reserve ⚠️ | Marion › Hallett Cove | 2 |
| Parc de Salisbury (42) ⚠️ | Salisbury › Salisbury | 2 |
| Bois de Onkaparinga (61) ⚠️ | Onkaparinga › Sellicks Hill | 2 |
| Gumeracha Federation Park ⚠️ | Adelaide Hills › Gumeracha | 2 |
| Bois de Mitcham (5) ⚠️ | Mitcham › Brown Hill Creek | 2 |
| Parc de Onkaparinga (91) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Parc de Onkaparinga (92) ⚠️ | Onkaparinga › O'Halloran Hill | 2 |
| Parc de Norwood Payneham & St Peters (17) ⚠️ | Walkerville › Walkerville | 2 |
| Martindale Reserve ⚠️ | Tea Tree Gully › Golden Grove | 2 |
| Maxlay Reserve ⚠️ | Tea Tree Gully › Modbury Heights | 2 |
| Parc de Salisbury (47) ⚠️ | Salisbury › Pooraka | 2 |
| Kaplan Reserve ⚠️ | Tea Tree Gully › St Agnes | 2 |
| Parc de Tea Tree Gully (56) ⚠️ | Tea Tree Gully › St Agnes | 2 |
| Gunda Reserve ⚠️ | Tea Tree Gully › Banksia Park | 2 |
| Parc de Tea Tree Gully (64) ⚠️ | Tea Tree Gully › Golden Grove | 2 |
| Parc de Tea Tree Gully (70) ⚠️ | Tea Tree Gully › Wynn Vale | 2 |
| Illyarie Reserve ⚠️ | Tea Tree Gully › Surrey Downs | 2 |
| Parc de Tea Tree Gully (87) ⚠️ | Tea Tree Gully › Wynn Vale | 2 |
| Beckman Reserve ⚠️ | Tea Tree Gully › Highbury | 2 |
| Parc de Onkaparinga (94) ⚠️ | Onkaparinga › Flagstaff Hill | 2 |
| Andrews Park ⚠️ | Playford › Andrews Farm | 2 |
| Brightlands Reserve ⚠️ | Tea Tree Gully › Banksia Park | 2 |
| Parc de Tea Tree Gully (99) ⚠️ | Tea Tree Gully › St Agnes | 2 |
| Adelaide City Park ⚠️ | Port Adelaide Enfield › Oakden | 2 |
| Bois de Tea Tree Gully (6) ⚠️ | Tea Tree Gully › Hope Valley | 2 |
| Bois de Tea Tree Gully (7) ⚠️ | Tea Tree Gully › Hope Valley | 2 |
| Oliver Terrace Reserve ⚠️ | Marion › Hallett Cove | 2 |
| Parc de Onkaparinga (108) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Niipu-niipu Wama Morton Park ⚠️ | Onkaparinga › Christie Downs | 2 |
| Parc de Onkaparinga (122) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Parc de Onkaparinga (124) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (127) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (147) ⚠️ | Onkaparinga › Woodcroft | 2 |
| Parc de Onkaparinga (156) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (166) ⚠️ | Onkaparinga › Hackham West | 2 |
| Hackham West Park ⚠️ | Onkaparinga › Hackham West | 2 |
| Parc de Onkaparinga (168) ⚠️ | Onkaparinga › Hackham West | 2 |
| Public Community Playground ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Blakes Trail ⚠️ | Playford › Blakeview | 2 |
| Smithfield Memorial Park ⚠️ | Gawler › Evanston South | 2 |
| Parc de Onkaparinga (181) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (183) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (195) ⚠️ | Onkaparinga › Morphett Vale | 2 |
| Parc de Onkaparinga (206) ⚠️ | Onkaparinga › Hackham West | 2 |
| Parc de Onkaparinga (226) ⚠️ | Onkaparinga › Woodcroft | 2 |
| Pound reserve ⚠️ | Adelaide Hills › Ashton | 2 |
| Parc de Onkaparinga (246) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Linear Park Reserve ⚠️ | Marion › Hallett Cove | 2 |
| Yasmine Reserve ⚠️ | Onkaparinga › Aberfoyle Park | 2 |
| Parc de Onkaparinga (256) ⚠️ | Onkaparinga › Aberfoyle Park | 2 |
| Parc de Onkaparinga (259) ⚠️ | Onkaparinga › Aberfoyle Park | 2 |
| Weymouth Recreation Reserve and Apex Park ⚠️ | Onkaparinga › Coromandel Valley | 2 |
| Parc de Salisbury (62) ⚠️ | Salisbury › Parafield Gardens | 2 |
| Parc de Marion (65) ⚠️ | Marion › Oaklands Park | 2 |
| Parc de Mitcham (28) ⚠️ | Mitcham › Craigburn Farm | 2 |
| Parc de Onkaparinga (306) ⚠️ | Onkaparinga › Seaford | 2 |
| Protea Reserve ⚠️ | Adelaide Hills › Crafers | 2 |
| Flinders Park Oval ⚠️ | Charles Sturt › Flinders Park | 2 |
| Felixstow Reserve ⚠️ | Norwood Payneham & St Peters › Felixstow | 2 |
| Bois de Adelaide Hills (100) ⚠️ | Adelaide Hills › Gumeracha | 2 |
| Bois de Adelaide Hills (113) ⚠️ | Adelaide Hills › Birdwood | 2 |
| Bois de Adelaide Hills (117) ⚠️ | Adelaide Hills › Kenton Valley | 2 |
| Bois de Adelaide Hills (121) ⚠️ | Adelaide Hills › Kenton Valley | 2 |
| Parc de Playford (27) ⚠️ | Playford › Virginia | 2 |
| Bois de Adelaide Hills (175) ⚠️ | Adelaide Hills › Forest Range | 2 |
| Forêt de Adelaide Hills (75) ⚠️ | Adelaide Hills › Woodside | 2 |
| Four Paws Park ⚠️ | Campbelltown › Hectorville | 2 |
| Fourth Creek Reserve (4) ⚠️ | Campbelltown › Rostrevor | 2 |
| Daly Oval Reserve ⚠️ | Campbelltown › Magill | 2 |
| Springbank Boulevard Reserve ⚠️ | Salisbury › Burton | 2 |
| Bois de Adelaide Hills (187) ⚠️ | Adelaide Hills › Ashton | 2 |
| Colebrook Reconciliation Park ⚠️ | Mitcham › Eden Hills | 2 |
| Bois de Adelaide Hills (192) ⚠️ | Adelaide Hills › Lenswood | 2 |
| Bois de Adelaide Hills (193) ⚠️ | Adelaide Hills › Lenswood | 2 |
| Parc de Playford (30) ⚠️ | Playford › Riverlea Park | 2 |
| Bois de Playford (12) ⚠️ | Playford › Virginia | 2 |
| Bois de Playford (13) ⚠️ | Playford › Virginia | 2 |
| Parc de Onkaparinga (326) ⚠️ | Onkaparinga › Seaford Rise | 2 |
| Parc de Onkaparinga (330) ⚠️ | Onkaparinga › Seaford Rise | 2 |
| Parc de West Torrens (20) ⚠️ | West Torrens › Novar Gardens | 2 |
| Greenfield Reserve ⚠️ | Charles Sturt › West Lakes Shore | 2 |
| Bois de Onkaparinga (77) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Bois de Onkaparinga (84) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Forêt de Adelaide Hills (79) ⚠️ | Adelaide Hills › Kersbrook | 2 |
| Tingara Park (2) ⚠️ | Gawler › Evanston Park | 2 |
| Parc de Playford (83) ⚠️ | Playford › Munno Para | 2 |
| Parc de Salisbury (125) ⚠️ | Salisbury › Paralowie | 2 |
| Parc de Tea Tree Gully (129) ⚠️ | Tea Tree Gully › Hope Valley | 2 |
| Bois de Adelaide Hills (217) ⚠️ | Adelaide Hills › Houghton | 2 |
| Settlers Park ⚠️ | Salisbury › Paralowie | 2 |
| Camelot Drive Reserve ⚠️ | Salisbury › Paralowie | 2 |
| John Nicholl Reserve ⚠️ | Onkaparinga › Aldinga Beach | 2 |
| Palmer Gardens / Pangki Pangki (Park 28) ⚠️ | City of Adelaide › North Adelaide | 2 |
| Stebonheath Park ⚠️ | Playford › Andrews Farm | 2 |
| Parc de Tea Tree Gully (149) ⚠️ | Tea Tree Gully › Greenwith | 2 |
| Unnamed (No.HA1173) Heritage Agreement ⚠️ | Adelaide Hills › Birdwood | 2 |
| Unnamed (No.HA1439) Heritage Agreement ⚠️ | Adelaide Hills › Lobethal | 2 |
| Bois de Mitcham (16) ⚠️ | Mitcham › Leawood Gardens | 2 |
| Yam Daisy Park / Kantarilla (Park 3) ⚠️ | City of Adelaide › North Adelaide | 2 |
| Bois de Onkaparinga (91) ⚠️ | Onkaparinga › Happy Valley | 2 |
| Bois de Playford (38) ⚠️ | Playford › Craigmore | 2 |
| Mary Lee Park (Park 27B) ⚠️ | City of Adelaide › North Adelaide | 2 |
| Grange Lakes Reserve ⚠️ | Charles Sturt › Grange | 2 |
| Rundle Park / Kadlitpina (Park 13) ⚠️ | City of Adelaide › Adelaide | 1 |
| Western Youth Reserve ⚠️ | West Torrens › Cowandilla | 1 |
| Mile End Common ⚠️ | West Torrens › Mile End | 1 |
| Tusmore Park ⚠️ | Burnside › Tusmore | 1 |
| Neville Reserve ⚠️ | Tea Tree Gully › Modbury North | 1 |
| Davenport Olive Reserve ⚠️ | Burnside › Beaumont | 1 |
| Queensborough Reserve ⚠️ | Port Adelaide Enfield › Hillcrest | 1 |
| Monalta Reserve ⚠️ | Mitcham › Belair | 1 |
| Harry Weirda Reserve ⚠️ | Port Adelaide Enfield › Oakden | 1 |
| Roy Amer Reserve ⚠️ | Port Adelaide Enfield › Oakden | 1 |
| Soldiers' Memorial Gardens ⚠️ | Unley › Unley | 1 |
| Fifth Street Reserve ⚠️ | Gawler › Gawler South | 1 |
| Inlet Reserve ⚠️ | Charles Sturt › Tennyson | 1 |
| TK Shutter Reserve ⚠️ | Port Adelaide Enfield › Klemzig | 1 |
| M.J. McInerney Reserve ⚠️ | Charles Sturt › West Croydon | 1 |
| Finniss Avenue Reserve ⚠️ | Salisbury › Ingle Farm | 1 |
| Pioneer Park ⚠️ | Port Adelaide Enfield › Alberton | 1 |
| Batchelor Reserve ⚠️ | Mitcham › Westbourne Park | 1 |
| George Street Reserve ⚠️ | Marion › Marion | 1 |
| Alison Avenue Reserve ⚠️ | Marion › Marion | 1 |
| Lovell Reserve ⚠️ | Campbelltown › Athelstone | 1 |
| Goodwood Oval ⚠️ | Unley › Millswood | 1 |
| Rosslyn Street Reserve ⚠️ | Marion › Clovelly Park | 1 |
| Heywood Park ⚠️ | Unley › Unley Park | 1 |
| Almond Tree Flat ⚠️ | Port Adelaide Enfield › Largs Bay | 1 |
| Bentley Reserve ⚠️ | Tea Tree Gully › Holden Hill | 1 |
| Gurners Reserve ⚠️ | Campbelltown › Rostrevor | 1 |
| Ridge Park ⚠️ | Unley › Myrtle Bank | 1 |
| Parc de City of Adelaide (2) ⚠️ | City of Adelaide › Adelaide | 1 |
| Carnarvon Reserve ⚠️ | Charles Sturt › West Croydon | 1 |
| West Torrens Dog Park ⚠️ | West Torrens › Marleston | 1 |
| Bunker Reserve ⚠️ | Charles Sturt › Seaton | 1 |
| Anthea Court Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Tandanya Reserve ⚠️ | Charles Sturt › Grange | 1 |
| Annie Watt Reserve ⚠️ | Charles Sturt › West Lakes Shore | 1 |
| Oarsman Reserve ⚠️ | Charles Sturt › Tennyson | 1 |
| Orphanage Park ⚠️ | Unley › Millswood | 1 |
| Parc de Onkaparinga (3) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Roxanne Avenue park ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Mitcham (3) ⚠️ | Mitcham › Craigburn Farm | 1 |
| St Marys Reserve ⚠️ | Mitcham › St Marys | 1 |
| Thurles Street Reserve ⚠️ | Mitcham › St Marys | 1 |
| Ragless Reserve ⚠️ | Mitcham › St Marys | 1 |
| St. Helens Park ⚠️ | Prospect › Prospect | 1 |
| Parc de Onkaparinga (6) ⚠️ | Onkaparinga › Seaford Rise | 1 |
| Parc de Onkaparinga (7) ⚠️ | Onkaparinga › Seaford Rise | 1 |
| East Parkway Reserve ⚠️ | West Torrens › Fulham | 1 |
| Parc de Charles Sturt (10) ⚠️ | Charles Sturt › Henley Beach South | 1 |
| Kellett Reserve ⚠️ | Marion › Morphettville | 1 |
| Parc de Charles Sturt (12) ⚠️ | Charles Sturt › West Lakes | 1 |
| Shandon Reserve ⚠️ | Charles Sturt › Seaton | 1 |
| Raymond Reserve ⚠️ | Charles Sturt › Seaton | 1 |
| Woodlake Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Santiago Reserve ⚠️ | Charles Sturt › West Lakes Shore | 1 |
| Parc de West Torrens (8) ⚠️ | West Torrens › Fulham | 1 |
| John Mitchell Park ⚠️ | Charles Sturt › Henley Beach | 1 |
| Gleneagles Reserve ⚠️ | Charles Sturt › Seaton | 1 |
| Pedlar Reserve ⚠️ | Charles Sturt › Seaton | 1 |
| Parc de Charles Sturt (16) ⚠️ | Charles Sturt › Royal Park | 1 |
| Parc de Charles Sturt (17) ⚠️ | Charles Sturt › Royal Park | 1 |
| Maramba Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Robe Reserve ⚠️ | Charles Sturt › Kidman Park | 1 |
| Walter Kidman Reserve ⚠️ | Charles Sturt › Kidman Park | 1 |
| Menkens Reserve ⚠️ | Charles Sturt › Henley Beach | 1 |
| Bundey's Paddock / Tidlangga (Park 9) ⚠️ | City of Adelaide › North Adelaide | 1 |
| Redwood Park Reserve ⚠️ | Tea Tree Gully › Redwood Park | 1 |
| Corcoran Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Keppel Grove Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Todd Reserve ⚠️ | Charles Sturt › West Lakes Shore | 1 |
| Parc de Holdfast Bay ⚠️ | Holdfast Bay › Glenelg North | 1 |
| Hutchinson Park ⚠️ | Norwood Payneham & St Peters › Norwood | 1 |
| Sandison Reserve ⚠️ | Holdfast Bay › Glenelg East | 1 |
| Piazza Reserve ⚠️ | Mitcham › Pasadena | 1 |
| Sierra Nevada Reserve ⚠️ | Mitcham › Pasadena | 1 |
| Parc de Salisbury (4) ⚠️ | Salisbury › Parafield Gardens | 1 |
| Bowker Oval ⚠️ | Holdfast Bay › North Brighton | 1 |
| Rajah Street Reserve ⚠️ | Marion › Oaklands Park | 1 |
| Parc de Holdfast Bay (6) ⚠️ | Holdfast Bay › Kingston Park | 1 |
| Parc de Mitcham (5) ⚠️ | Mitcham › Eden Hills | 1 |
| Bailey Reserve ⚠️ | Mitcham › Blackwood | 1 |
| Bandon Terrace Reserve ⚠️ | Marion › Marino | 1 |
| Parc de Marion (9) ⚠️ | Marion › Morphettville | 1 |
| HK Fry Reserve-National Trust ⚠️ | Adelaide Hills › Crafers West | 1 |
| Apex Park ⚠️ | Adelaide Hills › Stirling | 1 |
| Parc de Salisbury (7) ⚠️ | Salisbury › Salisbury | 1 |
| Parc de Onkaparinga (15) ⚠️ | Onkaparinga › Seaford | 1 |
| Parc de Onkaparinga (17) ⚠️ | Onkaparinga › Sellicks Beach | 1 |
| Rex Jones Reserve ⚠️ | West Torrens › North Plympton | 1 |
| Young Park ⚠️ | Burnside › Magill | 1 |
| Michael Perry Botanic Reserve ⚠️ | Burnside › Stonyfell | 1 |
| Parc de Onkaparinga (18) ⚠️ | Onkaparinga › Sellicks Beach | 1 |
| Parc de Port Adelaide Enfield (2) ⚠️ | Port Adelaide Enfield › Largs Bay | 1 |
| Parc de Salisbury (10) ⚠️ | Salisbury › Salisbury South | 1 |
| Davies-Thomas Reserve ⚠️ | Mitcham › Blackwood | 1 |
| Dalaston Reserve ⚠️ | Tea Tree Gully › Modbury | 1 |
| Golflands Reserve ⚠️ | West Torrens › Glenelg North | 1 |
| Parc de Holdfast Bay (8) ⚠️ | Holdfast Bay › Glenelg North | 1 |
| Nancy Fischer Reserve ⚠️ | Charles Sturt › West Beach | 1 |
| Fullarton Park ⚠️ | Unley › Fullarton | 1 |
| Braund Park ⚠️ | Prospect › Prospect | 1 |
| Parc de Salisbury (15) ⚠️ | Salisbury › Salisbury East | 1 |
| Kelly Green Reserve ⚠️ | Salisbury › Salisbury East | 1 |
| Bois de City of Adelaide (6) ⚠️ | City of Adelaide › North Adelaide | 1 |
| Parc de Salisbury (20) ⚠️ | Salisbury › Salisbury | 1 |
| Parc de Port Adelaide Enfield (6) ⚠️ | Port Adelaide Enfield › Northfield | 1 |
| Parc de Tea Tree Gully (6) ⚠️ | Tea Tree Gully › Modbury | 1 |
| Greenacres Reserve ⚠️ | Port Adelaide Enfield › Greenacres | 1 |
| Vickers Vimy Reserve ⚠️ | Port Adelaide Enfield › Northgate | 1 |
| Parc de Port Adelaide Enfield (8) ⚠️ | Port Adelaide Enfield › Northfield | 1 |
| Broadstock Green Reserve ⚠️ | Salisbury › Para Hills | 1 |
| Parc de Salisbury (24) ⚠️ | Salisbury › Para Hills | 1 |
| Parc de Salisbury (26) ⚠️ | Salisbury › Para Hills | 1 |
| Parc de Tea Tree Gully (10) ⚠️ | Tea Tree Gully › Modbury Heights | 1 |
| Parc de Salisbury (28) ⚠️ | Salisbury › Ingle Farm | 1 |
| Parc de Salisbury (31) ⚠️ | Salisbury › Ingle Farm | 1 |
| Parc de Salisbury (35) ⚠️ | Salisbury › Ingle Farm | 1 |
| Solandra Park ⚠️ | Tea Tree Gully › Modbury North | 1 |
| Parc de Tea Tree Gully (12) ⚠️ | Tea Tree Gully › Modbury North | 1 |
| Bailey James Reserve ⚠️ | Port Adelaide Enfield › Queenstown | 1 |
| Parc de Salisbury (37) ⚠️ | Salisbury › Salisbury East | 1 |
| Sierra Nevada Reserve (2) ⚠️ | Mitcham › Pasadena | 1 |
| Henley Memorial Oval (2) ⚠️ | Charles Sturt › Henley Beach | 1 |
| Lakeview Reserve ⚠️ | Charles Sturt › West Lakes | 1 |
| Karkungka ⚠️ | West Torrens › Keswick | 1 |
| Peake Gardens Reserve ⚠️ | West Torrens › Marleston | 1 |
| Parc de Port Adelaide Enfield (11) ⚠️ | Port Adelaide Enfield › Port Adelaide | 1 |
| Montpelier Square Reserve ⚠️ | Port Adelaide Enfield › Port Adelaide | 1 |
| Parc de Tea Tree Gully (13) ⚠️ | Tea Tree Gully › Dernancourt | 1 |
| Richards Park ⚠️ | Norwood Payneham & St Peters › Norwood | 1 |
| St Morris Reserve ⚠️ | Norwood Payneham & St Peters › St Morris | 1 |
| May Street Reserve (2) ⚠️ | Norwood Payneham & St Peters › Firle | 1 |
| Adey Reserve ⚠️ | Norwood Payneham & St Peters › Firle | 1 |
| Parc de Onkaparinga (24) ⚠️ | Onkaparinga › Seaford | 1 |
| Parc de Norwood Payneham & St Peters (5) ⚠️ | Norwood Payneham & St Peters › Marden | 1 |
| Parc de Port Adelaide Enfield (16) ⚠️ | Port Adelaide Enfield › Semaphore | 1 |
| Parc de Walkerville (2) ⚠️ | Norwood Payneham & St Peters › St Peters | 1 |
| Parc de Tea Tree Gully (15) ⚠️ | Tea Tree Gully › Modbury North | 1 |
| Parc de Tea Tree Gully (17) ⚠️ | Tea Tree Gully › Modbury Heights | 1 |
| Parc de Mitcham (14) ⚠️ | Mitcham › Pasadena | 1 |
| Grant Jacob Reserve ⚠️ | Mitcham › Pasadena | 1 |
| Gully Reserve ⚠️ | Mitcham › Panorama | 1 |
| Knofel Park ⚠️ | Mitcham › Panorama | 1 |
| Bois de Mitcham ⚠️ | Mitcham › Pasadena | 1 |
| Lower North Adelaide Soldiers Memorial Gardens ⚠️ | City of Adelaide › North Adelaide | 1 |
| Parc de City of Adelaide (9) ⚠️ | City of Adelaide › Adelaide | 1 |
| Albert Greenshields Reserve ⚠️ | Charles Sturt › Ridleyton | 1 |
| Forêt de Adelaide Hills (3) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Parc de Charles Sturt (25) ⚠️ | Charles Sturt › Brompton | 1 |
| Forêt de Adelaide Hills (5) ⚠️ | Adelaide Hills › Cherryville | 1 |
| Forêt de Adelaide Hills (6) ⚠️ | Adelaide Hills › Basket Range | 1 |
| Forêt de Adelaide Hills (17) ⚠️ | Adelaide Hills › Paracombe | 1 |
| Parc de Charles Sturt (26) ⚠️ | Charles Sturt › Pennington | 1 |
| Parc de Charles Sturt (28) ⚠️ | Charles Sturt › Pennington | 1 |
| Forêt de Onkaparinga (5) ⚠️ | Onkaparinga › Tatachilla | 1 |
| Parc de Onkaparinga (31) ⚠️ | Onkaparinga › Reynella | 1 |
| Forêt de Adelaide Hills (23) ⚠️ | Adelaide Hills › Lenswood | 1 |
| Bois de Onkaparinga (4) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Forêt de Adelaide Hills (37) ⚠️ | Adelaide Hills › Cudlee Creek | 1 |
| Bois de Onkaparinga (9) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Forêt de Onkaparinga (14) ⚠️ | Onkaparinga › Sellicks Hill | 1 |
| Forestville Reserve ⚠️ | Unley › Forestville | 1 |
| Bois de Adelaide Hills (14) ⚠️ | Adelaide Hills › Lenswood | 1 |
| Bois de Adelaide Hills (15) ⚠️ | Adelaide Hills › Lenswood | 1 |
| Bois de Adelaide Hills (16) ⚠️ | Adelaide Hills › Lenswood | 1 |
| Bois de Adelaide Hills (17) ⚠️ | Adelaide Hills › Lenswood | 1 |
| Forêt de Onkaparinga (20) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Bois de Onkaparinga (21) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Bois de Onkaparinga (23) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Forêt de Onkaparinga (26) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Forêt de Onkaparinga (30) ⚠️ | Onkaparinga › McLaren Flat | 1 |
| Bois de Adelaide Hills (23) ⚠️ | Adelaide Hills › Upper Hermitage | 1 |
| Bois de Adelaide Hills (26) ⚠️ | Adelaide Hills › Basket Range | 1 |
| Bois de Adelaide Hills (28) ⚠️ | Adelaide Hills › Crafers | 1 |
| Bois de Adelaide Hills (29) ⚠️ | Adelaide Hills › Crafers | 1 |
| Forêt de Onkaparinga (35) ⚠️ | Onkaparinga › Sellicks Hill | 1 |
| Parc de Playford (3) ⚠️ | Playford › Craigmore | 1 |
| Forêt de Onkaparinga (47) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Forêt de Onkaparinga (48) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Trust Reserve ⚠️ | Charles Sturt › Semaphore Park | 1 |
| Roy Lander Reserve ⚠️ | Marion › Seaview Downs | 1 |
| Cokers Reserve ⚠️ | Salisbury › Brahma Lodge | 1 |
| Archibald's Reserve ⚠️ | Mitcham › Hawthorndene | 1 |
| Callitris Reserve ⚠️ | Tea Tree Gully › Tea Tree Gully | 1 |
| Railway Park East ⚠️ | Prospect › Prospect | 1 |
| Parc de Norwood Payneham & St Peters (10) ⚠️ | Norwood Payneham & St Peters › Hackney | 1 |
| Parc de Norwood Payneham & St Peters (11) ⚠️ | Norwood Payneham & St Peters › Hackney | 1 |
| Parc de Norwood Payneham & St Peters (13) ⚠️ | Norwood Payneham & St Peters › Hackney | 1 |
| Parc de Norwood Payneham & St Peters (16) ⚠️ | Norwood Payneham & St Peters › Hackney | 1 |
| Big Quadrangle ⚠️ | Norwood Payneham & St Peters › Hackney | 1 |
| Forêt de Onkaparinga (55) ⚠️ | Onkaparinga › Blewitt Springs | 1 |
| Forêt de Onkaparinga (58) ⚠️ | Onkaparinga › McLaren Flat | 1 |
| Forêt de Onkaparinga (59) ⚠️ | Onkaparinga › Blewitt Springs | 1 |
| Forêt de Onkaparinga (60) ⚠️ | Onkaparinga › Blewitt Springs | 1 |
| Forêt de Adelaide Hills (44) ⚠️ | Adelaide Hills › Forest Range | 1 |
| Forêt de Adelaide Hills (45) ⚠️ | Adelaide Hills › Carey Gully | 1 |
| Forêt de Adelaide Hills (46) ⚠️ | Adelaide Hills › Forest Range | 1 |
| Bois de Adelaide Hills (39) ⚠️ | Adelaide Hills › Mount George | 1 |
| Forêt de Adelaide Hills (49) ⚠️ | Adelaide Hills › Piccadilly | 1 |
| Jessie Taylor Memorial Park ⚠️ | Playford › Smithfield Plains | 1 |
| Gawler & District Tennis Association Grounds ⚠️ | Gawler › Gawler | 1 |
| Forêt de Adelaide Hills (50) ⚠️ | Adelaide Hills › Norton Summit | 1 |
| Forêt de Adelaide Hills (54) ⚠️ | Adelaide Hills › Ashton | 1 |
| Fawk Reserve ⚠️ | Charles Sturt › Athol Park | 1 |
| Parc de Onkaparinga (37) ⚠️ | Onkaparinga › Reynella | 1 |
| Parc de Onkaparinga (39) ⚠️ | Onkaparinga › Port Noarlunga | 1 |
| Parc de Marion (21) ⚠️ | Marion › Hallett Cove | 1 |
| Parc de Onkaparinga (47) ⚠️ | Onkaparinga › Reynella | 1 |
| Parc de Onkaparinga (48) ⚠️ | Onkaparinga › Reynella | 1 |
| Central Park ⚠️ | Mitcham › Bedford Park | 1 |
| Bois de Adelaide Hills (47) ⚠️ | Adelaide Hills › Crafers West | 1 |
| Bois de Adelaide Hills (54) ⚠️ | Adelaide Hills › Crafers West | 1 |
| Forêt de Onkaparinga (62) ⚠️ | Onkaparinga › Onkaparinga Hills | 1 |
| Nimboya Road Reserve ⚠️ | Marion › Marino | 1 |
| Parc de Salisbury (41) ⚠️ | Salisbury › Walkley Heights | 1 |
| Forêt de Onkaparinga (63) ⚠️ | Onkaparinga › Kangarilla | 1 |
| Bois de Tea Tree Gully (2) ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Bois de Tea Tree Gully (3) ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Bois de Adelaide Hills (56) ⚠️ | Adelaide Hills › Summertown | 1 |
| Bois de Adelaide Hills (57) ⚠️ | Adelaide Hills › Uraidla | 1 |
| Forêt de Onkaparinga (65) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Forêt de Onkaparinga (67) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Bois de Adelaide Hills (60) ⚠️ | Adelaide Hills › Mylor | 1 |
| Forêt de Onkaparinga (73) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Forêt de Onkaparinga (78) ⚠️ | Onkaparinga › Kuitpo | 1 |
| Bois de Port Adelaide Enfield ⚠️ | Port Adelaide Enfield › Rosewater | 1 |
| Bois de Mitcham (2) ⚠️ | Mitcham › Leawood Gardens | 1 |
| Parc de Onkaparinga (60) ⚠️ | Onkaparinga › Port Noarlunga South | 1 |
| Parc de Onkaparinga (69) ⚠️ | Onkaparinga › Christies Beach | 1 |
| Parc de Onkaparinga (75) ⚠️ | Onkaparinga › O'Sullivan Beach | 1 |
| Shamrock Road Reserve ⚠️ | Marion › Hallett Cove | 1 |
| Gretel Cresent Reserve ⚠️ | Marion › Hallett Cove | 1 |
| Koomooloo Crescent Reserve ⚠️ | Marion › Hallett Cove | 1 |
| Parc de Marion (22) ⚠️ | Marion › Hallett Cove | 1 |
| Parc de Marion (24) ⚠️ | Marion › Hallett Cove | 1 |
| Parc de Marion (27) ⚠️ | Marion › Hallett Cove | 1 |
| Barton Gully Reserve ⚠️ | Holdfast Bay › Kingston Park | 1 |
| Parc de Holdfast Bay (10) ⚠️ | Holdfast Bay › Seacliff | 1 |
| Parc de Holdfast Bay (11) ⚠️ | Holdfast Bay › Seacliff | 1 |
| Parc de Holdfast Bay (12) ⚠️ | Holdfast Bay › Seacliff Park | 1 |
| Harbrow Grove Reserve ⚠️ | Marion › Seacombe Gardens | 1 |
| Parc de Marion (33) ⚠️ | Marion › Dover Gardens | 1 |
| Sandery Avenue Reserve ⚠️ | Marion › Seacombe Gardens | 1 |
| Edwardstown Recreation Ground ⚠️ | Marion › South Plympton | 1 |
| Parc de Onkaparinga (81) ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Mukutilla/John Lawrie Reserve ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Parc de Onkaparinga (84) ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Parc de Onkaparinga (85) ⚠️ | Onkaparinga › Sellicks Beach | 1 |
| Forêt de Onkaparinga (82) ⚠️ | Onkaparinga › Willunga | 1 |
| Forêt de Onkaparinga (84) ⚠️ | Onkaparinga › Willunga | 1 |
| Bois de Adelaide Hills (64) ⚠️ | Adelaide Hills › Crafers West | 1 |
| Bois de Mitcham (4) ⚠️ | Mitcham › Brown Hill Creek | 1 |
| Parc de Onkaparinga (87) ⚠️ | Onkaparinga › Sellicks Beach | 1 |
| Skoda Street Reserve ⚠️ | Onkaparinga › Port Willunga | 1 |
| The Wirra ⚠️ | Adelaide Hills › Aldgate | 1 |
| Bois de Onkaparinga (59) ⚠️ | Onkaparinga › Sellicks Hill | 1 |
| Bois de Onkaparinga (62) ⚠️ | Onkaparinga › Sellicks Hill | 1 |
| Bois de Onkaparinga (63) ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Bois de Onkaparinga (64) ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Madurta Reserve ⚠️ | Adelaide Hills › Aldgate | 1 |
| Lindfield Reserve ⚠️ | West Torrens › Novar Gardens | 1 |
| St Andrews Reserve ⚠️ | West Torrens › Novar Gardens | 1 |
| Graham Crescent Reserve ⚠️ | West Torrens › Novar Gardens | 1 |
| Sandison Reserve (2) ⚠️ | West Torrens › Novar Gardens | 1 |
| Beare Avenue Reserve ⚠️ | West Torrens › Netley | 1 |
| Gully Road North Reserve ⚠️ | Marion › Seacliff Park | 1 |
| Bois de Adelaide Hills (65) ⚠️ | Adelaide Hills › Crafers | 1 |
| Bois de Adelaide Hills (69) ⚠️ | Adelaide Hills › Summertown | 1 |
| Forêt de Onkaparinga (86) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Woodcroft Farm Reserve ⚠️ | Onkaparinga › Woodcroft | 1 |
| Forêt de Adelaide Hills (58) ⚠️ | Adelaide Hills › Birdwood | 1 |
| Bois de Adelaide Hills (73) ⚠️ | Adelaide Hills › Crafers West | 1 |
| Bois de Adelaide Hills (77) ⚠️ | Adelaide Hills › Piccadilly | 1 |
| Bois de Adelaide Hills (78) ⚠️ | Adelaide Hills › Summertown | 1 |
| Bois de Adelaide Hills (80) ⚠️ | Adelaide Hills › Summertown | 1 |
| Bois de Adelaide Hills (81) ⚠️ | Adelaide Hills › Summertown | 1 |
| Parc de Tea Tree Gully (28) ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Canterbury Drive Reserve ⚠️ | Salisbury › Salisbury Heights | 1 |
| Parc de Tea Tree Gully (30) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Parc de Tea Tree Gully (34) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Hargrave Reserve (2) ⚠️ | Tea Tree Gully › Modbury Heights | 1 |
| Parc de Tea Tree Gully (37) ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Parc de Tea Tree Gully (38) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Parc de Tea Tree Gully (43) ⚠️ | Tea Tree Gully › Surrey Downs | 1 |
| Parc de Tea Tree Gully (44) ⚠️ | Tea Tree Gully › Modbury Heights | 1 |
| Parc de Tea Tree Gully (47) ⚠️ | Tea Tree Gully › Valley View | 1 |
| Parc de Port Adelaide Enfield (25) ⚠️ | Port Adelaide Enfield › Valley View | 1 |
| Parc de Tea Tree Gully (48) ⚠️ | Tea Tree Gully › Gilles Plains | 1 |
| Parc de Salisbury (45) ⚠️ | Salisbury › Walkley Heights | 1 |
| Parc de Salisbury (46) ⚠️ | Salisbury › Walkley Heights | 1 |
| Parc de Tea Tree Gully (49) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Parc de Tea Tree Gully (52) ⚠️ | Tea Tree Gully › Modbury | 1 |
| Parc de Tea Tree Gully (53) ⚠️ | Tea Tree Gully › Hope Valley | 1 |
| Parc de Salisbury (49) ⚠️ | Salisbury › Gulfview Heights | 1 |
| Nagle Reserve ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Fairview Park Reserve ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Parc de Tea Tree Gully (65) ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Parc de Tea Tree Gully (67) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Pedare Village Reserve ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Texas Reserve ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Modbury Vista Soccer Club ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Parc de Tea Tree Gully (71) ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Red Wattle Reserve ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Parc de Tea Tree Gully (84) ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Parc de Tea Tree Gully (85) ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Stonehenge Reserve ⚠️ | Adelaide Hills › Stirling | 1 |
| Bois de City of Adelaide (7) ⚠️ | City of Adelaide › North Adelaide | 1 |
| Mistletoe Park / Tainmuntilla (Park 11) ⚠️ | City of Adelaide › North Adelaide | 1 |
| Pauls Drive Reserve and Playground ⚠️ | Port Adelaide Enfield › Valley View | 1 |
| Parc de Marion (41) ⚠️ | Marion › Morphettville | 1 |
| Henry Martin Reserve ⚠️ | Campbelltown › Rostrevor | 1 |
| Launers reserve ⚠️ | Campbelltown › Rostrevor | 1 |
| Parc de Salisbury (53) ⚠️ | Salisbury › Salisbury Downs | 1 |
| Parc de Onkaparinga (97) ⚠️ | Onkaparinga › Coromandel Valley | 1 |
| Parc de Salisbury (54) ⚠️ | Salisbury › Pooraka | 1 |
| The Gums ⚠️ | Campbelltown › Tranmere | 1 |
| Parc de Salisbury (56) ⚠️ | Salisbury › Burton | 1 |
| Forêt de Onkaparinga (87) ⚠️ | Onkaparinga › McLaren Flat | 1 |
| Bois de Adelaide Hills (83) ⚠️ | Adelaide Hills › Verdun | 1 |
| Zephyr Reserve ⚠️ | Tea Tree Gully › Surrey Downs | 1 |
| Shannon Reserve ⚠️ | Tea Tree Gully › Banksia Park | 1 |
| Bois de Adelaide Hills (87) ⚠️ | Adelaide Hills › Balhannah | 1 |
| Parc de Tea Tree Gully (93) ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Tarni Reserve ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Birkdale Reserve (2) ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Mowbray Reserve ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Parc de Tea Tree Gully (95) ⚠️ | Tea Tree Gully › Tea Tree Gully | 1 |
| Cronulla Reserve ⚠️ | Tea Tree Gully › Redwood Park | 1 |
| Marsha Reserve ⚠️ | Tea Tree Gully › Banksia Park | 1 |
| Taworri Reserve ⚠️ | Tea Tree Gully › Fairview Park | 1 |
| Parc de Tea Tree Gully (100) ⚠️ | Tea Tree Gully › St Agnes | 1 |
| Codd Street Reserve ⚠️ | Salisbury › Para Hills West | 1 |
| Cross Keys BMX Track ⚠️ | Salisbury › Pooraka | 1 |
| Glasgow Street Reserve ⚠️ | Onkaparinga › Christie Downs | 1 |
| Lance Hawke Park ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Clare Avenue Reserve ⚠️ | Marion › Sheidow Park | 1 |
| Parc de Marion (46) ⚠️ | Marion › Trott Park | 1 |
| Prettejohn Reserve - Lower ⚠️ | Salisbury › Para Hills | 1 |
| Parc de Port Adelaide Enfield (34) ⚠️ | Port Adelaide Enfield › Lightsview | 1 |
| Parc de Onkaparinga (101) ⚠️ | Onkaparinga › Reynella East | 1 |
| Parc de Onkaparinga (103) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (104) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Parc de Onkaparinga (105) ⚠️ | Onkaparinga › Old Reynella | 1 |
| Parc de Onkaparinga (112) ⚠️ | Onkaparinga › Christies Beach | 1 |
| Parc de Onkaparinga (113) ⚠️ | Onkaparinga › Christies Beach | 1 |
| Parc de Onkaparinga (114) ⚠️ | Onkaparinga › Christies Beach | 1 |
| Parc de Onkaparinga (119) ⚠️ | Onkaparinga › O'Sullivan Beach | 1 |
| Jubilee Park (2) ⚠️ | Onkaparinga › Port Noarlunga South | 1 |
| Parc de Onkaparinga (123) ⚠️ | Onkaparinga › Christie Downs | 1 |
| Bromley Green ⚠️ | Salisbury › Ingle Farm | 1 |
| Dalkieth Local Community Playground ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (130) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (131) ⚠️ | Onkaparinga › Christie Downs | 1 |
| Parc de Onkaparinga (134) ⚠️ | Onkaparinga › Christie Downs | 1 |
| Parc de Onkaparinga (136) ⚠️ | Onkaparinga › Noarlunga Centre | 1 |
| Parc de Onkaparinga (141) ⚠️ | Onkaparinga › Christie Downs | 1 |
| Parc de Onkaparinga (142) ⚠️ | Onkaparinga › Christie Downs | 1 |
| Parc de Onkaparinga (146) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| City of Onkaparinga Memorial Garden and War Memorial ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (152) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (154) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (157) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (158) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Parc de Onkaparinga (159) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Parc de Onkaparinga (162) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (164) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (170) ⚠️ | Onkaparinga › Huntfield Heights | 1 |
| Parc de Onkaparinga (172) ⚠️ | Onkaparinga › Huntfield Heights | 1 |
| Stillwell Park ⚠️ | Onkaparinga › Hackham | 1 |
| Parc de Onkaparinga (176) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (178) ⚠️ | Onkaparinga › Hackham West | 1 |
| Wandana Reserve ⚠️ | Port Adelaide Enfield › Gilles Plains | 1 |
| Parc de Port Adelaide Enfield (36) ⚠️ | Port Adelaide Enfield › Gilles Plains | 1 |
| Parc de Marion (47) ⚠️ | Marion › Hallett Cove | 1 |
| Heron Way Reserve ⚠️ | Marion › Hallett Cove | 1 |
| Kenton Avenue Reserve ⚠️ | Marion › Marion | 1 |
| Parc de Marion (49) ⚠️ | Marion › Trott Park | 1 |
| Klippel Ave Reserve ⚠️ | Marion › Trott Park | 1 |
| Elura Avenue Reserve ⚠️ | Marion › Sheidow Park | 1 |
| Warradale Park Tennis Club Inc ⚠️ | Marion › Warradale | 1 |
| Parc de Onkaparinga (186) ⚠️ | Onkaparinga › Reynella | 1 |
| Parc de Onkaparinga (187) ⚠️ | Onkaparinga › Reynella | 1 |
| Parc de Onkaparinga (189) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Marion (55) ⚠️ | Marion › Darlington | 1 |
| Parc de Marion (56) ⚠️ | Marion › Seacombe Heights | 1 |
| Parc de Onkaparinga (192) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (196) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (205) ⚠️ | Onkaparinga › Huntfield Heights | 1 |
| Chilcomb Reserve ⚠️ | Onkaparinga › Huntfield Heights | 1 |
| Earls Green ⚠️ | Onkaparinga › Onkaparinga Hills | 1 |
| Bakers Green ⚠️ | Onkaparinga › Onkaparinga Hills | 1 |
| Parc de Onkaparinga (228) ⚠️ | Onkaparinga › Reynella East | 1 |
| Parc de Onkaparinga (229) ⚠️ | Onkaparinga › Reynella East | 1 |
| Parc de Onkaparinga (230) ⚠️ | Onkaparinga › Reynella East | 1 |
| Parc de Onkaparinga (231) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Parc de Onkaparinga (232) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Parc de Onkaparinga (235) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Barton Drive Reserve ⚠️ | Marion › Trott Park | 1 |
| Parc de Onkaparinga (242) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Parc de Onkaparinga (244) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Ridgehaven Drive Playground ⚠️ | Mitcham › Bellevue Heights | 1 |
| Parc de Onkaparinga (247) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Mitcham (26) ⚠️ | Mitcham › Bellevue Heights | 1 |
| Parc de Onkaparinga (249) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Minkara Park (2) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Glenhuntly Drive Reserve ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Cormorant Drive Reserve ⚠️ | Marion › Hallett Cove | 1 |
| Parc de Campbelltown (3) ⚠️ | Campbelltown › Tranmere | 1 |
| Delhi Reserve ⚠️ | Port Adelaide Enfield › Hillcrest | 1 |
| Parc de Onkaparinga (252) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (253) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (254) ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Parc de Onkaparinga (258) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (260) ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Parc de Onkaparinga (262) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (263) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (265) ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Parc de Onkaparinga (266) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (268) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (271) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (272) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (274) ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Parc de Onkaparinga (281) ⚠️ | Onkaparinga › Aberfoyle Park | 1 |
| Parc de Onkaparinga (285) ⚠️ | Onkaparinga › Coromandel Valley | 1 |
| Forêt de Adelaide Hills (62) ⚠️ | Adelaide Hills › Verdun | 1 |
| Bois de Adelaide Hills (92) ⚠️ | Adelaide Hills › Woodside | 1 |
| Parc de Holdfast Bay (16) ⚠️ | Holdfast Bay › Hove | 1 |
| Bois de Adelaide Hills (94) ⚠️ | Adelaide Hills › Heathfield | 1 |
| Forêt de Adelaide Hills (63) ⚠️ | Adelaide Hills › Heathfield | 1 |
| Parc de Marion (62) ⚠️ | Marion › Seacombe Heights | 1 |
| Curtis Stebonheath Wetlands ⚠️ | Playford › Munno Para | 1 |
| Parc de Campbelltown (4) ⚠️ | Campbelltown › Paradise | 1 |
| Parc de Campbelltown (5) ⚠️ | Campbelltown › Paradise | 1 |
| Parc de Holdfast Bay (20) ⚠️ | Holdfast Bay › Glenelg North | 1 |
| Oakleigh Road Reserve ⚠️ | Marion › Marion | 1 |
| Parc de Playford (22) ⚠️ | Playford › Smithfield | 1 |
| Frome Park ⚠️ | City of Adelaide › Adelaide | 1 |
| Rosedale Avenue Reserve ⚠️ | Marion › Morphettville | 1 |
| Marion Community House ⚠️ | Marion › Warradale | 1 |
| Parc de Onkaparinga (296) ⚠️ | Onkaparinga › Coromandel Valley | 1 |
| Greenslade Boulevard Reserve ⚠️ | Gawler › Evanston South | 1 |
| Parc de Mitcham (29) ⚠️ | Mitcham › Craigburn Farm | 1 |
| Parc de Mitcham (31) ⚠️ | Mitcham › Craigburn Farm | 1 |
| Parc de Adelaide Hills (9) ⚠️ | Adelaide Hills › Balhannah | 1 |
| Parc de Onkaparinga (304) ⚠️ | Onkaparinga › Morphett Vale | 1 |
| Parc de Onkaparinga (307) ⚠️ | Onkaparinga › Seaford Meadows | 1 |
| Parc de Onkaparinga (311) ⚠️ | Onkaparinga › Seaford Meadows | 1 |
| Seneca Court Reserve ⚠️ | Campbelltown › Athelstone | 1 |
| Big Slide Park ⚠️ | Mitcham › Craigburn Farm | 1 |
| Woodville APEX Playground ⚠️ | Charles Sturt › Findon | 1 |
| Bois de Adelaide Hills (98) ⚠️ | Adelaide Hills › Ashton | 1 |
| Bois de Adelaide Hills (99) ⚠️ | Adelaide Hills › Summertown | 1 |
| Nurrutti Reserve-National Trust ⚠️ | Adelaide Hills › Mylor | 1 |
| Unnamed (No.HA1237) Heritage Agreement ⚠️ | Burnside › Leawood Gardens | 1 |
| Glenwood Reserve ⚠️ | Charles Sturt › Kidman Park | 1 |
| Shelley Reserve ⚠️ | Charles Sturt › Fulham Gardens | 1 |
| Parkway Reserve ⚠️ | Charles Sturt › Fulham Gardens | 1 |
| Whitmore Square ⚠️ | City of Adelaide › Adelaide | 1 |
| Parc de Tea Tree Gully (102) ⚠️ | Tea Tree Gully › Dernancourt | 1 |
| Butler Reserve (2) ⚠️ | Tea Tree Gully › Banksia Park | 1 |
| Mac's Flat ⚠️ | Mitcham › Blackwood | 1 |
| Forêt de Adelaide Hills (65) ⚠️ | Adelaide Hills › Lenswood | 1 |
| MacMahon Reserve ⚠️ | Tea Tree Gully › St Agnes | 1 |
| Parc de Playford (23) ⚠️ | Playford › Andrews Farm | 1 |
| Parc de Playford (25) ⚠️ | Playford › Blakeview | 1 |
| Parc de Playford (26) ⚠️ | Playford › Blakeview | 1 |
| Parc de Charles Sturt (42) ⚠️ | Charles Sturt › Croydon | 1 |
| Stowe Green Reserve ⚠️ | Salisbury › Salisbury North | 1 |
| Montacute Common ⚠️ | Adelaide Hills › Montacute | 1 |
| Bois de Adelaide Hills (104) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Bois de Adelaide Hills (107) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Bois de Adelaide Hills (110) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Bois de Adelaide Hills (112) ⚠️ | Adelaide Hills › Birdwood | 1 |
| Bois de Adelaide Hills (120) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Bois de Adelaide Hills (126) ⚠️ | Adelaide Hills › Lobethal | 1 |
| Bois de Adelaide Hills (127) ⚠️ | Adelaide Hills › Lobethal | 1 |
| Bois de Adelaide Hills (128) ⚠️ | Adelaide Hills › Lobethal | 1 |
| Bois de Adelaide Hills (146) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Bois de Adelaide Hills (163) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Bois de Adelaide Hills (167) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Bois de Adelaide Hills (170) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Coleman Parade Park ⚠️ | Gawler › Evanston Park | 1 |
| Elliston Reserve ⚠️ | Tea Tree Gully › Highbury | 1 |
| Murray Park Oval ⚠️ | Campbelltown › Magill | 1 |
| Carmac Reserve ⚠️ | Adelaide Hills › Balhannah | 1 |
| Meath Avenue Reserve ⚠️ | Campbelltown › Athelstone | 1 |
| Parc de Campbelltown (11) ⚠️ | Campbelltown › Hectorville | 1 |
| Parc de Campbelltown (13) ⚠️ | Campbelltown › Campbelltown | 1 |
| Bois de Burnside (4) ⚠️ | Burnside › Wattle Park | 1 |
| Forêt de Adelaide Hills (70) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Forêt de Adelaide Hills (73) ⚠️ | Adelaide Hills › Gumeracha | 1 |
| Parc de Port Adelaide Enfield (44) ⚠️ | Port Adelaide Enfield › Enfield | 1 |
| Bois de Adelaide Hills (176) ⚠️ | Adelaide Hills › Forest Range | 1 |
| Parc de Port Adelaide Enfield (45) ⚠️ | Port Adelaide Enfield › Windsor Gardens | 1 |
| Klemzig Recreation Reserve ⚠️ | Port Adelaide Enfield › Klemzig | 1 |
| Parc de Salisbury (66) ⚠️ | Salisbury › Burton | 1 |
| Forêt de Adelaide Hills (76) ⚠️ | Adelaide Hills › Mount Torrens | 1 |
| Parc de Onkaparinga (312) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Parc de Tea Tree Gully (104) ⚠️ | Tea Tree Gully › Ridgehaven | 1 |
| Fourth Creek Reserve (2) ⚠️ | Campbelltown › Rostrevor | 1 |
| Rostrevor Oval ⚠️ | Adelaide Hills › Woodforde | 1 |
| Campbelltown Re-Vegitation Community Reserve ⚠️ | Campbelltown › Campbelltown | 1 |
| Oakdale Reserve ⚠️ | Campbelltown › Newton | 1 |
| Bois de Adelaide Hills (184) ⚠️ | Adelaide Hills › Ashton | 1 |
| Parc de Playford (29) ⚠️ | Playford › Virginia | 1 |
| Stanley Street Reserve ⚠️ | Marion › Glengowrie | 1 |
| Bois de Adelaide Hills (198) ⚠️ | Adelaide Hills › Ashton | 1 |
| Bois de Adelaide Hills (199) ⚠️ | Adelaide Hills › Ashton | 1 |
| Bois de Adelaide Hills (201) ⚠️ | Adelaide Hills › Basket Range | 1 |
| Ilberry Green ⚠️ | Salisbury › Valley View | 1 |
| Henry Codd Reserve ⚠️ | Unley › Parkside | 1 |
| Lahore Playground ⚠️ | Onkaparinga › Seaford Meadows | 1 |
| Bois de Unley (6) ⚠️ | Unley › Goodwood | 1 |
| Bois de Marion ⚠️ | Marion › Hallett Cove | 1 |
| Bois de City of Adelaide (13) ⚠️ | City of Adelaide › Adelaide | 1 |
| Lukin Avenue Reserve ⚠️ | Salisbury › Paralowie | 1 |
| Parc de Adelaide Hills (12) ⚠️ | Adelaide Hills › Stirling | 1 |
| Parc de Burnside (4) ⚠️ | Burnside › Glenside | 1 |
| Parc de Port Adelaide Enfield (54) ⚠️ | Port Adelaide Enfield › North Haven | 1 |
| Ash Avenue Reserve ⚠️ | Marion › Tonsley | 1 |
| Bois de Playford (16) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (35) ⚠️ | Playford › Virginia | 1 |
| Parc de Playford (37) ⚠️ | Playford › Munno Para | 1 |
| Bois de Mitcham (12) ⚠️ | Mitcham › Springfield | 1 |
| Parc de Onkaparinga (331) ⚠️ | Onkaparinga › McLaren Vale | 1 |
| Parc de Playford (39) ⚠️ | Playford › Elizabeth Grove | 1 |
| Parc de Playford (41) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (45) ⚠️ | Playford › Munno Para West | 1 |
| Parc de Salisbury (87) ⚠️ | Salisbury › Mawson Lakes | 1 |
| Parc de Playford (53) ⚠️ | Playford › Davoren Park | 1 |
| Parc de Port Adelaide Enfield (63) ⚠️ | Port Adelaide Enfield › Enfield | 1 |
| Parc de Playford (56) ⚠️ | Playford › Andrews Farm | 1 |
| Paquita Park ⚠️ | Salisbury › Mawson Lakes | 1 |
| Parc de Gawler (11) ⚠️ | Gawler › Gawler East | 1 |
| Parc de Onkaparinga (340) ⚠️ | Onkaparinga › Old Reynella | 1 |
| Bois de Onkaparinga (76) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Bois de Onkaparinga (81) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Bois de Onkaparinga (82) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Bois de Onkaparinga (83) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Bois de Adelaide Hills (212) ⚠️ | Adelaide Hills › Kersbrook | 1 |
| Bois de Onkaparinga (85) ⚠️ | Onkaparinga › Happy Valley | 1 |
| Kenny Park ⚠️ | Mitcham › Eden Hills | 1 |
| Cordoba Avenue Reserve ⚠️ | Salisbury › Gulfview Heights | 1 |
| Parc de Onkaparinga (342) ⚠️ | Onkaparinga › Flagstaff Hill | 1 |
| Parc de Gawler (12) ⚠️ | Gawler › Evanston Park | 1 |
| Parc de Gawler (13) ⚠️ | Gawler › Evanston South | 1 |
| Tingara Park ⚠️ | Gawler › Evanston Park | 1 |
| Parc de Playford (66) ⚠️ | Playford › Elizabeth Park | 1 |
| Parc de Port Adelaide Enfield (71) ⚠️ | Port Adelaide Enfield › Enfield | 1 |
| Parc de Port Adelaide Enfield (74) ⚠️ | Port Adelaide Enfield › Hillcrest | 1 |
| Parc de Salisbury (108) ⚠️ | Salisbury › Gulfview Heights | 1 |
| Parc de Port Adelaide Enfield (77) ⚠️ | Port Adelaide Enfield › Gilles Plains | 1 |
| Bois de Onkaparinga (90) ⚠️ | Onkaparinga › Seaford Rise | 1 |
| Parc de Tea Tree Gully (111) ⚠️ | Tea Tree Gully › Dernancourt | 1 |
| Allenby Gardens Reserve ⚠️ | Charles Sturt › Allenby Gardens | 1 |
| Parc de Port Adelaide Enfield (82) ⚠️ | Port Adelaide Enfield › Croydon Park | 1 |
| Parc de Norwood Payneham & St Peters (25) ⚠️ | Norwood Payneham & St Peters › College Park | 1 |
| Parc de Charles Sturt (61) ⚠️ | Charles Sturt › Fulham Gardens | 1 |
| Parc de Salisbury (116) ⚠️ | Salisbury › Parafield Gardens | 1 |
| Parc de Port Adelaide Enfield (89) ⚠️ | Port Adelaide Enfield › Angle Park | 1 |
| Parc de Tea Tree Gully (112) ⚠️ | Tea Tree Gully › Highbury | 1 |
| Parc de Tea Tree Gully (114) ⚠️ | Tea Tree Gully › Highbury | 1 |
| Drainage North Reserve ⚠️ | Charles Sturt › Grange | 1 |
| Drainage South Reserve ⚠️ | Charles Sturt › Grange | 1 |
| Parc de Port Adelaide Enfield (91) ⚠️ | Port Adelaide Enfield › Gilles Plains | 1 |
| Bois de Burnside (8) ⚠️ | Burnside › Beaumont | 1 |
| Parc de Tea Tree Gully (125) ⚠️ | Tea Tree Gully › Hope Valley | 1 |
| Parc de Tea Tree Gully (127) ⚠️ | Tea Tree Gully › Highbury | 1 |
| Parc de Salisbury (124) ⚠️ | Salisbury › Paralowie | 1 |
| Bolivia Crescent Reserve ⚠️ | Salisbury › Paralowie | 1 |
| Parc de Campbelltown (25) ⚠️ | Campbelltown › Campbelltown | 1 |
| AGH Cox Reserve ⚠️ | Salisbury › Parafield Gardens | 1 |
| Lake Windemere Reserve ⚠️ | Salisbury › Salisbury North | 1 |
| Parc de Tea Tree Gully (130) ⚠️ | Tea Tree Gully › Holden Hill | 1 |
| Declivity Reserve ⚠️ | Tea Tree Gully › Highbury | 1 |
| Parc de Tea Tree Gully (131) ⚠️ | Tea Tree Gully › Highbury | 1 |
| Parc de Salisbury (135) ⚠️ | Salisbury › Parafield Gardens | 1 |
| Parc de Salisbury (140) ⚠️ | Salisbury › Ingle Farm | 1 |
| Parc de Salisbury (141) ⚠️ | Salisbury › Salisbury | 1 |
| Parc de Tea Tree Gully (144) ⚠️ | Tea Tree Gully › Wynn Vale | 1 |
| Parc de Playford (98) ⚠️ | Playford › Elizabeth Park | 1 |
| Parc de Charles Sturt (78) ⚠️ | Charles Sturt › St Clair | 1 |
| Parc de Onkaparinga (357) ⚠️ | Onkaparinga › Seaford Rise | 1 |
| Elder Drive Reserve ⚠️ | Salisbury › Mawson Lakes | 1 |
| Bois de Adelaide Hills (226) ⚠️ | Adelaide Hills › Kenton Valley | 1 |
| Parc de Salisbury (145) ⚠️ | Salisbury › Burton | 1 |
| Parc de Salisbury (146) ⚠️ | Salisbury › Parafield Gardens | 1 |
| Parc de Salisbury (149) ⚠️ | Salisbury › Burton | 1 |
| Parc de Salisbury (150) ⚠️ | Salisbury › Salisbury North | 1 |
| Padulesi Park ⚠️ | Campbelltown › Athelstone | 1 |
| Parc de Onkaparinga (359) ⚠️ | Onkaparinga › Woodcroft | 1 |
| Parc de Playford (103) ⚠️ | Playford › Craigmore | 1 |
| Kadli Wirra ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Parc de Onkaparinga (363) ⚠️ | Onkaparinga › Aldinga Beach | 1 |
| Olive Grove ⚠️ | Playford › Elizabeth Park | 1 |
| Bois de Playford (20) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (109) ⚠️ | Playford › Craigmore | 1 |
| Bois de Playford (22) ⚠️ | Playford › Elizabeth Park | 1 |
| Parc de Salisbury (157) ⚠️ | Salisbury › Paralowie | 1 |
| Bois de Playford (24) ⚠️ | Playford › Craigmore | 1 |
| Perre Reserve ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (116) ⚠️ | Playford › Craigmore | 1 |
| Bois de Playford (29) ⚠️ | Playford › Elizabeth Downs | 1 |
| Bois de Playford (30) ⚠️ | Playford › Elizabeth Downs | 1 |
| Bois de Playford (31) ⚠️ | Playford › Elizabeth Downs | 1 |
| Parc de Playford (118) ⚠️ | Playford › Elizabeth Downs | 1 |
| Parc de Playford (119) ⚠️ | Playford › Elizabeth Downs | 1 |
| Parc de Playford (121) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (122) ⚠️ | Playford › Elizabeth East | 1 |
| Wellington Square ⚠️ | City of Adelaide › North Adelaide | 1 |
| Parc de Salisbury (158) ⚠️ | Salisbury › Valley View | 1 |
| Parc de Playford (129) ⚠️ | Playford › Elizabeth Vale | 1 |
| Forde Street Reserve ⚠️ | Playford › Davoren Park | 1 |
| Jo Gapper Reserve ⚠️ | Playford › Hillbank | 1 |
| Creaser Park ⚠️ | Salisbury › Parafield Gardens | 1 |
| McQueen Court Reserve ⚠️ | Salisbury › Paralowie | 1 |
| Venturi Reserve ⚠️ | Salisbury › Paralowie | 1 |
| Parc de Port Adelaide Enfield (102) ⚠️ | Port Adelaide Enfield › Clearview | 1 |
| Parc de Salisbury (163) ⚠️ | Salisbury › Paralowie | 1 |
| Anne Wright JP Reserve ⚠️ | Playford › Davoren Park | 1 |
| Parc de Norwood Payneham & St Peters (28) ⚠️ | Norwood Payneham & St Peters › Marden | 1 |
| Parc de Tea Tree Gully (152) ⚠️ | Tea Tree Gully › Modbury Heights | 1 |
| Parc de Salisbury (167) ⚠️ | Salisbury › Gulfview Heights | 1 |
| Parc de Campbelltown (34) ⚠️ | Campbelltown › Magill | 1 |
| Social Sciences North ⚠️ | Mitcham › Bedford Park | 1 |
| Parc de Salisbury (169) ⚠️ | Salisbury › Salisbury | 1 |
| Bois de City of Adelaide (17) ⚠️ | City of Adelaide › North Adelaide | 1 |
| The Olive Groves / Kuntingga (Park 7) ⚠️ | City of Adelaide › North Adelaide | 1 |
| Parc de Playford (137) ⚠️ | Playford › One Tree Hill | 1 |
| Parc de Playford (138) ⚠️ | Playford › One Tree Hill | 1 |
| Bois de Playford (37) ⚠️ | Playford › Elizabeth Park | 1 |
| Parc de Playford (140) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (142) ⚠️ | Playford › Blakeview | 1 |
| Parc de Playford (143) ⚠️ | Playford › Blakeview | 1 |
| Munno Para Wetlands ⚠️ | Playford › Munno Para | 1 |
| Bois de Playford (39) ⚠️ | Playford › Craigmore | 1 |
| Parc de Playford (144) ⚠️ | Playford › Blakeview | 1 |
| Parc de Salisbury (170) ⚠️ | Salisbury › Parafield Gardens | 1 |
| Silcock Reserve ⚠️ | Tea Tree Gully › Greenwith | 1 |
| Parc de Tea Tree Gully (156) ⚠️ | Tea Tree Gully › Golden Grove | 1 |
| Parc de Playford (157) ⚠️ | Playford › Craigmore | 1 |
| Bois de Campbelltown (2) ⚠️ | Campbelltown › Campbelltown | 1 |

1 838 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 2894 parc(s) hors de la fenêtre 10–125 cellules (2881 trop petit(s), 13 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 614 |
| airport | 417 |
| prison | 7 |
| **Total déclaré** | **1 038** |
| dont dans une zone de ce territoire | 968 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Salisbury | 608 |
| Edinburgh | 444 |
| Adelaide Airport | 190 |
| West Torrens | 190 |
| Parafield | 136 |
| Playford | 73 |
| Woodside | 53 |
| Adelaide Hills | 53 |
| Penfield | 41 |
| St Kilda | 40 |
| Onkaparinga | 22 |
| Smithfield | 15 |
| Aldinga | 12 |
| Seaford Meadows | 10 |
| Port Adelaide Enfield | 10 |
| Oaklands Park | 7 |
| Marion | 7 |
| Northfield | 7 |
| Keswick | 5 |
| Unley | 5 |
| Mawson Lakes | 5 |
| Greenacres | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
