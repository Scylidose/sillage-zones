# Okinawa (île principale)

Pack `jp-okinawa` · version 1.1.0 · grille 200 m · Japon › Kyūshū et Okinawa

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 38 796 |
| dont restreintes (aéroport, militaire, prison) | 7 185 |
| dont sans chemin (aucune voie à moins de 60 m) | 242 |
| dont en forêt, sans chemin non plus | 3 146 |
| dont traversées par un cours d'eau, sans chemin non plus | 40 |
| Cellules retirées par le masque d'eau | 210 579 |
| Villes | 26 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 4 872 |
| Repères pratiques | 6 132 |
| Lignes de transport en commun | 273 |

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

## Villes (26)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Nago | 25 867 | 19 297 | 6 570 | 730 | **5 840** | 39 (1 %) | 395 |
| Kunigami | 48 407 | 42 305 | 6 102 | 1 528 | **4 574** | 31 (1 %) | 63 |
| Uruma | 31 680 | 28 985 | 2 695 | 167 | **2 528** | 29 (1 %) | 235 |
| Higashi | 12 411 | 9 926 | 2 485 | 1 073 | **1 412** | 11 (1 %) | 107 |
| Ōgimi | 3 595 | 1 630 | 1 965 | 0 | **1 965** | 3 (0 %) | 75 |
| Motobu | 10 763 | 9 055 | 1 708 | 0 | **1 708** | 42 (2 %) | 190 |
| Onna | 7 169 | 5 587 | 1 582 | 460 | **1 122** | 15 (1 %) | 212 |
| Nanjō | 26 351 | 24 797 | 1 554 | 6 | **1 548** | 2 (0 %) | 291 |
| Okinawa | 1 999 | 454 | 1 545 | 543 | **1 002** | 29 (3 %) | 135 |
| Itoman | 33 346 | 31 905 | 1 441 | 0 | **1 441** | 6 (0 %) | 86 |
| Naha | 2 862 | 1 583 | 1 279 | 268 | **1 011** |  | 586 |
| Nakijin | 7 473 | 6 215 | 1 258 | 0 | **1 258** | 16 (1 %) | 220 |
| Kin | 2 930 | 1 768 | 1 162 | 643 | **519** | 6 (1 %) | 70 |
| Yomitan | 18 879 | 17 784 | 1 095 | 401 | **694** | 2 (0 %) | 450 |
| Ginoza | 2 276 | 1 321 | 955 | 470 | **485** | 1 (0 %) | 26 |
| Yaese | 2 058 | 1 216 | 842 | 0 | **842** | 3 (0 %) | 105 |
| Ginowan | 961 | 346 | 615 | 172 | **443** |  | 239 |
| Urasoe | 2 604 | 1 990 | 614 | 81 | **533** | 2 (0 %) | 368 |
| Tomigusuku | 2 105 | 1 522 | 583 | 5 | **578** |  | 116 |
| Nishihara | 965 | 463 | 502 | 0 | **502** |  | 398 |
| Nakagusuku | 1 683 | 1 207 | 476 | 0 | **476** | 3 (1 %) | 165 |
| Kadena | 720 | 249 | 471 | 370 | **101** |  | 15 |
| Chatan | 1 219 | 784 | 435 | 214 | **221** |  | 55 |
| Kitanakagusuku | 437 | 74 | 363 | 54 | **309** | 1 (0 %) | 168 |
| Haebaru | 335 | 1 | 334 | 0 | **334** |  | 64 |
| Yonabaru | 280 | 115 | 165 | 0 | **165** | 1 (1 %) | 24 |

## Parcs (4872)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Kunigami (57) ⚠️ | Kunigami | 2 240 |
| Bois de Kunigami (52) ⚠️ | Kunigami | 1 801 |
| Bois de Nago (336) ⚠️ | Nago | 1 277 |
| Bois de Nago (355) ⚠️ | Nago | 1 055 |
| Bois de Motobu (169) ⚠️ | Motobu | 297 |
| Bois de Nago (356) ⚠️ | Nago | 286 |
| 山原 (2) ⚠️ | Nago | 257 |
| Bois de Ōgimi (68) ⚠️ | Ōgimi | 219 |
| Bois de Nago (337) ⚠️ | Nago | 206 |
| Bois de Nago (340) ⚠️ | Nago | 205 |
| 山原 (25) ⚠️ | Nago | 198 |
| Bois de Ōgimi (64) ⚠️ | Ōgimi | 191 |
| Bois de Ōgimi (61) ⚠️ | Ōgimi | 187 |
| Bois de Motobu (170) ⚠️ | Motobu | 179 |
| 山原 (29) ⚠️ | Nago | 178 |
| Bois de Higashi (94) ⚠️ | Higashi | 170 |
| 山原 (30) ⚠️ | Nago | 169 |
| Bois de Kunigami (51) ⚠️ | Kunigami | 167 |
| Bois de Kunigami (56) ⚠️ | Higashi | 167 |
| Bois de Nakijin (215) ⚠️ | Nakijin | 144 |
| 山原 (19) ⚠️ | Onna | 137 |
| Bois de Motobu (72) ⚠️ | Motobu | 134 |
| Bois de Higashi (100) | Higashi | 124 |
| Bois de Kunigami (55) | Kunigami | 123 |
| Bois de Ōgimi (69) | Ōgimi | 106 |
| Bois de Kunigami (54) | Kunigami | 75 |
| Bois de Ōgimi (66) | Ōgimi | 66 |
| Forêt de Nanjō (9) | Nanjō | 58 |
| Bois de Uruma (85) | Uruma | 49 |
| Bois de Uruma (104) | Uruma | 49 |
| Bois de Uruma (103) | Uruma | 48 |
| Bois de Higashi (3) | Higashi | 46 |
| Bois de Uruma (102) | Uruma | 46 |
| 山原 (18) | Onna | 41 |
| Bois de Motobu (81) | Motobu | 41 |
| 山原 (11) | Onna | 39 |
| Bois de Onna (28) | Onna | 37 |
| Bois de Yomitan (2) | Onna | 36 |
| Bois de Motobu (100) | Motobu | 35 |
| Bois de Ōgimi (67) | Ōgimi | 34 |
| 中城公園 | Nakagusuku | 33 |
| Bois de Higashi (95) | Higashi | 32 |
| Forêt de Nanjō (4) | Nanjō | 30 |
| Bois de Nakagusuku (5) | Nakagusuku | 30 |
| Bois de Higashi (91) | Higashi | 28 |
| Bois de Kunigami (53) | Kunigami | 26 |
| Bois de Uruma (94) | Uruma | 26 |
| Forêt de Nanjō (8) | Nanjō | 24 |
| Ocean Expo Park | Motobu | 24 |
| Bois de Nakagusuku (127) | Nakagusuku | 23 |
| Bois de Motobu (82) | Motobu | 22 |
| Nago Castle Site Park | Nago | 22 |
| Okinawa Comprehensive Athletic Park | Okinawa | 22 |
| Bois de Higashi (96) | Higashi | 22 |
| Bois de Onna (122) | Onna | 21 |
| Bois de Ōgimi | Ōgimi | 18 |
| Bois de Uruma (11) | Uruma | 18 |
| 山原 (22) | Nago | 18 |
| Bois de Ōgimi (65) | Ōgimi | 18 |
| 山原 (13) | Onna | 17 |
| Bois de Motobu (79) | Motobu | 17 |
| Bois de Nanjō (10) | Nanjō | 16 |
| Bois de Kitanakagusuku (48) | Kitanakagusuku | 16 |
| Bois de Higashi (98) | Higashi | 16 |
| Parc de Yomitan (9) | Yomitan | 15 |
| Bois de Nakagusuku (7) | Nakagusuku | 15 |
| Bois de Nago (295) | Nago | 15 |
| Bois de Motobu (141) | Motobu | 15 |
| Bois de Nago (339) | Nago | 15 |
| 山原 (31) | Ginoza | 15 |
| Bois de Motobu (183) | Motobu | 15 |
| Heiwakinen Memorial Park | Itoman | 14 |
| Bois de Itoman (2) | Itoman | 14 |
| Bois de Uruma (23) | Uruma | 14 |
| Bois de Nanjō (64) | Nanjō | 14 |
| Urasoe Park | Urasoe | 14 |
| Bois de Kunigami (24) | Kunigami | 13 |
| Bois de Nishihara (14) | Nishihara | 13 |
| 山原 (12) | Onna | 13 |
| Bois de Higashi (90) | Higashi | 13 |
| Bois de Yonabaru | Yonabaru | 12 |
| Bois de Nago (30) | Nago | 12 |
| Bois de Nanjō (35) | Nanjō | 12 |
| Bois de Nakagusuku (86) | Nakagusuku | 12 |
| Bois de Higashi (92) | Higashi | 12 |
| つつじエコパーク | Higashi | 11 |
| Bois de Okinawa (15) | Okinawa | 11 |
| 山原 (6) | Ginoza | 11 |
| Bois de Nago (12) | Nago | 10 |
| 山原 (21) | Onna | 10 |
| Bois de Motobu (80) | Motobu | 10 |
| Bois de Nago (328) | Nago | 10 |
| Bois de Ōgimi (60) | Ōgimi | 10 |
| Bois de Nago (347) | Nago | 10 |
| Bois de Nakijin ⚠️ | Nakijin | 9 |
| Koza Sports Park Facilities ⚠️ | Okinawa | 9 |
| 山原 ⚠️ | Nago | 9 |
| Bois de Yomitan (202) ⚠️ | Yomitan | 9 |
| Bois de Uruma (92) ⚠️ | Uruma | 9 |
| Bois de Motobu (173) ⚠️ | Motobu | 9 |
| Bois de Motobu (178) ⚠️ | Motobu | 9 |
| Bois de Nago (357) ⚠️ | Nago | 9 |
| Onoyama Park ⚠️ | Naha | 8 |
| Sueyoshi Park ⚠️ | Naha | 8 |
| Forêt de Nanjō (6) ⚠️ | Nanjō | 8 |
| Bois de Onna (4) ⚠️ | Onna | 8 |
| Bois de Tomigusuku (11) ⚠️ | Tomigusuku | 8 |
| Forêt de Nago (19) ⚠️ | Nago | 8 |
| Bois de Kin (27) ⚠️ | Kin | 8 |
| Bois de Onna (47) ⚠️ | Onna | 8 |
| Bois de Motobu (116) ⚠️ | Motobu | 8 |
| Bois de Nakijin (200) ⚠️ | Nakijin | 8 |
| Bois de Nakijin (211) ⚠️ | Nakijin | 8 |
| Bois de Kunigami (28) ⚠️ | Kunigami | 7 |
| Bois de Ōgimi (38) ⚠️ | Ōgimi | 7 |
| Bois de Nago (123) ⚠️ | Nago | 7 |
| 黄金森公園 ⚠️ | Haebaru | 7 |
| Bois de Yaese (5) ⚠️ | Yaese | 7 |
| Heiwasozo-no-mori Park ⚠️ | Itoman | 7 |
| ブセナ海中公園 ⚠️ | Nago | 7 |
| Parc de Uruma (51) ⚠️ | Uruma | 7 |
| Bois de Nago (243) ⚠️ | Nago | 7 |
| 山原 (9) ⚠️ | Kin | 7 |
| Bois de Nakagusuku (29) ⚠️ | Nakagusuku | 7 |
| Bois de Nanjō (103) ⚠️ | Nanjō | 7 |
| Bois de Nago (321) ⚠️ | Nago | 7 |
| Bois de Motobu (120) ⚠️ | Motobu | 7 |
| 山原 (23) ⚠️ | Kin | 7 |
| 山原 (24) ⚠️ | Motobu | 7 |
| Bois de Higashi (87) ⚠️ | Higashi | 7 |
| 21st Century Forest Park ⚠️ | Nago | 7 |
| Bois de Nago (345) ⚠️ | Nago | 7 |
| Bois de Nakijin (199) ⚠️ | Nakijin | 7 |
| Bois de Nakijin (208) ⚠️ | Nakijin | 7 |
| Bois de Nakijin (209) ⚠️ | Nakijin | 7 |
| Bois de Motobu (177) ⚠️ | Motobu | 7 |
| Bois de Uruma (95) ⚠️ | Uruma | 7 |
| Bois de Motobu (181) ⚠️ | Motobu | 7 |
| Bois de Nakijin (8) ⚠️ | Nakijin | 6 |
| Bois de Tomigusuku (4) ⚠️ | Tomigusuku | 6 |
| Bois de Kunigami (26) ⚠️ | Kunigami | 6 |
| Bois de Kunigami (37) ⚠️ | Kunigami | 6 |
| 国頭村森林公園 ⚠️ | Kunigami | 6 |
| Toyosaki Seaside Park ⚠️ | Tomigusuku | 6 |
| Bois de Nanjō (11) ⚠️ | Nanjō | 6 |
| Bois de Nishihara (15) ⚠️ | Nishihara | 6 |
| 山原 (14) ⚠️ | Onna | 6 |
| 山原 (17) ⚠️ | Onna | 6 |
| Bois de Onna (40) ⚠️ | Onna | 6 |
| Bois de Motobu (73) ⚠️ | Motobu | 6 |
| Bois de Motobu (97) ⚠️ | Motobu | 6 |
| Bois de Motobu (111) ⚠️ | Motobu | 6 |
| Bois de Nago (288) ⚠️ | Nago | 6 |
| Bois de Nago (313) ⚠️ | Nago | 6 |
| Bois de Nakagusuku (69) ⚠️ | Nakagusuku | 6 |
| Bois de Nanjō (189) ⚠️ | Nanjō | 6 |
| Bois de Motobu (168) ⚠️ | Motobu | 6 |
| Ginowan Seaside Park ⚠️ | Ginowan | 6 |
| Bois de Higashi (97) ⚠️ | Higashi | 6 |
| Bois de Nakijin (203) ⚠️ | Nakijin | 6 |
| Bois de Nakijin (206) ⚠️ | Nakijin | 6 |
| Bois de Nakijin (2) ⚠️ | Nakijin | 5 |
| ANA SPORTS PARK Urasoe (Urasoe Sports Park) ⚠️ | Urasoe | 5 |
| Shurijo Castle Park ⚠️ | Naha | 5 |
| Bois de Ōgimi (13) ⚠️ | Ōgimi | 5 |
| Bois de Ōgimi (34) ⚠️ | Ōgimi | 5 |
| Bois de Nago (44) ⚠️ | Nago | 5 |
| Bois de Nago (55) ⚠️ | Nago | 5 |
| Bois de Uruma (3) ⚠️ | Uruma | 5 |
| Kochinda Athletics Park ⚠️ | Yaese | 5 |
| Akama Sports Park ⚠️ | Onna | 5 |
| Forêt de Nanjō ⚠️ | Nanjō | 5 |
| Bois de Yomitan (3) ⚠️ | Yomitan | 5 |
| Bois de Yomitan (10) ⚠️ | Yomitan | 5 |
| Bois de Nishihara (191) ⚠️ | Nishihara | 5 |
| Bois de Uruma (25) ⚠️ | Uruma | 5 |
| Bois de Uruma (32) ⚠️ | Uruma | 5 |
| Bois de Uruma (81) ⚠️ | Uruma | 5 |
| Lower Plaza Green Square ⚠️ | Okinawa | 5 |
| 山原 (3) ⚠️ | Ginoza | 5 |
| 山原 (15) ⚠️ | Onna | 5 |
| 山原 (16) ⚠️ | Onna | 5 |
| Bois de Onna (49) ⚠️ | Onna | 5 |
| Bois de Onna (50) ⚠️ | Onna | 5 |
| Bois de Onna (54) ⚠️ | Onna | 5 |
| Bois de Nakagusuku (51) ⚠️ | Kitanakagusuku | 5 |
| Bois de Motobu (104) ⚠️ | Motobu | 5 |
| Bois de Nanjō (47) ⚠️ | Nanjō | 5 |
| Bois de Nanjō (67) ⚠️ | Nanjō | 5 |
| Bois de Nanjō (98) ⚠️ | Nanjō | 5 |
| Bois de Nago (303) ⚠️ | Nago | 5 |
| Bois de Nago (314) ⚠️ | Nago | 5 |
| Bois de Kitanakagusuku (8) ⚠️ | Kitanakagusuku | 5 |
| Bois de Kitanakagusuku (44) ⚠️ | Kitanakagusuku | 5 |
| Bois de Nanjō (215) ⚠️ | Nanjō | 5 |
| Bois de Nanjō (265) ⚠️ | Nanjō | 5 |
| Bois de Onna (88) ⚠️ | Onna | 5 |
| Chatan Park ⚠️ | Chatan | 5 |
| Kuina Eco-Sports Recreation Park ⚠️ | Kunigami | 5 |
| 具志川総合運動公園 ⚠️ | Uruma | 5 |
| Bois de Nago (344) ⚠️ | Nago | 5 |
| Bois de Motobu (176) ⚠️ | Motobu | 5 |
| Bois de Ōgimi (70) ⚠️ | Ōgimi | 5 |
| Bois de Nakijin (7) ⚠️ | Nakijin | 4 |
| Bois de Kitanakagusuku (4) ⚠️ | Kitanakagusuku | 4 |
| 屋良城跡公園 ⚠️ | Kadena | 4 |
| Bois de Naha (8) ⚠️ | Naha | 4 |
| Bois de Higashi (57) ⚠️ | Higashi | 4 |
| Bois de Ōgimi (37) ⚠️ | Ōgimi | 4 |
| Parc de Nakijin ⚠️ | Nakijin | 4 |
| Nishizaki Athletics Park ⚠️ | Itoman | 4 |
| Tomigusuku Comprehensive Park ⚠️ | Tomigusuku | 4 |
| Bois de Nanjō (4) ⚠️ | Yaese | 4 |
| Bois de Onna (8) ⚠️ | Onna | 4 |
| Bois de Tomigusuku (13) ⚠️ | Tomigusuku | 4 |
| Bois de Haebaru (29) ⚠️ | Haebaru | 4 |
| Bois de Tomigusuku (67) ⚠️ | Tomigusuku | 4 |
| Bois de Nishihara (155) ⚠️ | Nishihara | 4 |
| Bois de Uruma (27) ⚠️ | Uruma | 4 |
| Bois de Yomitan (108) ⚠️ | Yomitan | 4 |
| 山原 (20) ⚠️ | Onna | 4 |
| Bois de Onna (35) ⚠️ | Onna | 4 |
| Bois de Onna (39) ⚠️ | Onna | 4 |
| Bois de Onna (55) ⚠️ | Onna | 4 |
| Bois de Motobu (76) ⚠️ | Motobu | 4 |
| Bois de Motobu (84) ⚠️ | Motobu | 4 |
| Bois de Nanjō (65) ⚠️ | Nanjō | 4 |
| Bois de Nanjō (83) ⚠️ | Nanjō | 4 |
| Bois de Nanjō (111) ⚠️ | Nanjō | 4 |
| Bois de Nago (275) ⚠️ | Nago | 4 |
| Bois de Nago (296) ⚠️ | Nago | 4 |
| Bois de Nago (297) ⚠️ | Nago | 4 |
| Bois de Nago (305) ⚠️ | Nago | 4 |
| Bois de Nago (312) ⚠️ | Nago | 4 |
| Bois de Motobu (124) ⚠️ | Motobu | 4 |
| Bois de Onna (62) ⚠️ | Onna | 4 |
| Bois de Kitanakagusuku (47) ⚠️ | Kitanakagusuku | 4 |
| Bois de Nakijin (196) ⚠️ | Nakijin | 4 |
| Bois de Ginoza (17) ⚠️ | Ginoza | 4 |
| Bois de Nanjō (252) ⚠️ | Nanjō | 4 |
| Bois de Higashi (93) ⚠️ | Higashi | 4 |
| Bois de Nago (350) ⚠️ | Nago | 4 |
| Bois de Nago (353) ⚠️ | Nago | 4 |
| Bois de Nakijin (207) ⚠️ | Nakijin | 4 |
| Bois de Nakijin (210) ⚠️ | Nakijin | 4 |
| Bois de Motobu (182) ⚠️ | Motobu | 4 |
| Bois de Nishihara (280) ⚠️ | Nishihara | 4 |
| Manko Park (Kohagura Side) ⚠️ | Naha | 3 |
| Bois de Kitanakagusuku ⚠️ | Kitanakagusuku | 3 |
| Shintoshin Park ⚠️ | Naha | 3 |
| Bois de Nanjō ⚠️ | Nanjō | 3 |
| Bois de Ginoza (5) ⚠️ | Ginoza | 3 |
| Bois de Urasoe (26) ⚠️ | Urasoe | 3 |
| Bois de Naha (7) ⚠️ | Naha | 3 |
| Bois de Haebaru (8) ⚠️ | Haebaru | 3 |
| Bois de Haebaru (13) ⚠️ | Haebaru | 3 |
| Bois de Ginoza (9) ⚠️ | Ginoza | 3 |
| Bois de Nago (68) ⚠️ | Nago | 3 |
| Bois de Nago (175) ⚠️ | Nago | 3 |
| Bois de Nago (177) ⚠️ | Nago | 3 |
| 今帰仁村総合運動公園 ⚠️ | Nakijin | 3 |
| Bois de Nakijin (20) ⚠️ | Nakijin | 3 |
| Yonashiro Comprehensive Park & Track Field ⚠️ | Uruma | 3 |
| Manko Park (Kyohara Side) ⚠️ | Naha | 3 |
| Nishihara Marine Park ⚠️ | Nishihara | 3 |
| 新都心公園 (3) ⚠️ | Naha | 3 |
| Igei Seaside Park ⚠️ | Kin | 3 |
| Yoshinoura Park ⚠️ | Nakagusuku | 3 |
| Forêt de Nago (5) ⚠️ | Nago | 3 |
| Forêt de Nanjō (7) ⚠️ | Nanjō | 3 |
| Bois de Uruma (5) ⚠️ | Uruma | 3 |
| Bois de Itoman (6) ⚠️ | Itoman | 3 |
| Bois de Nanjō (18) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (19) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (20) ⚠️ | Nanjō | 3 |
| Bois de Uruma (10) ⚠️ | Uruma | 3 |
| Bois de Nishihara (133) ⚠️ | Nishihara | 3 |
| Bois de Uruma (22) ⚠️ | Uruma | 3 |
| Bois de Uruma (29) ⚠️ | Uruma | 3 |
| Bois de Uruma (73) ⚠️ | Uruma | 3 |
| Bois de Uruma (82) ⚠️ | Uruma | 3 |
| Bois de Nago (246) ⚠️ | Nago | 3 |
| Bois de Kin (7) ⚠️ | Kin | 3 |
| Bois de Yomitan (34) ⚠️ | Yomitan | 3 |
| Bois de Yomitan (144) ⚠️ | Yomitan | 3 |
| Bois de Kin (32) ⚠️ | Kin | 3 |
| Bois de Onna (32) ⚠️ | Onna | 3 |
| Bois de Onna (42) ⚠️ | Onna | 3 |
| Bois de Onna (46) ⚠️ | Onna | 3 |
| 座喜味城跡公園 ⚠️ | Yomitan | 3 |
| Bois de Nakagusuku (53) ⚠️ | Nakagusuku | 3 |
| Bois de Nago (261) ⚠️ | Nago | 3 |
| Bois de Motobu (90) ⚠️ | Motobu | 3 |
| Bois de Motobu (117) ⚠️ | Motobu | 3 |
| Bois de Nanjō (66) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (84) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (101) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (156) ⚠️ | Nanjō | 3 |
| Bois de Nago (287) ⚠️ | Nago | 3 |
| Bois de Nago (294) ⚠️ | Nago | 3 |
| Bois de Nago (301) ⚠️ | Nago | 3 |
| Bois de Nago (306) ⚠️ | Nago | 3 |
| Bois de Nago (307) ⚠️ | Nago | 3 |
| Bois de Nago (309) ⚠️ | Nago | 3 |
| 山原 (26) ⚠️ | Motobu | 3 |
| Bois de Nakagusuku (120) ⚠️ | Nakagusuku | 3 |
| Bois de Nakagusuku (123) ⚠️ | Nakagusuku | 3 |
| Bois de Tomigusuku (72) ⚠️ | Tomigusuku | 3 |
| Bois de Kitanakagusuku (9) ⚠️ | Kitanakagusuku | 3 |
| Bois de Kitanakagusuku (40) ⚠️ | Kitanakagusuku | 3 |
| Bois de Kitanakagusuku (60) ⚠️ | Kitanakagusuku | 3 |
| Bois de Kitanakagusuku (67) ⚠️ | Kitanakagusuku | 3 |
| Bois de Kitanakagusuku (103) ⚠️ | Kitanakagusuku | 3 |
| Bois de Nago (326) ⚠️ | Nago | 3 |
| Bois de Nago (327) ⚠️ | Nago | 3 |
| Bois de Nanjō (176) ⚠️ | Nanjō | 3 |
| Bois de Nanjō (247) ⚠️ | Nanjō | 3 |
| Bois de Higashi (75) ⚠️ | Higashi | 3 |
| Bois de Onna (80) ⚠️ | Onna | 3 |
| Bois de Urasoe (250) ⚠️ | Urasoe | 3 |
| Bois de Nago (338) ⚠️ | Nago | 3 |
| Bois de Nago (349) ⚠️ | Nago | 3 |
| Bois de Nago (354) ⚠️ | Nago | 3 |
| Bois de Nakijin (213) ⚠️ | Nakijin | 3 |
| 喜屋武マーブ公園 ⚠️ | Uruma | 3 |
| Bois de Uruma (98) ⚠️ | Uruma | 3 |
| Bois de Uruma (100) ⚠️ | Uruma | 3 |
| Matsuyama Park ⚠️ | Naha | 2 |
| Forêt de Nishihara ⚠️ | Nishihara | 2 |
| Shikinaen Royal Garden ⚠️ | Naha | 2 |
| Bois de Onna ⚠️ | Onna | 2 |
| 冨祖崎公園 ⚠️ | Nanjō | 2 |
| Bois de Ginoza ⚠️ | Ginoza | 2 |
| Bois de Urasoe (14) ⚠️ | Urasoe | 2 |
| Bois de Urasoe (18) ⚠️ | Urasoe | 2 |
| Bois de Urasoe (27) ⚠️ | Urasoe | 2 |
| Bois de Urasoe (37) ⚠️ | Urasoe | 2 |
| Bois de Urasoe (57) ⚠️ | Urasoe | 2 |
| Bois de Tomigusuku (5) ⚠️ | Tomigusuku | 2 |
| Bois de Kitanakagusuku (5) ⚠️ | Kitanakagusuku | 2 |
| Bois de Kunigami (8) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (13) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (17) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (25) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (27) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (29) ⚠️ | Kunigami | 2 |
| Bois de Kunigami (31) ⚠️ | Kunigami | 2 |
| Bois de Higashi (10) ⚠️ | Higashi | 2 |
| Bois de Kunigami (34) ⚠️ | Kunigami | 2 |
| Bois de Ōgimi (8) ⚠️ | Ōgimi | 2 |
| Bois de Ōgimi (21) ⚠️ | Ōgimi | 2 |
| 鏡地シナマー 公園 ⚠️ | Kunigami | 2 |
| Bois de Ōgimi (49) ⚠️ | Ōgimi | 2 |
| Bois de Nago (36) ⚠️ | Nago | 2 |
| Bois de Nago (58) ⚠️ | Nago | 2 |
| Bois de Nago (217) ⚠️ | Nago | 2 |
| Bois de Nakijin (75) ⚠️ | Nakijin | 2 |
| Bois de Nakijin (111) ⚠️ | Nakijin | 2 |
| Bois de Nakijin (138) ⚠️ | Nakijin | 2 |
| Bois de Motobu (18) ⚠️ | Motobu | 2 |
| Iso Park ⚠️ | Urasoe | 2 |
| 浦添ふ頭南緑地 ⚠️ | Urasoe | 2 |
| Forêt de Yomitan ⚠️ | Yomitan | 2 |
| Forêt de Yomitan (2) ⚠️ | Yomitan | 2 |
| Oishi Park ⚠️ | Naha | 2 |
| Agarizaki Park ⚠️ | Nishihara | 2 |
| 兼久海浜公園 ⚠️ | Kadena | 2 |
| Kaiho Park ⚠️ | Okinawa | 2 |
| Bois de Yaese (3) ⚠️ | Yaese | 2 |
| Bois de Yaese (8) ⚠️ | Yaese | 2 |
| Bois de Yaese (22) ⚠️ | Yaese | 2 |
| Bois de Yaese (30) ⚠️ | Yaese | 2 |
| Bois de Yaese (73) ⚠️ | Yaese | 2 |
| 明道公園 ⚠️ | Okinawa | 2 |
| 安慶名中央公園 ⚠️ | Uruma | 2 |
| 沖縄県夢咲公園 ⚠️ | Okinawa | 2 |
| 石川公園 ⚠️ | Uruma | 2 |
| Parc de Uruma (17) ⚠️ | Uruma | 2 |
| 野鳥の森自然公園 ⚠️ | Uruma | 2 |
| 石川青少年の家 ⚠️ | Uruma | 2 |
| Forêt de Nanjō (3) ⚠️ | Nanjō | 2 |
| Forêt de Nanjō (5) ⚠️ | Nanjō | 2 |
| Forêt de Uruma (6) ⚠️ | Uruma | 2 |
| 南浜公園 (2) ⚠️ | Itoman | 2 |
| Shinkai Children's Park ⚠️ | Nanjō | 2 |
| Bois de Yomitan ⚠️ | Yomitan | 2 |
| Bois de Onna (6) ⚠️ | Onna | 2 |
| Bois de Yomitan (6) ⚠️ | Yomitan | 2 |
| Bois de Yomitan (9) ⚠️ | Yomitan | 2 |
| Bois de Onna (26) ⚠️ | Onna | 2 |
| Ozato uchibaru park ⚠️ | Nanjō | 2 |
| Bois de Tomigusuku (30) ⚠️ | Tomigusuku | 2 |
| Bois de Ginowan (5) ⚠️ | Ginowan | 2 |
| Bois de Nishihara (13) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (17) ⚠️ | Nishihara | 2 |
| Bois de Haebaru (28) ⚠️ | Haebaru | 2 |
| Bois de Nishihara (20) ⚠️ | Nishihara | 2 |
| Bois de Ginowan (7) ⚠️ | Ginowan | 2 |
| Bois de Nishihara (32) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (123) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (132) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (202) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (208) ⚠️ | Nishihara | 2 |
| Bois de Nishihara (246) ⚠️ | Nishihara | 2 |
| Bois de Uruma (21) ⚠️ | Uruma | 2 |
| Bois de Uruma (31) ⚠️ | Uruma | 2 |
| Bois de Uruma (34) ⚠️ | Uruma | 2 |
| Kadena Sports Park ⚠️ | Kadena | 2 |
| 森川公園 ⚠️ | Ginowan | 2 |
| Bois de Ginowan (82) ⚠️ | Ginowan | 2 |
| Bois de Uruma (52) ⚠️ | Uruma | 2 |
| Bois de Uruma (59) ⚠️ | Uruma | 2 |
| Bois de Nago (244) ⚠️ | Nago | 2 |
| Forêt de Nago (11) ⚠️ | Nago | 2 |
| Lower Plaza Green Square Event Park ⚠️ | Okinawa | 2 |
| Bois de Chatan (14) ⚠️ | Chatan | 2 |
| 山原 (10) ⚠️ | Kin | 2 |
| Bois de Kin (26) ⚠️ | Kin | 2 |
| Bois de Kin (28) ⚠️ | Kin | 2 |
| Bois de Yomitan (185) ⚠️ | Yomitan | 2 |
| Bois de Onna (58) ⚠️ | Onna | 2 |
| Bois de Nago (252) ⚠️ | Nago | 2 |
| Bois de Nago (253) ⚠️ | Nago | 2 |
| Bois de Nago (254) ⚠️ | Nago | 2 |
| Bois de Motobu (83) ⚠️ | Motobu | 2 |
| Bois de Motobu (103) ⚠️ | Motobu | 2 |
| Bois de Motobu (114) ⚠️ | Motobu | 2 |
| Bois de Nanjō (40) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (72) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (76) ⚠️ | Nanjō | 2 |
| Bois de Nago (281) ⚠️ | Nago | 2 |
| Bois de Nago (285) ⚠️ | Nago | 2 |
| Bois de Nago (304) ⚠️ | Nago | 2 |
| Bois de Motobu (133) ⚠️ | Motobu | 2 |
| Bois de Nanjō (162) ⚠️ | Yaese | 2 |
| Bois de Nakagusuku (97) ⚠️ | Nakagusuku | 2 |
| Bois de Kitanakagusuku (10) ⚠️ | Kitanakagusuku | 2 |
| Bois de Kitanakagusuku (17) ⚠️ | Kitanakagusuku | 2 |
| Bois de Kitanakagusuku (79) ⚠️ | Kitanakagusuku | 2 |
| Bois de Nanjō (175) ⚠️ | Nanjō | 2 |
| Bois de Kitanakagusuku (86) ⚠️ | Kitanakagusuku | 2 |
| Bois de Kitanakagusuku (87) ⚠️ | Kitanakagusuku | 2 |
| Bois de Kitanakagusuku (109) ⚠️ | Kitanakagusuku | 2 |
| Bois de Nago (325) ⚠️ | Nago | 2 |
| Bois de Ginoza (16) ⚠️ | Ginoza | 2 |
| Bois de Nanjō (177) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (195) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (200) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (205) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (206) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (211) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (227) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (236) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (263) ⚠️ | Nanjō | 2 |
| Bois de Nanjō (268) ⚠️ | Nanjō | 2 |
| Bois de Higashi (76) ⚠️ | Higashi | 2 |
| Bois de Onna (89) ⚠️ | Onna | 2 |
| Bois de Higashi (88) ⚠️ | Higashi | 2 |
| Bois de Ōgimi (63) ⚠️ | Ōgimi | 2 |
| Bois de Nago (342) ⚠️ | Nago | 2 |
| Bois de Nago (352) ⚠️ | Nago | 2 |
| Bois de Nakijin (204) ⚠️ | Nakijin | 2 |
| Bois de Motobu (172) ⚠️ | Motobu | 2 |
| Bois de Motobu (180) ⚠️ | Motobu | 2 |
| 海軍壕公園 ⚠️ | Naha | 2 |
| Bois de Nakijin (216) ⚠️ | Nakijin | 2 |
| WOODS ⚠️ | Kin | 2 |
| Bois de Uruma (96) ⚠️ | Uruma | 2 |
| Bois de Onna (123) ⚠️ | Onna | 2 |
| Wakasa Seaside Park ⚠️ | Naha | 1 |
| Bois de Kin ⚠️ | Kin | 1 |
| Bois de Naha ⚠️ | Naha | 1 |
| Bois de Haebaru ⚠️ | Haebaru | 1 |
| Bois de Okinawa ⚠️ | Okinawa | 1 |
| Moriguchi Park ⚠️ | Naha | 1 |
| Akamine Park ⚠️ | Naha | 1 |
| Tabaru Park ⚠️ | Naha | 1 |
| Kakazu Heights Park ⚠️ | Ginowan | 1 |
| Yogi Park ⚠️ | Naha | 1 |
| Oroku Gajumaru Park ⚠️ | Naha | 1 |
| Umi-no-furusato Park ⚠️ | Itoman | 1 |
| 伊佐児童公園 ⚠️ | Ginowan | 1 |
| 宇加地近隣公園 ⚠️ | Onna | 1 |
| Uchima-nishi Park ⚠️ | Urasoe | 1 |
| Araha Park ⚠️ | Chatan | 1 |
| Bois de Nakijin (3) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (5) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (6) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (10) ⚠️ | Nakijin | 1 |
| Forêt de Motobu ⚠️ | Motobu | 1 |
| Bois de Motobu (7) ⚠️ | Motobu | 1 |
| Bois de Kitanakagusuku (3) ⚠️ | Kitanakagusuku | 1 |
| 桑江公園 ⚠️ | Chatan | 1 |
| Bois de Onna (2) ⚠️ | Onna | 1 |
| Bois de Urasoe (2) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (9) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (10) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (11) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (12) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (13) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (20) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (35) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (36) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (38) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (45) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (50) ⚠️ | Urasoe | 1 |
| Bois de Naha (9) ⚠️ | Naha | 1 |
| Forêt de Naha (6) ⚠️ | Naha | 1 |
| Bois de Naha (12) ⚠️ | Naha | 1 |
| Bois de Naha (13) ⚠️ | Naha | 1 |
| Bois de Naha (14) ⚠️ | Naha | 1 |
| Bois de Naha (15) ⚠️ | Naha | 1 |
| Bois de Naha (16) ⚠️ | Naha | 1 |
| Bois de Naha (19) ⚠️ | Naha | 1 |
| Bois de Yonabaru (2) ⚠️ | Yonabaru | 1 |
| Bois de Haebaru (10) ⚠️ | Haebaru | 1 |
| Bois de Tomigusuku (3) ⚠️ | Tomigusuku | 1 |
| Naminoue Umisora Park ⚠️ | Naha | 1 |
| Bois de Tomigusuku (6) ⚠️ | Tomigusuku | 1 |
| Bois de Kunigami (9) ⚠️ | Kunigami | 1 |
| Bois de Kunigami (16) ⚠️ | Kunigami | 1 |
| Bois de Kunigami (23) ⚠️ | Kunigami | 1 |
| Bois de Higashi (7) ⚠️ | Higashi | 1 |
| Bois de Higashi (8) ⚠️ | Higashi | 1 |
| Bois de Higashi (17) ⚠️ | Higashi | 1 |
| Bois de Higashi (22) ⚠️ | Higashi | 1 |
| Bois de Higashi (27) ⚠️ | Higashi | 1 |
| Bois de Higashi (28) ⚠️ | Higashi | 1 |
| Bois de Ōgimi (5) ⚠️ | Ōgimi | 1 |
| Bois de Ōgimi (6) ⚠️ | Ōgimi | 1 |
| Bois de Ōgimi (7) ⚠️ | Ōgimi | 1 |
| Bois de Higashi (44) ⚠️ | Higashi | 1 |
| Bois de Higashi (47) ⚠️ | Higashi | 1 |
| Bois de Higashi (49) ⚠️ | Higashi | 1 |
| Bois de Higashi (51) ⚠️ | Higashi | 1 |
| Bois de Ōgimi (12) ⚠️ | Ōgimi | 1 |
| Bois de Ōgimi (24) ⚠️ | Ōgimi | 1 |
| Bois de Kunigami (41) ⚠️ | Kunigami | 1 |
| Bois de Ōgimi (40) ⚠️ | Ōgimi | 1 |
| Bois de Ginoza (10) ⚠️ | Ginoza | 1 |
| Bois de Ōgimi (46) ⚠️ | Ōgimi | 1 |
| Bois de Ōgimi (47) ⚠️ | Ōgimi | 1 |
| Bois de Ōgimi (48) ⚠️ | Ōgimi | 1 |
| Yui-no-hama Park ⚠️ | Ōgimi | 1 |
| Bois de Kunigami (45) ⚠️ | Kunigami | 1 |
| さくらの園 ⚠️ | Nago | 1 |
| Bois de Uruma (2) ⚠️ | Uruma | 1 |
| Bois de Higashi (66) ⚠️ | Higashi | 1 |
| Bois de Higashi (67) ⚠️ | Higashi | 1 |
| Bois de Higashi (68) ⚠️ | Higashi | 1 |
| Bois de Kunigami (47) ⚠️ | Kunigami | 1 |
| Bois de Nago (16) ⚠️ | Nago | 1 |
| Bois de Nago (26) ⚠️ | Nago | 1 |
| Bois de Nago (28) ⚠️ | Nago | 1 |
| Bois de Nago (34) ⚠️ | Nago | 1 |
| Bois de Nago (37) ⚠️ | Nago | 1 |
| Bois de Nago (39) ⚠️ | Nago | 1 |
| Bois de Nago (45) ⚠️ | Nago | 1 |
| Bois de Nago (53) ⚠️ | Nago | 1 |
| Bois de Nago (63) ⚠️ | Nago | 1 |
| Bois de Nago (64) ⚠️ | Nago | 1 |
| Bois de Nago (65) ⚠️ | Nago | 1 |
| 宇茂佐の森公園 ⚠️ | Nago | 1 |
| Bois de Nago (71) ⚠️ | Nago | 1 |
| Bois de Nago (73) ⚠️ | Nago | 1 |
| Bois de Nago (80) ⚠️ | Nago | 1 |
| Bois de Nago (91) ⚠️ | Nago | 1 |
| Bois de Nago (92) ⚠️ | Nago | 1 |
| Bois de Nago (95) ⚠️ | Nago | 1 |
| Bois de Nago (100) ⚠️ | Nago | 1 |
| Bois de Nago (109) ⚠️ | Nago | 1 |
| Bois de Nago (110) ⚠️ | Nago | 1 |
| Bois de Nago (111) ⚠️ | Nago | 1 |
| Bois de Nago (120) ⚠️ | Nago | 1 |
| Bois de Nago (127) ⚠️ | Nago | 1 |
| Bois de Nago (129) ⚠️ | Nago | 1 |
| Bois de Nago (147) ⚠️ | Nago | 1 |
| Bois de Nago (155) ⚠️ | Nago | 1 |
| Bois de Nago (166) ⚠️ | Nago | 1 |
| Tancha Park (2) ⚠️ | Motobu | 1 |
| Bois de Nago (171) ⚠️ | Nago | 1 |
| Bois de Nago (173) ⚠️ | Nago | 1 |
| Bois de Nago (180) ⚠️ | Nago | 1 |
| Bois de Nago (200) ⚠️ | Nago | 1 |
| Bois de Nago (202) ⚠️ | Nago | 1 |
| Bois de Nago (205) ⚠️ | Nago | 1 |
| Bois de Nago (206) ⚠️ | Nago | 1 |
| Bois de Nago (207) ⚠️ | Nago | 1 |
| Bois de Nago (219) ⚠️ | Nago | 1 |
| Bois de Nakijin (18) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (24) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (25) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (27) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (28) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (38) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (62) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (65) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (66) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (69) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (70) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (74) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (83) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (94) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (101) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (102) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (103) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (118) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (119) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (121) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (122) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (124) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (125) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (153) ⚠️ | Nakijin | 1 |
| Bois de Motobu (15) ⚠️ | Motobu | 1 |
| Bois de Motobu (21) ⚠️ | Motobu | 1 |
| Bois de Motobu (22) ⚠️ | Motobu | 1 |
| Bois de Motobu (34) ⚠️ | Motobu | 1 |
| Bois de Motobu (35) ⚠️ | Motobu | 1 |
| Bois de Motobu (41) ⚠️ | Motobu | 1 |
| Bois de Motobu (42) ⚠️ | Motobu | 1 |
| Bois de Motobu (48) ⚠️ | Motobu | 1 |
| Bois de Motobu (51) ⚠️ | Motobu | 1 |
| Parc de Kin ⚠️ | Kin | 1 |
| Bois de Ginoza (12) ⚠️ | Ginoza | 1 |
| Bois de Motobu (65) ⚠️ | Motobu | 1 |
| Henza-nishi Park ⚠️ | Uruma | 1 |
| 為又公園 ⚠️ | Nago | 1 |
| 西崎親水公園 ⚠️ | Itoman | 1 |
| 南近隣公園 ⚠️ | Itoman | 1 |
| Unten Port Ryokuchi Park ⚠️ | Nakijin | 1 |
| Kin Sports Park ⚠️ | Kin | 1 |
| Shinkai Park ⚠️ | Nanjō | 1 |
| Parc de Nago ⚠️ | Nago | 1 |
| Toyosaki Niji Park ⚠️ | Tomigusuku | 1 |
| Bois de Naha (27) ⚠️ | Naha | 1 |
| 美浜第四公園 ⚠️ | Chatan | 1 |
| Bois de Urasoe (62) ⚠️ | Urasoe | 1 |
| Parc de Naha (10) ⚠️ | Naha | 1 |
| Chuo Park ⚠️ | Naha | 1 |
| Ategawa Park ⚠️ | Naha | 1 |
| Parc de Itoman (8) ⚠️ | Itoman | 1 |
| 上之屋フレンドパーク ⚠️ | Naha | 1 |
| 西崎親水公園 (2) ⚠️ | Itoman | 1 |
| 南上原糸蒲公園 ⚠️ | Nakagusuku | 1 |
| Yonakohama Park ⚠️ | Yonabaru | 1 |
| Dolphin Park ⚠️ | Nishihara | 1 |
| 新港埠頭北緑地 (2) ⚠️ | Naha | 1 |
| Sunabe Baba Park ⚠️ | Chatan | 1 |
| Takamaehara Park ⚠️ | Naha | 1 |
| Seseragi Park ⚠️ | Tomigusuku | 1 |
| 新都心公園 (2) ⚠️ | Naha | 1 |
| 新都心公園 (4) ⚠️ | Naha | 1 |
| Makabi-minami Park ⚠️ | Naha | 1 |
| Gushichan Castle Site ⚠️ | Yaese | 1 |
| Bois de Yaese (4) ⚠️ | Yaese | 1 |
| Bois de Yaese (7) ⚠️ | Yaese | 1 |
| 具志頭運動公園 ⚠️ | Yaese | 1 |
| Gushikami Athletic Park ⚠️ | Yaese | 1 |
| Bois de Yaese (10) ⚠️ | Yaese | 1 |
| 八重瀬公園 ⚠️ | Yaese | 1 |
| 黒潮公園 ⚠️ | Okinawa | 1 |
| Kamisedo north park ⚠️ | Chatan | 1 |
| Bois de Yaese (13) ⚠️ | Yaese | 1 |
| Bois de Yaese (16) ⚠️ | Yaese | 1 |
| Bois de Itoman (3) ⚠️ | Itoman | 1 |
| Bois de Yaese (24) ⚠️ | Yaese | 1 |
| Nanji Park (Gusuku Road Park) ⚠️ | Nanjō | 1 |
| Bois de Yaese (29) ⚠️ | Yaese | 1 |
| Bois de Yaese (32) ⚠️ | Yaese | 1 |
| Bois de Yaese (50) ⚠️ | Yaese | 1 |
| Bois de Yaese (52) ⚠️ | Yaese | 1 |
| Bois de Yaese (56) ⚠️ | Yaese | 1 |
| Bois de Yaese (61) ⚠️ | Yaese | 1 |
| Bois de Yaese (62) ⚠️ | Yaese | 1 |
| Bois de Yaese (72) ⚠️ | Yaese | 1 |
| Bois de Yaese (78) ⚠️ | Yaese | 1 |
| Iha Park ⚠️ | Uruma | 1 |
| 松本交通公園 ⚠️ | Okinawa | 1 |
| 松本都市緑地 ⚠️ | Okinawa | 1 |
| 西原第一公園 ⚠️ | Uruma | 1 |
| 若夏公園 ⚠️ | Okinawa | 1 |
| Giikugusuku Water Park ⚠️ | Okinawa | 1 |
| 八重島公園 ⚠️ | Okinawa | 1 |
| Parc de Okinawa (7) ⚠️ | Okinawa | 1 |
| 石川緑地広場 ⚠️ | Uruma | 1 |
| Parc de Uruma (3) ⚠️ | Uruma | 1 |
| Shin'ryo Chuo Park ⚠️ | Uruma | 1 |
| Agariyama Fureai Park ⚠️ | Uruma | 1 |
| まんざ公園 ⚠️ | Onna | 1 |
| 桃原公園 (2) ⚠️ | Chatan | 1 |
| Agricultural Training Center Fureai Space ⚠️ | Okinawa | 1 |
| Parc de Okinawa (20) ⚠️ | Okinawa | 1 |
| Shiromae Park ⚠️ | Okinawa | 1 |
| 島袋ゆうな公園 ⚠️ | Kitanakagusuku | 1 |
| Parc de Okinawa (26) ⚠️ | Okinawa | 1 |
| 田場児童公園 ⚠️ | Uruma | 1 |
| ふれあいパーク ⚠️ | Uruma | 1 |
| Parc de Chatan (10) ⚠️ | Chatan | 1 |
| Parc de Uruma (29) ⚠️ | Uruma | 1 |
| Parc de Okinawa (28) ⚠️ | Okinawa | 1 |
| Parc de Kin (6) ⚠️ | Kin | 1 |
| Parc de Kitanakagusuku (3) ⚠️ | Kitanakagusuku | 1 |
| Parc de Kitanakagusuku (5) ⚠️ | Kitanakagusuku | 1 |
| Parc de Kitanakagusuku (6) ⚠️ | Kitanakagusuku | 1 |
| 渡口みどり公園 ⚠️ | Kitanakagusuku | 1 |
| Parc de Uruma (34) ⚠️ | Uruma | 1 |
| Marine Town Agarihama Park ⚠️ | Yonabaru | 1 |
| Parc de Kitanakagusuku (11) ⚠️ | Kitanakagusuku | 1 |
| Forêt de Nago (2) ⚠️ | Nago | 1 |
| Akasaki Ground ⚠️ | Uruma | 1 |
| 南浜公園 (4) ⚠️ | Itoman | 1 |
| Parc de Itoman (13) ⚠️ | Itoman | 1 |
| Bois de Onna (5) ⚠️ | Onna | 1 |
| Bois de Yomitan (5) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (7) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (13) ⚠️ | Yomitan | 1 |
| Bois de Onna (10) ⚠️ | Onna | 1 |
| Bois de Onna (14) ⚠️ | Onna | 1 |
| Bois de Onna (20) ⚠️ | Onna | 1 |
| Miyagi Park (2) ⚠️ | Urasoe | 1 |
| Hiyaragawa Park ⚠️ | Ginowan | 1 |
| Bois de Nanjō (14) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (15) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (16) ⚠️ | Nanjō | 1 |
| Bois de Uruma (8) ⚠️ | Uruma | 1 |
| Bois de Nanjō (21) ⚠️ | Nanjō | 1 |
| Bois de Kunigami (48) ⚠️ | Kunigami | 1 |
| Bois de Onna (27) ⚠️ | Onna | 1 |
| あだね川公園 ⚠️ | Nago | 1 |
| Bois de Nago (238) ⚠️ | Nago | 1 |
| Bois de Yomitan (15) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (16) ⚠️ | Yomitan | 1 |
| Bois de Tomigusuku (7) ⚠️ | Tomigusuku | 1 |
| Bois de Tomigusuku (8) ⚠️ | Tomigusuku | 1 |
| Parc de Naha (18) ⚠️ | Naha | 1 |
| Bois de Naha (48) ⚠️ | Naha | 1 |
| Bois de Naha (52) ⚠️ | Naha | 1 |
| Bois de Naha (61) ⚠️ | Naha | 1 |
| Bois de Naha (119) ⚠️ | Naha | 1 |
| Oroku-Kanagusuku Park ⚠️ | Naha | 1 |
| Parc de Yomitan (7) ⚠️ | Yomitan | 1 |
| Oroku Wakaba Park ⚠️ | Naha | 1 |
| Bois de Uruma (12) ⚠️ | Uruma | 1 |
| Bois de Naha (171) ⚠️ | Naha | 1 |
| Bois de Naha (191) ⚠️ | Naha | 1 |
| Bois de Tomigusuku (39) ⚠️ | Tomigusuku | 1 |
| Bois de Tomigusuku (41) ⚠️ | Naha | 1 |
| Bois de Tomigusuku (42) ⚠️ | Tomigusuku | 1 |
| Bois de Urasoe (111) ⚠️ | Urasoe | 1 |
| Bois de Nishihara (10) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (11) ⚠️ | Nishihara | 1 |
| Bois de Tomigusuku (47) ⚠️ | Tomigusuku | 1 |
| Bois de Yaese (85) ⚠️ | Yaese | 1 |
| Bois de Urasoe (145) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (152) ⚠️ | Urasoe | 1 |
| Bois de Haebaru (22) ⚠️ | Haebaru | 1 |
| Bois de Haebaru (23) ⚠️ | Haebaru | 1 |
| Bois de Haebaru (24) ⚠️ | Haebaru | 1 |
| Bois de Haebaru (25) ⚠️ | Haebaru | 1 |
| Bois de Haebaru (26) ⚠️ | Haebaru | 1 |
| Bois de Nakagusuku (4) ⚠️ | Nakagusuku | 1 |
| Bois de Nishihara (22) ⚠️ | Nishihara | 1 |
| Bois de Tomigusuku (59) ⚠️ | Tomigusuku | 1 |
| Bois de Tomigusuku (60) ⚠️ | Tomigusuku | 1 |
| Bois de Tomigusuku (64) ⚠️ | Tomigusuku | 1 |
| Bois de Nakijin (170) ⚠️ | Nakijin | 1 |
| Bois de Tomigusuku (66) ⚠️ | Tomigusuku | 1 |
| Forêt de Urasoe (32) ⚠️ | Urasoe | 1 |
| Bois de Ginowan (8) ⚠️ | Ginowan | 1 |
| Bois de Urasoe (200) ⚠️ | Urasoe | 1 |
| Bois de Tomigusuku (68) ⚠️ | Tomigusuku | 1 |
| Bois de Urasoe (210) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (224) ⚠️ | Urasoe | 1 |
| Bois de Urasoe (234) ⚠️ | Urasoe | 1 |
| Bois de Nishihara (29) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (30) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (34) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (46) ⚠️ | Nishihara | 1 |
| Forêt de Nishihara (31) ⚠️ | Nishihara | 1 |
| Forêt de Nishihara (33) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (57) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (58) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (60) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (61) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (76) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (81) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (124) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (129) ⚠️ | Nishihara | 1 |
| Forêt de Itoman ⚠️ | Itoman | 1 |
| Bois de Nishihara (130) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (138) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (143) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (150) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (163) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (172) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (176) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (177) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (206) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (207) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (215) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (224) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (226) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (229) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (237) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (241) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (258) ⚠️ | Nishihara | 1 |
| Bois de Uruma (15) ⚠️ | Uruma | 1 |
| Bois de Uruma (19) ⚠️ | Uruma | 1 |
| Bois de Uruma (20) ⚠️ | Uruma | 1 |
| Bois de Uruma (28) ⚠️ | Uruma | 1 |
| Bois de Uruma (37) ⚠️ | Uruma | 1 |
| Bois de Uruma (38) ⚠️ | Uruma | 1 |
| Bois de Uruma (40) ⚠️ | Uruma | 1 |
| Bois de Ginowan (17) ⚠️ | Ginowan | 1 |
| Parc de Uruma (55) ⚠️ | Uruma | 1 |
| Bois de Ginowan (23) ⚠️ | Ginowan | 1 |
| Amawari Park ⚠️ | Uruma | 1 |
| Bois de Nishihara (261) ⚠️ | Nishihara | 1 |
| Bois de Nishihara (262) ⚠️ | Nishihara | 1 |
| Parc de Ginowan (10) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (52) ⚠️ | Ginowan | 1 |
| Parc de Ginowan (11) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (63) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (68) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (75) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (80) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (81) ⚠️ | Ginowan | 1 |
| Forêt de Ginowan (15) ⚠️ | Ginowan | 1 |
| Bois de Uruma (47) ⚠️ | Uruma | 1 |
| Bois de Uruma (51) ⚠️ | Uruma | 1 |
| Bois de Uruma (53) ⚠️ | Uruma | 1 |
| Bois de Ginowan (93) ⚠️ | Ginowan | 1 |
| Bois de Uruma (56) ⚠️ | Uruma | 1 |
| Bois de Uruma (58) ⚠️ | Uruma | 1 |
| Bois de Uruma (60) ⚠️ | Uruma | 1 |
| Bois de Ginowan (102) ⚠️ | Ginowan | 1 |
| Forêt de Nago (9) ⚠️ | Nago | 1 |
| Forêt de Nago (18) ⚠️ | Nago | 1 |
| Ii-nu-mō ⚠️ | Ginowan | 1 |
| Bois de Ginowan (108) ⚠️ | Ginowan | 1 |
| Bois de Tomigusuku (69) ⚠️ | Tomigusuku | 1 |
| Parc de Kunigami (3) ⚠️ | Kunigami | 1 |
| 冒険広場 ⚠️ | Onna | 1 |
| Bois de Kin (10) ⚠️ | Kin | 1 |
| Bois de Ginowan (111) ⚠️ | Ginowan | 1 |
| Bois de Uruma (87) ⚠️ | Uruma | 1 |
| Bois de Yomitan (40) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (42) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (56) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (58) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (60) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (64) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (65) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (94) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (100) ⚠️ | Yomitan | 1 |
| Bois de Nanjō (36) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (39) ⚠️ | Nanjō | 1 |
| Bois de Yomitan (122) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (133) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (145) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (148) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (150) ⚠️ | Yomitan | 1 |
| Bois de Nakagusuku (9) ⚠️ | Nakagusuku | 1 |
| 読谷西部公園 ⚠️ | Yomitan | 1 |
| Bois de Nakagusuku (10) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (11) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (12) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (13) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (16) ⚠️ | Nakagusuku | 1 |
| 山原 (4) ⚠️ | Ginoza | 1 |
| 山原 (8) ⚠️ | Kin | 1 |
| Bois de Kin (17) ⚠️ | Kin | 1 |
| Bois de Kin (18) ⚠️ | Kin | 1 |
| Bois de Kin (25) ⚠️ | Kin | 1 |
| Bois de Kin (29) ⚠️ | Kin | 1 |
| Bois de Kin (33) ⚠️ | Kin | 1 |
| Bois de Kin (35) ⚠️ | Kin | 1 |
| Bois de Onna (30) ⚠️ | Onna | 1 |
| Bois de Onna (33) ⚠️ | Onna | 1 |
| Bois de Onna (34) ⚠️ | Onna | 1 |
| Bois de Onna (43) ⚠️ | Onna | 1 |
| Bois de Onna (45) ⚠️ | Onna | 1 |
| Bois de Nakagusuku (22) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (23) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (26) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (27) ⚠️ | Nakagusuku | 1 |
| Bois de Yomitan (178) ⚠️ | Yomitan | 1 |
| Bois de Nakagusuku (33) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (34) ⚠️ | Nakagusuku | 1 |
| Bois de Onna (53) ⚠️ | Onna | 1 |
| Bois de Nakagusuku (46) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (48) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (52) ⚠️ | Nakagusuku | 1 |
| Bois de Onna (57) ⚠️ | Onna | 1 |
| Bois de Onna (59) ⚠️ | Onna | 1 |
| Bois de Onna (60) ⚠️ | Onna | 1 |
| Bois de Yomitan (215) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (216) ⚠️ | Yomitan | 1 |
| Bois de Nago (256) ⚠️ | Nago | 1 |
| Bois de Nago (257) ⚠️ | Nago | 1 |
| Bois de Nago (260) ⚠️ | Nago | 1 |
| Bois de Motobu (74) ⚠️ | Motobu | 1 |
| Bois de Motobu (77) ⚠️ | Motobu | 1 |
| Bois de Motobu (78) ⚠️ | Motobu | 1 |
| Bois de Motobu (87) ⚠️ | Motobu | 1 |
| Bois de Motobu (89) ⚠️ | Motobu | 1 |
| Bois de Motobu (93) ⚠️ | Motobu | 1 |
| Bois de Motobu (96) ⚠️ | Motobu | 1 |
| Bois de Motobu (99) ⚠️ | Motobu | 1 |
| Bois de Motobu (102) ⚠️ | Motobu | 1 |
| Bois de Motobu (106) ⚠️ | Motobu | 1 |
| Forêt de Onna ⚠️ | Onna | 1 |
| Forêt de Onna (52) ⚠️ | Onna | 1 |
| Bois de Yomitan (227) ⚠️ | Yomitan | 1 |
| 観音堂公園 ⚠️ | Yomitan | 1 |
| Bois de Yomitan (230) ⚠️ | Yomitan | 1 |
| Forêt de Ginowan (35) ⚠️ | Ginowan | 1 |
| Bois de Nanjō (49) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (52) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (53) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (59) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (70) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (74) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (75) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (77) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (78) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (81) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (90) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (91) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (94) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (97) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (104) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (105) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (112) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (114) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (115) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (117) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (123) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (136) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (137) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (146) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (149) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (153) ⚠️ | Nanjō | 1 |
| Bois de Nago (263) ⚠️ | Nago | 1 |
| Bois de Nago (264) ⚠️ | Nago | 1 |
| Bois de Nago (267) ⚠️ | Nago | 1 |
| Bois de Nago (271) ⚠️ | Nago | 1 |
| Bois de Nago (273) ⚠️ | Nago | 1 |
| Bois de Nago (278) ⚠️ | Nago | 1 |
| Bois de Nago (282) ⚠️ | Nago | 1 |
| Bois de Nago (299) ⚠️ | Nago | 1 |
| Bois de Nago (300) ⚠️ | Nago | 1 |
| Bois de Nago (302) ⚠️ | Nago | 1 |
| Bois de Nago (310) ⚠️ | Nago | 1 |
| Bois de Nago (311) ⚠️ | Nago | 1 |
| Bois de Motobu (123) ⚠️ | Motobu | 1 |
| Bois de Kin (40) ⚠️ | Kin | 1 |
| Bois de Kin (45) ⚠️ | Kin | 1 |
| Bois de Kin (46) ⚠️ | Kin | 1 |
| Bois de Yomitan (242) ⚠️ | Yomitan | 1 |
| Bois de Motobu (129) ⚠️ | Motobu | 1 |
| Bois de Nakagusuku (64) ⚠️ | Nakagusuku | 1 |
| Parc de Nakagusuku (10) ⚠️ | Nakagusuku | 1 |
| 山原 (27) ⚠️ | Motobu | 1 |
| 山原 (28) ⚠️ | Motobu | 1 |
| Bois de Nakijin (174) ⚠️ | Nakijin | 1 |
| Bois de Yomitan (251) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (257) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (264) ⚠️ | Yomitan | 1 |
| セーラの森公園 ⚠️ | Yomitan | 1 |
| Bois de Yomitan (273) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (275) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (290) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (305) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (309) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (313) ⚠️ | Yomitan | 1 |
| Bois de Nakagusuku (70) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (72) ⚠️ | Nakagusuku | 1 |
| Forêt de Nishihara (64) ⚠️ | Nishihara | 1 |
| Forêt de Nishihara (66) ⚠️ | Nishihara | 1 |
| Bois de Nakagusuku (81) ⚠️ | Nakagusuku | 1 |
| Bois de Ginowan (139) ⚠️ | Ginowan | 1 |
| Bois de Ginowan (141) ⚠️ | Ginowan | 1 |
| Bois de Nakagusuku (83) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (87) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (96) ⚠️ | Nakagusuku | 1 |
| Bois de Ginowan (142) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (109) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (112) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (113) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (119) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (122) ⚠️ | Nakagusuku | 1 |
| Bois de Nakagusuku (126) ⚠️ | Nakagusuku | 1 |
| Forêt de Naha (84) ⚠️ | Naha | 1 |
| Bois de Naha (242) ⚠️ | Naha | 1 |
| Bois de Haebaru (39) ⚠️ | Haebaru | 1 |
| Bois de Onna (61) ⚠️ | Onna | 1 |
| Bois de Tomigusuku (77) ⚠️ | Tomigusuku | 1 |
| Bois de Kitanakagusuku (12) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (14) ⚠️ | Kitanakagusuku | 1 |
| カーミージー海浜公園 ⚠️ | Urasoe | 1 |
| Bois de Kitanakagusuku (26) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (28) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (29) ⚠️ | Kitanakagusuku | 1 |
| Forêt de Okinawa (3) ⚠️ | Okinawa | 1 |
| Bois de Kitanakagusuku (42) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (50) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (63) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (69) ⚠️ | Kitanakagusuku | 1 |
| Bois de Okinawa (23) ⚠️ | Okinawa | 1 |
| Bois de Okinawa (25) ⚠️ | Okinawa | 1 |
| Bois de Kitanakagusuku (105) ⚠️ | Kitanakagusuku | 1 |
| Bois de Kitanakagusuku (128) ⚠️ | Kitanakagusuku | 1 |
| Bois de Nakijin (182) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (186) ⚠️ | Nakijin | 1 |
| Bois de Nanjō (183) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (186) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (192) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (198) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (201) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (204) ⚠️ | Nanjō | 1 |
| Bois de Kitanakagusuku (137) ⚠️ | Kitanakagusuku | 1 |
| Bois de Nanjō (207) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (220) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (223) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (226) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (237) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (239) ⚠️ | Nanjō | 1 |
| Bois de Kitanakagusuku (138) ⚠️ | Kitanakagusuku | 1 |
| Bois de Nanjō (248) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (259) ⚠️ | Nanjō | 1 |
| Bois de Nanjō (269) ⚠️ | Nanjō | 1 |
| Bois de Onna (65) ⚠️ | Onna | 1 |
| Bois de Onna (71) ⚠️ | Onna | 1 |
| Bois de Onna (72) ⚠️ | Onna | 1 |
| Bois de Onna (74) ⚠️ | Onna | 1 |
| Bois de Onna (76) ⚠️ | Onna | 1 |
| Bois de Onna (79) ⚠️ | Onna | 1 |
| Bois de Motobu (140) ⚠️ | Motobu | 1 |
| Bois de Kadena (7) ⚠️ | Kadena | 1 |
| Bois de Onna (94) ⚠️ | Onna | 1 |
| Bois de Kitanakagusuku (143) ⚠️ | Kitanakagusuku | 1 |
| Bois de Motobu (158) ⚠️ | Motobu | 1 |
| Bois de Motobu (160) ⚠️ | Motobu | 1 |
| Bois de Motobu (164) ⚠️ | Motobu | 1 |
| Bois de Motobu (165) ⚠️ | Motobu | 1 |
| Bois de Nishihara (276) ⚠️ | Nishihara | 1 |
| Bois de Onna (109) ⚠️ | Onna | 1 |
| 恩納海浜公園ナビービーチ ⚠️ | Onna | 1 |
| Bois de Higashi (89) ⚠️ | Higashi | 1 |
| Bois de Higashi (99) ⚠️ | Higashi | 1 |
| Bois de Nago (341) ⚠️ | Nago | 1 |
| Bois de Nago (346) ⚠️ | Nago | 1 |
| Bois de Nago (348) ⚠️ | Nago | 1 |
| Bois de Nakijin (198) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (202) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (205) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (212) ⚠️ | Nakijin | 1 |
| Bois de Nakijin (214) ⚠️ | Nakijin | 1 |
| いこいの市民パーク ⚠️ | Ginowan | 1 |
| Bois de Uruma (99) ⚠️ | Uruma | 1 |
| Bois de Yomitan (377) ⚠️ | Yomitan | 1 |
| Bois de Yomitan (378) ⚠️ | Yomitan | 1 |
| Bois de Nakagusuku (131) ⚠️ | Nakagusuku | 1 |
| Bois de Nishihara (281) ⚠️ | Nishihara | 1 |
| Bois de Ōgimi (72) ⚠️ | Ōgimi | 1 |

3 806 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 4800 parc(s) hors de la fenêtre 10–125 cellules (4778 trop petit(s), 22 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 15 766 |
| airport | 807 |
| prison | 3 |
| **Total déclaré** | **16 576** |
| dont dans une zone de ce territoire | 7 185 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Kunigami | 1 528 |
| Higashi | 1 073 |
| Nago | 730 |
| Kin | 643 |
| Okinawa | 543 |
| Ginoza | 470 |
| Onna | 460 |
| Yomitan | 401 |
| Kadena | 370 |
| Naha | 268 |
| Chatan | 214 |
| Ginowan | 172 |
| Uruma | 167 |
| Urasoe | 81 |
| Kitanakagusuku | 54 |
| Nanjō | 6 |
| Tomigusuku | 5 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
