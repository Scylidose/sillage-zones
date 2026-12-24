# Biscaye

Pack `es-bizkaia` · version 1.1.0 · grille 200 m · Espagne › Pays basque

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 104 032 |
| dont restreintes (aéroport, militaire, prison) | 165 |
| dont sans chemin (aucune voie à moins de 60 m) | 3 751 |
| dont en forêt, sans chemin non plus | 12 049 |
| dont traversées par un cours d'eau, sans chemin non plus | 595 |
| Cellules retirées par le masque d'eau | 285 |
| Villes | 113 |
| Arrondissements et quartiers | 8 |
| Îles | 0 |
| Parcs | 6 734 |
| Repères pratiques | 12 880 |
| Lignes de transport en commun | 356 |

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

## Villes (113)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Karrantza Harana / Valle de Carranza | 6 524 | 3 | 6 521 | 0 | **6 521** | 699 (11 %) | 558 |
| Orozko | 4 801 | 2 | 4 799 | 0 | **4 799** | 307 (6 %) | 64 |
| Zeanuri | 3 155 | 6 | 3 149 | 0 | **3 149** | 105 (3 %) | 113 |
| Dima | 2 928 | 0 | 2 928 | 0 | **2 928** | 94 (3 %) | 83 |
| Amorebieta-Etxano | 2 772 | 8 | 2 764 | 0 | **2 764** | 45 (2 %) | 603 |
| Muxika | 2 362 | 0 | 2 362 | 0 | **2 362** | 18 (1 %) | 45 |
| Zeberio | 2 238 | 0 | 2 238 | 0 | **2 238** | 17 (1 %) | 34 |
| Markina-Xemein | 2 129 | 0 | 2 129 | 0 | **2 129** | 41 (2 %) | 64 |
| Galdames | 2 091 | 3 | 2 088 | 0 | **2 088** | 103 (5 %) | 115 |
| Mungia | 2 094 | 6 | 2 088 | 1 | **2 087** | 33 (2 %) | 113 |
| Sopuerta | 2 005 | 1 | 2 004 | 0 | **2 004** | 60 (3 %) | 134 |
| Güeñes | 1 947 | 8 | 1 939 | 0 | **1 939** | 130 (7 %) | 97 |
| Gordexola | 1 931 | 0 | 1 931 | 0 | **1 931** | 144 (7 %) | 161 |
| Bilbao | 1 917 | 5 | 1 912 | 0 | **1 912** | 21 (1 %) | 516 |
| Elorrio | 1 732 | 0 | 1 732 | 0 | **1 732** | 62 (4 %) | 35 |
| Artzentales | 1 721 | 0 | 1 721 | 0 | **1 721** | 124 (7 %) | 133 |
| Abadiño | 1 684 | 0 | 1 684 | 0 | **1 684** | 96 (6 %) | 35 |
| Bermeo | 1 609 | 1 | 1 608 | 0 | **1 608** | 31 (2 %) | 78 |
| Urduña / Orduña | 1 557 | 1 | 1 556 | 0 | **1 556** | 79 (5 %) | 36 |
| Zalla | 1 464 | 8 | 1 456 | 0 | **1 456** | 18 (1 %) | 118 |
| Berriz | 1 399 | 0 | 1 399 | 0 | **1 399** | 90 (6 %) | 32 |
| Trucios-Turtzioz | 1 223 | 0 | 1 223 | 0 | **1 223** | 201 (16 %) | 72 |
| Aulesti | 1 193 | 0 | 1 193 | 0 | **1 193** | 31 (3 %) | 15 |
| Barakaldo | 1 186 | 16 | 1 170 | 0 | **1 170** | 21 (2 %) | 246 |
| Munitibar-Arbatzegi Gerrikaitz | 1 129 | 0 | 1 129 | 0 | **1 129** | 17 (2 %) | 12 |
| Galdakao | 1 134 | 8 | 1 126 | 0 | **1 126** | 17 (2 %) | 89 |
| Atxondo | 1 097 | 0 | 1 097 | 0 | **1 097** | 74 (7 %) | 35 |
| Ispaster | 1 086 | 0 | 1 086 | 0 | **1 086** | 16 (1 %) | 21 |
| Mallabia | 1 086 | 0 | 1 086 | 0 | **1 086** | 46 (4 %) | 13 |
| Mendata | 1 076 | 0 | 1 076 | 0 | **1 076** | 2 (0 %) | 8 |
| Arrankudiaga-Zollo | 1 069 | 4 | 1 065 | 0 | **1 065** | 23 (2 %) | 24 |
| Balmaseda | 1 054 | 6 | 1 048 | 0 | **1 048** | 10 (1 %) | 68 |
| Larrabetzu | 1 008 | 1 | 1 007 | 0 | **1 007** | 15 (1 %) | 34 |
| Muskiz | 983 | 13 | 970 | 0 | **970** | 33 (3 %) | 91 |
| Busturia | 962 | 9 | 953 | 0 | **953** | 47 (5 %) | 44 |
| Alonsotegi | 956 | 12 | 944 | 0 | **944** | 43 (5 %) | 60 |
| Berriatua | 908 | 0 | 908 | 0 | **908** | 11 (1 %) | 18 |
| Erandio | 893 | 4 | 889 | 4 | **885** | 12 (1 %) | 226 |
| Iurreta | 886 | 1 | 885 | 0 | **885** | 16 (2 %) | 100 |
| Lemoiz | 890 | 6 | 884 | 0 | **884** | 42 (5 %) | 32 |
| Ziortza-Bolibar | 881 | 0 | 881 | 0 | **881** | 12 (1 %) | 33 |
| Zamudio | 856 | 1 | 855 | 7 | **848** | 15 (2 %) | 39 |
| Etxebarria | 853 | 0 | 853 | 0 | **853** | 17 (2 %) | 22 |
| Mañaria | 824 | 0 | 824 | 0 | **824** | 64 (8 %) | 72 |
| Gatika | 816 | 1 | 815 | 0 | **815** | 28 (3 %) | 78 |
| Igorre | 802 | 0 | 802 | 0 | **802** | 7 (1 %) | 28 |
| Abanto y Ciérvana-Abanto Zierbena | 782 | 2 | 780 | 0 | **780** | 11 (1 %) | 76 |
| Bakio | 777 | 1 | 776 | 0 | **776** | 8 (1 %) | 25 |
| Errigoiti | 775 | 0 | 775 | 0 | **775** | 10 (1 %) | 32 |
| Lezama | 774 | 0 | 774 | 0 | **774** | 17 (2 %) | 53 |
| Bedia | 771 | 6 | 765 | 0 | **765** | 10 (1 %) | 8 |
| Maruri-Jatabe | 751 | 0 | 751 | 0 | **751** | 6 (1 %) | 14 |
| Arrigorriaga | 750 | 5 | 745 | 0 | **745** | 7 (1 %) | 37 |
| Gamiz-Fika | 731 | 0 | 731 | 8 | **723** | 7 (1 %) | 48 |
| Lemoa | 725 | 5 | 720 | 0 | **720** | 17 (2 %) | 20 |
| Loiu | 709 | 0 | 709 | 94 | **615** | 26 (4 %) | 84 |
| Morga | 691 | 0 | 691 | 0 | **691** | 15 (2 %) | 23 |
| Arrieta | 688 | 0 | 688 | 0 | **688** | 7 (1 %) | 23 |
| Ibarrangelu | 672 | 4 | 668 | 0 | **668** | 9 (1 %) | 36 |
| Ea | 663 | 0 | 663 | 0 | **663** | 7 (1 %) | 11 |
| Gautegiz Arteaga | 669 | 36 | 633 | 0 | **633** | 42 (7 %) | 25 |
| Amoroto | 619 | 0 | 619 | 0 | **619** | 3 (0 %) | 11 |
| Valle de Trápaga-Trapagaran | 606 | 5 | 601 | 0 | **601** | 7 (1 %) | 86 |
| Meñaka | 595 | 0 | 595 | 1 | **594** | 7 (1 %) | 15 |
| Zierbena | 584 | 0 | 584 | 0 | **584** | 52 (9 %) | 50 |
| Artea | 578 | 0 | 578 | 0 | **578** | 11 (2 %) | 13 |
| Otxandio | 581 | 4 | 577 | 0 | **577** | 4 (1 %) | 35 |
| Getxo | 559 | 3 | 556 | 0 | **556** | 6 (1 %) | 130 |
| Nabarniz | 555 | 0 | 555 | 0 | **555** | 1 (0 %) | 17 |
| Kortezubi | 556 | 3 | 553 | 0 | **553** | 2 (0 %) | 32 |
| Zaldibar | 541 | 3 | 538 | 0 | **538** | 28 (5 %) | 8 |
| Durango | 508 | 0 | 508 | 0 | **508** | 14 (3 %) | 77 |
| Ereño | 498 | 0 | 498 | 0 | **498** | 2 (0 %) | 4 |
| Zaratamo | 480 | 0 | 480 | 0 | **480** | 11 (2 %) | 7 |
| Derio | 477 | 0 | 477 | 10 | **467** | 16 (3 %) | 12 |
| Arratzu | 475 | 0 | 475 | 0 | **475** | 1 (0 %) | 11 |
| Gorliz | 482 | 7 | 475 | 0 | **475** | 50 (11 %) | 56 |
| Santurtzi | 431 | 0 | 431 | 0 | **431** | 32 (7 %) | 46 |
| Areatza | 428 | 0 | 428 | 0 | **428** | 3 (1 %) | 11 |
| Berango | 418 | 0 | 418 | 0 | **418** | 12 (3 %) | 33 |
| Gernika-Lumo | 401 | 3 | 398 | 0 | **398** | 1 (0 %) | 31 |
| Leioa | 395 | 3 | 392 | 0 | **392** | 11 (3 %) | 139 |
| Sopela | 388 | 0 | 388 | 0 | **388** | 2 (1 %) | 52 |
| Laukiz | 387 | 0 | 387 | 0 | **387** | 10 (3 %) | 36 |
| Forua | 373 | 0 | 373 | 0 | **373** | 5 (1 %) | 32 |
| Ortuella | 372 | 5 | 367 | 0 | **367** | 8 (2 %) | 60 |
| Barrika | 362 | 0 | 362 | 0 | **362** | 1 (0 %) | 19 |
| Urduliz | 361 | 0 | 361 | 0 | **361** | 5 (1 %) | 46 |
| Usansolo | 356 | 1 | 355 | 0 | **355** | 2 (1 %) | 8 |
| Ajangiz | 340 | 0 | 340 | 0 | **340** | 3 (1 %) | 16 |
| Garai | 337 | 0 | 337 | 0 | **337** | 1 (0 %) | 2 |
| Basauri | 335 | 7 | 328 | 0 | **328** | 1 (0 %) | 25 |
| Mendexa | 328 | 2 | 326 | 0 | **326** | 7 (2 %) | 12 |
| Sondika | 325 | 0 | 325 | 35 | **290** | 3 (1 %) | 74 |
| Ermua | 306 | 0 | 306 | 0 | **306** | 30 (10 %) | 9 |
| Gizaburuaga | 290 | 0 | 290 | 0 | **290** | 1 (0 %) | 3 |
| Fruiz | 266 | 0 | 266 | 5 | **261** | 9 (3 %) | 21 |
| Plentzia | 273 | 8 | 265 | 0 | **265** | 2 (1 %) | 12 |
| Ugao-Miraballes | 253 | 0 | 253 | 0 | **253** | 7 (3 %) | 4 |
| Murueta | 253 | 15 | 238 | 0 | **238** | 20 (8 %) | 11 |
| Izurtza | 202 | 0 | 202 | 0 | **202** | 1 (0 %) | 71 |
| Ondarroa | 199 | 0 | 199 | 0 | **199** | 2 (1 %) | 6 |
| Mundaka | 186 | 0 | 186 | 0 | **186** | 2 (1 %) | 21 |
| Arantzazu | 170 | 0 | 170 | 0 | **170** |  | 4 |
| Sestao | 171 | 4 | 167 | 0 | **167** | 4 (2 %) | 29 |
| Portugalete | 150 | 0 | 150 | 0 | **150** | 2 (1 %) | 43 |
| Etxebarri | 152 | 5 | 147 | 0 | **147** |  | 22 |
| Ubide | 129 | 0 | 129 | 0 | **129** | 1 (1 %) | 8 |
| Arakaldo | 128 | 0 | 128 | 0 | **128** |  | 31 |
| Elantxobe | 90 | 0 | 90 | 0 | **90** | 1 (1 %) | 7 |
| Lekeitio | 89 | 3 | 86 | 0 | **86** |  | 14 |
| Sukarrieta | 91 | 11 | 80 | 0 | **80** | 11 (14 %) | 4 |
| Lanestosa | 53 | 0 | 53 | 0 | **53** |  | 19 |

## Arrondissements et quartiers (8)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Ibaiondo | bilbao | 444 | 1 | 443 | 0 | **443** |  | 70 |
| Basurtu-Zorrotza | bilbao | 337 | 3 | 334 | 0 | **334** | 3 (1 %) | 114 |
| Errekalde | bilbao | 326 | 0 | 326 | 0 | **326** | 18 (6 %) | 85 |
| Deusto | bilbao | 232 | 0 | 232 | 0 | **232** |  | 53 |
| Uribarri | bilbao | 198 | 0 | 198 | 0 | **198** |  | 73 |
| Otxarkoaga-Txurdinaga | bilbao | 189 | 0 | 189 | 0 | **189** |  | 74 |
| Abando | bilbao | 106 | 0 | 106 | 0 | **106** |  | 22 |
| Begoña | bilbao | 86 | 1 | 85 | 0 | **85** |  | 34 |

## Parcs (6734)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Munitibar-Arbatzegi Gerrikaitz (10) ⚠️ | Munitibar-Arbatzegi Gerrikaitz | 1 536 |
| Forêt de Ispaster (16) ⚠️ | Ispaster | 1 339 |
| Forêt de Mungia (88) ⚠️ | Mungia | 1 010 |
| Forêt de Muxika (38) ⚠️ | Muxika | 982 |
| Forêt de Berriz (29) ⚠️ | Berriz | 726 |
| Forêt de Meñaka (14) ⚠️ | Meñaka | 715 |
| Forêt de Orozko (43) ⚠️ | Orozko | 660 |
| Forêt de Bermeo (69) ⚠️ | Bermeo | 629 |
| Forêt de Kortezubi (26) ⚠️ | Kortezubi | 612 |
| Forêt de Galdames (27) ⚠️ | Galdames | 562 |
| Forêt de Zeberio (22) ⚠️ | Zeberio | 511 |
| Forêt de Munitibar-Arbatzegi Gerrikaitz (11) ⚠️ | Munitibar-Arbatzegi Gerrikaitz | 467 |
| Forêt de Igorre (20) ⚠️ | Igorre | 466 |
| Forêt de Bedia (5) ⚠️ | Bedia | 462 |
| Forêt de Aulesti (13) ⚠️ | Aulesti | 458 |
| Forêt de Elorrio (4) ⚠️ | Elorrio | 448 |
| Forêt de Mallabia (12) ⚠️ | Mallabia | 444 |
| Forêt de Mendata (8) ⚠️ | Mendata | 433 |
| Forêt de Gautegiz Arteaga (11) ⚠️ | Gautegiz Arteaga | 426 |
| Forêt de Arrieta (24) ⚠️ | Arrieta | 424 |
| Forêt de Muxika (32) ⚠️ | Muxika | 402 |
| Forêt de Zeberio (23) ⚠️ | Zeberio | 400 |
| Forêt de Atxondo ⚠️ | Atxondo | 375 |
| Forêt de Zeberio (30) ⚠️ | Zeberio | 354 |
| Forêt de Elorrio (3) ⚠️ | Elorrio | 335 |
| Forêt de Larrabetzu (22) ⚠️ | Larrabetzu | 304 |
| Forêt de Ereño (4) ⚠️ | Ereño | 291 |
| Forêt de Morga (19) ⚠️ | Morga | 288 |
| Forêt de Orozko (55) ⚠️ | Orozko | 276 |
| Forêt de Orozko (13) ⚠️ | Orozko | 275 |
| Forêt de Orozko (47) ⚠️ | Orozko | 268 |
| Forêt de Areatza (9) ⚠️ | Areatza | 265 |
| Forêt de Zeberio (25) ⚠️ | Zeberio | 256 |
| Forêt de Orozko (51) ⚠️ | Orozko | 254 |
| Forêt de Dima (51) ⚠️ | Dima | 249 |
| Forêt de Mañaria (7) ⚠️ | Mañaria | 246 |
| Forêt de Gamiz-Fika (44) ⚠️ | Gamiz-Fika | 239 |
| Forêt de Orozko (53) ⚠️ | Orozko | 237 |
| Forêt de Arrankudiaga-Zollo (17) ⚠️ | Arrankudiaga-Zollo | 230 |
| Forêt de Amorebieta-Etxano (86) ⚠️ | Amorebieta-Etxano | 224 |
| Forêt de Arrigorriaga (13) ⚠️ | Arrigorriaga | 223 |
| Forêt de Artea (12) ⚠️ | Artea | 222 |
| Forêt de Lemoa (4) ⚠️ | Lemoa | 219 |
| Forêt de Dima (83) ⚠️ | Dima | 215 |
| Forêt de Lemoa (7) ⚠️ | Lemoa | 209 |
| Forêt de Atxondo (15) ⚠️ | Atxondo | 206 |
| Forêt de Berriatua (13) ⚠️ | Berriatua | 193 |
| Forêt de Orozko ⚠️ | Orozko | 191 |
| Forêt de Amorebieta-Etxano (33) ⚠️ | Amorebieta-Etxano | 191 |
| Forêt de Kortezubi (25) ⚠️ | Kortezubi | 189 |
| Forêt de Amorebieta-Etxano (83) ⚠️ | Amorebieta-Etxano | 187 |
| Forêt de Urduña / Orduña (19) ⚠️ | Urduña / Orduña | 186 |
| Forêt de Otxandio (26) ⚠️ | Otxandio | 186 |
| Forêt de Bermeo (68) ⚠️ | Bermeo | 186 |
| Forêt de Derio (4) ⚠️ | Zamudio | 184 |
| Forêt de Arrigorriaga ⚠️ | Arrigorriaga › Ibaiondo | 179 |
| Forêt de Dima (60) ⚠️ | Dima | 179 |
| Forêt de Errigoiti (28) ⚠️ | Errigoiti | 176 |
| Forêt de Markina-Xemein (40) ⚠️ | Markina-Xemein | 176 |
| Forêt de Muxika (31) ⚠️ | Muxika | 174 |
| Forêt de Zeanuri (74) ⚠️ | Zeanuri | 174 |
| Forêt de Galdames (69) ⚠️ | Galdames | 171 |
| Forêt de Balmaseda (59) ⚠️ | Balmaseda | 169 |
| Forêt de Ajangiz (15) ⚠️ | Ajangiz | 168 |
| Forêt de Dima (62) ⚠️ | Dima | 167 |
| Forêt de Mallabia (13) ⚠️ | Mallabia | 166 |
| Forêt de Nabarniz (16) ⚠️ | Nabarniz | 163 |
| Forêt de Gordexola (154) ⚠️ | Gordexola | 161 |
| Forêt de Abadiño (16) ⚠️ | Abadiño | 160 |
| Forêt de Markina-Xemein (52) ⚠️ | Markina-Xemein | 160 |
| Forêt de Balmaseda (64) ⚠️ | Balmaseda | 159 |
| Forêt de Orozko (50) ⚠️ | Orozko | 158 |
| Forêt de Dima (61) ⚠️ | Dima | 155 |
| Forêt de Etxebarria (12) ⚠️ | Etxebarria | 148 |
| Forêt de Zeberio (24) ⚠️ | Zeberio | 146 |
| Forêt de Urduliz (27) ⚠️ | Urduliz | 146 |
| Forêt de Güeñes (53) ⚠️ | Güeñes | 146 |
| Forêt de Urduña / Orduña (32) ⚠️ | Urduña / Orduña | 146 |
| Forêt de Ermua (2) ⚠️ | Ermua | 144 |
| Forêt de Orozko (52) ⚠️ | Orozko | 142 |
| Forêt de Lezama (48) ⚠️ | Lezama | 142 |
| Forêt de Dima (54) ⚠️ | Dima | 141 |
| Forêt de Zeanuri (105) ⚠️ | Zeanuri | 141 |
| Forêt de Aulesti (9) ⚠️ | Aulesti | 138 |
| Forêt de Zeberio (28) ⚠️ | Zeberio | 138 |
| Forêt de Zeanuri (95) ⚠️ | Zeanuri | 137 |
| Forêt de Gordexola (10) ⚠️ | Gordexola | 136 |
| Forêt de Amorebieta-Etxano (81) ⚠️ | Amorebieta-Etxano | 136 |
| Forêt de Gatika (74) ⚠️ | Gatika | 136 |
| Forêt de Zeberio (26) ⚠️ | Zeberio | 136 |
| Forêt de Mañaria (11) ⚠️ | Mañaria | 133 |
| Forêt de Bermeo (67) ⚠️ | Bermeo | 132 |
| Forêt de Zaratamo (7) ⚠️ | Galdakao | 132 |
| Forêt de Lemoiz (5) ⚠️ | Lemoiz | 131 |
| Forêt de Areatza (8) ⚠️ | Areatza | 131 |
| Forêt de Orozko (48) ⚠️ | Orozko | 128 |
| Forêt de Amoroto (9) ⚠️ | Amoroto | 128 |
| Forêt de Markina-Xemein (56) ⚠️ | Markina-Xemein | 128 |
| Forêt de Lezama (45) ⚠️ | Lezama | 128 |
| Forêt de Orozko (49) ⚠️ | Orozko | 127 |
| Forêt de Garai | Garai | 125 |
| Forêt de Zamudio (9) | Zamudio › Otxarkoaga-Txurdinaga | 125 |
| Forêt de Berriatua (14) | Berriatua | 125 |
| Forêt de Dima (59) | Dima | 124 |
| Forêt de Orozko (37) | Orozko | 123 |
| Forêt de Mañaria (12) | Mañaria | 123 |
| Forêt de Zaratamo (6) | Zaratamo | 122 |
| Forêt de Zalla (109) | Zalla | 122 |
| Forêt de Muskiz (19) | Muskiz | 121 |
| Forêt de Galdames (3) | Galdames | 120 |
| Forêt de Orozko (2) | Orozko | 120 |
| Forêt de Gordexola (9) | Gordexola | 119 |
| Forêt de Zeanuri (82) | Zeanuri | 118 |
| Forêt de Zeanuri (84) | Zeanuri | 118 |
| Forêt de Zeanuri (75) | Zeanuri | 117 |
| Forêt de Plentzia (9) | Plentzia | 117 |
| Forêt de Zeberio (29) | Zeberio | 116 |
| Forêt de Markina-Xemein (50) | Markina-Xemein | 116 |
| Forêt de Bermeo (70) | Bermeo | 115 |
| Forêt de Nabarniz (17) | Aulesti | 114 |
| Forêt de Zeberio (27) | Zeberio | 114 |
| Bois de Forua (2) | Forua | 113 |
| Forêt de Markina-Xemein (54) | Markina-Xemein | 113 |
| Bois de Trucios-Turtzioz | Trucios-Turtzioz | 113 |
| Forêt de Ibarrangelu (36) | Ibarrangelu | 111 |
| Forêt de Abadiño (17) | Abadiño | 109 |
| Forêt de Zeanuri (81) | Zeanuri | 109 |
| Forêt de Gordexola (4) | Gordexola | 106 |
| Forêt de Loiu (40) | Loiu | 105 |
| Forêt de Zalla (103) | Zalla | 105 |
| Forêt de Arratzu (10) | Arratzu | 103 |
| Forêt de Muxika (37) | Muxika | 103 |
| Forêt de Errigoiti (29) | Errigoiti | 102 |
| Forêt de Amoroto (7) | Amoroto | 101 |
| Bois de Barakaldo (40) | Barakaldo | 101 |
| Forêt de Balmaseda (67) | Balmaseda | 101 |
| Forêt de Zeanuri (85) | Zeanuri | 100 |
| Forêt de Artzentales (132) | Artzentales | 100 |
| Forêt de Orozko (38) | Orozko | 99 |
| Forêt de Muxika (33) | Muxika | 99 |
| Forêt de Morga (20) | Morga | 99 |
| Forêt de Durango (4) | Durango | 99 |
| Forêt de Lezama (46) | Lezama | 98 |
| Forêt de Busturia (30) | Busturia | 97 |
| Forêt de Zaratamo (4) | Zaratamo | 97 |
| Forêt de Orozko (54) | Orozko | 97 |
| Forêt de Markina-Xemein (51) | Markina-Xemein | 97 |
| Forêt de Amoroto (8) | Amoroto | 96 |
| Forêt de Berriatua (11) | Berriatua | 96 |
| Forêt de Dima | Dima | 95 |
| Forêt de Orozko (46) | Orozko | 95 |
| Forêt de Lemoa (6) | Lemoa | 95 |
| Forêt de Larrabetzu (23) | Larrabetzu | 94 |
| Forêt de Lemoiz (28) | Maruri-Jatabe | 94 |
| Forêt de Gordexola (152) | Gordexola | 94 |
| Forêt de Markina-Xemein (47) | Markina-Xemein | 94 |
| Forêt de Karrantza Harana / Valle de Carranza (515) | Karrantza Harana / Valle de Carranza | 93 |
| Forêt de Güeñes (14) | Güeñes | 92 |
| Forêt de Amorebieta-Etxano (82) | Amorebieta-Etxano | 92 |
| Forêt de Busturia (29) | Busturia | 91 |
| Forêt de Zeberio (33) | Zeberio | 91 |
| Forêt de Etxebarria (11) | Etxebarria | 91 |
| Forêt de Zamudio (35) | Zamudio | 88 |
| Forêt de Mendata (6) | Mendata | 87 |
| Forêt de Etxebarria (20) | Etxebarria | 87 |
| Forêt de Galdakao (15) | Galdakao | 87 |
| Forêt de Balmaseda (57) | Balmaseda | 87 |
| Forêt de Iurreta | Iurreta | 86 |
| Forêt de Gernika-Lumo (23) | Gernika-Lumo | 86 |
| Forêt de Ibarrangelu (35) | Ibarrangelu | 85 |
| Forêt de Amoroto (10) | Amoroto | 85 |
| Forêt de Sopuerta (23) | Sopuerta | 83 |
| Forêt de Gordexola (3) | Gordexola | 82 |
| Forêt de Abadiño (14) | Abadiño | 82 |
| Forêt de Mungia (96) | Mungia | 82 |
| Forêt de Trucios-Turtzioz (4) | Trucios-Turtzioz | 81 |
| Forêt de Karrantza Harana / Valle de Carranza (420) | Karrantza Harana / Valle de Carranza | 81 |
| Forêt de Muxika (36) | Muxika | 81 |
| Forêt de Zamudio (34) | Zamudio | 81 |
| Forêt de Berriatua (10) | Berriatua | 81 |
| Forêt de Sondika | Sondika › Uribarri | 80 |
| Forêt de Aulesti (6) | Aulesti | 80 |
| Forêt de Sopuerta (75) | Sopuerta | 80 |
| Forêt de Erandio (57) | Erandio | 80 |
| Forêt de Dima (63) | Dima | 79 |
| Forêt de Artzentales (3) | Artzentales | 78 |
| Forêt de Abadiño (5) | Abadiño | 77 |
| Forêt de Zeanuri (79) | Zeanuri | 77 |
| Forêt de Arrieta (23) | Arrieta | 77 |
| Forêt de Zalla (110) | Zalla | 77 |
| Forêt de Zaldibar (4) | Zaldibar | 76 |
| Forêt de Zeanuri (94) | Zeanuri | 76 |
| Forêt de Amorebieta-Etxano (87) | Amorebieta-Etxano | 76 |
| Forêt de Elorrio (16) | Elorrio | 75 |
| Forêt de Gernika-Lumo (24) | Gernika-Lumo | 75 |
| Forêt de Zeanuri (96) | Zeanuri | 75 |
| Forêt de Dima (78) | Dima | 75 |
| Forêt de Alonsotegi (27) | Alonsotegi | 75 |
| Forêt de Etxebarria (15) | Etxebarria | 75 |
| Forêt de Laukiz (35) | Laukiz | 74 |
| Forêt de Lemoiz (26) | Lemoiz | 74 |
| Forêt de Galdakao (14) | Galdakao | 74 |
| Forêt de Gordexola (5) | Gordexola | 73 |
| Forêt de Markina-Xemein (57) | Markina-Xemein | 73 |
| Forêt de Arrankudiaga-Zollo (18) | Arrankudiaga-Zollo | 72 |
| Forêt de Atxondo (16) | Atxondo | 71 |
| Forêt de Larrabetzu (24) | Larrabetzu | 71 |
| Forêt de Ubide (7) | Ubide | 71 |
| Bois de Amorebieta-Etxano (268) | Amorebieta-Etxano | 70 |
| Forêt de Lemoiz (30) | Lemoiz | 70 |
| Forêt de Mungia (98) | Mungia | 70 |
| Forêt de Sopuerta (63) | Sopuerta | 69 |
| Forêt de Karrantza Harana / Valle de Carranza (313) | Karrantza Harana / Valle de Carranza | 68 |
| Forêt de Mañaria (10) | Mañaria | 68 |
| Forêt de Sopuerta (112) | Sopuerta | 68 |
| Forêt de Iurreta (4) | Iurreta | 67 |
| Forêt de Berango (10) | Berango | 67 |
| Forêt de Karrantza Harana / Valle de Carranza (410) | Karrantza Harana / Valle de Carranza | 67 |
| Forêt de Karrantza Harana / Valle de Carranza (425) | Karrantza Harana / Valle de Carranza | 67 |
| Forêt de Arrankudiaga-Zollo (16) | Arrankudiaga-Zollo | 67 |
| Forêt de Markina-Xemein (46) | Markina-Xemein | 67 |
| Forêt de Güeñes (55) | Güeñes | 67 |
| Forêt de Sopuerta (113) | Sopuerta | 67 |
| Forêt de Atxondo (29) | Atxondo | 66 |
| Forêt de Markina-Xemein (45) | Markina-Xemein | 66 |
| Forêt de Zalla (104) | Zalla | 66 |
| Forêt de Balmaseda (8) | Balmaseda | 65 |
| Forêt de Abadiño (15) | Abadiño | 65 |
| Forêt de Urduña / Orduña (29) | Urduña / Orduña | 65 |
| Forêt de Alonsotegi (31) | Alonsotegi | 65 |
| Forêt de Markina-Xemein (44) | Markina-Xemein | 65 |
| Forêt de Ondarroa (4) | Ondarroa | 64 |
| Forêt de Galdames | Galdames | 62 |
| Forêt de Bilbao (314) | Bilbao › Ibaiondo | 62 |
| Forêt de Trucios-Turtzioz (2) | Trucios-Turtzioz | 61 |
| Forêt de Artzentales (66) | Artzentales | 61 |
| Forêt de Muskiz (16) | Muskiz | 61 |
| Forêt de Zeanuri (83) | Zeanuri | 61 |
| Forêt de Dima (66) | Dima | 61 |
| Forêt de Arrankudiaga-Zollo (19) | Arrankudiaga-Zollo | 61 |
| Forêt de Urduña / Orduña | Urduña / Orduña | 60 |
| Forêt de Abadiño (4) | Abadiño | 60 |
| Forêt de Dima (58) | Dima | 60 |
| Forêt de Zamudio (16) | Zamudio › Otxarkoaga-Txurdinaga | 59 |
| Forêt de Karrantza Harana / Valle de Carranza (409) | Karrantza Harana / Valle de Carranza | 59 |
| Forêt de Sopuerta (68) | Sopuerta | 59 |
| Forêt de Zeanuri (80) | Zeanuri | 59 |
| Forêt de Dima (57) | Dima | 59 |
| Forêt de Zeanuri (99) | Zeanuri | 59 |
| Forêt de Gorliz (36) | Gorliz | 58 |
| Forêt de Dima (56) | Dima | 58 |
| Forêt de Gordexola (153) | Gordexola | 58 |
| Forêt de Galdames (2) | Galdames | 57 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (2) | Abanto y Ciérvana-Abanto Zierbena | 57 |
| Forêt de Barakaldo (22) | Barakaldo | 57 |
| Forêt de Mungia (90) | Mungia | 57 |
| Forêt de Dima (77) | Dima | 57 |
| Forêt de Güeñes (15) | Güeñes | 56 |
| Forêt de Gatika (72) | Gatika | 56 |
| Forêt de Arrankudiaga-Zollo (21) | Arrankudiaga-Zollo | 56 |
| Forêt de Berriatua (9) | Berriatua | 56 |
| Forêt de Güeñes (10) | Güeñes | 55 |
| Forêt de Mungia (94) | Mungia | 55 |
| Forêt de Markina-Xemein (53) | Markina-Xemein | 55 |
| Forêt de Zalla (102) | Zalla | 55 |
| Forêt de Karrantza Harana / Valle de Carranza (477) | Karrantza Harana / Valle de Carranza | 54 |
| Forêt de Usansolo (3) | Usansolo | 54 |
| Forêt de Alonsotegi (29) | Alonsotegi | 54 |
| Forêt de Galdakao (18) | Galdakao | 54 |
| Bois de Zierbena | Zierbena | 53 |
| Forêt de Zalla (20) | Zalla | 53 |
| Forêt de Busturia (28) | Busturia | 53 |
| Forêt de Errigoiti (26) | Errigoiti | 53 |
| Forêt de Ziortza-Bolibar (29) | Ziortza-Bolibar | 53 |
| Forêt de Urduña / Orduña (30) | Urduña / Orduña | 53 |
| Forêt de Galdakao (2) | Galdakao | 52 |
| Forêt de Sopuerta (17) | Sopuerta | 52 |
| Forêt de Artzentales (109) | Artzentales | 52 |
| Forêt de Zalla (28) | Zalla | 52 |
| Forêt de Otxandio (29) | Otxandio | 52 |
| Forêt de Güeñes (54) | Güeñes | 52 |
| Forêt de Zaldibar (3) | Zaldibar | 51 |
| Forêt de Karrantza Harana / Valle de Carranza (417) | Karrantza Harana / Valle de Carranza | 51 |
| Forêt de Gordexola (148) | Gordexola | 51 |
| Forêt de Markina-Xemein (41) | Markina-Xemein | 51 |
| Forêt de Karrantza Harana / Valle de Carranza (384) | Karrantza Harana / Valle de Carranza | 50 |
| Forêt de Alonsotegi (30) | Alonsotegi | 50 |
| Forêt de Arrigorriaga (16) | Arrigorriaga | 50 |
| Forêt de Berriatua (12) | Berriatua | 50 |
| Forêt de Zamudio (36) | Zamudio | 50 |
| Forêt de Lemoiz (27) | Lemoiz | 49 |
| Forêt de Gamiz-Fika (47) | Gamiz-Fika | 49 |
| Forêt de Zalla (105) | Zalla | 49 |
| Forêt de Barakaldo | Barakaldo | 48 |
| Forêt de Karrantza Harana / Valle de Carranza (253) | Karrantza Harana / Valle de Carranza | 48 |
| Forêt de Trucios-Turtzioz (5) | Trucios-Turtzioz | 48 |
| Forêt de Forua (27) | Forua | 48 |
| Forêt de Zeanuri (78) | Zeanuri | 48 |
| Forêt de Morga (23) | Morga | 48 |
| Forêt de Gatika (73) | Gatika | 48 |
| Forêt de Arantzazu (4) | Arantzazu | 48 |
| Forêt de Dima (82) | Dima | 48 |
| Forêt de Markina-Xemein (39) | Markina-Xemein | 48 |
| Forêt de Galdakao (11) | Galdakao | 48 |
| Forêt de Igorre (24) | Igorre | 48 |
| Forêt de Durango (5) | Durango | 48 |
| Forêt de Bermeo (28) | Bermeo | 47 |
| Forêt de Gizaburuaga (3) | Gizaburuaga | 47 |
| Forêt de Mendexa (12) | Mendexa | 47 |
| Forêt de Markina-Xemein (49) | Markina-Xemein | 47 |
| Forêt de Sopuerta (109) | Sopuerta | 47 |
| Forêt de Amoroto (3) | Amoroto | 46 |
| Forêt de Artzentales (73) | Artzentales | 46 |
| Forêt de Mungia (95) | Mungia | 46 |
| Forêt de Zaratamo (5) | Zaratamo | 46 |
| Forêt de Arrankudiaga-Zollo (22) | Arrankudiaga-Zollo | 46 |
| Forêt de Bedia (7) | Bedia | 46 |
| Forêt de Güeñes (5) | Güeñes | 45 |
| Forêt de Zamudio (18) | Zamudio | 45 |
| Forêt de Karrantza Harana / Valle de Carranza (423) | Karrantza Harana / Valle de Carranza | 45 |
| Forêt de Galdames (34) | Galdames | 45 |
| Forêt de Meñaka (15) | Meñaka | 45 |
| Forêt de Loiu (39) | Loiu | 45 |
| Forêt de Lemoa (5) | Lemoa | 45 |
| Forêt de Igorre (22) | Igorre | 45 |
| Forêt de Zalla (106) | Zalla | 45 |
| Forêt de Balmaseda (62) | Balmaseda | 45 |
| Forêt de Urduña / Orduña (31) | Urduña / Orduña | 45 |
| Forêt de Bilbao (2) | Bilbao › Errekalde | 44 |
| Forêt de Ermua (3) | Ermua | 44 |
| Forêt de Sopuerta (96) | Sopuerta | 44 |
| Forêt de Orozko (44) | Orozko | 44 |
| Forêt de Erandio (54) | Erandio | 43 |
| Forêt de Karrantza Harana / Valle de Carranza (419) | Karrantza Harana / Valle de Carranza | 43 |
| Forêt de Trucios-Turtzioz (66) | Trucios-Turtzioz | 43 |
| Forêt de Bermeo (65) | Bermeo | 43 |
| Forêt de Bedia (6) | Bedia | 43 |
| Forêt de Ziortza-Bolibar (28) | Ziortza-Bolibar | 43 |
| Forêt de Zaldibar (2) | Zaldibar | 42 |
| Forêt de Güeñes (3) | Güeñes | 42 |
| Forêt de Sopuerta (2) | Sopuerta | 42 |
| Forêt de Sopuerta (101) | Sopuerta | 42 |
| Forêt de Orozko (45) | Orozko | 42 |
| Forêt de Derio (5) | Derio | 42 |
| Forêt de Lezama (44) | Lezama | 42 |
| Forêt de Mendexa (8) | Mendexa | 42 |
| Forêt de Mendexa (9) | Mendexa | 42 |
| Forêt de Etxebarria (19) | Etxebarria | 42 |
| Forêt de Igorre (23) | Igorre | 42 |
| Forêt de Sopuerta (108) | Sopuerta | 42 |
| Forêt de Galdames (4) | Galdames | 41 |
| Forêt de Zeanuri (102) | Zeanuri | 41 |
| Forêt de Galdakao (13) | Galdakao | 41 |
| Forêt de Mañaria | Mañaria | 40 |
| Forêt de Lemoiz (2) | Lemoiz | 40 |
| Forêt de Sopuerta (59) | Sopuerta | 40 |
| Forêt de Zeanuri (60) | Zeanuri | 40 |
| Forêt de Murueta (11) | Murueta | 40 |
| Forêt de Ziortza-Bolibar (24) | Ziortza-Bolibar | 40 |
| Forêt de Larrabetzu (26) | Larrabetzu | 40 |
| Forêt de Zeanuri (101) | Zeanuri | 40 |
| Forêt de Dima (79) | Dima | 40 |
| Forêt de Balmaseda (58) | Balmaseda | 40 |
| Forêt de Zaratamo (8) | Zaratamo | 39 |
| Forêt de Ispaster (17) | Ispaster | 39 |
| Forêt de Morga | Morga | 38 |
| Forêt de Berriz | Berriz | 38 |
| Forêt de Güeñes (4) | Güeñes | 38 |
| Forêt de Iurreta (3) | Iurreta | 38 |
| Forêt de Güeñes (7) | Güeñes | 38 |
| Forêt de Orozko (12) | Orozko | 38 |
| Forêt de Alonsotegi (22) | Alonsotegi › Errekalde | 38 |
| Forêt de Artzentales (74) | Artzentales | 38 |
| Forêt de Errigoiti (25) | Muxika | 38 |
| Forêt de Arrieta (21) | Arrieta | 38 |
| Forêt de Ea (11) | Ea | 38 |
| Forêt de Zeanuri (88) | Zeanuri | 38 |
| Forêt de Etxebarria (18) | Etxebarria | 38 |
| Forêt de Markina-Xemein (2) | Markina-Xemein | 37 |
| Forêt de Abadiño | Abadiño | 37 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (5) | Abanto y Ciérvana-Abanto Zierbena | 37 |
| Forêt de Aulesti (8) | Aulesti | 37 |
| Bois de Amorebieta-Etxano (319) | Amorebieta-Etxano | 37 |
| Forêt de Durango (3) | Durango | 37 |
| Forêt de Maruri-Jatabe (12) | Maruri-Jatabe | 37 |
| Bois de Barakaldo (5) | Barakaldo | 36 |
| Bois de Barakaldo (24) | Barakaldo | 36 |
| Forêt de Karrantza Harana / Valle de Carranza (441) | Karrantza Harana / Valle de Carranza | 36 |
| Forêt de Balmaseda (3) | Balmaseda | 36 |
| Forêt de Amorebieta-Etxano (51) | Amorebieta-Etxano | 36 |
| Forêt de Karrantza Harana / Valle de Carranza (473) | Karrantza Harana / Valle de Carranza | 36 |
| Bois de Amorebieta-Etxano (315) | Amorebieta-Etxano | 36 |
| Forêt de Orozko (42) | Orozko | 36 |
| Forêt de Zeanuri (93) | Zeanuri | 36 |
| Forêt de Zeanuri (106) | Zeanuri | 36 |
| Forêt de Lemoa (10) | Lemoa | 36 |
| Forêt de Ermua (4) | Ermua | 36 |
| Forêt de Zeanuri (43) | Zeanuri | 35 |
| Forêt de Artzentales (96) | Artzentales | 35 |
| Forêt de Zeanuri (109) | Zeanuri | 35 |
| Forêt de Arrigorriaga (14) | Arrigorriaga › Ibaiondo | 35 |
| Forêt de Larrabetzu (27) | Larrabetzu | 35 |
| Forêt de Güeñes (57) | Güeñes | 35 |
| Forêt de Bilbao (3) | Bilbao › Ibaiondo | 34 |
| Forêt de Sopuerta (100) | Sopuerta | 34 |
| Forêt de Trucios-Turtzioz (67) | Trucios-Turtzioz | 34 |
| Forêt de Elorrio (17) | Elorrio | 34 |
| Forêt de Otxandio (33) | Otxandio | 34 |
| Forêt de Mendexa (11) | Mendexa | 34 |
| Forêt de Muskiz | Muskiz | 33 |
| Forêt de Ibarrangelu (17) | Ibarrangelu | 33 |
| Forêt de Ibarrangelu (23) | Ibarrangelu | 33 |
| Forêt de Alonsotegi (20) | Alonsotegi | 33 |
| Forêt de Mallabia (10) | Mallabia | 33 |
| Forêt de Karrantza Harana / Valle de Carranza (439) | Karrantza Harana / Valle de Carranza | 33 |
| Forêt de Otxandio (32) | Otxandio | 33 |
| Forêt de Lemoa (11) | Lemoa | 33 |
| Forêt de Igorre (26) | Igorre | 33 |
| Forêt de Alonsotegi (3) | Alonsotegi | 32 |
| Forêt de Zeberio (13) | Zeberio | 32 |
| Forêt de Aulesti (7) | Aulesti | 32 |
| Forêt de Karrantza Harana / Valle de Carranza (290) | Karrantza Harana / Valle de Carranza | 32 |
| Forêt de Karrantza Harana / Valle de Carranza (411) | Karrantza Harana / Valle de Carranza | 32 |
| Forêt de Galdames (47) | Galdames | 32 |
| Forêt de Mendata (7) | Mendata | 32 |
| Forêt de Errigoiti (30) | Errigoiti | 32 |
| Forêt de Barrika (14) | Barrika | 32 |
| Forêt de Gamiz-Fika (48) | Gamiz-Fika | 32 |
| Forêt de Markina-Xemein (42) | Markina-Xemein | 32 |
| Forêt de Busturia (31) | Busturia | 31 |
| Forêt de Gordexola (151) | Gordexola | 31 |
| Forêt de Ziortza-Bolibar (32) | Ziortza-Bolibar | 31 |
| Forêt de Etxebarri (5) | Etxebarri | 31 |
| Forêt de Elantxobe (2) | Elantxobe | 30 |
| Forêt de Karrantza Harana / Valle de Carranza (372) | Karrantza Harana / Valle de Carranza | 30 |
| Forêt de Zalla (96) | Zalla | 30 |
| Forêt de Sopuerta (70) | Sopuerta | 30 |
| Forêt de Karrantza Harana / Valle de Carranza (475) | Karrantza Harana / Valle de Carranza | 30 |
| Forêt de Barrika (16) | Barrika | 30 |
| Forêt de Arrigorriaga (17) | Arrigorriaga | 30 |
| Forêt de Lezama (47) | Lezama | 30 |
| Forêt de Karrantza Harana / Valle de Carranza (320) | Karrantza Harana / Valle de Carranza | 29 |
| Forêt de Zalla (90) | Zalla | 29 |
| Bois de Karrantza Harana / Valle de Carranza (19) | Karrantza Harana / Valle de Carranza | 29 |
| Forêt de Markina-Xemein (59) | Markina-Xemein | 29 |
| Forêt de Elorrio (5) | Elorrio | 28 |
| Forêt de Zierbena (14) | Zierbena | 28 |
| Forêt de Galdames (6) | Galdames | 28 |
| Forêt de Portugalete | Portugalete | 28 |
| Forêt de Errigoiti | Errigoiti | 28 |
| Forêt de Errigoiti (4) | Errigoiti | 28 |
| Forêt de Errigoiti (12) | Errigoiti | 28 |
| Forêt de Loiu (41) | Loiu | 28 |
| Forêt de Zeanuri (100) | Zeanuri | 28 |
| Forêt de Zeanuri (103) | Zeanuri | 28 |
| Forêt de Dima (75) | Dima | 28 |
| Forêt de Ziortza-Bolibar (26) | Ziortza-Bolibar | 28 |
| Forêt de Balmaseda (61) | Balmaseda | 28 |
| Forêt de Santurtzi (2) | Santurtzi | 27 |
| Forêt de Mallabia | Mallabia | 27 |
| Bois de Erandio (5) | Erandio | 27 |
| Forêt de Kortezubi (27) | Kortezubi | 27 |
| Forêt de Muxika (35) | Muxika | 27 |
| Forêt de Alonsotegi (28) | Alonsotegi › Errekalde | 27 |
| Forêt de Ugao-Miraballes (3) | Ugao-Miraballes | 27 |
| Forêt de Galdakao (12) | Galdakao | 27 |
| Forêt de Bilbao (317) | Bilbao › Uribarri | 27 |
| Forêt de Artzentales (131) | Artzentales | 27 |
| Forêt de Gordexola (157) | Gordexola | 27 |
| Forêt de Balmaseda (60) | Balmaseda | 27 |
| Bois de Galdames (5) | Galdames | 26 |
| Bois de Barakaldo (30) | Barakaldo | 26 |
| Forêt de Etxebarria (4) | Etxebarria | 26 |
| Forêt de Karrantza Harana / Valle de Carranza (362) | Karrantza Harana / Valle de Carranza | 26 |
| Forêt de Artzentales (79) | Artzentales | 26 |
| Forêt de Sopuerta (97) | Sopuerta | 26 |
| Forêt de Forua (28) | Forua | 26 |
| Forêt de Barrika (15) | Barrika | 26 |
| Forêt de Dima (65) | Dima | 26 |
| Forêt de Dima (67) | Dima | 26 |
| Forêt de Galdakao (16) | Galdakao | 26 |
| Forêt de Muxika (39) | Muxika | 26 |
| Forêt de Karrantza Harana / Valle de Carranza (511) | Karrantza Harana / Valle de Carranza | 26 |
| Forêt de Elorrio (2) | Elorrio | 25 |
| Forêt de Bilbao (293) | Bilbao › Ibaiondo | 25 |
| Forêt de Dima (24) | Dima | 25 |
| Forêt de Karrantza Harana / Valle de Carranza (327) | Karrantza Harana / Valle de Carranza | 25 |
| Forêt de Artzentales (86) | Artzentales | 25 |
| Forêt de Sopuerta (14) | Sopuerta | 25 |
| Forêt de Artzentales (127) | Artzentales | 25 |
| Forêt de Elorrio (7) | Elorrio | 25 |
| Forêt de Urduliz (25) | Urduliz | 25 |
| Forêt de Zeberio (34) | Zeberio | 25 |
| Forêt de Markina-Xemein (43) | Markina-Xemein | 25 |
| Bois de Barakaldo (4) | Barakaldo | 24 |
| Forêt de Busturia (20) | Busturia | 24 |
| Forêt de Fruiz (4) | Fruiz | 24 |
| Forêt de Maruri-Jatabe (3) | Maruri-Jatabe | 24 |
| Forêt de Artzentales (55) | Artzentales | 24 |
| Forêt de Karrantza Harana / Valle de Carranza (413) | Karrantza Harana / Valle de Carranza | 24 |
| Forêt de Zeanuri (86) | Zeanuri | 24 |
| Forêt de Zeberio (31) | Zeberio | 24 |
| Forêt de Dima (55) | Dima | 24 |
| Forêt de Ziortza-Bolibar (27) | Ziortza-Bolibar | 24 |
| Forêt de Markina-Xemein (58) | Etxebarria | 24 |
| Forêt de Etxebarria (17) | Etxebarria | 24 |
| Forêt de Karrantza Harana / Valle de Carranza (510) | Karrantza Harana / Valle de Carranza | 24 |
| Forêt de Güeñes (12) | Güeñes | 23 |
| Forêt de Lemoiz | Lemoiz | 23 |
| Forêt de Abadiño (12) | Abadiño | 23 |
| Forêt de Karrantza Harana / Valle de Carranza (9) | Karrantza Harana / Valle de Carranza | 23 |
| Forêt de Karrantza Harana / Valle de Carranza (180) | Karrantza Harana / Valle de Carranza | 23 |
| Forêt de Karrantza Harana / Valle de Carranza (449) | Karrantza Harana / Valle de Carranza | 23 |
| Forêt de Artzentales (89) | Artzentales | 23 |
| Bois de Galdames (35) | Galdames | 23 |
| Forêt de Errigoiti (32) | Errigoiti | 23 |
| Forêt de Arrankudiaga-Zollo (23) | Arrankudiaga-Zollo | 23 |
| Forêt de Markina-Xemein (48) | Markina-Xemein | 23 |
| Forêt de Galdakao (17) | Galdakao | 23 |
| Forêt de Zalla (108) | Zalla | 23 |
| Forêt de Karrantza Harana / Valle de Carranza (514) | Karrantza Harana / Valle de Carranza | 23 |
| Forêt de Muskiz (26) | Muskiz | 23 |
| Forêt de Alonsotegi | Alonsotegi | 22 |
| Forêt de Berriatua (3) | Berriatua | 22 |
| Forêt de Errigoiti (2) | Errigoiti | 22 |
| Forêt de Sopela (11) | Sopela | 22 |
| Forêt de Ziortza-Bolibar (22) | Ziortza-Bolibar | 22 |
| Forêt de Karrantza Harana / Valle de Carranza (295) | Karrantza Harana / Valle de Carranza | 22 |
| Forêt de Karrantza Harana / Valle de Carranza (328) | Karrantza Harana / Valle de Carranza | 22 |
| Forêt de Balmaseda (22) | Balmaseda | 22 |
| Forêt de Sopuerta (104) | Sopuerta | 22 |
| Bois de Amorebieta-Etxano (317) | Amorebieta-Etxano | 22 |
| Forêt de Busturia (32) | Busturia | 22 |
| Forêt de Larrabetzu (25) | Larrabetzu | 22 |
| Forêt de Loiu (42) | Loiu | 22 |
| Forêt de Arrankudiaga-Zollo (24) | Arrankudiaga-Zollo | 22 |
| Forêt de Karrantza Harana / Valle de Carranza (513) | Karrantza Harana / Valle de Carranza | 22 |
| Forêt de Galdames (5) | Galdames | 21 |
| Forêt de Ereño | Ereño | 21 |
| Forêt de Zeanuri (35) | Zeanuri | 21 |
| Forêt de Amoroto (5) | Amoroto | 21 |
| Forêt de Ziortza-Bolibar (20) | Ziortza-Bolibar | 21 |
| Forêt de Etxebarria (9) | Etxebarria | 21 |
| Forêt de Karrantza Harana / Valle de Carranza (340) | Karrantza Harana / Valle de Carranza | 21 |
| Forêt de Trucios-Turtzioz (40) | Trucios-Turtzioz | 21 |
| Forêt de Sopuerta (28) | Sopuerta | 21 |
| Forêt de Zalla (23) | Zalla | 21 |
| Forêt de Sopuerta (83) | Sopuerta | 21 |
| Bois de Amorebieta-Etxano (360) | Amorebieta-Etxano | 21 |
| Forêt de Zeanuri (91) | Zeanuri | 21 |
| Forêt de Lemoa (8) | Lemoa | 21 |
| Forêt de Arrankudiaga-Zollo (20) | Arrankudiaga-Zollo | 21 |
| Forêt de Etxebarria (14) | Markina-Xemein | 21 |
| Forêt de Sopuerta (114) | Sopuerta | 21 |
| Forêt de Zaldibar | Zaldibar | 20 |
| Forêt de Igorre | Igorre | 20 |
| Forêt de Muxika (4) | Muxika | 20 |
| Bois de Ispaster | Ispaster | 20 |
| Forêt de Errigoiti (21) | Errigoiti | 20 |
| Forêt de Gamiz-Fika (17) | Gamiz-Fika | 20 |
| Forêt de Fruiz (20) | Gamiz-Fika | 20 |
| Forêt de Mendexa (4) | Mendexa | 20 |
| Forêt de Artzentales (61) | Artzentales | 20 |
| Forêt de Sopuerta (65) | Sopuerta | 20 |
| Bois de Izurtza (9) | Izurtza | 20 |
| Forêt de Ibarrangelu (33) | Ibarrangelu | 20 |
| Forêt de Morga (22) | Morga | 20 |
| Forêt de Arrieta (25) | Arrieta | 20 |
| Forêt de Lemoiz (29) | Lemoiz | 20 |
| Forêt de Zeanuri (89) | Zeanuri | 20 |
| Forêt de Dima (69) | Dima | 20 |
| Forêt de Igorre (25) | Igorre | 20 |
| Forêt de Güeñes (58) | Güeñes | 20 |
| Bois de Karrantza Harana / Valle de Carranza (24) | Karrantza Harana / Valle de Carranza | 20 |
| Forêt de Sondika (2) | Sondika | 19 |
| Forêt de Güeñes (2) | Güeñes | 19 |
| Bois de Barakaldo (3) | Barakaldo | 19 |
| Forêt de Valle de Trápaga-Trapagaran (24) | Valle de Trápaga-Trapagaran | 19 |
| Bois de Galdames (10) | Galdames | 19 |
| Forêt de Loiu (12) | Loiu | 19 |
| Forêt de Trucios-Turtzioz (13) | Trucios-Turtzioz | 19 |
| Forêt de Artzentales (27) | Artzentales | 19 |
| Forêt de Karrantza Harana / Valle de Carranza (467) | Karrantza Harana / Valle de Carranza | 19 |
| Forêt de Dima (53) | Dima | 19 |
| Forêt de Orozko (41) | Orozko | 19 |
| Forêt de Fruiz (22) | Fruiz | 19 |
| Forêt de Zeberio (32) | Zeberio | 19 |
| Forêt de Artea (10) | Artea | 19 |
| Forêt de Otxandio (30) | Otxandio | 19 |
| Forêt de Otxandio (31) | Otxandio | 19 |
| Forêt de Etxebarria (13) | Etxebarria | 19 |
| Forêt de Artzentales (134) | Artzentales | 19 |
| Forêt de Sopuerta (127) | Sopuerta | 19 |
| Meatzalde Goikoa Parkea | Valle de Trápaga-Trapagaran | 18 |
| Forêt de Ziortza-Bolibar (16) | Ziortza-Bolibar | 18 |
| Forêt de Karrantza Harana / Valle de Carranza (45) | Karrantza Harana / Valle de Carranza | 18 |
| Forêt de Karrantza Harana / Valle de Carranza (269) | Karrantza Harana / Valle de Carranza | 18 |
| Forêt de Trucios-Turtzioz (35) | Trucios-Turtzioz | 18 |
| Forêt de Galdames (50) | Galdames | 18 |
| Forêt de Muskiz (22) | Muskiz | 18 |
| Forêt de Güeñes (47) | Güeñes | 18 |
| Bois de Izurtza (2) | Izurtza | 18 |
| Forêt de Atxondo (30) | Atxondo | 18 |
| Forêt de Mungia (99) | Mungia | 18 |
| Forêt de Dima (68) | Dima | 18 |
| Forêt de Dima (76) | Dima | 18 |
| Forêt de Berriatua (16) | Berriatua | 18 |
| Forêt de Karrantza Harana / Valle de Carranza (530) | Karrantza Harana / Valle de Carranza | 18 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena | Abanto y Ciérvana-Abanto Zierbena | 17 |
| Forêt de Loiu | Loiu | 17 |
| Forêt de Valle de Trápaga-Trapagaran (26) | Valle de Trápaga-Trapagaran | 17 |
| Forêt de Bermeo (53) | Bermeo | 17 |
| Forêt de Busturia (22) | Busturia | 17 |
| Forêt de Busturia (24) | Busturia | 17 |
| Forêt de Lemoiz (4) | Lemoiz | 17 |
| Forêt de Sopela (6) | Sopela | 17 |
| Forêt de Artzentales (18) | Artzentales | 17 |
| Forêt de Zalla (25) | Zalla | 17 |
| Forêt de Muxika (34) | Muxika | 17 |
| Forêt de Bermeo (71) | Bermeo | 17 |
| Forêt de Mungia (91) | Mungia | 17 |
| Forêt de Zeanuri (98) | Zeanuri | 17 |
| Forêt de Zeanuri (110) | Zeanuri | 17 |
| Forêt de Dima (73) | Dima | 17 |
| Forêt de Berriatua (15) | Berriatua | 17 |
| Forêt de Galdakao (19) | Galdakao | 17 |
| Forêt de Karrantza Harana / Valle de Carranza (534) | Karrantza Harana / Valle de Carranza | 17 |
| Forêt de Galdakao | Galdakao | 16 |
| Forêt de Alonsotegi (2) | Alonsotegi | 16 |
| Forêt de Zierbena (11) | Zierbena | 16 |
| Forêt de Muskiz (15) | Muskiz | 16 |
| Forêt de Barakaldo (23) | Barakaldo | 16 |
| Forêt de Sondika (7) | Sondika › Deusto | 16 |
| Forêt de Ibarrangelu (16) | Ibarrangelu | 16 |
| Forêt de Artzentales (26) | Artzentales | 16 |
| Forêt de Karrantza Harana / Valle de Carranza (444) | Karrantza Harana / Valle de Carranza | 16 |
| Forêt de Artzentales (59) | Artzentales | 16 |
| Forêt de Zalla (18) | Zalla | 16 |
| Forêt de Zalla (80) | Zalla | 16 |
| Forêt de Karrantza Harana / Valle de Carranza (489) | Karrantza Harana / Valle de Carranza | 16 |
| Forêt de Atxondo (27) | Atxondo | 16 |
| Forêt de Bermeo (63) | Bermeo | 16 |
| Forêt de Gernika-Lumo (22) | Gernika-Lumo | 16 |
| Forêt de Gorliz (39) | Gorliz | 16 |
| Forêt de Zeanuri (97) | Zeanuri | 16 |
| Forêt de Artea (11) | Artea | 16 |
| Forêt de Zeanuri (112) | Zeanuri | 16 |
| Forêt de Ugao-Miraballes (4) | Ugao-Miraballes | 16 |
| Forêt de Karrantza Harana / Valle de Carranza (520) | Karrantza Harana / Valle de Carranza | 16 |
| Forêt de Trucios-Turtzioz (71) | Trucios-Turtzioz | 16 |
| Bois de Galdames | Galdames | 15 |
| Forêt de Durango (2) | Durango | 15 |
| Forêt de Bilbao (296) | Bilbao › Ibaiondo | 15 |
| Forêt de Fruiz (11) | Fruiz | 15 |
| Forêt de Arrigorriaga (9) | Arrigorriaga | 15 |
| Forêt de Karrantza Harana / Valle de Carranza (344) | Karrantza Harana / Valle de Carranza | 15 |
| Forêt de Trucios-Turtzioz (25) | Trucios-Turtzioz | 15 |
| Forêt de Artzentales (12) | Artzentales | 15 |
| Forêt de Artzentales (92) | Artzentales | 15 |
| Forêt de Amorebieta-Etxano (41) | Amorebieta-Etxano | 15 |
| Forêt de Sopuerta (66) | Sopuerta | 15 |
| Forêt de Dima (71) | Dima | 15 |
| Forêt de Dima (80) | Dima | 15 |
| Forêt de Ziortza-Bolibar (33) | Ziortza-Bolibar | 15 |
| Forêt de Usansolo (4) | Usansolo | 15 |
| Forêt de Karrantza Harana / Valle de Carranza (532) | Karrantza Harana / Valle de Carranza | 15 |
| Forêt de Galdames (79) | Galdames | 15 |
| Forêt de Gordexola (7) | Gordexola | 14 |
| Bois de Galdames (24) | Galdames | 14 |
| Bois de Güeñes (4) | Güeñes | 14 |
| Forêt de Sondika (22) | Sondika | 14 |
| Forêt de Muxika | Muxika | 14 |
| Forêt de Ibarrangelu (6) | Ibarrangelu | 14 |
| Forêt de Maruri-Jatabe (10) | Maruri-Jatabe | 14 |
| Forêt de Berango (15) | Berango | 14 |
| Forêt de Karrantza Harana / Valle de Carranza (2) | Karrantza Harana / Valle de Carranza | 14 |
| Forêt de Karrantza Harana / Valle de Carranza (276) | Karrantza Harana / Valle de Carranza | 14 |
| Forêt de Trucios-Turtzioz (12) | Trucios-Turtzioz | 14 |
| Forêt de Artzentales (10) | Artzentales | 14 |
| Forêt de Artzentales (11) | Artzentales | 14 |
| Forêt de Balmaseda (12) | Balmaseda | 14 |
| Forêt de Artzentales (98) | Artzentales | 14 |
| Forêt de Zalla (49) | Zalla | 14 |
| Forêt de Lezama (14) | Lezama | 14 |
| Forêt de Galdames (52) | Galdames | 14 |
| Forêt de Karrantza Harana / Valle de Carranza (476) | Karrantza Harana / Valle de Carranza | 14 |
| Forêt de Sopuerta (93) | Sopuerta | 14 |
| Forêt de Elorrio (18) | Elorrio | 14 |
| Bois de Durango (5) | Durango | 14 |
| Forêt de Ajangiz (16) | Ajangiz | 14 |
| Forêt de Lemoiz (31) | Lemoiz | 14 |
| Forêt de Zeanuri (111) | Zeanuri | 14 |
| Forêt de Amoroto (11) | Amoroto | 14 |
| Forêt de Karrantza Harana / Valle de Carranza (512) | Karrantza Harana / Valle de Carranza | 14 |
| Forêt de Güeñes (59) | Güeñes | 14 |
| Bois de Sopuerta (2) | Sopuerta | 14 |
| Forêt de Markina-Xemein (12) | Markina-Xemein | 13 |
| Forêt de Durango | Durango | 13 |
| Bois de Muskiz | Muskiz | 13 |
| Bois de Güeñes (9) | Güeñes | 13 |
| Forêt de Amorebieta-Etxano (10) | Amorebieta-Etxano | 13 |
| Forêt de Dima (35) | Dima | 13 |
| Forêt de Ziortza-Bolibar (18) | Ziortza-Bolibar | 13 |
| Forêt de Karrantza Harana / Valle de Carranza (108) | Karrantza Harana / Valle de Carranza | 13 |
| Forêt de Karrantza Harana / Valle de Carranza (186) | Karrantza Harana / Valle de Carranza | 13 |
| Forêt de Artzentales (75) | Artzentales | 13 |
| Forêt de Sopuerta (38) | Sopuerta | 13 |
| Forêt de Sopuerta (44) | Sopuerta | 13 |
| Forêt de Sopuerta (88) | Sopuerta | 13 |
| Forêt de Galdames (66) | Galdames | 13 |
| Forêt de Karrantza Harana / Valle de Carranza (480) | Karrantza Harana / Valle de Carranza | 13 |
| Forêt de Muskiz (24) | Muskiz | 13 |
| Forêt de Gamiz-Fika (45) | Gamiz-Fika | 13 |
| Forêt de Gorliz (38) | Gorliz | 13 |
| Forêt de Bilbao (315) | Bilbao › Ibaiondo | 13 |
| Forêt de Alonsotegi (32) | Alonsotegi | 13 |
| Forêt de Ispaster (18) | Ispaster | 13 |
| Forêt de Balmaseda (55) | Balmaseda | 13 |
| Forêt de Sopuerta (107) | Sopuerta | 13 |
| Forêt de Sopuerta (117) | Sopuerta | 13 |
| Forêt de Sopuerta (126) | Sopuerta | 13 |
| Forêt de Barakaldo (2) | Valle de Trápaga-Trapagaran | 12 |
| Forêt de Iurreta (5) | Iurreta | 12 |
| Forêt de Sondika (8) | Sondika | 12 |
| Forêt de Bilbao (127) | Bilbao › Errekalde | 12 |
| Forêt de Bermeo (35) | Bermeo | 12 |
| Forêt de Mundaka (18) | Mundaka | 12 |
| Forêt de Busturia (25) | Busturia | 12 |
| Forêt de Gautegiz Arteaga (2) | Gautegiz Arteaga | 12 |
| Forêt de Elantxobe (3) | Elantxobe | 12 |
| Forêt de Kortezubi (3) | Kortezubi | 12 |
| Forêt de Mungia (69) | Mungia | 12 |
| Forêt de Gatika (48) | Loiu | 12 |
| Forêt de Mungia (80) | Mungia | 12 |
| Forêt de Artea (2) | Artea | 12 |
| Forêt de Karrantza Harana / Valle de Carranza (30) | Karrantza Harana / Valle de Carranza | 12 |
| Forêt de Trucios-Turtzioz (34) | Trucios-Turtzioz | 12 |
| Forêt de Sopuerta (54) | Sopuerta | 12 |
| Forêt de Sopuerta (99) | Sopuerta | 12 |
| Bois de Izurtza (21) | Izurtza | 12 |
| Bois de Durango (39) | Durango | 12 |
| Bois de Iurreta (65) | Iurreta | 12 |
| Forêt de Abadiño (13) | Abadiño | 12 |
| Forêt de Bermeo (66) | Bermeo | 12 |
| Forêt de Zeanuri (76) | Zeanuri | 12 |
| Forêt de Errigoiti (31) | Errigoiti | 12 |
| Forêt de Maruri-Jatabe (11) | Maruri-Jatabe | 12 |
| Forêt de Dima (64) | Dima | 12 |
| Forêt de Dima (74) | Dima | 12 |
| Forêt de Balmaseda (63) | Balmaseda | 12 |
| Forêt de Güeñes (6) | Güeñes | 11 |
| Forêt de Muskiz (2) | Muskiz | 11 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (9) | Abanto y Ciérvana-Abanto Zierbena | 11 |
| Bois de Abanto y Ciérvana-Abanto Zierbena | Abanto y Ciérvana-Abanto Zierbena | 11 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (2) | Abanto y Ciérvana-Abanto Zierbena | 11 |
| Bois de Galdames (13) | Galdames | 11 |
| Bois de Galdames (18) | Galdames | 11 |
| Bois de Galdames (26) | Galdames | 11 |
| Forêt de Arrieta | Arrieta | 11 |
| Forêt de Ibarrangelu (7) | Ibarrangelu | 11 |
| Forêt de Ibarrangelu (12) | Ibarrangelu | 11 |
| Forêt de Ibarrangelu (18) | Ibarrangelu | 11 |
| Forêt de Morga (3) | Morga | 11 |
| Forêt de Kortezubi (18) | Kortezubi | 11 |
| Forêt de Bakio (5) | Bakio | 11 |
| Forêt de Atxondo (6) | Atxondo | 11 |
| Forêt de Atxondo (9) | Atxondo | 11 |
| Forêt de Laukiz (32) | Laukiz | 11 |
| Forêt de Karrantza Harana / Valle de Carranza (146) | Karrantza Harana / Valle de Carranza | 11 |
| Forêt de Karrantza Harana / Valle de Carranza (353) | Karrantza Harana / Valle de Carranza | 11 |
| Forêt de Trucios-Turtzioz (11) | Trucios-Turtzioz | 11 |
| Forêt de Artzentales (88) | Artzentales | 11 |
| Forêt de Balmaseda (16) | Balmaseda | 11 |
| Forêt de Zalla (9) | Zalla | 11 |
| Forêt de Karrantza Harana / Valle de Carranza (469) | Karrantza Harana / Valle de Carranza | 11 |
| Forêt de Karrantza Harana / Valle de Carranza (482) | Karrantza Harana / Valle de Carranza | 11 |
| Forêt de Trucios-Turtzioz (60) | Trucios-Turtzioz | 11 |
| Forêt de Fruiz (21) | Fruiz | 11 |
| Forêt de Mungia (100) | Mungia | 11 |
| Forêt de Karrantza Harana / Valle de Carranza (504) | Karrantza Harana / Valle de Carranza | 11 |
| Forêt de Güeñes (56) | Güeñes | 11 |
| Forêt de Galdames (77) | Galdames | 11 |
| Forêt de Sopuerta (119) | Sopuerta | 11 |
| Forêt de Sopuerta (121) | Sopuerta | 11 |
| Tellaetxe | Barakaldo | 10 |
| Illunbe - Montefuerte parkea | Arrigorriaga › Ibaiondo | 10 |
| Forêt de Urduña / Orduña (8) | Urduña / Orduña | 10 |
| Forêt de Urduña / Orduña (16) | Urduña / Orduña | 10 |
| Akarlanda | Erandio | 10 |
| Forêt de Ortuella (5) | Ortuella | 10 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (6) | Abanto y Ciérvana-Abanto Zierbena | 10 |
| Bois de Galdames (16) | Galdames | 10 |
| Forêt de Bermeo (3) | Bermeo | 10 |
| Bois de Amorebieta-Etxano (2) | Amorebieta-Etxano | 10 |
| Forêt de Arrieta (19) | Fruiz | 10 |
| Forêt de Laukiz (21) | Laukiz | 10 |
| Forêt de Plentzia (3) | Plentzia | 10 |
| Forêt de Gorliz (18) | Gorliz | 10 |
| Forêt de Ziortza-Bolibar (15) | Ziortza-Bolibar | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (10) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (46) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (252) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (277) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (363) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Trucios-Turtzioz | Trucios-Turtzioz | 10 |
| Forêt de Artzentales (5) | Artzentales | 10 |
| Forêt de Trucios-Turtzioz (49) | Trucios-Turtzioz | 10 |
| Forêt de Artzentales (41) | Artzentales | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (408) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Sopuerta (4) | Sopuerta | 10 |
| Forêt de Zalla (11) | Zalla | 10 |
| Forêt de Güeñes (17) | Güeñes | 10 |
| Forêt de Güeñes (20) | Güeñes | 10 |
| Forêt de Sopuerta (74) | Sopuerta | 10 |
| Forêt de Sopuerta (102) | Sopuerta | 10 |
| Bois de Valle de Trápaga-Trapagaran (37) | Valle de Trápaga-Trapagaran | 10 |
| Forêt de Arratzu (11) | Arratzu | 10 |
| Forêt de Ondarroa (3) | Ondarroa | 10 |
| Forêt de Gatika (71) | Gatika | 10 |
| Forêt de Laukiz (34) | Laukiz | 10 |
| Forêt de Mendexa (10) | Mendexa | 10 |
| Forêt de Zalla (107) | Zalla | 10 |
| Forêt de Amorebieta-Etxano (85) | Amorebieta-Etxano | 10 |
| Forêt de Sopuerta (115) | Sopuerta | 10 |
| Forêt de Sopuerta (116) | Sopuerta | 10 |
| Forêt de Karrantza Harana / Valle de Carranza (527) | Karrantza Harana / Valle de Carranza | 10 |
| Forêt de Muskiz (27) | Muskiz | 10 |
| Forêt de Sopuerta (128) | Sopuerta | 10 |
| Forêt de Bilbao ⚠️ | Bilbao › Ibaiondo | 9 |
| Forêt de Urduña / Orduña (9) ⚠️ | Urduña / Orduña | 9 |
| Forêt de Iurreta (2) ⚠️ | Iurreta | 9 |
| Forêt de Santurtzi (3) ⚠️ | Santurtzi | 9 |
| Bois de Galdames (4) ⚠️ | Galdames | 9 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (7) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 9 |
| Bois de Valle de Trápaga-Trapagaran (9) ⚠️ | Valle de Trápaga-Trapagaran | 9 |
| Bois de Barakaldo (18) ⚠️ | Barakaldo | 9 |
| Bois de Galdames (9) ⚠️ | Galdames | 9 |
| Forêt de Barakaldo (25) ⚠️ | Barakaldo | 9 |
| Parque Periurbano Arraizmendi ⚠️ | Bilbao › Errekalde | 9 |
| Forêt de Bilbao (227) ⚠️ | Bilbao › Ibaiondo | 9 |
| Forêt de Bermeo (22) ⚠️ | Bermeo | 9 |
| Forêt de Busturia (10) ⚠️ | Busturia | 9 |
| Forêt de Busturia (21) ⚠️ | Busturia | 9 |
| Forêt de Busturia (23) ⚠️ | Busturia | 9 |
| Forêt de Muxika (7) ⚠️ | Muxika | 9 |
| Forêt de Mungia (15) ⚠️ | Mungia | 9 |
| Forêt de Gatika (46) ⚠️ | Gatika | 9 |
| Forêt de Gatika (58) ⚠️ | Gatika | 9 |
| Forêt de Leioa (65) ⚠️ | Getxo | 9 |
| Forêt de Zeanuri (44) ⚠️ | Zeanuri | 9 |
| Forêt de Dima (36) ⚠️ | Dima | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (35) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (144) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (250) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (270) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (347) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Trucios-Turtzioz (47) ⚠️ | Trucios-Turtzioz | 9 |
| Forêt de Artzentales (36) ⚠️ | Artzentales | 9 |
| Forêt de Artzentales (106) ⚠️ | Artzentales | 9 |
| Forêt de Balmaseda (23) ⚠️ | Balmaseda | 9 |
| Forêt de Zalla (13) ⚠️ | Zalla | 9 |
| Forêt de Zalla (47) ⚠️ | Zalla | 9 |
| Forêt de Gordexola (14) ⚠️ | Gordexola | 9 |
| Forêt de Sopuerta (64) ⚠️ | Sopuerta | 9 |
| Forêt de Sopuerta (67) ⚠️ | Sopuerta | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (471) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (474) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (478) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Bois de Izurtza (23) ⚠️ | Izurtza | 9 |
| Bois de Durango (40) ⚠️ | Durango | 9 |
| Bois de Iurreta (53) ⚠️ | Iurreta | 9 |
| Forêt de Arrieta (22) ⚠️ | Errigoiti | 9 |
| Forêt de Errigoiti (27) ⚠️ | Errigoiti | 9 |
| Forêt de Forua (29) ⚠️ | Forua | 9 |
| Forêt de Zeanuri (92) ⚠️ | Zeanuri | 9 |
| Forêt de Zeanuri (108) ⚠️ | Zeanuri | 9 |
| Forêt de Ispaster (19) ⚠️ | Ispaster | 9 |
| Forêt de Ziortza-Bolibar (30) ⚠️ | Ziortza-Bolibar | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (508) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Sopuerta (106) ⚠️ | Sopuerta | 9 |
| Forêt de Gordexola (155) ⚠️ | Gordexola | 9 |
| Forêt de Trucios-Turtzioz (69) ⚠️ | Trucios-Turtzioz | 9 |
| Forêt de Galdames (74) ⚠️ | Galdames | 9 |
| Forêt de Galdames (78) ⚠️ | Galdames | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (526) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (528) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Forêt de Trucios-Turtzioz (72) ⚠️ | Trucios-Turtzioz | 9 |
| Forêt de Karrantza Harana / Valle de Carranza (535) ⚠️ | Karrantza Harana / Valle de Carranza | 9 |
| Parc de Valle de Trápaga-Trapagaran (8) ⚠️ | Valle de Trápaga-Trapagaran | 8 |
| Bois de Barakaldo (33) ⚠️ | Barakaldo | 8 |
| Bois de Güeñes (27) ⚠️ | Güeñes | 8 |
| Forêt de Bermeo (45) ⚠️ | Bermeo | 8 |
| Forêt de Sukarrieta (2) ⚠️ | Sukarrieta | 8 |
| Forêt de Ibarrangelu (13) ⚠️ | Ibarrangelu | 8 |
| Forêt de Dima (10) ⚠️ | Dima | 8 |
| Forêt de Dima (20) ⚠️ | Dima | 8 |
| Forêt de Mungia (36) ⚠️ | Mungia | 8 |
| Forêt de Gatika (28) ⚠️ | Gatika | 8 |
| Forêt de Laukiz (19) ⚠️ | Laukiz | 8 |
| Forêt de Ziortza-Bolibar (17) ⚠️ | Ziortza-Bolibar | 8 |
| Peripandoko korta ⚠️ | Alonsotegi | 8 |
| Gongedako korta ⚠️ | Alonsotegi | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (85) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (104) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (267) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Forêt de Trucios-Turtzioz (16) ⚠️ | Trucios-Turtzioz | 8 |
| Forêt de Artzentales (4) ⚠️ | Artzentales | 8 |
| Forêt de Artzentales (16) ⚠️ | Artzentales | 8 |
| Forêt de Balmaseda (18) ⚠️ | Balmaseda | 8 |
| Forêt de Balmaseda (42) ⚠️ | Balmaseda | 8 |
| Forêt de Zalla (53) ⚠️ | Zalla | 8 |
| Forêt de Galdames (30) ⚠️ | Galdames | 8 |
| Forêt de Sopuerta (61) ⚠️ | Sopuerta | 8 |
| Forêt de Gordexola (113) ⚠️ | Gordexola | 8 |
| Forêt de Amorebieta-Etxano (64) ⚠️ | Amorebieta-Etxano | 8 |
| Forêt de Amorebieta-Etxano (76) ⚠️ | Amorebieta-Etxano | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (468) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (472) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Forêt de Artzentales (124) ⚠️ | Artzentales | 8 |
| Bois de Galdakao (13) ⚠️ | Galdakao | 8 |
| Forêt de Elorrio (10) ⚠️ | Elorrio | 8 |
| Bois de Izurtza (38) ⚠️ | Izurtza | 8 |
| Bois de Durango (19) ⚠️ | Durango | 8 |
| Forêt de Elorrio (19) ⚠️ | Elorrio | 8 |
| Forêt de Bermeo (64) ⚠️ | Bermeo | 8 |
| Forêt de Zeanuri (90) ⚠️ | Zeanuri | 8 |
| Forêt de Zeanuri (104) ⚠️ | Zeanuri | 8 |
| Forêt de Otxandio (28) ⚠️ | Otxandio | 8 |
| Forêt de Igorre (21) ⚠️ | Igorre | 8 |
| Forêt de Dima (70) ⚠️ | Dima | 8 |
| Forêt de Arrigorriaga (12) ⚠️ | Arrigorriaga | 8 |
| Forêt de Karrantza Harana / Valle de Carranza (517) ⚠️ | Karrantza Harana / Valle de Carranza | 8 |
| Larreagaburu parkea (2) ⚠️ | Bilbao › Begoña | 7 |
| Forêt de Ondarroa (2) ⚠️ | Ondarroa | 7 |
| Forêt de Bilbao (11) ⚠️ | Bilbao › Deusto | 7 |
| Forêt de Erandio (5) ⚠️ | Erandio | 7 |
| Bois de Durango ⚠️ | Durango | 7 |
| Bois de Valle de Trápaga-Trapagaran (13) ⚠️ | Valle de Trápaga-Trapagaran | 7 |
| Bois de Valle de Trápaga-Trapagaran (14) ⚠️ | Valle de Trápaga-Trapagaran | 7 |
| Bois de Barakaldo (11) ⚠️ | Barakaldo | 7 |
| Forêt de Amorebieta-Etxano (12) ⚠️ | Amorebieta-Etxano | 7 |
| Forêt de Amorebieta-Etxano (15) ⚠️ | Amorebieta-Etxano | 7 |
| Forêt de Bilbao (215) ⚠️ | Bilbao › Basurtu-Zorrotza | 7 |
| Forêt de Barakaldo (38) ⚠️ | Barakaldo | 7 |
| Forêt de Barakaldo (42) ⚠️ | Barakaldo | 7 |
| Forêt de Muxika (8) ⚠️ | Muxika | 7 |
| Forêt de Mungia (21) ⚠️ | Mungia | 7 |
| Forêt de Mungia (57) ⚠️ | Mungia | 7 |
| Forêt de Gatika (8) ⚠️ | Gatika | 7 |
| Forêt de Getxo (7) ⚠️ | Getxo | 7 |
| Forêt de Getxo (10) ⚠️ | Getxo | 7 |
| Forêt de Artea (4) ⚠️ | Artea | 7 |
| Forêt de Arrigorriaga (5) ⚠️ | Arrigorriaga | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (121) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (166) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (273) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (305) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (312) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (317) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (349) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (351) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (354) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Trucios-Turtzioz (32) ⚠️ | Trucios-Turtzioz | 7 |
| Forêt de Artzentales (15) ⚠️ | Artzentales | 7 |
| Forêt de Artzentales (32) ⚠️ | Artzentales | 7 |
| Forêt de Artzentales (38) ⚠️ | Artzentales | 7 |
| Forêt de Artzentales (46) ⚠️ | Artzentales | 7 |
| Forêt de Sopuerta (20) ⚠️ | Sopuerta | 7 |
| Forêt de Zalla (10) ⚠️ | Zalla | 7 |
| Forêt de Balmaseda (47) ⚠️ | Balmaseda | 7 |
| Forêt de Zalla (30) ⚠️ | Zalla | 7 |
| Forêt de Gordexola (49) ⚠️ | Gordexola | 7 |
| Forêt de Güeñes (34) ⚠️ | Güeñes | 7 |
| Forêt de Amorebieta-Etxano (54) ⚠️ | Amorebieta-Etxano | 7 |
| Forêt de Amorebieta-Etxano (78) ⚠️ | Amorebieta-Etxano | 7 |
| Forêt de Galdames (49) ⚠️ | Galdames | 7 |
| Forêt de Artzentales (122) ⚠️ | Artzentales | 7 |
| Forêt de Trucios-Turtzioz (68) ⚠️ | Trucios-Turtzioz | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (486) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (487) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Bois de Iurreta (70) ⚠️ | Iurreta | 7 |
| Bois de Iurreta (73) ⚠️ | Iurreta | 7 |
| Forêt de Ibarrangelu (34) ⚠️ | Ibarrangelu | 7 |
| Forêt de Gamiz-Fika (46) ⚠️ | Gamiz-Fika | 7 |
| Forêt de Dima (72) ⚠️ | Dima | 7 |
| Forêt de Lemoa (9) ⚠️ | Lemoa | 7 |
| Forêt de Galdames (71) ⚠️ | Galdames | 7 |
| Forêt de Artzentales (133) ⚠️ | Artzentales | 7 |
| Forêt de Karrantza Harana / Valle de Carranza (529) ⚠️ | Karrantza Harana / Valle de Carranza | 7 |
| Etxebarria parkea ⚠️ | Bilbao › Ibaiondo | 6 |
| Larreagaburu parkea ⚠️ | Bilbao › Begoña | 6 |
| Kobetamendi parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 6 |
| Forêt de Bilbao (7) ⚠️ | Bilbao › Deusto | 6 |
| Forêt de Zierbena (20) ⚠️ | Zierbena | 6 |
| Parc de Valle de Trápaga-Trapagaran (5) ⚠️ | Valle de Trápaga-Trapagaran | 6 |
| Forêt de Galdames (7) ⚠️ | Galdames | 6 |
| Forêt de Erandio (2) ⚠️ | Erandio | 6 |
| Bois de Basauri ⚠️ | Basauri | 6 |
| Bois de Galdames (3) ⚠️ | Galdames | 6 |
| Bois de Barakaldo (10) ⚠️ | Barakaldo | 6 |
| Artatza parkea ⚠️ | Leioa | 6 |
| Forêt de Galdames (24) ⚠️ | Galdames | 6 |
| Bois de Barakaldo (32) ⚠️ | Güeñes | 6 |
| Bois de Güeñes (16) ⚠️ | Güeñes | 6 |
| Forêt de Bilbao (223) ⚠️ | Bilbao › Errekalde | 6 |
| Forêt de Barakaldo (41) ⚠️ | Barakaldo | 6 |
| Forêt de Bermeo (15) ⚠️ | Bermeo | 6 |
| Forêt de Bermeo (50) ⚠️ | Bermeo | 6 |
| Forêt de Forua (7) ⚠️ | Forua | 6 |
| Forêt de Elantxobe ⚠️ | Elantxobe | 6 |
| Forêt de Fruiz ⚠️ | Fruiz | 6 |
| Forêt de Abadiño (6) ⚠️ | Abadiño | 6 |
| Forêt de Mañaria (5) ⚠️ | Mañaria | 6 |
| Forêt de Ziortza-Bolibar (7) ⚠️ | Ziortza-Bolibar | 6 |
| Forêt de Orozko (16) ⚠️ | Orozko | 6 |
| Forêt de Fruiz (12) ⚠️ | Fruiz | 6 |
| Forêt de Mungia (40) ⚠️ | Mungia | 6 |
| Forêt de Gatika (27) ⚠️ | Gatika | 6 |
| Forêt de Gatika (47) ⚠️ | Gatika | 6 |
| Forêt de Laukiz (28) ⚠️ | Laukiz | 6 |
| Forêt de Gorliz (15) ⚠️ | Gorliz | 6 |
| Forêt de Loiu (19) ⚠️ | Loiu | 6 |
| Forêt de Abadiño (8) ⚠️ | Abadiño | 6 |
| Forêt de Markina-Xemein (28) ⚠️ | Markina-Xemein | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (4) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (38) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (42) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (65) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (114) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (145) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Bois de Karrantza Harana / Valle de Carranza ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (248) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (271) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (291) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (324) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (341) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (348) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (381) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Sopuerta (24) ⚠️ | Sopuerta | 6 |
| Forêt de Zalla (8) ⚠️ | Zalla | 6 |
| Forêt de Zalla (84) ⚠️ | Zalla | 6 |
| Forêt de Zalla (87) ⚠️ | Zalla | 6 |
| Forêt de Galdames (32) ⚠️ | Galdames | 6 |
| Forêt de Galdames (44) ⚠️ | Galdames | 6 |
| Forêt de Gordexola (40) ⚠️ | Gordexola | 6 |
| Forêt de Amorebieta-Etxano (79) ⚠️ | Amorebieta-Etxano | 6 |
| Forêt de Sopuerta (79) ⚠️ | Sopuerta | 6 |
| Forêt de Galdames (56) ⚠️ | Galdames | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (483) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Artzentales (123) ⚠️ | Artzentales | 6 |
| Forêt de Balmaseda (53) ⚠️ | Balmaseda | 6 |
| Forêt de Artzentales (130) ⚠️ | Artzentales | 6 |
| Bois de Amorebieta-Etxano (219) ⚠️ | Amorebieta-Etxano | 6 |
| Bois de Amorebieta-Etxano (332) ⚠️ | Amorebieta-Etxano | 6 |
| Forêt de Larrabetzu (21) ⚠️ | Larrabetzu | 6 |
| Forêt de Atxondo (26) ⚠️ | Atxondo | 6 |
| Forêt de Mungia (92) ⚠️ | Mungia | 6 |
| Forêt de Gatika (70) ⚠️ | Gatika | 6 |
| Forêt de Gorliz (37) ⚠️ | Gorliz | 6 |
| Forêt de Markina-Xemein (55) ⚠️ | Markina-Xemein | 6 |
| Forêt de Karrantza Harana / Valle de Carranza (516) ⚠️ | Karrantza Harana / Valle de Carranza | 6 |
| Forêt de Sopuerta (122) ⚠️ | Sopuerta | 6 |
| Forêt de Mundaka (21) ⚠️ | Mundaka | 6 |
| Bois de Lekeitio ⚠️ | Lekeitio | 5 |
| Parc de Ispaster ⚠️ | Ispaster | 5 |
| Bizkotxalde parkea ⚠️ | Basauri | 5 |
| Forêt de Urduña / Orduña (12) ⚠️ | Urduña / Orduña | 5 |
| Forêt de Urduña / Orduña (20) ⚠️ | Urduña / Orduña | 5 |
| Arboretum EHU ⚠️ | Leioa | 5 |
| Forêt de Galdames (20) ⚠️ | Galdames | 5 |
| Forêt de Galdames (23) ⚠️ | Galdames | 5 |
| Forêt de Erandio (6) ⚠️ | Erandio | 5 |
| Zona de reforestada ⚠️ | Bilbao › Basurtu-Zorrotza | 5 |
| Forêt de Mallabia (2) ⚠️ | Mallabia | 5 |
| Bois de Atxondo ⚠️ | Atxondo | 5 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (4) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 5 |
| Bois de Muskiz (2) ⚠️ | Muskiz | 5 |
| Bois de Ortuella (8) ⚠️ | Ortuella | 5 |
| Bois de Muskiz (25) ⚠️ | Muskiz | 5 |
| Bois de Galdames (31) ⚠️ | Galdames | 5 |
| Bois de Alonsotegi ⚠️ | Alonsotegi | 5 |
| Bois de Alonsotegi (15) ⚠️ | Alonsotegi | 5 |
| Bois de Güeñes (31) ⚠️ | Güeñes | 5 |
| Forêt de Bilbao (47) ⚠️ | Bilbao › Uribarri | 5 |
| Forêt de Bilbao (71) ⚠️ | Bilbao › Uribarri | 5 |
| Forêt de Erandio (24) ⚠️ | Erandio | 5 |
| Forêt de Sondika (17) ⚠️ | Sondika | 5 |
| Forêt de Bilbao (97) ⚠️ | Bilbao › Ibaiondo | 5 |
| Forêt de Bilbao (165) ⚠️ | Bilbao › Errekalde | 5 |
| Forêt de Bilbao (204) ⚠️ | Bilbao › Errekalde | 5 |
| Forêt de Mundaka (5) ⚠️ | Mundaka | 5 |
| Forêt de Murueta (8) ⚠️ | Murueta | 5 |
| Forêt de Errigoiti (6) ⚠️ | Errigoiti | 5 |
| Forêt de Muxika (5) ⚠️ | Muxika | 5 |
| Forêt de Ibarrangelu ⚠️ | Ibarrangelu | 5 |
| Forêt de Ibarrangelu (8) ⚠️ | Ibarrangelu | 5 |
| Forêt de Ibarrangelu (14) ⚠️ | Ibarrangelu | 5 |
| Forêt de Gautegiz Arteaga ⚠️ | Gautegiz Arteaga | 5 |
| Forêt de Ibarrangelu (22) ⚠️ | Ibarrangelu | 5 |
| Forêt de Ibarrangelu (27) ⚠️ | Ibarrangelu | 5 |
| Forêt de Kortezubi (8) ⚠️ | Kortezubi | 5 |
| Forêt de Ajangiz (12) ⚠️ | Ajangiz | 5 |
| Forêt de Berriz (6) ⚠️ | Berriz | 5 |
| Forêt de Gamiz-Fika ⚠️ | Gamiz-Fika | 5 |
| Forêt de Amorebieta-Etxano (20) ⚠️ | Amorebieta-Etxano | 5 |
| Forêt de Maruri-Jatabe (7) ⚠️ | Maruri-Jatabe | 5 |
| Forêt de Mungia (27) ⚠️ | Mungia | 5 |
| Forêt de Gamiz-Fika (21) ⚠️ | Mungia | 5 |
| Forêt de Mungia (35) ⚠️ | Mungia | 5 |
| Forêt de Mungia (61) ⚠️ | Mungia | 5 |
| Forêt de Gatika (40) ⚠️ | Gatika | 5 |
| Forêt de Urduliz (4) ⚠️ | Urduliz | 5 |
| Forêt de Lemoiz (24) ⚠️ | Lemoiz | 5 |
| Forêt de Sopela (14) ⚠️ | Berango | 5 |
| Forêt de Mungia (82) ⚠️ | Mungia | 5 |
| Forêt de Derio (2) ⚠️ | Derio | 5 |
| Forêt de Loiu (13) ⚠️ | Loiu | 5 |
| Forêt de Otxandio (17) ⚠️ | Otxandio | 5 |
| Forêt de Berriz (28) ⚠️ | Berriz | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (55) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (87) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (179) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (200) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (230) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (260) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (265) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (274) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (285) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (287) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Trucios-Turtzioz (3) ⚠️ | Trucios-Turtzioz | 5 |
| Forêt de Trucios-Turtzioz (17) ⚠️ | Trucios-Turtzioz | 5 |
| Forêt de Trucios-Turtzioz (21) ⚠️ | Trucios-Turtzioz | 5 |
| Forêt de Artzentales (13) ⚠️ | Artzentales | 5 |
| Forêt de Artzentales (29) ⚠️ | Artzentales | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (414) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (428) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Artzentales (62) ⚠️ | Artzentales | 5 |
| Forêt de Artzentales (63) ⚠️ | Artzentales | 5 |
| Forêt de Artzentales (85) ⚠️ | Artzentales | 5 |
| Forêt de Balmaseda (7) ⚠️ | Balmaseda | 5 |
| Forêt de Balmaseda (15) ⚠️ | Balmaseda | 5 |
| Forêt de Zalla ⚠️ | Zalla | 5 |
| Forêt de Zalla (5) ⚠️ | Zalla | 5 |
| Forêt de Zalla (24) ⚠️ | Zalla | 5 |
| Forêt de Zalla (33) ⚠️ | Zalla | 5 |
| Forêt de Zalla (46) ⚠️ | Zalla | 5 |
| Forêt de Güeñes (21) ⚠️ | Güeñes | 5 |
| Forêt de Zalla (75) ⚠️ | Zalla | 5 |
| Forêt de Gordexola (31) ⚠️ | Gordexola | 5 |
| Forêt de Lezama (27) ⚠️ | Lezama | 5 |
| Forêt de Sopuerta (73) ⚠️ | Sopuerta | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (465) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (481) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Artzentales (126) ⚠️ | Artzentales | 5 |
| Forêt de Güeñes (48) ⚠️ | Güeñes | 5 |
| Bois de Elorrio ⚠️ | Elorrio | 5 |
| Forêt de Elorrio (15) ⚠️ | Elorrio | 5 |
| Bois de Izurtza (6) ⚠️ | Izurtza | 5 |
| Bois de Izurtza (8) ⚠️ | Izurtza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (493) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Bois de Iurreta (55) ⚠️ | Iurreta | 5 |
| Bois de Güeñes (33) ⚠️ | Güeñes | 5 |
| Forêt de Bermeo (62) ⚠️ | Bermeo | 5 |
| Forêt de Kortezubi (28) ⚠️ | Kortezubi | 5 |
| Forêt de Mungia (93) ⚠️ | Mungia | 5 |
| Forêt de Plentzia (8) ⚠️ | Plentzia | 5 |
| Forêt de Zeanuri (107) ⚠️ | Zeanuri | 5 |
| Forêt de Dima (81) ⚠️ | Dima | 5 |
| Forêt de Arrigorriaga (15) ⚠️ | Arrigorriaga | 5 |
| Forêt de Ubide (8) ⚠️ | Ubide | 5 |
| Forêt de Muskiz (25) ⚠️ | Muskiz | 5 |
| Forêt de Sopuerta (111) ⚠️ | Sopuerta | 5 |
| Forêt de Amorebieta-Etxano (84) ⚠️ | Amorebieta-Etxano | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (509) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (519) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Galdames (75) ⚠️ | Galdames | 5 |
| Forêt de Sopuerta (120) ⚠️ | Sopuerta | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (522) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Karrantza Harana / Valle de Carranza (524) ⚠️ | Karrantza Harana / Valle de Carranza | 5 |
| Forêt de Loiu (44) ⚠️ | Loiu | 5 |
| Iturrizar Doña Casilda parkea ⚠️ | Bilbao › Abando | 4 |
| Europa parkea ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 4 |
| Forêt de Markina-Xemein (9) ⚠️ | Markina-Xemein | 4 |
| Forêt de Bilbao (5) ⚠️ | Bilbao › Uribarri | 4 |
| Ibaieder parkea ⚠️ | Bilbao › Ibaiondo | 4 |
| Pinosolo parkea ⚠️ | Leioa | 4 |
| La Balsa parkea ⚠️ | Ortuella | 4 |
| Forêt de Ortuella (2) ⚠️ | Ortuella | 4 |
| Forêt de Zierbena (16) ⚠️ | Zierbena | 4 |
| Forêt de Ortuella (4) ⚠️ | Ortuella | 4 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (11) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 4 |
| Parque Zamalanda Parkea ⚠️ | Barakaldo | 4 |
| Forêt de Erandio ⚠️ | Erandio | 4 |
| Forêt de Bilbao (10) ⚠️ | Bilbao › Deusto | 4 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (3) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 4 |
| Bois de Muskiz (28) ⚠️ | Muskiz | 4 |
| Forêt de Barakaldo (24) ⚠️ | Barakaldo | 4 |
| Bois de Barakaldo (12) ⚠️ | Barakaldo | 4 |
| Bois de Barakaldo (28) ⚠️ | Barakaldo | 4 |
| Bois de Galdames (17) ⚠️ | Galdames | 4 |
| Bois de Güeñes (5) ⚠️ | Güeñes | 4 |
| Bois de Alonsotegi (10) ⚠️ | Alonsotegi | 4 |
| Bois de Alonsotegi (11) ⚠️ | Alonsotegi | 4 |
| Bois de Güeñes (13) ⚠️ | Güeñes | 4 |
| Ondejeda - Las Camporras parkea ⚠️ | Sestao | 4 |
| Bois de Bilbao (11) ⚠️ | Bilbao › Basurtu-Zorrotza | 4 |
| Forêt de Bilbao (22) ⚠️ | Bilbao › Basurtu-Zorrotza | 4 |
| Forêt de Amorebieta-Etxano (16) ⚠️ | Amorebieta-Etxano | 4 |
| Forêt de Bilbao (58) ⚠️ | Bilbao › Uribarri | 4 |
| Forêt de Sondika (9) ⚠️ | Sondika | 4 |
| Forêt de Erandio (25) ⚠️ | Erandio | 4 |
| Forêt de Bilbao (99) ⚠️ | Bilbao › Ibaiondo | 4 |
| Forêt de Bilbao (193) ⚠️ | Bilbao › Errekalde | 4 |
| Forêt de Bilbao (208) ⚠️ | Bilbao › Errekalde | 4 |
| Forêt de Bilbao (219) ⚠️ | Bilbao › Errekalde | 4 |
| Forêt de Barakaldo (72) ⚠️ | Barakaldo | 4 |
| Bois de Bilbao (18) ⚠️ | Bilbao › Basurtu-Zorrotza | 4 |
| Forêt de Mundaka (19) ⚠️ | Sukarrieta | 4 |
| Forêt de Busturia (13) ⚠️ | Busturia | 4 |
| Forêt de Murueta (7) ⚠️ | Murueta | 4 |
| Forêt de Muxika (6) ⚠️ | Muxika | 4 |
| Forêt de Gautegiz Arteaga (18) ⚠️ | Gautegiz Arteaga | 4 |
| Forêt de Ereño (2) ⚠️ | Ereño | 4 |
| Forêt de Kortezubi (9) ⚠️ | Kortezubi | 4 |
| Forêt de Leioa (33) ⚠️ | Leioa | 4 |
| Bois de Leioa (23) ⚠️ | Leioa | 4 |
| Forêt de Muxika (23) ⚠️ | Muxika | 4 |
| Forêt de Mungia (9) ⚠️ | Mungia | 4 |
| Forêt de Dima (17) ⚠️ | Dima | 4 |
| Forêt de Mungia (19) ⚠️ | Mungia | 4 |
| Forêt de Mungia (37) ⚠️ | Mungia | 4 |
| Forêt de Mungia (42) ⚠️ | Mungia | 4 |
| Forêt de Maruri-Jatabe (9) ⚠️ | Maruri-Jatabe | 4 |
| Forêt de Urduliz (12) ⚠️ | Urduliz | 4 |
| Forêt de Plentzia (4) ⚠️ | Plentzia | 4 |
| Forêt de Barrika (6) ⚠️ | Barrika | 4 |
| Forêt de Plentzia (7) ⚠️ | Plentzia | 4 |
| Forêt de Berango (12) ⚠️ | Berango | 4 |
| Forêt de Loiu (15) ⚠️ | Loiu | 4 |
| Forêt de Artea (8) ⚠️ | Artea | 4 |
| Forêt de Dima (39) ⚠️ | Dima | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (49) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (96) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (134) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (140) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (162) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (189) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (247) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (259) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (261) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (289) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (292) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (326) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (338) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (345) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (355) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (359) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (360) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Trucios-Turtzioz (6) ⚠️ | Trucios-Turtzioz | 4 |
| Forêt de Artzentales (52) ⚠️ | Artzentales | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (396) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (399) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Artzentales (58) ⚠️ | Artzentales | 4 |
| Forêt de Artzentales (60) ⚠️ | Artzentales | 4 |
| Forêt de Sopuerta (21) ⚠️ | Artzentales | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (450) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Zalla (32) ⚠️ | Zalla | 4 |
| Forêt de Sopuerta (47) ⚠️ | Sopuerta | 4 |
| Forêt de Gordexola (91) ⚠️ | Gordexola | 4 |
| Forêt de Amorebieta-Etxano (38) ⚠️ | Amorebieta-Etxano | 4 |
| Forêt de Amorebieta-Etxano (53) ⚠️ | Amorebieta-Etxano | 4 |
| Forêt de Etxebarri (4) ⚠️ | Etxebarri | 4 |
| Forêt de Sopuerta (89) ⚠️ | Sopuerta | 4 |
| Forêt de Galdames (61) ⚠️ | Galdames | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (457) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (458) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (461) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (464) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (485) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Trucios-Turtzioz (63) ⚠️ | Trucios-Turtzioz | 4 |
| Forêt de Trucios-Turtzioz (65) ⚠️ | Trucios-Turtzioz | 4 |
| Bois de Amorebieta-Etxano (314) ⚠️ | Amorebieta-Etxano | 4 |
| Bois de Amorebieta-Etxano (328) ⚠️ | Amorebieta-Etxano | 4 |
| Bois de Amorebieta-Etxano (372) ⚠️ | Iurreta | 4 |
| Bois de Iurreta (3) ⚠️ | Iurreta | 4 |
| Forêt de Gatika (69) ⚠️ | Gatika | 4 |
| Arangoiti parkea ⚠️ | Bilbao › Deusto | 4 |
| Bois de Izurtza (17) ⚠️ | Izurtza | 4 |
| Bois de Izurtza (28) ⚠️ | Izurtza | 4 |
| Bois de Durango (12) ⚠️ | Durango | 4 |
| Bois de Iurreta (48) ⚠️ | Durango | 4 |
| Forêt de Mañaria (9) ⚠️ | Mañaria | 4 |
| Forêt de Morga (21) ⚠️ | Morga | 4 |
| Forêt de Ziortza-Bolibar (25) ⚠️ | Ziortza-Bolibar | 4 |
| Forêt de Berriatua (17) ⚠️ | Berriatua | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (500) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (505) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Gordexola (156) ⚠️ | Gordexola | 4 |
| Forêt de Galdames (73) ⚠️ | Galdames | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (523) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Karrantza Harana / Valle de Carranza (525) ⚠️ | Karrantza Harana / Valle de Carranza | 4 |
| Forêt de Sopuerta (123) ⚠️ | Sopuerta | 4 |
| Forêt de Loiu (43) ⚠️ | Loiu | 4 |
| Bolueko Hezegunea ⚠️ | Berango | 3 |
| Jauregibarria parkea ⚠️ | Amorebieta-Etxano | 3 |
| Parque Ruperto Medina ⚠️ | Portugalete | 3 |
| Forêt de Amorebieta-Etxano (7) ⚠️ | Amorebieta-Etxano | 3 |
| Forêt de Urduña / Orduña (15) ⚠️ | Urduña / Orduña | 3 |
| Forêt de Urduña / Orduña (22) ⚠️ | Urduña / Orduña | 3 |
| Parque Ibarreta ⚠️ | Barakaldo | 3 |
| Parc de Valle de Trápaga-Trapagaran (3) ⚠️ | Valle de Trápaga-Trapagaran | 3 |
| Parque Luis Urkullu - El Fuerte ⚠️ | Barakaldo | 3 |
| Parque Orconera ⚠️ | Barakaldo | 3 |
| Europako Herrien parkea ⚠️ | Gernika-Lumo | 3 |
| Forêt de Zierbena (15) ⚠️ | Zierbena | 3 |
| Forêt de Zierbena (22) ⚠️ | Santurtzi | 3 |
| Bois de Zierbena (2) ⚠️ | Zierbena | 3 |
| Bois de Barakaldo ⚠️ | Barakaldo | 3 |
| Bois de Ortuella ⚠️ | Ortuella | 3 |
| La Floridako parkea ⚠️ | Portugalete | 3 |
| Parc de Basauri (5) ⚠️ | Basauri | 3 |
| Forêt de Erandio (3) ⚠️ | Erandio | 3 |
| Forêt de Barakaldo (5) ⚠️ | Barakaldo | 3 |
| Forêt de Bilbao (13) ⚠️ | Bilbao › Deusto | 3 |
| Azoka plaza ⚠️ | Bilbao › Basurtu-Zorrotza | 3 |
| Forêt de Bilbao (14) ⚠️ | Bilbao › Begoña | 3 |
| Parque San Antonio de Iturrigorri ⚠️ | Bilbao › Errekalde | 3 |
| Forêt de Orozko (3) ⚠️ | Orozko | 3 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (9) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 3 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (12) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 3 |
| Bois de Valle de Trápaga-Trapagaran (5) ⚠️ | Valle de Trápaga-Trapagaran | 3 |
| Bois de Valle de Trápaga-Trapagaran (6) ⚠️ | Valle de Trápaga-Trapagaran | 3 |
| Forêt de Valle de Trápaga-Trapagaran (25) ⚠️ | Valle de Trápaga-Trapagaran | 3 |
| Bois de Valle de Trápaga-Trapagaran (18) ⚠️ | Valle de Trápaga-Trapagaran | 3 |
| Bois de Muskiz (6) ⚠️ | Muskiz | 3 |
| Bois de Galdames (6) ⚠️ | Galdames | 3 |
| Bois de Muskiz (26) ⚠️ | Muskiz | 3 |
| Bois de Muskiz (27) ⚠️ | Muskiz | 3 |
| Bois de Muskiz (29) ⚠️ | Muskiz | 3 |
| Bois de Muskiz (31) ⚠️ | Muskiz | 3 |
| Bois de Galdames (8) ⚠️ | Galdames | 3 |
| Bois de Barakaldo (22) ⚠️ | Barakaldo | 3 |
| Atxuriaga parkea ⚠️ | Galdames | 3 |
| Bois de Galdames (14) ⚠️ | Galdames | 3 |
| Bois de Galdames (22) ⚠️ | Galdames | 3 |
| Bois de Galdames (29) ⚠️ | Galdames | 3 |
| Bois de Güeñes (2) ⚠️ | Güeñes | 3 |
| Bois de Güeñes (3) ⚠️ | Güeñes | 3 |
| Bois de Güeñes (24) ⚠️ | Güeñes | 3 |
| Forêt de Galdames (28) ⚠️ | Galdames | 3 |
| Forêt de Bedia (2) ⚠️ | Bedia | 3 |
| Forêt de Erandio (16) ⚠️ | Erandio | 3 |
| Forêt de Bilbao (89) ⚠️ | Bilbao › Uribarri | 3 |
| Forêt de Bilbao (242) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 3 |
| Forêt de Bilbao (244) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 3 |
| Bois de Erandio (6) ⚠️ | Erandio | 3 |
| Forêt de Bermeo (23) ⚠️ | Bermeo | 3 |
| Forêt de Bermeo (40) ⚠️ | Bermeo | 3 |
| Forêt de Bermeo (41) ⚠️ | Bermeo | 3 |
| Forêt de Bermeo (42) ⚠️ | Bermeo | 3 |
| Forêt de Mundaka (17) ⚠️ | Mundaka | 3 |
| Forêt de Busturia (8) ⚠️ | Busturia | 3 |
| Forêt de Forua (4) ⚠️ | Forua | 3 |
| Forêt de Elantxobe (6) ⚠️ | Elantxobe | 3 |
| Forêt de Ibarrangelu (25) ⚠️ | Ibarrangelu | 3 |
| Forêt de Kortezubi (4) ⚠️ | Kortezubi | 3 |
| Forêt de Kortezubi (13) ⚠️ | Kortezubi | 3 |
| Bois de Loiu (13) ⚠️ | Loiu | 3 |
| Forêt de Errigoiti (14) ⚠️ | Errigoiti | 3 |
| Forêt de Errigoiti (16) ⚠️ | Errigoiti | 3 |
| Forêt de Forua (23) ⚠️ | Forua | 3 |
| Forêt de Forua (25) ⚠️ | Forua | 3 |
| Forêt de Orozko (10) ⚠️ | Orozko | 3 |
| Forêt de Zeanuri (17) ⚠️ | Zeanuri | 3 |
| Forêt de Fruiz (17) ⚠️ | Gamiz-Fika | 3 |
| Forêt de Gatika (54) ⚠️ | Gatika | 3 |
| Forêt de Gatika (59) ⚠️ | Gatika | 3 |
| Forêt de Urduliz (5) ⚠️ | Urduliz | 3 |
| Forêt de Gorliz (6) ⚠️ | Gorliz | 3 |
| Forêt de Lemoiz (18) ⚠️ | Lemoiz | 3 |
| Forêt de Gorliz (34) ⚠️ | Gorliz | 3 |
| Forêt de Barrika (8) ⚠️ | Barrika | 3 |
| Forêt de Sopela (3) ⚠️ | Sopela | 3 |
| Forêt de Berango (9) ⚠️ | Berango | 3 |
| Forêt de Mungia (83) ⚠️ | Mungia | 3 |
| Forêt de Loiu (9) ⚠️ | Loiu | 3 |
| Forêt de Zeanuri (37) ⚠️ | Zeanuri | 3 |
| Forêt de Arantzazu ⚠️ | Arantzazu | 3 |
| Forêt de Areatza (3) ⚠️ | Areatza | 3 |
| Forêt de Igorre (4) ⚠️ | Igorre | 3 |
| Forêt de Igorre (7) ⚠️ | Igorre | 3 |
| Forêt de Ugao-Miraballes (2) ⚠️ | Ugao-Miraballes | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (3) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (27) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (34) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (54) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (113) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (116) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (165) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (188) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (219) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (233) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (255) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (256) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (288) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (342) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (343) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (357) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (358) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Trucios-Turtzioz (9) ⚠️ | Trucios-Turtzioz | 3 |
| Forêt de Artzentales (14) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (39) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (49) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (56) ⚠️ | Artzentales | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (380) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (386) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (401) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (427) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (437) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Artzentales (64) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (65) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (72) ⚠️ | Artzentales | 3 |
| Forêt de Sopuerta (8) ⚠️ | Sopuerta | 3 |
| Forêt de Balmaseda (6) ⚠️ | Balmaseda | 3 |
| Forêt de Balmaseda (17) ⚠️ | Balmaseda | 3 |
| Forêt de Artzentales (100) ⚠️ | Artzentales | 3 |
| Forêt de Zalla (3) ⚠️ | Zalla | 3 |
| Forêt de Sopuerta (27) ⚠️ | Sopuerta | 3 |
| Forêt de Zalla (4) ⚠️ | Zalla | 3 |
| Forêt de Artzentales (107) ⚠️ | Artzentales | 3 |
| Forêt de Sopuerta (42) ⚠️ | Sopuerta | 3 |
| Forêt de Balmaseda (30) ⚠️ | Balmaseda | 3 |
| Forêt de Balmaseda (39) ⚠️ | Balmaseda | 3 |
| Forêt de Zalla (57) ⚠️ | Zalla | 3 |
| Forêt de Zalla (60) ⚠️ | Güeñes | 3 |
| Forêt de Zalla (78) ⚠️ | Zalla | 3 |
| Forêt de Galdames (40) ⚠️ | Galdames | 3 |
| Forêt de Sopuerta (55) ⚠️ | Sopuerta | 3 |
| Forêt de Sopuerta (56) ⚠️ | Sopuerta | 3 |
| Forêt de Muskiz (20) ⚠️ | Muskiz | 3 |
| Forêt de Gordexola (33) ⚠️ | Gordexola | 3 |
| Forêt de Gordexola (54) ⚠️ | Gordexola | 3 |
| Forêt de Gordexola (60) ⚠️ | Gordexola | 3 |
| Forêt de Gordexola (103) ⚠️ | Gordexola | 3 |
| Forêt de Lezama (43) ⚠️ | Lezama | 3 |
| Forêt de Artzentales (119) ⚠️ | Artzentales | 3 |
| Forêt de Galdames (51) ⚠️ | Galdames | 3 |
| Forêt de Galdames (53) ⚠️ | Galdames | 3 |
| Forêt de Galdames (54) ⚠️ | Galdames | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (463) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Artzentales (120) ⚠️ | Artzentales | 3 |
| Forêt de Artzentales (121) ⚠️ | Artzentales | 3 |
| Forêt de Sopuerta (105) ⚠️ | Sopuerta | 3 |
| Bois de Amorebieta-Etxano (148) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Amorebieta-Etxano (211) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Amorebieta-Etxano (215) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Amorebieta-Etxano (316) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Amorebieta-Etxano (339) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Amorebieta-Etxano (361) ⚠️ | Amorebieta-Etxano | 3 |
| Bois de Iurreta (17) ⚠️ | Iurreta | 3 |
| Forêt de Galdakao (9) ⚠️ | Galdakao | 3 |
| Forêt de Bilbao (308) ⚠️ | Bilbao › Uribarri | 3 |
| Forêt de Gordexola (149) ⚠️ | Gordexola | 3 |
| Bois de Galdakao (8) ⚠️ | Galdakao | 3 |
| Bois de Galdakao (11) ⚠️ | Galdakao | 3 |
| Forêt de Elorrio (8) ⚠️ | Elorrio | 3 |
| Forêt de Elorrio (9) ⚠️ | Elorrio | 3 |
| Forêt de Elorrio (11) ⚠️ | Elorrio | 3 |
| Forêt de Sopela (16) ⚠️ | Sopela | 3 |
| Bois de Izurtza (30) ⚠️ | Izurtza | 3 |
| Bois de Izurtza (34) ⚠️ | Izurtza | 3 |
| Bois de Durango (6) ⚠️ | Durango | 3 |
| Bois de Karrantza Harana / Valle de Carranza (6) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Bois de Izurtza (62) ⚠️ | Izurtza | 3 |
| Bois de Izurtza (63) ⚠️ | Izurtza | 3 |
| Bois de Durango (18) ⚠️ | Durango | 3 |
| Bois de Durango (20) ⚠️ | Izurtza | 3 |
| Bois de Iurreta (58) ⚠️ | Iurreta | 3 |
| Forêt de Otxandio (25) ⚠️ | Otxandio | 3 |
| Forêt de Dima (52) ⚠️ | Dima | 3 |
| Forêt de Zeanuri (87) ⚠️ | Zeanuri | 3 |
| Forêt de Gatika (75) ⚠️ | Gatika | 3 |
| Forêt de Urduliz (26) ⚠️ | Urduliz | 3 |
| Bois de Loiu (37) ⚠️ | Loiu | 3 |
| Forêt de Karrantza Harana / Valle de Carranza (518) ⚠️ | Karrantza Harana / Valle de Carranza | 3 |
| Forêt de Galdames (72) ⚠️ | Galdames | 3 |
| Forêt de Galdames (76) ⚠️ | Galdames | 3 |
| Forêt de Lanestosa (14) ⚠️ | Lanestosa | 3 |
| Forêt de Lanestosa (18) ⚠️ | Lanestosa | 3 |
| Eskurtze parkea ⚠️ | Bilbao › Errekalde | 3 |
| Las Canteras ⚠️ | Sestao | 2 |
| Forêt de Markina-Xemein ⚠️ | Markina-Xemein | 2 |
| Gernika Parkea ⚠️ | Getxo | 2 |
| Miribilla parkea ⚠️ | Bilbao › Ibaiondo | 2 |
| Forêt de Amorebieta-Etxano ⚠️ | Amorebieta-Etxano | 2 |
| Sarrikoko parkea ⚠️ | Bilbao › Deusto | 2 |
| Parque Megapark ⚠️ | Barakaldo | 2 |
| Forêt de Markina-Xemein (3) ⚠️ | Markina-Xemein | 2 |
| Forêt de Arrankudiaga-Zollo ⚠️ | Arrankudiaga-Zollo | 2 |
| Forêt de Urduña / Orduña (4) ⚠️ | Urduña / Orduña | 2 |
| Forêt de Zamudio (5) ⚠️ | Sondika | 2 |
| Forêt de Berriz (2) ⚠️ | Berriz | 2 |
| Forêt de Gordexola (8) ⚠️ | Gordexola | 2 |
| Areilza doktorearen parkea ⚠️ | Portugalete | 2 |
| Parque Uribe ⚠️ | Derio | 2 |
| Parque de Eguskiagirre ⚠️ | Barakaldo | 2 |
| Bekosolo parkea ⚠️ | Etxebarri | 2 |
| Parque Alberto Ezkurdia Goienetxe parkea ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Kukullaga parkea ⚠️ | Etxebarri | 2 |
| Elorritxueta/El Vivero ⚠️ | Lezama | 2 |
| Parque San Juan ⚠️ | Muskiz | 2 |
| Parc de Durango (3) ⚠️ | Durango | 2 |
| Forêt de Ortuella ⚠️ | Ortuella | 2 |
| Forêt de Ortuella (3) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (5) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Forêt de Zierbena (21) ⚠️ | Zierbena | 2 |
| Galdames Parkea ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (10) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (12) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Forêt de Galdames (9) ⚠️ | Galdames | 2 |
| Forêt de Galdames (11) ⚠️ | Galdames | 2 |
| Forêt de Galdames (12) ⚠️ | Galdames | 2 |
| Forêt de Galdames (21) ⚠️ | Galdames | 2 |
| Forêt de Galdames (22) ⚠️ | Galdames | 2 |
| Forêt de Valle de Trápaga-Trapagaran (6) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Parque Munoa ⚠️ | Barakaldo | 2 |
| Forêt de Etxebarri ⚠️ | Etxebarri | 2 |
| Parc de Basauri (4) ⚠️ | Basauri | 2 |
| Parc de Zamudio ⚠️ | Zamudio | 2 |
| Presazelai ⚠️ | Otxandio | 2 |
| Reforestación de los terrenos del vertedero ⚠️ | Ortuella | 2 |
| Forêt de Bilbao (9) ⚠️ | Bilbao › Ibaiondo | 2 |
| Forêt de Erandio (4) ⚠️ | Erandio | 2 |
| Forêt de Barakaldo (4) ⚠️ | Barakaldo | 2 |
| Bois de Valle de Trápaga-Trapagaran (2) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Forêt de Valle de Trápaga-Trapagaran (9) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Forêt de Muskiz (5) ⚠️ | Muskiz | 2 |
| Forêt de Muskiz (6) ⚠️ | Muskiz | 2 |
| Parque Goskoetxe ⚠️ | Erandio | 2 |
| Ribera de Bolueta parkea ⚠️ | Bilbao › Begoña | 2 |
| Bois de Basauri (2) ⚠️ | Basauri | 2 |
| Aretxabaleta parkea ⚠️ | Sondika | 2 |
| Forêt de Arrigorriaga (3) ⚠️ | Arrigorriaga | 2 |
| Aiboa parkea ⚠️ | Getxo | 2 |
| Bois de Etxebarri (3) ⚠️ | Etxebarri | 2 |
| Forêt de Alonsotegi (4) ⚠️ | Alonsotegi | 2 |
| Bois de Ortuella (5) ⚠️ | Ortuella | 2 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (10) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 2 |
| Bois de Valle de Trápaga-Trapagaran (3) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Bois de Valle de Trápaga-Trapagaran (7) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Argalario ⚠️ | Barakaldo | 2 |
| Bois de Valle de Trápaga-Trapagaran (17) ⚠️ | Valle de Trápaga-Trapagaran | 2 |
| Bois de Barakaldo (6) ⚠️ | Barakaldo | 2 |
| Bois de Barakaldo (8) ⚠️ | Barakaldo | 2 |
| Bois de Muskiz (21) ⚠️ | Muskiz | 2 |
| Bois de Valle de Trápaga-Trapagaran (22) ⚠️ | Barakaldo | 2 |
| Bois de Barakaldo (23) ⚠️ | Barakaldo | 2 |
| Bois de Güeñes ⚠️ | Güeñes | 2 |
| Bois de Galdames (11) ⚠️ | Galdames | 2 |
| Bois de Galdames (15) ⚠️ | Galdames | 2 |
| Bois de Galdames (27) ⚠️ | Galdames | 2 |
| Bois de Galdames (34) ⚠️ | Galdames | 2 |
| Bois de Alonsotegi (12) ⚠️ | Alonsotegi | 2 |
| Bois de Alonsotegi (14) ⚠️ | Alonsotegi | 2 |
| Bois de Alonsotegi (24) ⚠️ | Alonsotegi | 2 |
| Bois de Barakaldo (35) ⚠️ | Barakaldo | 2 |
| Basozelai parkea ⚠️ | Basauri | 2 |
| Soloarte parkea ⚠️ | Basauri | 2 |
| Mirabueno parkea ⚠️ | Santurtzi | 2 |
| Regales parkea ⚠️ | Santurtzi | 2 |
| Bois de Bilbao (7) ⚠️ | Bilbao › Basurtu-Zorrotza | 2 |
| Parque Bakea ⚠️ | Bakio | 2 |
| Auntzetxeta Parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 2 |
| Bois de Arrigorriaga ⚠️ | Arrigorriaga | 2 |
| Forêt de Bedia ⚠️ | Bedia | 2 |
| Forêt de Amorebieta-Etxano (14) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Amorebieta-Etxano (19) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Erandio (18) ⚠️ | Erandio | 2 |
| Forêt de Erandio (19) ⚠️ | Erandio | 2 |
| Forêt de Erandio (20) ⚠️ | Sondika | 2 |
| Forêt de Bilbao (29) ⚠️ | Bilbao › Deusto | 2 |
| Forêt de Bilbao (93) ⚠️ | Bilbao › Uribarri | 2 |
| Forêt de Zamudio (13) ⚠️ | Zamudio | 2 |
| Forêt de Derio ⚠️ | Derio | 2 |
| Forêt de Sondika (25) ⚠️ | Sondika | 2 |
| Forêt de Bilbao (154) ⚠️ | Bilbao › Basurtu-Zorrotza | 2 |
| Forêt de Bilbao (160) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (184) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (196) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (216) ⚠️ | Bilbao › Basurtu-Zorrotza | 2 |
| Forêt de Bilbao (221) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (222) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (224) ⚠️ | Bilbao › Errekalde | 2 |
| Forêt de Bilbao (226) ⚠️ | Bilbao › Ibaiondo | 2 |
| Forêt de Bilbao (233) ⚠️ | Bilbao › Ibaiondo | 2 |
| Forêt de Alonsotegi (9) ⚠️ | Alonsotegi | 2 |
| Forêt de Bilbao (255) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Forêt de Bilbao (257) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Forêt de Bilbao (259) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Forêt de Bilbao (266) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Forêt de Bilbao (270) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Forêt de Bilbao (277) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 2 |
| Bois de Bilbao (13) ⚠️ | Bilbao › Basurtu-Zorrotza | 2 |
| Forêt de Bermeo (17) ⚠️ | Bermeo | 2 |
| Forêt de Bermeo (37) ⚠️ | Bermeo | 2 |
| Forêt de Bermeo (39) ⚠️ | Bermeo | 2 |
| Forêt de Mundaka (8) ⚠️ | Mundaka | 2 |
| Forêt de Mundaka (9) ⚠️ | Mundaka | 2 |
| Forêt de Bermeo (54) ⚠️ | Bermeo | 2 |
| Forêt de Mundaka (10) ⚠️ | Mundaka | 2 |
| Forêt de Mundaka (12) ⚠️ | Mundaka | 2 |
| Forêt de Mundaka (14) ⚠️ | Mundaka | 2 |
| Santxosolo parkea ⚠️ | Güeñes | 2 |
| Forêt de Murueta (5) ⚠️ | Murueta | 2 |
| Forêt de Murueta (6) ⚠️ | Murueta | 2 |
| Forêt de Forua ⚠️ | Forua | 2 |
| Forêt de Forua (8) ⚠️ | Forua | 2 |
| Forêt de Murueta (9) ⚠️ | Murueta | 2 |
| Forêt de Murueta (10) ⚠️ | Murueta | 2 |
| Forêt de Errigoiti (3) ⚠️ | Errigoiti | 2 |
| Forêt de Errigoiti (8) ⚠️ | Errigoiti | 2 |
| Forêt de Arrieta (2) ⚠️ | Arrieta | 2 |
| Forêt de Errigoiti (9) ⚠️ | Errigoiti | 2 |
| Bois de Leioa (13) ⚠️ | Leioa | 2 |
| Forêt de Gautegiz Arteaga (3) ⚠️ | Gautegiz Arteaga | 2 |
| Forêt de Gautegiz Arteaga (4) ⚠️ | Gautegiz Arteaga | 2 |
| Forêt de Elantxobe (4) ⚠️ | Elantxobe | 2 |
| Forêt de Gautegiz Arteaga (7) ⚠️ | Gautegiz Arteaga | 2 |
| Forêt de Elantxobe (7) ⚠️ | Elantxobe | 2 |
| Forêt de Gautegiz Arteaga (13) ⚠️ | Gautegiz Arteaga | 2 |
| Forêt de Gautegiz Arteaga (14) ⚠️ | Gautegiz Arteaga | 2 |
| Bois de Leioa (25) ⚠️ | Leioa | 2 |
| Forêt de Erandio (38) ⚠️ | Erandio | 2 |
| Forêt de Muxika (21) ⚠️ | Muxika | 2 |
| Bois de Erandio (87) ⚠️ | Erandio | 2 |
| Bois de Loiu (15) ⚠️ | Loiu | 2 |
| Forêt de Muxika (22) ⚠️ | Muxika | 2 |
| Bois de Erandio (104) ⚠️ | Erandio | 2 |
| Forêt de Gernika-Lumo (3) ⚠️ | Gernika-Lumo | 2 |
| Forêt de Errigoiti (15) ⚠️ | Errigoiti | 2 |
| Forêt de Errigoiti (17) ⚠️ | Errigoiti | 2 |
| Forêt de Meñaka (3) ⚠️ | Meñaka | 2 |
| Forêt de Bakio (19) ⚠️ | Bakio | 2 |
| Forêt de Mungia (10) ⚠️ | Mungia | 2 |
| Forêt de Meñaka (12) ⚠️ | Meñaka | 2 |
| Forêt de Ziortza-Bolibar (3) ⚠️ | Ziortza-Bolibar | 2 |
| Forêt de Atxondo (12) ⚠️ | Atxondo | 2 |
| Forêt de Zeanuri ⚠️ | Zeanuri | 2 |
| Forêt de Zeanuri (20) ⚠️ | Zeanuri | 2 |
| Forêt de Larrabetzu ⚠️ | Larrabetzu | 2 |
| Forêt de Morga (9) ⚠️ | Morga | 2 |
| Forêt de Morga (11) ⚠️ | Morga | 2 |
| Forêt de Arrieta (13) ⚠️ | Arrieta | 2 |
| Forêt de Arrieta (18) ⚠️ | Arrieta | 2 |
| Forêt de Fruiz (13) ⚠️ | Fruiz | 2 |
| Forêt de Mungia (18) ⚠️ | Mungia | 2 |
| Forêt de Mungia (23) ⚠️ | Mungia | 2 |
| Forêt de Mungia (31) ⚠️ | Mungia | 2 |
| Forêt de Mungia (60) ⚠️ | Mungia | 2 |
| Forêt de Mungia (63) ⚠️ | Mungia | 2 |
| Forêt de Mungia (67) ⚠️ | Mungia | 2 |
| Forêt de Gamiz-Fika (27) ⚠️ | Gamiz-Fika | 2 |
| Forêt de Gamiz-Fika (36) ⚠️ | Gamiz-Fika | 2 |
| Forêt de Gamiz-Fika (40) ⚠️ | Gamiz-Fika | 2 |
| Forêt de Gatika (9) ⚠️ | Gatika | 2 |
| Forêt de Gatika (29) ⚠️ | Gatika | 2 |
| Forêt de Mungia (76) ⚠️ | Mungia | 2 |
| Forêt de Laukiz (6) ⚠️ | Laukiz | 2 |
| Forêt de Urduliz (13) ⚠️ | Urduliz | 2 |
| Forêt de Lemoiz (12) ⚠️ | Lemoiz | 2 |
| Forêt de Gorliz (4) ⚠️ | Gorliz | 2 |
| Forêt de Lemoiz (21) ⚠️ | Lemoiz | 2 |
| Forêt de Gorliz (14) ⚠️ | Gorliz | 2 |
| Forêt de Gorliz (29) ⚠️ | Gorliz | 2 |
| Forêt de Barrika (9) ⚠️ | Barrika | 2 |
| Forêt de Urduliz (17) ⚠️ | Urduliz | 2 |
| Forêt de Urduliz (18) ⚠️ | Urduliz | 2 |
| Forêt de Barrika (10) ⚠️ | Barrika | 2 |
| Forêt de Berango (14) ⚠️ | Berango | 2 |
| Forêt de Amorebieta-Etxano (31) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Gamiz-Fika (41) ⚠️ | Gamiz-Fika | 2 |
| Forêt de Mungia (81) ⚠️ | Mungia | 2 |
| Forêt de Loiu (8) ⚠️ | Loiu | 2 |
| Forêt de Mungia (85) ⚠️ | Mungia | 2 |
| Forêt de Lezama (6) ⚠️ | Lezama | 2 |
| Forêt de Lezama (9) ⚠️ | Lezama | 2 |
| Forêt de Leioa (66) ⚠️ | Leioa | 2 |
| Forêt de Zamudio (21) ⚠️ | Zamudio | 2 |
| Forêt de Lemoa (2) ⚠️ | Lemoa | 2 |
| Forêt de Alonsotegi (21) ⚠️ | Alonsotegi | 2 |
| Forêt de Lekeitio (7) ⚠️ | Lekeitio | 2 |
| Forêt de Mendexa (2) ⚠️ | Mendexa | 2 |
| Forêt de Lezama (11) ⚠️ | Lezama | 2 |
| Forêt de Aulesti (12) ⚠️ | Aulesti | 2 |
| Forêt de Muxika (29) ⚠️ | Muxika | 2 |
| Forêt de Igorre (14) ⚠️ | Igorre | 2 |
| Forêt de Igorre (15) ⚠️ | Igorre | 2 |
| Forêt de Dima (48) ⚠️ | Dima | 2 |
| Forêt de Igorre (17) ⚠️ | Igorre | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (15) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Lanestosa (4) ⚠️ | Lanestosa | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (18) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (58) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (75) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (109) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (158) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (175) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (196) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (209) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (214) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (227) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (244) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (246) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (249) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (251) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (254) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (258) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (272) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (284) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (300) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (307) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (310) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (334) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (346) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (356) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (364) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (367) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (369) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Trucios-Turtzioz (10) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Trucios-Turtzioz (15) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Trucios-Turtzioz (22) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Trucios-Turtzioz (33) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Artzentales (6) ⚠️ | Artzentales | 2 |
| Forêt de Trucios-Turtzioz (43) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Trucios-Turtzioz (44) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Trucios-Turtzioz (48) ⚠️ | Trucios-Turtzioz | 2 |
| Forêt de Artzentales (31) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (35) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (43) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (44) ⚠️ | Artzentales | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (407) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (416) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (429) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Artzentales (68) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (70) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (95) ⚠️ | Artzentales | 2 |
| Forêt de Sopuerta (18) ⚠️ | Sopuerta | 2 |
| Forêt de Artzentales (97) ⚠️ | Artzentales | 2 |
| Forêt de Artzentales (105) ⚠️ | Artzentales | 2 |
| Forêt de Sopuerta (33) ⚠️ | Sopuerta | 2 |
| Forêt de Sopuerta (37) ⚠️ | Sopuerta | 2 |
| Forêt de Sopuerta (41) ⚠️ | Sopuerta | 2 |
| Forêt de Balmaseda (38) ⚠️ | Balmaseda | 2 |
| Forêt de Balmaseda (43) ⚠️ | Balmaseda | 2 |
| Forêt de Zalla (14) ⚠️ | Zalla | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (452) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Zalla (34) ⚠️ | Zalla | 2 |
| Forêt de Zalla (55) ⚠️ | Zalla | 2 |
| Forêt de Zalla (63) ⚠️ | Zalla | 2 |
| Forêt de Zalla (86) ⚠️ | Zalla | 2 |
| Forêt de Güeñes (26) ⚠️ | Güeñes | 2 |
| Forêt de Zalla (88) ⚠️ | Zalla | 2 |
| Forêt de Zalla (93) ⚠️ | Zalla | 2 |
| Forêt de Zalla (94) ⚠️ | Zalla | 2 |
| Forêt de Zalla (95) ⚠️ | Zalla | 2 |
| Forêt de Sopuerta (48) ⚠️ | Sopuerta | 2 |
| Forêt de Sopuerta (49) ⚠️ | Sopuerta | 2 |
| Forêt de Muskiz (17) ⚠️ | Muskiz | 2 |
| Forêt de Galdames (48) ⚠️ | Galdames | 2 |
| Forêt de Muskiz (21) ⚠️ | Muskiz | 2 |
| Forêt de Gordexola (20) ⚠️ | Gordexola | 2 |
| Forêt de Gordexola (28) ⚠️ | Gordexola | 2 |
| Forêt de Gordexola (35) ⚠️ | Gordexola | 2 |
| Forêt de Gordexola (50) ⚠️ | Gordexola | 2 |
| Forêt de Gordexola (68) ⚠️ | Gordexola | 2 |
| Forêt de Güeñes (30) ⚠️ | Güeñes | 2 |
| Forêt de Güeñes (33) ⚠️ | Güeñes | 2 |
| Forêt de Güeñes (38) ⚠️ | Güeñes | 2 |
| Forêt de Gordexola (131) ⚠️ | Gordexola | 2 |
| Forêt de Güeñes (43) ⚠️ | Güeñes | 2 |
| Forêt de Gordexola (143) ⚠️ | Gordexola | 2 |
| Forêt de Amorebieta-Etxano (59) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Amorebieta-Etxano (63) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Amorebieta-Etxano (66) ⚠️ | Amorebieta-Etxano | 2 |
| Forêt de Lezama (13) ⚠️ | Lezama | 2 |
| Forêt de Lezama (25) ⚠️ | Lezama | 2 |
| Forêt de Lezama (30) ⚠️ | Lezama | 2 |
| Forêt de Zamudio (30) ⚠️ | Zamudio | 2 |
| Forêt de Lezama (40) ⚠️ | Lezama | 2 |
| Forêt de Lezama (41) ⚠️ | Lezama | 2 |
| Forêt de Sopuerta (72) ⚠️ | Sopuerta | 2 |
| Forêt de Sopuerta (90) ⚠️ | Sopuerta | 2 |
| Forêt de Sopuerta (92) ⚠️ | Sopuerta | 2 |
| Forêt de Galdames (55) ⚠️ | Sopuerta | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (456) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (470) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Galdames (68) ⚠️ | Galdames | 2 |
| Forêt de Artzentales (128) ⚠️ | Artzentales | 2 |
| Forêt de Gordexola (147) ⚠️ | Gordexola | 2 |
| Forêt de Artzentales (129) ⚠️ | Artzentales | 2 |
| Bois de Amorebieta-Etxano (23) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (69) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (182) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (185) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (204) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (228) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (232) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (246) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Amorebieta-Etxano (258) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Iurreta ⚠️ | Iurreta | 2 |
| Bois de Iurreta (16) ⚠️ | Amorebieta-Etxano | 2 |
| Bois de Muxika ⚠️ | Iurreta | 2 |
| Bois de Amorebieta-Etxano (389) ⚠️ | Amorebieta-Etxano | 2 |
| Arenatzarte ⚠️ | Güeñes | 2 |
| Forêt de Muxika (30) ⚠️ | Muxika | 2 |
| Leioagoitia Parkea ⚠️ | Leioa | 2 |
| Forêt de Larrabetzu (20) ⚠️ | Larrabetzu | 2 |
| Pinar de Aixerrota ⚠️ | Getxo | 2 |
| Forêt de Güeñes (49) ⚠️ | Güeñes | 2 |
| Parque Serralta ⚠️ | Barakaldo | 2 |
| Bois de Mañaria (12) ⚠️ | Mañaria | 2 |
| Campas de Muskiz ⚠️ | Muskiz | 2 |
| Forêt de Elorrio (6) ⚠️ | Elorrio | 2 |
| Bois de Galdakao (14) ⚠️ | Galdakao | 2 |
| Forêt de Elorrio (13) ⚠️ | Elorrio | 2 |
| Forêt de Sopela (23) ⚠️ | Sopela | 2 |
| Bois de Mañaria (41) ⚠️ | Mañaria | 2 |
| Forêt de Galdakao (10) ⚠️ | Galdakao | 2 |
| Bois de Galdakao (22) ⚠️ | Galdakao | 2 |
| Bois de Izurtza (29) ⚠️ | Izurtza | 2 |
| Bois de Izurtza (32) ⚠️ | Izurtza | 2 |
| Bois de Izurtza (33) ⚠️ | Izurtza | 2 |
| Bois de Izurtza (50) ⚠️ | Izurtza | 2 |
| Bois de Durango (21) ⚠️ | Durango | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (492) ⚠️ | Lanestosa | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (496) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Bois de Karrantza Harana / Valle de Carranza (21) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Bois de Iurreta (75) ⚠️ | Iurreta | 2 |
| Bois de Iurreta (76) ⚠️ | Iurreta | 2 |
| Bois de Iurreta (78) ⚠️ | Iurreta | 2 |
| Bois de Iurreta (81) ⚠️ | Iurreta | 2 |
| Forêt de Mañaria (8) ⚠️ | Mañaria | 2 |
| Forêt de Urduliz (24) ⚠️ | Urduliz | 2 |
| Parque Mendikosolo ⚠️ | Arrigorriaga | 2 |
| Forêt de Bilbao (316) ⚠️ | Bilbao › Ibaiondo | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (499) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (502) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (506) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (507) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Lezama (49) ⚠️ | Lezama | 2 |
| Forêt de Sopuerta (118) ⚠️ | Sopuerta | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (521) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Karrantza Harana / Valle de Carranza (533) ⚠️ | Karrantza Harana / Valle de Carranza | 2 |
| Forêt de Zeanuri (113) ⚠️ | Zeanuri | 2 |
| Forêt de Gordexola (158) ⚠️ | Gordexola | 2 |
| Benedikta parkea ⚠️ | Sestao | 1 |
| Darío Regoyos plaza ⚠️ | Portugalete | 1 |
| Santurtziko parkea ⚠️ | Santurtzi | 1 |
| Areatza parkea ⚠️ | Bilbao › Ibaiondo | 1 |
| Txatxarramendi ⚠️ | Sukarrieta | 1 |
| Forêt de Ermua ⚠️ | Ermua | 1 |
| Parc de Getxo ⚠️ | Getxo | 1 |
| Parc de Getxo (2) ⚠️ | Getxo | 1 |
| Parc de Portugalete ⚠️ | Portugalete | 1 |
| Parc de Bilbao (3) ⚠️ | Bilbao › Deusto | 1 |
| Parc de Bilbao (5) ⚠️ | Bilbao › Abando | 1 |
| Forêt de Getxo ⚠️ | Getxo | 1 |
| Forêt de Zamudio ⚠️ | Zamudio | 1 |
| Iturgitxi ⚠️ | Getxo | 1 |
| Parc de Getxo (9) ⚠️ | Getxo | 1 |
| Usategi ⚠️ | Getxo | 1 |
| Parc de Getxo (11) ⚠️ | Getxo | 1 |
| Hondartza parkea ⚠️ | Barrika | 1 |
| Parque Gazteluondo ⚠️ | Plentzia | 1 |
| La Tejera parkea ⚠️ | Amorebieta-Etxano | 1 |
| Zubiondo Parkea ⚠️ | Amorebieta-Etxano | 1 |
| Campas de Lantzarte ⚠️ | Berango | 1 |
| Parque Moreaga ⚠️ | Berango | 1 |
| Parc de Berango (2) ⚠️ | Berango | 1 |
| Parque Ganerantz ⚠️ | Portugalete | 1 |
| Parc de Portugalete (2) ⚠️ | Portugalete | 1 |
| San Roke plaza ⚠️ | Portugalete | 1 |
| Parque de San Vicente ⚠️ | Barakaldo | 1 |
| Atxurizubi parkea ⚠️ | Mungia | 1 |
| Bois de Bedia ⚠️ | Bedia | 1 |
| Ezkurdi plaza ⚠️ | Durango | 1 |
| Forêt de Amorebieta-Etxano (2) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (3) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (4) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (6) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Berriatua ⚠️ | Berriatua | 1 |
| Forêt de Markina-Xemein (4) ⚠️ | Markina-Xemein | 1 |
| Forêt de Urduña / Orduña (3) ⚠️ | Urduña / Orduña | 1 |
| Forêt de Urduña / Orduña (5) ⚠️ | Urduña / Orduña | 1 |
| Forêt de Gordexola (2) ⚠️ | Gordexola | 1 |
| Forêt de Zamudio (2) ⚠️ | Zamudio | 1 |
| Forêt de Amorebieta-Etxano (8) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Sondika (4) ⚠️ | Sondika | 1 |
| Forêt de Amorebieta-Etxano (9) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Urduña / Orduña (14) ⚠️ | Urduña / Orduña | 1 |
| Forêt de Zamudio (6) ⚠️ | Zamudio | 1 |
| Forêt de Urduña / Orduña (17) ⚠️ | Urduña / Orduña | 1 |
| Parc de Abanto y Ciérvana-Abanto Zierbena (3) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Altzaga parkea ⚠️ | Santurtzi | 1 |
| Parc de Abanto y Ciérvana-Abanto Zierbena (4) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Paellen zelaia ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Markonzaga parkea ⚠️ | Sestao | 1 |
| Parc de Zierbena (6) ⚠️ | Zierbena | 1 |
| Aldapa parkea ⚠️ | Leioa | 1 |
| Parc de Abanto y Ciérvana-Abanto Zierbena (6) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Ranzari parkea ⚠️ | Santurtzi | 1 |
| Parc de Barakaldo ⚠️ | Barakaldo | 1 |
| Parque Denaxesión ⚠️ | Erandio | 1 |
| Parc de Leioa (2) ⚠️ | Leioa | 1 |
| Parque Los Hermanos ⚠️ | Barakaldo | 1 |
| Parc de Valle de Trápaga-Trapagaran (2) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Gallarta Zaharra Parkea ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Arkotxa parkea ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Parc de Barakaldo (5) ⚠️ | Barakaldo | 1 |
| Kanpa parkea ⚠️ | Bermeo | 1 |
| Parc de Barakaldo (13) ⚠️ | Barakaldo | 1 |
| Parque Ansio ⚠️ | Barakaldo | 1 |
| Parque Facundo Alonso ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Errekalde plaza ⚠️ | Bilbao › Errekalde | 1 |
| Parc de Getxo (25) ⚠️ | Getxo | 1 |
| Eriako lorategiak ⚠️ | Gernika-Lumo | 1 |
| Parque de las Esculturas ⚠️ | Barakaldo | 1 |
| Abandoibarra parkea ⚠️ | Bilbao › Abando | 1 |
| Indautxu plaza ⚠️ | Bilbao › Abando | 1 |
| Parc de Igorre ⚠️ | Igorre | 1 |
| Parque Urreta ⚠️ | Galdakao | 1 |
| El Monticulo parkea ⚠️ | Etxebarri | 1 |
| Errepelega-Kanpanzar parkea ⚠️ | Portugalete | 1 |
| Forêt de Getxo (3) ⚠️ | Getxo | 1 |
| Parc de Getxo (26) ⚠️ | Getxo | 1 |
| Abando Errepublikaren parkea - Parque República de Abando ⚠️ | Bilbao › Abando | 1 |
| Uriguen Parkea ⚠️ | Mungia | 1 |
| Bois de Sopela (2) ⚠️ | Sopela | 1 |
| Parque de la ballena ⚠️ | Sopela | 1 |
| Parc de Sopela (2) ⚠️ | Sopela | 1 |
| Parc de Etxebarri (2) ⚠️ | Etxebarri | 1 |
| Bentazaharra parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Parc de Arrigorriaga (2) ⚠️ | Arrigorriaga | 1 |
| Parc de Arrigorriaga (3) ⚠️ | Arrigorriaga | 1 |
| Zuhatzola parkea ⚠️ | Durango | 1 |
| Murga Jauregiaren Parkea ⚠️ | Zalla | 1 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (3) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (4) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Forêt de Zierbena ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (3) ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (4) ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (9) ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (12) ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (13) ⚠️ | Zierbena | 1 |
| Forêt de Zierbena (17) ⚠️ | Zierbena | 1 |
| Forêt de Ortuella (6) ⚠️ | Ortuella | 1 |
| Forêt de Galdames (15) ⚠️ | Galdames | 1 |
| Forêt de Galdames (18) ⚠️ | Galdames | 1 |
| Forêt de Galdames (19) ⚠️ | Galdames | 1 |
| Forêt de Valle de Trápaga-Trapagaran (5) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Forêt de Barakaldo (3) ⚠️ | Barakaldo | 1 |
| Parc de Sopuerta ⚠️ | Sopuerta | 1 |
| Solarium ⚠️ | Sopuerta | 1 |
| Forêt de Ortuella (7) ⚠️ | Ortuella | 1 |
| Parc de Bilbao (17) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Abanto y Ciérvana-Abanto Zierbena (16) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Plaza Elexalde ⚠️ | Berango | 1 |
| Parque Pinceles ⚠️ | Basauri | 1 |
| Karmelo Larreako Lorategiak ⚠️ | Bilbao › Deusto | 1 |
| La Glorieta ⚠️ | Muskiz | 1 |
| Parc de Balmaseda ⚠️ | Balmaseda | 1 |
| Parc de Muskiz (5) ⚠️ | Muskiz | 1 |
| Parc de Muskiz (7) ⚠️ | Muskiz | 1 |
| Parc de Barakaldo (27) ⚠️ | Barakaldo | 1 |
| Eugenio Olabarrieta plaza ⚠️ | Bilbao › Deusto | 1 |
| Aitxarte parkea ⚠️ | Arrigorriaga | 1 |
| Ibarrola parkea ⚠️ | Basauri | 1 |
| Rivas parkea ⚠️ | Portugalete | 1 |
| Bois de Erandio ⚠️ | Erandio | 1 |
| Forêt de Barakaldo (6) ⚠️ | Barakaldo | 1 |
| Jardines Sestao Bai ⚠️ | Sestao | 1 |
| Forêt de Bilbao (12) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Santa Ana parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Erandio (7) ⚠️ | Erandio | 1 |
| Parque Txorierri ⚠️ | Zamudio | 1 |
| Parque Larrañeta ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Forêt de Ortuella (12) ⚠️ | Ortuella | 1 |
| Forêt de Busturia (3) ⚠️ | Busturia | 1 |
| Parc de Bilbao (29) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Etxebarri (2) ⚠️ | Etxebarri | 1 |
| Bois de Erandio (2) ⚠️ | Erandio | 1 |
| Reforestacien del vertedero ⚠️ | Leioa | 1 |
| Forêt de Erandio (8) ⚠️ | Erandio | 1 |
| Parc de Barakaldo (32) ⚠️ | Barakaldo | 1 |
| Parc de Bilbao (30) ⚠️ | Bilbao › Ibaiondo | 1 |
| Parc de Bilbao (32) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Gana parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Barakaldo (7) ⚠️ | Barakaldo | 1 |
| Osasun parkea ⚠️ | Erandio | 1 |
| Bois de Erandio (3) ⚠️ | Erandio | 1 |
| Bois de Leioa (4) ⚠️ | Leioa | 1 |
| Bois de Leioa (5) ⚠️ | Leioa | 1 |
| Forêt de Valle de Trápaga-Trapagaran (11) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Parque de la Vega Vieja ⚠️ | Sestao | 1 |
| Forêt de Abadiño (3) ⚠️ | Abadiño | 1 |
| Bois de Etxebarri ⚠️ | Etxebarri | 1 |
| Bois de Etxebarri (2) ⚠️ | Etxebarri | 1 |
| Basozabal parkea ⚠️ | Loiu | 1 |
| Forêt de Portugalete (3) ⚠️ | Ortuella | 1 |
| Forêt de Ortuella (20) ⚠️ | Ortuella | 1 |
| Campo Volantin pasealekua ⚠️ | Bilbao › Uribarri | 1 |
| Jardines San Adrián ⚠️ | Bilbao › Ibaiondo | 1 |
| Dolaretxe parkea ⚠️ | Bilbao › Ibaiondo | 1 |
| Arbolantxa parkea ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Morrogana parkea ⚠️ | Bilbao › Begoña | 1 |
| Bolueta parkea ⚠️ | Bilbao › Begoña | 1 |
| Bois de Bilbao (3) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Bois de Bilbao (4) ⚠️ | Bilbao › Ibaiondo | 1 |
| Parc de Elorrio (8) ⚠️ | Elorrio | 1 |
| Forêt de Barakaldo (8) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (9) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (11) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (12) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (14) ⚠️ | Barakaldo | 1 |
| Forêt de Valle de Trápaga-Trapagaran (13) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Forêt de Valle de Trápaga-Trapagaran (22) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Etxezuri Parkea ⚠️ | Bilbao › Deusto | 1 |
| Parque fluvial del Ballonti ⚠️ | Sestao | 1 |
| Parque del Barracón ⚠️ | Ortuella | 1 |
| Forêt de Muskiz (7) ⚠️ | Muskiz | 1 |
| Basotxu parkea ⚠️ | Berango | 1 |
| Bois de Ortuella (6) ⚠️ | Ortuella | 1 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (13) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (14) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Bois de Valle de Trápaga-Trapagaran (4) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Bois de Ortuella (7) ⚠️ | Ortuella | 1 |
| Bois de Valle de Trápaga-Trapagaran (11) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Bois de Valle de Trápaga-Trapagaran (12) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Bois de Valle de Trápaga-Trapagaran (16) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (17) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Forêt de Muskiz (12) ⚠️ | Muskiz | 1 |
| Bois de Muskiz (5) ⚠️ | Muskiz | 1 |
| Bois de Ortuella (15) ⚠️ | Ortuella | 1 |
| Bois de Ortuella (16) ⚠️ | Ortuella | 1 |
| Bois de Galdames (7) ⚠️ | Galdames | 1 |
| Bois de Barakaldo (9) ⚠️ | Barakaldo | 1 |
| Bois de Muskiz (10) ⚠️ | Muskiz | 1 |
| Bois de Ortuella (18) ⚠️ | Ortuella | 1 |
| Bois de Muskiz (18) ⚠️ | Muskiz | 1 |
| Bois de Muskiz (19) ⚠️ | Muskiz | 1 |
| Bois de Muskiz (20) ⚠️ | Muskiz | 1 |
| Bois de Muskiz (30) ⚠️ | Muskiz | 1 |
| Bois de Muskiz (35) ⚠️ | Muskiz | 1 |
| Bois de Abanto y Ciérvana-Abanto Zierbena (21) ⚠️ | Abanto y Ciérvana-Abanto Zierbena | 1 |
| Bois de Barakaldo (21) ⚠️ | Barakaldo | 1 |
| Bois de Barakaldo (26) ⚠️ | Barakaldo | 1 |
| Bois de Barakaldo (27) ⚠️ | Barakaldo | 1 |
| Parque La Iglesia ⚠️ | Sestao | 1 |
| Muntsaratz parkea ⚠️ | Abadiño | 1 |
| Parc de Abadiño (7) ⚠️ | Abadiño | 1 |
| Bois de Galdames (19) ⚠️ | Galdames | 1 |
| Bois de Galdames (21) ⚠️ | Galdames | 1 |
| Bois de Santurtzi ⚠️ | Santurtzi | 1 |
| Bois de Galdames (28) ⚠️ | Galdames | 1 |
| Bois de Galdames (30) ⚠️ | Galdames | 1 |
| Bois de Galdames (32) ⚠️ | Galdames | 1 |
| Forêt de Güeñes (11) ⚠️ | Güeñes | 1 |
| Bois de Erandio (4) ⚠️ | Erandio | 1 |
| Bois de Alonsotegi (2) ⚠️ | Alonsotegi | 1 |
| Bois de Alonsotegi (3) ⚠️ | Alonsotegi | 1 |
| Bois de Alonsotegi (9) ⚠️ | Alonsotegi | 1 |
| Bois de Barakaldo (29) ⚠️ | Barakaldo | 1 |
| Bois de Alonsotegi (20) ⚠️ | Alonsotegi | 1 |
| Bois de Alonsotegi (23) ⚠️ | Alonsotegi | 1 |
| Bois de Güeñes (7) ⚠️ | Güeñes | 1 |
| Bois de Barakaldo (31) ⚠️ | Barakaldo | 1 |
| Bois de Güeñes (11) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (12) ⚠️ | Güeñes | 1 |
| Bois de Barakaldo (34) ⚠️ | Barakaldo | 1 |
| Bois de Güeñes (18) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (19) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (20) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (25) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (26) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (28) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (29) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (30) ⚠️ | Güeñes | 1 |
| Bois de Güeñes (32) ⚠️ | Güeñes | 1 |
| Forêt de Otxandio (5) ⚠️ | Otxandio | 1 |
| Bois de Barakaldo (36) ⚠️ | Barakaldo | 1 |
| Parc de Durango (6) ⚠️ | Durango | 1 |
| Parque de Triano ⚠️ | Ortuella | 1 |
| Forêt de Erandio (10) ⚠️ | Erandio | 1 |
| Forêt de Erandio (11) ⚠️ | Erandio | 1 |
| Txinbo parkea ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Gorondagane parkea (2) ⚠️ | Sondika | 1 |
| Parque de las Escaleras ⚠️ | Getxo | 1 |
| Parc de Basauri (6) ⚠️ | Basauri | 1 |
| Parc de Durango (7) ⚠️ | Durango | 1 |
| Parc de Bilbao (39) ⚠️ | Bilbao › Uribarri | 1 |
| Bois de Bilbao (6) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Bois de Bilbao (8) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Parque Murrieta ⚠️ | Barakaldo | 1 |
| Bois de Barakaldo (39) ⚠️ | Barakaldo | 1 |
| Manuel Matos plaza ⚠️ | Bilbao › Errekalde | 1 |
| Parc de Loiu ⚠️ | Loiu | 1 |
| Parc de Balmaseda (2) ⚠️ | Balmaseda | 1 |
| Parc de Barakaldo (43) ⚠️ | Barakaldo | 1 |
| Parque Venta Alta ⚠️ | Arrigorriaga | 1 |
| Iruaretxeta parkea ⚠️ | Basauri | 1 |
| Forêt de Amorebieta-Etxano (11) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Valle de Trápaga-Trapagaran (27) ⚠️ | Valle de Trápaga-Trapagaran | 1 |
| Forêt de Erandio (22) ⚠️ | Erandio | 1 |
| Forêt de Bilbao (26) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (27) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (28) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (34) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (37) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (38) ⚠️ | Bilbao › Uribarri | 1 |
| Parc de Bilbao (41) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (41) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (45) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (54) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (60) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (62) ⚠️ | Bilbao › Uribarri | 1 |
| Parque del Encuentro de Artxanda ⚠️ | Sondika | 1 |
| Forêt de Erandio (23) ⚠️ | Bilbao › Deusto | 1 |
| Forêt de Bilbao (91) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (92) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (94) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (96) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Zamudio (12) ⚠️ | Zamudio | 1 |
| Forêt de Zamudio (14) ⚠️ | Zamudio | 1 |
| Forêt de Sondika (18) ⚠️ | Sondika | 1 |
| Forêt de Sondika (21) ⚠️ | Sondika | 1 |
| Forêt de Sondika (29) ⚠️ | Sondika | 1 |
| Forêt de Sondika (30) ⚠️ | Sondika | 1 |
| Forêt de Sondika (38) ⚠️ | Sondika | 1 |
| Forêt de Erandio (27) ⚠️ | Erandio | 1 |
| Forêt de Erandio (28) ⚠️ | Erandio | 1 |
| Forêt de Sondika (42) ⚠️ | Sondika | 1 |
| Forêt de Bilbao (100) ⚠️ | Bilbao › Ibaiondo | 1 |
| Forêt de Bilbao (101) ⚠️ | Bilbao › Ibaiondo | 1 |
| Forêt de Bilbao (102) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (103) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (104) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (107) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (108) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (110) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (117) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (120) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (133) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (137) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (138) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (141) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (145) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (152) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (158) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (159) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (170) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (174) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (185) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (186) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (195) ⚠️ | Bilbao › Ibaiondo | 1 |
| Forêt de Bilbao (197) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (202) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (207) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (212) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (237) ⚠️ | Bilbao › Ibaiondo | 1 |
| Parque Jesús Galíndez ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Barakaldo (33) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (43) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (68) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (87) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (91) ⚠️ | Barakaldo | 1 |
| Forêt de Barakaldo (104) ⚠️ | Barakaldo | 1 |
| Forêt de Arrankudiaga-Zollo (2) ⚠️ | Arrankudiaga-Zollo | 1 |
| Forêt de Arakaldo (11) ⚠️ | Arakaldo | 1 |
| Forêt de Arakaldo (17) ⚠️ | Arakaldo | 1 |
| Forêt de Orozko (5) ⚠️ | Arakaldo | 1 |
| Forêt de Orozko (9) ⚠️ | Orozko | 1 |
| Forêt de Barakaldo (116) ⚠️ | Barakaldo | 1 |
| Forêt de Sondika (43) ⚠️ | Sondika | 1 |
| Forêt de Bilbao (238) ⚠️ | Bilbao › Errekalde | 1 |
| Forêt de Bilbao (241) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Bilbao (245) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (249) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (254) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (264) ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bilbao (273) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (278) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (279) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Forêt de Bilbao (282) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Bois de Leioa (7) ⚠️ | Leioa | 1 |
| Parque la Marisma ⚠️ | Sukarrieta | 1 |
| Forêt de Bermeo (4) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (8) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (10) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (13) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (14) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (18) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (25) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (27) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (31) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (32) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (33) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (34) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (38) ⚠️ | Bermeo | 1 |
| Torretxu Parkea ⚠️ | Erandio | 1 |
| Forêt de Mundaka ⚠️ | Mundaka | 1 |
| Forêt de Mundaka (2) ⚠️ | Mundaka | 1 |
| Forêt de Bermeo (47) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (48) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (51) ⚠️ | Bermeo | 1 |
| Forêt de Bermeo (52) ⚠️ | Bermeo | 1 |
| Forêt de Mundaka (11) ⚠️ | Mundaka | 1 |
| Forêt de Mundaka (13) ⚠️ | Mundaka | 1 |
| Forêt de Mundaka (16) ⚠️ | Mundaka | 1 |
| Forêt de Busturia (4) ⚠️ | Busturia | 1 |
| Forêt de Busturia (5) ⚠️ | Busturia | 1 |
| Forêt de Sukarrieta ⚠️ | Busturia | 1 |
| Forêt de Busturia (6) ⚠️ | Busturia | 1 |
| Forêt de Mundaka (20) ⚠️ | Mundaka | 1 |
| Forêt de Busturia (12) ⚠️ | Busturia | 1 |
| Forêt de Murueta (2) ⚠️ | Murueta | 1 |
| Forêt de Murueta (3) ⚠️ | Murueta | 1 |
| Forêt de Busturia (27) ⚠️ | Busturia | 1 |
| Forêt de Forua (2) ⚠️ | Forua | 1 |
| Forêt de Forua (9) ⚠️ | Forua | 1 |
| Forêt de Errigoiti (7) ⚠️ | Errigoiti | 1 |
| Forêt de Arrieta (3) ⚠️ | Arrieta | 1 |
| Bois de Leioa (12) ⚠️ | Leioa | 1 |
| Perurigane Parkea ⚠️ | Leioa | 1 |
| Bois de Arrigorriaga (2) ⚠️ | Arrigorriaga | 1 |
| Forêt de Gernika-Lumo (2) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Forua (20) ⚠️ | Forua | 1 |
| Parque La Landa ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Ibarrangelu (5) ⚠️ | Ibarrangelu | 1 |
| Máximo Moreno parkea ⚠️ | Galdakao | 1 |
| Forêt de Ibarrangelu (19) ⚠️ | Ibarrangelu | 1 |
| Forêt de Elantxobe (5) ⚠️ | Elantxobe | 1 |
| Forêt de Gautegiz Arteaga (8) ⚠️ | Gautegiz Arteaga | 1 |
| Forêt de Ibarrangelu (28) ⚠️ | Ibarrangelu | 1 |
| Forêt de Ibarrangelu (30) ⚠️ | Ibarrangelu | 1 |
| Forêt de Ibarrangelu (32) ⚠️ | Ibarrangelu | 1 |
| Forêt de Gautegiz Arteaga (20) ⚠️ | Gautegiz Arteaga | 1 |
| Forêt de Gautegiz Arteaga (21) ⚠️ | Gautegiz Arteaga | 1 |
| Forêt de Gautegiz Arteaga (24) ⚠️ | Gautegiz Arteaga | 1 |
| Forêt de Kortezubi (11) ⚠️ | Kortezubi | 1 |
| Forêt de Nabarniz (2) ⚠️ | Nabarniz | 1 |
| Forêt de Kortezubi (14) ⚠️ | Kortezubi | 1 |
| Forêt de Kortezubi (15) ⚠️ | Kortezubi | 1 |
| Bois de Bilbao (19) ⚠️ | Bilbao › Basurtu-Zorrotza | 1 |
| Forêt de Muxika (9) ⚠️ | Muxika | 1 |
| Forêt de Muxika (10) ⚠️ | Muxika | 1 |
| Forêt de Muxika (11) ⚠️ | Muxika | 1 |
| Forêt de Ajangiz ⚠️ | Ajangiz | 1 |
| Forêt de Leioa (2) ⚠️ | Leioa | 1 |
| Forêt de Leioa (35) ⚠️ | Leioa | 1 |
| Forêt de Leioa (42) ⚠️ | Leioa | 1 |
| Bois de Leioa (14) ⚠️ | Leioa | 1 |
| Bois de Leioa (21) ⚠️ | Leioa | 1 |
| Bois de Leioa (28) ⚠️ | Leioa | 1 |
| Bois de Erandio (11) ⚠️ | Erandio | 1 |
| Bois de Erandio (18) ⚠️ | Erandio | 1 |
| Bois de Erandio (29) ⚠️ | Erandio | 1 |
| Forêt de Mendata (2) ⚠️ | Mendata | 1 |
| Bois de Erandio (40) ⚠️ | Erandio | 1 |
| Forêt de Muxika (13) ⚠️ | Muxika | 1 |
| Forêt de Muxika (18) ⚠️ | Muxika | 1 |
| Forêt de Muxika (20) ⚠️ | Muxika | 1 |
| Bois de Erandio (68) ⚠️ | Erandio | 1 |
| Bois de Erandio (75) ⚠️ | Erandio | 1 |
| Bois de Loiu (5) ⚠️ | Loiu | 1 |
| Bois de Erandio (78) ⚠️ | Erandio | 1 |
| Bois de Erandio (79) ⚠️ | Erandio | 1 |
| Bois de Loiu (17) ⚠️ | Loiu | 1 |
| Bois de Loiu (18) ⚠️ | Sondika | 1 |
| Bois de Loiu (26) ⚠️ | Loiu | 1 |
| Bois de Erandio (107) ⚠️ | Erandio | 1 |
| Bois de Erandio (109) ⚠️ | Erandio | 1 |
| Bois de Erandio (113) ⚠️ | Erandio | 1 |
| Bois de Erandio (116) ⚠️ | Erandio | 1 |
| Bois de Erandio (127) ⚠️ | Erandio | 1 |
| Bois de Erandio (134) ⚠️ | Erandio | 1 |
| Bois de Erandio (136) ⚠️ | Erandio | 1 |
| Bois de Erandio (137) ⚠️ | Erandio | 1 |
| Bois de Erandio (142) ⚠️ | Erandio | 1 |
| Bois de Erandio (143) ⚠️ | Erandio | 1 |
| Bois de Erandio (145) ⚠️ | Erandio | 1 |
| Forêt de Ajangiz (8) ⚠️ | Ajangiz | 1 |
| Forêt de Ajangiz (10) ⚠️ | Ajangiz | 1 |
| Forêt de Gernika-Lumo (4) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Gernika-Lumo (10) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Kortezubi (20) ⚠️ | Kortezubi | 1 |
| Forêt de Kortezubi (22) ⚠️ | Kortezubi | 1 |
| Forêt de Kortezubi (23) ⚠️ | Kortezubi | 1 |
| Forêt de Gernika-Lumo (13) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Gernika-Lumo (15) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Muxika (24) ⚠️ | Muxika | 1 |
| Forêt de Gernika-Lumo (20) ⚠️ | Gernika-Lumo | 1 |
| Forêt de Arrieta (5) ⚠️ | Arrieta | 1 |
| Forêt de Arrieta (6) ⚠️ | Arrieta | 1 |
| Forêt de Arrieta (7) ⚠️ | Arrieta | 1 |
| Forêt de Bakio (2) ⚠️ | Bakio | 1 |
| Forêt de Arrieta (9) ⚠️ | Arrieta | 1 |
| Forêt de Mungia ⚠️ | Mungia | 1 |
| Forêt de Mungia (3) ⚠️ | Mungia | 1 |
| Forêt de Mungia (7) ⚠️ | Mungia | 1 |
| Forêt de Nabarniz (13) ⚠️ | Nabarniz | 1 |
| Forêt de Errigoiti (13) ⚠️ | Errigoiti | 1 |
| Forêt de Munitibar-Arbatzegi Gerrikaitz (2) ⚠️ | Munitibar-Arbatzegi Gerrikaitz | 1 |
| Forêt de Aulesti (4) ⚠️ | Aulesti | 1 |
| Forêt de Ziortza-Bolibar ⚠️ | Munitibar-Arbatzegi Gerrikaitz | 1 |
| Forêt de Bakio (7) ⚠️ | Bakio | 1 |
| Forêt de Bakio (10) ⚠️ | Bakio | 1 |
| Forêt de Bakio (11) ⚠️ | Bakio | 1 |
| Forêt de Bakio (12) ⚠️ | Bakio | 1 |
| Forêt de Bakio (16) ⚠️ | Bakio | 1 |
| Forêt de Bakio (17) ⚠️ | Bakio | 1 |
| Forêt de Bakio (18) ⚠️ | Bakio | 1 |
| Forêt de Lemoiz (6) ⚠️ | Lemoiz | 1 |
| Forêt de Lemoiz (7) ⚠️ | Lemoiz | 1 |
| Forêt de Mungia (12) ⚠️ | Mungia | 1 |
| Forêt de Meñaka (11) ⚠️ | Meñaka | 1 |
| Aldamiz Mendia Enparantzatxoa ⚠️ | Bilbao › Uribarri | 1 |
| Forêt de Bermeo (60) ⚠️ | Bermeo | 1 |
| Forêt de Ea (2) ⚠️ | Ea | 1 |
| Forêt de Ea (3) ⚠️ | Ea | 1 |
| Forêt de Ea (4) ⚠️ | Ea | 1 |
| Forêt de Ea (5) ⚠️ | Ea | 1 |
| Forêt de Ea (6) ⚠️ | Ea | 1 |
| Forêt de Ea (7) ⚠️ | Ea | 1 |
| Forêt de Ea (8) ⚠️ | Ea | 1 |
| Forêt de Forua (24) ⚠️ | Forua | 1 |
| Parc de Galdakao (2) ⚠️ | Galdakao | 1 |
| Bois de Nabarniz ⚠️ | Nabarniz | 1 |
| Forêt de Berriz (4) ⚠️ | Berriz | 1 |
| Forêt de Berriz (8) ⚠️ | Berriz | 1 |
| Forêt de Berriz (13) ⚠️ | Berriz | 1 |
| Forêt de Berriz (14) ⚠️ | Berriz | 1 |
| Forêt de Berriz (19) ⚠️ | Berriz | 1 |
| Forêt de Berriz (23) ⚠️ | Berriz | 1 |
| Forêt de Atxondo (3) ⚠️ | Atxondo | 1 |
| Forêt de Atxondo (8) ⚠️ | Atxondo | 1 |
| Forêt de Atxondo (10) ⚠️ | Atxondo | 1 |
| Forêt de Atxondo (13) ⚠️ | Atxondo | 1 |
| Forêt de Abadiño (7) ⚠️ | Abadiño | 1 |
| Forêt de Mañaria (2) ⚠️ | Mañaria | 1 |
| Forêt de Dima (4) ⚠️ | Dima | 1 |
| Forêt de Atxondo (18) ⚠️ | Atxondo | 1 |
| Forêt de Atxondo (19) ⚠️ | Atxondo | 1 |
| Forêt de Atxondo (20) ⚠️ | Atxondo | 1 |
| Parc de Santurtzi (13) ⚠️ | Santurtzi | 1 |
| Forêt de Dima (6) ⚠️ | Dima | 1 |
| Forêt de Dima (8) ⚠️ | Dima | 1 |
| Forêt de Dima (12) ⚠️ | Dima | 1 |
| Forêt de Dima (14) ⚠️ | Dima | 1 |
| Bois de Dima ⚠️ | Dima | 1 |
| Forêt de Mañaria (6) ⚠️ | Mañaria | 1 |
| Forêt de Iurreta (7) ⚠️ | Iurreta | 1 |
| Forêt de Iurreta (8) ⚠️ | Iurreta | 1 |
| Forêt de Iurreta (9) ⚠️ | Iurreta | 1 |
| Bois de Mañaria (2) ⚠️ | Mañaria | 1 |
| Forêt de Mallabia (4) ⚠️ | Mallabia | 1 |
| Forêt de Berriz (26) ⚠️ | Berriz | 1 |
| Forêt de Ziortza-Bolibar (4) ⚠️ | Ziortza-Bolibar | 1 |
| Forêt de Ziortza-Bolibar (10) ⚠️ | Ziortza-Bolibar | 1 |
| Forêt de Orozko (14) ⚠️ | Orozko | 1 |
| Forêt de Zeanuri (3) ⚠️ | Zeanuri | 1 |
| Forêt de Zeanuri (5) ⚠️ | Zeanuri | 1 |
| Forêt de Zeanuri (7) ⚠️ | Zeanuri | 1 |
| Forêt de Areatza (2) ⚠️ | Areatza | 1 |
| Forêt de Zeanuri (9) ⚠️ | Zeanuri | 1 |
| Forêt de Orozko (18) ⚠️ | Orozko | 1 |
| Forêt de Zeanuri (15) ⚠️ | Zeanuri | 1 |
| Forêt de Zeanuri (16) ⚠️ | Zeanuri | 1 |
| Forêt de Zeanuri (19) ⚠️ | Zeanuri | 1 |
| Forêt de Zeanuri (24) ⚠️ | Zeanuri | 1 |
| Forêt de Dima (21) ⚠️ | Dima | 1 |
| Forêt de Morga (5) ⚠️ | Morga | 1 |
| Forêt de Lezama (3) ⚠️ | Lezama | 1 |
| Forêt de Larrabetzu (4) ⚠️ | Larrabetzu | 1 |
| Forêt de Morga (10) ⚠️ | Morga | 1 |
| Forêt de Gamiz-Fika (5) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Morga (12) ⚠️ | Morga | 1 |
| Forêt de Morga (13) ⚠️ | Morga | 1 |
| Forêt de Morga (15) ⚠️ | Morga | 1 |
| Forêt de Gamiz-Fika (7) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (8) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (9) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (11) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (12) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Fruiz (5) ⚠️ | Fruiz | 1 |
| Forêt de Fruiz (6) ⚠️ | Fruiz | 1 |
| Forêt de Fruiz (7) ⚠️ | Fruiz | 1 |
| Forêt de Fruiz (8) ⚠️ | Fruiz | 1 |
| Forêt de Arrieta (17) ⚠️ | Arrieta | 1 |
| Forêt de Maruri-Jatabe (2) ⚠️ | Maruri-Jatabe | 1 |
| Forêt de Maruri-Jatabe (5) ⚠️ | Maruri-Jatabe | 1 |
| Forêt de Gatika ⚠️ | Gatika | 1 |
| Forêt de Gatika (2) ⚠️ | Gatika | 1 |
| Forêt de Maruri-Jatabe (6) ⚠️ | Maruri-Jatabe | 1 |
| Forêt de Maruri-Jatabe (8) ⚠️ | Maruri-Jatabe | 1 |
| Forêt de Fruiz (14) ⚠️ | Fruiz | 1 |
| Forêt de Mungia (16) ⚠️ | Mungia | 1 |
| Forêt de Mungia (20) ⚠️ | Mungia | 1 |
| Forêt de Gamiz-Fika (20) ⚠️ | Mungia | 1 |
| Forêt de Mungia (33) ⚠️ | Mungia | 1 |
| Forêt de Mungia (34) ⚠️ | Mungia | 1 |
| Forêt de Mungia (39) ⚠️ | Mungia | 1 |
| Forêt de Mungia (41) ⚠️ | Mungia | 1 |
| Forêt de Mungia (43) ⚠️ | Mungia | 1 |
| Forêt de Mungia (45) ⚠️ | Mungia | 1 |
| Forêt de Mungia (50) ⚠️ | Mungia | 1 |
| Forêt de Mungia (51) ⚠️ | Mungia | 1 |
| Forêt de Mungia (52) ⚠️ | Mungia | 1 |
| Forêt de Mungia (53) ⚠️ | Mungia | 1 |
| Forêt de Mungia (55) ⚠️ | Mungia | 1 |
| Forêt de Mungia (59) ⚠️ | Mungia | 1 |
| Forêt de Mungia (64) ⚠️ | Mungia | 1 |
| Forêt de Gamiz-Fika (24) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (28) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (31) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (34) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (35) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (37) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Gamiz-Fika (38) ⚠️ | Gamiz-Fika | 1 |
| Forêt de Mungia (68) ⚠️ | Mungia | 1 |
| Forêt de Gatika (20) ⚠️ | Gatika | 1 |
| Forêt de Gatika (21) ⚠️ | Gatika | 1 |
| Forêt de Mungia (75) ⚠️ | Mungia | 1 |
| Forêt de Gatika (32) ⚠️ | Gatika | 1 |
| Forêt de Gatika (36) ⚠️ | Gatika | 1 |
| Forêt de Gatika (37) ⚠️ | Gatika | 1 |
| Forêt de Laukiz ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (4) ⚠️ | Laukiz | 1 |
| Forêt de Gatika (43) ⚠️ | Gatika | 1 |
| Forêt de Gatika (45) ⚠️ | Gatika | 1 |
| Forêt de Gatika (49) ⚠️ | Gatika | 1 |
| Forêt de Gatika (50) ⚠️ | Gatika | 1 |
| Forêt de Gatika (51) ⚠️ | Gatika | 1 |
| Forêt de Laukiz (10) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (12) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (13) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (15) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (16) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (17) ⚠️ | Laukiz | 1 |
| Forêt de Laukiz (20) ⚠️ | Laukiz | 1 |
| Forêt de Urduliz ⚠️ | Urduliz | 1 |
| Forêt de Urduliz (7) ⚠️ | Urduliz | 1 |
| Forêt de Urduliz (8) ⚠️ | Urduliz | 1 |
| Forêt de Laukiz (24) ⚠️ | Laukiz | 1 |
| Forêt de Urduliz (10) ⚠️ | Urduliz | 1 |
| Forêt de Urduliz (11) ⚠️ | Urduliz | 1 |
| Forêt de Laukiz (30) ⚠️ | Laukiz | 1 |
| Forêt de Gatika (65) ⚠️ | Gatika | 1 |
| Forêt de Lemoiz (13) ⚠️ | Lemoiz | 1 |
| Forêt de Lemoiz (16) ⚠️ | Lemoiz | 1 |
| Forêt de Gorliz (5) ⚠️ | Gorliz | 1 |
| Forêt de Plentzia (2) ⚠️ | Plentzia | 1 |
| Forêt de Gorliz (23) ⚠️ | Gorliz | 1 |
| Forêt de Gorliz (28) ⚠️ | Gorliz | 1 |
| Forêt de Lemoiz (23) ⚠️ | Lemoiz | 1 |
| Forêt de Barrika (2) ⚠️ | Barrika | 1 |
| Forêt de Barrika (4) ⚠️ | Barrika | 1 |
| Forêt de Barrika (5) ⚠️ | Barrika | 1 |
| Forêt de Barrika (7) ⚠️ | Barrika | 1 |
| Forêt de Gatika (67) ⚠️ | Gatika | 1 |
| Forêt de Urduliz (16) ⚠️ | Urduliz | 1 |
| Forêt de Sopela (2) ⚠️ | Sopela | 1 |
| Forêt de Barrika (13) ⚠️ | Barrika | 1 |
| Forêt de Urduliz (21) ⚠️ | Urduliz | 1 |
| Forêt de Sopela (7) ⚠️ | Sopela | 1 |
| Forêt de Sopela (8) ⚠️ | Sopela | 1 |
| Forêt de Sopela (9) ⚠️ | Sopela | 1 |
| Forêt de Berango ⚠️ | Berango | 1 |
| Forêt de Berango (5) ⚠️ | Berango | 1 |
| Forêt de Getxo (8) ⚠️ | Getxo | 1 |
| Forêt de Berango (11) ⚠️ | Berango | 1 |
| Forêt de Getxo (11) ⚠️ | Getxo | 1 |
| Forêt de Sopela (13) ⚠️ | Sopela | 1 |
| Forêt de Sopela (15) ⚠️ | Sopela | 1 |
| Forêt de Getxo (12) ⚠️ | Getxo | 1 |
| Forêt de Getxo (13) ⚠️ | Getxo | 1 |
| Forêt de Getxo (14) ⚠️ | Getxo | 1 |
| Forêt de Getxo (18) ⚠️ | Getxo | 1 |
| Forêt de Getxo (20) ⚠️ | Getxo | 1 |
| Bois de Amorebieta-Etxano (4) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (25) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (29) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Larrabetzu (10) ⚠️ | Larrabetzu | 1 |
| Forêt de Larrabetzu (14) ⚠️ | Larrabetzu | 1 |
| Forêt de Larrabetzu (15) ⚠️ | Larrabetzu | 1 |
| Forêt de Mungia (78) ⚠️ | Mungia | 1 |
| Forêt de Zamudio (20) ⚠️ | Zamudio | 1 |
| Forêt de Mungia (79) ⚠️ | Mungia | 1 |
| Forêt de Loiu (6) ⚠️ | Loiu | 1 |
| Forêt de Mungia (84) ⚠️ | Mungia | 1 |
| Forêt de Mungia (86) ⚠️ | Mungia | 1 |
| Forêt de Mungia (87) ⚠️ | Mungia | 1 |
| Forêt de Lezama (5) ⚠️ | Lezama | 1 |
| Forêt de Loiu (14) ⚠️ | Loiu | 1 |
| Forêt de Loiu (17) ⚠️ | Loiu | 1 |
| Forêt de Loiu (23) ⚠️ | Loiu | 1 |
| Forêt de Loiu (24) ⚠️ | Loiu | 1 |
| Forêt de Erandio (48) ⚠️ | Erandio | 1 |
| Forêt de Leioa (64) ⚠️ | Leioa | 1 |
| Forêt de Erandio (56) ⚠️ | Erandio | 1 |
| Forêt de Zeberio (3) ⚠️ | Zeberio | 1 |
| Forêt de Dima (23) ⚠️ | Dima | 1 |
| Forêt de Zeanuri (39) ⚠️ | Zeanuri | 1 |
| Forêt de Zeberio (9) ⚠️ | Zeberio | 1 |
| Forêt de Zeberio (10) ⚠️ | Zeberio | 1 |
| Forêt de Artea (3) ⚠️ | Artea | 1 |
| Forêt de Artea (6) ⚠️ | Artea | 1 |
| Forêt de Dima (26) ⚠️ | Dima | 1 |
| Forêt de Dima (27) ⚠️ | Dima | 1 |
| Forêt de Dima (28) ⚠️ | Dima | 1 |
| Forêt de Ubide ⚠️ | Ubide | 1 |
| Forêt de Otxandio (11) ⚠️ | Otxandio | 1 |
| Parc de Abadiño (12) ⚠️ | Abadiño | 1 |
| Forêt de Dima (38) ⚠️ | Dima | 1 |
| Forêt de Zeberio (15) ⚠️ | Zeberio | 1 |
| Forêt de Zeberio (17) ⚠️ | Zeberio | 1 |
| Forêt de Zeberio (18) ⚠️ | Zeberio | 1 |
| Forêt de Galdakao (4) ⚠️ | Galdakao | 1 |
| Forêt de Alonsotegi (17) ⚠️ | Alonsotegi | 1 |
| Forêt de Arrankudiaga-Zollo (10) ⚠️ | Arrankudiaga-Zollo | 1 |
| Forêt de Alonsotegi (19) ⚠️ | Alonsotegi | 1 |
| Forêt de Arrankudiaga-Zollo (13) ⚠️ | Arrankudiaga-Zollo | 1 |
| Forêt de Bilbao (301) ⚠️ | Bilbao › Ibaiondo | 1 |
| Forêt de Orozko (30) ⚠️ | Orozko | 1 |
| Parc de Gatika ⚠️ | Gatika | 1 |
| Parc de Gatika (2) ⚠️ | Gatika | 1 |
| Forêt de Ispaster (4) ⚠️ | Ispaster | 1 |
| Forêt de Lekeitio (3) ⚠️ | Lekeitio | 1 |
| Forêt de Berriatua (6) ⚠️ | Berriatua | 1 |
| Forêt de Markina-Xemein (20) ⚠️ | Markina-Xemein | 1 |
| Forêt de Markina-Xemein (22) ⚠️ | Markina-Xemein | 1 |
| Forêt de Markina-Xemein (24) ⚠️ | Markina-Xemein | 1 |
| Forêt de Markina-Xemein (26) ⚠️ | Markina-Xemein | 1 |
| Forêt de Markina-Xemein (27) ⚠️ | Markina-Xemein | 1 |
| Forêt de Etxebarria (3) ⚠️ | Etxebarria | 1 |
| Forêt de Etxebarria (6) ⚠️ | Etxebarria | 1 |
| Forêt de Etxebarria (10) ⚠️ | Etxebarria | 1 |
| Forêt de Galdakao (6) ⚠️ | Galdakao | 1 |
| Forêt de Ispaster (10) ⚠️ | Ispaster | 1 |
| Forêt de Galdakao (7) ⚠️ | Galdakao | 1 |
| Forêt de Igorre (9) ⚠️ | Igorre | 1 |
| Forêt de Dima (41) ⚠️ | Dima | 1 |
| Forêt de Ispaster (13) ⚠️ | Ispaster | 1 |
| Forêt de Zeberio (21) ⚠️ | Zeberio | 1 |
| Forêt de Zeanuri (45) ⚠️ | Zeanuri | 1 |
| Forêt de Dima (45) ⚠️ | Dima | 1 |
| Forêt de Bilbao (304) ⚠️ | Bilbao › Begoña | 1 |
| Forêt de Markina-Xemein (37) ⚠️ | Markina-Xemein | 1 |
| Forêt de Markina-Xemein (38) ⚠️ | Markina-Xemein | 1 |
| Forêt de Amorebieta-Etxano (34) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Alonsotegi (26) ⚠️ | Alonsotegi | 1 |
| Forêt de Zaratamo (2) ⚠️ | Zaratamo | 1 |
| Forêt de Arrigorriaga (11) ⚠️ | Arrigorriaga | 1 |
| Bois de Usansolo ⚠️ | Usansolo | 1 |
| Sorgintokiko korta ⚠️ | Muxika | 1 |
| Forêt de Otxandio (21) ⚠️ | Otxandio | 1 |
| Forêt de Dima (49) ⚠️ | Igorre | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (5) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Lanestosa (2) ⚠️ | Lanestosa | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (12) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Lanestosa (3) ⚠️ | Lanestosa | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (16) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Lanestosa (6) ⚠️ | Lanestosa | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (22) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Lanestosa (8) ⚠️ | Lanestosa | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (26) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (31) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (32) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (37) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (39) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (43) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (44) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (50) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (51) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (53) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (66) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (67) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (69) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (76) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (77) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (81) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (83) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (91) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (92) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (99) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (100) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (101) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (102) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (105) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (106) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (107) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (118) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (119) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (120) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (122) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (124) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (126) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (128) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (132) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (133) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (136) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (142) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (147) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (148) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (149) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (153) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (154) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (156) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (157) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (159) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (160) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (167) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (168) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (169) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (170) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (173) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (174) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (176) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (184) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (187) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (197) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (198) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (201) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (206) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (212) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (215) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (218) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (221) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (223) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (224) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (225) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (226) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (236) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (238) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (240) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (245) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (264) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (268) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (278) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (279) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (282) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (286) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (294) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (298) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (302) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (323) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (339) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (365) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (366) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (373) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (375) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (376) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Trucios-Turtzioz (20) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Trucios-Turtzioz (31) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Trucios-Turtzioz (36) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Trucios-Turtzioz (38) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Trucios-Turtzioz (54) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Artzentales (22) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta ⚠️ | Sopuerta | 1 |
| Forêt de Artzentales (28) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (30) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (40) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (42) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (47) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (50) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (53) ⚠️ | Artzentales | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (378) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (382) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (383) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (385) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (388) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (397) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (406) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (421) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (422) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (424) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (430) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (433) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (435) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (436) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (445) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (446) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Artzentales (69) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (83) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (87) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta (5) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (7) ⚠️ | Sopuerta | 1 |
| Forêt de Artzentales (91) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta (12) ⚠️ | Sopuerta | 1 |
| Forêt de Balmaseda (4) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (5) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (9) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (10) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (20) ⚠️ | — | 1 |
| Forêt de Sopuerta (19) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (22) ⚠️ | Sopuerta | 1 |
| Forêt de Artzentales (101) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (102) ⚠️ | Artzentales | 1 |
| Forêt de Artzentales (104) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta (29) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (32) ⚠️ | Sopuerta | 1 |
| Forêt de Artzentales (115) ⚠️ | Artzentales | 1 |
| Forêt de Balmaseda (25) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (27) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (29) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (33) ⚠️ | Balmaseda | 1 |
| Forêt de Zalla (16) ⚠️ | Zalla | 1 |
| Forêt de Balmaseda (48) ⚠️ | Balmaseda | 1 |
| Forêt de Balmaseda (50) ⚠️ | Balmaseda | 1 |
| Forêt de Zalla (19) ⚠️ | Zalla | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (451) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Zalla (22) ⚠️ | Zalla | 1 |
| Forêt de Güeñes (18) ⚠️ | Güeñes | 1 |
| Forêt de Zalla (27) ⚠️ | Zalla | 1 |
| Forêt de Zalla (29) ⚠️ | Zalla | 1 |
| Forêt de Zalla (38) ⚠️ | Zalla | 1 |
| Forêt de Zalla (40) ⚠️ | Zalla | 1 |
| Forêt de Zalla (42) ⚠️ | Zalla | 1 |
| Forêt de Zalla (43) ⚠️ | Zalla | 1 |
| Forêt de Zalla (48) ⚠️ | Zalla | 1 |
| Forêt de Zalla (52) ⚠️ | Zalla | 1 |
| Forêt de Zalla (54) ⚠️ | Zalla | 1 |
| Forêt de Zalla (56) ⚠️ | Zalla | 1 |
| Forêt de Zalla (59) ⚠️ | Zalla | 1 |
| Forêt de Güeñes (23) ⚠️ | Güeñes | 1 |
| Forêt de Zalla (62) ⚠️ | Zalla | 1 |
| Forêt de Galdames (29) ⚠️ | Galdames | 1 |
| Forêt de Zalla (72) ⚠️ | Zalla | 1 |
| Forêt de Güeñes (25) ⚠️ | Güeñes | 1 |
| Forêt de Zalla (82) ⚠️ | Zalla | 1 |
| Forêt de Zalla (85) ⚠️ | Zalla | 1 |
| Forêt de Zalla (92) ⚠️ | Zalla | 1 |
| Forêt de Galdames (31) ⚠️ | Galdames | 1 |
| Forêt de Galdames (35) ⚠️ | Galdames | 1 |
| Forêt de Galdames (37) ⚠️ | Galdames | 1 |
| Forêt de Sopuerta (50) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (51) ⚠️ | Sopuerta | 1 |
| Forêt de Galdames (41) ⚠️ | Galdames | 1 |
| Forêt de Sopuerta (53) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (57) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (62) ⚠️ | Galdames | 1 |
| Forêt de Gordexola (16) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (17) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (24) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (29) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (37) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (41) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (45) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (51) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (58) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (67) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (70) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (71) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (75) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (81) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (82) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (83) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (85) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (87) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (95) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (96) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (99) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (108) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (110) ⚠️ | Gordexola | 1 |
| Forêt de Güeñes (29) ⚠️ | Güeñes | 1 |
| Forêt de Gordexola (116) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (118) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (119) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (121) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (125) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (127) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (129) ⚠️ | Gordexola | 1 |
| Forêt de Güeñes (39) ⚠️ | Güeñes | 1 |
| Forêt de Gordexola (140) ⚠️ | Gordexola | 1 |
| Forêt de Gordexola (146) ⚠️ | Gordexola | 1 |
| Forêt de Zalla (97) ⚠️ | Zalla | 1 |
| Forêt de Amorebieta-Etxano (36) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (44) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (48) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (50) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (52) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (57) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (67) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (73) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Amorebieta-Etxano (77) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Lezama (17) ⚠️ | Lezama | 1 |
| Forêt de Lezama (18) ⚠️ | Lezama | 1 |
| Forêt de Zamudio (25) ⚠️ | Zamudio | 1 |
| Forêt de Lezama (22) ⚠️ | Lezama | 1 |
| Forêt de Lezama (23) ⚠️ | Lezama | 1 |
| Forêt de Zamudio (27) ⚠️ | Zamudio | 1 |
| Forêt de Zamudio (28) ⚠️ | Zamudio | 1 |
| Forêt de Lezama (28) ⚠️ | Lezama | 1 |
| Forêt de Lezama (31) ⚠️ | Lezama | 1 |
| Forêt de Lezama (34) ⚠️ | Lezama | 1 |
| Forêt de Lezama (35) ⚠️ | Lezama | 1 |
| Forêt de Zamudio (31) ⚠️ | Zamudio | 1 |
| Forêt de Lezama (37) ⚠️ | Lezama | 1 |
| Forêt de Lezama (38) ⚠️ | Lezama | 1 |
| Forêt de Zeanuri (48) ⚠️ | Zeanuri | 1 |
| Forêt de Otxandio (23) ⚠️ | Otxandio | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (454) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Sopuerta (71) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (80) ⚠️ | Sopuerta | 1 |
| Forêt de Artzentales (117) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta (86) ⚠️ | Sopuerta | 1 |
| Forêt de Galdames (57) ⚠️ | Galdames | 1 |
| Forêt de Galdames (63) ⚠️ | Galdames | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (455) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (460) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (462) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (466) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Lanestosa (11) ⚠️ | Lanestosa | 1 |
| Forêt de Artzentales (125) ⚠️ | Artzentales | 1 |
| Forêt de Sopuerta (94) ⚠️ | Sopuerta | 1 |
| Forêt de Sopuerta (95) ⚠️ | Sopuerta | 1 |
| Forêt de Balmaseda (52) ⚠️ | Balmaseda | 1 |
| Forêt de Sopuerta (98) ⚠️ | Sopuerta | 1 |
| Forêt de Lanestosa (13) ⚠️ | Lanestosa | 1 |
| Forêt de Zeanuri (49) ⚠️ | Zeanuri | 1 |
| Forêt de Arantzazu (3) ⚠️ | Arantzazu | 1 |
| Bois de Amorebieta-Etxano (13) ⚠️ | Amorebieta-Etxano | 1 |
| Parc de Amorebieta-Etxano (5) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (25) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (28) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Basauri (2) ⚠️ | Basauri | 1 |
| Bois de Amorebieta-Etxano (33) ⚠️ | Amorebieta-Etxano | 1 |
| Ixerango parkea ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (36) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (43) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (46) ⚠️ | Amorebieta-Etxano | 1 |
| Forêt de Basauri (4) ⚠️ | Basauri | 1 |
| Bois de Amorebieta-Etxano (53) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (60) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (61) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (71) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (76) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (80) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (81) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (91) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (93) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (96) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (122) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (130) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (135) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (149) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (164) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (168) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (171) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (183) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (189) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (190) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (195) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (200) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (201) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (202) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (203) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (209) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (216) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (217) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (234) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (241) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (242) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (248) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (255) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (259) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (264) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (266) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (281) ⚠️ | Amorebieta-Etxano | 1 |
| Parc de Bakio (3) ⚠️ | Bakio | 1 |
| Bois de Amorebieta-Etxano (285) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (295) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (300) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (301) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (302) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (313) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (326) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (327) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (331) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (343) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (344) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (346) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (362) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (375) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (376) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Iurreta (5) ⚠️ | Iurreta | 1 |
| Bois de Amorebieta-Etxano (377) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (7) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (19) ⚠️ | Iurreta | 1 |
| Bois de Amorebieta-Etxano (391) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Iurreta (24) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (45) ⚠️ | Muxika | 1 |
| Bois de Amorebieta-Etxano (394) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (411) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (415) ⚠️ | Amorebieta-Etxano | 1 |
| Parque de Rivas ⚠️ | Portugalete | 1 |
| Bois de Amorebieta-Etxano (445) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (447) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (469) ⚠️ | Amorebieta-Etxano | 1 |
| Bois de Amorebieta-Etxano (471) ⚠️ | Amorebieta-Etxano | 1 |
| Igelak parkea ⚠️ | Zalla | 1 |
| Parc de Getxo (71) ⚠️ | Getxo | 1 |
| Forêt de Orozko (34) ⚠️ | Orozko | 1 |
| Forêt de Orozko (36) ⚠️ | Orozko | 1 |
| Zabalabarri plaza ⚠️ | Urduliz | 1 |
| Parc de Lemoa (2) ⚠️ | Lemoa | 1 |
| Parc de Lemoa (7) ⚠️ | Lemoa | 1 |
| Labe Garaia parkea ⚠️ | Sestao | 1 |
| Parc de Zamudio (2) ⚠️ | Zamudio | 1 |
| Erandioko Budua parkea ⚠️ | Erandio | 1 |
| Bois de Amorebieta-Etxano (502) ⚠️ | Amorebieta-Etxano | 1 |
| Parc de Abadiño (13) ⚠️ | Abadiño | 1 |
| Forêt de Mendexa (6) ⚠️ | Mendexa | 1 |
| Parc de Usansolo (3) ⚠️ | Usansolo | 1 |
| Forêt de Güeñes (50) ⚠️ | Güeñes | 1 |
| Forêt de Güeñes (52) ⚠️ | Güeñes | 1 |
| Parc de Orozko (8) ⚠️ | Orozko | 1 |
| Bois de Urduliz (2) ⚠️ | Sopela | 1 |
| Bois de Loiu (36) ⚠️ | Loiu | 1 |
| Azeta parkea ⚠️ | Portugalete | 1 |
| Forêt de Gatika (68) ⚠️ | Gatika | 1 |
| Parc de Sopela (12) ⚠️ | Sopela | 1 |
| Bois de Galdakao (4) ⚠️ | Galdakao | 1 |
| Forêt de Zeanuri (61) ⚠️ | Zeanuri | 1 |
| Parc de Bilbao (57) ⚠️ | Bilbao › Begoña | 1 |
| Bois de Bilbao (23) ⚠️ | Bilbao › Otxarkoaga-Txurdinaga | 1 |
| Parc de Lezama (3) ⚠️ | Lezama | 1 |
| Lehendakari Agirre plaza ⚠️ | Zamudio | 1 |
| Parc de Portugalete (14) ⚠️ | Portugalete | 1 |
| Bois de Mañaria (5) ⚠️ | Mañaria | 1 |
| Bois de Mañaria (9) ⚠️ | Mañaria | 1 |
| Aurora Abasolo Parkea ⚠️ | Durango | 1 |
| Bois de Mañaria (15) ⚠️ | Mañaria | 1 |
| Bois de Mañaria (16) ⚠️ | Mañaria | 1 |
| Erretentxu parkea ⚠️ | Durango | 1 |
| Ardantza parkea ⚠️ | Galdakao | 1 |
| Forêt de Elorrio (12) ⚠️ | Elorrio | 1 |
| Forêt de Elorrio (14) ⚠️ | Elorrio | 1 |
| Forêt de Sopela (17) ⚠️ | Sopela | 1 |
| Forêt de Sopela (21) ⚠️ | Sopela | 1 |
| Forêt de Sopela (24) ⚠️ | Sopela | 1 |
| Bois de Mañaria (40) ⚠️ | Mañaria | 1 |
| Bois de Mañaria (44) ⚠️ | Mañaria | 1 |
| Parc de Durango (10) ⚠️ | Durango | 1 |
| Bois de Galdakao (19) ⚠️ | Galdakao | 1 |
| Forêt de Atxondo (28) ⚠️ | Atxondo | 1 |
| Bois de Mañaria (50) ⚠️ | Mañaria | 1 |
| Zabalgane parkea ⚠️ | Galdakao | 1 |
| Bois de Mañaria (54) ⚠️ | Mañaria | 1 |
| Bois de Durango (4) ⚠️ | Durango | 1 |
| Bois de Izurtza (22) ⚠️ | Mañaria | 1 |
| Bois de Izurtza (27) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (39) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (43) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (45) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (47) ⚠️ | Izurtza | 1 |
| Bois de Durango (7) ⚠️ | Durango | 1 |
| Bois de Izurtza (51) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (54) ⚠️ | Izurtza | 1 |
| Bois de Durango (9) ⚠️ | Durango | 1 |
| Bois de Izurtza (57) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (58) ⚠️ | Izurtza | 1 |
| Bois de Durango (13) ⚠️ | Durango | 1 |
| Bois de Izurtza (65) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (71) ⚠️ | Izurtza | 1 |
| Bois de Izurtza (72) ⚠️ | Durango | 1 |
| Bois de Iurreta (47) ⚠️ | Iurreta | 1 |
| Bois de Durango (30) ⚠️ | Durango | 1 |
| Bois de Durango (33) ⚠️ | Durango | 1 |
| Bois de Durango (34) ⚠️ | Durango | 1 |
| Bois de Durango (35) ⚠️ | Durango | 1 |
| Bois de Durango (38) ⚠️ | Durango | 1 |
| Bois de Durango (42) ⚠️ | Durango | 1 |
| Bois de Durango (43) ⚠️ | Durango | 1 |
| Bois de Iurreta (50) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (52) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (57) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (63) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (64) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (67) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (68) ⚠️ | Iurreta | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (497) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Bois de Iurreta (79) ⚠️ | Iurreta | 1 |
| Bois de Iurreta (84) ⚠️ | Iurreta | 1 |
| Parc de Zaldibar ⚠️ | Zaldibar | 1 |
| Parc de Mungia (7) ⚠️ | Mungia | 1 |
| Forêt de Zeanuri (73) ⚠️ | Zeanuri | 1 |
| Bois de Galdames (36) ⚠️ | Galdames | 1 |
| Forêt de Otxandio (27) ⚠️ | Otxandio | 1 |
| Forêt de Arrankudiaga-Zollo (15) ⚠️ | Arrankudiaga-Zollo | 1 |
| Forêt de Orozko (39) ⚠️ | Orozko | 1 |
| Forêt de Mungia (89) ⚠️ | Mungia | 1 |
| Forêt de Gautegiz Arteaga (25) ⚠️ | Gautegiz Arteaga | 1 |
| Forêt de Zeanuri (77) ⚠️ | Zeanuri | 1 |
| Forêt de Mungia (97) ⚠️ | Mungia | 1 |
| Forêt de Ziortza-Bolibar (31) ⚠️ | Ziortza-Bolibar | 1 |
| Forêt de Etxebarria (16) ⚠️ | Etxebarria | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (501) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (503) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Galdames (70) ⚠️ | Sopuerta | 1 |
| Forêt de Karrantza Harana / Valle de Carranza (531) ⚠️ | Karrantza Harana / Valle de Carranza | 1 |
| Forêt de Trucios-Turtzioz (70) ⚠️ | Trucios-Turtzioz | 1 |
| Forêt de Sopuerta (124) ⚠️ | Sopuerta | 1 |
| Forêt de Zalla (111) ⚠️ | Zalla | 1 |
| Forêt de Lanestosa (15) ⚠️ | Lanestosa | 1 |
| Forêt de Lanestosa (16) ⚠️ | Lanestosa | 1 |
| Forêt de Zalla (113) ⚠️ | Zalla | 1 |
| Bois de Leioa (29) ⚠️ | Leioa | 1 |
| Arriena Parkea ⚠️ | Leioa | 1 |
| Bois de Sopuerta (3) ⚠️ | Sopuerta | 1 |
| Parque Uretamendi ⚠️ | Bilbao › Errekalde | 1 |
| Uribarren Parkea ⚠️ | Lekeitio | 1 |

3 713 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 6006 parc(s) hors de la fenêtre 10–125 cellules (5906 trop petit(s), 100 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 150 |
| military | 15 |
| prison | 0 |
| **Total déclaré** | **165** |
| dont dans une zone de ce territoire | 165 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Loiu | 94 |
| Sondika | 35 |
| Derio | 10 |
| Gamiz-Fika | 8 |
| Zamudio | 7 |
| Fruiz | 5 |
| Erandio | 4 |
| Mungia | 1 |
| Meñaka | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
