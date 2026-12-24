# Guipuscoa

Pack `es-gipuzkoa` · version 1.1.0 · grille 200 m · Espagne › Pays basque

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 92 723 |
| dont restreintes (aéroport, militaire, prison) | 188 |
| dont sans chemin (aucune voie à moins de 60 m) | 2 383 |
| dont en forêt, sans chemin non plus | 9 738 |
| dont traversées par un cours d'eau, sans chemin non plus | 327 |
| Cellules retirées par le masque d'eau | 334 |
| Villes | 92 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 4 303 |
| Repères pratiques | 9 055 |
| Lignes de transport en commun | 168 |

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

## Villes (92)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Oñati | 5 030 | 2 | 5 028 | 0 | **5 028** | 64 (1 %) | 118 |
| Bergara | 3 549 | 5 | 3 544 | 0 | **3 544** | 60 (2 %) | 55 |
| Azpeitia | 3 265 | 10 | 3 255 | 0 | **3 255** | 142 (4 %) | 86 |
| Donostia / San Sebastián | 2 863 | 16 | 2 847 | 11 | **2 836** | 18 (1 %) | 446 |
| Oiartzun | 2 814 | 11 | 2 803 | 0 | **2 803** | 28 (1 %) | 226 |
| Ataun | 2 730 | 0 | 2 730 | 0 | **2 730** | 54 (2 %) | 38 |
| Aia | 2 591 | 1 | 2 590 | 0 | **2 590** | 70 (3 %) | 189 |
| Azkoitia | 2 571 | 0 | 2 571 | 0 | **2 571** | 81 (3 %) | 42 |
| Deba | 2 378 | 10 | 2 368 | 0 | **2 368** | 148 (6 %) | 114 |
| Berastegi | 2 154 | 0 | 2 154 | 0 | **2 154** | 55 (3 %) | 26 |
| Zestoa | 2 067 | 1 | 2 066 | 0 | **2 066** | 98 (5 %) | 49 |
| Legazpi | 1 965 | 7 | 1 958 | 0 | **1 958** | 37 (2 %) | 49 |
| Irun | 1 974 | 27 | 1 947 | 0 | **1 947** | 27 (1 %) | 221 |
| Eskoriatza | 1 882 | 0 | 1 882 | 0 | **1 882** | 73 (4 %) | 84 |
| Hernani | 1 870 | 1 | 1 869 | 0 | **1 869** | 16 (1 %) | 80 |
| Elgoibar | 1 846 | 12 | 1 834 | 0 | **1 834** | 21 (1 %) | 57 |
| Tolosa | 1 738 | 5 | 1 733 | 0 | **1 733** | 60 (3 %) | 41 |
| Zegama | 1 627 | 0 | 1 627 | 0 | **1 627** | 25 (2 %) | 12 |
| Enirio-Aralarko Mankomunitatea | 1 579 | 9 | 1 570 | 0 | **1 570** | 233 (15 %) | 41 |
| Errezil | 1 528 | 0 | 1 528 | 0 | **1 528** | 65 (4 %) | 46 |
| Gipuzkoa eta Arabako Partzuergo Orokorra | 1 496 | 4 | 1 492 | 0 | **1 492** | 44 (3 %) | 12 |
| Errenteria | 1 516 | 33 | 1 483 | 0 | **1 483** | 5 (0 %) | 112 |
| Arrasate / Mondragón | 1 439 | 0 | 1 439 | 0 | **1 439** | 8 (1 %) | 46 |
| Beasain | 1 407 | 6 | 1 401 | 0 | **1 401** | 29 (2 %) | 13 |
| Hondarribia | 1 403 | 11 | 1 392 | 14 | **1 378** | 43 (3 %) | 155 |
| Idiazabal | 1 376 | 0 | 1 376 | 0 | **1 376** | 33 (2 %) | 12 |
| Aretxabaleta | 1 367 | 37 | 1 330 | 0 | **1 330** | 44 (3 %) | 34 |
| Mutriku | 1 313 | 6 | 1 307 | 0 | **1 307** | 52 (4 %) | 110 |
| Antzuola | 1 298 | 0 | 1 298 | 0 | **1 298** | 14 (1 %) | 51 |
| Andoain | 1 281 | 11 | 1 270 | 0 | **1 270** | 27 (2 %) | 89 |
| Mendaro | 1 197 | 7 | 1 190 | 0 | **1 190** | 46 (4 %) | 85 |
| Usurbil | 1 208 | 23 | 1 185 | 0 | **1 185** | 7 (1 %) | 73 |
| Elduain | 1 169 | 1 | 1 168 | 0 | **1 168** | 80 (7 %) | 8 |
| Eibar | 1 156 | 0 | 1 156 | 0 | **1 156** | 10 (1 %) | 62 |
| Urnieta | 1 053 | 0 | 1 053 | 0 | **1 053** | 12 (1 %) | 17 |
| Ezkio-Itsaso | 996 | 0 | 996 | 0 | **996** | 9 (1 %) | 13 |
| Amezketa | 966 | 0 | 966 | 0 | **966** | 29 (3 %) | 13 |
| Zumarraga | 862 | 0 | 862 | 0 | **862** | 13 (2 %) | 32 |
| Elgeta | 825 | 3 | 822 | 0 | **822** | 12 (1 %) | 8 |
| Villabona | 825 | 3 | 822 | 0 | **822** | 9 (1 %) | 16 |
| Asteasu | 790 | 0 | 790 | 0 | **790** | 25 (3 %) | 130 |
| Zaldibia | 784 | 0 | 784 | 0 | **784** | 26 (3 %) | 13 |
| Beizama | 776 | 11 | 765 | 0 | **765** | 41 (5 %) | 3 |
| Zizurkil | 750 | 1 | 749 | 0 | **749** | 13 (2 %) | 106 |
| Gabiria | 699 | 1 | 698 | 0 | **698** | 14 (2 %) | 7 |
| Leintz-Gatzaga | 688 | 0 | 688 | 0 | **688** | 1 (0 %) | 16 |
| Zarautz | 681 | 1 | 680 | 0 | **680** | 19 (3 %) | 67 |
| Soraluze-Placencia de las Armas | 667 | 4 | 663 | 0 | **663** | 39 (6 %) | 9 |
| Bidania-Goiatz | 629 | 0 | 629 | 0 | **629** | 16 (3 %) | 2 |
| Albiztur | 616 | 0 | 616 | 0 | **616** | 27 (4 %) | 10 |
| Lizartza | 568 | 0 | 568 | 0 | **568** | 12 (2 %) | 7 |
| Astigarraga | 564 | 0 | 564 | 0 | **564** | 1 (0 %) | 76 |
| Alkiza | 559 | 0 | 559 | 0 | **559** | 15 (3 %) | 11 |
| Abaltzisketa | 543 | 0 | 543 | 0 | **543** | 19 (3 %) | 5 |
| Pasaia | 540 | 1 | 539 | 159 | **380** | 26 (7 %) | 31 |
| Lazkao | 538 | 0 | 538 | 0 | **538** | 9 (2 %) | 12 |
| Getaria | 520 | 0 | 520 | 0 | **520** | 5 (1 %) | 243 |
| Zumaia | 519 | 9 | 510 | 0 | **510** | 11 (2 %) | 269 |
| Zerain | 473 | 0 | 473 | 0 | **473** | 11 (2 %) | 3 |
| Altzo | 459 | 0 | 459 | 0 | **459** | 16 (3 %) | 9 |
| Orio | 470 | 21 | 449 | 0 | **449** | 24 (5 %) | 5 |
| Gaztelu | 441 | 0 | 441 | 0 | **441** | 3 (1 %) | 1 |
| Segura | 434 | 0 | 434 | 0 | **434** | 1 (0 %) | 4 |
| Itsasondo | 419 | 0 | 419 | 0 | **419** | 13 (3 %) | 1 |
| Lezo | 408 | 0 | 408 | 4 | **404** | 4 (1 %) | 43 |
| Mutiloa | 408 | 1 | 407 | 0 | **407** | 7 (2 %) | 5 |
| Legorreta | 406 | 0 | 406 | 0 | **406** |  |  |
| Urretxu | 362 | 0 | 362 | 0 | **362** | 5 (1 %) | 58 |
| Alegia | 361 | 0 | 361 | 0 | **361** | 13 (4 %) | 6 |
| Aduna | 327 | 3 | 324 | 0 | **324** | 1 (0 %) | 51 |
| Olaberria | 321 | 0 | 321 | 0 | **321** | 4 (1 %) | 3 |
| Ormaiztegi | 316 | 0 | 316 | 0 | **316** |  | 2 |
| Aizarnazabal | 308 | 1 | 307 | 0 | **307** | 4 (1 %) | 10 |
| Orendain | 298 | 6 | 292 | 0 | **292** | 6 (2 %) | 1 |
| Lasarte-Oria | 287 | 3 | 284 | 0 | **284** | 11 (4 %) | 35 |
| Larraul | 280 | 0 | 280 | 0 | **280** |  | 14 |
| Orexa | 277 | 0 | 277 | 0 | **277** | 1 (0 %) | 2 |
| Gaintza | 276 | 0 | 276 | 0 | **276** | 13 (5 %) | 2 |
| Ordizia | 264 | 0 | 264 | 0 | **264** | 7 (3 %) | 6 |
| Ibarra | 239 | 0 | 239 | 0 | **239** | 4 (2 %) | 3 |
| Gipuzkoako Partzuergo Txikia | 227 | 0 | 227 | 0 | **227** | 3 (1 %) | 5 |
| Hernialde | 199 | 0 | 199 | 0 | **199** | 8 (4 %) | 1 |
| Anoeta | 192 | 0 | 192 | 0 | **192** |  | 1 |
| Leaburu | 164 | 0 | 164 | 0 | **164** | 1 (1 %) | 4 |
| Belauntza | 155 | 0 | 155 | 0 | **155** | 1 (1 %) |  |
| Berrobi | 143 | 0 | 143 | 0 | **143** | 1 (1 %) |  |
| Irura | 141 | 0 | 141 | 0 | **141** |  | 3 |
| Baliarrain | 128 | 9 | 119 | 0 | **119** | 1 (1 %) | 1 |
| Altzaga | 115 | 0 | 115 | 0 | **115** |  | 2 |
| Ikaztegieta | 91 | 0 | 91 | 0 | **91** |  | 1 |
| Arama | 64 | 0 | 64 | 0 | **64** |  | 2 |
| Alegiako mugak | 6 | 0 | 6 | 0 | **6** |  |  |

## Parcs (4303)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Beasain (9) ⚠️ | Beasain | 2 706 |
| Forêt de Oñati (86) ⚠️ | Oñati | 1 354 |
| Forêt de Hernani (39) ⚠️ | Hernani | 1 124 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (11) ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 1 066 |
| Forêt de Elgoibar (47) ⚠️ | Elgoibar | 935 |
| Forêt de Azpeitia (38) ⚠️ | Azpeitia | 932 |
| Forêt de Elgeta (6) ⚠️ | Elgeta | 766 |
| Forêt de Bergara (45) ⚠️ | Bergara | 760 |
| Forêt de Antzuola (35) ⚠️ | Antzuola | 754 |
| Forêt de Legazpi (17) ⚠️ | Legazpi | 752 |
| Forêt de Legazpi (14) ⚠️ | Legazpi | 724 |
| Forêt de Oñati (3) ⚠️ | Oñati | 690 |
| Forêt de Lizartza (2) ⚠️ | Lizartza | 663 |
| Forêt de Azpeitia (39) ⚠️ | Azpeitia | 560 |
| Forêt de Mutriku (9) ⚠️ | Mutriku | 505 |
| Forêt de Beizama ⚠️ | Beizama | 465 |
| Forêt de Errenteria (2) ⚠️ | Errenteria | 459 |
| Forêt de Ataun (31) ⚠️ | Ataun | 458 |
| Forêt de Berastegi (20) ⚠️ | Berastegi | 452 |
| Forêt de Oñati (89) ⚠️ | Oñati | 451 |
| Forêt de Oñati (88) ⚠️ | Oñati | 438 |
| Forêt de Zestoa (27) ⚠️ | Zestoa | 434 |
| Forêt de Mendaro ⚠️ | Mendaro | 405 |
| Forêt de Ezkio-Itsaso (8) ⚠️ | Ezkio-Itsaso | 404 |
| Forêt de Bergara (9) ⚠️ | Bergara | 394 |
| Forêt de Zestoa (26) ⚠️ | Zestoa | 392 |
| Forêt de Azkoitia (21) ⚠️ | Azkoitia | 391 |
| Forêt de Legazpi (18) ⚠️ | Legazpi | 387 |
| Forêt de Aretxabaleta ⚠️ | Aretxabaleta | 371 |
| Forêt de Azpeitia (24) ⚠️ | Azpeitia | 365 |
| Forêt de Alkiza ⚠️ | Alkiza | 362 |
| Forêt de Eskoriatza (52) ⚠️ | Eskoriatza | 355 |
| Forêt de Deba (105) ⚠️ | Mendaro | 350 |
| Forêt de Ataun (26) ⚠️ | Ataun | 347 |
| Forêt de Zegama (8) ⚠️ | Zegama | 324 |
| Forêt de Zegama (7) ⚠️ | Zegama | 311 |
| Forêt de Ataun (35) ⚠️ | Ataun | 299 |
| Forêt de Leintz-Gatzaga (12) ⚠️ | Leintz-Gatzaga | 284 |
| Forêt de Ataun (7) ⚠️ | Ataun | 267 |
| Forêt de Ormaiztegi ⚠️ | Ormaiztegi | 263 |
| Forêt de Zaldibia (2) ⚠️ | Zaldibia | 256 |
| Forêt de Berastegi (14) ⚠️ | Berastegi | 249 |
| Forêt de Zerain (2) ⚠️ | Zerain | 240 |
| Forêt de Villabona (6) ⚠️ | Villabona | 240 |
| Forêt de Oñati (93) ⚠️ | Oñati | 240 |
| Forêt de Deba (95) ⚠️ | Deba | 226 |
| Forêt de Amezketa (7) ⚠️ | Amezketa | 226 |
| Forêt de Bergara (20) ⚠️ | Bergara | 207 |
| Forêt de Andoain (81) ⚠️ | Andoain | 206 |
| Forêt de Azpeitia (11) ⚠️ | Azpeitia | 204 |
| Forêt de Aia (187) ⚠️ | Aia | 204 |
| Forêt de Zegama (6) ⚠️ | Zegama | 195 |
| Forêt de Andoain (82) ⚠️ | Andoain | 194 |
| Forêt de Gipuzkoako Partzuergo Txikia (5) ⚠️ | Gipuzkoako Partzuergo Txikia | 193 |
| Forêt de Oiartzun (128) ⚠️ | Oiartzun | 192 |
| Forêt de Eskoriatza (51) ⚠️ | Eskoriatza | 192 |
| Forêt de Urnieta (4) ⚠️ | Urnieta | 189 |
| Forêt de Arrasate / Mondragón ⚠️ | Arrasate / Mondragón | 188 |
| Forêt de Anoeta ⚠️ | Anoeta | 181 |
| Forêt de Oiartzun (126) ⚠️ | Oiartzun | 177 |
| Forêt de Oñati (97) ⚠️ | Oñati | 170 |
| Forêt de Hernani (19) ⚠️ | Hernani | 169 |
| Forêt de Segura (2) ⚠️ | Segura | 167 |
| Forêt de Oñati (102) ⚠️ | Oñati | 166 |
| Forêt de Ataun (11) ⚠️ | Ataun | 160 |
| Forêt de Hernani (20) ⚠️ | Hernani | 159 |
| Forêt de Ataun (33) ⚠️ | Ataun | 159 |
| Forêt de Amezketa (8) ⚠️ | Amezketa | 158 |
| Forêt de Ibarra ⚠️ | Ibarra | 152 |
| Forêt de Enirio-Aralarko Mankomunitatea (2) ⚠️ | Enirio-Aralarko Mankomunitatea | 151 |
| Forêt de Elgoibar (35) ⚠️ | Elgoibar | 146 |
| Forêt de Usurbil (6) ⚠️ | Usurbil | 143 |
| Forêt de Lazkao (5) ⚠️ | Lazkao | 142 |
| Forêt de Irun (95) ⚠️ | Irun | 138 |
| Forêt de Ormaiztegi (2) ⚠️ | Ormaiztegi | 132 |
| Forêt de Aia (13) ⚠️ | Aia | 131 |
| Forêt de Oiartzun (2) ⚠️ | Oiartzun | 130 |
| Forêt de Arrasate / Mondragón (8) ⚠️ | Arrasate / Mondragón | 130 |
| Forêt de Legazpi (15) ⚠️ | Legazpi | 128 |
| Forêt de Villabona (9) ⚠️ | Villabona | 126 |
| Forêt de Aia (184) ⚠️ | Aia | 126 |
| Forêt de Mutiloa (3) | Mutiloa | 125 |
| Forêt de Amezketa (5) | Amezketa | 125 |
| Forêt de Errezil (3) | Errezil | 123 |
| Forêt de Oiartzun (121) | Oiartzun | 122 |
| Forêt de Segura | Segura | 121 |
| Forêt de Soraluze-Placencia de las Armas (2) | Soraluze-Placencia de las Armas | 120 |
| Forêt de Donostia / San Sebastián (38) | Donostia / San Sebastián | 120 |
| Forêt de Ataun (24) | Ataun | 119 |
| Forêt de Enirio-Aralarko Mankomunitatea (27) | Enirio-Aralarko Mankomunitatea | 119 |
| Forêt de Zegama | Zegama | 118 |
| Forêt de Zestoa (4) | Zestoa | 118 |
| Forêt de Oñati (105) | Oñati | 117 |
| Forêt de Berastegi (23) | Berastegi | 117 |
| Forêt de Zestoa (28) | Zestoa | 117 |
| Forêt de Aia (15) | Aia | 113 |
| Forêt de Idiazabal (5) | Idiazabal | 113 |
| Forêt de Idiazabal | Idiazabal | 110 |
| Forêt de Hernani (23) | Urnieta | 110 |
| Forêt de Errenteria (38) | Errenteria | 110 |
| Forêt de Oñati (64) | Oñati | 109 |
| Larte | Elduain | 108 |
| Forêt de Elduain | Elduain | 106 |
| Forêt de Antzuola (11) | Antzuola | 106 |
| Forêt de Gaztelu | Gaztelu | 105 |
| Forêt de Arrasate / Mondragón (35) | Arrasate / Mondragón | 105 |
| Forêt de Eskoriatza (56) | Eskoriatza | 104 |
| Forêt de Antzuola (2) | Antzuola | 103 |
| Forêt de Donostia / San Sebastián (116) | Donostia / San Sebastián | 103 |
| Forêt de Azkoitia (28) | Azkoitia | 102 |
| Forêt de Azpeitia (3) | Azpeitia | 101 |
| Forêt de Irun (66) | Irun | 101 |
| Forêt de Irura (2) | Irura | 99 |
| Forêt de Tolosa (18) | Tolosa | 99 |
| Forêt de Eskoriatza (59) | Eskoriatza | 98 |
| Forêt de Usurbil (3) | Usurbil | 97 |
| Forêt de Astigarraga (9) | Astigarraga | 97 |
| Forêt de Eskoriatza (55) | Eskoriatza | 97 |
| Forêt de Elgoibar (43) | Elgoibar | 96 |
| Forêt de Antzuola (3) | Antzuola | 95 |
| Forêt de Errezil | Errezil | 95 |
| Forêt de Elduain (7) | Elduain | 95 |
| Forêt de Orexa (2) | Orexa | 95 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (10) | Gipuzkoa eta Arabako Partzuergo Orokorra | 94 |
| Forêt de Villabona (4) | Villabona | 91 |
| Forêt de Aretxabaleta (29) | Aretxabaleta | 90 |
| Forêt de Mutiloa | Mutiloa | 89 |
| Forêt de Eibar (7) | Eibar | 87 |
| Forêt de Aduna (12) | Aduna | 87 |
| Forêt de Azpeitia (20) | Azpeitia | 86 |
| Forêt de Mendaro (36) | Mendaro | 84 |
| Forêt de Olaberria (2) | Olaberria | 84 |
| Forêt de Gipuzkoako Partzuergo Txikia (4) | Gipuzkoako Partzuergo Txikia | 84 |
| Forêt de Oiartzun (135) | Oiartzun | 82 |
| Forêt de Bergara (12) | Bergara | 81 |
| Forêt de Bergara (13) | Bergara | 81 |
| Forêt de Tolosa (15) | Tolosa | 81 |
| Forêt de Zizurkil (25) | Zizurkil | 81 |
| Forêt de Idiazabal (10) | Idiazabal | 79 |
| Forêt de Errenteria (35) | Errenteria | 78 |
| Forêt de Zizurkil (10) | Zizurkil | 78 |
| Forêt de Eskoriatza (58) | Eskoriatza | 76 |
| Forêt de Deba (70) | Deba | 75 |
| Forêt de Aretxabaleta (22) | Aretxabaleta | 75 |
| Forêt de Berastegi (22) | Berastegi | 75 |
| Forêt de Hernani (24) | Hernani | 74 |
| Forêt de Lezo (22) | Lezo | 74 |
| Forêt de Aizarnazabal | Aizarnazabal | 73 |
| Forêt de Ataun (6) | Ataun | 73 |
| Forêt de Idiazabal (6) | Idiazabal | 73 |
| Forêt de Gabiria | Gabiria | 72 |
| Forêt de Eibar (38) | Eibar | 72 |
| Forêt de Errenteria (37) | Errenteria | 71 |
| Forêt de Beizama (2) | Beizama | 69 |
| Forêt de Ataun (8) | Ataun | 69 |
| Forêt de Ataun (4) | Ataun | 68 |
| Forêt de Aia (137) | Aia | 68 |
| Forêt de Arrasate / Mondragón (10) | Arrasate / Mondragón | 67 |
| Forêt de Hondarribia (48) | Hondarribia | 67 |
| Forêt de Zegama (3) | Zegama | 66 |
| Forêt de Usurbil (30) | Usurbil | 66 |
| Forêt de Ezkio-Itsaso (2) | Ezkio-Itsaso | 65 |
| Forêt de Abaltzisketa (3) | Abaltzisketa | 65 |
| Forêt de Elduain (5) | Elduain | 65 |
| Forêt de Tolosa (12) | Tolosa | 64 |
| Forêt de Errenteria (18) | Errenteria | 64 |
| Forêt de Mutriku (97) | Mutriku | 63 |
| Forêt de Eibar (36) | Eibar | 62 |
| Forêt de Elgoibar (14) | Elgoibar | 61 |
| Forêt de Zumarraga (4) | Zumarraga | 61 |
| Forêt de Andoain (4) | Andoain | 60 |
| Forêt de Antzuola (22) | Antzuola | 60 |
| Forêt de Elgoibar (33) | Elgoibar | 59 |
| Forêt de Leintz-Gatzaga (2) | Leintz-Gatzaga | 59 |
| Forêt de Donostia / San Sebastián (31) | Donostia / San Sebastián | 59 |
| Forêt de Azpeitia (21) | Azpeitia | 59 |
| Forêt de Azkoitia | Azkoitia | 57 |
| Forêt de Zaldibia (10) | Zaldibia | 57 |
| Forêt de Mendaro (3) | Mendaro | 56 |
| Forêt de Legazpi (5) | Legazpi | 56 |
| Forêt de Azpeitia (16) | Azpeitia | 56 |
| Forêt de Antzuola (20) | Antzuola | 56 |
| Forêt de Oiartzun (129) | Oiartzun | 56 |
| Forêt de Lazkao (6) | Lazkao | 55 |
| Forêt de Gabiria (5) | Gabiria | 55 |
| Forêt de Aia (49) | Aia | 55 |
| Forêt de Aia (5) | Aia | 54 |
| Forêt de Azpeitia (15) | Azpeitia | 54 |
| Bois de Hernani (26) | Hernani | 54 |
| Forêt de Bergara (29) | Bergara | 54 |
| Forêt de Oiartzun (132) | Oiartzun | 54 |
| Forêt de Hernialde | Hernialde | 53 |
| Forêt de Eskoriatza (3) | Eskoriatza | 53 |
| Forêt de Zestoa (14) | Zestoa | 53 |
| Forêt de Deba (6) | Deba | 52 |
| Forêt de Errenteria (9) | Errenteria | 52 |
| Forêt de Errezil (39) | Errezil | 52 |
| Forêt de Eibar (39) | Eibar | 52 |
| Forêt de Aretxabaleta (25) | Aretxabaleta | 52 |
| Forêt de Aia (185) | Aia | 52 |
| Forêt de Astigarraga (5) | Astigarraga | 51 |
| Forêt de Ataun (13) | Ataun | 51 |
| Forêt de Errezil (36) | Errezil | 51 |
| Forêt de Deba (104) | Deba | 51 |
| Forêt de Villabona (7) | Villabona | 50 |
| Forêt de Aia (8) | Aia | 50 |
| Forêt de Bergara (15) | Bergara | 50 |
| Forêt de Deba (86) | Deba | 50 |
| Forêt de Andoain (28) | Andoain | 50 |
| Forêt de Usurbil (50) | Usurbil | 50 |
| Forêt de Irun (92) | Irun | 49 |
| Forêt de Zumarraga (11) | Zumarraga | 49 |
| Forêt de Eskoriatza (66) | Eskoriatza | 49 |
| Forêt de Aduna | Aduna | 48 |
| Forêt de Alkiza (2) | Alkiza | 48 |
| Forêt de Idiazabal (4) | Idiazabal | 48 |
| Forêt de Zizurkil (14) | Zizurkil | 48 |
| Forêt de Eskoriatza (62) | Eskoriatza | 48 |
| Forêt de Elduain (4) | Elduain | 47 |
| Forêt de Arrasate / Mondragón (7) | Arrasate / Mondragón | 47 |
| Forêt de Mutiloa (4) | Mutiloa | 47 |
| Forêt de Errenteria (8) | Errenteria | 47 |
| Forêt de Irun (98) | Irun | 47 |
| Forêt de Ataun (5) | Ataun | 46 |
| Forêt de Zizurkil (24) | Zizurkil | 46 |
| Forêt de Mutriku (96) | Mutriku | 46 |
| Forêt de Aretxabaleta (28) | Aretxabaleta | 46 |
| Forêt de Elgoibar (4) | Elgoibar | 45 |
| Forêt de Zestoa (5) | Zestoa | 45 |
| Forêt de Aia (6) | Aia | 44 |
| Forêt de Zestoa (13) | Zestoa | 44 |
| Forêt de Elgoibar (44) | Elgoibar | 44 |
| Forêt de Irun (96) | Irun | 44 |
| Forêt de Eibar (8) | Eibar | 43 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (2) | Gipuzkoa eta Arabako Partzuergo Orokorra | 43 |
| Forêt de Berastegi (2) | Berastegi | 42 |
| Forêt de Berastegi (19) | Berastegi | 42 |
| Forêt de Asteasu (13) | Asteasu | 42 |
| Forêt de Soraluze-Placencia de las Armas (3) | Soraluze-Placencia de las Armas | 41 |
| Forêt de Aia (12) | Aia | 41 |
| Forêt de Idiazabal (7) | Idiazabal | 41 |
| Forêt de Hondarribia (58) | Hondarribia | 41 |
| Forêt de Bergara (8) | Bergara | 40 |
| Forêt de Urretxu (45) | Urretxu | 40 |
| Forêt de Ataun (17) | Ataun | 40 |
| Forêt de Zaldibia (11) | Zaldibia | 40 |
| Forêt de Arrasate / Mondragón (34) | Arrasate / Mondragón | 40 |
| Forêt de Bergara | Bergara | 39 |
| Forêt de Olaberria | Olaberria | 39 |
| Forêt de Astigarraga (12) | Astigarraga | 39 |
| Forêt de Errenteria (17) | Errenteria | 39 |
| Forêt de Azpeitia (4) | Azpeitia | 38 |
| Forêt de Donostia / San Sebastián (73) | Donostia / San Sebastián | 38 |
| Forêt de Aia (18) | Aia | 38 |
| Forêt de Aia (120) | Aia | 38 |
| Forêt de Gabiria (7) | Gabiria | 38 |
| Forêt de Eskoriatza (60) | Eskoriatza | 38 |
| Forêt de Antzuola (36) | Antzuola | 38 |
| Forêt de Zaldibia | Zaldibia | 37 |
| Forêt de Azpeitia (14) | Azpeitia | 37 |
| Forêt de Bergara (17) | Bergara | 37 |
| Forêt de Usurbil (11) | Usurbil | 37 |
| Forêt de Errenteria (30) | Errenteria | 37 |
| Forêt de Errezil (42) | Errezil | 37 |
| Forêt de Hondarribia | Hondarribia | 36 |
| Forêt de Bergara (3) | Bergara | 36 |
| Forêt de Azpeitia (7) | Azpeitia | 36 |
| Forêt de Errezil (2) | Errezil | 36 |
| Bois de Orio | Orio | 36 |
| Forêt de Eskoriatza (12) | Eskoriatza | 36 |
| Forêt de Antzuola (21) | Antzuola | 36 |
| Forêt de Oñati (95) | Oñati | 36 |
| Forêt de Eskoriatza (67) | Eskoriatza | 36 |
| Forêt de Amezketa | Tolosa | 35 |
| Forêt de Deba (9) | Deba | 34 |
| Forêt de Berastegi (4) | Berastegi | 34 |
| Forêt de Arama | Arama | 34 |
| Forêt de Deba (72) | Deba | 34 |
| Forêt de Irun (63) | Irun | 34 |
| Forêt de Oñati (43) | Oñati | 34 |
| Forêt de Aretxabaleta (23) | Aretxabaleta | 34 |
| Forêt de Andoain | Andoain | 33 |
| Forêt de Deba (24) | Deba | 33 |
| Forêt de Andoain (3) | Andoain | 33 |
| Forêt de Villabona (2) | Villabona | 33 |
| Forêt de Itsasondo | Itsasondo | 33 |
| Forêt de Albiztur (3) | Albiztur | 33 |
| Forêt de Oñati (92) | Oñati | 33 |
| Forêt de Deba (5) | Deba | 32 |
| Forêt de Tolosa (2) | Tolosa | 32 |
| Forêt de Villabona | Villabona | 32 |
| Forêt de Zumarraga (2) | Zumarraga | 32 |
| Forêt de Idiazabal (2) | Idiazabal | 32 |
| Forêt de Donostia / San Sebastián (7) | Donostia / San Sebastián | 32 |
| Forêt de Arrasate / Mondragón (23) | Arrasate / Mondragón | 32 |
| Forêt de Eibar (31) | Eibar | 32 |
| Forêt de Aretxabaleta (27) | Aretxabaleta | 32 |
| Forêt de Bergara (5) | Bergara | 31 |
| Forêt de Eskoriatza (2) | Eskoriatza | 31 |
| Forêt de Bergara (18) | Bergara | 31 |
| Forêt de Irun (54) | Irun | 31 |
| Forêt de Usurbil (26) | Usurbil | 31 |
| Forêt de Andoain (32) | Andoain | 31 |
| Forêt de Eskoriatza (57) | Eskoriatza | 31 |
| Forêt de Berastegi (25) | Berastegi | 31 |
| Forêt de Azkoitia (3) | Azkoitia | 30 |
| Forêt de Alegia (2) | Alegia | 30 |
| Forêt de Orexa | Orexa | 30 |
| Forêt de Aia (9) | Aia | 30 |
| Forêt de Soraluze-Placencia de las Armas (4) | Soraluze-Placencia de las Armas | 30 |
| Forêt de Hernani (18) | Hernani | 30 |
| Forêt de Usurbil (25) | Usurbil | 30 |
| Forêt de Zizurkil (12) | Zizurkil | 30 |
| Forêt de Aia (181) | Aia | 30 |
| Forêt de Deba (29) | Deba | 29 |
| Forêt de Berastegi (7) | Berastegi | 29 |
| Forêt de Zaldibia (5) | Zaldibia | 29 |
| Forêt de Irun (52) | Irun | 29 |
| Forêt de Irun (72) | Irun | 29 |
| Forêt de Usurbil (23) | Usurbil | 29 |
| Forêt de Antzuola (14) | Antzuola | 29 |
| Forêt de Oiartzun (130) | Oiartzun | 29 |
| Forêt de Tolosa (17) | Tolosa | 29 |
| Forêt de Eskoriatza (61) | Eskoriatza | 29 |
| Forêt de Bergara (6) | Bergara | 28 |
| Forêt de Zerain (3) | Zerain | 28 |
| Forêt de Arrasate / Mondragón (9) | Arrasate / Mondragón | 28 |
| Forêt de Eskoriatza (5) | Eskoriatza | 28 |
| Forêt de Irun (69) | Irun | 28 |
| Forêt de Asteasu (7) | Asteasu | 28 |
| Forêt de Oiartzun (122) | Oiartzun | 28 |
| Forêt de Pasaia (15) | Pasaia | 28 |
| Forêt de Elgoibar (48) | Elgoibar | 28 |
| Forêt de Oñati (91) | Oñati | 28 |
| Forêt de Lazkao (2) | Lazkao | 27 |
| Forêt de Azpeitia (6) | Azpeitia | 27 |
| Forêt de Mutriku (42) | Mutriku | 27 |
| Forêt de Azpeitia (12) | Azpeitia | 27 |
| Bois de Hernani | Lasarte-Oria | 27 |
| Forêt de Aia (10) | Aia | 27 |
| Forêt de Antzuola (4) | Antzuola | 27 |
| Forêt de Donostia / San Sebastián (28) | Donostia / San Sebastián | 27 |
| Forêt de Asteasu (22) | Asteasu | 27 |
| Forêt de Mendaro (2) | Mendaro | 26 |
| Forêt de Eibar | Eibar | 26 |
| Forêt de Azkoitia (15) | Azkoitia | 26 |
| Forêt de Azpeitia (9) | Azpeitia | 26 |
| Forêt de Larraul | Larraul | 26 |
| Forêt de Azkoitia (23) | Azkoitia | 26 |
| Forêt de Tolosa (14) | Tolosa | 26 |
| Forêt de Asteasu (28) | Asteasu | 26 |
| Forêt de Deba (4) | Deba | 25 |
| Forêt de Azkoitia (2) | Azkoitia | 25 |
| Forêt de Ordizia | Ordizia | 25 |
| Forêt de Ataun (2) | Ataun | 25 |
| Forêt de Arrasate / Mondragón (5) | Arrasate / Mondragón | 25 |
| Forêt de Aia (45) | Aia | 25 |
| Forêt de Zizurkil (13) | Zizurkil | 25 |
| Forêt de Oiartzun (120) | Oiartzun | 25 |
| Forêt de Hernani (41) | Hernani | 25 |
| Forêt de Idiazabal (11) | Idiazabal | 25 |
| Forêt de Arrasate / Mondragón (3) | Arrasate / Mondragón | 24 |
| Forêt de Zestoa (2) | Zestoa | 24 |
| Forêt de Legazpi (4) | Legazpi | 24 |
| Forêt de Asteasu (4) | Asteasu | 24 |
| Forêt de Amezketa (3) | Amezketa | 24 |
| Forêt de Elduain (6) | Elduain | 24 |
| Forêt de Gabiria (4) | Gabiria | 24 |
| Forêt de Aia (16) | Aia | 24 |
| Forêt de Donostia / San Sebastián (70) | Donostia / San Sebastián | 24 |
| Forêt de Usurbil (13) | Usurbil | 24 |
| Araxesko artadi kantauriarra (2) | Lizartza | 24 |
| Forêt de Aia (59) | Aia | 24 |
| Forêt de Bergara (39) | Bergara | 24 |
| Forêt de Antzuola (34) | Antzuola | 24 |
| Forêt de Ordizia (3) | Ordizia | 24 |
| Forêt de Oiartzun (138) | Oiartzun | 24 |
| Forêt de Aia (173) | Aia | 24 |
| Forêt de Zerain | Zerain | 23 |
| Forêt de Amezketa (2) | Amezketa | 23 |
| Forêt de Beasain (2) | Beasain | 23 |
| Forêt de Zestoa (10) | Zestoa | 23 |
| Forêt de Irun (55) | Irun | 23 |
| Bois de Donostia / San Sebastián (175) | Donostia / San Sebastián | 23 |
| Forêt de Oiartzun (101) | Oiartzun | 23 |
| Forêt de Antzuola (8) | Antzuola | 23 |
| Forêt de Bergara (21) | Bergara | 23 |
| Forêt de Bergara (37) | Bergara | 23 |
| Forêt de Hondarribia (57) | Hondarribia | 23 |
| Forêt de Irun (94) | Irun | 23 |
| Forêt de Ataun (34) | Ataun | 23 |
| Ozio | Deba | 22 |
| Forêt de Gaintza | Gaintza | 22 |
| Forêt de Beasain (4) | Beasain | 22 |
| Forêt de Zestoa (9) | Zestoa | 22 |
| Forêt de Bergara (14) | Bergara | 22 |
| Forêt de Zizurkil (2) | Zizurkil | 22 |
| Forêt de Elgoibar (41) | Elgoibar | 22 |
| Forêt de Oiartzun (11) | Oiartzun | 22 |
| Forêt de Idiazabal (8) | Idiazabal | 22 |
| Forêt de Ataun (14) | Ataun | 22 |
| Forêt de Asteasu (8) | Asteasu | 22 |
| Forêt de Errezil (12) | Errezil | 22 |
| Forêt de Irun (93) | Irun | 22 |
| Forêt de Mutriku (95) | Mutriku | 22 |
| Forêt de Deba (10) | Deba | 21 |
| Forêt de Altzaga | Altzaga | 21 |
| Forêt de Aia | Aia | 21 |
| Forêt de Villabona (8) | Villabona | 21 |
| Forêt de Aia (7) | Aia | 21 |
| Forêt de Azkoitia (25) | Azkoitia | 21 |
| Forêt de Berastegi (8) | Berastegi | 21 |
| Forêt de Amezketa (4) | Amezketa | 21 |
| Forêt de Berastegi (10) | Berastegi | 21 |
| Forêt de Bergara (16) | Bergara | 21 |
| Forêt de Donostia / San Sebastián (54) | Donostia / San Sebastián | 21 |
| Forêt de Errenteria (10) | Errenteria | 21 |
| Bois de Berastegi | Berastegi | 21 |
| Forêt de Aia (61) | Aia | 21 |
| Forêt de Aia (68) | Aia | 21 |
| Forêt de Asteasu (33) | Asteasu | 21 |
| Forêt de Errezil (14) | Errezil | 21 |
| Forêt de Bergara (44) | Bergara | 21 |
| Forêt de Oiartzun (118) | Oiartzun | 21 |
| Forêt de Aretxabaleta (24) | Aretxabaleta | 21 |
| Forêt de Lazkao (3) | Lazkao | 20 |
| Forêt de Asteasu (3) | Asteasu | 20 |
| Forêt de Abaltzisketa (2) | Abaltzisketa | 20 |
| Forêt de Zaldibia (4) | Zaldibia | 20 |
| Forêt de Andoain (5) | Andoain | 20 |
| Forêt de Donostia / San Sebastián (67) | Donostia / San Sebastián | 20 |
| Forêt de Oiartzun (86) | Oiartzun | 20 |
| Forêt de Errenteria (25) | Errenteria | 20 |
| Forêt de Ataun (23) | Ataun | 20 |
| Forêt de Aretxabaleta (11) | Aretxabaleta | 20 |
| Bois de Urnieta | Urnieta | 20 |
| Forêt de Oñati (96) | Oñati | 20 |
| Forêt de Aia (174) | Aia | 20 |
| Forêt de Zumaia | Zumaia | 19 |
| Forêt de Lazkao (4) | Lazkao | 19 |
| Forêt de Urnieta | Urnieta | 19 |
| Forêt de Azkoitia (11) | Azkoitia | 19 |
| Forêt de Donostia / San Sebastián (2) | Donostia / San Sebastián | 19 |
| Forêt de Lizartza | Lizartza | 19 |
| Forêt de Azpeitia (13) | Azpeitia | 19 |
| Forêt de Bergara (11) | Bergara | 19 |
| Forêt de Beasain (6) | Beasain | 19 |
| Forêt de Zumarraga (3) | Zumarraga | 19 |
| Forêt de Hernani (4) | Hernani | 19 |
| Forêt de Usurbil (12) | Usurbil | 19 |
| Forêt de Astigarraga (8) | Astigarraga | 19 |
| Forêt de Oiartzun (44) | Oiartzun | 19 |
| Forêt de Oiartzun (50) | Oiartzun | 19 |
| Forêt de Oiartzun (89) | Oiartzun | 19 |
| Forêt de Errenteria (12) | Errenteria | 19 |
| Forêt de Zizurkil (16) | Zizurkil | 19 |
| Forêt de Usurbil (39) | Usurbil | 19 |
| Forêt de Oiartzun (131) | Oiartzun | 19 |
| Forêt de Oiartzun (136) | Oiartzun | 19 |
| Forêt de Oñati (99) | Oñati | 19 |
| Forêt de Aia (172) | Aia | 19 |
| Forêt de Alegia | Alegia | 18 |
| Forêt de Elduain (2) | Elduain | 18 |
| Forêt de Bergara (4) | Bergara | 18 |
| Forêt de Aia (3) | Aia | 18 |
| Forêt de Azkoitia (9) | Azkoitia | 18 |
| Forêt de Deba (39) | Deba | 18 |
| Forêt de Bergara (7) | Bergara | 18 |
| Forêt de Elgoibar (20) | Elgoibar | 18 |
| Forêt de Villabona (5) | Villabona | 18 |
| Forêt de Albiztur (2) | Albiztur | 18 |
| Forêt de Zaldibia (3) | Zaldibia | 18 |
| Forêt de Mendaro (67) | Mendaro | 18 |
| Forêt de Zarautz (3) | Zarautz | 18 |
| Forêt de Errezil (4) | Errezil | 18 |
| Forêt de Ataun (9) | Ataun | 18 |
| Araxesko artadi kantauriarra (4) | Lizartza | 18 |
| Forêt de Aia (69) | Aia | 18 |
| Forêt de Aia (121) | Aia | 18 |
| Forêt de Zizurkil (23) | Zizurkil | 18 |
| Forêt de Zarautz (32) | Zarautz | 18 |
| Forêt de Oiartzun (119) | Oiartzun | 18 |
| Forêt de Oñati (94) | Oñati | 18 |
| Forêt de Oñati (104) | Oñati | 18 |
| Forêt de Deba | Deba | 17 |
| Forêt de Ataun | Ataun | 17 |
| Forêt de Elgoibar (9) | Elgoibar | 17 |
| Forêt de Tolosa (10) | Tolosa | 17 |
| Forêt de Albiztur | Albiztur | 17 |
| Forêt de Arrasate / Mondragón (6) | Arrasate / Mondragón | 17 |
| Forêt de Azkoitia (24) | Azkoitia | 17 |
| Forêt de Deba (74) | Deba | 17 |
| Forêt de Donostia / San Sebastián (4) | Donostia / San Sebastián | 17 |
| Forêt de Deba (88) | Deba | 17 |
| Forêt de Irun (62) | Irun | 17 |
| Forêt de Donostia / San Sebastián (72) | Donostia / San Sebastián | 17 |
| Forêt de Oiartzun (87) | Oiartzun | 17 |
| Forêt de Errezil (30) | Errezil | 17 |
| Forêt de Errenteria (39) | Errenteria | 17 |
| Forêt de Oñati (90) | Oñati | 17 |
| Forêt de Oñati (100) | Oñati | 17 |
| Forêt de Aia (175) | Aia | 17 |
| Forêt de Aia (182) | Aia | 17 |
| Forêt de Berastegi | Berastegi | 16 |
| Forêt de Zestoa | Zestoa | 16 |
| Forêt de Asteasu (2) | Asteasu | 16 |
| Forêt de Tolosa (9) | Tolosa | 16 |
| Forêt de Elgoibar (15) | Elgoibar | 16 |
| Forêt de Beasain (5) | Beasain | 16 |
| Forêt de Errezil (5) | Errezil | 16 |
| Bois de Hondarribia (19) | Hondarribia | 16 |
| Forêt de Hondarribia (16) | Hondarribia | 16 |
| Forêt de Hondarribia (52) | Hondarribia | 16 |
| Forêt de Oiartzun (27) | Oiartzun | 16 |
| Bois de Amezketa (3) | Amezketa | 16 |
| Forêt de Andoain (6) | Andoain | 16 |
| Forêt de Zizurkil (3) | Zizurkil | 16 |
| Forêt de Aia (54) | Aia | 16 |
| Forêt de Bergara (41) | Bergara | 16 |
| Forêt de Donostia / San Sebastián (115) | Donostia / San Sebastián | 16 |
| Ametzagaina parkea | Donostia / San Sebastián | 16 |
| Forêt de Aia (176) | Aia | 16 |
| Forêt de Elgoibar (3) | Elgoibar | 15 |
| Forêt de Hernani | Urnieta | 15 |
| Forêt de Ordizia (2) | Ordizia | 15 |
| Forêt de Zestoa (7) | Zestoa | 15 |
| Forêt de Bergara (10) | Bergara | 15 |
| Forêt de Hernani (3) | Urnieta | 15 |
| Forêt de Aia (4) | Aia | 15 |
| Forêt de Alegia (4) | Alegia | 15 |
| Forêt de Eibar (20) | Eibar | 15 |
| Forêt de Berastegi (9) | Berastegi | 15 |
| Forêt de Azkoitia (32) | Azkoitia | 15 |
| Bois de Irun (42) | Irun | 15 |
| Forêt de Irun (53) | Irun | 15 |
| Forêt de Oiartzun (83) | Oiartzun | 15 |
| Forêt de Idiazabal (9) | Idiazabal | 15 |
| Forêt de Andoain (15) | Andoain | 15 |
| Forêt de Asteasu (27) | Asteasu | 15 |
| Forêt de Oiartzun (123) | Oiartzun | 15 |
| Forêt de Berastegi (24) | Berastegi | 15 |
| Forêt de Aia (178) | Aia | 15 |
| Forêt de Mutriku (7) | Mutriku | 14 |
| Forêt de Bergara (2) | Bergara | 14 |
| Forêt de Soraluze-Placencia de las Armas | Soraluze-Placencia de las Armas | 14 |
| Forêt de Zestoa (3) | Zestoa | 14 |
| Forêt de Elgoibar (19) | Elgoibar | 14 |
| Forêt de Elgoibar (21) | Elgoibar | 14 |
| Forêt de Usurbil (4) | Usurbil | 14 |
| Forêt de Zarautz | Zarautz | 14 |
| Forêt de Gabiria (2) | Gabiria | 14 |
| Forêt de Mutiloa (5) | Mutiloa | 14 |
| Forêt de Beasain (8) | Beasain | 14 |
| Forêt de Ezkio-Itsaso (5) | Ezkio-Itsaso | 14 |
| Forêt de Hernani (5) | Hernani | 14 |
| Forêt de Irun (42) | Irun | 14 |
| Bois de Getaria | Getaria | 14 |
| Forêt de Oñati (40) | Oñati | 14 |
| Forêt de Aizarnazabal (5) | Aizarnazabal | 14 |
| Forêt de Errezil (13) | Errezil | 14 |
| Forêt de Aduna (48) | Aduna | 14 |
| Forêt de Zizurkil (22) | Zizurkil | 14 |
| Forêt de Asteasu (51) | Asteasu | 14 |
| Bois de Getaria (138) | Getaria | 14 |
| Forêt de Donostia / San Sebastián (108) | Donostia / San Sebastián | 14 |
| Forêt de Bergara (23) | Bergara | 14 |
| Forêt de Bergara (26) | Bergara | 14 |
| Forêt de Antzuola (33) | Antzuola | 14 |
| Forêt de Soraluze-Placencia de las Armas (6) | Soraluze-Placencia de las Armas | 14 |
| Forêt de Lezo (21) | Lezo | 14 |
| Forêt de Hernani (40) | Hernani | 14 |
| Forêt de Irun (97) | Irun | 14 |
| Forêt de Aretxabaleta (26) | Aretxabaleta | 14 |
| Forêt de Urretxu (7) | Urretxu | 13 |
| Forêt de Legazpi | Legazpi | 13 |
| Forêt de Azpeitia | Azpeitia | 13 |
| Forêt de Urnieta (2) | Urnieta | 13 |
| Forêt de Deba (40) | Deba | 13 |
| Forêt de Eibar (12) | Eibar | 13 |
| Forêt de Villabona (3) | Villabona | 13 |
| Forêt de Abaltzisketa (4) | Abaltzisketa | 13 |
| Forêt de Mutiloa (2) | Mutiloa | 13 |
| Forêt de Azpeitia (18) | Azpeitia | 13 |
| Forêt de Zestoa (12) | Zestoa | 13 |
| Forêt de Aizarnazabal (2) | Aizarnazabal | 13 |
| Forêt de Azkoitia (33) | Azkoitia | 13 |
| Forêt de Donostia / San Sebastián (57) | Donostia / San Sebastián | 13 |
| Forêt de Lezo (11) | Lezo | 13 |
| Forêt de Irun (60) | Irun | 13 |
| Forêt de Errenteria (15) | Errenteria | 13 |
| Bois de Berastegi (2) | Berastegi | 13 |
| Forêt de Aduna (49) | Aduna | 13 |
| Forêt de Asteasu (68) | Asteasu | 13 |
| Forêt de Zestoa (21) | Zestoa | 13 |
| Forêt de Bergara (22) | Bergara | 13 |
| Forêt de Legazpi (16) | Legazpi | 13 |
| Forêt de Oñati (101) | Oñati | 13 |
| Forêt de Aia (2) | Aia | 12 |
| Forêt de Zumarraga | Zumarraga | 12 |
| Forêt de Berastegi (5) | Berastegi | 12 |
| Forêt de Orio | Orio | 12 |
| Forêt de Legazpi (6) | Legazpi | 12 |
| Forêt de Zarautz (2) | Zarautz | 12 |
| Forêt de Berastegi (6) | Berastegi | 12 |
| Forêt de Gabiria (3) | Gabiria | 12 |
| Forêt de Azpeitia (17) | Azpeitia | 12 |
| Forêt de Beasain (7) | Beasain | 12 |
| Forêt de Eskoriatza (4) | Eskoriatza | 12 |
| Forêt de Zumarraga (5) | Zumarraga | 12 |
| Forêt de Donostia / San Sebastián (45) | Donostia / San Sebastián | 12 |
| Forêt de Donostia / San Sebastián (55) | Donostia / San Sebastián | 12 |
| Forêt de Irun (49) | Irun | 12 |
| Forêt de Irun (68) | Irun | 12 |
| Forêt de Ataun (18) | Ataun | 12 |
| Forêt de Orio (2) | Orio | 12 |
| Forêt de Orio (3) | Orio | 12 |
| Forêt de Azpeitia (22) | Azpeitia | 12 |
| Forêt de Zestoa (16) | Zestoa | 12 |
| Forêt de Oñati (55) | Oñati | 12 |
| Forêt de Zizurkil (5) | Zizurkil | 12 |
| Forêt de Aia (71) | Aia | 12 |
| Forêt de Errezil (35) | Errezil | 12 |
| Forêt de Aia (136) | Aia | 12 |
| Forêt de Aia (138) | Aia | 12 |
| Forêt de Larraul (5) | Larraul | 12 |
| Forêt de Larraul (10) | Larraul | 12 |
| Forêt de Arrasate / Mondragón (24) | Arrasate / Mondragón | 12 |
| Forêt de Donostia / San Sebastián (114) | Donostia / San Sebastián | 12 |
| Forêt de Mutriku (10) | Mutriku | 11 |
| Forêt de Altzo | Altzo | 11 |
| Forêt de Elduain (3) | Elduain | 11 |
| Forêt de Abaltzisketa | Abaltzisketa | 11 |
| Forêt de Ataun (3) | Ataun | 11 |
| Forêt de Beasain | Beasain | 11 |
| Forêt de Deba (49) | Deba | 11 |
| Forêt de Zizurkil | Zizurkil | 11 |
| Forêt de Tolosa (13) | Tolosa | 11 |
| Forêt de Astigarraga (3) | Astigarraga | 11 |
| Forêt de Oiartzun (48) | Oiartzun | 11 |
| Forêt de Oiartzun (91) | Oiartzun | 11 |
| Forêt de Mutriku (91) | Mutriku | 11 |
| Forêt de Aia (55) | Aia | 11 |
| Forêt de Aia (127) | Aia | 11 |
| Bois de Getaria (66) | Getaria | 11 |
| Forêt de Arrasate / Mondragón (18) | Arrasate / Mondragón | 11 |
| Forêt de Mutriku (3) | Mutriku | 10 |
| Arramendi | Errenteria | 10 |
| Forêt de Andoain (2) | Andoain | 10 |
| Forêt de Zegama (2) | Zegama | 10 |
| Forêt de Eibar (18) | Eibar | 10 |
| Forêt de Bergara (19) | Bergara | 10 |
| Forêt de Donostia / San Sebastián (69) | Donostia / San Sebastián | 10 |
| Forêt de Hondarribia (8) | Hondarribia | 10 |
| Forêt de Oñati (38) | Oñati | 10 |
| Forêt de Zizurkil (17) | Zizurkil | 10 |
| Forêt de Andoain (60) | Andoain | 10 |
| Forêt de Asteasu (41) | Asteasu | 10 |
| Forêt de Zarautz (21) | Zarautz | 10 |
| Forêt de Bergara (28) | Bergara | 10 |
| Forêt de Oñati (98) | Oñati | 10 |
| Forêt de Tolosa (4) ⚠️ | Tolosa | 9 |
| Forêt de Urretxu (3) ⚠️ | Urretxu | 9 |
| Forêt de Urretxu (6) ⚠️ | Urretxu | 9 |
| Forêt de Eskoriatza ⚠️ | Eskoriatza | 9 |
| Forêt de Mendaro (5) ⚠️ | Mendaro | 9 |
| Forêt de Lasarte-Oria ⚠️ | Lasarte-Oria | 9 |
| Forêt de Elgoibar (8) ⚠️ | Elgoibar | 9 |
| Forêt de Mutriku (44) ⚠️ | Mutriku | 9 |
| Forêt de Urnieta (3) ⚠️ | Urnieta | 9 |
| Forêt de Leintz-Gatzaga ⚠️ | Leintz-Gatzaga | 9 |
| Forêt de Gaintza (2) ⚠️ | Gaintza | 9 |
| Forêt de Elgeta (4) ⚠️ | Elgeta | 9 |
| Forêt de Irun (34) ⚠️ | Irun | 9 |
| Bois de Oiartzun ⚠️ | Oiartzun | 9 |
| Forêt de Ataun (12) ⚠️ | Ataun | 9 |
| Forêt de Aretxabaleta (2) ⚠️ | Aretxabaleta | 9 |
| Bois de Amezketa (2) ⚠️ | Amezketa | 9 |
| Forêt de Zarautz (4) ⚠️ | Zarautz | 9 |
| Bois de Eibar (3) ⚠️ | Eibar | 9 |
| Forêt de Oñati (57) ⚠️ | Oñati | 9 |
| Bois de Hernani (28) ⚠️ | Hernani | 9 |
| Forêt de Aia (53) ⚠️ | Aia | 9 |
| Forêt de Aia (56) ⚠️ | Aia | 9 |
| Forêt de Asteasu (31) ⚠️ | Asteasu | 9 |
| Forêt de Bidania-Goiatz (2) ⚠️ | Bidania-Goiatz | 9 |
| Forêt de Errezil (34) ⚠️ | Errezil | 9 |
| Forêt de Andoain (24) ⚠️ | Andoain | 9 |
| Forêt de Zizurkil (11) ⚠️ | Zizurkil | 9 |
| Forêt de Zizurkil (18) ⚠️ | Zizurkil | 9 |
| Forêt de Asteasu (50) ⚠️ | Asteasu | 9 |
| Forêt de Zestoa (22) ⚠️ | Zestoa | 9 |
| Bois de Zumaia (51) ⚠️ | Zumaia | 9 |
| Bois de Donostia / San Sebastián (184) ⚠️ | Donostia / San Sebastián | 9 |
| Forêt de Arrasate / Mondragón (28) ⚠️ | Arrasate / Mondragón | 9 |
| Forêt de Bergara (27) ⚠️ | Bergara | 9 |
| Forêt de Oñati (84) ⚠️ | Oñati | 9 |
| Forêt de Urnieta (10) ⚠️ | Urnieta | 9 |
| Forêt de Arrasate / Mondragón (32) ⚠️ | Arrasate / Mondragón | 9 |
| Forêt de Aia (177) ⚠️ | Aia | 9 |
| Forêt de Deba (8) ⚠️ | Deba | 8 |
| Forêt de Tolosa ⚠️ | Tolosa | 8 |
| Forêt de Urretxu (4) ⚠️ | Urretxu | 8 |
| Forêt de Donostia / San Sebastián ⚠️ | Donostia / San Sebastián | 8 |
| Forêt de Mutriku (14) ⚠️ | Mutriku | 8 |
| Forêt de Zestoa (6) ⚠️ | Zestoa | 8 |
| Forêt de Asteasu (5) ⚠️ | Asteasu | 8 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 8 |
| Forêt de Astigarraga (2) ⚠️ | Astigarraga | 8 |
| Forêt de Donostia / San Sebastián (39) ⚠️ | Donostia / San Sebastián | 8 |
| Forêt de Donostia / San Sebastián (63) ⚠️ | Donostia / San Sebastián | 8 |
| Forêt de Irun (47) ⚠️ | Irun | 8 |
| Forêt de Oiartzun (21) ⚠️ | Oiartzun | 8 |
| Forêt de Hernani (17) ⚠️ | Hernani | 8 |
| Forêt de Oiartzun (65) ⚠️ | Oiartzun | 8 |
| Forêt de Oiartzun (92) ⚠️ | Oiartzun | 8 |
| Forêt de Zumaia (4) ⚠️ | Zumaia | 8 |
| Forêt de Usurbil (16) ⚠️ | Usurbil | 8 |
| Forêt de Oñati (46) ⚠️ | Oñati | 8 |
| Urgull ⚠️ | Donostia / San Sebastián | 8 |
| Forêt de Aia (132) ⚠️ | Aia | 8 |
| Forêt de Zizurkil (20) ⚠️ | Zizurkil | 8 |
| Forêt de Asteasu (64) ⚠️ | Asteasu | 8 |
| Forêt de Zarautz (5) ⚠️ | Zarautz | 8 |
| Forêt de Aia (147) ⚠️ | Aia | 8 |
| Forêt de Donostia / San Sebastián (107) ⚠️ | Donostia / San Sebastián | 8 |
| Forêt de Aretxabaleta (21) ⚠️ | Aretxabaleta | 8 |
| Forêt de Arrasate / Mondragón (22) ⚠️ | Arrasate / Mondragón | 8 |
| Sorginbaso ⚠️ | Eibar | 8 |
| Forêt de Leintz-Gatzaga (11) ⚠️ | Leintz-Gatzaga | 8 |
| Forêt de Mutriku (8) ⚠️ | Mutriku | 7 |
| Forêt de Eibar (4) ⚠️ | Eibar | 7 |
| Forêt de Asteasu ⚠️ | Asteasu | 7 |
| Forêt de Mendaro (8) ⚠️ | Mendaro | 7 |
| Forêt de Mendaro (55) ⚠️ | Mendaro | 7 |
| Forêt de Irura (3) ⚠️ | Irura | 7 |
| Forêt de Zumarraga (6) ⚠️ | Zumarraga | 7 |
| Forêt de Deba (92) ⚠️ | Deba | 7 |
| Bois de Irun (38) ⚠️ | Irun | 7 |
| Forêt de Hondarribia (9) ⚠️ | Hondarribia | 7 |
| Forêt de Hondarribia (39) ⚠️ | Hondarribia | 7 |
| Forêt de Hondarribia (42) ⚠️ | Hondarribia | 7 |
| Forêt de Lezo (14) ⚠️ | Lezo | 7 |
| Forêt de Oiartzun (16) ⚠️ | Oiartzun | 7 |
| Forêt de Hernani (14) ⚠️ | Hernani | 7 |
| Forêt de Hernani (21) ⚠️ | Hernani | 7 |
| Forêt de Oiartzun (49) ⚠️ | Oiartzun | 7 |
| Forêt de Oiartzun (75) ⚠️ | Oiartzun | 7 |
| Forêt de Oiartzun (90) ⚠️ | Oiartzun | 7 |
| Forêt de Oñati (47) ⚠️ | Oñati | 7 |
| Forêt de Aia (48) ⚠️ | Aia | 7 |
| Forêt de Aia (64) ⚠️ | Aia | 7 |
| Forêt de Aia (65) ⚠️ | Aia | 7 |
| Forêt de Aia (80) ⚠️ | Aia | 7 |
| Forêt de Aia (83) ⚠️ | Aia | 7 |
| Forêt de Asteasu (58) ⚠️ | Asteasu | 7 |
| Bois de Getaria (135) ⚠️ | Getaria | 7 |
| Bois de Getaria (139) ⚠️ | Getaria | 7 |
| Bois de Getaria (219) ⚠️ | Getaria | 7 |
| Bois de Zumaia (16) ⚠️ | Zumaia | 7 |
| Forêt de Bergara (30) ⚠️ | Bergara | 7 |
| Forêt de Elgeta (5) ⚠️ | Elgeta | 7 |
| Forêt de Oiartzun (116) ⚠️ | Oiartzun | 7 |
| Forêt de Ezkio-Itsaso (10) ⚠️ | Ezkio-Itsaso | 7 |
| Forêt de Arrasate / Mondragón (33) ⚠️ | Arrasate / Mondragón | 7 |
| Forêt de Aia (180) ⚠️ | Aia | 7 |
| Forêt de Mendaro (13) ⚠️ | Mendaro | 6 |
| Forêt de Mutriku (34) ⚠️ | Mutriku | 6 |
| Forêt de Oñati ⚠️ | Oñati | 6 |
| Forêt de Azkoitia (16) ⚠️ | Azkoitia | 6 |
| Forêt de Elgoibar (24) ⚠️ | Elgoibar | 6 |
| Forêt de Donostia / San Sebastián (3) ⚠️ | Donostia / San Sebastián | 6 |
| Forêt de Mutriku (61) ⚠️ | Mutriku | 6 |
| Forêt de Mutriku (80) ⚠️ | Mutriku | 6 |
| Bois de Irun (4) ⚠️ | Irun | 6 |
| Arbaitzaenea ⚠️ | Donostia / San Sebastián | 6 |
| Bois de Irun (16) ⚠️ | Irun | 6 |
| Forêt de Donostia / San Sebastián (26) ⚠️ | Donostia / San Sebastián | 6 |
| Bois de Irun (29) ⚠️ | Irun | 6 |
| Bois de Irun (36) ⚠️ | Irun | 6 |
| Forêt de Hondarribia (10) ⚠️ | Hondarribia | 6 |
| Forêt de Hondarribia (47) ⚠️ | Hondarribia | 6 |
| Forêt de Pasaia (10) ⚠️ | Pasaia | 6 |
| Forêt de Irun (51) ⚠️ | Irun | 6 |
| Forêt de Oiartzun (22) ⚠️ | Oiartzun | 6 |
| Forêt de Astigarraga (7) ⚠️ | Astigarraga | 6 |
| Forêt de Oiartzun (67) ⚠️ | Oiartzun | 6 |
| Forêt de Oiartzun (82) ⚠️ | Oiartzun | 6 |
| Forêt de Errenteria (16) ⚠️ | Errenteria | 6 |
| Forêt de Ataun (20) ⚠️ | Ataun | 6 |
| Forêt de Oiartzun (98) ⚠️ | Oiartzun | 6 |
| Forêt de Astigarraga (24) ⚠️ | Astigarraga | 6 |
| Bois de Zestoa ⚠️ | Zestoa | 6 |
| Bois de Aia ⚠️ | Aia | 6 |
| Forêt de Aretxabaleta (12) ⚠️ | Aretxabaleta | 6 |
| Forêt de Aizarnazabal (3) ⚠️ | Aizarnazabal | 6 |
| Forêt de Aizarnazabal (4) ⚠️ | Aizarnazabal | 6 |
| Harizti-baso misto atlantikoa ⚠️ | Tolosa | 6 |
| Forêt de Antzuola (28) ⚠️ | Antzuola | 6 |
| Forêt de Aia (44) ⚠️ | Aia | 6 |
| Forêt de Asteasu (19) ⚠️ | Asteasu | 6 |
| Forêt de Zizurkil (4) ⚠️ | Zizurkil | 6 |
| Forêt de Asteasu (26) ⚠️ | Asteasu | 6 |
| Forêt de Errezil (22) ⚠️ | Errezil | 6 |
| Forêt de Errezil (26) ⚠️ | Errezil | 6 |
| Forêt de Aia (131) ⚠️ | Aia | 6 |
| Forêt de Aia (134) ⚠️ | Aia | 6 |
| Forêt de Andoain (20) ⚠️ | Andoain | 6 |
| Forêt de Zizurkil (69) ⚠️ | Zizurkil | 6 |
| Forêt de Asteasu (63) ⚠️ | Asteasu | 6 |
| Forêt de Asteasu (79) ⚠️ | Asteasu | 6 |
| Forêt de Zarautz (10) ⚠️ | Zarautz | 6 |
| Forêt de Zarautz (14) ⚠️ | Zarautz | 6 |
| Forêt de Aia (152) ⚠️ | Aia | 6 |
| Bois de Getaria (144) ⚠️ | Getaria | 6 |
| Bois de Zumaia (28) ⚠️ | Zumaia | 6 |
| Bois de Zumaia (55) ⚠️ | Zumaia | 6 |
| Bois de Zumaia (89) ⚠️ | Zumaia | 6 |
| Bois de Zestoa (8) ⚠️ | Zestoa | 6 |
| Forêt de Bergara (42) ⚠️ | Bergara | 6 |
| Forêt de Elgoibar (49) ⚠️ | Elgoibar | 6 |
| Forêt de Eskoriatza (64) ⚠️ | Eskoriatza | 6 |
| Forêt de Mutriku ⚠️ | Mutriku | 5 |
| Forêt de Deba (35) ⚠️ | Deba | 5 |
| Forêt de Asteasu (6) ⚠️ | Asteasu | 5 |
| Forêt de Azkoitia (22) ⚠️ | Azkoitia | 5 |
| Forêt de Getaria ⚠️ | Getaria | 5 |
| Forêt de Eibar (22) ⚠️ | Eibar | 5 |
| Forêt de Donostia / San Sebastián (5) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Irun (22) ⚠️ | Irun | 5 |
| Forêt de Irun (27) ⚠️ | Irun | 5 |
| Forêt de Donostia / San Sebastián (33) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Donostia / San Sebastián (35) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Donostia / San Sebastián (44) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Errenteria (5) ⚠️ | Errenteria | 5 |
| Forêt de Usurbil (7) ⚠️ | Usurbil | 5 |
| Bois de Hondarribia (14) ⚠️ | Hondarribia | 5 |
| Bois de Irun (27) ⚠️ | Irun | 5 |
| Forêt de Irun (40) ⚠️ | Irun | 5 |
| Forêt de Irun (45) ⚠️ | Irun | 5 |
| Forêt de Hondarribia (29) ⚠️ | Hondarribia | 5 |
| Forêt de Hondarribia (31) ⚠️ | Hondarribia | 5 |
| Forêt de Hondarribia (45) ⚠️ | Hondarribia | 5 |
| Forêt de Oiartzun (10) ⚠️ | Irun | 5 |
| Forêt de Oiartzun (12) ⚠️ | Oiartzun | 5 |
| Forêt de Irun (61) ⚠️ | Irun | 5 |
| Forêt de Oiartzun (13) ⚠️ | Oiartzun | 5 |
| Forêt de Oiartzun (20) ⚠️ | Oiartzun | 5 |
| Forêt de Donostia / San Sebastián (74) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Oiartzun (52) ⚠️ | Oiartzun | 5 |
| Forêt de Oiartzun (62) ⚠️ | Oiartzun | 5 |
| Bois de Oiartzun (33) ⚠️ | Oiartzun | 5 |
| Forêt de Errenteria (11) ⚠️ | Errenteria | 5 |
| Forêt de Oiartzun (74) ⚠️ | Oiartzun | 5 |
| Forêt de Oiartzun (80) ⚠️ | Oiartzun | 5 |
| Forêt de Ataun (25) ⚠️ | Ataun | 5 |
| Forêt de Hernani (25) ⚠️ | Hernani | 5 |
| Forêt de Astigarraga (23) ⚠️ | Astigarraga | 5 |
| Forêt de Ataun (30) ⚠️ | Ataun | 5 |
| Forêt de Leintz-Gatzaga (3) ⚠️ | Leintz-Gatzaga | 5 |
| Forêt de Deba (96) ⚠️ | Deba | 5 |
| Forêt de Aia (19) ⚠️ | Aia | 5 |
| Forêt de Usurbil (24) ⚠️ | Usurbil | 5 |
| Forêt de Eskoriatza (16) ⚠️ | Eskoriatza | 5 |
| Bois de Zarautz (4) ⚠️ | Zarautz | 5 |
| Bois de Antzuola (8) ⚠️ | Antzuola | 5 |
| Forêt de Aia (22) ⚠️ | Aia | 5 |
| Forêt de Aia (58) ⚠️ | Aia | 5 |
| Forêt de Aia (62) ⚠️ | Aia | 5 |
| Forêt de Aia (66) ⚠️ | Aia | 5 |
| Forêt de Aia (67) ⚠️ | Aia | 5 |
| Forêt de Errezil (15) ⚠️ | Errezil | 5 |
| Forêt de Errezil (19) ⚠️ | Errezil | 5 |
| Forêt de Errezil (20) ⚠️ | Errezil | 5 |
| Forêt de Aia (118) ⚠️ | Aia | 5 |
| Forêt de Aduna (2) ⚠️ | Aduna | 5 |
| Forêt de Aduna (4) ⚠️ | Aduna | 5 |
| Forêt de Zizurkil (7) ⚠️ | Zizurkil | 5 |
| Forêt de Andoain (30) ⚠️ | Andoain | 5 |
| Forêt de Usurbil (31) ⚠️ | Usurbil | 5 |
| Forêt de Donostia / San Sebastián (86) ⚠️ | Donostia / San Sebastián | 5 |
| Forêt de Zarautz (15) ⚠️ | Zarautz | 5 |
| Bois de Getaria (19) ⚠️ | Getaria | 5 |
| Forêt de Asteasu (117) ⚠️ | Asteasu | 5 |
| Bois de Getaria (84) ⚠️ | Getaria | 5 |
| Bois de Getaria (92) ⚠️ | Getaria | 5 |
| Bois de Zumaia (87) ⚠️ | Zumaia | 5 |
| Bois de Orio (2) ⚠️ | Orio | 5 |
| Forêt de Usurbil (47) ⚠️ | Usurbil | 5 |
| Forêt de Eskoriatza (29) ⚠️ | Eskoriatza | 5 |
| Bois de Eskoriatza (8) ⚠️ | Eskoriatza | 5 |
| Forêt de Eskoriatza (48) ⚠️ | Eskoriatza | 5 |
| Forêt de Arrasate / Mondragón (25) ⚠️ | Arrasate / Mondragón | 5 |
| Forêt de Arrasate / Mondragón (29) ⚠️ | Arrasate / Mondragón | 5 |
| Forêt de Oñati (77) ⚠️ | Oñati | 5 |
| Bois de Oñati ⚠️ | Oñati | 5 |
| Forêt de Mutriku (93) ⚠️ | Mutriku | 5 |
| Forêt de Soraluze-Placencia de las Armas (5) ⚠️ | Soraluze-Placencia de las Armas | 5 |
| Forêt de Oiartzun (125) ⚠️ | Oiartzun | 5 |
| Forêt de Oiartzun (127) ⚠️ | Oiartzun | 5 |
| Forêt de Leintz-Gatzaga (10) ⚠️ | Leintz-Gatzaga | 5 |
| Kristina-Enea parkea - Parque de Cristina Enea ⚠️ | Donostia / San Sebastián | 4 |
| Aiete parkea ⚠️ | Donostia / San Sebastián | 4 |
| Larratxo parkea ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Mendaro (17) ⚠️ | Mendaro | 4 |
| Forêt de Deba (51) ⚠️ | Mutriku | 4 |
| Forêt de Deba (67) ⚠️ | Deba | 4 |
| Forêt de Mutriku (78) ⚠️ | Mutriku | 4 |
| Forêt de Mendaro (73) ⚠️ | Mendaro | 4 |
| Forêt de Deba (87) ⚠️ | Deba | 4 |
| Forêt de Pasaia ⚠️ | Pasaia | 4 |
| Forêt de Irun (17) ⚠️ | Irun | 4 |
| Bois de Irun (18) ⚠️ | Irun | 4 |
| Forêt de Donostia / San Sebastián (23) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Donostia / San Sebastián (30) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Donostia / San Sebastián (43) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Hernani (12) ⚠️ | Hernani | 4 |
| Forêt de Mutriku (87) ⚠️ | Mutriku | 4 |
| Bois de Donostia / San Sebastián (144) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Donostia / San Sebastián (60) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Usurbil (9) ⚠️ | Usurbil | 4 |
| Forêt de Usurbil (10) ⚠️ | Usurbil | 4 |
| Bois de Irun (25) ⚠️ | Irun | 4 |
| Bois de Hondarribia (16) ⚠️ | Hondarribia | 4 |
| Forêt de Irun (33) ⚠️ | Irun | 4 |
| Forêt de Hondarribia (15) ⚠️ | Hondarribia | 4 |
| Forêt de Hondarribia (43) ⚠️ | Hondarribia | 4 |
| Forêt de Pasaia (14) ⚠️ | Pasaia | 4 |
| Forêt de Oiartzun (6) ⚠️ | Oiartzun | 4 |
| Bois de Lezo (14) ⚠️ | Lezo | 4 |
| Bois de Oiartzun (3) ⚠️ | Oiartzun | 4 |
| Forêt de Irun (65) ⚠️ | Irun | 4 |
| Forêt de Oiartzun (17) ⚠️ | Oiartzun | 4 |
| Forêt de Oiartzun (88) ⚠️ | Oiartzun | 4 |
| Forêt de Astigarraga (13) ⚠️ | Astigarraga | 4 |
| Forêt de Astigarraga (16) ⚠️ | Astigarraga | 4 |
| Bois de Donostia / San Sebastián (173) ⚠️ | Donostia / San Sebastián | 4 |
| Forêt de Astigarraga (20) ⚠️ | Astigarraga | 4 |
| Forêt de Gipuzkoako Partzuergo Txikia (2) ⚠️ | Gipuzkoako Partzuergo Txikia | 4 |
| Bois de Amezketa ⚠️ | Amezketa | 4 |
| Forêt de Gabiria (6) ⚠️ | Gabiria | 4 |
| Forêt de Hernani (34) ⚠️ | Hernani | 4 |
| Forêt de Deba (102) ⚠️ | Deba | 4 |
| Forêt de Aretxabaleta (10) ⚠️ | Aretxabaleta | 4 |
| Forêt de Oñati (32) ⚠️ | Oñati | 4 |
| Forêt de Eskoriatza (23) ⚠️ | Eskoriatza | 4 |
| Forêt de Oñati (50) ⚠️ | Oñati | 4 |
| Bois de Lizartza ⚠️ | Lizartza | 4 |
| Forêt de Berastegi (18) ⚠️ | Berastegi | 4 |
| Bois de Zarautz (2) ⚠️ | Zarautz | 4 |
| Bois de Antzuola (3) ⚠️ | Antzuola | 4 |
| Forêt de Andoain (16) ⚠️ | Andoain | 4 |
| Forêt de Asteasu (11) ⚠️ | Asteasu | 4 |
| Forêt de Asteasu (12) ⚠️ | Asteasu | 4 |
| Forêt de Aia (57) ⚠️ | Aia | 4 |
| Forêt de Asteasu (25) ⚠️ | Asteasu | 4 |
| Forêt de Aia (73) ⚠️ | Aia | 4 |
| Forêt de Aia (81) ⚠️ | Aia | 4 |
| Forêt de Aia (82) ⚠️ | Aia | 4 |
| Forêt de Aia (85) ⚠️ | Aia | 4 |
| Forêt de Asteasu (32) ⚠️ | Asteasu | 4 |
| Forêt de Aia (112) ⚠️ | Aia | 4 |
| Forêt de Aia (117) ⚠️ | Aia | 4 |
| Forêt de Aia (122) ⚠️ | Aia | 4 |
| Forêt de Aduna (7) ⚠️ | Aduna | 4 |
| Forêt de Aduna (13) ⚠️ | Aduna | 4 |
| Forêt de Usurbil (42) ⚠️ | Usurbil | 4 |
| Forêt de Zizurkil (54) ⚠️ | Zizurkil | 4 |
| Forêt de Errezil (44) ⚠️ | Errezil | 4 |
| Forêt de Asteasu (59) ⚠️ | Asteasu | 4 |
| Forêt de Larraul (4) ⚠️ | Larraul | 4 |
| Bois de Getaria (13) ⚠️ | Getaria | 4 |
| Forêt de Alkiza (6) ⚠️ | Alkiza | 4 |
| Forêt de Zizurkil (81) ⚠️ | Zizurkil | 4 |
| Forêt de Asteasu (90) ⚠️ | Asteasu | 4 |
| Bois de Getaria (51) ⚠️ | Getaria | 4 |
| Bois de Getaria (62) ⚠️ | Getaria | 4 |
| Bois de Zumaia (14) ⚠️ | Zumaia | 4 |
| Bois de Zumaia (52) ⚠️ | Zumaia | 4 |
| Bois de Zumaia (68) ⚠️ | Zumaia | 4 |
| Forêt de Donostia / San Sebastián (106) ⚠️ | Donostia / San Sebastián | 4 |
| Bois de Zumaia (145) ⚠️ | Zumaia | 4 |
| Forêt de Eskoriatza (39) ⚠️ | Eskoriatza | 4 |
| Forêt de Arrasate / Mondragón (14) ⚠️ | Arrasate / Mondragón | 4 |
| Forêt de Arrasate / Mondragón (20) ⚠️ | Arrasate / Mondragón | 4 |
| Forêt de Arrasate / Mondragón (30) ⚠️ | Arrasate / Mondragón | 4 |
| Forêt de Oñati (82) ⚠️ | Oñati | 4 |
| Bois de Oiartzun (81) ⚠️ | Oiartzun | 4 |
| Forêt de Berastegi (21) ⚠️ | Berastegi | 4 |
| Forêt de Eskoriatza (53) ⚠️ | Eskoriatza | 4 |
| Forêt de Azkoitia (36) ⚠️ | Azkoitia | 4 |
| Forêt de Aia (183) ⚠️ | Aia | 4 |
| Unbe ⚠️ | Eibar | 4 |
| Forêt de Deba (2) ⚠️ | Deba | 3 |
| Chillida Leku ⚠️ | Hernani | 3 |
| Otxoki parkea ⚠️ | Donostia / San Sebastián | 3 |
| Santa Barbara parkea ⚠️ | Arrasate / Mondragón | 3 |
| Forêt de Arrasate / Mondragón (2) ⚠️ | Arrasate / Mondragón | 3 |
| Forêt de Urretxu (8) ⚠️ | Urretxu | 3 |
| Forêt de Urretxu (23) ⚠️ | Urretxu | 3 |
| Forêt de Urretxu (32) ⚠️ | Urretxu | 3 |
| Parque Eduardo Chillida ⚠️ | Errenteria | 3 |
| Forêt de Arrasate / Mondragón (4) ⚠️ | Arrasate / Mondragón | 3 |
| Forêt de Mendaro (23) ⚠️ | Mendaro | 3 |
| Forêt de Mendaro (30) ⚠️ | Mendaro | 3 |
| Forêt de Mutriku (56) ⚠️ | Mutriku | 3 |
| Forêt de Mendaro (37) ⚠️ | Mendaro | 3 |
| Forêt de Deba (57) ⚠️ | Deba | 3 |
| Forêt de Deba (62) ⚠️ | Deba | 3 |
| Forêt de Elgeta ⚠️ | Elgeta | 3 |
| Forêt de Eibar (19) ⚠️ | Eibar | 3 |
| Forêt de Mendaro (50) ⚠️ | Mendaro | 3 |
| Forêt de Mendaro (78) ⚠️ | Mendaro | 3 |
| Forêt de Elgeta (2) ⚠️ | Elgeta | 3 |
| Forêt de Gipuzkoako Partzuergo Txikia ⚠️ | Gipuzkoako Partzuergo Txikia | 3 |
| Forêt de Irun (4) ⚠️ | Irun | 3 |
| Forêt de Irun (18) ⚠️ | Irun | 3 |
| Forêt de Donostia / San Sebastián (22) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Donostia / San Sebastián (36) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Donostia / San Sebastián (40) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Donostia / San Sebastián (41) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Donostia / San Sebastián (49) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Donostia / San Sebastián (53) ⚠️ | Donostia / San Sebastián | 3 |
| Bois de Donostia / San Sebastián (146) ⚠️ | Donostia / San Sebastián | 3 |
| Bois de Irun (22) ⚠️ | Irun | 3 |
| Forêt de Irun (39) ⚠️ | Irun | 3 |
| Bois de Irun (35) ⚠️ | Irun | 3 |
| Forêt de Irun (43) ⚠️ | Irun | 3 |
| Bois de Hondarribia (28) ⚠️ | Hondarribia | 3 |
| Forêt de Hondarribia (30) ⚠️ | Hondarribia | 3 |
| Forêt de Lezo (2) ⚠️ | Lezo | 3 |
| Forêt de Lezo (4) ⚠️ | Lezo | 3 |
| Forêt de Pasaia (9) ⚠️ | Pasaia | 3 |
| Bois de Lezo (4) ⚠️ | Lezo | 3 |
| Bois de Oiartzun (5) ⚠️ | Oiartzun | 3 |
| Forêt de Irun (58) ⚠️ | Irun | 3 |
| Bois de Pasaia (8) ⚠️ | Pasaia | 3 |
| Forêt de Oiartzun (18) ⚠️ | Oiartzun | 3 |
| Forêt de Hernani (15) ⚠️ | Hernani | 3 |
| Forêt de Oiartzun (47) ⚠️ | Oiartzun | 3 |
| Forêt de Oiartzun (72) ⚠️ | Oiartzun | 3 |
| Forêt de Oiartzun (84) ⚠️ | Oiartzun | 3 |
| Forêt de Errenteria (20) ⚠️ | Errenteria | 3 |
| Forêt de Errenteria (21) ⚠️ | Errenteria | 3 |
| Bois de Deba ⚠️ | Deba | 3 |
| Forêt de Hondarribia (55) ⚠️ | Hondarribia | 3 |
| Forêt de Zumarraga (9) ⚠️ | Zumarraga | 3 |
| Forêt de Usurbil (21) ⚠️ | Usurbil | 3 |
| Forêt de Oiartzun (102) ⚠️ | Oiartzun | 3 |
| Forêt de Deba (98) ⚠️ | Deba | 3 |
| Forêt de Deba (100) ⚠️ | Deba | 3 |
| Forêt de Bidania-Goiatz ⚠️ | Bidania-Goiatz | 3 |
| Forêt de Azkoitia (35) ⚠️ | Azkoitia | 3 |
| Arrionako kortarria ⚠️ | Oñati | 3 |
| Forêt de Elgoibar (45) ⚠️ | Elgoibar | 3 |
| Forêt de Eskoriatza (25) ⚠️ | Eskoriatza | 3 |
| Forêt de Oñati (63) ⚠️ | Oñati | 3 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (3) ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 3 |
| Bois de Antzuola (5) ⚠️ | Antzuola | 3 |
| Bois de Usurbil (2) ⚠️ | Usurbil | 3 |
| Forêt de Aia (21) ⚠️ | Aia | 3 |
| Forêt de Aia (24) ⚠️ | Aia | 3 |
| Forêt de Aia (34) ⚠️ | Aia | 3 |
| Forêt de Aia (52) ⚠️ | Aia | 3 |
| Forêt de Asteasu (16) ⚠️ | Asteasu | 3 |
| Forêt de Aia (60) ⚠️ | Aia | 3 |
| Forêt de Errezil (17) ⚠️ | Errezil | 3 |
| Forêt de Errezil (18) ⚠️ | Errezil | 3 |
| Forêt de Albiztur (7) ⚠️ | Albiztur | 3 |
| Forêt de Aia (111) ⚠️ | Aia | 3 |
| Forêt de Usurbil (37) ⚠️ | Usurbil | 3 |
| Forêt de Aduna (53) ⚠️ | Aduna | 3 |
| Forêt de Zizurkil (27) ⚠️ | Zizurkil | 3 |
| Forêt de Zizurkil (28) ⚠️ | Zizurkil | 3 |
| Forêt de Donostia / San Sebastián (88) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Zizurkil (40) ⚠️ | Zizurkil | 3 |
| Forêt de Asteasu (37) ⚠️ | Asteasu | 3 |
| Forêt de Asteasu (56) ⚠️ | Asteasu | 3 |
| Forêt de Asteasu (57) ⚠️ | Asteasu | 3 |
| Bois de Getaria (14) ⚠️ | Getaria | 3 |
| Forêt de Alkiza (3) ⚠️ | Alkiza | 3 |
| Forêt de Larraul (8) ⚠️ | Larraul | 3 |
| Forêt de Aia (142) ⚠️ | Aia | 3 |
| Forêt de Asteasu (85) ⚠️ | Asteasu | 3 |
| Forêt de Zarautz (12) ⚠️ | Zarautz | 3 |
| Forêt de Aia (146) ⚠️ | Aia | 3 |
| Forêt de Zarautz (19) ⚠️ | Zarautz | 3 |
| Forêt de Asteasu (88) ⚠️ | Asteasu | 3 |
| Forêt de Zizurkil (98) ⚠️ | Zizurkil | 3 |
| Bois de Getaria (21) ⚠️ | Getaria | 3 |
| Bois de Getaria (101) ⚠️ | Getaria | 3 |
| Bois de Getaria (176) ⚠️ | Getaria | 3 |
| Bois de Zestoa (4) ⚠️ | Zumaia | 3 |
| Bois de Zumaia (64) ⚠️ | Zumaia | 3 |
| Bois de Zumaia (95) ⚠️ | Zumaia | 3 |
| Bois de Aizarnazabal (6) ⚠️ | Zumaia | 3 |
| Bois de Donostia / San Sebastián (190) ⚠️ | Donostia / San Sebastián | 3 |
| Forêt de Oiartzun (111) ⚠️ | Oiartzun | 3 |
| Forêt de Oiartzun (112) ⚠️ | Oiartzun | 3 |
| Forêt de Aretxabaleta (16) ⚠️ | Aretxabaleta | 3 |
| Forêt de Aretxabaleta (19) ⚠️ | Aretxabaleta | 3 |
| Forêt de Arrasate / Mondragón (17) ⚠️ | Arrasate / Mondragón | 3 |
| Forêt de Arrasate / Mondragón (19) ⚠️ | Arrasate / Mondragón | 3 |
| Forêt de Oñati (75) ⚠️ | Oñati | 3 |
| Forêt de Oñati (85) ⚠️ | Oñati | 3 |
| Forêt de Bergara (38) ⚠️ | Bergara | 3 |
| Forêt de Bergara (40) ⚠️ | Bergara | 3 |
| Forêt de Oiartzun (115) ⚠️ | Oiartzun | 3 |
| Forêt de Oiartzun (133) ⚠️ | Oiartzun | 3 |
| Bois de Enirio-Aralarko Mankomunitatea (14) ⚠️ | Enirio-Aralarko Mankomunitatea | 3 |
| Forêt de Eibar (37) ⚠️ | Eibar | 3 |
| Forêt de Eskoriatza (63) ⚠️ | Eskoriatza | 3 |
| Forêt de Aia (179) ⚠️ | Aia | 3 |
| Iturrarte ⚠️ | Donostia / San Sebastián | 3 |
| Arizbakarraga ⚠️ | Eibar | 3 |
| Mirandaola ⚠️ | Legazpi | 2 |
| Forêt de Deba (3) ⚠️ | Deba | 2 |
| Forêt de Deba (7) ⚠️ | Deba | 2 |
| Forêt de Eibar (2) ⚠️ | Eibar | 2 |
| Forêt de Eibar (3) ⚠️ | Eibar | 2 |
| Amaiur parkea ⚠️ | Donostia / San Sebastián | 2 |
| Harria parkea ⚠️ | Donostia / San Sebastián | 2 |
| Jose Manuel Zamarreño parkea ⚠️ | Errenteria | 2 |
| Listorreta ⚠️ | Errenteria | 2 |
| Elosegi parkea ⚠️ | Tolosa | 2 |
| Siustegi parkea ⚠️ | Donostia / San Sebastián | 2 |
| San Martin Parkea ⚠️ | Oñati | 2 |
| Forêt de Urretxu (10) ⚠️ | Urretxu | 2 |
| Forêt de Urretxu (11) ⚠️ | Urretxu | 2 |
| Forêt de Urretxu (12) ⚠️ | Urretxu | 2 |
| Forêt de Urretxu (17) ⚠️ | Urretxu | 2 |
| Forêt de Urretxu (24) ⚠️ | Urretxu | 2 |
| Forêt de Urretxu (31) ⚠️ | Urretxu | 2 |
| Bois de Lezo ⚠️ | Lezo | 2 |
| Forêt de Ezkio-Itsaso ⚠️ | Ezkio-Itsaso | 2 |
| Forêt de Mutriku (17) ⚠️ | Mutriku | 2 |
| Forêt de Mendaro (12) ⚠️ | Mendaro | 2 |
| Forêt de Azkoitia (6) ⚠️ | Azkoitia | 2 |
| Forêt de Mutriku (25) ⚠️ | Mutriku | 2 |
| Forêt de Azpeitia (2) ⚠️ | Azpeitia | 2 |
| Forêt de Altzaga (2) ⚠️ | Altzaga | 2 |
| Forêt de Mendaro (24) ⚠️ | Mendaro | 2 |
| Forêt de Azkoitia (14) ⚠️ | Azkoitia | 2 |
| Forêt de Elgoibar (23) ⚠️ | Elgoibar | 2 |
| Forêt de Azpeitia (10) ⚠️ | Azpeitia | 2 |
| Forêt de Deba (56) ⚠️ | Deba | 2 |
| Forêt de Mutriku (58) ⚠️ | Mutriku | 2 |
| Forêt de Mutriku (59) ⚠️ | Mutriku | 2 |
| Forêt de Mutriku (65) ⚠️ | Mutriku | 2 |
| Forêt de Aia (11) ⚠️ | Aia | 2 |
| Forêt de Mendaro (65) ⚠️ | Mendaro | 2 |
| Forêt de Mendaro (68) ⚠️ | Deba | 2 |
| Forêt de Aia (14) ⚠️ | Aia | 2 |
| Forêt de Errenteria (3) ⚠️ | Errenteria | 2 |
| Forêt de Arrasate / Mondragón (11) ⚠️ | Arrasate / Mondragón | 2 |
| Forêt de Elgeta (3) ⚠️ | Elgeta | 2 |
| Zilegi basoen parkea ⚠️ | Donostia / San Sebastián | 2 |
| Matigoxotegi parkea ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Hondarribia (5) ⚠️ | Hondarribia | 2 |
| Parc de Donostia / San Sebastián (15) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (8) ⚠️ | Donostia / San Sebastián | 2 |
| Puio Parkea ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Donostia / San Sebastián (6) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Donostia / San Sebastián (8) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Irun (19) ⚠️ | Irun | 2 |
| Bois de Legazpi ⚠️ | Legazpi | 2 |
| Bois de Legazpi (2) ⚠️ | Legazpi | 2 |
| Forêt de Donostia / San Sebastián (10) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (12) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (14) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (20) ⚠️ | Donostia / San Sebastián | 2 |
| Parc de Hondarribia (2) ⚠️ | Hondarribia | 2 |
| Forêt de Donostia / San Sebastián (25) ⚠️ | Donostia / San Sebastián | 2 |
| Parc de Donostia / San Sebastián (28) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Donostia / San Sebastián (81) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Donostia / San Sebastián (107) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (46) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (47) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (52) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (56) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Hernani (6) ⚠️ | Hernani | 2 |
| Forêt de Donostia / San Sebastián (58) ⚠️ | Donostia / San Sebastián | 2 |
| Ave Maria Parkea ⚠️ | Hernani | 2 |
| Forêt de Getaria (3) ⚠️ | Getaria | 2 |
| Bois de Donostia / San Sebastián (168) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Irun (29) ⚠️ | Irun | 2 |
| Bois de Hondarribia (13) ⚠️ | Hondarribia | 2 |
| Bois de Irun (24) ⚠️ | Irun | 2 |
| Forêt de Irun (30) ⚠️ | Irun | 2 |
| Bois de Irun (32) ⚠️ | Irun | 2 |
| Bois de Irun (34) ⚠️ | Irun | 2 |
| Forêt de Irun (41) ⚠️ | Irun | 2 |
| Forêt de Irun (44) ⚠️ | Irun | 2 |
| Bois de Irun (39) ⚠️ | Irun | 2 |
| Parc de Hondarribia (3) ⚠️ | Hondarribia | 2 |
| Bois de Hondarribia (23) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (11) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (14) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (27) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (32) ⚠️ | Hondarribia | 2 |
| Bois de Hondarribia (36) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (41) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (46) ⚠️ | Hondarribia | 2 |
| Forêt de Hondarribia (50) ⚠️ | Hondarribia | 2 |
| Forêt de Lezo ⚠️ | Lezo | 2 |
| Bois de Lezo (5) ⚠️ | Lezo | 2 |
| Bois de Hondarribia (38) ⚠️ | Hondarribia | 2 |
| Bois de Oiartzun (2) ⚠️ | Oiartzun | 2 |
| Bois de Lezo (13) ⚠️ | Lezo | 2 |
| Forêt de Lezo (16) ⚠️ | Lezo | 2 |
| Forêt de Lezo (17) ⚠️ | Lezo | 2 |
| Forêt de Oiartzun (8) ⚠️ | Oiartzun | 2 |
| Bois de Irun (49) ⚠️ | Irun | 2 |
| Forêt de Oñati (2) ⚠️ | Oñati | 2 |
| Bois de Irun (56) ⚠️ | Irun | 2 |
| Forêt de Irun (67) ⚠️ | Irun | 2 |
| Forêt de Oiartzun (23) ⚠️ | Oiartzun | 2 |
| Bois de Oiartzun (7) ⚠️ | Oiartzun | 2 |
| Forêt de Oiartzun (30) ⚠️ | Oiartzun | 2 |
| Bois de Oiartzun (19) ⚠️ | Oiartzun | 2 |
| Forêt de Errenteria (7) ⚠️ | Errenteria | 2 |
| Forêt de Hernani (22) ⚠️ | Hernani | 2 |
| Forêt de Oiartzun (45) ⚠️ | Oiartzun | 2 |
| Forêt de Oiartzun (60) ⚠️ | Oiartzun | 2 |
| Forêt de Astigarraga (10) ⚠️ | Astigarraga | 2 |
| Bois de Oiartzun (39) ⚠️ | Oiartzun | 2 |
| Forêt de Oiartzun (70) ⚠️ | Oiartzun | 2 |
| Bois de Oiartzun (45) ⚠️ | Oiartzun | 2 |
| Forêt de Oiartzun (79) ⚠️ | Oiartzun | 2 |
| Forêt de Oiartzun (81) ⚠️ | Oiartzun | 2 |
| Forêt de Astigarraga (14) ⚠️ | Astigarraga | 2 |
| Forêt de Astigarraga (17) ⚠️ | Astigarraga | 2 |
| Forêt de Astigarraga (19) ⚠️ | Astigarraga | 2 |
| Forêt de Errenteria (27) ⚠️ | Errenteria | 2 |
| Forêt de Ataun (10) ⚠️ | Ataun | 2 |
| Forêt de Ataun (19) ⚠️ | Ataun | 2 |
| Forêt de Oiartzun (99) ⚠️ | Oiartzun | 2 |
| Parc de Errenteria (11) ⚠️ | Errenteria | 2 |
| Forêt de Hernani (26) ⚠️ | Hernani | 2 |
| Forêt de Zestoa (15) ⚠️ | Zestoa | 2 |
| Bois de Enirio-Aralarko Mankomunitatea (6) ⚠️ | Enirio-Aralarko Mankomunitatea | 2 |
| Bois de Enirio-Aralarko Mankomunitatea (9) ⚠️ | Enirio-Aralarko Mankomunitatea | 2 |
| Bois de Ataun ⚠️ | Ataun | 2 |
| Bois de Tolosa ⚠️ | Tolosa | 2 |
| Forêt de Legazpi (11) ⚠️ | Legazpi | 2 |
| Bois de Mutriku (6) ⚠️ | Mutriku | 2 |
| Bois de Mutriku (8) ⚠️ | Mutriku | 2 |
| Forêt de Hernani (32) ⚠️ | Hernani | 2 |
| Añorga Txikiko Parkea ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Deba (101) ⚠️ | Deba | 2 |
| Bois de Hondarribia (42) ⚠️ | Hondarribia | 2 |
| Forêt de Leaburu (4) ⚠️ | Leaburu | 2 |
| Izarraizgo Atea ⚠️ | Azpeitia | 2 |
| Forêt de Tolosa (16) ⚠️ | Tolosa | 2 |
| Forêt de Eibar (28) ⚠️ | Eibar | 2 |
| Forêt de Azkoitia (34) ⚠️ | Azkoitia | 2 |
| Forêt de Azpeitia (25) ⚠️ | Azpeitia | 2 |
| Gorostiarango kortarria ⚠️ | Oñati | 2 |
| Forêt de Oñati (21) ⚠️ | Oñati | 2 |
| Forêt de Oñati (49) ⚠️ | Oñati | 2 |
| Araxesko artadi kantauriarra ⚠️ | Lizartza | 2 |
| Bois de Eibar (4) ⚠️ | Eibar | 2 |
| Forêt de Oñati (67) ⚠️ | Oñati | 2 |
| Bois de Azpeitia (5) ⚠️ | Azpeitia | 2 |
| Bois de Azpeitia (9) ⚠️ | Azpeitia | 2 |
| Bois de Zarautz (3) ⚠️ | Getaria | 2 |
| Bois de Aia (2) ⚠️ | Aia | 2 |
| Forêt de Antzuola (15) ⚠️ | Antzuola | 2 |
| Forêt de Antzuola (19) ⚠️ | Antzuola | 2 |
| Forêt de Antzuola (26) ⚠️ | Antzuola | 2 |
| Forêt de Antzuola (27) ⚠️ | Antzuola | 2 |
| Forêt de Albiztur (6) ⚠️ | Albiztur | 2 |
| Forêt de Andoain (7) ⚠️ | Andoain | 2 |
| Forêt de Eibar (29) ⚠️ | Eibar | 2 |
| Forêt de Hernani (38) ⚠️ | Hernani | 2 |
| Forêt de Aia (23) ⚠️ | Aia | 2 |
| Forêt de Aia (27) ⚠️ | Aia | 2 |
| Forêt de Aia (28) ⚠️ | Aia | 2 |
| Forêt de Asteasu (14) ⚠️ | Asteasu | 2 |
| Forêt de Asteasu (18) ⚠️ | Asteasu | 2 |
| Forêt de Aia (72) ⚠️ | Aia | 2 |
| Forêt de Aia (74) ⚠️ | Aia | 2 |
| Forêt de Aia (77) ⚠️ | Aia | 2 |
| Forêt de Aia (79) ⚠️ | Aia | 2 |
| Forêt de Asteasu (30) ⚠️ | Aia | 2 |
| Forêt de Errezil (24) ⚠️ | Errezil | 2 |
| Forêt de Errezil (31) ⚠️ | Errezil | 2 |
| Forêt de Errezil (33) ⚠️ | Errezil | 2 |
| Forêt de Aia (86) ⚠️ | Aia | 2 |
| Forêt de Aia (87) ⚠️ | Aia | 2 |
| Forêt de Aia (88) ⚠️ | Aia | 2 |
| Forêt de Aia (90) ⚠️ | Aia | 2 |
| Forêt de Aia (116) ⚠️ | Aia | 2 |
| Forêt de Aia (126) ⚠️ | Aia | 2 |
| Santio Erreka ⚠️ | Aia | 2 |
| Forêt de Zizurkil (9) ⚠️ | Zizurkil | 2 |
| Forêt de Aduna (15) ⚠️ | Aduna | 2 |
| Forêt de Aduna (25) ⚠️ | Andoain | 2 |
| Forêt de Aduna (27) ⚠️ | Aduna | 2 |
| Forêt de Aduna (34) ⚠️ | Aduna | 2 |
| Forêt de Zizurkil (15) ⚠️ | Zizurkil | 2 |
| Forêt de Aduna (50) ⚠️ | Zizurkil | 2 |
| Forêt de Aduna (51) ⚠️ | Zizurkil | 2 |
| Forêt de Andoain (31) ⚠️ | Andoain | 2 |
| Forêt de Usurbil (33) ⚠️ | Usurbil | 2 |
| Forêt de Usurbil (34) ⚠️ | Usurbil | 2 |
| Forêt de Andoain (64) ⚠️ | Andoain | 2 |
| Forêt de Donostia / San Sebastián (92) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Donostia / San Sebastián (99) ⚠️ | Donostia / San Sebastián | 2 |
| Forêt de Zizurkil (52) ⚠️ | Zizurkil | 2 |
| Forêt de Villabona (14) ⚠️ | Villabona | 2 |
| Forêt de Errezil (40) ⚠️ | Errezil | 2 |
| Forêt de Asteasu (55) ⚠️ | Asteasu | 2 |
| Forêt de Larraul (6) ⚠️ | Larraul | 2 |
| Forêt de Larraul (7) ⚠️ | Larraul | 2 |
| Forêt de Alkiza (11) ⚠️ | Alkiza | 2 |
| Forêt de Zizurkil (83) ⚠️ | Zizurkil | 2 |
| Forêt de Zizurkil (89) ⚠️ | Zizurkil | 2 |
| Forêt de Zarautz (11) ⚠️ | Zarautz | 2 |
| Forêt de Zarautz (18) ⚠️ | Zarautz | 2 |
| Forêt de Zarautz (27) ⚠️ | Zarautz | 2 |
| Bois de Getaria (16) ⚠️ | Getaria | 2 |
| Forêt de Asteasu (99) ⚠️ | Asteasu | 2 |
| Forêt de Aia (153) ⚠️ | Aia | 2 |
| Forêt de Aia (161) ⚠️ | Aia | 2 |
| Forêt de Aia (164) ⚠️ | Aia | 2 |
| Forêt de Aia (167) ⚠️ | Aia | 2 |
| Bois de Getaria (102) ⚠️ | Getaria | 2 |
| Bois de Getaria (112) ⚠️ | Getaria | 2 |
| Forêt de Asteasu (123) ⚠️ | Asteasu | 2 |
| Parc de Arrasate / Mondragón (2) ⚠️ | Arrasate / Mondragón | 2 |
| Bois de Getaria (142) ⚠️ | Getaria | 2 |
| Bois de Getaria (155) ⚠️ | Getaria | 2 |
| Bois de Getaria (159) ⚠️ | Getaria | 2 |
| Bois de Zumaia (11) ⚠️ | Zumaia | 2 |
| Bois de Zumaia (35) ⚠️ | Zumaia | 2 |
| Bois de Zumaia (71) ⚠️ | Zumaia | 2 |
| Bois de Zumaia (77) ⚠️ | Zumaia | 2 |
| Forêt de Zumaia (5) ⚠️ | Zumaia | 2 |
| Bois de Zumaia (90) ⚠️ | Zumaia | 2 |
| Bois de Donostia / San Sebastián (187) ⚠️ | Donostia / San Sebastián | 2 |
| Bois de Astigarraga (47) ⚠️ | Astigarraga | 2 |
| Bois de Zestoa (15) ⚠️ | Zestoa | 2 |
| Bois de Zumaia (139) ⚠️ | Zumaia | 2 |
| Forêt de Eskoriatza (33) ⚠️ | Eskoriatza | 2 |
| Bois de Eskoriatza (2) ⚠️ | Eskoriatza | 2 |
| Bois de Eskoriatza (4) ⚠️ | Eskoriatza | 2 |
| Forêt de Eskoriatza (40) ⚠️ | Eskoriatza | 2 |
| Forêt de Aretxabaleta (18) ⚠️ | Aretxabaleta | 2 |
| Bois de Eskoriatza (11) ⚠️ | Eskoriatza | 2 |
| Forêt de Arrasate / Mondragón (16) ⚠️ | Arrasate / Mondragón | 2 |
| Forêt de Arrasate / Mondragón (21) ⚠️ | Arrasate / Mondragón | 2 |
| Forêt de Bergara (25) ⚠️ | Bergara | 2 |
| Forêt de Oñati (73) ⚠️ | Oñati | 2 |
| Forêt de Oñati (74) ⚠️ | Oñati | 2 |
| Bois de Bergara (2) ⚠️ | Bergara | 2 |
| Forêt de Bergara (33) ⚠️ | Bergara | 2 |
| Forêt de Bergara (34) ⚠️ | Bergara | 2 |
| Forêt de Bergara (36) ⚠️ | Bergara | 2 |
| Bois de Oiartzun (79) ⚠️ | Oiartzun | 2 |
| Bois de Oiartzun (80) ⚠️ | Oiartzun | 2 |
| Bois de Ataun (3) ⚠️ | Ataun | 2 |
| Bois de Irun (73) ⚠️ | Irun | 2 |
| Bois de Oiartzun (83) ⚠️ | Oiartzun | 2 |
| Forêt de Mendaro (86) ⚠️ | Mendaro | 2 |
| Forêt de Eskoriatza (65) ⚠️ | Eskoriatza | 2 |
| Forêt de Oñati (103) ⚠️ | Oñati | 2 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (9) ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 2 |
| Forêt de Aia (186) ⚠️ | Aia | 2 |
| Tekniker ⚠️ | Eibar | 2 |
| Parc de Elgoibar ⚠️ | Elgoibar | 1 |
| Forêt de Mutriku (2) ⚠️ | Mutriku | 1 |
| Forêt de Mutriku (5) ⚠️ | Mutriku | 1 |
| Forêt de Mutriku (6) ⚠️ | Mutriku | 1 |
| Forêt de Elgoibar ⚠️ | Elgoibar | 1 |
| Forêt de Elgoibar (2) ⚠️ | Elgoibar | 1 |
| Ibargain parkea ⚠️ | Oiartzun | 1 |
| Sarjia Parkea ⚠️ | Irun | 1 |
| Murgia parkea ⚠️ | Astigarraga | 1 |
| Dolores Ibarruri parkea ⚠️ | Donostia / San Sebastián | 1 |
| Zabalarreta parkea ⚠️ | Tolosa | 1 |
| Parc de Ordizia (2) ⚠️ | Ordizia | 1 |
| Nafarroa parkea ⚠️ | Errenteria | 1 |
| Igartza ⚠️ | Beasain | 1 |
| Soroxarta parkea ⚠️ | Irun | 1 |
| Mentxu Gal Lorategiak ⚠️ | Donostia / San Sebastián | 1 |
| Arruene parkea ⚠️ | Arrasate / Mondragón | 1 |
| Forêt de Tolosa (3) ⚠️ | Tolosa | 1 |
| Forêt de Urretxu ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (2) ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (5) ⚠️ | Urretxu | 1 |
| Bois de Urretxu (2) ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (14) ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (16) ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (22) ⚠️ | Urretxu | 1 |
| Forêt de Urretxu (29) ⚠️ | Urretxu | 1 |
| Bois de Eibar (2) ⚠️ | Eibar | 1 |
| Ondarreta parkea ⚠️ | Donostia / San Sebastián | 1 |
| Monterron parkea ⚠️ | Arrasate / Mondragón | 1 |
| Parc de Arrasate / Mondragón ⚠️ | Arrasate / Mondragón | 1 |
| Forêt de Lazkao ⚠️ | Lazkao | 1 |
| Parc de Donostia / San Sebastián (10) ⚠️ | Donostia / San Sebastián | 1 |
| Marianton parkea ⚠️ | Zumaia | 1 |
| Forêt de Mendaro (6) ⚠️ | Mendaro | 1 |
| Forêt de Deba (14) ⚠️ | Deba | 1 |
| Forêt de Mutriku (18) ⚠️ | Mutriku | 1 |
| Forêt de Berastegi (3) ⚠️ | Berastegi | 1 |
| Forêt de Deba (18) ⚠️ | Deba | 1 |
| Forêt de Deba (21) ⚠️ | Deba | 1 |
| Forêt de Legazpi (3) ⚠️ | Legazpi | 1 |
| Forêt de Mendaro (20) ⚠️ | Mendaro | 1 |
| Forêt de Deba (36) ⚠️ | Deba | 1 |
| Forêt de Elgoibar (18) ⚠️ | Elgoibar | 1 |
| Forêt de Deba (43) ⚠️ | Deba | 1 |
| Forêt de Altzo (4) ⚠️ | Altzo | 1 |
| Forêt de Mutriku (43) ⚠️ | Mutriku | 1 |
| Forêt de Eibar (13) ⚠️ | Eibar | 1 |
| Forêt de Azpeitia (8) ⚠️ | Azpeitia | 1 |
| Forêt de Mutriku (46) ⚠️ | Mutriku | 1 |
| Forêt de Eibar (14) ⚠️ | Eibar | 1 |
| Forêt de Mutriku (50) ⚠️ | Mutriku | 1 |
| Forêt de Mendaro (33) ⚠️ | Mendaro | 1 |
| Forêt de Eibar (15) ⚠️ | Eibar | 1 |
| Forêt de Mutriku (52) ⚠️ | Mutriku | 1 |
| Forêt de Mendaro (34) ⚠️ | Mendaro | 1 |
| Forêt de Mutriku (54) ⚠️ | Mutriku | 1 |
| Forêt de Beasain (3) ⚠️ | Beasain | 1 |
| Forêt de Elgoibar (29) ⚠️ | Elgoibar | 1 |
| Forêt de Urretxu (41) ⚠️ | Urretxu | 1 |
| Forêt de Altzo (6) ⚠️ | Altzo | 1 |
| Forêt de Mendaro (45) ⚠️ | Mendaro | 1 |
| Forêt de Deba (63) ⚠️ | Deba | 1 |
| Forêt de Ibarra (2) ⚠️ | Ibarra | 1 |
| Forêt de Deba (64) ⚠️ | Azkoitia | 1 |
| Forêt de Tolosa (11) ⚠️ | Tolosa | 1 |
| Forêt de Deba (66) ⚠️ | Deba | 1 |
| Forêt de Urretxu (43) ⚠️ | Urretxu | 1 |
| Forêt de Mendaro (51) ⚠️ | Mendaro | 1 |
| Forêt de Deba (73) ⚠️ | Deba | 1 |
| Forêt de Mendaro (56) ⚠️ | Mendaro | 1 |
| Forêt de Mutriku (67) ⚠️ | Mutriku | 1 |
| Forêt de Mendaro (61) ⚠️ | Mendaro | 1 |
| Forêt de Mutriku (74) ⚠️ | Mutriku | 1 |
| Forêt de Mendaro (70) ⚠️ | Mendaro | 1 |
| Forêt de Mutriku (79) ⚠️ | Mutriku | 1 |
| Forêt de Urretxu (48) ⚠️ | Urretxu | 1 |
| Forêt de Elgoibar (38) ⚠️ | Elgoibar | 1 |
| Forêt de Deba (91) ⚠️ | Deba | 1 |
| Forêt de Mendaro (80) ⚠️ | Mendaro | 1 |
| Forêt de Mutriku (84) ⚠️ | Mutriku | 1 |
| Forêt de Mendaro (82) ⚠️ | Mendaro | 1 |
| Forêt de Hernani (6) ⚠️ | Hernani | 1 |
| Forêt de Hernani (8) ⚠️ | Hernani | 1 |
| Forêt de Errenteria (4) ⚠️ | Errenteria | 1 |
| Forêt de Hernani (9) ⚠️ | Hernani | 1 |
| Forêt de Mendaro (85) ⚠️ | Mendaro | 1 |
| Txaparrene parkea ⚠️ | Donostia / San Sebastián | 1 |
| Maritxu Guler parkea ⚠️ | Donostia / San Sebastián | 1 |
| Castelao parkea ⚠️ | Donostia / San Sebastián | 1 |
| Gibeleta Parkea ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (3) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (4) ⚠️ | Hondarribia | 1 |
| Parc de Zumarraga (14) ⚠️ | Zumarraga | 1 |
| Oroimenaren lorategia ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián ⚠️ | Donostia / San Sebastián | 1 |
| Serafin Baroja parkea ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Irun ⚠️ | Irun | 1 |
| Forêt de Irun (2) ⚠️ | Irun | 1 |
| Forêt de Irun (3) ⚠️ | Irun | 1 |
| Bois de Donostia / San Sebastián (3) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (6) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Irun (5) ⚠️ | Irun | 1 |
| Forêt de Irun (6) ⚠️ | Irun | 1 |
| Forêt de Irun (7) ⚠️ | Irun | 1 |
| Forêt de Irun (9) ⚠️ | Irun | 1 |
| Forêt de Irun (10) ⚠️ | Irun | 1 |
| Bois de Irun (5) ⚠️ | Irun | 1 |
| Bois de Irun (6) ⚠️ | Irun | 1 |
| Bois de Irun (8) ⚠️ | Irun | 1 |
| Bois de Irun (9) ⚠️ | Irun | 1 |
| Forêt de Irun (14) ⚠️ | Irun | 1 |
| Forêt de Irun (16) ⚠️ | Irun | 1 |
| Arrobitxulo parkea ⚠️ | Donostia / San Sebastián | 1 |
| Parc de Donostia / San Sebastián (22) ⚠️ | Donostia / San Sebastián | 1 |
| Oletako behatokia ⚠️ | Donostia / San Sebastián | 1 |
| Parc de Donostia / San Sebastián (25) ⚠️ | Donostia / San Sebastián | 1 |
| Arkazieta parkea ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Irun (13) ⚠️ | Irun | 1 |
| Bois de Irun (14) ⚠️ | Irun | 1 |
| Bois de Donostia / San Sebastián (5) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Irun (19) ⚠️ | Irun | 1 |
| Bois de Donostia / San Sebastián (7) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (10) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (11) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (13) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (14) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (16) ⚠️ | Donostia / San Sebastián | 1 |
| Miramar parkea - Parque de Miramar ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (24) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (25) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (11) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (29) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (30) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (16) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (17) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (34) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (35) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (29) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (41) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (42) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (45) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (34) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (50) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (52) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (54) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (55) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (57) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (37) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (65) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (66) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (69) ⚠️ | Donostia / San Sebastián | 1 |
| Parc de Pasaia (2) ⚠️ | Pasaia | 1 |
| Bois de Donostia / San Sebastián (72) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (80) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (83) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (42) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (84) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (92) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (95) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (105) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (108) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (110) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (111) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (112) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (116) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (118) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (121) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (48) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (124) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Hernani (13) ⚠️ | Hernani | 1 |
| Toki Alai parkea ⚠️ | Pasaia | 1 |
| Bois de Pasaia (3) ⚠️ | Pasaia | 1 |
| Bois de Pasaia (4) ⚠️ | Pasaia | 1 |
| Bois de Donostia / San Sebastián (126) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (127) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Mutriku (2) ⚠️ | Mutriku | 1 |
| Bois de Donostia / San Sebastián (142) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (143) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (145) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Hernani (5) ⚠️ | Hernani | 1 |
| Bois de Donostia / San Sebastián (147) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Getaria (2) ⚠️ | Getaria | 1 |
| Forêt de Zumaia (2) ⚠️ | Zumaia | 1 |
| Forêt de Zumaia (3) ⚠️ | Zumaia | 1 |
| Forêt de Getaria (4) ⚠️ | Getaria | 1 |
| Forêt de Irun (28) ⚠️ | Irun | 1 |
| Parc de Azpeitia (4) ⚠️ | Azpeitia | 1 |
| Bois de Hernani (7) ⚠️ | Hernani | 1 |
| Bois de Hernani (10) ⚠️ | Hernani | 1 |
| Bois de Hernani (16) ⚠️ | Hernani | 1 |
| Bois de Hernani (20) ⚠️ | Hernani | 1 |
| Bois de Donostia / San Sebastián (151) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Astigarraga (2) ⚠️ | Astigarraga | 1 |
| Parc de Astigarraga ⚠️ | Astigarraga | 1 |
| Bois de Astigarraga (4) ⚠️ | Astigarraga | 1 |
| Bois de Donostia / San Sebastián (153) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (61) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Usurbil (8) ⚠️ | Usurbil | 1 |
| Forêt de Donostia / San Sebastián (62) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (64) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (65) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (161) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (164) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (68) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (167) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (169) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Hondarribia (6) ⚠️ | Hondarribia | 1 |
| Bois de Irun (20) ⚠️ | Irun | 1 |
| Bois de Hondarribia (10) ⚠️ | Hondarribia | 1 |
| Bois de Irun (21) ⚠️ | Irun | 1 |
| Bois de Irun (23) ⚠️ | Irun | 1 |
| Bois de Hondarribia (12) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (15) ⚠️ | Hondarribia | 1 |
| Forêt de Irun (31) ⚠️ | Irun | 1 |
| Forêt de Irun (32) ⚠️ | Irun | 1 |
| Forêt de Irun (36) ⚠️ | Irun | 1 |
| Bois de Irun (31) ⚠️ | Irun | 1 |
| Bois de Irun (33) ⚠️ | Irun | 1 |
| Forêt de Pasaia (2) ⚠️ | Pasaia | 1 |
| Bois de Hondarribia (20) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (21) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (24) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (25) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (12) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (29) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (31) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (32) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (33) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (20) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (21) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (23) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (28) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (35) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (38) ⚠️ | Hondarribia | 1 |
| Forêt de Hondarribia (44) ⚠️ | Hondarribia | 1 |
| Forêt de Pasaia (6) ⚠️ | Pasaia | 1 |
| Forêt de Lezo (3) ⚠️ | Lezo | 1 |
| Forêt de Hondarribia (51) ⚠️ | Hondarribia | 1 |
| Bois de Hondarribia (37) ⚠️ | Hondarribia | 1 |
| Bois de Lezo (3) ⚠️ | Lezo | 1 |
| Forêt de Lezo (6) ⚠️ | Lezo | 1 |
| Bois de Irun (41) ⚠️ | Irun | 1 |
| Forêt de Pasaia (11) ⚠️ | Pasaia | 1 |
| Forêt de Lezo (9) ⚠️ | Lezo | 1 |
| Forêt de Lezo (10) ⚠️ | Lezo | 1 |
| Forêt de Lezo (13) ⚠️ | Lezo | 1 |
| Bois de Lezo (11) ⚠️ | Lezo | 1 |
| Bois de Lezo (12) ⚠️ | Lezo | 1 |
| Forêt de Lezo (15) ⚠️ | Lezo | 1 |
| Bois de Oiartzun (4) ⚠️ | Oiartzun | 1 |
| Bois de Lezo (15) ⚠️ | Lezo | 1 |
| Forêt de Lezo (19) ⚠️ | Lezo | 1 |
| Forêt de Irun (48) ⚠️ | Irun | 1 |
| Bois de Irun (44) ⚠️ | Irun | 1 |
| Bois de Irun (45) ⚠️ | Irun | 1 |
| Bois de Irun (47) ⚠️ | Irun | 1 |
| Bois de Irun (48) ⚠️ | Irun | 1 |
| Forêt de Irun (56) ⚠️ | Irun | 1 |
| Forêt de Irun (57) ⚠️ | Irun | 1 |
| Bois de Astigarraga (10) ⚠️ | Astigarraga | 1 |
| Forêt de Irun (64) ⚠️ | Irun | 1 |
| Bois de Irun (50) ⚠️ | Irun | 1 |
| Bois de Astigarraga (11) ⚠️ | Astigarraga | 1 |
| Bois de Irun (51) ⚠️ | Irun | 1 |
| Bois de Irun (53) ⚠️ | Irun | 1 |
| Forêt de Oiartzun (19) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (24) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (9) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (26) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (28) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (12) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (32) ⚠️ | Oiartzun | 1 |
| Bois de Irun (63) ⚠️ | Irun | 1 |
| Forêt de Oiartzun (34) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (35) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (15) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (17) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (18) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (21) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (22) ⚠️ | Oiartzun | 1 |
| Forêt de Astigarraga (6) ⚠️ | Astigarraga | 1 |
| Forêt de Oiartzun (38) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (41) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (46) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (51) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (53) ⚠️ | Oiartzun | 1 |
| Forêt de Irun (71) ⚠️ | Irun | 1 |
| Bois de Oiartzun (25) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (29) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (31) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (32) ⚠️ | Oiartzun | 1 |
| Barrengoloia ⚠️ | Errenteria | 1 |
| Bois de Astigarraga (12) ⚠️ | Astigarraga | 1 |
| Bois de Oiartzun (35) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (36) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (37) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (71) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (53) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (60) ⚠️ | Oiartzun | 1 |
| Forêt de Oiartzun (85) ⚠️ | Oiartzun | 1 |
| Bois de Oiartzun (63) ⚠️ | Oiartzun | 1 |
| Forêt de Astigarraga (11) ⚠️ | Astigarraga | 1 |
| Forêt de Errenteria (13) ⚠️ | Errenteria | 1 |
| Forêt de Astigarraga (15) ⚠️ | Astigarraga | 1 |
| Bois de Astigarraga (30) ⚠️ | Astigarraga | 1 |
| Forêt de Astigarraga (18) ⚠️ | Astigarraga | 1 |
| Bois de Donostia / San Sebastián (172) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Errenteria (19) ⚠️ | Errenteria | 1 |
| Forêt de Errenteria (22) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (9) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (10) ⚠️ | Errenteria | 1 |
| Bois de Astigarraga (33) ⚠️ | Astigarraga | 1 |
| Bois de Astigarraga (34) ⚠️ | Astigarraga | 1 |
| Forêt de Errenteria (24) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (14) ⚠️ | Errenteria | 1 |
| Forêt de Oiartzun (96) ⚠️ | Oiartzun | 1 |
| Forêt de Gipuzkoako Partzuergo Txikia (3) ⚠️ | Gipuzkoako Partzuergo Txikia | 1 |
| Forêt de Ataun (15) ⚠️ | Ataun | 1 |
| Forêt de Ataun (21) ⚠️ | Ataun | 1 |
| Bois de Errenteria (19) ⚠️ | Errenteria | 1 |
| Forêt de Errenteria (29) ⚠️ | Errenteria | 1 |
| Forêt de Astigarraga (21) ⚠️ | Astigarraga | 1 |
| Bois de Errenteria (24) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (26) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (29) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (32) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (38) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (39) ⚠️ | Errenteria | 1 |
| Bois de Errenteria (42) ⚠️ | Errenteria | 1 |
| Forêt de Astigarraga (22) ⚠️ | Astigarraga | 1 |
| Bois de Astigarraga (39) ⚠️ | Astigarraga | 1 |
| Bois de Astigarraga (41) ⚠️ | Astigarraga | 1 |
| Parc de Errenteria (13) ⚠️ | Errenteria | 1 |
| Alai-txoko parkea ⚠️ | Irun | 1 |
| Forêt de Hondarribia (53) ⚠️ | Hondarribia | 1 |
| Forêt de Irun (83) ⚠️ | Irun | 1 |
| Markesane parkea ⚠️ | Lezo | 1 |
| Parc de Irun (20) ⚠️ | Irun | 1 |
| Forêt de Oiartzun (100) ⚠️ | Oiartzun | 1 |
| Parc de Amezketa ⚠️ | Amezketa | 1 |
| Forêt de Hondarribia (56) ⚠️ | Hondarribia | 1 |
| Froilan Elespe parke botanikoa ⚠️ | Usurbil | 1 |
| Arsuaga enea parkea ⚠️ | Usurbil | 1 |
| Bois de Enirio-Aralarko Mankomunitatea (3) ⚠️ | Enirio-Aralarko Mankomunitatea | 1 |
| Forêt de Enirio-Aralarko Mankomunitatea (7) ⚠️ | Enirio-Aralarko Mankomunitatea | 1 |
| Bois de Enirio-Aralarko Mankomunitatea (8) ⚠️ | Enirio-Aralarko Mankomunitatea | 1 |
| Forêt de Ataun (28) ⚠️ | Ataun | 1 |
| Bois de Legazpi (3) ⚠️ | Legazpi | 1 |
| Forêt de Zumarraga (7) ⚠️ | Zumarraga | 1 |
| Forêt de Aia (17) ⚠️ | Aia | 1 |
| Parc de Usurbil (5) ⚠️ | Usurbil | 1 |
| Parc de Idiazabal ⚠️ | Idiazabal | 1 |
| Forêt de Deba (97) ⚠️ | Deba | 1 |
| Forêt de Mutriku (90) ⚠️ | Mutriku | 1 |
| Forêt de Mutriku (92) ⚠️ | Mutriku | 1 |
| Forêt de Hernani (29) ⚠️ | Hernani | 1 |
| Forêt de Hernani (30) ⚠️ | Hernani | 1 |
| Forêt de Hernani (35) ⚠️ | Hernani | 1 |
| Forêt de Hernani (37) ⚠️ | Hernani | 1 |
| Usondo parkea ⚠️ | Bergara | 1 |
| Bois de Arrasate / Mondragón ⚠️ | Arrasate / Mondragón | 1 |
| Parque Txintxardin ⚠️ | Lasarte-Oria | 1 |
| Parc de Donostia / San Sebastián (36) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Ezkio-Itsaso (7) ⚠️ | Ezkio-Itsaso | 1 |
| Parc de Hondarribia (34) ⚠️ | Hondarribia | 1 |
| Parc de Hondarribia (36) ⚠️ | Hondarribia | 1 |
| Parc de Hondarribia (45) ⚠️ | Hondarribia | 1 |
| Parc de Pasaia (4) ⚠️ | Pasaia | 1 |
| zona verde ⚠️ | Legazpi | 1 |
| Bois de Lasarte-Oria ⚠️ | Lasarte-Oria | 1 |
| Bois de Hernani (25) ⚠️ | Hernani | 1 |
| Forêt de Leaburu (3) ⚠️ | Leaburu | 1 |
| Forêt de Usurbil (22) ⚠️ | Usurbil | 1 |
| Parc de Bergara ⚠️ | Bergara | 1 |
| Parc de Hernani (2) ⚠️ | Hernani | 1 |
| Forêt de Lasarte-Oria (2) ⚠️ | Lasarte-Oria | 1 |
| Forêt de Azpeitia (26) ⚠️ | Azpeitia | 1 |
| Forêt de Azpeitia (27) ⚠️ | Azpeitia | 1 |
| Forêt de Azpeitia (29) ⚠️ | Azpeitia | 1 |
| Forêt de Oñati (4) ⚠️ | Oñati | 1 |
| Forêt de Oñati (5) ⚠️ | Oñati | 1 |
| Forêt de Oñati (6) ⚠️ | Oñati | 1 |
| Forêt de Oñati (11) ⚠️ | Oñati | 1 |
| Forêt de Oñati (12) ⚠️ | Oñati | 1 |
| Forêt de Oñati (15) ⚠️ | Oñati | 1 |
| Forêt de Oñati (19) ⚠️ | Oñati | 1 |
| Forêt de Aretxabaleta (6) ⚠️ | Aretxabaleta | 1 |
| Forêt de Oñati (30) ⚠️ | Oñati | 1 |
| Forêt de Eskoriatza (11) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (17) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (20) ⚠️ | Eskoriatza | 1 |
| Forêt de Oñati (33) ⚠️ | Oñati | 1 |
| Forêt de Oñati (34) ⚠️ | Oñati | 1 |
| Forêt de Oñati (37) ⚠️ | Oñati | 1 |
| Forêt de Oñati (42) ⚠️ | Oñati | 1 |
| Forêt de Oñati (51) ⚠️ | Oñati | 1 |
| Forêt de Oñati (53) ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 1 |
| Bois de Azpeitia ⚠️ | Azpeitia | 1 |
| Forêt de Azpeitia (31) ⚠️ | Azpeitia | 1 |
| Forêt de Oñati (56) ⚠️ | Oñati | 1 |
| Forêt de Oñati (58) ⚠️ | Oñati | 1 |
| Parc de Tolosa (5) ⚠️ | Tolosa | 1 |
| Pagamotzak ⚠️ | Tolosa | 1 |
| Forêt de Aretxabaleta (13) ⚠️ | Aretxabaleta | 1 |
| Forêt de Gipuzkoa eta Arabako Partzuergo Orokorra (5) ⚠️ | Gipuzkoa eta Arabako Partzuergo Orokorra | 1 |
| Forêt de Oñati (69) ⚠️ | Oñati | 1 |
| Forêt de Berastegi (15) ⚠️ | Berastegi | 1 |
| Forêt de Berastegi (16) ⚠️ | Berastegi | 1 |
| Forêt de Oñati (72) ⚠️ | Oñati | 1 |
| Bois de Zestoa (3) ⚠️ | Zestoa | 1 |
| Bois de Aizarnazabal ⚠️ | Aizarnazabal | 1 |
| Bois de Aizarnazabal (3) ⚠️ | Aizarnazabal | 1 |
| Bois de Azpeitia (4) ⚠️ | Azpeitia | 1 |
| Forêt de Azpeitia (35) ⚠️ | Azpeitia | 1 |
| Bois de Azpeitia (20) ⚠️ | Azpeitia | 1 |
| Bois de Azpeitia (27) ⚠️ | Azpeitia | 1 |
| Bois de Azpeitia (28) ⚠️ | Azpeitia | 1 |
| Bois de Azpeitia (30) ⚠️ | Azpeitia | 1 |
| Forêt de Deba (103) ⚠️ | Deba | 1 |
| Parc de Donostia / San Sebastián (55) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Astigarraga (25) ⚠️ | Astigarraga | 1 |
| Forêt de Antzuola (6) ⚠️ | Antzuola | 1 |
| Bois de Zarautz (5) ⚠️ | Zarautz | 1 |
| Forêt de Antzuola (7) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (12) ⚠️ | Antzuola | 1 |
| Bois de Antzuola ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (13) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (17) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (23) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (25) ⚠️ | Antzuola | 1 |
| Bois de Antzuola (7) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (29) ⚠️ | Antzuola | 1 |
| Forêt de Antzuola (30) ⚠️ | Antzuola | 1 |
| Forêt de Enirio-Aralarko Mankomunitatea (26) ⚠️ | Enirio-Aralarko Mankomunitatea | 1 |
| Udal igerilekuak ⚠️ | Aia | 1 |
| Txomin-Enea Parkea ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Hernani (27) ⚠️ | Hernani | 1 |
| Forêt de Andoain (11) ⚠️ | Andoain | 1 |
| Forêt de Urnieta (6) ⚠️ | Urnieta | 1 |
| Forêt de Urnieta (7) ⚠️ | Urnieta | 1 |
| Bois de Andoain (2) ⚠️ | Andoain | 1 |
| Bonbillobekoa Parkea ⚠️ | Zumaia | 1 |
| Parc de Beasain (2) ⚠️ | Beasain | 1 |
| Parc de Aduna ⚠️ | Aduna | 1 |
| Parc de Donostia / San Sebastián (57) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Elgoibar (46) ⚠️ | Elgoibar | 1 |
| Bois de Donostia / San Sebastián (181) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Aia (20) ⚠️ | Aia | 1 |
| Forêt de Aia (26) ⚠️ | Aia | 1 |
| Forêt de Aia (31) ⚠️ | Aia | 1 |
| Forêt de Aia (35) ⚠️ | Aia | 1 |
| Forêt de Aia (43) ⚠️ | Aia | 1 |
| Forêt de Aia (46) ⚠️ | Aia | 1 |
| Forêt de Aia (47) ⚠️ | Aia | 1 |
| Forêt de Aia (50) ⚠️ | Aia | 1 |
| Forêt de Errezil (6) ⚠️ | Errezil | 1 |
| Forêt de Asteasu (15) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (20) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (29) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (34) ⚠️ | Asteasu | 1 |
| Forêt de Errezil (21) ⚠️ | Errezil | 1 |
| Forêt de Aia (89) ⚠️ | Aia | 1 |
| Forêt de Aia (91) ⚠️ | Aia | 1 |
| Forêt de Aia (93) ⚠️ | Aia | 1 |
| Forêt de Aia (97) ⚠️ | Aia | 1 |
| Bois de Donostia / San Sebastián (182) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Aia (104) ⚠️ | Aia | 1 |
| Forêt de Aia (105) ⚠️ | Aia | 1 |
| Forêt de Aia (109) ⚠️ | Aia | 1 |
| Forêt de Aia (119) ⚠️ | Aia | 1 |
| Forêt de Usurbil (27) ⚠️ | Usurbil | 1 |
| Forêt de Aia (123) ⚠️ | Aia | 1 |
| Forêt de Aia (124) ⚠️ | Aia | 1 |
| Forêt de Aia (133) ⚠️ | Aia | 1 |
| Forêt de Andoain (25) ⚠️ | Andoain | 1 |
| Forêt de Andoain (26) ⚠️ | Andoain | 1 |
| Forêt de Aduna (14) ⚠️ | Aduna | 1 |
| Forêt de Aduna (16) ⚠️ | Aduna | 1 |
| Forêt de Aduna (17) ⚠️ | Aduna | 1 |
| Forêt de Andoain (29) ⚠️ | Andoain | 1 |
| Forêt de Aduna (40) ⚠️ | Aduna | 1 |
| Forêt de Zizurkil (19) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (21) ⚠️ | Zizurkil | 1 |
| Forêt de Usurbil (35) ⚠️ | Usurbil | 1 |
| Forêt de Usurbil (38) ⚠️ | Usurbil | 1 |
| Forêt de Asteasu (35) ⚠️ | Asteasu | 1 |
| Forêt de Villabona (12) ⚠️ | Villabona | 1 |
| Forêt de Aduna (54) ⚠️ | Aduna | 1 |
| Forêt de Andoain (43) ⚠️ | Andoain | 1 |
| Forêt de Andoain (46) ⚠️ | Andoain | 1 |
| Forêt de Andoain (62) ⚠️ | Andoain | 1 |
| Forêt de Andoain (63) ⚠️ | Andoain | 1 |
| Forêt de Andoain (65) ⚠️ | Andoain | 1 |
| Forêt de Andoain (66) ⚠️ | Andoain | 1 |
| Forêt de Zizurkil (33) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (37) ⚠️ | Zizurkil | 1 |
| Bois de Getaria (5) ⚠️ | Getaria | 1 |
| Bois de Getaria (9) ⚠️ | Getaria | 1 |
| Forêt de Donostia / San Sebastián (83) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (85) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (87) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (96) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Donostia / San Sebastián (100) ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Lasarte-Oria (3) ⚠️ | Lasarte-Oria | 1 |
| Forêt de Andoain (71) ⚠️ | Andoain | 1 |
| Forêt de Zizurkil (41) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (45) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (46) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (48) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (57) ⚠️ | Zizurkil | 1 |
| Forêt de Villabona (13) ⚠️ | Villabona | 1 |
| Forêt de Asteasu (40) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (46) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (49) ⚠️ | Asteasu | 1 |
| Forêt de Zizurkil (59) ⚠️ | Zizurkil | 1 |
| Forêt de Zestoa (17) ⚠️ | Zestoa | 1 |
| Forêt de Errezil (37) ⚠️ | Errezil | 1 |
| Forêt de Zestoa (18) ⚠️ | Zestoa | 1 |
| Bois de Deba (2) ⚠️ | Deba | 1 |
| Bois de Deba (3) ⚠️ | Deba | 1 |
| Forêt de Asteasu (52) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (53) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (54) ⚠️ | Asteasu | 1 |
| Bois de Getaria (11) ⚠️ | Getaria | 1 |
| Forêt de Asteasu (66) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (73) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (76) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (78) ⚠️ | Asteasu | 1 |
| Forêt de Alkiza (5) ⚠️ | Alkiza | 1 |
| Forêt de Alkiza (7) ⚠️ | Alkiza | 1 |
| Forêt de Alkiza (9) ⚠️ | Larraul | 1 |
| Forêt de Alkiza (10) ⚠️ | Alkiza | 1 |
| Forêt de Larraul (11) ⚠️ | Larraul | 1 |
| Bois de Getaria (15) ⚠️ | Getaria | 1 |
| Forêt de Zizurkil (74) ⚠️ | Zizurkil | 1 |
| Forêt de Asteasu (80) ⚠️ | Asteasu | 1 |
| Forêt de Zizurkil (78) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (81) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (82) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (84) ⚠️ | Asteasu | 1 |
| Forêt de Zizurkil (82) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (90) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (92) ⚠️ | Zizurkil | 1 |
| Forêt de Zizurkil (95) ⚠️ | Zizurkil | 1 |
| Forêt de Zarautz (7) ⚠️ | Zarautz | 1 |
| Forêt de Zarautz (9) ⚠️ | Zarautz | 1 |
| Forêt de Aia (139) ⚠️ | Aia | 1 |
| Forêt de Asteasu (86) ⚠️ | Asteasu | 1 |
| Forêt de Aia (143) ⚠️ | Aia | 1 |
| Forêt de Zarautz (13) ⚠️ | Zarautz | 1 |
| Forêt de Aia (145) ⚠️ | Aia | 1 |
| Forêt de Aia (148) ⚠️ | Aia | 1 |
| Forêt de Zarautz (20) ⚠️ | Zarautz | 1 |
| Forêt de Zarautz (24) ⚠️ | Zarautz | 1 |
| Forêt de Asteasu (89) ⚠️ | Asteasu | 1 |
| Forêt de Zizurkil (100) ⚠️ | Zizurkil | 1 |
| Forêt de Asteasu (92) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (101) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (102) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (105) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (106) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (111) ⚠️ | Asteasu | 1 |
| Forêt de Asteasu (113) ⚠️ | Asteasu | 1 |
| Forêt de Aia (154) ⚠️ | Aia | 1 |
| Forêt de Villabona (17) ⚠️ | Villabona | 1 |
| Bois de Getaria (22) ⚠️ | Getaria | 1 |
| Bois de Getaria (24) ⚠️ | Getaria | 1 |
| Bois de Getaria (27) ⚠️ | Getaria | 1 |
| Forêt de Aia (157) ⚠️ | Aia | 1 |
| Forêt de Zarautz (36) ⚠️ | Zarautz | 1 |
| Bois de Getaria (75) ⚠️ | Getaria | 1 |
| Bois de Getaria (78) ⚠️ | Getaria | 1 |
| Bois de Getaria (85) ⚠️ | Zumaia | 1 |
| Bois de Getaria (94) ⚠️ | Getaria | 1 |
| Bois de Getaria (98) ⚠️ | Getaria | 1 |
| Forêt de Aia (170) ⚠️ | Aia | 1 |
| Bois de Getaria (105) ⚠️ | Getaria | 1 |
| Bois de Getaria (106) ⚠️ | Getaria | 1 |
| Bois de Getaria (109) ⚠️ | Getaria | 1 |
| Bois de Getaria (110) ⚠️ | Getaria | 1 |
| Forêt de Larraul (13) ⚠️ | Larraul | 1 |
| Bois de Getaria (118) ⚠️ | Getaria | 1 |
| Bois de Getaria (131) ⚠️ | Getaria | 1 |
| Bois de Getaria (134) ⚠️ | Getaria | 1 |
| Bois de Getaria (141) ⚠️ | Getaria | 1 |
| Bois de Getaria (145) ⚠️ | Getaria | 1 |
| Bois de Getaria (150) ⚠️ | Getaria | 1 |
| Bois de Getaria (172) ⚠️ | Getaria | 1 |
| Bois de Getaria (173) ⚠️ | Getaria | 1 |
| Bois de Getaria (187) ⚠️ | Getaria | 1 |
| Bois de Getaria (199) ⚠️ | Getaria | 1 |
| Bois de Getaria (205) ⚠️ | Getaria | 1 |
| Bois de Getaria (206) ⚠️ | Getaria | 1 |
| Bois de Getaria (216) ⚠️ | Getaria | 1 |
| Bois de Getaria (217) ⚠️ | Getaria | 1 |
| Bois de Getaria (220) ⚠️ | Getaria | 1 |
| Atsobakar parkea ⚠️ | Lasarte-Oria | 1 |
| Bois de Getaria (228) ⚠️ | Getaria | 1 |
| Bois de Getaria (229) ⚠️ | Getaria | 1 |
| Bois de Getaria (230) ⚠️ | Getaria | 1 |
| Bois de Getaria (232) ⚠️ | Getaria | 1 |
| Bois de Getaria (239) ⚠️ | Getaria | 1 |
| Bois de Zumaia (13) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (15) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (36) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (38) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (40) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (49) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (53) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (54) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (57) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (61) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (63) ⚠️ | Zumaia | 1 |
| Bois de Aizarnazabal (5) ⚠️ | Aizarnazabal | 1 |
| Bois de Zumaia (69) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (72) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (76) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (80) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (81) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (83) ⚠️ | Zumaia | 1 |
| Forêt de Zumaia (7) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (101) ⚠️ | Zumaia | 1 |
| Forêt de Zumaia (11) ⚠️ | Zumaia | 1 |
| Bois de Donostia / San Sebastián (183) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (188) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (189) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (197) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (199) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Zumaia (110) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (116) ⚠️ | Zumaia | 1 |
| Andre Gobadarien Parkea ⚠️ | Astigarraga | 1 |
| Bois de Donostia / San Sebastián (202) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Zumaia (118) ⚠️ | Zumaia | 1 |
| Bois de Donostia / San Sebastián (204) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Donostia / San Sebastián (206) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Zestoa (9) ⚠️ | Zestoa | 1 |
| Bois de Zestoa (13) ⚠️ | Zestoa | 1 |
| Bois de Zestoa (14) ⚠️ | Zestoa | 1 |
| Bois de Zumaia (126) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (129) ⚠️ | Zumaia | 1 |
| Bois de Zestoa (16) ⚠️ | Zestoa | 1 |
| Bois de Zestoa (17) ⚠️ | Zestoa | 1 |
| Bois de Zumaia (131) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (132) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (133) ⚠️ | Zumaia | 1 |
| Bois de Zestoa (18) ⚠️ | Zestoa | 1 |
| Bois de Deba (5) ⚠️ | Deba | 1 |
| Bois de Zumaia (149) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (170) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (173) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (177) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (179) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (180) ⚠️ | Zumaia | 1 |
| Forêt de Usurbil (46) ⚠️ | Usurbil | 1 |
| Parc de Eskoriatza (4) ⚠️ | Eskoriatza | 1 |
| Reno plazatxoa ⚠️ | Donostia / San Sebastián | 1 |
| Forêt de Usurbil (48) ⚠️ | Usurbil | 1 |
| Parc de Usurbil (10) ⚠️ | Usurbil | 1 |
| Parc de Usurbil (11) ⚠️ | Usurbil | 1 |
| Forêt de Oiartzun (109) ⚠️ | Oiartzun | 1 |
| Bois de Donostia / San Sebastián (209) ⚠️ | Donostia / San Sebastián | 1 |
| Vaguada de Eizaga ⚠️ | Zumarraga | 1 |
| Bois de Zumaia (191) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (197) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (199) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (210) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (213) ⚠️ | Zumaia | 1 |
| Parc de Eskoriatza (5) ⚠️ | Eskoriatza | 1 |
| Bois de Zumaia (216) ⚠️ | Zumaia | 1 |
| Bois de Zumaia (217) ⚠️ | Zumaia | 1 |
| Forêt de Eskoriatza (30) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (31) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (34) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (35) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (37) ⚠️ | Eskoriatza | 1 |
| Forêt de Leintz-Gatzaga (7) ⚠️ | Leintz-Gatzaga | 1 |
| Forêt de Eskoriatza (44) ⚠️ | Eskoriatza | 1 |
| Bois de Leintz-Gatzaga ⚠️ | Leintz-Gatzaga | 1 |
| Forêt de Eskoriatza (47) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (49) ⚠️ | Eskoriatza | 1 |
| Forêt de Eskoriatza (50) ⚠️ | Eskoriatza | 1 |
| Forêt de Donostia / San Sebastián (111) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Aretxabaleta ⚠️ | Aretxabaleta | 1 |
| Forêt de Aretxabaleta (20) ⚠️ | Aretxabaleta | 1 |
| Forêt de Donostia / San Sebastián (113) ⚠️ | Donostia / San Sebastián | 1 |
| Bois de Eskoriatza (10) ⚠️ | Eskoriatza | 1 |
| Forêt de Arrasate / Mondragón (26) ⚠️ | Arrasate / Mondragón | 1 |
| Forêt de Arrasate / Mondragón (27) ⚠️ | Arrasate / Mondragón | 1 |
| Bois de Zumaia (241) ⚠️ | Zumaia | 1 |
| Bois de Deba (6) ⚠️ | Deba | 1 |
| Bois de Zumaia (251) ⚠️ | Zumaia | 1 |
| Bois de Eibar (9) ⚠️ | Eibar | 1 |
| Leizekalde ⚠️ | Usurbil | 1 |
| Forêt de Bergara (24) ⚠️ | Bergara | 1 |
| Forêt de Oñati (76) ⚠️ | Oñati | 1 |
| Forêt de Oñati (78) ⚠️ | Oñati | 1 |
| Forêt de Oñati (79) ⚠️ | Oñati | 1 |
| Forêt de Oñati (80) ⚠️ | Oñati | 1 |
| Forêt de Oñati (83) ⚠️ | Oñati | 1 |
| Forêt de Bergara (43) ⚠️ | Bergara | 1 |
| Forêt de Oñati (87) ⚠️ | Oñati | 1 |
| Forêt de Oiartzun (124) ⚠️ | Oiartzun | 1 |
| Parc de Irun (33) ⚠️ | Irun | 1 |
| Forêt de Eskoriatza (54) ⚠️ | Eskoriatza | 1 |
| Bois de Irun (74) ⚠️ | Irun | 1 |
| Forêt de Ezkio-Itsaso (9) ⚠️ | Ezkio-Itsaso | 1 |
| Forêt de Arrasate / Mondragón (31) ⚠️ | Arrasate / Mondragón | 1 |
| Forêt de Leintz-Gatzaga (13) ⚠️ | Leintz-Gatzaga | 1 |
| Parc de Hernani (6) ⚠️ | Hernani | 1 |
| Irure ⚠️ | Eibar | 1 |

2 224 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 3724 parc(s) hors de la fenêtre 10–125 cellules (3643 trop petit(s), 81 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 170 |
| airport | 15 |
| prison | 4 |
| **Total déclaré** | **189** |
| dont dans une zone de ce territoire | 188 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Pasaia | 159 |
| Hondarribia | 14 |
| Donostia / San Sebastián | 11 |
| Lezo | 4 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
