# Hong Kong

Pack `hk-hong-kong` · version 1.1.0 · grille 200 m · Hong Kong

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 31 816 |
| dont restreintes (aéroport, militaire, prison) | 1 339 |
| dont sans chemin (aucune voie à moins de 60 m) | 918 |
| dont en forêt, sans chemin non plus | 1 476 |
| dont traversées par un cours d'eau, sans chemin non plus | 429 |
| Cellules retirées par le masque d'eau | 49 006 |
| Villes | 18 |
| Arrondissements et quartiers | 0 |
| Îles | 3 |
| Parcs | 17 112 |
| Repères pratiques | 16 098 |
| Lignes de transport en commun | 1 856 |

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
| Kowloon | 1 378 | somme de 5 villes |
| Nouveaux Territoires | 28 090 | somme de 9 villes |
| Île de Hong Kong | 2 349 | somme de 4 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (18)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Islands District | 19 436 | 14 062 | 5 374 | 496 | **4 878** | 318 (7 %) | 1200 |
| Tai Po District | 10 026 | 6 005 | 4 021 | 0 | **4 021** | 123 (3 %) | 4186 |
| North District | 5 443 | 1 489 | 3 954 | 10 | **3 944** | 139 (4 %) | 3396 |
| Yuen Long District | 5 516 | 1 617 | 3 899 | 141 | **3 758** | 75 (2 %) | 2260 |
| Sai Kung District | 22 500 | 18 647 | 3 853 | 0 | **3 853** | 198 (5 %) | 821 |
| Tuen Mun District | 5 528 | 3 034 | 2 494 | 625 | **1 869** | 27 (1 %) | 758 |
| Sha Tin District | 2 189 | 197 | 1 992 | 0 | **1 992** | 1 (0 %) | 945 |
| Tsuen Wan District | 2 473 | 655 | 1 818 | 0 | **1 818** | 30 (2 %) | 776 |
| Southern District | 2 778 | 1 645 | 1 133 | 39 | **1 094** | 6 (1 %) | 320 |
| Kwai Tsing District | 1 459 | 774 | 685 | 0 | **685** |  | 597 |
| Eastern District | 772 | 241 | 531 | 0 | **531** |  | 128 |
| Central and Western District | 572 | 203 | 369 | 0 | **369** |  | 177 |
| Kwun Tong District | 413 | 82 | 331 | 0 | **331** |  | 250 |
| Wan Chai District | 365 | 49 | 316 | 0 | **316** |  | 164 |
| Kowloon City District | 422 | 130 | 292 | 0 | **292** |  | 288 |
| Sham Shui Po District | 314 | 40 | 274 | 28 | **246** |  | 364 |
| Wong Tai Sin District | 274 | 0 | 274 | 0 | **274** | 1 (0 %) | 212 |
| Yau Tsim Mong District | 343 | 136 | 207 | 0 | **207** |  | 181 |

## Parcs (17112)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Sai Kung District (706) ⚠️ | Sai Kung District › Nouveaux Territoires | 936 |
| Bois de Yuen Long District (2128) ⚠️ | Yuen Long District › Nouveaux Territoires | 607 |
| Bois de Tsuen Wan District (693) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 557 |
| Bois de Sai Kung District (691) ⚠️ | Sai Kung District › Nouveaux Territoires | 516 |
| Bois de Tai Po District (4030) ⚠️ | Tai Po District › Nouveaux Territoires | 283 |
| Bois de Tai Po District (4023) ⚠️ | Tai Po District › Nouveaux Territoires | 244 |
| Bois de Tai Po District (4028) ⚠️ | Tai Po District › Nouveaux Territoires | 234 |
| Bois de Tai Po District (4031) ⚠️ | Tai Po District › Nouveaux Territoires | 227 |
| Bois de Sha Tin District (832) ⚠️ | Sha Tin District › Nouveaux Territoires | 226 |
| Bois de Eastern District (52) ⚠️ | Eastern District › Île de Hong Kong | 210 |
| Bois de Sai Kung District (5) ⚠️ | Sai Kung District › Nouveaux Territoires | 197 |
| Bois de Sai Kung District (689) ⚠️ | Sai Kung District › Nouveaux Territoires | 195 |
| Bois de Sha Tin District (853) ⚠️ | Sha Tin District › Nouveaux Territoires | 173 |
| Bois de Sha Tin District (851) ⚠️ | Sha Tin District › Nouveaux Territoires | 149 |
| Bois de Islands District (1086) ⚠️ | Islands District › Nouveaux Territoires | 135 |
| Bois de Islands District (1067) | Islands District › Nouveaux Territoires | 120 |
| Bois de Islands District (1076) | Islands District › Nouveaux Territoires | 102 |
| Bois de Islands District (1066) | Islands District › Nouveaux Territoires | 99 |
| Bois de Sha Tin District (847) | Sha Tin District › Nouveaux Territoires | 99 |
| Bois de Sha Tin District (833) | Sha Tin District › Nouveaux Territoires | 96 |
| Bois de Sai Kung District (23) | Sai Kung District › Nouveaux Territoires | 95 |
| Bois de North District (29) | North District › Nouveaux Territoires | 90 |
| Bois de Islands District (1068) | Islands District › Nouveaux Territoires | 90 |
| Bois de Islands District (1087) | Islands District › Nouveaux Territoires | 83 |
| Bois de Islands District (83) | Islands District › Nouveaux Territoires | 79 |
| Bois de North District (3246) | North District › Nouveaux Territoires | 78 |
| Bois de Sai Kung District (734) | Sai Kung District › Nouveaux Territoires | 78 |
| Bois de Sha Tin District (850) | Sha Tin District › Nouveaux Territoires | 77 |
| Bois de Sai Kung District (688) | Sai Kung District › Nouveaux Territoires | 73 |
| Bois de Kwai Tsing District (516) | Kwai Tsing District › Nouveaux Territoires | 63 |
| Bois de North District (11) | North District › Nouveaux Territoires | 62 |
| Bois de Southern District (47) | Southern District › Île de Hong Kong | 61 |
| Bois de Tai Po District (4035) | Tai Po District › Nouveaux Territoires | 61 |
| Bois de North District (3255) | North District › Nouveaux Territoires | 61 |
| Bois de Tai Po District (4098) | Tai Po District › Nouveaux Territoires | 61 |
| Bois de Southern District (235) | Southern District › Île de Hong Kong | 60 |
| Bois de Wan Chai District (94) | Wan Chai District › Île de Hong Kong | 59 |
| Bois de Central and Western District (113) | Central and Western District › Île de Hong Kong | 56 |
| Bois de Kwai Tsing District (512) | Kwai Tsing District › Nouveaux Territoires | 51 |
| Bois de Central and Western District (115) | Central and Western District › Île de Hong Kong | 49 |
| Bois de Islands District (605) | Islands District › Nouveaux Territoires | 48 |
| Bois de Sai Kung District (729) | Sai Kung District › Nouveaux Territoires | 46 |
| Bois de Islands District (1059) | Islands District › Nouveaux Territoires | 45 |
| Bois de Tai Po District (4027) | Tai Po District › Nouveaux Territoires | 43 |
| Bois de Islands District (1075) | Islands District › Nouveaux Territoires | 43 |
| Bois de Yuen Long District (2162) | Yuen Long District › Nouveaux Territoires | 43 |
| Bois de Islands District (94) | Islands District › Nouveaux Territoires | 42 |
| Bois de Yuen Long District (2136) | Yuen Long District › Nouveaux Territoires | 42 |
| Bois de Islands District (96) | Islands District › Nouveaux Territoires | 41 |
| Bois de North District (3265) | North District › Nouveaux Territoires | 39 |
| Bois de North District (16) | North District › Nouveaux Territoires | 38 |
| Bois de North District (3249) | North District › Nouveaux Territoires | 38 |
| Bois de Southern District (246) | Southern District › Île de Hong Kong | 34 |
| Bois de Tai Po District (4032) | Tai Po District › Nouveaux Territoires | 34 |
| Bois de Sai Kung District (728) | Sai Kung District › Nouveaux Territoires | 34 |
| Bois de Yuen Long District (2) | Yuen Long District › Nouveaux Territoires | 31 |
| Bois de Islands District (66) | Islands District › Nouveaux Territoires | 31 |
| Bois de Sai Kung District (690) | Sai Kung District › Nouveaux Territoires | 31 |
| Bois de North District (3271) | North District › Nouveaux Territoires | 31 |
| Bois de Tai Po District (787) | Tai Po District › Nouveaux Territoires | 30 |
| Bois de Sai Kung District (731) | Sai Kung District › Nouveaux Territoires | 30 |
| Bois de North District (652) | North District › Nouveaux Territoires | 29 |
| Bois de Tai Po District (1799) | Tai Po District › Nouveaux Territoires | 29 |
| Bois de Sai Kung District (208) | Sai Kung District › Nouveaux Territoires | 29 |
| Bois de Tai Po District (4073) | Tai Po District › Nouveaux Territoires | 29 |
| Bois de Islands District (1071) | Islands District › Nouveaux Territoires | 29 |
| Bois de Sha Tin District (852) | Sha Tin District › Nouveaux Territoires | 29 |
| Bois de Islands District (1069) | Islands District › Nouveaux Territoires | 28 |
| Bois de Yuen Long District (2158) | Yuen Long District › Nouveaux Territoires | 27 |
| Forêt de Islands District (23) | Islands District › Nouveaux Territoires | 25 |
| Bois de Tai Po District (4037) | Tai Po District › Nouveaux Territoires | 24 |
| Bois de Tai Po District (4056) | Tai Po District › Nouveaux Territoires | 24 |
| Bois de Central and Western District (112) | Central and Western District › Île de Hong Kong | 23 |
| Bois de Tai Po District (4046) | Tai Po District › Nouveaux Territoires | 23 |
| Bois de Southern District (250) | Southern District › Île de Hong Kong | 23 |
| Bois de Sha Tin District (843) | Sha Tin District › Nouveaux Territoires | 23 |
| Bois de North District (689) | North District › Nouveaux Territoires | 22 |
| Bois de Islands District (1062) | Islands District › Nouveaux Territoires | 22 |
| Bois de Sha Tin District (831) | Sha Tin District › Nouveaux Territoires | 21 |
| Bois de North District (3201) | North District › Nouveaux Territoires | 21 |
| Bois de Sai Kung District (709) | Sai Kung District › Nouveaux Territoires | 21 |
| Bois de North District (13) | North District › Nouveaux Territoires | 20 |
| Bois de Islands District (322) | Islands District › Nouveaux Territoires | 20 |
| Bois de Tai Po District (4033) | Tai Po District › Nouveaux Territoires | 20 |
| Bois de Sai Kung District (710) | Sai Kung District › Nouveaux Territoires | 20 |
| Bois de Tai Po District (4100) | Tai Po District › Nouveaux Territoires | 20 |
| Bois de North District (44) | North District › Nouveaux Territoires | 19 |
| Bois de Tuen Mun District (17) | Tuen Mun District › Nouveaux Territoires | 19 |
| Bois de Tai Po District (4025) | Tai Po District › Nouveaux Territoires | 19 |
| Bois de Islands District (1079) | Islands District › Nouveaux Territoires | 19 |
| Bois de Islands District (42) | Islands District › Nouveaux Territoires | 18 |
| Bois de Islands District (43) | Islands District › Nouveaux Territoires | 18 |
| Bois de Islands District (105) | Islands District › Nouveaux Territoires | 18 |
| Bois de Islands District (405) | Islands District › Nouveaux Territoires | 18 |
| Bois de Tsuen Wan District (684) | Tsuen Wan District › Nouveaux Territoires | 18 |
| Bois de Tai Po District (30) | Tai Po District › Nouveaux Territoires | 17 |
| Bois de Islands District (88) | Islands District › Nouveaux Territoires | 17 |
| Bois de Tuen Mun District (52) | Tuen Mun District › Nouveaux Territoires | 17 |
| Bois de Tuen Mun District (63) | Tuen Mun District › Nouveaux Territoires | 17 |
| Bois de Tuen Mun District (108) | Tuen Mun District › Nouveaux Territoires | 17 |
| Bois de Tai Po District (4038) | Tai Po District › Nouveaux Territoires | 17 |
| Bois de Islands District (136) | Islands District › Nouveaux Territoires | 16 |
| Bois de Tuen Mun District (24) | Tuen Mun District › Nouveaux Territoires | 16 |
| Bois de North District (710) | North District › Nouveaux Territoires | 16 |
| Bois de Islands District (383) | Islands District › Nouveaux Territoires | 16 |
| Bois de Sha Tin District (834) | Sha Tin District › Nouveaux Territoires | 16 |
| Bois de Tsuen Wan District (689) | Tsuen Wan District › Nouveaux Territoires | 16 |
| Bois de Islands District (1072) | Islands District › Nouveaux Territoires | 16 |
| Bois de North District (3263) | North District › Nouveaux Territoires | 16 |
| Bois de Tai Po District (27) | Tai Po District › Nouveaux Territoires | 15 |
| Bois de Tai Po District (33) | Tai Po District › Nouveaux Territoires | 15 |
| Forêt de Islands District (22) | Islands District › Nouveaux Territoires | 15 |
| Forêt de Islands District (24) | Islands District › Nouveaux Territoires | 15 |
| Bois de Tai Po District (48) | Tai Po District › Nouveaux Territoires | 15 |
| Bois de North District (398) | North District › Nouveaux Territoires | 15 |
| Bois de North District (686) | North District › Nouveaux Territoires | 15 |
| Bois de Tai Po District (1820) | Tai Po District › Nouveaux Territoires | 15 |
| Bois de Yuen Long District (2127) | Yuen Long District › Nouveaux Territoires | 15 |
| Bois de Tsuen Wan District (696) | Tsuen Wan District › Nouveaux Territoires | 15 |
| Bois de Islands District (1053) | Islands District › Nouveaux Territoires | 15 |
| Hong Kong Wetland Park | Yuen Long District › Nouveaux Territoires | 14 |
| Bois de Islands District (98) | Islands District › Nouveaux Territoires | 14 |
| Bois de Southern District (30) | Southern District › Île de Hong Kong | 14 |
| Bois de Tai Po District (61) | Tai Po District › Nouveaux Territoires | 14 |
| Bois de North District (850) | North District › Nouveaux Territoires | 14 |
| Bois de Southern District (233) | Southern District › Île de Hong Kong | 14 |
| Bois de Tai Po District (4086) | Tai Po District › Nouveaux Territoires | 14 |
| Bois de Sha Tin District (848) | Sha Tin District › Nouveaux Territoires | 14 |
| Bois de Tuen Mun District (6) | Tuen Mun District › Nouveaux Territoires | 13 |
| Bois de North District (38) | North District › Nouveaux Territoires | 13 |
| Bois de Islands District (188) | Islands District › Nouveaux Territoires | 13 |
| Bois de Islands District (191) | Islands District › Nouveaux Territoires | 13 |
| Bois de North District (289) | North District › Nouveaux Territoires | 13 |
| Bois de North District (290) | North District › Nouveaux Territoires | 13 |
| Bois de North District (530) | North District › Nouveaux Territoires | 13 |
| Bois de Tai Po District (1815) | Tai Po District › Nouveaux Territoires | 13 |
| Bois de Sai Kung District (45) | Sai Kung District › Nouveaux Territoires | 13 |
| Bois de Yuen Long District (2137) | Yuen Long District › Nouveaux Territoires | 13 |
| Bois de Tai Po District (4075) | Tai Po District › Nouveaux Territoires | 13 |
| Bois de Tai Po District (4096) | Tai Po District › Nouveaux Territoires | 13 |
| Bois de Tai Po District (4097) | Tai Po District › Nouveaux Territoires | 13 |
| Bois de Sha Tin District (841) | Sha Tin District › Nouveaux Territoires | 13 |
| Bois de Sha Tin District (857) | Sha Tin District › Nouveaux Territoires | 13 |
| Bois de Islands District (194) | Islands District › Nouveaux Territoires | 12 |
| Bois de Tai Po District (1812) | Tai Po District › Nouveaux Territoires | 12 |
| Bois de Tsuen Wan District (455) | Tsuen Wan District › Nouveaux Territoires | 12 |
| Bois de Islands District (624) | Islands District › Nouveaux Territoires | 12 |
| Bois de Tai Po District (4034) | Tai Po District › Nouveaux Territoires | 12 |
| Bois de Sha Tin District (849) | Sha Tin District › Nouveaux Territoires | 12 |
| Forêt de Eastern District (4) | Eastern District › Île de Hong Kong | 12 |
| Bois de Tuen Mun District (20) | Tuen Mun District › Nouveaux Territoires | 11 |
| Bois de North District (516) | North District › Nouveaux Territoires | 11 |
| Bois de North District (621) | North District › Nouveaux Territoires | 11 |
| Bois de North District (766) | North District › Nouveaux Territoires | 11 |
| Bois de Tai Po District (1816) | Tai Po District › Nouveaux Territoires | 11 |
| Bois de Islands District (347) | Islands District › Nouveaux Territoires | 11 |
| Bois de Islands District (429) | Islands District › Nouveaux Territoires | 11 |
| Bois de Islands District (792) | Islands District › Nouveaux Territoires | 11 |
| Bois de Wan Chai District (96) | Wan Chai District › Île de Hong Kong | 11 |
| Bois de Tsuen Wan District (708) | Tsuen Wan District › Nouveaux Territoires | 11 |
| Bois de Islands District (24) | Islands District › Nouveaux Territoires | 10 |
| Bois de Islands District (44) | Islands District › Nouveaux Territoires | 10 |
| Bois de North District (10) | North District › Nouveaux Territoires | 10 |
| Bois de Tai Po District (49) | Tai Po District › Nouveaux Territoires | 10 |
| Bois de Tai Po District (225) | Tai Po District › Nouveaux Territoires | 10 |
| Bois de Yuen Long District (30) | Yuen Long District › Nouveaux Territoires | 10 |
| Bois de Yuen Long District (41) | Yuen Long District › Nouveaux Territoires | 10 |
| Bois de North District (415) | North District › Nouveaux Territoires | 10 |
| Bois de Islands District (434) | Islands District › Nouveaux Territoires | 10 |
| Bois de Tsuen Wan District (466) | Tsuen Wan District › Nouveaux Territoires | 10 |
| Bois de Yuen Long District (2149) | Yuen Long District › Nouveaux Territoires | 10 |
| Bois de Islands District (1064) | Islands District › Nouveaux Territoires | 10 |
| Bois de Tai Po District (4055) | Tai Po District › Nouveaux Territoires | 10 |
| Bois de North District (3256) | North District › Nouveaux Territoires | 10 |
| Bois de Sha Tin District (3) ⚠️ | Sha Tin District › Nouveaux Territoires | 9 |
| Bois de North District (14) ⚠️ | North District › Nouveaux Territoires | 9 |
| Bois de Islands District (110) ⚠️ | Islands District › Nouveaux Territoires | 9 |
| Bois de Islands District (190) ⚠️ | Islands District › Nouveaux Territoires | 9 |
| Bois de Tai Po District (1819) ⚠️ | Tai Po District › Nouveaux Territoires | 9 |
| Bois de Islands District (357) ⚠️ | Islands District › Nouveaux Territoires | 9 |
| Bois de Southern District (243) ⚠️ | Southern District › Île de Hong Kong | 9 |
| Bois de Tai Po District (4076) ⚠️ | Tai Po District › Nouveaux Territoires | 9 |
| Bois de Southern District (248) ⚠️ | Southern District › Île de Hong Kong | 9 |
| Bois de Eastern District (53) ⚠️ | Eastern District › Île de Hong Kong | 9 |
| Bois de Sha Tin District (855) ⚠️ | Sha Tin District › Nouveaux Territoires | 9 |
| Kwai Chung Park ⚠️ | Kwai Tsing District › Nouveaux Territoires | 8 |
| Bois de Sai Kung District (7) ⚠️ | Sai Kung District › Nouveaux Territoires | 8 |
| Bois de Tsuen Wan District (30) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 8 |
| Bois de Tai Po District (19) ⚠️ | Tai Po District › Nouveaux Territoires | 8 |
| Bois de Islands District (134) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de North District (112) ⚠️ | North District › Nouveaux Territoires | 8 |
| Bois de Tuen Mun District (38) ⚠️ | Tuen Mun District › Nouveaux Territoires | 8 |
| Bois de Islands District (185) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de Islands District (204) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de North District (315) ⚠️ | North District › Nouveaux Territoires | 8 |
| Bois de North District (666) ⚠️ | North District › Nouveaux Territoires | 8 |
| Bois de Islands District (288) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de Tai Po District (1855) ⚠️ | Tai Po District › Nouveaux Territoires | 8 |
| Bois de Southern District (58) ⚠️ | Southern District › Île de Hong Kong | 8 |
| Bois de North District (1082) ⚠️ | North District › Nouveaux Territoires | 8 |
| Bois de Sai Kung District (224) ⚠️ | Sai Kung District › Nouveaux Territoires | 8 |
| Bois de Sai Kung District (235) ⚠️ | Sai Kung District › Nouveaux Territoires | 8 |
| Bois de Islands District (780) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de Tai Po District (4026) ⚠️ | Tai Po District › Nouveaux Territoires | 8 |
| Bois de Tuen Mun District (684) ⚠️ | Tuen Mun District › Nouveaux Territoires | 8 |
| Bois de Southern District (230) ⚠️ | Southern District › Île de Hong Kong | 8 |
| Bois de Southern District (237) ⚠️ | Southern District › Île de Hong Kong | 8 |
| Bois de Southern District (238) ⚠️ | Southern District › Île de Hong Kong | 8 |
| Bois de Islands District (1055) ⚠️ | Islands District › Nouveaux Territoires | 8 |
| Bois de Tai Po District (4061) ⚠️ | Tai Po District › Nouveaux Territoires | 8 |
| Bois de Sai Kung District (735) ⚠️ | Sai Kung District › Nouveaux Territoires | 8 |
| Bois de North District (3270) ⚠️ | North District › Nouveaux Territoires | 8 |
| Lai Chi Kok Park ⚠️ | Sham Shui Po District › Kowloon | 7 |
| Bois de Islands District (29) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de Sai Kung District (10) ⚠️ | Sai Kung District › Nouveaux Territoires | 7 |
| Bois de Tai Po District (13) ⚠️ | Tai Po District › Nouveaux Territoires | 7 |
| Bois de North District (12) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Islands District (95) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de North District (28) ⚠️ | North District › Nouveaux Territoires | 7 |
| Forêt de Islands District (11) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de Islands District (111) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de Islands District (137) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de North District (176) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Tuen Mun District (62) ⚠️ | Tuen Mun District › Nouveaux Territoires | 7 |
| Bois de North District (285) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Sai Kung District (29) ⚠️ | Sai Kung District › Nouveaux Territoires | 7 |
| Bois de North District (457) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de North District (462) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de North District (480) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de North District (607) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de North District (636) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Tai Po District (1785) ⚠️ | Tai Po District › Nouveaux Territoires | 7 |
| Bois de Sai Kung District (33) ⚠️ | Sai Kung District › Nouveaux Territoires | 7 |
| Bois de Sai Kung District (38) ⚠️ | Sai Kung District › Nouveaux Territoires | 7 |
| Bois de Southern District (50) ⚠️ | Southern District › Île de Hong Kong | 7 |
| Bois de Southern District (55) ⚠️ | Southern District › Île de Hong Kong | 7 |
| Bois de Eastern District (6) ⚠️ | Eastern District › Île de Hong Kong | 7 |
| Bois de Islands District (407) ⚠️ | Islands District › Nouveaux Territoires | 7 |
| Bois de Tsuen Wan District (219) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 7 |
| Bois de Tsuen Wan District (444) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 7 |
| Bois de North District (1209) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Southern District (171) ⚠️ | Southern District › Île de Hong Kong | 7 |
| Bois de Tai Po District (4024) ⚠️ | Tai Po District › Nouveaux Territoires | 7 |
| Bois de North District (3237) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de North District (3254) ⚠️ | North District › Nouveaux Territoires | 7 |
| Bois de Tsuen Wan District (707) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 7 |
| Kai Tak Sports Park ⚠️ | Kowloon City District › Kowloon | 7 |
| Bois de Southern District (255) ⚠️ | Southern District › Île de Hong Kong | 7 |
| Bois de Tai Po District (18) ⚠️ | Tai Po District › Nouveaux Territoires | 6 |
| Bois de Tai Po District (38) ⚠️ | Tai Po District › Nouveaux Territoires | 6 |
| Bois de North District (119) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (229) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de Yuen Long District (40) ⚠️ | Yuen Long District › Nouveaux Territoires | 6 |
| Bois de Tai Po District (1780) ⚠️ | Tai Po District › Nouveaux Territoires | 6 |
| Bois de North District (311) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (531) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (630) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (646) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (651) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (709) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de Sai Kung District (43) ⚠️ | Sai Kung District › Nouveaux Territoires | 6 |
| Bois de Sai Kung District (48) ⚠️ | Sai Kung District › Nouveaux Territoires | 6 |
| Bois de Tuen Mun District (113) ⚠️ | Tuen Mun District › Nouveaux Territoires | 6 |
| Bois de Tuen Mun District (115) ⚠️ | Tuen Mun District › Nouveaux Territoires | 6 |
| Bois de Tuen Mun District (122) ⚠️ | Yuen Long District › Nouveaux Territoires | 6 |
| Bois de Islands District (428) ⚠️ | Islands District › Nouveaux Territoires | 6 |
| Bois de North District (1080) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de Sai Kung District (205) ⚠️ | Sai Kung District › Nouveaux Territoires | 6 |
| Bois de Sai Kung District (664) ⚠️ | Sai Kung District › Nouveaux Territoires | 6 |
| Bois de Tsuen Wan District (692) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 6 |
| Bois de Tsuen Wan District (704) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 6 |
| Bois de Islands District (1061) ⚠️ | Islands District › Nouveaux Territoires | 6 |
| Bois de North District (3235) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de North District (3247) ⚠️ | North District › Nouveaux Territoires | 6 |
| Bois de Tai Po District (4091) ⚠️ | Tai Po District › Nouveaux Territoires | 6 |
| Bois de Sha Tin District (838) ⚠️ | Sha Tin District › Nouveaux Territoires | 6 |
| Bois de Islands District (1080) ⚠️ | Islands District › Nouveaux Territoires | 6 |
| Bois de Islands District (1085) ⚠️ | Islands District › Nouveaux Territoires | 6 |
| Bois de Southern District (252) ⚠️ | Southern District › Île de Hong Kong | 6 |
| Parc Victoria ⚠️ | Wan Chai District › Île de Hong Kong | 5 |
| Shing Mun Valley Park ⚠️ | Tsuen Wan District › Nouveaux Territoires | 5 |
| Bois de Yuen Long District (7) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de Southern District (4) ⚠️ | Southern District › Île de Hong Kong | 5 |
| Bois de Southern District (24) ⚠️ | Southern District › Île de Hong Kong | 5 |
| Bois de Islands District (79) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de North District (7) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Islands District (84) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de North District (19) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Tai Po District (32) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de Tai Po District (47) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de North District (177) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (257) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Yuen Long District (28) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de North District (302) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (303) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (399) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (402) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (434) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (604) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (605) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Tai Po District (1802) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de North District (673) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Tai Po District (1813) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de North District (753) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Sai Kung District (32) ⚠️ | Sai Kung District › Nouveaux Territoires | 5 |
| Bois de Sai Kung District (41) ⚠️ | Sai Kung District › Nouveaux Territoires | 5 |
| Bois de North District (792) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Southern District (48) ⚠️ | Southern District › Île de Hong Kong | 5 |
| Bois de Yuen Long District (502) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de Islands District (432) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Yuen Long District (791) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de Tsuen Wan District (441) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 5 |
| Bois de Islands District (537) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Central and Western District (20) ⚠️ | Central and Western District › Île de Hong Kong | 5 |
| Bois de Islands District (642) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Islands District (644) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de North District (2966) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Tuen Mun District (466) ⚠️ | Tuen Mun District › Nouveaux Territoires | 5 |
| Bois de Islands District (1051) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Tsuen Wan District (685) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 5 |
| Bois de Yuen Long District (2134) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de North District (3199) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (3200) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Southern District (231) ⚠️ | Southern District › Île de Hong Kong | 5 |
| Bois de Tai Po District (4041) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de Islands District (1057) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Islands District (1060) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de North District (3233) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de North District (3244) ⚠️ | North District › Nouveaux Territoires | 5 |
| Bois de Tai Po District (4093) ⚠️ | Tai Po District › Nouveaux Territoires | 5 |
| Bois de Sai Kung District (707) ⚠️ | Sai Kung District › Nouveaux Territoires | 5 |
| Bois de Yuen Long District (2157) ⚠️ | Yuen Long District › Nouveaux Territoires | 5 |
| Bois de Islands District (1082) ⚠️ | Islands District › Nouveaux Territoires | 5 |
| Bois de Tsuen Wan District (705) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 5 |
| Bois de Southern District (249) ⚠️ | Southern District › Île de Hong Kong | 5 |
| Bois de Sha Tin District (854) ⚠️ | Sha Tin District › Nouveaux Territoires | 5 |
| Kowloon Park ⚠️ | Yau Tsim Mong District › Kowloon | 4 |
| Inspiration Lake Recreation Centre ⚠️ | Tsuen Wan District › Nouveaux Territoires | 4 |
| Hong Kong Museum of the War of Resistance and Coastal Defence ⚠️ | Eastern District › Île de Hong Kong | 4 |
| Bois de Islands District (23) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (39) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Tsuen Wan District (33) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 4 |
| Bois de Southern District (23) ⚠️ | Southern District › Île de Hong Kong | 4 |
| Bois de Islands District (87) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (89) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (91) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (97) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (100) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de North District (18) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (32) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (33) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (35) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Tsuen Wan District (42) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 4 |
| Bois de Sha Tin District (15) ⚠️ | Sha Tin District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (40) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Forêt de Islands District (10) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (106) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Forêt de Islands District (14) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Forêt de Islands District (17) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Forêt de Islands District (27) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (107) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Forêt de Islands District (30) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (126) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (148) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (158) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (687) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (795) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de North District (175) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (180) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (188) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (214) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (235) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (322) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (352) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (421) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (479) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (599) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (647) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (1792) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de North District (669) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (713) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (718) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (66) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de North District (770) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (771) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Sai Kung District (40) ⚠️ | Sai Kung District › Nouveaux Territoires | 4 |
| Bois de Sai Kung District (50) ⚠️ | Sai Kung District › Nouveaux Territoires | 4 |
| Bois de Tuen Mun District (110) ⚠️ | Tuen Mun District › Nouveaux Territoires | 4 |
| Bois de Southern District (54) ⚠️ | Southern District › Île de Hong Kong | 4 |
| Bois de Tsuen Wan District (74) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (401) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (693) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Tuen Mun District (205) ⚠️ | Tuen Mun District › Nouveaux Territoires | 4 |
| Bois de Islands District (398) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (404) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (704) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Kwun Tong District (38) ⚠️ | Kwun Tong District › Kowloon | 4 |
| Bois de Sha Tin District (135) ⚠️ | Sha Tin District › Nouveaux Territoires | 4 |
| Bois de Islands District (500) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de North District (1078) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (1184) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de North District (1922) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Islands District (651) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Metro Park ⚠️ | Kowloon City District › Kowloon | 4 |
| Bois de Sha Tin District (665) ⚠️ | Sha Tin District › Nouveaux Territoires | 4 |
| Bois de Tsuen Wan District (586) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 4 |
| Bois de Islands District (941) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (948) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Islands District (1050) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Sai Kung District (687) ⚠️ | Sai Kung District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (2132) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de North District (3189) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (2141) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (2142) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (2152) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Southern District (234) ⚠️ | Southern District › Île de Hong Kong | 4 |
| Bois de Tai Po District (4029) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Southern District (247) ⚠️ | Southern District › Île de Hong Kong | 4 |
| Bois de Tai Po District (4036) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Islands District (1054) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Fung Shui Wood ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Islands District (1063) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (4062) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Sha Tin District (836) ⚠️ | Sha Tin District › Nouveaux Territoires | 4 |
| Bois de Tai Po District (4094) ⚠️ | Tai Po District › Nouveaux Territoires | 4 |
| Bois de Sai Kung District (708) ⚠️ | Sai Kung District › Nouveaux Territoires | 4 |
| Bois de Kwai Tsing District (518) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 4 |
| Bois de Islands District (1083) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de North District (3260) ⚠️ | North District › Nouveaux Territoires | 4 |
| Bois de Eastern District (51) ⚠️ | Eastern District › Île de Hong Kong | 4 |
| Bois de Islands District (1088) ⚠️ | Islands District › Nouveaux Territoires | 4 |
| Bois de Southern District (251) ⚠️ | Southern District › Île de Hong Kong | 4 |
| Wan Chai Temporary Promenade ⚠️ | Wan Chai District › Île de Hong Kong | 4 |
| Kai Tak Station Square ⚠️ | Kowloon City District › Kowloon | 4 |
| Bois de Yuen Long District (2165) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Bois de Yuen Long District (2167) ⚠️ | Yuen Long District › Nouveaux Territoires | 4 |
| Tin Shui Wai Park ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Kowloon Tsai Park ⚠️ | Kowloon City District › Kowloon | 3 |
| Hong Kong Park ⚠️ | Central and Western District › Île de Hong Kong | 3 |
| Yuen Chau Kok Park ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Stanley Ma Hang Park ⚠️ | Southern District › Île de Hong Kong | 3 |
| Lok Fu Park ⚠️ | Kowloon City District › Kowloon | 3 |
| Tai Po Waterfront Park ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Islands District (3) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Penfold Park ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Central Kwai Chung Park ⚠️ | Kwai Tsing District › Nouveaux Territoires | 3 |
| Wu Shan Recreation Playground ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Islands District (41) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Sha Tin District (4) ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Bois de Sha Tin District (5) ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Bois de Islands District (55) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (25) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de North District (17) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (43) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (46) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (62) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (64) ⚠️ | North District › Nouveaux Territoires | 3 |
| Forêt de Islands District (21) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de North District (84) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (100) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (123) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (138) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (164) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (213) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (273) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Islands District (192) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (61) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Kwun Tong District (17) ⚠️ | Kwun Tong District › Kowloon | 3 |
| Bois de North District (319) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (320) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (330) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (332) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (348) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (354) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (355) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (376) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (377) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (391) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Islands District (227) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de North District (401) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (456) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (591) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (594) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (622) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (655) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (1784) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (1796) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de North District (696) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (759) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (55) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de North District (764) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (773) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de North District (776) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (1832) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (86) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Islands District (256) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Islands District (257) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (44) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (51) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (152) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Islands District (304) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (95) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (332) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (57) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Islands District (307) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Islands District (311) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (102) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (183) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (166) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (692) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (185) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (186) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (187) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Tuen Mun District (214) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Islands District (390) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Sha Tin District (130) ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Bois de Islands District (431) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Wong Tai Sin District (35) ⚠️ | Wong Tai Sin District › Kowloon | 3 |
| Bois de Tsuen Wan District (516) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Islands District (615) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (2433) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (518) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Islands District (619) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (1407) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de North District (2306) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (2833) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (310) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Islands District (667) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Islands District (769) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Islands District (781) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Sha Tin District (663) ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Bois de Kwai Tsing District (450) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (585) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Siu Sai Wan Promenade ⚠️ | Eastern District › Île de Hong Kong | 3 |
| Bois de Tuen Mun District (486) ⚠️ | Tuen Mun District › Nouveaux Territoires | 3 |
| Bois de Islands District (925) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Kwun Tong District (145) ⚠️ | Kwun Tong District › Kowloon | 3 |
| Bois de Tsuen Wan District (683) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (686) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (690) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (691) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Wong Tai Sin District (166) ⚠️ | Wong Tai Sin District › Kowloon | 3 |
| Bois de Tsuen Wan District (695) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (701) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (702) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (2133) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (2135) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de North District (3194) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Yuen Long District (2151) ⚠️ | Yuen Long District › Nouveaux Territoires | 3 |
| Bois de Southern District (241) ⚠️ | Southern District › Île de Hong Kong | 3 |
| Bois de Southern District (244) ⚠️ | Southern District › Île de Hong Kong | 3 |
| Bois de Kwai Tsing District (513) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 3 |
| Bois de North District (3208) ⚠️ | North District › Nouveaux Territoires | 3 |
| Bois de Islands District (1056) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (4045) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| 下徑頂石林 ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (4072) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (4083) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Tai Po District (4085) ⚠️ | Tai Po District › Nouveaux Territoires | 3 |
| Bois de Islands District (1073) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Bois de Islands District (1084) ⚠️ | Islands District › Nouveaux Territoires | 3 |
| Tsuen Wan Park ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (717) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de Sai Kung District (732) ⚠️ | Sai Kung District › Nouveaux Territoires | 3 |
| Bois de North District (3262) ⚠️ | North District › Nouveaux Territoires | 3 |
| Siu Lek Yuen Road Playground ⚠️ | Sha Tin District › Nouveaux Territoires | 3 |
| Quarry Bay Park ⚠️ | Eastern District › Île de Hong Kong | 3 |
| Kai Tak Promenade ⚠️ | Kowloon City District › Kowloon | 3 |
| Bois de Tsuen Wan District (714) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Bois de Tsuen Wan District (726) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 3 |
| Sun Yat Sen Memorial Park ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Cherry Street Park ⚠️ | Yau Tsim Mong District › Kowloon | 2 |
| Sha Tin Park ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Shek Kip Mei Park ⚠️ | Sham Shui Po District › Kowloon | 2 |
| Morse Park No. 3 ⚠️ | Wong Tai Sin District › Kowloon | 2 |
| Bois de Central and Western District (2) ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Tuen Mun Park ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Lam Tin Park ⚠️ | Kwun Tong District › Kowloon | 2 |
| Ma Wan Park ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Aldrich Bay Park ⚠️ | Eastern District › Île de Hong Kong | 2 |
| Parc de Islands District (5) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Kowloon Bay Playground ⚠️ | Kwun Tong District › Kowloon | 2 |
| Choi Hei Road Park ⚠️ | Kwun Tong District › Kowloon | 2 |
| Laguna Park ⚠️ | Kwun Tong District › Kowloon | 2 |
| Butterfly Beach Park ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Ma On Shan Recreation Ground ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Sham Shui Po Park ⚠️ | Sham Shui Po District › Kowloon | 2 |
| Po Kong Village Road Park ⚠️ | Wong Tai Sin District › Kowloon | 2 |
| Yuen Long Park ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Tsuen Wan Riviera Park ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Hong Kong Velodrome Park ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Tsing Yi Park ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Lion Rock Park ⚠️ | Wong Tai Sin District › Kowloon | 2 |
| Bois de Islands District (16) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (22) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Ma On Shan Promenade ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (29) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (6) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Central and Western District Promenade – Central Section ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Bois de Southern District (5) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Wan Chai District (2) ⚠️ | Wan Chai District › Île de Hong Kong | 2 |
| Bois de Sai Kung District (9) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Kwun Tong District (2) ⚠️ | Kwun Tong District › Kowloon | 2 |
| Bois de Sha Tin District (6) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (8) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Southern District (8) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Central and Western District (8) ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Bois de Islands District (53) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (54) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Southern District (9) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Tsuen Wan District (38) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de North District (3) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (39) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (17) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (20) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (29) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Kowloon City District (2) ⚠️ | Kowloon City District › Kowloon | 2 |
| Bois de Kwai Tsing District (6) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Islands District (99) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (101) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de North District (21) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (22) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (26) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (34) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (36) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (48) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (49) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (52) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (55) ⚠️ | North District › Nouveaux Territoires | 2 |
| Mo Wo Shan ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Central and Western District (11) ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Bois de Sai Kung District (12) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (24) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (51) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Islands District (113) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (122) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (17) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Islands District (145) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Eastern District (4) ⚠️ | Eastern District › Île de Hong Kong | 2 |
| Bois de North District (76) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (81) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (105) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (118) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (120) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (127) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (199) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (207) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (239) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1280) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (250) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (21) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (35) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (37) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (44) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (53) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Forêt de Eastern District (2) ⚠️ | Eastern District › Île de Hong Kong | 2 |
| Bois de Yuen Long District (50) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Islands District (198) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de North District (286) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (288) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (64) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (67) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de North District (293) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (296) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (337) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (339) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (357) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (365) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (366) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (433) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (438) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (439) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (440) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (442) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (459) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (476) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (510) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (546) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (637) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1791) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1793) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (683) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (712) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (744) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (752) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (755) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (63) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (34) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (77) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1817) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1821) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1823) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (777) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (82) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Islands District (249) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Southern District (38) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Sai Kung District (49) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Islands District (289) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (302) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (105) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (195) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (208) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (210) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de North District (785) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (316) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1850) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Islands District (312) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (120) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1890) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Southern District (56) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Southern District (57) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Sai Kung District (98) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (115) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1979) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1989) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (1994) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (2014) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (169) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (178) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (597) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (598) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Kwai Tsing District (107) ⚠️ | Sham Shui Po District › Kowloon | 2 |
| Bois de Sham Shui Po District (229) ⚠️ | Sham Shui Po District › Kowloon | 2 |
| Bois de Kwai Tsing District (212) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (602) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (141) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (163) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Tuen Mun District (173) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Kwai Tsing District (310) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Kwai Tsing District (311) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (79) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (116) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Southern District (70) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Tuen Mun District (226) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (126) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Islands District (394) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (401) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (128) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Islands District (406) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (698) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (699) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Islands District (424) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Kowloon City District (14) ⚠️ | Kowloon City District › Kowloon | 2 |
| Bois de Tsuen Wan District (422) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Kwun Tong District (49) ⚠️ | Kwun Tong District › Kowloon | 2 |
| Bois de Tsuen Wan District (449) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (459) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de North District (1077) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (206) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de North District (1132) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (2055) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de North District (1183) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (1185) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (1214) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Kowloon City District (29) ⚠️ | Kowloon City District › Kowloon | 2 |
| Bois de Tsuen Wan District (469) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (480) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (493) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (515) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (209) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (210) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Wan Chai District (18) ⚠️ | Wan Chai District › Île de Hong Kong | 2 |
| Bois de North District (1909) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (1926) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (240) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (250) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1279) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1299) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Southern District (98) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Southern District (99) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Tai Po District (2724) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (196) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (236) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (330) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (331) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (361) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (376) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (385) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Southern District (101) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Sai Kung District (396) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Southern District (102) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Sha Tin District (567) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Islands District (664) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (682) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (694) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Kwai Tsing District (447) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Islands District (831) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Southern District (121) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Sha Tin District (658) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (664) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (583) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1794) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Islands District (966) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Wan Chai District (92) ⚠️ | Wan Chai District › Île de Hong Kong | 2 |
| Bois de Eastern District (20) ⚠️ | Eastern District › Île de Hong Kong | 2 |
| Forêt de Sai Kung District (16) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Forêt de Sai Kung District (19) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1897) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1901) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1925) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Islands District (992) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (1013) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (669) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (1988) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| New Hung Hom Harbourfront ⚠️ | Yau Tsim Mong District › Kowloon | 2 |
| Bois de Sai Kung District (678) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Carpenter Road Park ⚠️ | Kowloon City District › Kowloon | 2 |
| Bois de Tsuen Wan District (682) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (687) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (688) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (698) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (2130) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de North District (3198) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Central and Western District (111) ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Bois de Southern District (232) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Islands District (1052) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Southern District (240) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Southern District (242) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Southern District (245) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Kwai Tsing District (511) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4039) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4042) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (702) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (704) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de North District (3205) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (3209) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (3211) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de North District (3216) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Islands District (1058) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Islands District (1065) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de North District (3242) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4048) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Yau Tsim Mong District (141) ⚠️ | Yau Tsim Mong District › Kowloon | 2 |
| Bois de Tai Po District (4065) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4074) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Sha Tin District (837) ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de North District (3248) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4084) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (2153) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Kwai Tsing District (514) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (711) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (2155) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Yuen Long District (2156) ⚠️ | Yuen Long District › Nouveaux Territoires | 2 |
| Bois de Islands District (1078) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de North District (3258) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Islands District (1081) ⚠️ | Islands District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (706) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (716) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (726) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (730) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de Central and Western District (114) ⚠️ | Central and Western District › Île de Hong Kong | 2 |
| Bois de North District (3266) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tai Po District (4101) ⚠️ | Tai Po District › Nouveaux Territoires | 2 |
| Chai Wan Park ⚠️ | Eastern District › Île de Hong Kong | 2 |
| Bois de Southern District (253) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Bois de Southern District (254) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Ho Sheung Heung Fung Shui Woodland ⚠️ | North District › Nouveaux Territoires | 2 |
| Ma On Shan Park ⚠️ | Sha Tin District › Nouveaux Territoires | 2 |
| Bois de Southern District (256) ⚠️ | Southern District › Île de Hong Kong | 2 |
| Ngau Chi Wan Park ⚠️ | Wong Tai Sin District › Kowloon | 2 |
| Bois de Tuen Mun District (688) ⚠️ | Tuen Mun District › Nouveaux Territoires | 2 |
| Bois de Sai Kung District (738) ⚠️ | Sai Kung District › Nouveaux Territoires | 2 |
| Bois de North District (3272) ⚠️ | North District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (717) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Tsuen Wan District (723) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 2 |
| Bois de Sham Shui Po District (317) ⚠️ | Sham Shui Po District › Kowloon | 2 |
| King George V Memorial Park ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Belcher Bay Park ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Po Hong Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Po Tsui Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Sheung Ning Playground ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Taikoo Park ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Cornwall Street Park ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Hin Tin Playground ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Yeung Siu Hang Garden ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Parc de Islands District (2) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Central and Western District Promenade - Sheung Wan Section ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Ko Shan Road Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Lung Tsun Stone Bridge Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Sai Wan Ho Playground ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Hoi Sham Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Ho Man Tin East Service Reservoir Playground ⚠️ | Kowloon City District › Kowloon | 1 |
| Anchor Street Playground ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| To Kwa Wan Recreation Ground ⚠️ | Kowloon City District › Kowloon | 1 |
| Fung Tak Park ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Tai Po Old Market Playground ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Shun Lee Tsuen Park ⚠️ | Kwun Tong District › Kowloon | 1 |
| Shun Lee Tsuen Playground ⚠️ | Kwun Tong District › Kowloon | 1 |
| Hong Ning Road Park (Phase 2) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Jordan Valley Park ⚠️ | Kwun Tong District › Kowloon | 1 |
| Lam Wah Street Playground ⚠️ | Kwun Tong District › Kowloon | 1 |
| Chui Ling Lane Playground ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Southern District (3) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Morse Park No. 4 ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Pak Shek Kok Promenade ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Che Kung Miu Road Playground ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Ping Pak Lane Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Chung Nga Road Children's Playground ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Kwong Fuk Park ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Tai Po Central Town Square ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Blake Garden ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Hollywood Road Park ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Parc de Southern District (2) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Tai Wan Shan Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Cheung Sha Wan Playground ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Shek Kip Mei Service Reservoir Playground ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Hang Ming Street Sitting-out Area ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (3) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (4) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Choi Hung Road Playground ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Sha Tin District ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Tin Sau Road Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Sha Tau Kok Recreation Ground ⚠️ | North District › Nouveaux Territoires | 1 |
| On Luk Street Park ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Jordan Valley Playground ⚠️ | Kwun Tong District › Kowloon | 1 |
| Lei Cheng Uk Playground ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Wan Tau Kok Playground ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Pak Fuk Tin Sum Playground ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (19) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Parc de Wong Tai Sin District ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Shan Tong New Village Garden ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Sau Ming Road Park ⚠️ | Kwun Tong District › Kowloon | 1 |
| Shek Pai Street Park ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Tong Ming Street Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Kwun Tong Promenade ⚠️ | Kwun Tong District › Kowloon | 1 |
| Kwai Shing Circuit Playground ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Sai Kung Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Tsing Tin Playground ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Tai Hing Estate Bauhinia Garden ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (12) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Town Park North Children's Playground ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Cyberport Waterfront Park ⚠️ | Southern District › Île de Hong Kong | 1 |
| Po Wing Road Playground ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (26) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (28) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Shing Mun Valley Park (South Garden) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Shing Mun Valley Park (North Garden) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Wu Shan Riverside Park ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Castle Peak Road (San Hui) Park ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| San Tin Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Morse Park No. 2 ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Junction Road Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Aldrich Bay Playground ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Parc de Sha Tin District (5) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (4) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Yau Yue Wan Playground ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Islands District (37) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (38) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (48) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Fan Leng Lau Road Playground ⚠️ | North District › Nouveaux Territoires | 1 |
| Tseung Kwan O Waterfront Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Central and Western District (5) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Tin Yip Road Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Sai Kung District (11) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (31) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (7) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (32) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (34) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (8) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Central and Western District (6) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Southern District (7) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Central and Western District (7) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Parc de Central and Western District ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Islands District (51) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (56) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Southern District (14) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Southern District (16) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sham Shui Po District (2) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de North District (2) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (6) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (5) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| On Sau Road Park ⚠️ | Kwun Tong District › Kowloon | 1 |
| Hing Wah Street West Playground ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Tsuen Wan District (40) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (3) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (14) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (16) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (24) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Parc de Tai Po District (7) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Parc de Tuen Mun District (4) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (76) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (77) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Kwai Shun Street Playground ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Islands District (78) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (8) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (9) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (82) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (85) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (90) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (92) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (93) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (31) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (15) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (102) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Forêt de Islands District (6) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Forêt de Islands District (7) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (20) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (30) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (34) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (35) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (37) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (40) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (45) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (50) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (8) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (13) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (57) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (63) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (43) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (44) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (45) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Forêt de Islands District (8) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Heng Fai Street Park ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Forêt de Islands District (25) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Forêt de Islands District (29) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (16) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| East Coast Park ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Tseung Kwan O South Park ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (10) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (11) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de North District (66) ⚠️ | North District › Nouveaux Territoires | 1 |
| Wong Nai Chung Reservoir Park ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Tai Po District (52) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (112) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (119) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (124) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (127) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (130) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (133) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (53) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (70) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (140) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (18) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (54) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (146) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (154) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (160) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (161) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (77) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (78) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (57) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (80) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (83) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (164) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (4) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Tsuen Wan District (46) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (48) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (49) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (53) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (72) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (82) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Activity Green ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (25) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (26) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (103) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (116) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (159) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (219) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (229) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (273) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (325) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (352) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (469) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (486) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (85) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (88) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (692) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (707) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (713) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (769) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (113) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (27) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de North District (116) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (785) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (786) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (793) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (129) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (130) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (131) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (137) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (803) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (806) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (815) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (824) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (847) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (881) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (974) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1061) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1079) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1092) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1139) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (157) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (166) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1242) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (174) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (182) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (211) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (212) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (217) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (224) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (225) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (236) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1263) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (247) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1282) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1291) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (249) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (253) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (256) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (258) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1419) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1475) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (263) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (26) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (27) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de North District (266) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (27) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (28) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (29) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1757) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (270) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (171) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (271) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (179) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (184) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (186) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (187) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (189) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (272) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (275) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1773) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (33) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (35) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (39) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Forêt de Eastern District ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Bois de Islands District (193) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (42) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Nursery Park ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| Bois de Islands District (196) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (25) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Parc de Islands District (17) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Sha Tau Kok Promenade Sitting-out Area ⚠️ | North District › Nouveaux Territoires | 1 |
| Tsing Yi Northeast Park ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (27) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Yat Ming Road Park ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (66) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (69) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Kwun Tong District (16) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Tai Po District (1779) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (291) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (292) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (294) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (301) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (305) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (308) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (326) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (327) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (333) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (334) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (338) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (340) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (347) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (356) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (358) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (359) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (360) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (369) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (370) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (372) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (375) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (379) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (383) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (19) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (43) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (44) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (54) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de North District (392) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (393) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (397) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (226) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (400) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (403) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (404) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (406) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (411) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (412) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (414) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (422) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (424) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (427) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (428) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (430) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (437) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (444) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (447) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (448) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (449) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (452) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (458) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (464) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (465) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (470) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (475) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (496) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (503) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (507) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (509) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (512) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (513) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (514) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (515) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (527) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (533) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (534) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (540) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (548) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (552) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (563) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (564) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (567) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (569) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yau Tsim Mong District (6) ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| Bois de North District (575) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (593) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (597) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (598) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (600) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (603) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (56) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (641) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (644) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (649) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (58) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (59) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (60) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (656) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (665) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1788) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1790) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1797) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (675) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (676) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (682) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (685) ⚠️ | North District › Nouveaux Territoires | 1 |
| Parc de North District (13) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Kwun Tong District (22) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (23) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de North District (690) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (697) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (698) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (702) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (703) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (707) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (708) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (711) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (720) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (725) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (730) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (735) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (743) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (750) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (69) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (71) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (73) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (761) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (762) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (229) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (76) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (77) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (78) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (79) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de North District (765) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (772) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (774) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1818) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (83) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (84) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (90) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (103) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (111) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (132) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (139) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (252) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (263) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Southern District (43) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sai Kung District (39) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (42) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (46) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (47) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (52) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (53) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (55) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (57) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (58) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Islands District (268) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (270) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (286) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (293) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (155) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (157) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (101) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (106) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (107) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (71) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (73) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (88) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (89) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (176) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (177) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (198) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Parc de Yuen Long District (11) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Diamond Hill Water Feature Park ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de North District (782) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (226) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (232) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (235) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (239) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (271) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (276) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (282) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (295) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (311) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (319) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (321) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| 塱下山 ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (343) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (348) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (356) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (358) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (359) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (360) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (803) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (805) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (839) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (842) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (844) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (858) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (859) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (111) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1849) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1854) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1857) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1859) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (394) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (114) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (308) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (59) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (118) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (315) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1867) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1872) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1882) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (863) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (864) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (865) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (874) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1939) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1944) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (875) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (881) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (883) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (317) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (318) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (95) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (103) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (107) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (109) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (113) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (117) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (124) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Wan Chai District (6) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Tsuen Wan District (69) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (70) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (38) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (45) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (49) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (51) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (52) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1988) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1990) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (1992) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2009) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (60) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (79) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (84) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (85) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (92) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (399) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (400) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (427) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (440) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (452) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (490) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (142) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (177) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (510) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (517) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (522) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (537) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (548) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (552) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (562) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (564) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (571) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (131) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (132) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (577) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (584) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (589) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (591) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (100) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (86) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (87) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Sham Shui Po District (231) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Kwai Tsing District (199) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (270) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (278) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (288) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (607) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (608) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (612) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (645) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (650) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2018) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (323) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2025) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2034) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2049) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (151) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (155) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (156) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (157) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (158) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (159) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (75) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (308) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (309) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (675) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (677) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (685) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Forêt de Yuen Long District (7) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (356) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (911) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (912) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (913) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (914) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (920) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (92) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (99) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (100) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de North District (942) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (101) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (104) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (360) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (361) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (362) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (186) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Sheung Shui Heung Sitting-out Area No.8 ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (118) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (691) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (131) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (134) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (137) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (190) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (194) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (195) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (199) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (201) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (215) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (223) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (386) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Tuen Mun Riverside Garden ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (125) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Islands District (402) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (144) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (232) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (233) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (234) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (235) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (253) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (262) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (290) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (292) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (293) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (298) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (427) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (445) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (446) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (447) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (454) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (456) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (461) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (718) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (747) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (770) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (779) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (158) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (324) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (328) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (339) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (341) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (218) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (250) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (319) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (378) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (383) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Yip Shing Street Playground ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (386) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (356) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (371) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (408) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (247) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Sham Shui Po District (253) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Wong Tai Sin District (41) ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Kowloon City District (24) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kowloon City District (27) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kowloon City District (28) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kwun Tong District (32) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (41) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (45) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (46) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (47) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (64) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Tuen Mun District (331) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (425) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (352) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (356) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (435) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (438) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (360) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (361) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (362) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (363) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (367) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (369) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (373) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (470) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (471) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Tai Tong Organic EcoPark ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Sok Kwu Wan Playground ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (442) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (445) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (447) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (448) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (497) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (498) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (453) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (461) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (464) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de North District (1074) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1076) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1081) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1083) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1087) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1089) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1092) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (187) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (188) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (198) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (203) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Islands District (502) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Public Recreational Area B ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Wan Chai District (17) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de North District (1123) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1139) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1142) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1162) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1163) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1164) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1169) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2054) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (1177) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1194) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1205) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1213) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1257) ⚠️ | North District › Nouveaux Territoires | 1 |
| Parc de Tsuen Wan District (5) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (524) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (525) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (526) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (528) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (536) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (539) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (542) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (841) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (400) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (405) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (417) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de North District (1329) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yau Tsim Mong District (24) ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| Bois de Yuen Long District (938) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (946) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (951) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (977) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (989) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (995) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (1401) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (481) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (483) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (491) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (590) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (591) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (592) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (507) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Islands District (601) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (510) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de North District (1464) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1466) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1473) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1480) ⚠️ | North District › Nouveaux Territoires | 1 |
| Shek Wu Hui Playground ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Kwun Tong District (68) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Yuen Long District (1013) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2146) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1113) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1121) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (158) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de North District (1593) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1127) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1191) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1194) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Wan Chai District (19) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (31) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Yuen Long District (1210) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1213) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (1622) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (606) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (608) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (611) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (1724) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1755) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1797) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1847) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1850) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1904) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1905) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1918) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1925) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1929) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1930) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1932) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (1933) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (223) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Wan Chai District (42) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (44) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (46) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Central and Western District (35) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Central and Western District (37) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Central and Western District (41) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Tsuen Wan District (519) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (525) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1249) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Southern District (75) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sai Kung District (241) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (242) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (245) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (249) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (262) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Southern District (94) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Tuen Mun District (421) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (423) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (427) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (430) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (431) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1272) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1277) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (1950) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (442) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (625) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (634) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (636) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (639) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1292) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (2021) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (647) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (648) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (541) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2719) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (187) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de North District (2054) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2059) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2102) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1370) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2738) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2754) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1430) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1437) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1458) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (443) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de North District (2274) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (452) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1486) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (2305) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2324) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2326) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2329) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2331) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2844) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (271) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (277) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (292) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (299) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (309) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (314) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (324) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (325) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de North District (2345) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2356) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2361) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2370) ⚠️ | North District › Nouveaux Territoires | 1 |
| Forêt de Sai Kung District (12) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1509) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (372) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de North District (2670) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (381) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de North District (2748) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2764) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2765) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2906) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2920) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (2933) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (2807) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2808) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1577) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (2895) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (2906) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (655) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (562) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (563) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (454) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (407) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (569) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Islands District (665) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1610) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1634) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1639) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (455) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (458) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (413) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3194) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (700) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1686) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (766) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (770) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (772) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (776) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (777) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3239) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (793) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (422) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (433) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (429) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (433) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (439) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3303) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1699) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Hong Ning Road Park (Phase 1) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Islands District (821) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3334) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3363) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3407) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3426) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (451) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (618) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3430) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Southern District (112) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Yuen Long District (1713) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (624) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (626) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (645) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (656) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (662) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Parc de Tai Po District (16) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Wan Tsui Estate Park ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Bois de Islands District (843) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1728) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1741) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Forêt de Kowloon City District (4) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Islands District (848) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Victoria Peak Garden ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (49) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (50) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (55) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Kowloon City District (40) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kowloon City District (42) ⚠️ | Kowloon City District › Kowloon | 1 |
| Parc de Kwun Tong District (14) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Southern District (132) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Southern District (136) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Southern District (138) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sha Tin District (668) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Southern District (150) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Tsuen Wan District (566) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (568) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (578) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (579) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (581) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Hing Fong Road Playground ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de North District (3083) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1786) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3098) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Islands District (884) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (889) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (893) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (898) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (487) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (488) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (490) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (494) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3843) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Islands District (920) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (922) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (923) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (3851) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (673) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (678) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (499) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (501) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (936) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (689) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (288) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Wong Tai Sin District (84) ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Liu To Road Garden ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Islands District (942) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (511) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (516) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (521) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (527) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Islands District (955) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (956) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (957) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (598) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (599) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (532) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (533) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (535) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (536) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (537) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1806) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1815) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1818) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (961) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (515) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Islands District (969) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Southern District (161) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Yau Tsim Mong District (100) ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| Forêt de Kwun Tong District (12) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Yuen Long District (1822) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (521) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Kowloon City District (58) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Sha Tin District (710) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (712) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (567) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (572) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (573) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (577) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (578) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (588) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Yee Shing Lane Temporary Sitting-Out Area ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Bois de Kowloon City District (88) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Southern District (190) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Wan Chai District (89) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Ma Chai Hang Recreation Ground ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Kwun Tong District (107) ⚠️ | Kwun Tong District › Kowloon | 1 |
| MuiWo MountainBike Practice Ground ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1891) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (621) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Central and Western District (82) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Forêt de Sai Kung District (18) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Forêt de Sai Kung District (20) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Tseung Lam Highway Garden ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (545) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (546) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (605) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (549) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (551) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (554) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de North District (3150) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (560) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Eastern District (25) ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Forêt de Sai Kung District (25) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| GREEN@WONG TAI SIN ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Sha Tin District (757) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (633) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de North District (3151) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Southern District (204) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sai Kung District (636) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (593) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (602) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (607) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (759) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Yau Tsim Mong District (127) ⚠️ | Yau Tsim Mong District › Kowloon | 1 |
| Bois de Yuen Long District (1896) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1898) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1905) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1908) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1913) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1919) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1922) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1933) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (988) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (989) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (995) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (996) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (997) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Islands District (1001) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (640) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Southern District (209) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Central and Western District (92) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Yuen Long District (1935) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1937) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Kowloon City District (148) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Yuen Long District (1943) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3152) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (628) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (665) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4015) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Parc de Sha Tin District (19) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Parc de Kwai Tsing District (21) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Parc de Kowloon City District (11) ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kwun Tong District (121) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Tung Chung Battery Park ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Shing Fung Road Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Parc de Kowloon City District (12) ⚠️ | Kowloon City District › Kowloon | 1 |
| Kai Tak Riverside Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Kwun Tong District (138) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Kwun Tong District (140) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de North District (3176) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Kwun Tong District (142) ⚠️ | Kwun Tong District › Kowloon | 1 |
| Bois de Central and Western District (102) ⚠️ | Central and Western District › Île de Hong Kong | 1 |
| Bois de Southern District (223) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Zhongshan Park ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (664) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (670) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (672) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (673) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de North District (3184) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (675) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Wong Tai Sin District (160) ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Yuen Long District (1993) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (1998) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2000) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2005) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2011) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2018) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (679) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (680) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2024) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2032) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2051) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2053) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2060) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2074) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2086) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Kowloon Walled City Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Tsz Wan Shan Estate Service Reservoir Playground ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Bois de Islands District (1049) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2125) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (694) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (681) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tuen Mun District (685) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (703) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2138) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3190) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3191) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3192) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3193) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2140) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3195) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3196) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2144) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3197) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2145) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2147) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2148) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2150) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Southern District (239) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Bois de Sham Shui Po District (311) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Sha Tin District (835) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (312) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de Tuen Mun District (687) ⚠️ | Tuen Mun District › Nouveaux Territoires | 1 |
| Kwok Shui Road Park ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (692) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (695) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (701) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (703) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (705) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de North District (3204) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3210) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3213) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3214) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3215) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3217) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3218) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3221) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3222) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3223) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3224) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3225) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3230) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3231) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3232) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3239) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4047) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (3241) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3243) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de North District (3245) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4051) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4052) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4053) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4057) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4063) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4077) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4087) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4089) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (3251) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4095) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de North District (3253) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2154) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Islands District (1070) ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Bois de North District (3257) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (839) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sham Shui Po District (315) ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de North District (3259) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Wong Tai Sin District (169) ⚠️ | Wong Tai Sin District › Kowloon | 1 |
| Quarry Square ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Wan Chai District (95) ⚠️ | Wan Chai District › Île de Hong Kong | 1 |
| Bois de Sai Kung District (718) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (719) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (727) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Tsuen King Circuit Recreation Ground ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (709) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (710) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (711) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (712) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Eastern District (50) ⚠️ | Eastern District › Île de Hong Kong | 1 |
| Bois de Sai Kung District (733) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de North District (3264) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (842) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (846) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Tai Po District (4102) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Tai Po Tau Playground (2) ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Fanling Hong Lok Park ⚠️ | North District › Nouveaux Territoires | 1 |
| Nam Wan Road Sitting-out Area ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Tung Chung North Park ⚠️ | Islands District › Nouveaux Territoires | 1 |
| Tin Pak Road Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Dragon Park ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3267) ⚠️ | North District › Nouveaux Territoires | 1 |
| Kai Tak Avenue Park ⚠️ | Kowloon City District › Kowloon | 1 |
| Bois de Southern District (257) ⚠️ | Southern District › Île de Hong Kong | 1 |
| Yuen Shin Park ⚠️ | Tai Po District › Nouveaux Territoires | 1 |
| Bois de Sai Kung District (736) ⚠️ | Sai Kung District › Nouveaux Territoires | 1 |
| Bois de Sha Tin District (856) ⚠️ | Sha Tin District › Nouveaux Territoires | 1 |
| Bois de Kwai Tsing District (519) ⚠️ | Kwai Tsing District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2164) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de Yuen Long District (2166) ⚠️ | Yuen Long District › Nouveaux Territoires | 1 |
| Bois de North District (3269) ⚠️ | North District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (715) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (720) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Bois de Tsuen Wan District (725) ⚠️ | Tsuen Wan District › Nouveaux Territoires | 1 |
| Nam Cheong Park ⚠️ | Sham Shui Po District › Kowloon | 1 |
| Bois de North District (3273) ⚠️ | North District › Nouveaux Territoires | 1 |

15 049 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 16953 parc(s) hors de la fenêtre 10–125 cellules (16938 trop petit(s), 15 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 746 |
| airport | 599 |
| prison | 4 |
| **Total déclaré** | **1 349** |
| dont dans une zone de ce territoire | 1 339 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Tuen Mun District | 625 |
| Islands District | 496 |
| Yuen Long District | 141 |
| Southern District | 39 |
| Sham Shui Po District | 28 |
| North District | 10 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
