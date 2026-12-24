# Jeju

Pack `kr-jeju` · version 1.1.0 · grille 200 m · Corée du Sud › Jeju

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 66 696 |
| dont restreintes (aéroport, militaire, prison) | 208 |
| dont sans chemin (aucune voie à moins de 60 m) | 7 681 |
| dont en forêt, sans chemin non plus | 10 055 |
| dont traversées par un cours d'eau, sans chemin non plus | 445 |
| Cellules retirées par le masque d'eau | 22 974 |
| Villes | 42 |
| Arrondissements et quartiers | 0 |
| Îles | 2 |
| Parcs | 995 |
| Repères pratiques | 9 546 |
| Lignes de transport en commun | 0 |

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

## Îles

| Île | Cellules | Composition |
|---|---:|---|
| Jeju | 35 318 | somme de 25 villes |
| Seogwipo-si | 31 380 | somme de 17 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (42)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Aewol | 8 179 | 888 | 7 291 | 0 | **7 291** | 810 (11 %) | 89 |
| Namwon | 8 141 | 1 355 | 6 786 | 0 | **6 786** | 591 (9 %) | 34 |
| Gujwa | 8 477 | 1 757 | 6 720 | 0 | **6 720** | 1 313 (20 %) | 83 |
| Jocheon | 6 127 | 682 | 5 445 | 0 | **5 445** | 671 (12 %) | 66 |
| Pyoseon | 5 486 | 618 | 4 868 | 62 | **4 806** | 1 113 (23 %) | 32 |
| Seongsan | 5 506 | 1 618 | 3 888 | 0 | **3 888** | 565 (15 %) | 35 |
| Andeok | 4 460 | 664 | 3 796 | 0 | **3 796** | 578 (15 %) | 47 |
| Hallim | 4 304 | 1 009 | 3 295 | 0 | **3 295** | 292 (9 %) | 43 |
| Daejeong | 4 976 | 2 108 | 2 868 | 9 | **2 859** | 155 (5 %) | 38 |
| Hangyeong | 3 909 | 1 054 | 2 855 | 0 | **2 855** | 189 (7 %) | 20 |
| Ara-dong | 2 520 | 7 | 2 513 | 4 | **2 509** | 110 (4 %) | 36 |
| Jungmun-dong | 2 302 | 263 | 2 039 | 0 | **2 039** | 125 (6 %) | 22 |
| Daecheon-dong | 2 213 | 394 | 1 819 | 13 | **1 806** | 114 (6 %) | 23 |
| Bonggae-dong | 1 699 | 1 | 1 698 | 0 | **1 698** | 230 (14 %) | 11 |
| Yeongcheon-dong | 1 655 | 1 | 1 654 | 7 | **1 647** | 51 (3 %) | 12 |
| Nohyeong-dong | 1 613 | 2 | 1 611 | 0 | **1 611** | 157 (10 %) | 41 |
| Yerae-dong | 1 640 | 283 | 1 357 | 0 | **1 357** | 253 (19 %) | 45 |
| Ora-dong | 1 022 | 0 | 1 022 | 3 | **1 019** | 122 (12 %) | 17 |
| Daeryun-dong | 1 238 | 431 | 807 | 0 | **807** | 71 (9 %) | 7 |
| Donghong-dong | 508 | 0 | 508 | 0 | **508** | 16 (3 %) | 5 |
| Seohong-dong | 474 | 0 | 474 | 0 | **474** | 33 (7 %) | 4 |
| Yeon-dong | 451 | 0 | 451 | 3 | **448** | 51 (11 %) | 37 |
| Samyang-dong | 565 | 217 | 348 | 0 | **348** | 8 (2 %) | 27 |
| Chuja | 7 091 | 6 781 | 310 | 0 | **310** | 42 (14 %) | 25 |
| Oedo-dong | 496 | 192 | 304 | 0 | **304** | 3 (1 %) | 17 |
| Hwabuk-dong | 398 | 95 | 303 | 0 | **303** |  | 14 |
| Hyodon-dong | 353 | 110 | 243 | 0 | **243** | 5 (2 %) | 2 |
| Udo | 1 179 | 940 | 239 | 0 | **239** | 2 (1 %) | 69 |
| Ido 2(i)-dong | 204 | 0 | 204 | 0 | **204** | 1 (0 %) | 16 |
| Songsan-dong | 823 | 642 | 181 | 0 | **181** | 7 (4 %) | 11 |
| Yongdam 2(i)-dong | 395 | 218 | 177 | 61 | **116** | 1 (1 %) | 8 |
| Dodu-dong | 276 | 129 | 147 | 46 | **101** |  | 4 |
| Geonip-dong | 385 | 286 | 99 | 0 | **99** | 1 (1 %) | 15 |
| Iho-dong | 203 | 107 | 96 | 0 | **96** |  | 2 |
| Ildo 2(i)-dong | 81 | 0 | 81 | 0 | **81** |  | 12 |
| Cheonji-dong | 124 | 61 | 63 | 0 | **63** | 1 (2 %) | 5 |
| Samdo 1(il)-dong | 33 | 0 | 33 | 0 | **33** |  | 2 |
| Samdo 2(i)-dong | 73 | 44 | 29 | 0 | **29** |  | 9 |
| Yongdam 1(il)-dong | 41 | 16 | 25 | 0 | **25** |  |  |
| Ido 1(il)-dong | 22 | 0 | 22 | 0 | **22** |  | 5 |
| Jeongbang-dong | 18 | 1 | 17 | 0 | **17** |  | 3 |
| Jungang-dong | 12 | 0 | 12 | 0 | **12** |  |  |

## Parcs (995)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Ara-dong (15) ⚠️ | Ara-dong › Seogwipo-si | 6 822 |
| Bois de Aewol (79) ⚠️ | Aewol › Jeju | 2 448 |
| Bois de Namwon (27) ⚠️ | Namwon › Seogwipo-si | 2 163 |
| Bois de Hangyeong (18) ⚠️ | Hangyeong › Jeju | 774 |
| Bois de Gujwa (78) ⚠️ | Gujwa › Jeju | 642 |
| Bois de Bonggae-dong (8) ⚠️ | Bonggae-dong › Jeju | 391 |
| Bois de Jocheon (57) ⚠️ | Jocheon › Jeju | 313 |
| Bois de Jungmun-dong (14) ⚠️ | Jungmun-dong › Seogwipo-si | 181 |
| Bois de Pyoseon (26) ⚠️ | Pyoseon › Seogwipo-si | 179 |
| Bois de Andeok (39) ⚠️ | Andeok › Seogwipo-si | 169 |
| Bois de Jocheon (58) ⚠️ | Jocheon › Jeju | 154 |
| Bois de Daecheon-dong (14) ⚠️ | Daecheon-dong › Seogwipo-si | 129 |
| Bois de Jocheon (14) | Jocheon › Jeju | 119 |
| Bois de Pyoseon (27) | Pyoseon › Seogwipo-si | 118 |
| Bois de Namwon (24) | Namwon › Seogwipo-si | 97 |
| Bois de Aewol (73) | Aewol › Jeju | 96 |
| Bois de Nohyeong-dong (24) | Nohyeong-dong › Jeju | 92 |
| Bois de Gujwa (36) | Gujwa › Jeju | 90 |
| Bois de Jocheon (49) | Jocheon › Jeju | 85 |
| Bois de Ara-dong (16) | Ara-dong › Jeju | 85 |
| Bois de Namwon (22) | Namwon › Seogwipo-si | 85 |
| Bois de Andeok (37) | Andeok › Seogwipo-si | 84 |
| Bois de Jocheon (13) | Jocheon › Jeju | 74 |
| Bois de Namwon (26) | Namwon › Seogwipo-si | 67 |
| Bois de Andeok (8) | Andeok › Seogwipo-si | 66 |
| Bois de Aewol (8) | Aewol › Jeju | 64 |
| Bois de Ara-dong (17) | Ara-dong › Jeju | 64 |
| Bois de Pyoseon (12) | Pyoseon › Seogwipo-si | 63 |
| Bois de Gujwa (35) | Gujwa › Jeju | 61 |
| Bois de Andeok (12) | Andeok › Seogwipo-si | 59 |
| Bois de Hallim (34) | Hallim › Jeju | 56 |
| Bois de Namwon (23) | Namwon › Seogwipo-si | 55 |
| Bois de Gujwa (34) | Gujwa › Jeju | 54 |
| Bois de Jocheon (60) | Jocheon › Jeju | 54 |
| Bois de Chuja (4) | Chuja › Jeju | 50 |
| Bois de Aewol (76) | Aewol › Jeju | 46 |
| Gyorae Natural Recreation Forest | Jocheon › Jeju | 45 |
| Forêt de Aewol (4) | Aewol › Jeju | 45 |
| Bois de Aewol (22) | Aewol › Jeju | 42 |
| Seogwipo Natural Recreation Forest | Jungmun-dong › Seogwipo-si | 42 |
| Bois de Nohyeong-dong (28) | Nohyeong-dong › Jeju | 41 |
| Bois de Hallim (38) | Hallim › Jeju | 38 |
| Bois de Yeon-dong | Yeon-dong › Jeju | 35 |
| Bois de Jocheon (22) | Jocheon › Jeju | 35 |
| Bois de Aewol (75) | Aewol › Jeju | 34 |
| Forêt de Hallim | Hallim › Jeju | 31 |
| Bois de Andeok (5) | Andeok › Seogwipo-si | 31 |
| Bois de Aewol (46) | Aewol › Jeju | 31 |
| Bois de Bonggae-dong (5) | Bonggae-dong › Jeju | 31 |
| Bois de Gujwa (3) | Gujwa › Jeju | 30 |
| Bois de Namwon (12) | Namwon › Seogwipo-si | 30 |
| Bois de Hallim (39) | Hallim › Jeju | 29 |
| Bois de Jocheon (19) | Jocheon › Jeju | 28 |
| Bois de Gujwa (28) | Gujwa › Jeju | 28 |
| Bois de Hallim (35) | Hallim › Jeju | 28 |
| Bois de Yeon-dong (2) | Yeon-dong › Jeju | 27 |
| Bois de Jocheon | Jocheon › Jeju | 26 |
| Bois de Gujwa (33) | Gujwa › Jeju | 26 |
| Bois de Chuja (8) | Chuja › Jeju | 25 |
| Bois de Jocheon (59) | Jocheon › Jeju | 25 |
| Bois de Daeryun-dong (4) | Daeryun-dong › Seogwipo-si | 25 |
| Bois de Jocheon (12) | Jocheon › Jeju | 24 |
| Bois de Aewol (62) | Aewol › Jeju | 24 |
| Bois de Yeon-dong (19) | Yeon-dong › Jeju | 24 |
| Sangumburi | Jocheon › Jeju | 23 |
| Bois de Jocheon (5) | Jocheon › Jeju | 23 |
| Bois de Pyoseon (5) | Pyoseon › Seogwipo-si | 23 |
| Bois de Hallim (9) | Hallim › Jeju | 23 |
| Bois de Gujwa (26) | Gujwa › Jeju | 23 |
| Bois de Gujwa (29) | Gujwa › Jeju | 23 |
| Jeju Jeolmul Natural Recreation Forest | Bonggae-dong › Jeju | 23 |
| Bois de Gujwa (46) | Gujwa › Jeju | 23 |
| Bois de Hallim (37) | Hallim › Jeju | 23 |
| Bois de Yeongcheon-dong (2) | Yeongcheon-dong › Seogwipo-si | 22 |
| Forêt de Pyoseon (2) | Pyoseon › Seogwipo-si | 22 |
| Bois de Hwabuk-dong (5) | Geonip-dong › Jeju | 22 |
| Bois de Aewol (74) | Aewol › Jeju | 22 |
| Bois de Namwon (25) | Namwon › Seogwipo-si | 22 |
| Bois de Hallim | Hallim › Jeju | 21 |
| Bois de Pyoseon | Pyoseon › Seogwipo-si | 21 |
| Bois de Jocheon (11) | Jocheon › Jeju | 21 |
| Bois de Chuja (5) | Chuja › Jeju | 21 |
| Bois de Aewol (72) | Aewol › Jeju | 21 |
| Bois de Yerae-dong (26) | Yerae-dong › Seogwipo-si | 20 |
| Bois de Nohyeong-dong (29) | Nohyeong-dong › Jeju | 20 |
| Song-aksan | Daejeong › Seogwipo-si | 19 |
| Bois de Namwon (2) | Namwon › Seogwipo-si | 19 |
| Bois de Jocheon (21) | Jocheon › Jeju | 19 |
| Bois de Nohyeong-dong (13) | Nohyeong-dong › Jeju | 19 |
| Bois de Pyoseon (25) | Pyoseon › Seogwipo-si | 19 |
| Bois de Daejeong (2) | Daejeong › Seogwipo-si | 18 |
| Bois de Chuja (3) | Chuja › Jeju | 18 |
| Bois de Seongsan (25) | Seongsan › Seogwipo-si | 18 |
| Bois de Gujwa (79) | Gujwa › Jeju | 18 |
| Bois de Jocheon (3) | Jocheon › Jeju | 17 |
| Bois de Gujwa (11) | Gujwa › Jeju | 17 |
| Bois de Pyoseon (9) | Pyoseon › Seogwipo-si | 17 |
| Bois de Namwon (13) | Namwon › Seogwipo-si | 17 |
| Bois de Aewol (78) | Aewol › Jeju | 17 |
| 숲 | Andeok › Seogwipo-si | 16 |
| Bois de Aewol (2) | Aewol › Jeju | 16 |
| Bois de Gujwa (2) | Gujwa › Jeju | 16 |
| Bois de Jocheon (4) | Jocheon › Jeju | 16 |
| Bois de Pyoseon (4) | Pyoseon › Seogwipo-si | 16 |
| Bois de Hallim (4) | Hallim › Jeju | 16 |
| Bois de Andeok (21) | Andeok › Seogwipo-si | 16 |
| Bois de Bonggae-dong | Bonggae-dong › Jeju | 16 |
| Bois de Aewol (34) | Aewol › Jeju | 16 |
| Bois de Jocheon (42) | Jocheon › Jeju | 16 |
| Sarabong Park | Geonip-dong › Jeju | 16 |
| Bois de Andeok (34) | Andeok › Seogwipo-si | 16 |
| Forêt de Gujwa | Gujwa › Jeju | 15 |
| Bois de Aewol (9) | Aewol › Jeju | 15 |
| Bois de Yeongcheon-dong (4) | Yeongcheon-dong › Seogwipo-si | 15 |
| Bois de Chuja (12) | Chuja › Jeju | 15 |
| Forêt de Jocheon (2) | Jocheon › Jeju | 15 |
| Bois de Pyoseon (11) | Pyoseon › Seogwipo-si | 15 |
| Bois de Namwon (11) | Namwon › Seogwipo-si | 15 |
| Forêt de Aewol (2) | Aewol › Jeju | 14 |
| Bois de Seongsan | Seongsan › Seogwipo-si | 14 |
| Bois de Pyoseon (6) | Pyoseon › Seogwipo-si | 14 |
| Bois de Gujwa (19) | Gujwa › Jeju | 14 |
| Bois de Namwon (18) | Namwon › Seogwipo-si | 14 |
| Bois de Gujwa (12) | Gujwa › Jeju | 13 |
| Bois de Hangyeong (4) | Hangyeong › Jeju | 13 |
| Bois de Aewol (23) | Aewol › Jeju | 13 |
| Bois de Nohyeong-dong (7) | Nohyeong-dong › Jeju | 13 |
| Bois de Andeok (35) | Andeok › Seogwipo-si | 13 |
| Bois de Jocheon (61) | Jocheon › Jeju | 13 |
| Bois de Samyang-dong (5) | Samyang-dong › Jeju | 13 |
| Bois de Daejeong (22) | Daejeong › Seogwipo-si | 13 |
| Bois de Ora-dong | Ora-dong › Jeju | 12 |
| Seongsan Sunrise Park | Seongsan › Seogwipo-si | 12 |
| Bois de Hangyeong (3) | Hangyeong › Jeju | 12 |
| Bois de Aewol (24) | Aewol › Jeju | 12 |
| Bois de Gujwa (27) | Gujwa › Jeju | 12 |
| Bois de Bonggae-dong (7) | Bonggae-dong › Jeju | 12 |
| Bois de Aewol (67) | Aewol › Jeju | 12 |
| Bois de Nohyeong-dong (27) | Nohyeong-dong › Jeju | 12 |
| Bois de Pyoseon (2) | Pyoseon › Seogwipo-si | 11 |
| Bois de Pyoseon (8) | Pyoseon › Seogwipo-si | 11 |
| Bois de Andeok (20) | Andeok › Seogwipo-si | 11 |
| Bois de Aewol (28) | Aewol › Jeju | 11 |
| Bois de Gujwa (56) | Gujwa › Jeju | 11 |
| Bois de Andeok (40) | Andeok › Seogwipo-si | 11 |
| Bois de Seongsan (2) | Seongsan › Seogwipo-si | 10 |
| Bois de Aewol | Aewol › Jeju | 10 |
| Bois de Gujwa (5) | Gujwa › Jeju | 10 |
| Bois de Yeongcheon-dong | Yeongcheon-dong › Seogwipo-si | 10 |
| Bois de Namwon (5) | Namwon › Seogwipo-si | 10 |
| Bois de Jocheon (17) | Jocheon › Jeju | 10 |
| Bois de Gujwa (17) | Gujwa › Jeju | 10 |
| Bois de Hallim (12) | Hallim › Jeju | 10 |
| Bois de Jocheon (29) | Jocheon › Jeju | 10 |
| Bois de Gujwa (55) | Gujwa › Jeju | 10 |
| Forêt de Pyoseon ⚠️ | Pyoseon › Seogwipo-si | 9 |
| Forêt de Seongsan ⚠️ | Seongsan › Seogwipo-si | 9 |
| Bois de Jungmun-dong ⚠️ | Jungmun-dong › Seogwipo-si | 9 |
| Bois de Seongsan (4) ⚠️ | Seongsan › Seogwipo-si | 9 |
| Bois de Seongsan (5) ⚠️ | Seongsan › Seogwipo-si | 9 |
| Bois de Aewol (6) ⚠️ | Aewol › Jeju | 9 |
| Bois de Pyoseon (3) ⚠️ | Pyoseon › Seogwipo-si | 9 |
| Bois de Andeok (14) ⚠️ | Andeok › Seogwipo-si | 9 |
| Bois de Yerae-dong (8) ⚠️ | Yerae-dong › Seogwipo-si | 9 |
| Bois de Gujwa (18) ⚠️ | Gujwa › Jeju | 9 |
| Bois de Gujwa (22) ⚠️ | Gujwa › Jeju | 9 |
| Bois de Aewol (21) ⚠️ | Aewol › Jeju | 9 |
| Bois de Geonip-dong ⚠️ | Geonip-dong › Jeju | 9 |
| Bois de Ora-dong (3) ⚠️ | Ora-dong › Jeju | 9 |
| Bois de Ora-dong (5) ⚠️ | Ora-dong › Jeju | 9 |
| Bois de Nohyeong-dong (11) ⚠️ | Nohyeong-dong › Jeju | 9 |
| Bois de Chuja (6) ⚠️ | Chuja › Jeju | 9 |
| Bois de Seongsan (10) ⚠️ | Seongsan › Seogwipo-si | 9 |
| Bois de Nohyeong-dong (23) ⚠️ | Nohyeong-dong › Jeju | 9 |
| Bois de Seohong-dong (4) ⚠️ | Seohong-dong › Seogwipo-si | 9 |
| Bois de Pyoseon (24) ⚠️ | Pyoseon › Seogwipo-si | 9 |
| Bois de Andeok (38) ⚠️ | Andeok › Seogwipo-si | 9 |
| Bois de Daejeong (5) ⚠️ | Daejeong › Seogwipo-si | 8 |
| Bois de Seongsan (7) ⚠️ | Seongsan › Seogwipo-si | 8 |
| Bois de Yerae-dong (6) ⚠️ | Yerae-dong › Seogwipo-si | 8 |
| Bois de Jocheon (28) ⚠️ | Jocheon › Jeju | 8 |
| Hallim Park ⚠️ | Hallim › Jeju | 8 |
| Bois de Nohyeong-dong (12) ⚠️ | Nohyeong-dong › Jeju | 8 |
| Bois de Gujwa (30) ⚠️ | Gujwa › Jeju | 8 |
| Bois de Jocheon (43) ⚠️ | Jocheon › Jeju | 8 |
| Bois de Jocheon (44) ⚠️ | Jocheon › Jeju | 8 |
| 제주 녹차미로공원 ⚠️ | Yerae-dong › Seogwipo-si | 8 |
| Bois de Hyodon-dong ⚠️ | Hyodon-dong › Seogwipo-si | 8 |
| Forêt de Hyodon-dong ⚠️ | Hyodon-dong › Seogwipo-si | 8 |
| Bois de Andeok (33) ⚠️ | Andeok › Seogwipo-si | 8 |
| Bois de Gujwa (72) ⚠️ | Pyoseon › Seogwipo-si | 8 |
| Bois de Cheonji-dong (3) ⚠️ | Cheonji-dong › Seogwipo-si | 8 |
| Bois de Aewol (68) ⚠️ | Aewol › Jeju | 8 |
| Bois de Andeok ⚠️ | Andeok › Seogwipo-si | 7 |
| Bois de Aewol (4) ⚠️ | Aewol › Jeju | 7 |
| Bois de Seongsan (6) ⚠️ | Seongsan › Seogwipo-si | 7 |
| Bois de Gujwa (9) ⚠️ | Gujwa › Jeju | 7 |
| Bois de Andeok (4) ⚠️ | Andeok › Seogwipo-si | 7 |
| Bois de Andeok (17) ⚠️ | Andeok › Seogwipo-si | 7 |
| Bois de Gujwa (20) ⚠️ | Gujwa › Jeju | 7 |
| Bois de Andeok (22) ⚠️ | Andeok › Seogwipo-si | 7 |
| Bois de Aewol (35) ⚠️ | Aewol › Jeju | 7 |
| Bois de Nohyeong-dong (10) ⚠️ | Nohyeong-dong › Jeju | 7 |
| 한라수목원 ⚠️ | Yeon-dong › Jeju | 7 |
| Bois de Daejeong (8) ⚠️ | Daejeong › Seogwipo-si | 7 |
| Bois de Ara-dong (9) ⚠️ | Ara-dong › Jeju | 7 |
| Jeju Agricultural Ecological Park ⚠️ | Namwon › Seogwipo-si | 7 |
| Bois de Gujwa (40) ⚠️ | Gujwa › Jeju | 7 |
| Bois de Yerae-dong (28) ⚠️ | Yerae-dong › Seogwipo-si | 7 |
| Bois de Aewol (77) ⚠️ | Aewol › Jeju | 7 |
| Bois de Daejeong ⚠️ | Daejeong › Seogwipo-si | 6 |
| Bois de Gujwa ⚠️ | Gujwa › Jeju | 6 |
| Bois de Gujwa (4) ⚠️ | Gujwa › Jeju | 6 |
| Bois de Jocheon (2) ⚠️ | Jocheon › Jeju | 6 |
| Bois de Gujwa (6) ⚠️ | Gujwa › Jeju | 6 |
| Bois de Andeok (3) ⚠️ | Andeok › Seogwipo-si | 6 |
| Bois de Gujwa (10) ⚠️ | Gujwa › Jeju | 6 |
| Bois de Pyoseon (7) ⚠️ | Pyoseon › Seogwipo-si | 6 |
| Bois de Gujwa (13) ⚠️ | Gujwa › Jeju | 6 |
| Bois de Andeok (15) ⚠️ | Andeok › Seogwipo-si | 6 |
| Bois de Gujwa (14) ⚠️ | Gujwa › Jeju | 6 |
| 서귀포 칠십리공원 ⚠️ | Cheonji-dong › Seogwipo-si | 6 |
| Jeju 4.3 Peace Park ⚠️ | Bonggae-dong › Jeju | 6 |
| Bois de Jocheon (23) ⚠️ | Jocheon › Jeju | 6 |
| Bois de Gujwa (23) ⚠️ | Gujwa › Jeju | 6 |
| Bois de Jocheon (27) ⚠️ | Jocheon › Jeju | 6 |
| Bois de Ara-dong (5) ⚠️ | Ara-dong › Jeju | 6 |
| Bois de Nohyeong-dong (8) ⚠️ | Nohyeong-dong › Jeju | 6 |
| Bois de Ora-dong (4) ⚠️ | Ora-dong › Jeju | 6 |
| Bois de Jocheon (41) ⚠️ | Jocheon › Jeju | 6 |
| Bois de Hallim (24) ⚠️ | Hallim › Jeju | 6 |
| Bois de Hallim (27) ⚠️ | Hallim › Jeju | 6 |
| Bois de Nohyeong-dong (26) ⚠️ | Nohyeong-dong › Jeju | 6 |
| Bois de Aewol (58) ⚠️ | Aewol › Jeju | 6 |
| Bois de Pyoseon (22) ⚠️ | Pyoseon › Seogwipo-si | 6 |
| Bois de Pyoseon (23) ⚠️ | Pyoseon › Seogwipo-si | 6 |
| Bois de Yongdam 2(i)-dong (4) ⚠️ | Yongdam 2(i)-dong › Jeju | 6 |
| Bois de Hangyeong (17) ⚠️ | Hangyeong › Jeju | 6 |
| Forêt de Jungmun-dong ⚠️ | Jungmun-dong › Seogwipo-si | 5 |
| Forêt de Gujwa (2) ⚠️ | Gujwa › Jeju | 5 |
| Bois de Samyang-dong ⚠️ | Samyang-dong › Jeju | 5 |
| Bois de Jocheon (6) ⚠️ | Jocheon › Jeju | 5 |
| Bois de Hallim (7) ⚠️ | Hallim › Jeju | 5 |
| Bois de Andeok (13) ⚠️ | Andeok › Seogwipo-si | 5 |
| Bois de Aewol (26) ⚠️ | Aewol › Jeju | 5 |
| Bois de Hwabuk-dong ⚠️ | Hwabuk-dong › Jeju | 5 |
| Bois de Ara-dong (6) ⚠️ | Ara-dong › Jeju | 5 |
| Bois de Hallim (20) ⚠️ | Hallim › Jeju | 5 |
| Bois de Jocheon (37) ⚠️ | Jocheon › Jeju | 5 |
| Bois de Jocheon (45) ⚠️ | Jocheon › Jeju | 5 |
| 걸매생태공원 ⚠️ | Cheonji-dong › Seogwipo-si | 5 |
| Bois de Ara-dong (12) ⚠️ | Ora-dong › Jeju | 5 |
| Bois de Ora-dong (9) ⚠️ | Ora-dong › Jeju | 5 |
| Bois de Gujwa (45) ⚠️ | Gujwa › Jeju | 5 |
| Bois de Aewol (63) ⚠️ | Aewol › Jeju | 5 |
| Bois de Yeon-dong (8) ⚠️ | Yeon-dong › Jeju | 5 |
| Bois de Gujwa (76) ⚠️ | Gujwa › Jeju | 5 |
| Bois de Hangyeong (16) ⚠️ | Hangyeong › Jeju | 5 |
| Bois de Hallim (36) ⚠️ | Hallim › Jeju | 5 |
| Bois de Songsan-dong ⚠️ | Songsan-dong › Seogwipo-si | 4 |
| Bois de Hangyeong (2) ⚠️ | Hangyeong › Jeju | 4 |
| Bois de Andeok (2) ⚠️ | Andeok › Seogwipo-si | 4 |
| Bois de Namwon (3) ⚠️ | Namwon › Seogwipo-si | 4 |
| Bois de Hallim (6) ⚠️ | Hallim › Jeju | 4 |
| Bois de Nohyeong-dong (3) ⚠️ | Nohyeong-dong › Jeju | 4 |
| Bois de Andeok (6) ⚠️ | Andeok › Seogwipo-si | 4 |
| Bois de Yeongcheon-dong (3) ⚠️ | Yeongcheon-dong › Seogwipo-si | 4 |
| Bois de Gujwa (15) ⚠️ | Gujwa › Jeju | 4 |
| Bois de Jocheon (26) ⚠️ | Jocheon › Jeju | 4 |
| Bois de Aewol (29) ⚠️ | Aewol › Jeju | 4 |
| Bois de Hallim (16) ⚠️ | Hallim › Jeju | 4 |
| Bois de Nohyeong-dong (9) ⚠️ | Nohyeong-dong › Jeju | 4 |
| Bois de Hallim (19) ⚠️ | Hallim › Jeju | 4 |
| Bois de Nohyeong-dong (14) ⚠️ | Nohyeong-dong › Jeju | 4 |
| Bois de Nohyeong-dong (15) ⚠️ | Nohyeong-dong › Jeju | 4 |
| 송악공원 Songak Park ⚠️ | Daejeong › Seogwipo-si | 4 |
| Camellia Hill Arboretum ⚠️ | Andeok › Seogwipo-si | 4 |
| Bois de Chuja (13) ⚠️ | Chuja › Jeju | 4 |
| Bois de Hallim (26) ⚠️ | Hallim › Jeju | 4 |
| 권제오름 ⚠️ | Ara-dong › Jeju | 4 |
| Bois de Yeongcheon-dong (6) ⚠️ | Yeongcheon-dong › Seogwipo-si | 4 |
| Bois de Hangyeong (13) ⚠️ | Hangyeong › Jeju | 4 |
| Bois de Namwon (8) ⚠️ | Namwon › Seogwipo-si | 4 |
| Bois de Songsan-dong (10) ⚠️ | Songsan-dong › Seogwipo-si | 4 |
| Bois de Hallim (31) ⚠️ | Hallim › Jeju | 4 |
| Bois de Gujwa (41) ⚠️ | Gujwa › Jeju | 4 |
| Bois de Pyoseon (13) ⚠️ | Pyoseon › Seogwipo-si | 4 |
| Bois de Namwon (9) ⚠️ | Namwon › Seogwipo-si | 4 |
| Bois de Seongsan (17) ⚠️ | Seongsan › Seogwipo-si | 4 |
| Bois de Aewol (70) ⚠️ | Aewol › Jeju | 4 |
| Bois de Udo (3) ⚠️ | Udo › Jeju | 4 |
| Sinsan Park ⚠️ | Ildo 2(i)-dong › Jeju | 3 |
| Forêt de Seongsan (2) ⚠️ | Seongsan › Seogwipo-si | 3 |
| Bois de Daejeong (3) ⚠️ | Daejeong › Seogwipo-si | 3 |
| Bois de Hallim (2) ⚠️ | Hallim › Jeju | 3 |
| Bois de Dodu-dong ⚠️ | Dodu-dong › Jeju | 3 |
| Bois de Hallim (5) ⚠️ | Hallim › Jeju | 3 |
| Bois de Aewol (16) ⚠️ | Aewol › Jeju | 3 |
| Bois de Namwon (4) ⚠️ | Namwon › Seogwipo-si | 3 |
| Bois de Andeok (7) ⚠️ | Andeok › Seogwipo-si | 3 |
| Bois de Andeok (18) ⚠️ | Andeok › Seogwipo-si | 3 |
| Bois de Daecheon-dong (2) ⚠️ | Jungmun-dong › Seogwipo-si | 3 |
| Bois de Andeok (19) ⚠️ | Andeok › Seogwipo-si | 3 |
| Bois de Seongsan (8) ⚠️ | Seongsan › Seogwipo-si | 3 |
| Bois de Aewol (25) ⚠️ | Aewol › Jeju | 3 |
| Bois de Jocheon (24) ⚠️ | Jocheon › Jeju | 3 |
| Bois de Daecheon-dong (4) ⚠️ | Daecheon-dong › Seogwipo-si | 3 |
| Bois de Hwabuk-dong (3) ⚠️ | Hwabuk-dong › Jeju | 3 |
| Bois de Bonggae-dong (3) ⚠️ | Bonggae-dong › Jeju | 3 |
| Bois de Aewol (36) ⚠️ | Aewol › Jeju | 3 |
| Bois de Yeon-dong (4) ⚠️ | Yeon-dong › Jeju | 3 |
| Bois de Ara-dong (8) ⚠️ | Ara-dong › Jeju | 3 |
| Bois de Nohyeong-dong (17) ⚠️ | Nohyeong-dong › Jeju | 3 |
| Bois de Nohyeong-dong (18) ⚠️ | Nohyeong-dong › Jeju | 3 |
| Forêt de Daecheon-dong ⚠️ | Daecheon-dong › Seogwipo-si | 3 |
| Bois de Gujwa (32) ⚠️ | Gujwa › Jeju | 3 |
| Bois de Chuja ⚠️ | Chuja › Jeju | 3 |
| Bois de Chuja (2) ⚠️ | Chuja › Jeju | 3 |
| Bois de Chuja (9) ⚠️ | Chuja › Jeju | 3 |
| Bois de Chuja (11) ⚠️ | Chuja › Jeju | 3 |
| Susan Sports Park ⚠️ | Seongsan › Seogwipo-si | 3 |
| Bois de Jocheon (52) ⚠️ | Jocheon › Jeju | 3 |
| Bois de Aewol (57) ⚠️ | Aewol › Jeju | 3 |
| Bois de Gujwa (43) ⚠️ | Gujwa › Jeju | 3 |
| Bois de Gujwa (53) ⚠️ | Gujwa › Jeju | 3 |
| Bois de Seongsan (15) ⚠️ | Seongsan › Seogwipo-si | 3 |
| Bois de Namwon (14) ⚠️ | Namwon › Seogwipo-si | 3 |
| Bois de Namwon (19) ⚠️ | Namwon › Seogwipo-si | 3 |
| Bois de Ara-dong (14) ⚠️ | Ara-dong › Jeju | 3 |
| Bois de Namwon (20) ⚠️ | Namwon › Seogwipo-si | 3 |
| Bois de Gujwa (77) ⚠️ | Gujwa › Jeju | 3 |
| Bois de Samyang-dong (4) ⚠️ | Samyang-dong › Jeju | 3 |
| Bois de Jungmun-dong (13) ⚠️ | Jungmun-dong › Seogwipo-si | 3 |
| Bois de Ora-dong (10) ⚠️ | Ora-dong › Jeju | 3 |
| Bois de Hangyeong ⚠️ | Hangyeong › Jeju | 2 |
| Bois de Hallim (3) ⚠️ | Hallim › Jeju | 2 |
| 금산공원 ⚠️ | Aewol › Jeju | 2 |
| Bois de Aewol (3) ⚠️ | Aewol › Jeju | 2 |
| Bois de Aewol (5) ⚠️ | Aewol › Jeju | 2 |
| Bois de Aewol (7) ⚠️ | Aewol › Jeju | 2 |
| 한마음근린공원 ⚠️ | Ido 2(i)-dong › Jeju | 2 |
| Bois de Aewol (15) ⚠️ | Aewol › Jeju | 2 |
| Bois de Nohyeong-dong (2) ⚠️ | Aewol › Jeju | 2 |
| Bois de Nohyeong-dong (6) ⚠️ | Oedo-dong › Jeju | 2 |
| Bois de Jocheon (15) ⚠️ | Jocheon › Jeju | 2 |
| Bois de Hangyeong (5) ⚠️ | Hangyeong › Jeju | 2 |
| Bois de Yerae-dong (3) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Bois de Daecheon-dong ⚠️ | Daecheon-dong › Seogwipo-si | 2 |
| Bois de Andeok (16) ⚠️ | Andeok › Seogwipo-si | 2 |
| Bois de Yerae-dong (9) ⚠️ | Andeok › Seogwipo-si | 2 |
| Bois de Yerae-dong (11) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Bois de Ara-dong ⚠️ | Ara-dong › Jeju | 2 |
| Bois de Gujwa (21) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Seongsan (9) ⚠️ | Seongsan › Seogwipo-si | 2 |
| Bois de Namwon (6) ⚠️ | Namwon › Seogwipo-si | 2 |
| Bois de Aewol (20) ⚠️ | Aewol › Jeju | 2 |
| Bois de Aewol (27) ⚠️ | Aewol › Jeju | 2 |
| Bois de Daecheon-dong (3) ⚠️ | Daecheon-dong › Seogwipo-si | 2 |
| Bois de Hwabuk-dong (2) ⚠️ | Hwabuk-dong › Jeju | 2 |
| Bois de Ara-dong (3) ⚠️ | Ara-dong › Jeju | 2 |
| Bois de Bonggae-dong (2) ⚠️ | Bonggae-dong › Jeju | 2 |
| Bois de Bonggae-dong (4) ⚠️ | Bonggae-dong › Jeju | 2 |
| Bois de Gujwa (24) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Aewol (30) ⚠️ | Aewol › Jeju | 2 |
| Bois de Aewol (37) ⚠️ | Aewol › Jeju | 2 |
| Bois de Hallim (15) ⚠️ | Hallim › Jeju | 2 |
| Bois de Yerae-dong (12) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Bois de Hangyeong (9) ⚠️ | Hangyeong › Jeju | 2 |
| Bois de Ildo 2(i)-dong (2) ⚠️ | Ildo 2(i)-dong › Jeju | 2 |
| 노형1근린공원 ⚠️ | Nohyeong-dong › Jeju | 2 |
| Bois de Hallim (17) ⚠️ | Hallim › Jeju | 2 |
| Bois de Hallim (18) ⚠️ | Hallim › Jeju | 2 |
| Bois de Ora-dong (6) ⚠️ | Ora-dong › Jeju | 2 |
| Bois de Daejeong (7) ⚠️ | Daejeong › Seogwipo-si | 2 |
| Bois de Aewol (39) ⚠️ | Aewol › Jeju | 2 |
| Bois de Jocheon (40) ⚠️ | Jocheon › Jeju | 2 |
| Bois de Ora-dong (7) ⚠️ | Ora-dong › Jeju | 2 |
| Bois de Oedo-dong (5) ⚠️ | Oedo-dong › Jeju | 2 |
| 제주별빛누리공원 ⚠️ | Ara-dong › Jeju | 2 |
| 제주어린이교통공원 ⚠️ | Bonggae-dong › Jeju | 2 |
| Bois de Jocheon (48) ⚠️ | Jocheon › Jeju | 2 |
| Bois de Cheonji-dong (2) ⚠️ | Cheonji-dong › Seogwipo-si | 2 |
| Bois de Songsan-dong (9) ⚠️ | Songsan-dong › Seogwipo-si | 2 |
| Bois de Chuja (10) ⚠️ | Chuja › Jeju | 2 |
| Bois de Hallim (25) ⚠️ | Hallim › Jeju | 2 |
| 모란공원 ⚠️ | Hwabuk-dong › Jeju | 2 |
| Parc de Yeon-dong (11) ⚠️ | Yeon-dong › Jeju | 2 |
| Bois de Yerae-dong (22) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Bois de Yerae-dong (23) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Parc de Nohyeong-dong (5) ⚠️ | Nohyeong-dong › Jeju | 2 |
| Bois de Daeryun-dong (3) ⚠️ | Daeryun-dong › Seogwipo-si | 2 |
| Bois de Chuja (17) ⚠️ | Chuja › Jeju | 2 |
| Bois de Yerae-dong (24) ⚠️ | Yerae-dong › Seogwipo-si | 2 |
| Bois de Gujwa (38) ⚠️ | Gujwa › Jeju | 2 |
| Forêt de Gujwa (4) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Jocheon (50) ⚠️ | Jocheon › Jeju | 2 |
| Bois de Aewol (40) ⚠️ | Aewol › Jeju | 2 |
| Bois de Daecheon-dong (8) ⚠️ | Daecheon-dong › Seogwipo-si | 2 |
| Parc de Daeryun-dong (2) ⚠️ | Daeryun-dong › Seogwipo-si | 2 |
| Bois de Aewol (44) ⚠️ | Aewol › Jeju | 2 |
| Bois de Jocheon (51) ⚠️ | Jocheon › Jeju | 2 |
| Bois de Nohyeong-dong (25) ⚠️ | Nohyeong-dong › Jeju | 2 |
| Bois de Aewol (53) ⚠️ | Aewol › Jeju | 2 |
| Bois de Gujwa (44) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Aewol (64) ⚠️ | Aewol › Jeju | 2 |
| Bois de Pyoseon (15) ⚠️ | Pyoseon › Seogwipo-si | 2 |
| Bois de Gujwa (69) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Gujwa (70) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Chuja (22) ⚠️ | Chuja › Jeju | 2 |
| Bois de Pyoseon (21) ⚠️ | Pyoseon › Seogwipo-si | 2 |
| Bois de Namwon (17) ⚠️ | Namwon › Seogwipo-si | 2 |
| Bois de Gujwa (74) ⚠️ | Gujwa › Jeju | 2 |
| Bois de Aewol (69) ⚠️ | Aewol › Jeju | 2 |
| Bois de Namwon (21) ⚠️ | Namwon › Seogwipo-si | 2 |
| Forêt de Yerae-dong (5) ⚠️ | Jungmun-dong › Seogwipo-si | 2 |
| Bois de Aewol (71) ⚠️ | Aewol › Jeju | 2 |
| Bois de Udo (2) ⚠️ | Udo › Jeju | 2 |
| Bois de Daecheon-dong (15) ⚠️ | Daecheon-dong › Seogwipo-si | 2 |
| Parc de Nohyeong-dong ⚠️ | Nohyeong-dong › Jeju | 1 |
| Bois de Yeon-dong (3) ⚠️ | Yeon-dong › Jeju | 1 |
| Forêt de Yerae-dong ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Forêt de Yerae-dong (2) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Forêt de Yerae-dong (3) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Forêt de Yerae-dong (4) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| 삼성혈 ⚠️ | Ido 1(il)-dong › Jeju | 1 |
| 수운근린 공원 ⚠️ | Ido 2(i)-dong › Jeju | 1 |
| Parc de Pyoseon ⚠️ | Pyoseon › Seogwipo-si | 1 |
| Forêt de Yeongcheon-dong ⚠️ | Yeongcheon-dong › Seogwipo-si | 1 |
| Forêt de Namwon (2) ⚠️ | Namwon › Seogwipo-si | 1 |
| Bois de Namwon ⚠️ | Namwon › Seogwipo-si | 1 |
| Bois de Seongsan (3) ⚠️ | Seongsan › Seogwipo-si | 1 |
| Bois de Daejeong (4) ⚠️ | Daejeong › Seogwipo-si | 1 |
| Bois de Gujwa (7) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Gujwa (8) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Hallim (8) ⚠️ | Hallim › Jeju | 1 |
| Bois de Aewol (12) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (13) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (18) ⚠️ | Aewol › Jeju | 1 |
| Bois de Oedo-dong ⚠️ | Oedo-dong › Jeju | 1 |
| Bois de Oedo-dong (2) ⚠️ | Oedo-dong › Jeju | 1 |
| Bois de Songsan-dong (3) ⚠️ | Songsan-dong › Seogwipo-si | 1 |
| Bois de Yerae-dong ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Andeok (9) ⚠️ | Andeok › Seogwipo-si | 1 |
| Bois de Andeok (10) ⚠️ | Andeok › Seogwipo-si | 1 |
| Bois de Andeok (11) ⚠️ | Andeok › Seogwipo-si | 1 |
| Bois de Yerae-dong (5) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Yerae-dong (7) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Yerae-dong (10) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Jocheon (16) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jocheon (18) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jungmun-dong (5) ⚠️ | Jungmun-dong › Seogwipo-si | 1 |
| Bois de Jungmun-dong (8) ⚠️ | Jungmun-dong › Seogwipo-si | 1 |
| 서귀포자연휴양림 ⚠️ | Jungmun-dong › Seogwipo-si | 1 |
| Bois de Ara-dong (2) ⚠️ | Ara-dong › Jeju | 1 |
| Bois de Hallim (10) ⚠️ | Hallim › Jeju | 1 |
| Bois de Jocheon (25) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Oedo-dong (3) ⚠️ | Oedo-dong › Jeju | 1 |
| Bois de Ora-dong (2) ⚠️ | Ora-dong › Jeju | 1 |
| Bois de Ara-dong (4) ⚠️ | Ara-dong › Jeju | 1 |
| Bois de Hallim (14) ⚠️ | Hallim › Jeju | 1 |
| Sammu Park ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Hangyeong (6) ⚠️ | Hangyeong › Jeju | 1 |
| Bois de Hangyeong (8) ⚠️ | Hangyeong › Jeju | 1 |
| Bois de Aewol (31) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (32) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (33) ⚠️ | Aewol › Jeju | 1 |
| Bois de Ara-dong (7) ⚠️ | Ara-dong › Jeju | 1 |
| Bois de Songsan-dong (8) ⚠️ | Songsan-dong › Seogwipo-si | 1 |
| Bois de Yeongcheon-dong (5) ⚠️ | Yeongcheon-dong › Seogwipo-si | 1 |
| Bois de Aewol (38) ⚠️ | Aewol › Jeju | 1 |
| Bois de Nohyeong-dong (16) ⚠️ | Nohyeong-dong › Jeju | 1 |
| Bois de Jocheon (36) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jocheon (38) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jocheon (39) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jocheon (46) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Pyoseon (10) ⚠️ | Pyoseon › Seogwipo-si | 1 |
| Bois de Dodu-dong (2) ⚠️ | Dodu-dong › Jeju | 1 |
| Bois de Yeon-dong (5) ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Dodu-dong (3) ⚠️ | Dodu-dong › Jeju | 1 |
| Bois de Yongdam 2(i)-dong (2) ⚠️ | Yongdam 2(i)-dong › Jeju | 1 |
| Bois de Yongdam 2(i)-dong (3) ⚠️ | Yongdam 2(i)-dong › Jeju | 1 |
| Nohyung Park ⚠️ | Nohyeong-dong › Jeju | 1 |
| Bois de Oedo-dong (4) ⚠️ | Oedo-dong › Jeju | 1 |
| Bois de Hangyeong (10) ⚠️ | Hangyeong › Jeju | 1 |
| Bois de Hangyeong (12) ⚠️ | Hangyeong › Jeju | 1 |
| Parc de Andeok ⚠️ | Andeok › Seogwipo-si | 1 |
| Bois de Yerae-dong (14) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Hallim (23) ⚠️ | Hallim › Jeju | 1 |
| 해거름마을공원 ⚠️ | Hangyeong › Jeju | 1 |
| Bois de Gujwa (31) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Daejeong (11) ⚠️ | Daejeong › Seogwipo-si | 1 |
| Bois de Chuja (14) ⚠️ | Chuja › Jeju | 1 |
| Bois de Chuja (15) ⚠️ | Chuja › Jeju | 1 |
| 정모시공원 ⚠️ | Jeongbang-dong › Seogwipo-si | 1 |
| Parc de Nohyeong-dong (2) ⚠️ | Nohyeong-dong › Jeju | 1 |
| Parc de Daecheon-dong ⚠️ | Daecheon-dong › Seogwipo-si | 1 |
| Forêt de Ara-dong (4) ⚠️ | Ara-dong › Jeju | 1 |
| Parc de Ara-dong (2) ⚠️ | Ara-dong › Jeju | 1 |
| Parc de Yeon-dong (10) ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Andeok (23) ⚠️ | Andeok › Seogwipo-si | 1 |
| Bois de Yerae-dong (18) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Bois de Yerae-dong (21) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Parc de Yerae-dong (14) ⚠️ | Yerae-dong › Seogwipo-si | 1 |
| Forêt de Daejeong ⚠️ | Daejeong › Seogwipo-si | 1 |
| Samdalli Sports Park ⚠️ | Seongsan › Seogwipo-si | 1 |
| Sinpung Leports Park ⚠️ | Seongsan › Seogwipo-si | 1 |
| Sinheung 2(i)-ri Sports Park ⚠️ | Namwon › Seogwipo-si | 1 |
| Bois de Hallim (28) ⚠️ | Hallim › Jeju | 1 |
| Seongsanpo Beach Park ⚠️ | Seongsan › Seogwipo-si | 1 |
| Bois de Jungmun-dong (9) ⚠️ | Jungmun-dong › Seogwipo-si | 1 |
| Bois de Nohyeong-dong (22) ⚠️ | Nohyeong-dong › Jeju | 1 |
| Bois de Daejeong (13) ⚠️ | Daejeong › Seogwipo-si | 1 |
| 방일리 공원 ⚠️ | Nohyeong-dong › Jeju | 1 |
| Bois de Gujwa (39) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Udo ⚠️ | Udo › Jeju | 1 |
| Parc de Ara-dong (4) ⚠️ | Ara-dong › Jeju | 1 |
| Parc de Ido 2(i)-dong ⚠️ | Ido 2(i)-dong › Jeju | 1 |
| Bois de Daejeong (14) ⚠️ | Daejeong › Seogwipo-si | 1 |
| Parc de Geonip-dong ⚠️ | Geonip-dong › Jeju | 1 |
| Parc de Daecheon-dong (3) ⚠️ | Daecheon-dong › Seogwipo-si | 1 |
| Forêt de Udo (11) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (18) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (41) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (47) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (51) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (53) ⚠️ | Udo › Jeju | 1 |
| Forêt de Udo (57) ⚠️ | Udo › Jeju | 1 |
| 이도근린공원 ⚠️ | Ido 2(i)-dong › Jeju | 1 |
| Bois de Ara-dong (13) ⚠️ | Ara-dong › Jeju | 1 |
| Bois de Jocheon (53) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Jocheon (55) ⚠️ | Jocheon › Jeju | 1 |
| Bois de Aewol (45) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (51) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (55) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (56) ⚠️ | Aewol › Jeju | 1 |
| Bois de Aewol (59) ⚠️ | Aewol › Jeju | 1 |
| Bois de Gujwa (42) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Gujwa (48) ⚠️ | Gujwa › Jeju | 1 |
| 비밀의숲 ⚠️ | Gujwa › Jeju | 1 |
| Bois de Gujwa (51) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Gujwa (58) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Gujwa (59) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Daecheon-dong (11) ⚠️ | Daecheon-dong › Seogwipo-si | 1 |
| Bois de Jungmun-dong (12) ⚠️ | Jungmun-dong › Seogwipo-si | 1 |
| Bois de Gujwa (67) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Seongsan (16) ⚠️ | Seongsan › Seogwipo-si | 1 |
| Bois de Seongsan (19) ⚠️ | Seongsan › Seogwipo-si | 1 |
| Bois de Chuja (20) ⚠️ | Chuja › Jeju | 1 |
| Bois de Chuja (21) ⚠️ | Chuja › Jeju | 1 |
| Bois de Chuja (23) ⚠️ | Chuja › Jeju | 1 |
| Bois de Pyoseon (18) ⚠️ | Pyoseon › Seogwipo-si | 1 |
| Bois de Pyoseon (19) ⚠️ | Pyoseon › Seogwipo-si | 1 |
| Bois de Pyoseon (20) ⚠️ | Pyoseon › Seogwipo-si | 1 |
| Bois de Yeon-dong (9) ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Yeon-dong (11) ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Yeon-dong (16) ⚠️ | Yeon-dong › Jeju | 1 |
| Bois de Bonggae-dong (6) ⚠️ | Bonggae-dong › Jeju | 1 |
| 문부 공원 ⚠️ | Donghong-dong › Seogwipo-si | 1 |
| 태평근린공원 ⚠️ | Donghong-dong › Seogwipo-si | 1 |
| Bois de Yeon-dong (17) ⚠️ | Yeon-dong › Jeju | 1 |
| Forêt de Yeongcheon-dong (4) ⚠️ | Yeongcheon-dong › Seogwipo-si | 1 |
| Parc de Ido 2(i)-dong (8) ⚠️ | Ido 2(i)-dong › Jeju | 1 |
| Parc de Hwabuk-dong (2) ⚠️ | Hwabuk-dong › Jeju | 1 |
| Bois de Gujwa (73) ⚠️ | Gujwa › Jeju | 1 |
| Bois de Seongsan (26) ⚠️ | Seongsan › Seogwipo-si | 1 |
| 망동산공원 ⚠️ | Hwabuk-dong › Jeju | 1 |
| 금산 생태원 ⚠️ | Geonip-dong › Jeju | 1 |
| Jeju Mokgwana ⚠️ | Samdo 2(i)-dong › Jeju | 1 |
| Parc de Oedo-dong (8) ⚠️ | Oedo-dong › Jeju | 1 |
| Parc de Aewol (3) ⚠️ | Aewol › Jeju | 1 |
| 어영공원 ⚠️ | Yongdam 2(i)-dong › Jeju | 1 |
| Bois de Iho-dong (2) ⚠️ | Iho-dong › Jeju | 1 |
| Bois de Jocheon (62) ⚠️ | Jocheon › Jeju | 1 |

422 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 852 parc(s) hors de la fenêtre 10–125 cellules (840 trop petit(s), 12 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 169 |
| military | 39 |
| prison | 3 |
| **Total déclaré** | **211** |
| dont dans une zone de ce territoire | 208 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Pyoseon | 62 |
| Yongdam 2(i)-dong | 61 |
| Dodu-dong | 46 |
| Daecheon-dong | 13 |
| Daejeong | 9 |
| Yeongcheon-dong | 7 |
| Ara-dong | 4 |
| Ora-dong | 3 |
| Yeon-dong | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
