# Fukuoka

Pack `jp-fukuoka` · version 1.1.0 · grille 200 m · Japon › Kyūshū et Okinawa

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 12 116 |
| dont restreintes (aéroport, militaire, prison) | 115 |
| dont sans chemin (aucune voie à moins de 60 m) | 34 |
| dont en forêt, sans chemin non plus | 929 |
| dont traversées par un cours d'eau, sans chemin non plus | 2 |
| Cellules retirées par le masque d'eau | 50 521 |
| Villes | 7 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 3 839 |
| Repères pratiques | 4 751 |
| Lignes de transport en commun | 100 |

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

## Villes (7)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sawara Ward | 3 513 | 92 | 3 421 | 0 | **3 421** | 7 (0 %) | 961 |
| Nishi Ward | 48 097 | 45 136 | 2 961 | 0 | **2 961** | 10 (0 %) | 477 |
| Higashi Ward | 7 227 | 4 775 | 2 452 | 0 | **2 452** | 17 (1 %) | 1081 |
| Hakata Ward | 1 155 | 62 | 1 093 | 115 | **978** |  | 440 |
| Minami Ward | 1 116 | 26 | 1 090 | 0 | **1 090** |  | 329 |
| Jonan Ward | 582 | 8 | 574 | 0 | **574** |  | 162 |
| Chūō Ward | 949 | 422 | 527 | 0 | **527** |  | 347 |

## Parcs (3839)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Sawara Ward (349) ⚠️ | Sawara Ward | 945 |
| Bois de Sawara Ward (350) ⚠️ | Sawara Ward | 656 |
| Bois de Sawara Ward (353) ⚠️ | Sawara Ward | 357 |
| Bois de Nishi Ward (230) ⚠️ | Nishi Ward | 241 |
| Bois de Sawara Ward (354) ⚠️ | Sawara Ward | 186 |
| Bois de Nishi Ward (231) ⚠️ | Nishi Ward | 164 |
| Bois de Sawara Ward (339) ⚠️ | Sawara Ward | 134 |
| Uminonakamichi Seaside Park | Higashi Ward | 122 |
| Bois de Nishi Ward (217) | Nishi Ward | 107 |
| Bois de Nishi Ward (218) | Nishi Ward | 107 |
| Bois de Nishi Ward (219) | Nishi Ward | 97 |
| Bois de Sawara Ward (2) | Sawara Ward | 81 |
| Bois de Higashi Ward (304) | Higashi Ward | 70 |
| Bois de Higashi Ward (305) | Higashi Ward | 59 |
| Bois de Sawara Ward (340) | Sawara Ward | 57 |
| Bois de Sawara Ward (316) | Sawara Ward | 46 |
| Bois de Sawara Ward (341) | Sawara Ward | 41 |
| Bois de Nishi Ward (6) | Nishi Ward | 36 |
| Aburayama shimin no mori park | Minami Ward | 33 |
| Bois de Nishi Ward (220) | Nishi Ward | 32 |
| Bois de Nishi Ward (49) | Nishi Ward | 30 |
| Bois de Hakata Ward (85) | Hakata Ward | 29 |
| Bois de Sawara Ward (344) | Sawara Ward | 28 |
| Bois de Nishi Ward (225) | Nishi Ward | 28 |
| Bois de Higashi Ward (294) | Higashi Ward | 26 |
| Bois de Sawara Ward (318) | Sawara Ward | 25 |
| Bois de Sawara Ward (343) | Sawara Ward | 25 |
| Bois de Nishi Ward (15) | Nishi Ward | 24 |
| Gan'nosu Recliation Center | Higashi Ward | 24 |
| Bois de Sawara Ward (314) | Sawara Ward | 22 |
| Bois de Sawara Ward (338) | Sawara Ward | 22 |
| Bois de Nishi Ward (221) | Nishi Ward | 21 |
| Bois de Sawara Ward | Sawara Ward | 20 |
| Forêt de Higashi Ward | Higashi Ward | 19 |
| Bois de Higashi Ward (308) | Higashi Ward | 19 |
| Bois de Higashi Ward (165) | Higashi Ward | 16 |
| Maizuru Park | Chūō Ward | 16 |
| Ikinomatsubarakaigan Forest Park | Nishi Ward | 15 |
| Bois de Nishi Ward (19) | Nishi Ward | 14 |
| 今宿森林公園 | Nishi Ward | 13 |
| Bois de Higashi Ward (160) | Higashi Ward | 12 |
| Bois de Higashi Ward (163) | Higashi Ward | 12 |
| 今津運動公園 | Nishi Ward | 12 |
| Bois de Sawara Ward (312) | Sawara Ward | 12 |
| Bois de Higashi Ward (14) | Higashi Ward | 11 |
| Bois de Higashi Ward (157) | Higashi Ward | 11 |
| Bois de Higashi Ward (175) | Higashi Ward | 11 |
| Bois de Nishi Ward (13) | Nishi Ward | 10 |
| Bois de Higashi Ward (307) | Higashi Ward | 10 |
| Bois de Nishi Ward (232) | Nishi Ward | 10 |
| ABURAYAMA FUKUOKA ⚠️ | Minami Ward | 9 |
| Bois de Nishi Ward (226) ⚠️ | Nishi Ward | 9 |
| Bois de Hakata Ward (84) ⚠️ | Hakata Ward | 9 |
| Bois de Higashi Ward (159) ⚠️ | Higashi Ward | 8 |
| 小戸公園 ⚠️ | Nishi Ward | 8 |
| Nishi Park ⚠️ | Chūō Ward | 8 |
| Minami Park ⚠️ | Chūō Ward | 8 |
| Bois de Hakata Ward ⚠️ | Hakata Ward | 7 |
| Bois de Sawara Ward (7) ⚠️ | Sawara Ward | 7 |
| のこのしまアイランドパーク ⚠️ | Nishi Ward | 7 |
| Bois de Nishi Ward (216) ⚠️ | Nishi Ward | 7 |
| Bois de Hakata Ward (2) ⚠️ | Hakata Ward | 6 |
| 鴻巣山緑地 ⚠️ | Chūō Ward | 6 |
| Bois de Higashi Ward (162) ⚠️ | Higashi Ward | 6 |
| Bois de Higashi Ward (176) ⚠️ | Higashi Ward | 6 |
| 花畑園芸公園 ⚠️ | Minami Ward | 6 |
| Forêt de Higashi Ward (116) ⚠️ | Higashi Ward | 6 |
| Island City Central Park ⚠️ | Higashi Ward | 6 |
| Bois de Higashi Ward (313) ⚠️ | Higashi Ward | 6 |
| Bois de Hakata Ward (5) ⚠️ | Hakata Ward | 5 |
| Bois de Nishi Ward (29) ⚠️ | Nishi Ward | 5 |
| Bois de Nishi Ward (34) ⚠️ | Nishi Ward | 5 |
| 桧原運動公園 ⚠️ | Minami Ward | 5 |
| Bois de Sawara Ward (317) ⚠️ | Sawara Ward | 5 |
| Bois de Nishi Ward (229) ⚠️ | Nishi Ward | 5 |
| Bois de Nishi Ward (5) ⚠️ | Nishi Ward | 4 |
| Bois de Nishi Ward (16) ⚠️ | Nishi Ward | 4 |
| Bois de Nishi Ward (30) ⚠️ | Nishi Ward | 4 |
| Bois de Sawara Ward (20) ⚠️ | Sawara Ward | 4 |
| Aoba Park ⚠️ | Higashi Ward | 4 |
| Bois de Higashi Ward (146) ⚠️ | Higashi Ward | 4 |
| Bois de Higashi Ward (158) ⚠️ | Higashi Ward | 4 |
| Seinan morino kohan Park ⚠️ | Jonan Ward | 4 |
| アイランドシティはばたき公園 ⚠️ | Higashi Ward | 4 |
| Bois de Sawara Ward (322) ⚠️ | Sawara Ward | 4 |
| Bois de Nishi Ward (223) ⚠️ | Nishi Ward | 4 |
| 愛宕山 ⚠️ | Nishi Ward | 4 |
| Bois de Higashi Ward (314) ⚠️ | Higashi Ward | 4 |
| Ōhori Park ⚠️ | Chūō Ward | 3 |
| 山王公園 ⚠️ | Hakata Ward | 3 |
| Bois de Nishi Ward (7) ⚠️ | Nishi Ward | 3 |
| Bois de Higashi Ward (3) ⚠️ | Higashi Ward | 3 |
| Bois de Nishi Ward (32) ⚠️ | Nishi Ward | 3 |
| Bois de Sawara Ward (19) ⚠️ | Sawara Ward | 3 |
| Bois de Higashi Ward (6) ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (7) ⚠️ | Higashi Ward | 3 |
| Hakozaki Park ⚠️ | Higashi Ward | 3 |
| Najima Sport Park ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (149) ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (151) ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (161) ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (164) ⚠️ | Higashi Ward | 3 |
| Bois de Higashi Ward (172) ⚠️ | Higashi Ward | 3 |
| Marina Town Beach Park ⚠️ | Nishi Ward | 3 |
| 西部運動公園 ⚠️ | Nishi Ward | 3 |
| Forêt de Higashi Ward (33) ⚠️ | Higashi Ward | 3 |
| Bois de Sawara Ward (323) ⚠️ | Sawara Ward | 3 |
| Bois de Nishi Ward (224) ⚠️ | Nishi Ward | 3 |
| Forêt de Nishi Ward (29) ⚠️ | Nishi Ward | 3 |
| Bois de Hakata Ward (86) ⚠️ | Hakata Ward | 3 |
| Bois de Hakata Ward (7) ⚠️ | Hakata Ward | 2 |
| Bois de Higashi Ward (2) ⚠️ | Higashi Ward | 2 |
| Bois de Nishi Ward (14) ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (20) ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (38) ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (40) ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (42) ⚠️ | Nishi Ward | 2 |
| Bois de Sawara Ward (6) ⚠️ | Sawara Ward | 2 |
| Bois de Jonan Ward (3) ⚠️ | Jonan Ward | 2 |
| Bois de Minami Ward (2) ⚠️ | Minami Ward | 2 |
| Bois de Higashi Ward (18) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (19) ⚠️ | Higashi Ward | 2 |
| Forêt de Nishi Ward (2) ⚠️ | Nishi Ward | 2 |
| Shioi Park ⚠️ | Higashi Ward | 2 |
| Forêt de Nishi Ward (3) ⚠️ | Nishi Ward | 2 |
| 羽黒の森 ⚠️ | Minami Ward | 2 |
| Forêt de Chūō Ward (3) ⚠️ | Chūō Ward | 2 |
| Suzaki Park ⚠️ | Chūō Ward | 2 |
| Parc de Higashi Ward (10) ⚠️ | Higashi Ward | 2 |
| Bois de Hakata Ward (52) ⚠️ | Hakata Ward | 2 |
| Forêt de Higashi Ward (5) ⚠️ | Higashi Ward | 2 |
| Parc de Higashi Ward (18) ⚠️ | Higashi Ward | 2 |
| Fukuoka Castle ⚠️ | Chūō Ward | 2 |
| 百道中央公園 ⚠️ | Sawara Ward | 2 |
| Bois de Higashi Ward (138) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (166) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (173) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (174) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (184) ⚠️ | Higashi Ward | 2 |
| Bois de Higashi Ward (257) ⚠️ | Higashi Ward | 2 |
| Bois de Nishi Ward (68) ⚠️ | Nishi Ward | 2 |
| Bois de Sawara Ward (56) ⚠️ | Sawara Ward | 2 |
| Bois de Minami Ward (48) ⚠️ | Minami Ward | 2 |
| Bois de Jonan Ward (17) ⚠️ | Jonan Ward | 2 |
| Bois de Nishi Ward (106) ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (107) ⚠️ | Nishi Ward | 2 |
| 重留中央公園 ⚠️ | Sawara Ward | 2 |
| Forêt de Higashi Ward (32) ⚠️ | Higashi Ward | 2 |
| Bois de Chūō Ward (100) ⚠️ | Chūō Ward | 2 |
| 柏原公園 ⚠️ | Minami Ward | 2 |
| 上月隈中央公園 ⚠️ | Hakata Ward | 2 |
| かなたけの里公園 ⚠️ | Nishi Ward | 2 |
| Bois de Nishi Ward (206) ⚠️ | Nishi Ward | 2 |
| Bois de Sawara Ward (325) ⚠️ | Sawara Ward | 2 |
| Bois de Sawara Ward (326) ⚠️ | Sawara Ward | 2 |
| Bois de Sawara Ward (342) ⚠️ | Sawara Ward | 2 |
| Ninjin Park ⚠️ | Hakata Ward | 1 |
| Hakata Pier Green ⚠️ | Hakata Ward | 1 |
| Bois de Hakata Ward (3) ⚠️ | Hakata Ward | 1 |
| Bois de Hakata Ward (6) ⚠️ | Hakata Ward | 1 |
| 下臼井特別緑地保全地区 ⚠️ | Hakata Ward | 1 |
| Bois de Nishi Ward (2) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (3) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (21) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (22) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (24) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (26) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (27) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (31) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (33) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (35) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (36) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (37) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (41) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (45) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (46) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (47) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (3) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (48) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (4) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (51) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (52) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (5) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (8) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (53) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (9) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (54) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (57) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (16) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (58) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (18) ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (59) ⚠️ | Nishi Ward | 1 |
| Bois de Jonan Ward (5) ⚠️ | Jonan Ward | 1 |
| Bois de Minami Ward (4) ⚠️ | Minami Ward | 1 |
| Bois de Higashi Ward (17) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (22) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (23) ⚠️ | Higashi Ward | 1 |
| Former Fukuoka Pref. Public Hall ⚠️ | Chūō Ward | 1 |
| Forêt de Nishi Ward ⚠️ | Nishi Ward | 1 |
| Kaizuka Park ⚠️ | Higashi Ward | 1 |
| Forêt de Chūō Ward ⚠️ | Chūō Ward | 1 |
| Shiobaru Chuo Park ⚠️ | Minami Ward | 1 |
| Forêt de Chūō Ward (2) ⚠️ | Chūō Ward | 1 |
| Bois de Minami Ward (6) ⚠️ | Minami Ward | 1 |
| Notame Central Park ⚠️ | Minami Ward | 1 |
| Bois de Minami Ward (7) ⚠️ | Minami Ward | 1 |
| 野多目南緑地 ⚠️ | Minami Ward | 1 |
| 松ケ枝公園 ⚠️ | Minami Ward | 1 |
| 姪浜中央公園 ⚠️ | Nishi Ward | 1 |
| Bois de Minami Ward (13) ⚠️ | Minami Ward | 1 |
| Bois de Minami Ward (14) ⚠️ | Minami Ward | 1 |
| Bois de Higashi Ward (35) ⚠️ | Higashi Ward | 1 |
| Bois de Minami Ward (15) ⚠️ | Minami Ward | 1 |
| 福岡市諸岡中央公園 ⚠️ | Hakata Ward | 1 |
| Parc de Higashi Ward (11) ⚠️ | Higashi Ward | 1 |
| Bois de Hakata Ward (53) ⚠️ | Hakata Ward | 1 |
| Parc de Hakata Ward (7) ⚠️ | Hakata Ward | 1 |
| Bois de Higashi Ward (39) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (8) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (10) ⚠️ | Higashi Ward | 1 |
| Bois de Hakata Ward (55) ⚠️ | Hakata Ward | 1 |
| Mitoma Beach Central Park ⚠️ | Higashi Ward | 1 |
| Kashii-hama East Park ⚠️ | Higashi Ward | 1 |
| Kashii-hama South Park ⚠️ | Higashi Ward | 1 |
| Forêt de Nishi Ward (4) ⚠️ | Nishi Ward | 1 |
| Parc de Minami Ward (6) ⚠️ | Minami Ward | 1 |
| Reisen Park ⚠️ | Hakata Ward | 1 |
| Parc de Higashi Ward (21) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (22) ⚠️ | Higashi Ward | 1 |
| Bois de Sawara Ward (24) ⚠️ | Sawara Ward | 1 |
| Bois de Jonan Ward (6) ⚠️ | Jonan Ward | 1 |
| 西の丘中央公園 ⚠️ | Nishi Ward | 1 |
| 美和台中央公園 ⚠️ | Higashi Ward | 1 |
| Josui Greenery ⚠️ | Chūō Ward | 1 |
| Bois de Higashi Ward (131) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (137) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (139) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (142) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (144) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (147) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (150) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (152) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (153) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (155) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (156) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (167) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (171) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (177) ⚠️ | Higashi Ward | 1 |
| 愛宕浜 中央公園 ⚠️ | Nishi Ward | 1 |
| 徳永公園 ⚠️ | Nishi Ward | 1 |
| Parc de Chūō Ward (2) ⚠️ | Chūō Ward | 1 |
| Bois de Higashi Ward (182) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (183) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (188) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (196) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (202) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (32) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (40) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (46) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (225) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (66) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (68) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (235) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (242) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (244) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (251) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (252) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (259) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (266) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (267) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (271) ⚠️ | Higashi Ward | 1 |
| Hakataeki Minami Park ⚠️ | Hakata Ward | 1 |
| Parc de Higashi Ward (96) ⚠️ | Higashi Ward | 1 |
| Higashi Park ⚠️ | Hakata Ward | 1 |
| 祖原公園 ⚠️ | Sawara Ward | 1 |
| 紅葉山公園・紅葉八幡宮 ⚠️ | Sawara Ward | 1 |
| 老司緑地 ⚠️ | Minami Ward | 1 |
| 皿山中央公園 ⚠️ | Minami Ward | 1 |
| Parc de Minami Ward (9) ⚠️ | Minami Ward | 1 |
| やよい坂公園 ⚠️ | Minami Ward | 1 |
| 長住東公園 ⚠️ | Minami Ward | 1 |
| Noma Ooike Park ⚠️ | Minami Ward | 1 |
| 鹿助公園 ⚠️ | Minami Ward | 1 |
| 柳河内公園 ⚠️ | Minami Ward | 1 |
| 筑紫丘中央公園 ⚠️ | Minami Ward | 1 |
| Parc de Higashi Ward (144) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (155) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (160) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (165) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (169) ⚠️ | Higashi Ward | 1 |
| 田尻中央公園 ⚠️ | Nishi Ward | 1 |
| Bois de Jonan Ward (7) ⚠️ | Jonan Ward | 1 |
| Parc de Sawara Ward (2) ⚠️ | Sawara Ward | 1 |
| Parc de Higashi Ward (182) ⚠️ | Higashi Ward | 1 |
| 生松台中央公園 ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (62) ⚠️ | Nishi Ward | 1 |
| 大塚古墳公園 ⚠️ | Nishi Ward | 1 |
| 南庄東公園 ⚠️ | Sawara Ward | 1 |
| Bois de Nishi Ward (75) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (78) ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (29) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (33) ⚠️ | Sawara Ward | 1 |
| 干隈中央公園 ⚠️ | Jonan Ward | 1 |
| Bois de Jonan Ward (9) ⚠️ | Jonan Ward | 1 |
| Bois de Jonan Ward (10) ⚠️ | Jonan Ward | 1 |
| 横浜西公園 ⚠️ | Nishi Ward | 1 |
| Bois de Sawara Ward (44) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (61) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (72) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (76) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (167) ⚠️ | Sawara Ward | 1 |
| Forêt de Sawara Ward (17) ⚠️ | Sawara Ward | 1 |
| Bois de Minami Ward (47) ⚠️ | Minami Ward | 1 |
| Bois de Minami Ward (49) ⚠️ | Minami Ward | 1 |
| Bois de Jonan Ward (15) ⚠️ | Jonan Ward | 1 |
| Bois de Jonan Ward (16) ⚠️ | Jonan Ward | 1 |
| 片江中央公園 ⚠️ | Jonan Ward | 1 |
| Bois de Nishi Ward (124) ⚠️ | Nishi Ward | 1 |
| 扇町公園 ⚠️ | Hakata Ward | 1 |
| Parc de Minami Ward (21) ⚠️ | Minami Ward | 1 |
| Enokida Central Park ⚠️ | Hakata Ward | 1 |
| Parc de Hakata Ward (25) ⚠️ | Hakata Ward | 1 |
| Parc de Hakata Ward (26) ⚠️ | Hakata Ward | 1 |
| 国史跡吉武高木遺跡　やよいの風公園 ⚠️ | Nishi Ward | 1 |
| 西油山中央公園 ⚠️ | Sawara Ward | 1 |
| Bois de Chūō Ward (28) ⚠️ | Chūō Ward | 1 |
| Bois de Nishi Ward (192) ⚠️ | Nishi Ward | 1 |
| 下山門西公園 ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (201) ⚠️ | Nishi Ward | 1 |
| Forêt de Higashi Ward (23) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (24) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (46) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (48) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (53) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (224) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (57) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (70) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (71) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (72) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (78) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (81) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (87) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (92) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (100) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (101) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (105) ⚠️ | Higashi Ward | 1 |
| Forêt de Higashi Ward (106) ⚠️ | Higashi Ward | 1 |
| Bois de Higashi Ward (292) ⚠️ | Higashi Ward | 1 |
| Forêt de Chūō Ward (56) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (38) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (82) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (90) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (94) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (101) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (106) ⚠️ | Chūō Ward | 1 |
| Bois de Chūō Ward (109) ⚠️ | Chūō Ward | 1 |
| Bois de Minami Ward (132) ⚠️ | Minami Ward | 1 |
| Bois de Sawara Ward (311) ⚠️ | Sawara Ward | 1 |
| Forêt de Sawara Ward (457) ⚠️ | Sawara Ward | 1 |
| Bois de Higashi Ward (295) ⚠️ | Higashi Ward | 1 |
| 健康広場 ⚠️ | Minami Ward | 1 |
| 自由広場（北） ⚠️ | Minami Ward | 1 |
| 京地公園 ⚠️ | Minami Ward | 1 |
| 油山市民の森中央広場 ⚠️ | Jonan Ward | 1 |
| 芝生広場 ⚠️ | Nishi Ward | 1 |
| 梅園 ⚠️ | Minami Ward | 1 |
| 長垂公園 ⚠️ | Nishi Ward | 1 |
| 大石ヶ浦公園 ⚠️ | Higashi Ward | 1 |
| 脇山中央公園 ⚠️ | Sawara Ward | 1 |
| 樋井川南公園 ⚠️ | Jonan Ward | 1 |
| 曲渕ダムパーク ⚠️ | Sawara Ward | 1 |
| 谷公園 ⚠️ | Chūō Ward | 1 |
| 田村花立広場 ⚠️ | Sawara Ward | 1 |
| 下月隈公園 ⚠️ | Hakata Ward | 1 |
| 竹林 (2) ⚠️ | Nishi Ward | 1 |
| 西部霊園自然公園 ⚠️ | Nishi Ward | 1 |
| Bois de Chūō Ward (123) ⚠️ | Chūō Ward | 1 |
| 井尻南公園 ⚠️ | Minami Ward | 1 |
| Bois de Minami Ward (136) ⚠️ | Minami Ward | 1 |
| 御笠川浄化センター 屋上広場 ⚠️ | Hakata Ward | 1 |
| Bois de Nishi Ward (209) ⚠️ | Nishi Ward | 1 |
| 宮竹公園 ⚠️ | Minami Ward | 1 |
| 石丸中央公園 ⚠️ | Nishi Ward | 1 |
| 石丸南公園 ⚠️ | Nishi Ward | 1 |
| 水ヶ元公園 ⚠️ | Nishi Ward | 1 |
| Parc de Higashi Ward (231) ⚠️ | Higashi Ward | 1 |
| Parc de Higashi Ward (236) ⚠️ | Higashi Ward | 1 |
| Parc de Chūō Ward (12) ⚠️ | Chūō Ward | 1 |
| Forêt de Jonan Ward (50) ⚠️ | Jonan Ward | 1 |
| Bois de Nishi Ward (211) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (214) ⚠️ | Nishi Ward | 1 |
| Bois de Nishi Ward (215) ⚠️ | Nishi Ward | 1 |
| 小笹1号公園 ⚠️ | Chūō Ward | 1 |
| Bois de Sawara Ward (321) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (328) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (329) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (330) ⚠️ | Sawara Ward | 1 |
| Bois de Sawara Ward (351) ⚠️ | Sawara Ward | 1 |
| Bois de Higashi Ward (310) ⚠️ | Higashi Ward | 1 |
| Forêt de Hakata Ward (262) ⚠️ | Hakata Ward | 1 |
| Bois de Minami Ward (141) ⚠️ | Minami Ward | 1 |
| Bois de Hakata Ward (87) ⚠️ | Hakata Ward | 1 |

3 437 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 3796 parc(s) hors de la fenêtre 10–125 cellules (3789 trop petit(s), 7 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 116 |
| military | 24 |
| prison | 0 |
| **Total déclaré** | **140** |
| dont dans une zone de ce territoire | 115 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Hakata Ward | 115 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
