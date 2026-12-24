# Nouveau Taipei

Pack `tw-nouveau-taipei` · version 1.1.0 · grille 200 m · Taïwan › Grand Taipei

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 61 792 |
| dont restreintes (aéroport, militaire, prison) | 158 |
| dont sans chemin (aucune voie à moins de 60 m) | 161 |
| dont en forêt, sans chemin non plus | 14 482 |
| dont traversées par un cours d'eau, sans chemin non plus | 54 |
| Cellules retirées par le masque d'eau | 1 168 |
| Villes | 1 |
| Arrondissements et quartiers | 29 |
| Îles | 0 |
| Parcs | 2 833 |
| Repères pratiques | 14 819 |
| Lignes de transport en commun | 966 |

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

## Villes (1)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Nouveau Taipei | 62 960 | 1 168 | 61 792 | 158 | **61 634** | 161 (0 %) | 2811 |

## Arrondissements et quartiers (29)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Wulai District | nouveau-taipei-tw | 10 173 | 18 | 10 155 | 0 | **10 155** |  | 4 |
| Sanxia District | nouveau-taipei-tw | 5 790 | 31 | 5 759 | 90 | **5 669** | 24 (0 %) | 168 |
| Pinglin District | nouveau-taipei-tw | 5 138 | 49 | 5 089 | 0 | **5 089** |  | 10 |
| Shuangxi District | nouveau-taipei-tw | 4 457 | 0 | 4 457 | 0 | **4 457** |  | 9 |
| Shiding District | nouveau-taipei-tw | 4 330 | 267 | 4 063 | 0 | **4 063** |  | 15 |
| Xindian District | nouveau-taipei-tw | 3 692 | 99 | 3 593 | 3 | **3 590** | 2 (0 %) | 127 |
| Gongliao District | nouveau-taipei-tw | 3 033 | 31 | 3 002 | 0 | **3 002** | 4 (0 %) | 28 |
| Xizhi District | nouveau-taipei-tw | 2 204 | 20 | 2 184 | 4 | **2 180** |  | 110 |
| Pingxi District | nouveau-taipei-tw | 2 172 | 2 | 2 170 | 0 | **2 170** |  | 30 |
| Ruifang District | nouveau-taipei-tw | 2 185 | 20 | 2 165 | 0 | **2 165** | 5 (0 %) | 89 |
| Tamsui District | nouveau-taipei-tw | 2 196 | 118 | 2 078 | 13 | **2 065** | 5 (0 %) | 325 |
| Sanzhi District | nouveau-taipei-tw | 2 020 | 2 | 2 018 | 6 | **2 012** | 17 (1 %) | 302 |
| Wanli District | nouveau-taipei-tw | 1 935 | 19 | 1 916 | 0 | **1 916** | 10 (1 %) | 76 |
| Linkou District | nouveau-taipei-tw | 1 670 | 10 | 1 660 | 12 | **1 648** | 31 (2 %) | 188 |
| Shimen District | nouveau-taipei-tw | 1 594 | 7 | 1 587 | 0 | **1 587** | 11 (1 %) | 186 |
| Jinshan District | nouveau-taipei-tw | 1 453 | 9 | 1 444 | 1 | **1 443** | 12 (1 %) | 94 |
| Bali District | nouveau-taipei-tw | 1 217 | 168 | 1 049 | 0 | **1 049** | 6 (1 %) | 50 |
| Wugu District | nouveau-taipei-tw | 1 050 | 32 | 1 018 | 4 | **1 014** | 7 (1 %) | 71 |
| Shulin District | nouveau-taipei-tw | 978 | 25 | 953 | 0 | **953** | 6 (1 %) | 96 |
| Tucheng District | nouveau-taipei-tw | 913 | 5 | 908 | 0 | **908** |  | 76 |
| Yingge District | nouveau-taipei-tw | 672 | 21 | 651 | 21 | **630** |  | 101 |
| Shenkeng District | nouveau-taipei-tw | 642 | 1 | 641 | 0 | **641** |  | 23 |
| Xinzhuang District | nouveau-taipei-tw | 631 | 7 | 624 | 0 | **624** | 1 (0 %) | 118 |
| Banqiao District | nouveau-taipei-tw | 649 | 59 | 590 | 0 | **590** |  | 141 |
| Zhonghe District | nouveau-taipei-tw | 597 | 10 | 587 | 0 | **587** | 1 (0 %) | 109 |
| Taishan District | nouveau-taipei-tw | 551 | 2 | 549 | 4 | **545** |  | 48 |
| Sanchong District | nouveau-taipei-tw | 551 | 95 | 456 | 0 | **456** | 2 (0 %) | 93 |
| Luzhou District | nouveau-taipei-tw | 234 | 20 | 214 | 0 | **214** |  | 32 |
| Yonghe District | nouveau-taipei-tw | 191 | 20 | 171 | 0 | **171** |  | 94 |

## Parcs (2833)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Nouveau Taipei (1546) ⚠️ | Nouveau Taipei › Wulai District | 31 013 |
| Bois de Nouveau Taipei (1454) ⚠️ | Nouveau Taipei › Xizhi District | 2 685 |
| Bois de Nouveau Taipei (1566) ⚠️ | Nouveau Taipei › Gongliao District | 1 463 |
| Bois de Nouveau Taipei (1453) ⚠️ | Nouveau Taipei › Sanzhi District | 1 224 |
| Bois de Nouveau Taipei (1452) ⚠️ | Nouveau Taipei › Wanli District | 1 001 |
| Bois de Nouveau Taipei (1538) ⚠️ | Nouveau Taipei › Gongliao District | 502 |
| Bois de Nouveau Taipei (1472) ⚠️ | Nouveau Taipei › Ruifang District | 495 |
| Bois de Nouveau Taipei (1446) ⚠️ | Nouveau Taipei › Shulin District | 476 |
| Bois de Taipei (369) ⚠️ | Nouveau Taipei › Tamsui District | 472 |
| Bois de Nouveau Taipei (1443) ⚠️ | Nouveau Taipei › Bali District | 404 |
| Forêt de Nouveau Taipei (20) ⚠️ | Nouveau Taipei › Sanxia District | 370 |
| Bois de Nouveau Taipei (108) ⚠️ | Nouveau Taipei › Sanxia District | 288 |
| Bois de Taipei (395) ⚠️ | Nouveau Taipei › Xizhi District | 283 |
| Bois de Nouveau Taipei (1450) ⚠️ | Nouveau Taipei › Wanli District | 277 |
| Bois de Nouveau Taipei (1439) ⚠️ | Nouveau Taipei › Wanli District | 272 |
| Bois de Nouveau Taipei (1545) ⚠️ | Nouveau Taipei › Sanxia District | 266 |
| Bois de Nouveau Taipei (786) ⚠️ | Nouveau Taipei › Ruifang District | 187 |
| Bois de Nouveau Taipei (1447) ⚠️ | Nouveau Taipei › Xindian District | 183 |
| Bois de Nouveau Taipei (1456) ⚠️ | Nouveau Taipei › Xindian District | 151 |
| Bois de Nouveau Taipei (85) ⚠️ | Nouveau Taipei › Tucheng District | 148 |
| Bois de Nouveau Taipei (1425) ⚠️ | Nouveau Taipei › Ruifang District | 144 |
| Bois de Nouveau Taipei (1455) ⚠️ | Nouveau Taipei › Xindian District | 142 |
| Bois de Nouveau Taipei (1547) ⚠️ | Nouveau Taipei › Wulai District | 134 |
| Bois de Nouveau Taipei (1531) ⚠️ | Nouveau Taipei › Taishan District | 131 |
| Bois de Nouveau Taipei (1440) ⚠️ | Nouveau Taipei › Xizhi District | 127 |
| Bois de Nouveau Taipei (1553) | Nouveau Taipei › Ruifang District | 125 |
| Bois de Nouveau Taipei (1561) | Nouveau Taipei › Jinshan District | 121 |
| Bois de Nouveau Taipei (1442) | Nouveau Taipei › Xizhi District | 118 |
| Bois de Nouveau Taipei (1449) | Nouveau Taipei › Tucheng District | 116 |
| Bois de Nouveau Taipei (1554) | Nouveau Taipei › Xizhi District | 114 |
| Bois de Nouveau Taipei (1432) | Nouveau Taipei › Xizhi District | 109 |
| New Taipei Metropolitan Park | Nouveau Taipei › Wugu District | 106 |
| Bois de Nouveau Taipei (4) | Nouveau Taipei › Ruifang District | 91 |
| Bois de Nouveau Taipei (1533) | Nouveau Taipei › Taishan District | 80 |
| Forêt de Nouveau Taipei (165) | Nouveau Taipei › Sanzhi District | 80 |
| Bois de Nouveau Taipei (785) | Nouveau Taipei › Shuangxi District | 73 |
| Bois de Nouveau Taipei (1427) | Nouveau Taipei › Xinzhuang District | 66 |
| Bois de Nouveau Taipei (1555) | Nouveau Taipei › Ruifang District | 66 |
| Bois de Taipei (397) | — | 66 |
| Bois de Nouveau Taipei (1522) | Nouveau Taipei › Tamsui District | 64 |
| Bois de Nouveau Taipei (607) | Nouveau Taipei › Jinshan District | 63 |
| Bois de Nouveau Taipei (1550) | Nouveau Taipei › Tamsui District | 63 |
| Bois de Nouveau Taipei (1441) | Nouveau Taipei › Xizhi District | 59 |
| Bois de Nouveau Taipei (31) | Nouveau Taipei › Wanli District | 56 |
| Bois de Nouveau Taipei (22) | Nouveau Taipei › Taishan District | 52 |
| Bois de Nouveau Taipei (90) | Nouveau Taipei › Wanli District | 52 |
| Bois de Nouveau Taipei (1567) | Nouveau Taipei › Tamsui District | 52 |
| Bois de Nouveau Taipei (738) | Nouveau Taipei › Jinshan District | 50 |
| Bois de Nouveau Taipei (1473) | Nouveau Taipei › Jinshan District | 49 |
| Bois de Taipei (361) | — | 48 |
| Bois de Nouveau Taipei (779) | Nouveau Taipei › Pingxi District | 47 |
| Forêt de Taipei (281) | Nouveau Taipei › Tamsui District | 47 |
| Bois de Nouveau Taipei (1445) | Nouveau Taipei › Bali District | 45 |
| Bois de Nouveau Taipei (145) | Nouveau Taipei › Linkou District | 44 |
| Bois de Nouveau Taipei (1444) | Nouveau Taipei › Bali District | 43 |
| Bois de Nouveau Taipei (1457) | Nouveau Taipei › Xindian District | 43 |
| Bois de Nouveau Taipei (604) | Nouveau Taipei › Shimen District | 41 |
| Bois de Nouveau Taipei (413) | Nouveau Taipei › Shimen District | 39 |
| Bois de Nouveau Taipei (736) | Nouveau Taipei › Shimen District | 38 |
| Bois de Nouveau Taipei (1431) | Nouveau Taipei › Wugu District | 38 |
| Bois de Nouveau Taipei (132) | Nouveau Taipei › Linkou District | 37 |
| Bois de Nouveau Taipei (1091) | Nouveau Taipei › Linkou District | 35 |
| Bois de Nouveau Taipei (464) | Nouveau Taipei › Sanzhi District | 34 |
| Bois de Nouveau Taipei (77) | Nouveau Taipei › Tucheng District | 33 |
| Bois de Nouveau Taipei (111) | Nouveau Taipei › Wugu District | 33 |
| Bois de Nouveau Taipei (582) | Nouveau Taipei › Jinshan District | 32 |
| Bois de Nouveau Taipei (55) | Nouveau Taipei › Xizhi District | 30 |
| Bois de Nouveau Taipei (500) | Nouveau Taipei › Shimen District | 30 |
| Bois de Nouveau Taipei (724) | Nouveau Taipei › Jinshan District | 30 |
| Bois de Nouveau Taipei (102) | Nouveau Taipei › Wanli District | 29 |
| Bois de Nouveau Taipei (1463) | Nouveau Taipei › Linkou District | 29 |
| Bois de Nouveau Taipei (96) | Nouveau Taipei › Wanli District | 28 |
| Bois de Nouveau Taipei (73) | Nouveau Taipei › Tucheng District | 27 |
| Bois de Nouveau Taipei (80) | Nouveau Taipei › Zhonghe District | 27 |
| Bois de Nouveau Taipei (71) | Nouveau Taipei › Xindian District | 26 |
| Bois de Nouveau Taipei (176) | Nouveau Taipei › Linkou District | 26 |
| Bois de Nouveau Taipei (501) | Nouveau Taipei › Sanzhi District | 26 |
| Bois de Nouveau Taipei (1461) | Nouveau Taipei › Linkou District | 26 |
| Bois de Nouveau Taipei (1559) | Nouveau Taipei › Wanli District | 26 |
| Bois de Nouveau Taipei (23) | Nouveau Taipei › Taishan District | 25 |
| Forêt de Taipei (279) | Nouveau Taipei › Tamsui District | 25 |
| Bois de Nouveau Taipei (291) | Nouveau Taipei › Sanzhi District | 24 |
| Bois de Nouveau Taipei (689) | Nouveau Taipei › Shimen District | 24 |
| Bois de Nouveau Taipei (695) | Nouveau Taipei › Shimen District | 24 |
| Bois de Nouveau Taipei (1569) | Nouveau Taipei › Pingxi District | 24 |
| Bois de Nouveau Taipei (107) | Nouveau Taipei › Sanxia District | 22 |
| Bois de Nouveau Taipei (1460) | Nouveau Taipei › Linkou District | 22 |
| Bois de Nouveau Taipei (151) | Nouveau Taipei › Linkou District | 21 |
| Bois de Nouveau Taipei (179) | Nouveau Taipei › Linkou District | 21 |
| 捷年GENE21+ | Nouveau Taipei › Gongliao District | 21 |
| Bois de Nouveau Taipei (1468) | Nouveau Taipei › Bali District | 20 |
| Forêt de Nouveau Taipei (164) | Nouveau Taipei › Tamsui District | 20 |
| Forêt de Nouveau Taipei (168) | Nouveau Taipei › Tamsui District | 20 |
| Bois de Nouveau Taipei (30) | Nouveau Taipei › Wugu District | 19 |
| Bois de Nouveau Taipei (134) | Nouveau Taipei › Linkou District | 19 |
| Bois de Nouveau Taipei (1532) | Nouveau Taipei › Bali District | 19 |
| Bois de Nouveau Taipei (1032) | Nouveau Taipei › Linkou District | 18 |
| Bois de Nouveau Taipei (1485) | Nouveau Taipei › Tamsui District | 18 |
| Bois de Nouveau Taipei (140) | Nouveau Taipei › Linkou District | 17 |
| Bois de Nouveau Taipei (276) | Nouveau Taipei › Sanzhi District | 17 |
| Bois de Nouveau Taipei (693) | Nouveau Taipei › Shimen District | 17 |
| 二格自然時光 | Nouveau Taipei › Shiding District | 17 |
| Bois de Nouveau Taipei (1541) | Nouveau Taipei › Sanzhi District | 17 |
| Bois de Nouveau Taipei | Nouveau Taipei › Xizhi District | 16 |
| Bois de Nouveau Taipei (6) | Nouveau Taipei › Shenkeng District | 16 |
| Bois de Nouveau Taipei (714) | Nouveau Taipei › Jinshan District | 16 |
| Bois de Nouveau Taipei (1430) | Nouveau Taipei › Xinzhuang District | 16 |
| Bois de Nouveau Taipei (1470) | Nouveau Taipei › Sanzhi District | 16 |
| Bois de Nouveau Taipei (46) | Nouveau Taipei › Ruifang District | 15 |
| Bois de Nouveau Taipei (298) | Nouveau Taipei › Tamsui District | 15 |
| 江子翠河口景觀河濱公園 | Nouveau Taipei › Banqiao District | 15 |
| Bois de Nouveau Taipei (1502) | Nouveau Taipei › Tamsui District | 15 |
| Bois de Nouveau Taipei (17) | Nouveau Taipei › Wanli District | 14 |
| Bois de Nouveau Taipei (224) | Nouveau Taipei › Sanzhi District | 14 |
| Bois de Nouveau Taipei (231) | Nouveau Taipei › Shimen District | 14 |
| Bois de Nouveau Taipei (550) | Nouveau Taipei › Shimen District | 14 |
| 溪洲河濱運動公園 | Nouveau Taipei › Banqiao District | 14 |
| Bois de Nouveau Taipei (870) | Nouveau Taipei › Wanli District | 14 |
| Bois de Nouveau Taipei (1537) | Nouveau Taipei › Shimen District | 14 |
| Bois de Nouveau Taipei (49) | Nouveau Taipei › Xizhi District | 13 |
| Bois de Nouveau Taipei (115) | Nouveau Taipei › Linkou District | 13 |
| Bois de Nouveau Taipei (122) | Nouveau Taipei › Linkou District | 13 |
| Bois de Nouveau Taipei (277) | Nouveau Taipei › Sanzhi District | 13 |
| Bois de Nouveau Taipei (494) | Nouveau Taipei › Sanzhi District | 13 |
| Bois de Nouveau Taipei (1429) | Nouveau Taipei › Wugu District | 13 |
| Bois de Nouveau Taipei (1462) | Nouveau Taipei › Linkou District | 13 |
| Bois de Nouveau Taipei (101) | Nouveau Taipei › Jinshan District | 12 |
| Bois de Nouveau Taipei (137) | Nouveau Taipei › Linkou District | 12 |
| Bois de Nouveau Taipei (290) | Nouveau Taipei › Sanzhi District | 12 |
| Bois de Nouveau Taipei (397) | Nouveau Taipei › Tamsui District | 12 |
| Bois de Nouveau Taipei (403) | Nouveau Taipei › Tamsui District | 12 |
| Bois de Nouveau Taipei (406) | Nouveau Taipei › Shimen District | 12 |
| Bois de Nouveau Taipei (430) | Nouveau Taipei › Shimen District | 12 |
| Bois de Nouveau Taipei (527) | Nouveau Taipei › Shimen District | 12 |
| Bois de Nouveau Taipei (555) | Nouveau Taipei › Shimen District | 12 |
| 疏洪中央公園 | Nouveau Taipei › Wugu District | 12 |
| Bois de Taipei (252) | — | 12 |
| Bois de Nouveau Taipei (1469) | Nouveau Taipei › Tamsui District | 12 |
| Bois de Nouveau Taipei (1539) | Nouveau Taipei › Sanzhi District | 12 |
| Bois de Nouveau Taipei (186) | Nouveau Taipei › Linkou District | 11 |
| Bois de Nouveau Taipei (304) | Nouveau Taipei › Tamsui District | 11 |
| Bois de Nouveau Taipei (486) | Nouveau Taipei › Sanzhi District | 11 |
| Bois de Nouveau Taipei (687) | Nouveau Taipei › Shimen District | 11 |
| Bois de Nouveau Taipei (1434) | Nouveau Taipei › Xizhi District | 11 |
| Bois de Nouveau Taipei (1465) | Nouveau Taipei › Linkou District | 11 |
| Bois de Nouveau Taipei (1551) | Nouveau Taipei › Tamsui District | 11 |
| Bois de Nouveau Taipei (57) | Nouveau Taipei › Linkou District | 10 |
| Forêt de Nouveau Taipei (19) | Nouveau Taipei › Gongliao District | 10 |
| 獅頭山公園 | Nouveau Taipei › Jinshan District | 10 |
| Bois de Nouveau Taipei (106) | Nouveau Taipei › Sanxia District | 10 |
| Bois de Nouveau Taipei (110) | Nouveau Taipei › Wugu District | 10 |
| Bois de Nouveau Taipei (389) | Nouveau Taipei › Sanzhi District | 10 |
| Bois de Nouveau Taipei (396) | Nouveau Taipei › Sanzhi District | 10 |
| Bois de Nouveau Taipei (428) | Nouveau Taipei › Shimen District | 10 |
| Bois de Nouveau Taipei (488) | Nouveau Taipei › Sanzhi District | 10 |
| 疏洪沼澤公園 | Nouveau Taipei › Wugu District | 10 |
| 永和綠寶石河濱公園 | Nouveau Taipei › Yonghe District | 10 |
| Bois de Nouveau Taipei (1428) | Nouveau Taipei › Taishan District | 10 |
| Bois de Nouveau Taipei (1535) | Nouveau Taipei › Xizhi District | 10 |
| Forêt de Nouveau Taipei (162) | Nouveau Taipei › Tamsui District | 10 |
| 三鶯藝術村 ⚠️ | Nouveau Taipei › Yingge District | 9 |
| Bois de Nouveau Taipei (109) ⚠️ | Nouveau Taipei › Wugu District | 9 |
| Bois de Nouveau Taipei (219) ⚠️ | Nouveau Taipei › Tamsui District | 9 |
| Bois de Nouveau Taipei (435) ⚠️ | Nouveau Taipei › Shimen District | 9 |
| Bois de Nouveau Taipei (495) ⚠️ | Nouveau Taipei › Shimen District | 9 |
| Bois de Nouveau Taipei (573) ⚠️ | Nouveau Taipei › Shimen District | 9 |
| Bois de Nouveau Taipei (658) ⚠️ | Nouveau Taipei › Shimen District | 9 |
| 二重疏洪運動公園 ⚠️ | Nouveau Taipei › Sanchong District | 9 |
| 幸福水漾公園 ⚠️ | Nouveau Taipei › Sanchong District | 9 |
| Yanping Riverside Park ⚠️ | Nouveau Taipei › Sanchong District | 9 |
| Bois de Nouveau Taipei (822) ⚠️ | Nouveau Taipei › Wanli District | 9 |
| Bois de Nouveau Taipei (923) ⚠️ | Nouveau Taipei › Yingge District | 9 |
| 淡水河畔公園 ⚠️ | Nouveau Taipei › Sanchong District | 9 |
| Bois de Nouveau Taipei (1437) ⚠️ | Nouveau Taipei › Ruifang District | 9 |
| Bois de Nouveau Taipei (1464) ⚠️ | Nouveau Taipei › Linkou District | 9 |
| Bois de Nouveau Taipei (1565) ⚠️ | Nouveau Taipei › Ruifang District | 9 |
| 南湖右岸河濱公園 ⚠️ | Nouveau Taipei › Xizhi District | 8 |
| 柑園河濱公園 ⚠️ | Nouveau Taipei › Shulin District | 8 |
| 城林人工濕地 ⚠️ | Nouveau Taipei › Banqiao District | 8 |
| Bois de Nouveau Taipei (105) ⚠️ | Nouveau Taipei › Tamsui District | 8 |
| Bois de Nouveau Taipei (120) ⚠️ | Nouveau Taipei › Linkou District | 8 |
| Bois de Nouveau Taipei (218) ⚠️ | Nouveau Taipei › Sanzhi District | 8 |
| Bois de Nouveau Taipei (764) ⚠️ | Nouveau Taipei › Shimen District | 8 |
| Bois de Nouveau Taipei (770) ⚠️ | Nouveau Taipei › Shimen District | 8 |
| 西盛環保公園 ⚠️ | Nouveau Taipei › Xinzhuang District | 8 |
| Bois de Nouveau Taipei (839) ⚠️ | Nouveau Taipei › Wanli District | 8 |
| Bois de Nouveau Taipei (889) ⚠️ | Nouveau Taipei › Xizhi District | 8 |
| Bois de Nouveau Taipei (1471) ⚠️ | Nouveau Taipei › Ruifang District | 8 |
| Bois de Nouveau Taipei (1480) ⚠️ | Nouveau Taipei › Tamsui District | 8 |
| Yehliu Geopark ⚠️ | Nouveau Taipei › Wanli District | 8 |
| 疏洪生態公園 ⚠️ | Nouveau Taipei › Wugu District | 7 |
| Bois de Nouveau Taipei (36) ⚠️ | Nouveau Taipei › Xizhi District | 7 |
| Bois de Nouveau Taipei (45) ⚠️ | Nouveau Taipei › Ruifang District | 7 |
| Bois de Nouveau Taipei (47) ⚠️ | Nouveau Taipei › Ruifang District | 7 |
| Bois de Nouveau Taipei (61) ⚠️ | Nouveau Taipei › Tucheng District | 7 |
| Bois de Nouveau Taipei (93) ⚠️ | Nouveau Taipei › Wanli District | 7 |
| Bois de Nouveau Taipei (129) ⚠️ | Nouveau Taipei › Wugu District | 7 |
| Bois de Nouveau Taipei (155) ⚠️ | Nouveau Taipei › Linkou District | 7 |
| Bois de Nouveau Taipei (175) ⚠️ | Nouveau Taipei › Linkou District | 7 |
| Bois de Nouveau Taipei (252) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| Bois de Nouveau Taipei (363) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| Bois de Nouveau Taipei (407) ⚠️ | Nouveau Taipei › Shimen District | 7 |
| Bois de Nouveau Taipei (533) ⚠️ | Nouveau Taipei › Shimen District | 7 |
| Bois de Nouveau Taipei (625) ⚠️ | Nouveau Taipei › Sanzhi District | 7 |
| Bois de Nouveau Taipei (634) ⚠️ | Nouveau Taipei › Sanzhi District | 7 |
| Bois de Nouveau Taipei (686) ⚠️ | Nouveau Taipei › Shimen District | 7 |
| Bois de Nouveau Taipei (711) ⚠️ | Nouveau Taipei › Jinshan District | 7 |
| Bois de Nouveau Taipei (715) ⚠️ | Nouveau Taipei › Jinshan District | 7 |
| Bois de Nouveau Taipei (765) ⚠️ | Nouveau Taipei › Shimen District | 7 |
| Bois de Nouveau Taipei (771) ⚠️ | Nouveau Taipei › Shimen District | 7 |
| 疏洪親水公園 ⚠️ | Nouveau Taipei › Sanchong District | 7 |
| Bois de Nouveau Taipei (821) ⚠️ | Nouveau Taipei › Wanli District | 7 |
| Forêt de Nouveau Taipei (61) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| Forêt de Nouveau Taipei (80) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| 坪林臺灣油杉自然保留區 (5) ⚠️ | Nouveau Taipei › Pinglin District | 7 |
| Bois de Nouveau Taipei (1478) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| Bois de Nouveau Taipei (1544) ⚠️ | Nouveau Taipei › Ruifang District | 7 |
| Forêt de Nouveau Taipei (163) ⚠️ | Nouveau Taipei › Tamsui District | 7 |
| Xinchuang Sports Park ⚠️ | Nouveau Taipei › Xinzhuang District | 6 |
| Sunshine Sports Park ⚠️ | Nouveau Taipei › Xindian District | 6 |
| Forêt de Nouveau Taipei (11) ⚠️ | Nouveau Taipei › Zhonghe District | 6 |
| Bois de Nouveau Taipei (135) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (138) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (147) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (157) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (166) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (185) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (196) ⚠️ | Nouveau Taipei › Linkou District | 6 |
| Bois de Nouveau Taipei (364) ⚠️ | Nouveau Taipei › Tamsui District | 6 |
| Bois de Nouveau Taipei (385) ⚠️ | Nouveau Taipei › Sanzhi District | 6 |
| Bois de Nouveau Taipei (608) ⚠️ | Nouveau Taipei › Sanzhi District | 6 |
| Bois de Nouveau Taipei (701) ⚠️ | Nouveau Taipei › Jinshan District | 6 |
| Bois de Nouveau Taipei (775) ⚠️ | Nouveau Taipei › Jinshan District | 6 |
| 光復賞鳥河濱公園 ⚠️ | Nouveau Taipei › Banqiao District | 6 |
| Bois de Nouveau Taipei (886) ⚠️ | Nouveau Taipei › Xizhi District | 6 |
| 植物展示區 ⚠️ | Nouveau Taipei › Wulai District | 6 |
| Forêt de Nouveau Taipei (73) ⚠️ | Nouveau Taipei › Tamsui District | 6 |
| Bois de Nouveau Taipei (1072) ⚠️ | Nouveau Taipei › Sanxia District | 6 |
| Bois de Nouveau Taipei (1185) ⚠️ | Nouveau Taipei › Wanli District | 6 |
| Bois de Nouveau Taipei (1448) ⚠️ | Nouveau Taipei › Yingge District | 6 |
| Bois de Nouveau Taipei (1519) ⚠️ | Nouveau Taipei › Tamsui District | 6 |
| Bois de Taipei (401) ⚠️ | Nouveau Taipei › Sanzhi District | 6 |
| Bois de Nouveau Taipei (1568) ⚠️ | Nouveau Taipei › Pingxi District | 6 |
| 原住民主題公園 ⚠️ | Nouveau Taipei › Shulin District | 5 |
| 浮洲人工濕地 ⚠️ | Nouveau Taipei › Banqiao District | 5 |
| Bois de Nouveau Taipei (12) ⚠️ | Nouveau Taipei › Ruifang District | 5 |
| Bois de Nouveau Taipei (104) ⚠️ | Nouveau Taipei › Shimen District | 5 |
| Bois de Nouveau Taipei (113) ⚠️ | Nouveau Taipei › Wugu District | 5 |
| Bois de Nouveau Taipei (121) ⚠️ | Nouveau Taipei › Linkou District | 5 |
| Bois de Nouveau Taipei (201) ⚠️ | Nouveau Taipei › Linkou District | 5 |
| Bois de Nouveau Taipei (225) ⚠️ | Nouveau Taipei › Sanzhi District | 5 |
| Bois de Nouveau Taipei (251) ⚠️ | Nouveau Taipei › Tamsui District | 5 |
| Bois de Nouveau Taipei (297) ⚠️ | Nouveau Taipei › Sanzhi District | 5 |
| Bois de Nouveau Taipei (373) ⚠️ | Nouveau Taipei › Sanzhi District | 5 |
| Bois de Nouveau Taipei (383) ⚠️ | Nouveau Taipei › Sanzhi District | 5 |
| Bois de Nouveau Taipei (636) ⚠️ | Nouveau Taipei › Sanzhi District | 5 |
| Bois de Nouveau Taipei (751) ⚠️ | Nouveau Taipei › Shimen District | 5 |
| 浮洲藝術河濱公園 ⚠️ | Nouveau Taipei › Banqiao District | 5 |
| 疏洪荷花公園 ⚠️ | Nouveau Taipei › Sanchong District | 5 |
| Parc de Nouveau Taipei (72) ⚠️ | Nouveau Taipei › Sanchong District | 5 |
| Bois de Nouveau Taipei (798) ⚠️ | Nouveau Taipei › Xizhi District | 5 |
| 永和綠光河岸公園 ⚠️ | Nouveau Taipei › Yonghe District | 5 |
| Xiulang Leisure Park ⚠️ | Nouveau Taipei › Zhonghe District | 5 |
| Bois de Nouveau Taipei (835) ⚠️ | Nouveau Taipei › Wanli District | 5 |
| Bois de Nouveau Taipei (958) ⚠️ | Nouveau Taipei › Xizhi District | 5 |
| Forêt de Nouveau Taipei (62) ⚠️ | Nouveau Taipei › Tamsui District | 5 |
| Bois de Nouveau Taipei (1071) ⚠️ | Nouveau Taipei › Sanxia District | 5 |
| Bois de Nouveau Taipei (1274) ⚠️ | Nouveau Taipei › Pingxi District | 5 |
| Bois de Nouveau Taipei (1298) ⚠️ | Nouveau Taipei › Gongliao District | 5 |
| Bois de Nouveau Taipei (1302) ⚠️ | Nouveau Taipei › Sanxia District | 5 |
| Bois de Nouveau Taipei (1451) ⚠️ | Nouveau Taipei › Wanli District | 5 |
| Bois de Nouveau Taipei (1467) ⚠️ | Nouveau Taipei › Wugu District | 5 |
| Bois de Nouveau Taipei (1514) ⚠️ | Nouveau Taipei › Tamsui District | 5 |
| Bois de Nouveau Taipei (1543) ⚠️ | Nouveau Taipei › Wugu District | 5 |
| 823 Memorial Park(No. 4 Park) ⚠️ | Nouveau Taipei › Zhonghe District | 4 |
| 水碓公園 ⚠️ | Nouveau Taipei › Wugu District | 4 |
| Parc de Nouveau Taipei (11) ⚠️ | Nouveau Taipei › Banqiao District | 4 |
| Bois de Nouveau Taipei (54) ⚠️ | Nouveau Taipei › Xizhi District | 4 |
| Bois de Nouveau Taipei (65) ⚠️ | Nouveau Taipei › Tucheng District | 4 |
| Bois de Nouveau Taipei (98) ⚠️ | Nouveau Taipei › Wanli District | 4 |
| Bois de Nouveau Taipei (114) ⚠️ | Nouveau Taipei › Wugu District | 4 |
| Bois de Nouveau Taipei (127) ⚠️ | Nouveau Taipei › Wugu District | 4 |
| Bois de Nouveau Taipei (153) ⚠️ | Nouveau Taipei › Linkou District | 4 |
| Bois de Nouveau Taipei (177) ⚠️ | Nouveau Taipei › Linkou District | 4 |
| Bois de Nouveau Taipei (184) ⚠️ | Nouveau Taipei › Linkou District | 4 |
| Bois de Nouveau Taipei (220) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (221) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (223) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (233) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (253) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (287) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Bois de Nouveau Taipei (362) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Bois de Nouveau Taipei (475) ⚠️ | Nouveau Taipei › Shimen District | 4 |
| Bois de Nouveau Taipei (487) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Bois de Nouveau Taipei (577) ⚠️ | Nouveau Taipei › Shimen District | 4 |
| Bois de Nouveau Taipei (616) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Bois de Nouveau Taipei (626) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Bois de Nouveau Taipei (627) ⚠️ | Nouveau Taipei › Shimen District | 4 |
| Bois de Nouveau Taipei (635) ⚠️ | Nouveau Taipei › Shimen District | 4 |
| Bois de Nouveau Taipei (692) ⚠️ | Nouveau Taipei › Shimen District | 4 |
| 三重環保河濱公園 ⚠️ | Nouveau Taipei › Sanchong District | 4 |
| Bois de Nouveau Taipei (834) ⚠️ | Nouveau Taipei › Wanli District | 4 |
| Bois de Nouveau Taipei (838) ⚠️ | Nouveau Taipei › Wanli District | 4 |
| 媽祖田河濱公園 ⚠️ | Nouveau Taipei › Tucheng District | 4 |
| Parc de Nouveau Taipei (85) ⚠️ | Nouveau Taipei › Sanxia District | 4 |
| Bois de Nouveau Taipei (872) ⚠️ | Nouveau Taipei › Wanli District | 4 |
| 文化大學華林實驗林場 ⚠️ | Nouveau Taipei › Xindian District | 4 |
| Bois de Nouveau Taipei (909) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (1240) ⚠️ | Nouveau Taipei › Pingxi District | 4 |
| Bois de Nouveau Taipei (1305) ⚠️ | Nouveau Taipei › Sanxia District | 4 |
| Bois de Nouveau Taipei (1438) ⚠️ | Nouveau Taipei › Ruifang District | 4 |
| Bois de Nouveau Taipei (1458) ⚠️ | Nouveau Taipei › Zhonghe District | 4 |
| Bois de Nouveau Taipei (1487) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| Bois de Nouveau Taipei (1517) ⚠️ | Nouveau Taipei › Tamsui District | 4 |
| 鹿角溪溼地 ⚠️ | Nouveau Taipei › Shulin District | 4 |
| Bois de Nouveau Taipei (1542) ⚠️ | Nouveau Taipei › Sanzhi District | 4 |
| Guandu Riverside Park ⚠️ | — | 3 |
| 新海三期人工溼地 ⚠️ | Nouveau Taipei › Banqiao District | 3 |
| Bois de Nouveau Taipei (29) ⚠️ | Nouveau Taipei › Wugu District | 3 |
| Bois de Nouveau Taipei (48) ⚠️ | Nouveau Taipei › Pinglin District | 3 |
| Bois de Nouveau Taipei (83) ⚠️ | Nouveau Taipei › Zhonghe District | 3 |
| Bois de Nouveau Taipei (95) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| Bois de Nouveau Taipei (103) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| Bois de Nouveau Taipei (128) ⚠️ | Nouveau Taipei › Wugu District | 3 |
| Bois de Nouveau Taipei (152) ⚠️ | Nouveau Taipei › Linkou District | 3 |
| Bois de Nouveau Taipei (161) ⚠️ | Nouveau Taipei › Linkou District | 3 |
| Bois de Nouveau Taipei (205) ⚠️ | Nouveau Taipei › Linkou District | 3 |
| Bois de Nouveau Taipei (266) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (271) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (340) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (353) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (417) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (421) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (423) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (465) ⚠️ | Nouveau Taipei › Sanzhi District | 3 |
| Bois de Nouveau Taipei (467) ⚠️ | Nouveau Taipei › Sanzhi District | 3 |
| Bois de Nouveau Taipei (468) ⚠️ | Nouveau Taipei › Sanzhi District | 3 |
| Bois de Nouveau Taipei (504) ⚠️ | Nouveau Taipei › Yingge District | 3 |
| Bois de Nouveau Taipei (605) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (615) ⚠️ | Nouveau Taipei › Sanzhi District | 3 |
| Bois de Nouveau Taipei (673) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (681) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (691) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (733) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (735) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| 南靖陶藝河濱公園 ⚠️ | Nouveau Taipei › Yingge District | 3 |
| Parc de Nouveau Taipei (69) ⚠️ | Nouveau Taipei › Banqiao District | 3 |
| 疏洪圳邊公園 ⚠️ | Nouveau Taipei › Wugu District | 3 |
| Bois de Nouveau Taipei (804) ⚠️ | Nouveau Taipei › Xizhi District | 3 |
| 秀朗清溪河濱公園 ⚠️ | Nouveau Taipei › Xindian District | 3 |
| Shihsanhang Cultural Park ⚠️ | Nouveau Taipei › Bali District | 3 |
| Bois de Nouveau Taipei (832) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| Bois de Nouveau Taipei (837) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| Bois de Nouveau Taipei (846) ⚠️ | Nouveau Taipei › Wugu District | 3 |
| Erbazi Botanical Garden ⚠️ | Nouveau Taipei › Xindian District | 3 |
| Bois de Nouveau Taipei (907) ⚠️ | Nouveau Taipei › Sanxia District | 3 |
| Bois de Nouveau Taipei (913) ⚠️ | Nouveau Taipei › Yingge District | 3 |
| 八里左岸公園 ⚠️ | Nouveau Taipei › Bali District | 3 |
| Bois de Nouveau Taipei (991) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| Forêt de Nouveau Taipei (85) ⚠️ | Nouveau Taipei › Xindian District | 3 |
| Bois de Nouveau Taipei (1064) ⚠️ | Nouveau Taipei › Sanzhi District | 3 |
| Bois de Nouveau Taipei (1070) ⚠️ | Nouveau Taipei › Yonghe District | 3 |
| Bois de Nouveau Taipei (1109) ⚠️ | Nouveau Taipei › Gongliao District | 3 |
| Bois de Nouveau Taipei (1133) ⚠️ | Nouveau Taipei › Shimen District | 3 |
| Bois de Nouveau Taipei (1234) ⚠️ | Nouveau Taipei › Wugu District | 3 |
| 坪林臺灣油杉自然保留區 (4) ⚠️ | Nouveau Taipei › Pinglin District | 3 |
| Bois de Nouveau Taipei (1253) ⚠️ | Nouveau Taipei › Shenkeng District | 3 |
| Bois de Nouveau Taipei (1261) ⚠️ | Nouveau Taipei › Shenkeng District | 3 |
| Bois de Nouveau Taipei (1262) ⚠️ | Nouveau Taipei › Shenkeng District | 3 |
| Bois de Nouveau Taipei (1281) ⚠️ | Nouveau Taipei › Pingxi District | 3 |
| 小碧潭公園 ⚠️ | Nouveau Taipei › Xindian District | 3 |
| Bois de Nouveau Taipei (1477) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (1481) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Forêt de Nouveau Taipei (157) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (1509) ⚠️ | Nouveau Taipei › Tamsui District | 3 |
| Bois de Nouveau Taipei (1534) ⚠️ | Nouveau Taipei › Linkou District | 3 |
| Forêt de Nouveau Taipei (170) ⚠️ | Nouveau Taipei › Ruifang District | 3 |
| 板橋區環河公園 ⚠️ | Nouveau Taipei › Banqiao District | 3 |
| Bois de Nouveau Taipei (1560) ⚠️ | Nouveau Taipei › Wanli District | 3 |
| 新北市樹林體育園區 ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| Parc de Nouveau Taipei (12) ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| 中幅鄰里公園 ⚠️ | Nouveau Taipei › Wanli District | 2 |
| Touqian Sports Park ⚠️ | Nouveau Taipei › Xinzhuang District | 2 |
| Renai Park ⚠️ | Nouveau Taipei › Yonghe District | 2 |
| Bois de Nouveau Taipei (16) ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| Parc de Nouveau Taipei (17) ⚠️ | Nouveau Taipei › Shulin District | 2 |
| 錦和運動公園 ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| 嘉穗公園 ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| Fuzhou Sports Park ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| 土城環保公園 ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| 打鳥埤人工濕地 ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| 公八萬坪公園 ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Gongqi Nature Park ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| 大屯自然公園 ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Forêt de Nouveau Taipei (12) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (33) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (14) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (58) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| 皇后鎮森林 ⚠️ | Nouveau Taipei › Sanxia District | 2 |
| Forêt de Nouveau Taipei (18) ⚠️ | Nouveau Taipei › Gongliao District | 2 |
| Bois de Nouveau Taipei (62) ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| Bois de Nouveau Taipei (69) ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| Bois de Nouveau Taipei (74) ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| Bois de Nouveau Taipei (76) ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| Bois de Nouveau Taipei (79) ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| Bois de Nouveau Taipei (89) ⚠️ | Nouveau Taipei › Wanli District | 2 |
| Bois de Nouveau Taipei (94) ⚠️ | Nouveau Taipei › Wanli District | 2 |
| Bois de Nouveau Taipei (112) ⚠️ | Nouveau Taipei › Wugu District | 2 |
| Bois de Nouveau Taipei (118) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (125) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (130) ⚠️ | Nouveau Taipei › Wugu District | 2 |
| Bois de Nouveau Taipei (136) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (144) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (148) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (150) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (160) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (173) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (182) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (213) ⚠️ | Nouveau Taipei › Wugu District | 2 |
| Bois de Nouveau Taipei (216) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (222) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (228) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (230) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (240) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (264) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (278) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (292) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (305) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (329) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (332) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (333) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (336) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (337) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (348) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (351) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (352) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (390) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (399) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (416) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (420) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (444) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (457) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (461) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (466) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (474) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (548) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (556) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (558) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (563) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (564) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (578) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (581) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (585) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (586) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (589) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (590) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (592) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (596) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (597) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (603) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (606) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (670) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (675) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (730) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| Bois de Nouveau Taipei (739) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (741) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| Bois de Nouveau Taipei (752) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| Bois de Nouveau Taipei (757) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| Bois de Nouveau Taipei (777) ⚠️ | Nouveau Taipei › Ruifang District | 2 |
| Bois de Nouveau Taipei (780) ⚠️ | Nouveau Taipei › Ruifang District | 2 |
| Bois de Nouveau Taipei (788) ⚠️ | Nouveau Taipei › Pingxi District | 2 |
| Parc de Nouveau Taipei (70) ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| Parc de Nouveau Taipei (71) ⚠️ | Nouveau Taipei › Banqiao District | 2 |
| Bois de Nouveau Taipei (802) ⚠️ | Nouveau Taipei › Xizhi District | 2 |
| Parc de Nouveau Taipei (74) ⚠️ | Nouveau Taipei › Bali District | 2 |
| Bois de Nouveau Taipei (810) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (836) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| 土城媽祖田運動公園 ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| Bois de Nouveau Taipei (845) ⚠️ | Nouveau Taipei › Wugu District | 2 |
| Bois de Nouveau Taipei (871) ⚠️ | Nouveau Taipei › Wanli District | 2 |
| Yen-liao Beach Park ⚠️ | Nouveau Taipei › Gongliao District | 2 |
| Bois de Nouveau Taipei (892) ⚠️ | Nouveau Taipei › Xizhi District | 2 |
| 林口樂活公園 ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (906) ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| Fuhui Metropolitan Park ⚠️ | Nouveau Taipei › Xinzhuang District | 2 |
| Parc de Nouveau Taipei (123) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Parc de Nouveau Taipei (131) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (924) ⚠️ | Nouveau Taipei › Yingge District | 2 |
| Forêt de Nouveau Taipei (26) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (39) ⚠️ | Nouveau Taipei › Luzhou District | 2 |
| Forêt de Nouveau Taipei (43) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (46) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (56) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (63) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (76) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Zhanghe Wetlands ⚠️ | Nouveau Taipei › Zhonghe District | 2 |
| 三峽大熊櫻花林 ⚠️ | Nouveau Taipei › Sanxia District | 2 |
| Bois de Nouveau Taipei (1056) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (1068) ⚠️ | Nouveau Taipei › Sanzhi District | 2 |
| Bois de Nouveau Taipei (1078) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (1080) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Taipei (219) ⚠️ | Nouveau Taipei › Yonghe District | 2 |
| Bois de Nouveau Taipei (1099) ⚠️ | Nouveau Taipei › Linkou District | 2 |
| Bois de Nouveau Taipei (1101) ⚠️ | Nouveau Taipei › Shimen District | 2 |
| Bois de Nouveau Taipei (1108) ⚠️ | Nouveau Taipei › Gongliao District | 2 |
| Bois de Nouveau Taipei (1117) ⚠️ | Nouveau Taipei › Ruifang District | 2 |
| Bois de Nouveau Taipei (1184) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1201) ⚠️ | Nouveau Taipei › Jinshan District | 2 |
| Bois de Nouveau Taipei (1208) ⚠️ | Nouveau Taipei › Gongliao District | 2 |
| Bois de Nouveau Taipei (1257) ⚠️ | Nouveau Taipei › Shenkeng District | 2 |
| Yixuekeng Nature Park ⚠️ | Nouveau Taipei › Taishan District | 2 |
| 港仔坪龔提督高地 ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Forêt de Nouveau Taipei (139) ⚠️ | Nouveau Taipei › Xindian District | 2 |
| Bois de Nouveau Taipei (1375) ⚠️ | Nouveau Taipei › Sanxia District | 2 |
| 福隆海濱公園 ⚠️ | Nouveau Taipei › Gongliao District | 2 |
| Bois de Nouveau Taipei (1433) ⚠️ | Nouveau Taipei › Tucheng District | 2 |
| Bois de Nouveau Taipei (1482) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1486) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1491) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1497) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1528) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| Bois de Nouveau Taipei (1530) ⚠️ | Nouveau Taipei › Tamsui District | 2 |
| 親情河濱公園 ⚠️ | Nouveau Taipei › Xindian District | 2 |
| Xibei Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 太平運動公園 ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Linkou Rotary Park ⚠️ | Nouveau Taipei › Linkou District | 1 |
| 林口運動公園 ⚠️ | Nouveau Taipei › Linkou District | 1 |
| 板橋車站站前廣場 ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 猴硐生態教育園區 ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Bois de Nouveau Taipei (3) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Wuquan Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Yinyue Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Longmen Park ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| 二二八紀念公園 ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Dazhi Park ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| 仙公公園 ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Siwei Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 華江公園 ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 塭仔底溼地公園 ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 景觀公園 ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 中港綠堤 ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 獅子公園 ⚠️ | Nouveau Taipei › Wanli District | 1 |
| 陶瓷藝術園區 ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Forêt de Nouveau Taipei (7) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| 新北市忠靈祠 ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Zhongshan Park (2) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (18) ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| Hakka Museum New Taipei City Government ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| 環保公園 ⚠️ | Nouveau Taipei › Gongliao District | 1 |
| Guoguang Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 瑞芳公園 ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| 頂新公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 水碓運動公園 ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Changping Park ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| Bois de Nouveau Taipei (24) ⚠️ | Nouveau Taipei › Bali District | 1 |
| Bois de Nouveau Taipei (28) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| 員福社區公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (32) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| 光復簡易公園 ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Beiying Park ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Parc de Nouveau Taipei (39) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| 淡水河堤親水公園 ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Parc de Nouveau Taipei (41) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Tamsui Culture Park ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| 公二十三號公園 ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| 滬尾礟臺公園 ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Dachuang Park No.1 ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (40) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (41) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (43) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Jingmei Riverside Park ⚠️ | — | 1 |
| 三號公園 ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (44) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Bois de Nouveau Taipei (51) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Jingcheng Road ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 坪林石雕公園 ⚠️ | Nouveau Taipei › Pinglin District | 1 |
| Bois de Nouveau Taipei (64) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (72) ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| Bois de Nouveau Taipei (75) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (81) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (82) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (99) ⚠️ | Nouveau Taipei › Wanli District | 1 |
| Rose Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Bois de Nouveau Taipei (126) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Bois de Nouveau Taipei (131) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (141) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (142) ⚠️ | Nouveau Taipei › Bali District | 1 |
| Bois de Nouveau Taipei (156) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (159) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (164) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (169) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (171) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (180) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (183) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (190) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (197) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (199) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (203) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (206) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (209) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (210) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Parc de Nouveau Taipei (64) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (227) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (229) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (238) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (239) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (241) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (242) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (243) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (244) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (246) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (247) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (254) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (255) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (262) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (265) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (268) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (269) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (270) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (273) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (274) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (279) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (281) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (283) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (285) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (286) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (293) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (294) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (296) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (301) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (306) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (307) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (308) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (310) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (312) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (314) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (315) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (318) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (319) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (320) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (321) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (322) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (324) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (325) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (327) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (328) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (330) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (334) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (339) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (342) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (344) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (345) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (346) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (349) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (350) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (354) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (365) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (366) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (381) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (387) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (394) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (402) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (405) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (409) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (410) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (411) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (414) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (418) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (419) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (422) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (431) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (438) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (439) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (441) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (445) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (446) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (448) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (449) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (450) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (453) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (454) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (455) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (456) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (458) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (459) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (462) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (463) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (469) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (472) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (473) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (482) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (484) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (485) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (489) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (492) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (498) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (499) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Parc de Nouveau Taipei (66) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (502) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (510) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (511) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (512) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (514) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (516) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (521) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (522) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (524) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (525) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (530) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (531) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (532) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (535) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (536) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (537) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (539) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (540) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (542) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (544) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (545) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (553) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (559) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (561) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (562) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (565) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (567) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (568) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (569) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (570) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (571) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (572) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (579) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (580) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (584) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (587) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (591) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (594) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (595) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (598) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (599) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (601) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (602) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (621) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (624) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (637) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (648) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (652) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (662) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (664) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (665) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (667) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (668) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (671) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (672) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (676) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (712) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (719) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (721) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (723) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (725) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (726) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (728) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (734) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (737) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (742) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (744) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (767) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (774) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (776) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Bois de Nouveau Taipei (782) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Parc de Nouveau Taipei (68) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (791) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (792) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (793) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (795) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (800) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (801) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (803) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| 江翠礫間水岸公園 ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Bois de Nouveau Taipei (805) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Tongxing Park ⚠️ | Nouveau Taipei › Taishan District | 1 |
| Bois de Nouveau Taipei (806) ⚠️ | Nouveau Taipei › Bali District | 1 |
| 陽光廣場 ⚠️ | Nouveau Taipei › Bali District | 1 |
| Shuixian Park ⚠️ | Nouveau Taipei › Bali District | 1 |
| Shanggang Park ⚠️ | Nouveau Taipei › Bali District | 1 |
| 新北考古公園 ⚠️ | Nouveau Taipei › Bali District | 1 |
| 九族公園 ⚠️ | Nouveau Taipei › Taishan District | 1 |
| Bois de Nouveau Taipei (809) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (811) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (812) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (816) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (819) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (826) ⚠️ | Nouveau Taipei › Wanli District | 1 |
| Bois de Nouveau Taipei (828) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (833) ⚠️ | Nouveau Taipei › Wanli District | 1 |
| 後村堰極限運動園區 ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (844) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Bois de Nouveau Taipei (861) ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 大清水運動公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 清和社區公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 建安里香草花園 ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 廣興河濱公園 ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Zhihui Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Time Park ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 後港新公園 ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| Bois de Nouveau Taipei (883) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Parc de Nouveau Taipei (93) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (903) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (904) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 二重公園 ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Parc de Nouveau Taipei (101) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Parc de Nouveau Taipei (105) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| 雙鳳公園 ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 大公雞公園 ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (918) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (919) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (920) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 龍門運動公園 ⚠️ | Nouveau Taipei › Gongliao District | 1 |
| 野柳休閒公園 ⚠️ | Nouveau Taipei › Wanli District | 1 |
| 斬龍山遺址文化公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Time Park (2) ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 婦幼公園 ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Parc de Nouveau Taipei (121) ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Parc de Nouveau Taipei (122) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| 十四張歷史公園 ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Peace Park ⚠️ | Nouveau Taipei › Taishan District | 1 |
| 楓樹腳公園 ⚠️ | Nouveau Taipei › Taishan District | 1 |
| Bois de Nouveau Taipei (921) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 保長公園 ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (926) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| 萬福生態公園 ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| 防災體健公園 ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Chengde Park (2) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| 湖南公園 ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Fulu No. 1 Park ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| Fuhe Sports Park ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Bois de Nouveau Taipei (968) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 長仁公園 ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| 夢幻寺閉關中心 ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| 水尾景觀公園 ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| 眾樂園 ⚠️ | Nouveau Taipei › Bali District | 1 |
| Zhuangyuan Park ⚠️ | Nouveau Taipei › Bali District | 1 |
| Parc de Nouveau Taipei (178) ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| 文林公園 ⚠️ | Nouveau Taipei › Linkou District | 1 |
| 綠石槽景觀公園 ⚠️ | Nouveau Taipei › Shimen District | 1 |
| 中山里森林秘境 ⚠️ | Nouveau Taipei › Xindian District | 1 |
| 渡船頭公園 ⚠️ | Nouveau Taipei › Bali District | 1 |
| Forêt de Nouveau Taipei (31) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Forêt de Nouveau Taipei (37) ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Zumeng Sport Park ⚠️ | Nouveau Taipei › Linkou District | 1 |
| 山水步道 ⚠️ | Nouveau Taipei › Yingge District | 1 |
| 馬偕真愛森林 ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Dinggu Park ⚠️ | Nouveau Taipei › Bali District | 1 |
| 公一公園 ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Bois de Nouveau Taipei (974) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 桐花公園 ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (985) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (990) ⚠️ | Nouveau Taipei › Wanli District | 1 |
| Parc de Nouveau Taipei (196) ⚠️ | Nouveau Taipei › Shuangxi District | 1 |
| Forêt de Nouveau Taipei (45) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (51) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (53) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (54) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (57) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (58) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (72) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (74) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (77) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (78) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (994) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (1002) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (1010) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Forêt de Nouveau Taipei (83) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1023) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (1028) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| 菜園 ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Bois de Nouveau Taipei (1030) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Parc de Nouveau Taipei (211) ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Parc de Nouveau Taipei (213) ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Bois de Nouveau Taipei (1038) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| Forêt de Nouveau Taipei (86) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1039) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (1040) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Bois de Nouveau Taipei (1041) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 河堤公園 ⚠️ | Nouveau Taipei › Banqiao District | 1 |
| Parc de Nouveau Taipei (223) ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| 彭興親子公園 ⚠️ | Nouveau Taipei › Shulin District | 1 |
| 五股心環原公園 ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Bois de Nouveau Taipei (1047) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1049) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1050) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1051) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1054) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1057) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1058) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1059) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1060) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1062) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1063) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Bois de Nouveau Taipei (1065) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| Touhu Park ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Forêt de Nouveau Taipei (87) ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Yiren Park ⚠️ | Nouveau Taipei › Taishan District | 1 |
| Bois de Nouveau Taipei (1074) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1075) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1081) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1087) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1093) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1098) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| 瑪鋉運動公園 ⚠️ | Nouveau Taipei › Wanli District | 1 |
| Bois de Nouveau Taipei (1100) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| Bois de Nouveau Taipei (1102) ⚠️ | Nouveau Taipei › Shimen District | 1 |
| 五座寮(戀戀復興礦宿舍遺址) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Bois de Nouveau Taipei (1105) ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Bois de Nouveau Taipei (1106) ⚠️ | Nouveau Taipei › Gongliao District | 1 |
| Bois de Nouveau Taipei (1124) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (1125) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (1135) ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Bois de Nouveau Taipei (1168) ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Parc de Nouveau Taipei (242) ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| Fengshu Riverside Park ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Forêt de Nouveau Taipei (90) ⚠️ | Nouveau Taipei › Luzhou District | 1 |
| Forêt de Nouveau Taipei (100) ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Bois de Nouveau Taipei (1206) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| 台北大學黒森林 ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1212) ⚠️ | Nouveau Taipei › Shulin District | 1 |
| Forêt de Nouveau Taipei (112) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1214) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1233) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1235) ⚠️ | Nouveau Taipei › Bali District | 1 |
| 集智綠地 ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Bois de Nouveau Taipei (1239) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1241) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1244) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1248) ⚠️ | Nouveau Taipei › Shiding District | 1 |
| Bois de Nouveau Taipei (1249) ⚠️ | Nouveau Taipei › Shiding District | 1 |
| Bois de Nouveau Taipei (1250) ⚠️ | Nouveau Taipei › Shiding District | 1 |
| Bois de Nouveau Taipei (1251) ⚠️ | Nouveau Taipei › Shiding District | 1 |
| Bois de Nouveau Taipei (1259) ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| Bois de Nouveau Taipei (1266) ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| Bois de Nouveau Taipei (1269) ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| Bois de Nouveau Taipei (1273) ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| Bois de Nouveau Taipei (1279) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1282) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1286) ⚠️ | Nouveau Taipei › Pingxi District | 1 |
| Bois de Nouveau Taipei (1294) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1296) ⚠️ | Nouveau Taipei › Tucheng District | 1 |
| Bois de Nouveau Taipei (1297) ⚠️ | Nouveau Taipei › Yingge District | 1 |
| 五常公園 ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| Bois de Nouveau Taipei (1303) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Forêt de Nouveau Taipei (119) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (120) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1334) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Hunei Park ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Forêt de Nouveau Taipei (123) ⚠️ | Nouveau Taipei › Yonghe District | 1 |
| Forêt de Nouveau Taipei (124) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (125) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (132) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (135) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (137) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (142) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1341) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1364) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1369) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1372) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1379) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1390) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| Bois de Nouveau Taipei (1394) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1395) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1397) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Forêt de Nouveau Taipei (148) ⚠️ | Nouveau Taipei › Luzhou District | 1 |
| Forêt de Nouveau Taipei (155) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Bois de Nouveau Taipei (1426) ⚠️ | Nouveau Taipei › Xizhi District | 1 |
| Forêt de Nouveau Taipei (156) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Anbang Park ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| Da-Feng Park ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Bois de Nouveau Taipei (1459) ⚠️ | Nouveau Taipei › Linkou District | 1 |
| Bois de Nouveau Taipei (1466) ⚠️ | Nouveau Taipei › Wugu District | 1 |
| Bois de Nouveau Taipei (1476) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1490) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1492) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1505) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1506) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1508) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1529) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1536) ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| Bois de Nouveau Taipei (1540) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| The Arcade ⚠️ | Nouveau Taipei › Xinzhuang District | 1 |
| 員山公園 ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| Bois de Nouveau Taipei (1548) ⚠️ | Nouveau Taipei › Zhonghe District | 1 |
| 草地 (2) ⚠️ | Nouveau Taipei › Sanchong District | 1 |
| 榮興公園 ⚠️ | Nouveau Taipei › Ruifang District | 1 |
| Beihe Park ⚠️ | Nouveau Taipei › Bali District | 1 |
| Parc de Nouveau Taipei (277) ⚠️ | Nouveau Taipei › Xindian District | 1 |
| Forêt de Nouveau Taipei (160) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (166) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (167) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Forêt de Nouveau Taipei (169) ⚠️ | Nouveau Taipei › Tamsui District | 1 |
| Bois de Nouveau Taipei (1557) ⚠️ | Nouveau Taipei › Sanxia District | 1 |
| 半山雅簡易公園 ⚠️ | Nouveau Taipei › Taishan District | 1 |
| Bois de Nouveau Taipei (1562) ⚠️ | Nouveau Taipei › Jinshan District | 1 |
| Bois de Nouveau Taipei (1564) ⚠️ | Nouveau Taipei › Sanzhi District | 1 |
| 磺潭社區親水公園 ⚠️ | Nouveau Taipei › Wanli District | 1 |
| Bois de Nouveau Taipei (1570) ⚠️ | Nouveau Taipei › Shenkeng District | 1 |
| Lohas Park ⚠️ | — | 1 |

1 829 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 2698 parc(s) hors de la fenêtre 10–125 cellules (2673 trop petit(s), 25 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 158 |
| airport | 0 |
| prison | 0 |
| **Total déclaré** | **158** |
| dont dans une zone de ce territoire | 158 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Nouveau Taipei | 158 |
| Sanxia District | 90 |
| Yingge District | 21 |
| Tamsui District | 13 |
| Linkou District | 12 |
| Sanzhi District | 6 |
| Taishan District | 4 |
| Xizhi District | 4 |
| Wugu District | 4 |
| Xindian District | 3 |
| Jinshan District | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
