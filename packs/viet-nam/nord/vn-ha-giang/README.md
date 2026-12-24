# Hà Giang (Tuyên Quang)

Pack `vn-ha-giang` · version 1.1.0 · grille 200 m · Viêt Nam › Nord

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 233 720 |
| dont restreintes (aéroport, militaire, prison) | 6 |
| dont sans chemin (aucune voie à moins de 60 m) | 113 922 |
| dont en forêt, sans chemin non plus | 31 570 |
| dont traversées par un cours d'eau, sans chemin non plus | 2 265 |
| Cellules retirées par le masque d'eau | 463 |
| Villes | 73 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 209 |
| Repères pratiques | 1 203 |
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

## Villes (73)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Xã Bạch Ngọc | 5 529 | 2 | 5 527 | 0 | **5 527** | 3 077 (56 %) | 11 |
| Xã Linh Hồ | 5 415 | 17 | 5 398 | 0 | **5 398** | 2 450 (45 %) | 3 |
| Xã Tân Quang | 5 148 | 44 | 5 104 | 0 | **5 104** | 1 353 (27 %) | 2 |
| Xã Liên Hiệp | 4 851 | 0 | 4 851 | 0 | **4 851** | 554 (11 %) | 82 |
| Xã Mậu Duệ | 4 844 | 0 | 4 844 | 0 | **4 844** | 2 527 (52 %) |  |
| Xã Yên Minh | 4 659 | 0 | 4 659 | 0 | **4 659** | 2 744 (59 %) |  |
| Xã Đồng Tâm | 4 568 | 4 | 4 564 | 0 | **4 564** | 2 631 (58 %) | 3 |
| Xã Bắc Mê | 4 571 | 41 | 4 530 | 0 | **4 530** | 3 337 (74 %) |  |
| Xã Bằng Hành | 4 466 | 26 | 4 440 | 0 | **4 440** | 1 525 (34 %) | 13 |
| Xã Tùng Vài | 4 428 | 0 | 4 428 | 0 | **4 428** | 3 235 (73 %) |  |
| Xã Minh Sơn | 4 337 | 0 | 4 337 | 0 | **4 337** | 2 247 (52 %) |  |
| Xã Minh Ngọc | 4 463 | 129 | 4 334 | 0 | **4 334** | 2 003 (46 %) | 5 |
| Xã Thượng Sơn | 4 188 | 4 | 4 184 | 0 | **4 184** | 1 127 (27 %) |  |
| Xã Bắc Quang | 4 180 | 15 | 4 165 | 0 | **4 165** | 2 261 (54 %) | 1 |
| Xã Đường Hồng | 3 864 | 0 | 3 864 | 0 | **3 864** | 2 623 (68 %) | 8 |
| Xã Quang Bình | 3 827 | 0 | 3 827 | 0 | **3 827** | 1 286 (34 %) | 1 |
| Xã Du Già | 3 765 | 0 | 3 765 | 0 | **3 765** | 2 000 (53 %) |  |
| Xã Hồ Thầu | 3 735 | 0 | 3 735 | 0 | **3 735** | 1 335 (36 %) | 1 |
| Xã Xín Mần | 3 687 | 0 | 3 687 | 0 | **3 687** | 1 441 (39 %) |  |
| Xã Lùng Tám | 3 680 | 18 | 3 662 | 0 | **3 662** | 2 738 (75 %) | 1 |
| Xã Đồng Văn | 3 664 | 6 | 3 658 | 0 | **3 658** | 1 677 (46 %) | 12 |
| Xã Tùng Bá | 3 573 | 0 | 3 573 | 0 | **3 573** | 1 017 (28 %) | 1 |
| Xã Khuôn Lùng | 3 567 | 0 | 3 567 | 0 | **3 567** | 2 009 (56 %) |  |
| Xã Hùng An | 3 484 | 4 | 3 480 | 0 | **3 480** | 1 381 (40 %) |  |
| Xã Yên Cường | 3 452 | 0 | 3 452 | 0 | **3 452** | 2 288 (66 %) | 7 |
| Xã Bằng Lang | 3 385 | 0 | 3 385 | 0 | **3 385** | 1 620 (48 %) |  |
| Xã Vĩnh Tuy | 3 393 | 27 | 3 366 | 0 | **3 366** | 2 085 (62 %) |  |
| Xã Tân Trịnh | 3 363 | 2 | 3 361 | 0 | **3 361** | 2 186 (65 %) |  |
| Xã Phú Linh | 3 339 | 0 | 3 339 | 0 | **3 339** | 2 088 (63 %) | 1 |
| Xã Cao Bồ | 3 317 | 0 | 3 317 | 0 | **3 317** | 359 (11 %) | 1 |
| Xã Sơn Vĩ | 3 285 | 13 | 3 272 | 0 | **3 272** | 1 781 (54 %) | 7 |
| Xã Thuận Hòa | 3 211 | 0 | 3 211 | 0 | **3 211** | 2 252 (70 %) |  |
| Xã Thông Nguyên | 3 195 | 4 | 3 191 | 0 | **3 191** | 1 970 (62 %) |  |
| Xã Khâu Vai | 3 183 | 15 | 3 168 | 0 | **3 168** | 1 948 (61 %) |  |
| Xã Minh Tân | 3 160 | 0 | 3 160 | 0 | **3 160** | 1 887 (60 %) |  |
| Xã Ngọc Đường | 3 136 | 3 | 3 133 | 0 | **3 133** | 2 121 (68 %) |  |
| Xã Đường Thượng | 3 059 | 0 | 3 059 | 0 | **3 059** | 2 261 (74 %) |  |
| Xã Thanh Thủy | 3 041 | 0 | 3 041 | 0 | **3 041** | 200 (7 %) |  |
| Xã Quản Bạ | 3 038 | 0 | 3 038 | 0 | **3 038** | 1 617 (53 %) |  |
| Xã Tiên Nguyên | 2 964 | 1 | 2 963 | 0 | **2 963** | 1 346 (45 %) |  |
| Xã Quảng Nguyên | 2 924 | 0 | 2 924 | 0 | **2 924** | 1 220 (42 %) | 1 |
| Xã Lao Chải | 2 907 | 0 | 2 907 | 0 | **2 907** | 277 (10 %) |  |
| Xã Nậm Dịch | 2 892 | 0 | 2 892 | 0 | **2 892** | 705 (24 %) |  |
| Xã Tiên Yên | 2 873 | 0 | 2 873 | 0 | **2 873** | 1 282 (45 %) |  |
| Xã Lũng Cú | 2 832 | 0 | 2 832 | 0 | **2 832** | 1 221 (43 %) | 18 |
| Xã Bạch Đích | 2 838 | 11 | 2 827 | 0 | **2 827** | 1 208 (43 %) |  |
| Xã Việt Lâm | 2 830 | 4 | 2 826 | 0 | **2 826** | 1 040 (37 %) |  |
| Xã Mèo Vạc | 2 750 | 11 | 2 739 | 0 | **2 739** | 1 317 (48 %) | 1 |
| Xã Tát Ngà | 2 698 | 0 | 2 698 | 0 | **2 698** | 1 445 (54 %) |  |
| Xã Hoàng Su Phì | 2 561 | 0 | 2 561 | 0 | **2 561** | 913 (36 %) |  |
| Xã Nấm Dẩn | 2 532 | 0 | 2 532 | 0 | **2 532** | 1 389 (55 %) |  |
| Xã Xuân Giang | 2 529 | 0 | 2 529 | 0 | **2 529** | 1 553 (61 %) |  |
| Xã Cán Tỷ | 2 522 | 4 | 2 518 | 0 | **2 518** | 1 793 (71 %) |  |
| Xã Ngọc Long | 2 507 | 0 | 2 507 | 0 | **2 507** | 1 813 (72 %) |  |
| Xã Tân Tiến | 2 480 | 0 | 2 480 | 0 | **2 480** | 533 (21 %) |  |
| Xã Sà Phìn | 2 445 | 0 | 2 445 | 0 | **2 445** | 1 317 (54 %) |  |
| Xã Niêm Sơn | 2 454 | 13 | 2 441 | 0 | **2 441** | 1 213 (50 %) |  |
| Xã Nghĩa Thuận | 2 396 | 0 | 2 396 | 0 | **2 396** | 1 599 (67 %) | 1 |
| Phường Hà Giang 1 | 2 406 | 15 | 2 391 | 0 | **2 391** | 268 (11 %) | 13 |
| Xã Pà Vầy Sủ | 2 387 | 0 | 2 387 | 0 | **2 387** | 1 066 (45 %) |  |
| Xã Đồng Yên | 2 349 | 0 | 2 349 | 0 | **2 349** | 918 (39 %) |  |
| Xã Yên Thành | 2 320 | 0 | 2 320 | 0 | **2 320** | 1 271 (55 %) |  |
| Xã Phố Bảng | 2 259 | 0 | 2 259 | 0 | **2 259** | 1 304 (58 %) | 2 |
| Xã Vị Xuyên | 2 270 | 14 | 2 256 | 0 | **2 256** | 593 (26 %) | 1 |
| Xã Bản Máy | 2 249 | 0 | 2 249 | 0 | **2 249** | 934 (42 %) |  |
| Xã Sủng Máng | 2 247 | 0 | 2 247 | 0 | **2 247** | 1 696 (75 %) |  |
| Xã Giáp Trung | 2 149 | 0 | 2 149 | 0 | **2 149** | 1 626 (76 %) |  |
| Xã Trung Thịnh | 2 129 | 0 | 2 129 | 0 | **2 129** | 1 022 (48 %) |  |
| Xã Thàng Tín | 2 117 | 0 | 2 117 | 0 | **2 117** | 690 (33 %) |  |
| Xã Lũng Phìn | 2 073 | 0 | 2 073 | 0 | **2 073** | 1 411 (68 %) |  |
| Xã Thắng Mố | 2 013 | 0 | 2 013 | 0 | **2 013** | 1 031 (51 %) |  |
| Phường Hà Giang 2 | 1 793 | 16 | 1 777 | 6 | **1 771** | 870 (49 %) | 6 |
| Xã Pờ Ly Ngài | 1 443 | 0 | 1 443 | 0 | **1 443** | 798 (55 %) |  |

## Parcs (209)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Xã Thượng Sơn ⚠️ | Xã Cao Bồ | 17 783 |
| Bois de Xã Tùng Bá ⚠️ | Xã Tùng Bá | 4 049 |
| Bois de Xã Quang Bình ⚠️ | Xã Quang Bình | 1 670 |
| Bois de Xã Linh Hồ ⚠️ | Xã Linh Hồ | 1 543 |
| Bois de Xã Hồ Thầu ⚠️ | Xã Hồ Thầu | 1 424 |
| Bois de Xã Lâm Bình (30) ⚠️ | Xã Minh Ngọc | 977 |
| Bois de Xã Thượng Lâm (23) ⚠️ | Xã Yên Cường | 893 |
| Bois de Xã Minh Ngọc ⚠️ | Xã Minh Ngọc | 835 |
| Bois de Xã Mèo Vạc ⚠️ | Xã Mèo Vạc | 597 |
| Bois de Xã Bạch Xa ⚠️ | Xã Liên Hiệp | 467 |
| Bois de Xã Bạch Ngọc (4) ⚠️ | Xã Bạch Ngọc | 462 |
| Bois de Xã Liên Hiệp (22) ⚠️ | Xã Liên Hiệp | 405 |
| Bois de Xã Tân Quang (2) ⚠️ | Xã Tân Quang | 398 |
| Bois de Xã Lâm Bình (32) ⚠️ | Xã Bạch Ngọc | 394 |
| Bois de Xã Quảng Nguyên ⚠️ | Xã Quảng Nguyên | 386 |
| Bois de Xã Liên Hiệp (12) ⚠️ | Xã Liên Hiệp | 368 |
| Bois de Xã Liên Hiệp (23) ⚠️ | Xã Liên Hiệp | 354 |
| Bois de Xã Lâm Bình (75) ⚠️ | Xã Bạch Ngọc | 343 |
| Bois de Xã Lâm Bình (31) ⚠️ | Xã Linh Hồ | 320 |
| Bois de Xã Lâm Bình (74) ⚠️ | Xã Bạch Ngọc | 269 |
| Bois de Xã Bình An (28) ⚠️ | Xã Liên Hiệp | 268 |
| Bois de Xã Lâm Bình (33) ⚠️ | Xã Bạch Ngọc | 262 |
| Bois de Xã Trung Hà (4) ⚠️ | Xã Liên Hiệp | 258 |
| Bois de Xã Thượng Lâm (24) ⚠️ | Xã Yên Cường | 201 |
| Bois de Xã Bằng Hành (3) ⚠️ | Xã Bằng Hành | 198 |
| Bois de Xã Minh Ngọc (4) ⚠️ | Xã Minh Ngọc | 198 |
| Bois de Xã Liên Hiệp (11) ⚠️ | Xã Liên Hiệp | 197 |
| Bois de Xã Thượng Nông (43) ⚠️ | Xã Đường Hồng | 177 |
| Bois de Xã Liên Hiệp (40) ⚠️ | Xã Liên Hiệp | 171 |
| Bois de Xã Liên Hiệp (30) ⚠️ | Xã Liên Hiệp | 142 |
| Bois de Xã Liên Hiệp (3) ⚠️ | Xã Liên Hiệp | 126 |
| Bois de Xã Bạch Ngọc (2) ⚠️ | Xã Bạch Ngọc | 126 |
| Bois de Xã Thượng Nông (38) | Xã Đường Hồng | 125 |
| Bois de Xã Liên Hiệp (13) | Xã Liên Hiệp | 110 |
| Bois de Xã Liên Hiệp (25) | Xã Liên Hiệp | 109 |
| Bois de Xã Côn Lôn (26) | Xã Yên Cường | 108 |
| Bois de Xã Bạch Ngọc (5) | Xã Bạch Ngọc | 107 |
| Bois de Xã Đồng Tâm (3) | Xã Đồng Tâm | 105 |
| Bois de Xã Lâm Bình (66) | Xã Bạch Ngọc | 101 |
| Bois de Xã Trung Hà (16) | Xã Liên Hiệp | 100 |
| Bois de Xã Bằng Hành (5) | Xã Bằng Hành | 100 |
| Bois de Xã Trung Hà (15) | Xã Liên Hiệp | 99 |
| Bois de Xã Liên Hiệp (4) | Xã Liên Hiệp | 93 |
| Bois de Xã Liên Hiệp | Xã Liên Hiệp | 90 |
| Bois de Xã Liên Hiệp (39) | Xã Liên Hiệp | 90 |
| Bois de Xã Liên Hiệp (20) | Xã Liên Hiệp | 87 |
| Bois de Xã Liên Hiệp (18) | Xã Liên Hiệp | 83 |
| Bois de Xã Côn Lôn (24) | Xã Đường Hồng | 81 |
| Bois de Xã Côn Lôn (27) | Xã Yên Cường | 81 |
| Bois de Xã Bạch Ngọc | Xã Bạch Ngọc | 78 |
| Bois de Xã Yên Cường | Xã Yên Cường | 75 |
| Bois de Xã Liên Hiệp (59) | Xã Liên Hiệp | 73 |
| Bois de Xã Bạch Ngọc (3) | Xã Bạch Ngọc | 71 |
| Bois de Xã Liên Hiệp (24) | Xã Liên Hiệp | 71 |
| Bois de Xã Lâm Bình (39) | Xã Bạch Ngọc | 69 |
| Bois de Xã Liên Hiệp (2) | Xã Liên Hiệp | 69 |
| Bois de Xã Liên Hiệp (60) | Xã Liên Hiệp | 69 |
| Bois de Xã Trung Hà (12) | Xã Liên Hiệp | 68 |
| Bois de Xã Bằng Hành (7) | Xã Bằng Hành | 66 |
| Bois de Xã Liên Hiệp (58) | Xã Liên Hiệp | 66 |
| Bois de Xã Trung Hà (10) | Xã Liên Hiệp | 63 |
| Bois de Xã Bằng Hành (2) | Xã Bằng Hành | 62 |
| Bois de Xã Trung Hà (13) | Xã Liên Hiệp | 62 |
| Bois de Xã Liên Hiệp (53) | Xã Liên Hiệp | 60 |
| Bois de Xã Phú Linh | Xã Phú Linh | 59 |
| Bois de Xã Liên Hiệp (29) | Xã Liên Hiệp | 58 |
| Bois de Xã Liên Hiệp (44) | Xã Liên Hiệp | 58 |
| Bois de Xã Liên Hiệp (5) | Xã Liên Hiệp | 57 |
| Bois de Xã Thượng Nông (40) | Xã Đường Hồng | 55 |
| Bois de Xã Liên Hiệp (45) | Xã Liên Hiệp | 53 |
| Bois de Xã Liên Hiệp (62) | Xã Liên Hiệp | 51 |
| Bois de Xã Minh Quang (64) | Xã Liên Hiệp | 50 |
| Bois de Xã Liên Hiệp (47) | Xã Liên Hiệp | 49 |
| Bois de Xã Trung Hà (14) | Xã Liên Hiệp | 48 |
| Bois de Xã Liên Hiệp (52) | Xã Liên Hiệp | 47 |
| Bois de Xã Bằng Hành | Xã Bằng Hành | 43 |
| Bois de Xã Liên Hiệp (35) | Xã Liên Hiệp | 43 |
| Bois de Xã Bằng Hành (6) | Xã Bằng Hành | 43 |
| Bois de Xã Bằng Hành (8) | Xã Bằng Hành | 42 |
| Bois de Xã Bằng Hành (4) | Xã Bằng Hành | 41 |
| Bois de Xã Liên Hiệp (67) | Xã Liên Hiệp | 39 |
| Bois de Xã Liên Hiệp (51) | Xã Liên Hiệp | 38 |
| Bois de Xã Liên Hiệp (9) | Xã Liên Hiệp | 37 |
| Bois de Xã Liên Hiệp (48) | Xã Liên Hiệp | 37 |
| Bois de Xã Liên Hiệp (37) | Xã Liên Hiệp | 35 |
| Bois de Xã Minh Quang (63) | Xã Liên Hiệp | 34 |
| Bois de Xã Liên Hiệp (21) | Xã Liên Hiệp | 33 |
| Bois de Xã Minh Quang (68) | Xã Liên Hiệp | 32 |
| Bois de Xã Đường Hồng | Xã Đường Hồng | 31 |
| Bois de Xã Trung Hà (11) | — | 31 |
| Bois de Xã Liên Hiệp (43) | Xã Liên Hiệp | 30 |
| Bois de Xã Yên Cường (2) | Xã Yên Cường | 29 |
| Bois de Xã Thượng Nông (41) | Xã Đường Hồng | 29 |
| Bois de Xã Liên Hiệp (17) | Xã Liên Hiệp | 28 |
| Bois de Xã Liên Hiệp (31) | Xã Liên Hiệp | 28 |
| Bois de Xã Liên Hiệp (57) | Xã Liên Hiệp | 28 |
| Bois de Phường Hà Giang 2 (7) | Phường Hà Giang 2 | 28 |
| Bois de Xã Liên Hiệp (36) | Xã Liên Hiệp | 27 |
| Bois de Xã Bằng Hành (13) | Xã Bằng Hành | 25 |
| Bois de Xã Lâm Bình (63) | — | 24 |
| Bois de Xã Lũng Cú (5) | Xã Lũng Cú | 23 |
| Bois de Xã Lâm Bình (65) | — | 23 |
| Bois de Xã Minh Quang (69) | Xã Liên Hiệp | 22 |
| Bois de Xã Liên Hiệp (56) | Xã Liên Hiệp | 22 |
| Bois de Xã Đồng Tâm | Xã Đồng Tâm | 21 |
| Bois de Xã Liên Hiệp (15) | Xã Liên Hiệp | 21 |
| Bois de Xã Liên Hiệp (8) | Xã Liên Hiệp | 20 |
| Bois de Xã Liên Hiệp (33) | Xã Liên Hiệp | 20 |
| Bois de Xã Liên Hiệp (61) | Xã Liên Hiệp | 19 |
| Bois de Xã Linh Hồ (2) | Xã Linh Hồ | 19 |
| Bois de Xã Liên Hiệp (55) | Xã Liên Hiệp | 18 |
| Bois de Xã Đồng Văn (8) | Xã Đồng Văn | 17 |
| Bois de Xã Sơn Vĩ (7) | Xã Sơn Vĩ | 17 |
| Bois de Phường Hà Giang 1 | Phường Hà Giang 1 | 16 |
| Bois de Xã Côn Lôn (29) | Xã Yên Cường | 16 |
| Bois de Xã Trung Hà (8) | Xã Liên Hiệp | 16 |
| Bois de Xã Lũng Cú (3) | Xã Lũng Cú | 15 |
| Bois de Xã Liên Hiệp (54) | Xã Liên Hiệp | 14 |
| Bois de Xã Lũng Cú (8) | Xã Lũng Cú | 14 |
| Bois de Xã Nghĩa Thuận | Xã Nghĩa Thuận | 13 |
| Bois de Xã Liên Hiệp (14) | Xã Liên Hiệp | 13 |
| Bois de Xã Minh Quang (62) | — | 13 |
| Bois de Xã Liên Hiệp (19) | Xã Liên Hiệp | 13 |
| Forêt de Xã Lũng Cú | Xã Lũng Cú | 12 |
| Bois de Xã Minh Quang (61) | Xã Liên Hiệp | 12 |
| Bois de Xã Liên Hiệp (16) | Xã Liên Hiệp | 12 |
| Bois de Xã Liên Hiệp (26) | Xã Liên Hiệp | 12 |
| Bois de Xã Sơn Vĩ (3) | Xã Sơn Vĩ | 11 |
| Bois de Xã Bằng Hành (12) | Xã Bằng Hành | 11 |
| Bois de Xã Liên Hiệp (50) | Xã Liên Hiệp | 11 |
| Bois de Xã Minh Quang (67) | — | 10 |
| Bois de Xã Liên Hiệp (49) | Xã Liên Hiệp | 10 |
| Bois de Xã Liên Hiệp (42) ⚠️ | Xã Liên Hiệp | 9 |
| Bois de Xã Liên Hiệp (46) ⚠️ | Xã Liên Hiệp | 9 |
| Bois de Xã Liên Hiệp (28) ⚠️ | Xã Liên Hiệp | 8 |
| Bois de Xã Sơn Vĩ (6) ⚠️ | Xã Sơn Vĩ | 8 |
| Bois de Phường Hà Giang 2 (4) ⚠️ | Phường Hà Giang 2 | 7 |
| Bois de Xã Minh Quang (66) ⚠️ | — | 7 |
| Bois de Xã Liên Hiệp (64) ⚠️ | Xã Liên Hiệp | 7 |
| Bois de Xã Liên Hiệp (66) ⚠️ | Xã Liên Hiệp | 7 |
| Bois de Phường Hà Giang 1 (6) ⚠️ | Phường Hà Giang 1 | 6 |
| Bois de Xã Liên Hiệp (32) ⚠️ | Xã Liên Hiệp | 6 |
| Bois de Xã Liên Hiệp (38) ⚠️ | Xã Liên Hiệp | 6 |
| Bois de Xã Sơn Vĩ ⚠️ | Xã Sơn Vĩ | 5 |
| Forêt de Xã Lũng Cú (8) ⚠️ | Xã Lũng Cú | 5 |
| Bois de Xã Lũng Cú (4) ⚠️ | Xã Lũng Cú | 5 |
| Bois de Xã Liên Hiệp (34) ⚠️ | Xã Liên Hiệp | 5 |
| Bois de Xã Liên Hiệp (65) ⚠️ | Xã Liên Hiệp | 5 |
| Forêt de Xã Lũng Cú (9) ⚠️ | Xã Lũng Cú | 5 |
| Bois de Xã Liên Hiệp (6) ⚠️ | Xã Liên Hiệp | 4 |
| Bois de Xã Đồng Tâm (2) ⚠️ | Xã Đồng Tâm | 4 |
| Bois de Xã Liên Hiệp (63) ⚠️ | Xã Liên Hiệp | 4 |
| Bois de Phường Hà Giang 1 (5) ⚠️ | Phường Hà Giang 1 | 3 |
| Bois de Xã Phố Bảng (2) ⚠️ | Xã Phố Bảng | 3 |
| Bois de Xã Sơn Vĩ (5) ⚠️ | Xã Sơn Vĩ | 3 |
| Bois de Xã Lũng Cú (6) ⚠️ | Xã Lũng Cú | 3 |
| Bois de Xã Liên Hiệp (7) ⚠️ | Xã Liên Hiệp | 3 |
| Bois de Xã Lũng Cú (9) ⚠️ | Xã Lũng Cú | 3 |
| Bois de Xã Đồng Văn ⚠️ | Xã Đồng Văn | 2 |
| Bois de Xã Đồng Văn (6) ⚠️ | Xã Đồng Văn | 2 |
| Forêt de Xã Lũng Cú (6) ⚠️ | Xã Lũng Cú | 2 |
| Bois de Xã Bằng Hành (10) ⚠️ | Xã Bằng Hành | 2 |
| Bois de Xã Đường Hồng (2) ⚠️ | Xã Đường Hồng | 2 |
| Bois de Xã Đường Hồng (3) ⚠️ | Xã Đường Hồng | 2 |
| Bois de Phường Hà Giang 2 ⚠️ | Phường Hà Giang 2 | 1 |
| Bois de Phường Hà Giang 2 (5) ⚠️ | Phường Hà Giang 2 | 1 |
| Bois de Phường Hà Giang 1 (4) ⚠️ | Phường Hà Giang 1 | 1 |
| Parc de Xã Vị Xuyên ⚠️ | Xã Vị Xuyên | 1 |
| Bois de Xã Lũng Cú (2) ⚠️ | Xã Lũng Cú | 1 |
| Bois de Xã Phố Bảng ⚠️ | Xã Phố Bảng | 1 |
| Bois de Xã Đồng Văn (3) ⚠️ | Xã Đồng Văn | 1 |
| Bois de Xã Đồng Văn (9) ⚠️ | Xã Đồng Văn | 1 |
| Bois de Phường Hà Giang 1 (8) ⚠️ | Phường Hà Giang 1 | 1 |
| Bois de Phường Hà Giang 1 (9) ⚠️ | Phường Hà Giang 1 | 1 |
| Bois de Phường Hà Giang 2 (6) ⚠️ | Phường Hà Giang 2 | 1 |
| Bois de Phường Hà Giang 1 (10) ⚠️ | Phường Hà Giang 1 | 1 |
| Forêt de Xã Lũng Cú (3) ⚠️ | Xã Lũng Cú | 1 |
| Forêt de Xã Lũng Cú (4) ⚠️ | Xã Lũng Cú | 1 |
| Bois de Xã Liên Hiệp (10) ⚠️ | Xã Liên Hiệp | 1 |
| Bois de Xã Liên Hiệp (27) ⚠️ | Xã Liên Hiệp | 1 |
| Bois de Xã Bằng Hành (9) ⚠️ | Xã Bằng Hành | 1 |
| Bois de Xã Bằng Hành (11) ⚠️ | Xã Bằng Hành | 1 |
| Bois de Xã Liên Hiệp (41) ⚠️ | Xã Liên Hiệp | 1 |
| Bois de Xã Bắc Quang ⚠️ | Xã Bắc Quang | 1 |
| Bois de Xã Tân Quang ⚠️ | Xã Tân Quang | 1 |
| Bois de Phường Hà Giang 1 (11) ⚠️ | Phường Hà Giang 1 | 1 |

23 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 109 parc(s) hors de la fenêtre 10–125 cellules (77 trop petit(s), 32 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 6 |
| airport | 0 |
| prison | 0 |
| **Total déclaré** | **6** |
| dont dans une zone de ce territoire | 6 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Phường Hà Giang 2 | 6 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
