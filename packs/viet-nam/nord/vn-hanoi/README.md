# Hanoï

Pack `vn-hanoi` · version 1.1.0 · grille 200 m · Viêt Nam › Nord

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 90 792 |
| dont restreintes (aéroport, militaire, prison) | 988 |
| dont sans chemin (aucune voie à moins de 60 m) | 3 781 |
| dont en forêt, sans chemin non plus | 2 868 |
| dont traversées par un cours d'eau, sans chemin non plus | 319 |
| Cellules retirées par le masque d'eau | 5 847 |
| Villes | 126 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 2 840 |
| Repères pratiques | 7 678 |
| Lignes de transport en commun | 391 |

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

## Villes (126)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Xã Ba Vì | 2 318 | 112 | 2 206 | 19 | **2 187** | 48 (2 %) | 90 |
| Xã Trung Giã | 2 223 | 65 | 2 158 | 81 | **2 077** | 22 (1 %) | 132 |
| Xã Yên Xuân | 2 031 | 18 | 2 013 | 4 | **2 009** | 157 (8 %) | 29 |
| Xã Hương Sơn | 1 971 | 3 | 1 968 | 0 | **1 968** | 140 (7 %) | 3 |
| Xã Sóc Sơn | 1 989 | 56 | 1 933 | 0 | **1 933** | 63 (3 %) | 39 |
| Xã Ứng Hòa | 1 940 | 7 | 1 933 | 0 | **1 933** | 154 (8 %) |  |
| Xã Yên Bài | 1 974 | 58 | 1 916 | 130 | **1 786** | 7 (0 %) | 165 |
| Xã Phú Xuyên | 1 734 | 84 | 1 650 | 0 | **1 650** | 100 (6 %) |  |
| Xã Xuân Mai | 1 531 | 30 | 1 501 | 16 | **1 485** | 51 (3 %) | 2 |
| Xã Mỹ Đức | 1 516 | 20 | 1 496 | 0 | **1 496** | 221 (15 %) |  |
| Xã Kim Anh | 1 537 | 43 | 1 494 | 4 | **1 490** | 27 (2 %) | 32 |
| Xã Đa Phúc | 1 597 | 107 | 1 490 | 0 | **1 490** | 160 (11 %) | 2 |
| Xã Hồng Sơn | 1 583 | 112 | 1 471 | 0 | **1 471** | 101 (7 %) | 4 |
| Xã Phú Cát | 1 471 | 0 | 1 471 | 0 | **1 471** | 60 (4 %) |  |
| Xã Nội Bài | 1 495 | 42 | 1 453 | 171 | **1 282** | 17 (1 %) | 4 |
| Xã Đại Xuyên | 1 466 | 38 | 1 428 | 0 | **1 428** | 87 (6 %) |  |
| Xã Bất Bạt | 1 579 | 181 | 1 398 | 43 | **1 355** | 40 (3 %) | 107 |
| Xã Vật Lại | 1 494 | 142 | 1 352 | 16 | **1 336** | 42 (3 %) | 111 |
| Xã Đoài Phương | 1 668 | 346 | 1 322 | 111 | **1 211** | 47 (4 %) | 237 |
| Xã Đông Anh | 1 413 | 93 | 1 320 | 0 | **1 320** | 10 (1 %) | 68 |
| Xã Suối Hai | 1 552 | 259 | 1 293 | 10 | **1 283** | 54 (4 %) | 66 |
| Xã Phượng Dực | 1 277 | 2 | 1 275 | 0 | **1 275** | 99 (8 %) |  |
| Xã Quảng Oai | 1 385 | 116 | 1 269 | 29 | **1 240** | 9 (1 %) | 47 |
| Xã Phúc Sơn | 1 401 | 136 | 1 265 | 66 | **1 199** | 43 (4 %) | 5 |
| Xã Thư Lâm | 1 255 | 8 | 1 247 | 0 | **1 247** | 14 (1 %) | 7 |
| Xã Phúc Thịnh | 1 231 | 43 | 1 188 | 0 | **1 188** | 15 (1 %) | 24 |
| Xã Vân Đình | 1 186 | 6 | 1 180 | 0 | **1 180** | 77 (7 %) | 2 |
| Xã Hòa Xá | 1 167 | 1 | 1 166 | 0 | **1 166** | 100 (9 %) |  |
| Xã Hòa Lạc | 1 242 | 78 | 1 164 | 139 | **1 025** | 20 (2 %) | 68 |
| Xã Yên Lãng | 1 286 | 126 | 1 160 | 0 | **1 160** | 79 (7 %) |  |
| Xã Phú Nghĩa | 1 154 | 0 | 1 154 | 0 | **1 154** | 70 (6 %) |  |
| Xã Trần Phú | 1 211 | 94 | 1 117 | 1 | **1 116** | 37 (3 %) | 5 |
| Xã Ứng Thiên | 1 113 | 7 | 1 106 | 0 | **1 106** | 138 (12 %) |  |
| Phường Chương Mỹ | 1 123 | 18 | 1 105 | 0 | **1 105** | 29 (3 %) | 3 |
| Xã Dân Hòa | 1 104 | 8 | 1 096 | 4 | **1 092** | 56 (5 %) |  |
| Xã Phúc Thọ | 1 142 | 69 | 1 073 | 0 | **1 073** | 41 (4 %) | 29 |
| Xã Quảng Bị | 1 074 | 2 | 1 072 | 0 | **1 072** | 47 (4 %) |  |
| Xã Phù Đổng | 1 212 | 141 | 1 071 | 0 | **1 071** | 16 (1 %) | 22 |
| Xã Tiến Thắng | 1 057 | 11 | 1 046 | 0 | **1 046** | 19 (2 %) | 6 |
| Xã Hát Môn | 1 080 | 51 | 1 029 | 0 | **1 029** | 23 (2 %) | 37 |
| Xã Chuyên Mỹ | 1 020 | 0 | 1 020 | 0 | **1 020** | 71 (7 %) |  |
| Xã Cổ Đô | 1 375 | 380 | 995 | 0 | **995** | 10 (1 %) | 153 |
| Xã Kiều Phú | 998 | 7 | 991 | 0 | **991** | 38 (4 %) | 4 |
| Xã Mê Linh | 1 005 | 65 | 940 | 0 | **940** | 62 (7 %) | 1 |
| Xã Quang Minh | 924 | 1 | 923 | 0 | **923** | 33 (4 %) | 7 |
| Xã Phúc Lộc | 1 231 | 324 | 907 | 0 | **907** | 37 (4 %) | 18 |
| Xã Thạch Thất | 926 | 32 | 894 | 0 | **894** | 39 (4 %) | 27 |
| Xã Tây Phương | 890 | 13 | 877 | 0 | **877** | 60 (7 %) | 14 |
| Xã Hạ Bằng | 894 | 21 | 873 | 0 | **873** | 63 (7 %) | 28 |
| Phường Tùng Thiện | 941 | 73 | 868 | 44 | **824** | 12 (1 %) | 114 |
| Xã Tam Hưng | 851 | 9 | 842 | 3 | **839** | 77 (9 %) |  |
| Xã Bình Minh | 856 | 19 | 837 | 0 | **837** | 60 (7 %) |  |
| Xã Hòa Phú | 858 | 27 | 831 | 0 | **831** | 66 (8 %) | 1 |
| Xã Thượng Phúc | 844 | 17 | 827 | 0 | **827** | 52 (6 %) | 2 |
| Xã An Khánh | 837 | 16 | 821 | 0 | **821** | 30 (4 %) | 11 |
| Xã Thường Tín | 820 | 14 | 806 | 0 | **806** | 23 (3 %) | 15 |
| Xã Ô Diên | 928 | 122 | 806 | 0 | **806** | 83 (10 %) | 5 |
| Xã Thuận An | 847 | 53 | 794 | 0 | **794** |  | 4 |
| Xã Chương Dương | 830 | 57 | 773 | 0 | **773** | 45 (6 %) |  |
| Xã Thanh Oai | 768 | 3 | 765 | 5 | **760** | 21 (3 %) |  |
| Xã Thiên Lộc | 815 | 92 | 723 | 0 | **723** | 31 (4 %) | 2 |
| Xã Hưng Đạo | 708 | 4 | 704 | 0 | **704** | 37 (5 %) | 1 |
| Xã Quốc Oai | 697 | 19 | 678 | 0 | **678** | 13 (2 %) | 8 |
| Xã Gia Lâm | 737 | 62 | 675 | 0 | **675** | 2 (0 %) | 57 |
| Xã Hồng Vân | 705 | 61 | 644 | 0 | **644** | 14 (2 %) | 2 |
| Phường Sơn Tây | 674 | 71 | 603 | 3 | **600** | 5 (1 %) | 79 |
| Xã Sơn Đồng | 624 | 23 | 601 | 0 | **601** | 17 (3 %) | 10 |
| Xã Liên Minh | 694 | 97 | 597 | 0 | **597** | 22 (4 %) | 3 |
| Xã Đại Thanh | 551 | 5 | 546 | 0 | **546** | 23 (4 %) | 2 |
| Xã Vĩnh Thanh | 638 | 110 | 528 | 0 | **528** | 16 (3 %) | 10 |
| Xã Bát Tràng | 600 | 98 | 502 | 0 | **502** |  | 4 |
| Phường Long Biên | 556 | 60 | 496 | 29 | **467** | 6 (1 %) | 18 |
| Xã Dương Hòa | 503 | 10 | 493 | 0 | **493** | 14 (3 %) | 11 |
| Xã Hoài Đức | 479 | 0 | 479 | 6 | **473** | 31 (7 %) | 3 |
| Xã Đan Phượng | 441 | 3 | 438 | 0 | **438** |  | 3 |
| Phường Yên Nghĩa | 381 | 1 | 380 | 0 | **380** | 8 (2 %) | 6 |
| Xã Ngọc Hồi | 381 | 8 | 373 | 0 | **373** | 11 (3 %) |  |
| Phường Việt Hưng | 373 | 33 | 340 | 0 | **340** | 1 (0 %) | 39 |
| Xã Nam Phù | 392 | 57 | 335 | 0 | **335** | 2 (1 %) | 12 |
| Phường Thượng Cát | 419 | 86 | 333 | 0 | **333** | 22 (7 %) |  |
| Phường Xuân Phương | 316 | 9 | 307 | 16 | **291** | 1 (0 %) | 8 |
| Phường Hồng Hà | 444 | 140 | 304 | 0 | **304** | 4 (1 %) | 23 |
| Phường Bồ Đề | 365 | 71 | 294 | 7 | **287** |  | 28 |
| Phường Từ Liêm | 287 | 13 | 274 | 0 | **274** |  | 33 |
| Phường Phú Lương | 270 | 0 | 270 | 0 | **270** | 10 (4 %) |  |
| Phường Hà Đông | 267 | 6 | 261 | 0 | **261** |  | 16 |
| Phường Phúc Lợi | 297 | 38 | 259 | 0 | **259** | 1 (0 %) | 26 |
| Xã Thanh Trì | 287 | 32 | 255 | 0 | **255** | 1 (0 %) | 5 |
| Phường Đông Ngạc | 257 | 28 | 229 | 0 | **229** | 1 (0 %) | 6 |
| Phường Lĩnh Nam | 311 | 84 | 227 | 0 | **227** | 3 (1 %) | 3 |
| Phường Dương Nội | 228 | 2 | 226 | 0 | **226** |  | 26 |
| Phường Đại Mỗ | 231 | 12 | 219 | 0 | **219** |  | 4 |
| Phường Tây Tựu | 217 | 2 | 215 | 0 | **215** |  | 2 |
| Phường Hoàng Mai | 257 | 43 | 214 | 0 | **214** |  | 16 |
| Xã Minh Châu | 281 | 83 | 198 | 0 | **198** | 59 (30 %) | 9 |
| Phường Kiến Hưng | 186 | 3 | 183 | 0 | **183** |  | 10 |
| Phường Phú Diễn | 183 | 6 | 177 | 0 | **177** | 1 (1 %) | 4 |
| Phường Thanh Liệt | 180 | 8 | 172 | 0 | **172** |  | 8 |
| Phường Phú Thượng | 218 | 49 | 169 | 0 | **169** | 3 (2 %) | 11 |
| Phường Xuân Đỉnh | 159 | 2 | 157 | 0 | **157** |  | 10 |
| Phường Tây Mỗ | 157 | 5 | 152 | 0 | **152** |  | 21 |
| Phường Định Công | 158 | 11 | 147 | 0 | **147** |  | 6 |
| Phường Tây Hồ | 304 | 159 | 145 | 0 | **145** |  | 29 |
| Phường Nghĩa Đô | 122 | 2 | 120 | 3 | **117** |  | 45 |
| Phường Yên Hòa | 122 | 2 | 120 | 0 | **120** |  | 24 |
| Phường Vĩnh Hưng | 126 | 12 | 114 | 0 | **114** |  |  |
| Phường Cầu Giấy | 116 | 5 | 111 | 0 | **111** |  | 39 |
| Phường Yên Sở | 163 | 61 | 102 | 0 | **102** |  | 12 |
| Phường Hoàng Liệt | 116 | 21 | 95 | 0 | **95** |  | 11 |
| Phường Tương Mai | 97 | 3 | 94 | 0 | **94** |  | 9 |
| Phường Thanh Xuân | 94 | 1 | 93 | 0 | **93** |  | 3 |
| Phường Phương Liệt | 93 | 6 | 87 | 12 | **75** |  | 7 |
| Phường Khương Đình | 89 | 3 | 86 | 0 | **86** |  |  |
| Phường Bạch Mai | 84 | 2 | 82 | 0 | **82** |  | 11 |
| Phường Ba Đình | 81 | 4 | 77 | 7 | **70** |  | 150 |
| Phường Ngọc Hà | 76 | 0 | 76 | 3 | **73** |  | 19 |
| Phường Kim Liên | 70 | 2 | 68 | 2 | **66** |  | 15 |
| Phường Vĩnh Tuy | 69 | 1 | 68 | 0 | **68** |  | 4 |
| Phường Giảng Võ | 75 | 8 | 67 | 0 | **67** |  | 20 |
| Phường Hai Bà Trưng | 73 | 9 | 64 | 0 | **64** |  | 8 |
| Phường Đống Đa | 57 | 1 | 56 | 0 | **56** |  | 9 |
| Phường Văn Miếu - Quốc Tử Giám | 56 | 4 | 52 | 0 | **52** |  | 3 |
| Phường Hoàn Kiếm | 54 | 3 | 51 | 1 | **50** |  | 9 |
| Phường Ô Chợ Dừa | 54 | 3 | 51 | 0 | **51** |  | 3 |
| Phường Láng | 52 | 2 | 50 | 0 | **50** |  | 2 |
| Phường Cửa Nam | 49 | 0 | 49 | 3 | **46** |  | 5 |

## Parcs (2840)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Xã Ba Vì (87) ⚠️ | Xã Ba Vì | 754 |
| Bois de Xã Hương Sơn ⚠️ | Xã Hương Sơn | 750 |
| Bois de Xã Ba Vì (86) ⚠️ | Xã Ba Vì | 558 |
| Bois de Xã Yên Xuân ⚠️ | Xã Yên Xuân | 519 |
| Bois de Xã Hồng Sơn (3) ⚠️ | Xã Hồng Sơn | 403 |
| Bois de Xã Kim Anh (29) ⚠️ | Xã Kim Anh | 375 |
| Bois de Xã Yên Bài (135) ⚠️ | Xã Yên Bài | 367 |
| Bois de Xã Ba Vì (89) ⚠️ | Xã Ba Vì | 294 |
| Bois de Xã Sóc Sơn (32) ⚠️ | Xã Sóc Sơn | 142 |
| Bois de Xã Hương Sơn (3) ⚠️ | Xã Hương Sơn | 129 |
| Bois de Xã Trung Giã (124) ⚠️ | Xã Trung Giã | 129 |
| Bois de Xã Ba Vì (88) | Xã Ba Vì | 123 |
| Bois de Xã Yên Bài (137) | Xã Yên Bài | 112 |
| Bois de Xã Nội Bài (5) | Xã Nội Bài | 101 |
| Bois de Xã Kim Anh (30) | Xã Kim Anh | 72 |
| Bois de Xã Hòa Lạc (60) | Xã Hòa Lạc | 56 |
| Bois de Xã Trung Giã (123) | Xã Trung Giã | 53 |
| Bois de Xã Trung Giã (125) | Xã Trung Giã | 48 |
| Bois de Xã Yên Bài (140) | Xã Yên Bài | 42 |
| Bois de Xã Yên Bài (138) | Xã Yên Bài | 31 |
| Bois de Xã Hòa Lạc (7) | Xã Hòa Lạc | 30 |
| Bois de Xã Sóc Sơn (19) | Xã Sóc Sơn | 29 |
| Forêt de Xã Trần Phú | Xã Trần Phú | 28 |
| Bois de Xã Đoài Phương (190) | Xã Đoài Phương | 28 |
| Bois de Xã Yên Xuân (16) | Xã Yên Xuân | 25 |
| Bois de Xã Ba Vì | Xã Ba Vì | 23 |
| Bois de Xã Suối Hai (19) | Xã Suối Hai | 23 |
| Bois de Phường Tùng Thiện (59) | Phường Tùng Thiện | 22 |
| Bois de Xã Yên Bài (134) | Xã Yên Bài | 21 |
| Bois de Xã Yên Xuân (4) | Xã Yên Xuân | 19 |
| Forêt de Phường Tùng Thiện (43) | Phường Tùng Thiện | 19 |
| Bois de Xã Yên Bài (142) | Xã Yên Bài | 19 |
| Bois de Xã Yên Xuân (5) | Xã Yên Xuân | 18 |
| Bois de Xã Đoài Phương (111) | Xã Đoài Phương | 18 |
| Bois de Xã Đoài Phương (107) | Xã Đoài Phương | 17 |
| Bois de Xã Hòa Lạc (57) | Xã Hòa Lạc | 16 |
| Bois de Xã Yên Bài (139) | Xã Yên Bài | 16 |
| Bois de Xã Trung Giã (60) | Xã Trung Giã | 15 |
| Bois de Xã Đoài Phương (162) | Xã Đoài Phương | 15 |
| Forêt de Xã Bất Bạt (70) | Xã Suối Hai | 14 |
| Bois de Xã Yên Bài (141) | Xã Yên Bài | 14 |
| Bois de Xã Yên Bài (56) | Xã Yên Bài | 13 |
| Forêt de Xã Bất Bạt (84) | Xã Bất Bạt | 13 |
| Forêt de Xã Yên Bài (16) | Xã Yên Bài | 12 |
| Công viên Yên Sở | Phường Yên Sở | 11 |
| Forêt de Xã Đoài Phương (12) | Xã Đoài Phương | 11 |
| Bois de Xã Hòa Lạc (12) | Xã Hòa Lạc | 11 |
| Bois de Xã Sóc Sơn (24) | Xã Sóc Sơn | 11 |
| Bois de Xã Vật Lại (3) | Xã Vật Lại | 11 |
| Bois de Xã Hòa Lạc (35) | Xã Hòa Lạc | 11 |
| Forêt de Xã Đoài Phương (45) | Xã Đoài Phương | 11 |
| Bois de Xã Hòa Lạc (38) | Xã Hòa Lạc | 10 |
| Bois de Xã Yên Xuân (20) | Xã Yên Xuân | 10 |
| Bois de Phường Sơn Tây (29) | Phường Sơn Tây | 10 |
| Bois de Phường Tùng Thiện (46) | Phường Tùng Thiện | 10 |
| Bois de Xã Hưng Đạo ⚠️ | Xã Hưng Đạo | 9 |
| Bois de Xã Hương Sơn (2) ⚠️ | Xã Hương Sơn | 9 |
| Bois de Xã Trung Giã (104) ⚠️ | Xã Trung Giã | 9 |
| Forêt de Xã Vật Lại (112) ⚠️ | Xã Vật Lại | 9 |
| Bois de Xã Hòa Lạc (58) ⚠️ | Xã Hòa Lạc | 9 |
| Công viên Yên Sở (2) ⚠️ | Phường Hoàng Mai | 8 |
| Bois de Xã Hòa Lạc (30) ⚠️ | Xã Hòa Lạc | 8 |
| Bois de Xã Ba Vì (82) ⚠️ | Xã Ba Vì | 8 |
| Bois de Phường Sơn Tây (27) ⚠️ | Phường Sơn Tây | 8 |
| Bois de Xã Đoài Phương (119) ⚠️ | Xã Đoài Phương | 8 |
| Forêt de Xã Cổ Đô (144) ⚠️ | Xã Cổ Đô | 8 |
| Forêt de Xã Đoài Phương (47) ⚠️ | Xã Đoài Phương | 8 |
| Bois de Xã Yên Bài (136) ⚠️ | Xã Yên Bài | 8 |
| Bois de Xã Hòa Lạc (61) ⚠️ | Xã Hòa Lạc | 8 |
| Bois de Xã Quảng Oai (17) ⚠️ | Xã Quảng Oai | 8 |
| Công viên Thống Nhất ⚠️ | Phường Hai Bà Trưng | 7 |
| Forêt de Xã Vật Lại (2) ⚠️ | Xã Vật Lại | 7 |
| Bois de Xã Bất Bạt (10) ⚠️ | Xã Bất Bạt | 7 |
| Forêt de Xã Bất Bạt (71) ⚠️ | Xã Bất Bạt | 7 |
| Bois de Xã Đoài Phương (63) ⚠️ | Xã Đoài Phương | 7 |
| Bois de Xã Ba Vì (20) ⚠️ | Xã Ba Vì | 7 |
| Bois de Xã Ba Vì (25) ⚠️ | Xã Ba Vì | 7 |
| Bois de Xã Ba Vì (68) ⚠️ | Xã Ba Vì | 7 |
| Bois de Xã Ba Vì (75) ⚠️ | Xã Ba Vì | 7 |
| Bois de Xã Yên Bài (70) ⚠️ | Xã Yên Bài | 7 |
| Bois de Xã Xuân Mai ⚠️ | Xã Xuân Mai | 6 |
| Forêt de Xã Trung Giã (3) ⚠️ | Xã Trung Giã | 6 |
| Forêt de Xã Bất Bạt (33) ⚠️ | Xã Bất Bạt | 6 |
| Bois de Xã Bát Tràng ⚠️ | Xã Bát Tràng | 6 |
| Bois de Xã Hạ Bằng (21) ⚠️ | Xã Hạ Bằng | 6 |
| Bois de Xã Dương Hòa (10) ⚠️ | Xã Dương Hòa | 6 |
| Bois de Xã Trung Giã (91) ⚠️ | Xã Trung Giã | 6 |
| Bois de Xã Yên Bài (23) ⚠️ | Xã Yên Bài | 6 |
| Bois de Xã Yên Bài (39) ⚠️ | Xã Yên Bài | 6 |
| Bois de Xã Đoài Phương (169) ⚠️ | Xã Đoài Phương | 6 |
| Bois de Phường Tùng Thiện (32) ⚠️ | Phường Tùng Thiện | 6 |
| Forêt de Xã Bất Bạt (86) ⚠️ | Xã Bất Bạt | 6 |
| Forêt de Xã Bất Bạt (88) ⚠️ | Xã Bất Bạt | 6 |
| Bois de Phường Tùng Thiện (58) ⚠️ | Phường Tùng Thiện | 6 |
| Vườn Thực vật Hà Nội ⚠️ | Phường Tây Tựu | 5 |
| Bois de Xã Suối Hai (2) ⚠️ | Xã Suối Hai | 5 |
| Forêt de Xã Bất Bạt (11) ⚠️ | Xã Bất Bạt | 5 |
| Forêt de Xã Bất Bạt (69) ⚠️ | Xã Bất Bạt | 5 |
| Công Viên Tàm Xá ⚠️ | Xã Vĩnh Thanh | 5 |
| Bois de Phường Long Biên (4) ⚠️ | Xã Bát Tràng | 5 |
| Bois de Xã Hòa Lạc (8) ⚠️ | Xã Hòa Lạc | 5 |
| Bois de Xã Tây Phương ⚠️ | Xã Hạ Bằng | 5 |
| Bois de Xã Trung Giã (26) ⚠️ | Xã Trung Giã | 5 |
| Bois de Xã Trung Giã (38) ⚠️ | Xã Trung Giã | 5 |
| Bois de Xã Hòa Lạc (31) ⚠️ | Xã Hòa Lạc | 5 |
| Bois de Xã Sóc Sơn (29) ⚠️ | Xã Sóc Sơn | 5 |
| Bois de Xã Yên Bài (36) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Yên Bài (55) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Yên Bài (86) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Yên Bài (94) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Yên Bài (95) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Yên Bài (123) ⚠️ | Xã Yên Bài | 5 |
| Bois de Xã Đoài Phương (164) ⚠️ | Xã Đoài Phương | 5 |
| Forêt de Xã Bất Bạt (87) ⚠️ | Xã Bất Bạt | 5 |
| Rừng Bàng Tạ ⚠️ | Xã Bất Bạt | 5 |
| Công viên Hòa Bình ⚠️ | Phường Xuân Đỉnh | 4 |
| Công viên Thanh Xuân ⚠️ | Phường Thanh Xuân | 4 |
| Forêt de Xã Sóc Sơn ⚠️ | Xã Sóc Sơn | 4 |
| Bois de Xã Suối Hai (3) ⚠️ | Xã Suối Hai | 4 |
| Bois de Xã Đoài Phương (34) ⚠️ | Xã Đoài Phương | 4 |
| Forêt de Xã Vật Lại (98) ⚠️ | Xã Vật Lại | 4 |
| Forêt de Xã Vật Lại (99) ⚠️ | Xã Vật Lại | 4 |
| Bois de Xã Phù Đổng (9) ⚠️ | Xã Phù Đổng | 4 |
| Bois de Xã Hòa Lạc (3) ⚠️ | Xã Hòa Lạc | 4 |
| Bois de Xã Hạ Bằng (10) ⚠️ | Xã Hạ Bằng | 4 |
| Bois de Xã Đoài Phương (78) ⚠️ | Xã Đoài Phương | 4 |
| Bois de Xã Đan Phượng ⚠️ | Xã Đan Phượng | 4 |
| Bois de Xã Thạch Thất (18) ⚠️ | Xã Thạch Thất | 4 |
| Bois de Xã Sóc Sơn (4) ⚠️ | Xã Sóc Sơn | 4 |
| Bois de Xã Trung Giã (62) ⚠️ | Xã Trung Giã | 4 |
| Bois de Xã Hòa Lạc (33) ⚠️ | Xã Hòa Lạc | 4 |
| Bois de Xã Trung Giã (96) ⚠️ | Xã Trung Giã | 4 |
| Bois de Xã Sóc Sơn (26) ⚠️ | Xã Sóc Sơn | 4 |
| Bois de Xã Ba Vì (62) ⚠️ | Xã Ba Vì | 4 |
| Bois de Xã Yên Bài (34) ⚠️ | Xã Yên Bài | 4 |
| Bois de Xã Yên Bài (61) ⚠️ | Xã Yên Bài | 4 |
| Bois de Xã Yên Bài (124) ⚠️ | Xã Yên Bài | 4 |
| Bois de Xã Đoài Phương (117) ⚠️ | Xã Đoài Phương | 4 |
| Bois de Xã Đoài Phương (176) ⚠️ | Xã Đoài Phương | 4 |
| Bois de Xã Đoài Phương (188) ⚠️ | Xã Đoài Phương | 4 |
| Khu Di tích Phủ Chủ tịch ⚠️ | Phường Ba Đình | 4 |
| Công viên Cầu Giấy ⚠️ | Phường Cầu Giấy | 3 |
| Viglacera Community Park ⚠️ | Xã Thuận An | 3 |
| Công viên Thiên văn học ⚠️ | Phường Dương Nội | 3 |
| Công viên Võ Thị Sáu ⚠️ | Phường Bạch Mai | 3 |
| Bois de Xã Suối Hai ⚠️ | Xã Suối Hai | 3 |
| Công viên Khởi nghiệp ⚠️ | Xã Hòa Lạc | 3 |
| Forêt de Xã Tiến Thắng ⚠️ | Xã Tiến Thắng | 3 |
| Forêt de Xã Suối Hai (11) ⚠️ | Xã Suối Hai | 3 |
| Forêt de Xã Bất Bạt (19) ⚠️ | Xã Bất Bạt | 3 |
| Forêt de Xã Đoài Phương (8) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Đoài Phương (24) ⚠️ | Xã Đoài Phương | 3 |
| Forêt de Xã Yên Bài (12) ⚠️ | Xã Yên Bài | 3 |
| Forêt de Xã Đoài Phương (35) ⚠️ | Xã Đoài Phương | 3 |
| Forêt de Xã Đoài Phương (42) ⚠️ | Xã Đoài Phương | 3 |
| Forêt de Xã Bất Bạt (64) ⚠️ | Xã Bất Bạt | 3 |
| Bois de Xã Đông Anh (30) ⚠️ | Xã Đông Anh | 3 |
| Forêt de Xã Suối Hai (44) ⚠️ | Xã Ba Vì | 3 |
| Bois de Xã Hòa Lạc (5) ⚠️ | Xã Hòa Lạc | 3 |
| Bois de Xã Đoài Phương (45) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Quốc Oai (4) ⚠️ | Xã Quốc Oai | 3 |
| Bois de Phường Sơn Tây (10) ⚠️ | Phường Sơn Tây | 3 |
| Bois de Xã Dương Hòa (11) ⚠️ | Xã Dương Hòa | 3 |
| Bois de Xã Hát Môn (16) ⚠️ | Xã Hát Môn | 3 |
| Bois de Xã Hát Môn (23) ⚠️ | Xã Hát Môn | 3 |
| Bois de Xã Phúc Thọ (27) ⚠️ | Xã Phúc Thọ | 3 |
| Bois de Xã Phúc Lộc (5) ⚠️ | Xã Phúc Lộc | 3 |
| Công viên Mễ Trì ⚠️ | Phường Từ Liêm | 3 |
| Bois de Xã Trung Giã (19) ⚠️ | Xã Trung Giã | 3 |
| Bois de Xã Phúc Lộc (14) ⚠️ | Xã Phúc Lộc | 3 |
| Bois de Xã Trung Giã (82) ⚠️ | Xã Trung Giã | 3 |
| Bois de Xã Trung Giã (107) ⚠️ | Xã Trung Giã | 3 |
| Bois de Xã Nội Bài ⚠️ | Xã Kim Anh | 3 |
| Bois de Xã Trung Giã (118) ⚠️ | Xã Trung Giã | 3 |
| Bois de Xã Ba Vì (9) ⚠️ | Xã Ba Vì | 3 |
| Bois de Xã Ba Vì (67) ⚠️ | Xã Ba Vì | 3 |
| Bois de Xã Ba Vì (78) ⚠️ | Xã Ba Vì | 3 |
| Bois de Xã Suối Hai (17) ⚠️ | Xã Suối Hai | 3 |
| Bois de Xã Yên Bài (87) ⚠️ | Xã Yên Bài | 3 |
| Bois de Xã Đoài Phương (115) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Yên Xuân (15) ⚠️ | Xã Yên Xuân | 3 |
| Bois de Xã Yên Xuân (26) ⚠️ | Xã Yên Xuân | 3 |
| Bois de Xã Hòa Lạc (42) ⚠️ | Xã Hòa Lạc | 3 |
| Bois de Xã Đoài Phương (127) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Đoài Phương (146) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Đoài Phương (154) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Xã Đoài Phương (173) ⚠️ | Xã Đoài Phương | 3 |
| Bois de Phường Tùng Thiện (14) ⚠️ | Phường Tùng Thiện | 3 |
| Bois de Phường Sơn Tây (45) ⚠️ | Phường Sơn Tây | 3 |
| Forêt de Xã Sóc Sơn (5) ⚠️ | Xã Sóc Sơn | 3 |
| Forêt de Xã Đoài Phương (44) ⚠️ | Xã Đoài Phương | 3 |
| Forêt de Xã Đoài Phương (46) ⚠️ | Xã Đoài Phương | 3 |
| Forêt de Xã Đoài Phương (51) ⚠️ | Xã Đoài Phương | 3 |
| Công viên Nghĩa Đô ⚠️ | Phường Nghĩa Đô | 2 |
| Công viên Ngoại giao Đoàn ⚠️ | Phường Xuân Đỉnh | 2 |
| Công viên Nam An Khánh ⚠️ | Xã An Khánh | 2 |
| Công viên Linh Đàm ⚠️ | Phường Hoàng Liệt | 2 |
| Công viên Phùng Khoang ⚠️ | Phường Đại Mỗ | 2 |
| Bois de Xã Hồng Sơn (2) ⚠️ | Xã Hồng Sơn | 2 |
| Vườn Nhật ⚠️ | Phường Tây Mỗ | 2 |
| Công viên Long Biên ⚠️ | Phường Việt Hưng | 2 |
| Bois de Xã Quảng Oai (3) ⚠️ | Xã Quảng Oai | 2 |
| Forêt de Phường Tây Tựu ⚠️ | Phường Tây Tựu | 2 |
| Forêt de Xã Trung Giã ⚠️ | Xã Trung Giã | 2 |
| Forêt de Xã Suối Hai (10) ⚠️ | Xã Suối Hai | 2 |
| Forêt de Xã Suối Hai (14) ⚠️ | Xã Suối Hai | 2 |
| Forêt de Xã Vật Lại (18) ⚠️ | Xã Vật Lại | 2 |
| Bois de Phường Xuân Đỉnh ⚠️ | Phường Xuân Đỉnh | 2 |
| Bois de Xã Bất Bạt (11) ⚠️ | Xã Bất Bạt | 2 |
| Forêt de Xã Đoài Phương (31) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (25) ⚠️ | Xã Đoài Phương | 2 |
| Forêt de Xã Yên Bài (9) ⚠️ | Xã Yên Bài | 2 |
| Forêt de Xã Đoài Phương (34) ⚠️ | Xã Đoài Phương | 2 |
| Forêt de Xã Đoài Phương (36) ⚠️ | Xã Đoài Phương | 2 |
| Forêt de Xã Đoài Phương (38) ⚠️ | Xã Đoài Phương | 2 |
| Forêt de Phường Sơn Tây (8) ⚠️ | Phường Sơn Tây | 2 |
| Forêt de Xã Bất Bạt (60) ⚠️ | Xã Bất Bạt | 2 |
| Forêt de Xã Bất Bạt (72) ⚠️ | Xã Bất Bạt | 2 |
| Forêt de Xã Cổ Đô (136) ⚠️ | Xã Cổ Đô | 2 |
| Bois de Phường Hồng Hà (2) ⚠️ | Phường Hồng Hà | 2 |
| Bois de Xã Đông Anh (3) ⚠️ | Xã Đông Anh | 2 |
| Bois de Xã Đông Anh (5) ⚠️ | Xã Đông Anh | 2 |
| Bois de Xã Đông Anh (12) ⚠️ | Xã Đông Anh | 2 |
| Bois de Xã Đông Anh (31) ⚠️ | Xã Đông Anh | 2 |
| Bois de Xã Đông Anh (39) ⚠️ | Xã Đông Anh | 2 |
| Bois de Xã Đông Anh (41) ⚠️ | Xã Đông Anh | 2 |
| Bois de Phường Phúc Lợi ⚠️ | Phường Phúc Lợi | 2 |
| Bois de Phường Bồ Đề (5) ⚠️ | Phường Bồ Đề | 2 |
| Bois de Xã Gia Lâm (3) ⚠️ | Xã Gia Lâm | 2 |
| Bois de Xã Hòa Lạc (17) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hạ Bằng (2) ⚠️ | Xã Hạ Bằng | 2 |
| Bois de Xã Đoài Phương (44) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Hòa Lạc (28) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hạ Bằng (14) ⚠️ | Xã Hạ Bằng | 2 |
| Bois de Xã Hạ Bằng (22) ⚠️ | Xã Hạ Bằng | 2 |
| Bois de Xã Thạch Thất (2) ⚠️ | Xã Hạ Bằng | 2 |
| Bois de Xã Dương Hòa (3) ⚠️ | Xã Dương Hòa | 2 |
| Bois de Xã Dương Hòa (5) ⚠️ | Xã Dương Hòa | 2 |
| Bois de Xã Phúc Thọ ⚠️ | Xã Phúc Thọ | 2 |
| Bois de Xã Đoài Phương (67) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (70) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (71) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (75) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (81) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (84) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Thạch Thất (11) ⚠️ | Xã Thạch Thất | 2 |
| Bois de Xã Đoài Phương (99) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (103) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (106) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Phúc Thọ (15) ⚠️ | Xã Phúc Thọ | 2 |
| Bois de Phường Sơn Tây (9) ⚠️ | Phường Sơn Tây | 2 |
| Bois de Xã Hát Môn (5) ⚠️ | Xã Hát Môn | 2 |
| Bois de Xã Hát Môn (10) ⚠️ | Xã Hát Môn | 2 |
| Bois de Xã Liên Minh ⚠️ | Xã Liên Minh | 2 |
| Bois de Xã Hát Môn (27) ⚠️ | Xã Hát Môn | 2 |
| Bois de Xã Thạch Thất (17) ⚠️ | Xã Thạch Thất | 2 |
| Bois de Xã Phúc Thọ (22) ⚠️ | Xã Phúc Thọ | 2 |
| Bois de Xã Hòa Lạc (29) ⚠️ | Xã Hòa Lạc | 2 |
| Công viên An Hoà ⚠️ | Phường Cầu Giấy | 2 |
| Công viên Mai Dịch ⚠️ | Phường Từ Liêm | 2 |
| Bois de Xã Trung Giã (6) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (21) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (24) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (32) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Phúc Lộc (18) ⚠️ | Xã Phúc Lộc | 2 |
| Bois de Xã Hạ Bằng (26) ⚠️ | Xã Thạch Thất | 2 |
| Bois de Xã Trung Giã (61) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Kim Anh (2) ⚠️ | Xã Kim Anh | 2 |
| Bois de Xã Trung Giã (63) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (68) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (75) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (100) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Trung Giã (101) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Kim Anh (12) ⚠️ | Xã Kim Anh | 2 |
| Bois de Xã Kim Anh (16) ⚠️ | Xã Kim Anh | 2 |
| Bois de Xã Kim Anh (26) ⚠️ | Xã Kim Anh | 2 |
| Bois de Xã Sóc Sơn (28) ⚠️ | Xã Sóc Sơn | 2 |
| Bois de Xã Trung Giã (119) ⚠️ | Xã Trung Giã | 2 |
| Bois de Xã Yên Bài (6) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Ba Vì (27) ⚠️ | Xã Ba Vì | 2 |
| Bois de Xã Ba Vì (36) ⚠️ | Xã Ba Vì | 2 |
| Bois de Xã Ba Vì (42) ⚠️ | Xã Ba Vì | 2 |
| Bois de Xã Ba Vì (45) ⚠️ | Xã Ba Vì | 2 |
| Bois de Xã Ba Vì (64) ⚠️ | Xã Ba Vì | 2 |
| Bois de Xã Yên Bài (18) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (25) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (26) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (30) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (52) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (54) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (59) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (78) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (85) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Yên Bài (100) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Quảng Oai (9) ⚠️ | Xã Quảng Oai | 2 |
| Bois de Phường Sơn Tây (18) ⚠️ | Phường Sơn Tây | 2 |
| Bois de Phường Sơn Tây (20) ⚠️ | Phường Sơn Tây | 2 |
| Bois de Xã Quảng Oai (12) ⚠️ | Xã Quảng Oai | 2 |
| Bois de Xã Quảng Oai (14) ⚠️ | Xã Quảng Oai | 2 |
| Bois de Xã Hòa Lạc (34) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hòa Lạc (36) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hòa Lạc (39) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hòa Lạc (44) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Hòa Lạc (46) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Yên Bài (122) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Hòa Lạc (53) ⚠️ | Xã Hòa Lạc | 2 |
| Bois de Xã Yên Bài (126) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Đoài Phương (118) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (121) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Yên Bài (129) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Đoài Phương (128) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Yên Bài (132) ⚠️ | Xã Yên Bài | 2 |
| Bois de Xã Đoài Phương (142) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (149) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (152) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (166) ⚠️ | Xã Đoài Phương | 2 |
| Bois de Xã Đoài Phương (185) ⚠️ | Phường Tùng Thiện | 2 |
| Bois de Phường Tùng Thiện (11) ⚠️ | Phường Tùng Thiện | 2 |
| Bois de Phường Tùng Thiện (43) ⚠️ | Phường Tùng Thiện | 2 |
| Bois de Phường Tùng Thiện (45) ⚠️ | Phường Tùng Thiện | 2 |
| Bois de Phường Sơn Tây (39) ⚠️ | Phường Sơn Tây | 2 |
| Bois de Phường Tùng Thiện (56) ⚠️ | Phường Tùng Thiện | 2 |
| Bois de Phường Sơn Tây (53) ⚠️ | Phường Sơn Tây | 2 |
| Forêt de Phường Hồng Hà (16) ⚠️ | Phường Hồng Hà | 2 |
| Forêt de Xã Bất Bạt (83) ⚠️ | Xã Bất Bạt | 2 |
| Forêt de Phường Tùng Thiện (46) ⚠️ | Phường Tùng Thiện | 2 |
| Forêt de Xã Đoài Phương (50) ⚠️ | Xã Đoài Phương | 2 |
| Forêt de Xã Cổ Đô (162) ⚠️ | Xã Cổ Đô | 2 |
| Bois de Xã Đan Phượng (2) ⚠️ | Xã Đan Phượng | 2 |
| Gò Đống Đa ⚠️ | Phường Đống Đa | 1 |
| Công viên Indira Gandhi ⚠️ | Phường Giảng Võ | 1 |
| Hồ Văn ⚠️ | Phường Văn Miếu - Quốc Tử Giám | 1 |
| Forêt de Phường Từ Liêm (2) ⚠️ | Phường Từ Liêm | 1 |
| Parc de Phường Ngọc Hà (4) ⚠️ | Phường Ngọc Hà | 1 |
| Forêt de Xã Thiên Lộc ⚠️ | Xã Thiên Lộc | 1 |
| Parc de Phường Phúc Lợi (3) ⚠️ | Phường Phúc Lợi | 1 |
| Parc de Phường Xuân Đỉnh ⚠️ | Phường Xuân Đỉnh | 1 |
| Vườn hoa Nguyễn Trãi ⚠️ | Phường Hà Đông | 1 |
| Công Viên C Khu Chung Cư Vân Canh ⚠️ | Phường Xuân Phương | 1 |
| Parc de Xã Sơn Đồng (4) ⚠️ | Xã Sơn Đồng | 1 |
| Parc de Phường Xuân Phương (2) ⚠️ | Phường Xuân Phương | 1 |
| Vườn hoa Đền Lừ ⚠️ | Phường Tương Mai | 1 |
| khu vui chơi giải trí công cộng ⚠️ | Xã Gia Lâm | 1 |
| Núi chùa ⚠️ | Xã Thanh Trì | 1 |
| Parc de Phường Việt Hưng (5) ⚠️ | Phường Việt Hưng | 1 |
| Bois de Phường Dương Nội ⚠️ | Phường Dương Nội | 1 |
| Bois de Phường Yên Nghĩa (2) ⚠️ | Phường Yên Nghĩa | 1 |
| Công viên Gia Thuỵ ⚠️ | Phường Bồ Đề | 1 |
| Parc de Phường Phú Thượng ⚠️ | Phường Phú Thượng | 1 |
| Parc de Phường Xuân Đỉnh (2) ⚠️ | Phường Xuân Đỉnh | 1 |
| Vườn hoa Định Công ⚠️ | Phường Phương Liệt | 1 |
| Parc de Xã Phúc Sơn ⚠️ | Xã Phúc Sơn | 1 |
| Bois de Xã Hòa Phú ⚠️ | Xã Hòa Phú | 1 |
| Bois de Xã Phúc Sơn (4) ⚠️ | Xã Phúc Sơn | 1 |
| Công viên Bán đảo Linh Đàm ⚠️ | Phường Hoàng Liệt | 1 |
| Công viên Trung Yên ⚠️ | Phường Yên Hòa | 1 |
| Vườn hoa Yên Hòa ⚠️ | Phường Yên Hòa | 1 |
| Công viên Bê Tông ⚠️ | Xã Xuân Mai | 1 |
| Công viên Văn Phú ⚠️ | Phường Kiến Hưng | 1 |
| Công viên Âm nhạc Đô Nghĩa ⚠️ | Phường Yên Nghĩa | 1 |
| Vườn hoa (3) ⚠️ | Phường Dương Nội | 1 |
| Công viên Con Voi ⚠️ | Phường Kim Liên | 1 |
| Công viên Trung tâm ⚠️ | Phường Tây Mỗ | 1 |
| Công viên Thể thao ⚠️ | Phường Tây Mỗ | 1 |
| Parc de Xã Gia Lâm ⚠️ | Xã Gia Lâm | 1 |
| Vườn hoa Thuỷ lợi ⚠️ | Phường Kim Liên | 1 |
| Parc de Phường Tây Mỗ (3) ⚠️ | Phường Tây Mỗ | 1 |
| Parc de Xã Vân Đình ⚠️ | Xã Vân Đình | 1 |
| Parc de Phường Tây Mỗ (4) ⚠️ | Phường Tây Mỗ | 1 |
| Bois de Xã Quảng Oai (2) ⚠️ | Xã Quảng Oai | 1 |
| Parc de Xã Gia Lâm (4) ⚠️ | Xã Gia Lâm | 1 |
| Parc de Xã Gia Lâm (5) ⚠️ | Xã Gia Lâm | 1 |
| Parc de Phường Dương Nội (8) ⚠️ | Phường Dương Nội | 1 |
| Khu cây cối (2) ⚠️ | Phường Đông Ngạc | 1 |
| Bois de Xã Suối Hai (4) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Trung Giã (2) ⚠️ | Xã Trung Giã | 1 |
| Forêt de Xã Sóc Sơn (2) ⚠️ | Xã Sóc Sơn | 1 |
| Forêt de Xã Hạ Bằng ⚠️ | Xã Hạ Bằng | 1 |
| Forêt de Xã Trung Giã (5) ⚠️ | Xã Trung Giã | 1 |
| Forêt de Xã Trung Giã (6) ⚠️ | Xã Trung Giã | 1 |
| Forêt de Xã Trung Giã (8) ⚠️ | Xã Trung Giã | 1 |
| Parc de Phường Tây Mỗ (6) ⚠️ | Phường Tây Mỗ | 1 |
| Parc de Phường Bồ Đề (4) ⚠️ | Phường Bồ Đề | 1 |
| Vườn hoa Thượng Thanh ⚠️ | Phường Bồ Đề | 1 |
| Hai Au Park ⚠️ | Xã Gia Lâm | 1 |
| Parc de Phường Thanh Liệt (3) ⚠️ | Phường Thanh Liệt | 1 |
| Parc de Xã Thường Tín ⚠️ | Xã Thường Tín | 1 |
| Forêt de Phường Tây Hồ (3) ⚠️ | Phường Tây Hồ | 1 |
| Forêt de Xã Cổ Đô (3) ⚠️ | Xã Cổ Đô | 1 |
| Parc de Phường Việt Hưng (13) ⚠️ | Phường Việt Hưng | 1 |
| Parc de Phường Việt Hưng (14) ⚠️ | Phường Việt Hưng | 1 |
| Vườn hoa Gia Quất (2) ⚠️ | Phường Bồ Đề | 1 |
| Bois de Xã Suối Hai (6) ⚠️ | Xã Suối Hai | 1 |
| Bois de Xã Suối Hai (9) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (2) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (15) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (16) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (20) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (21) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Bất Bạt (15) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (18) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Suối Hai (24) ⚠️ | Xã Suối Hai | 1 |
| Bois de Xã Bất Bạt (3) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Cổ Đô (23) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Vật Lại (6) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Vật Lại (8) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Cổ Đô (38) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Cổ Đô (41) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Vật Lại (11) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Vật Lại (16) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Cổ Đô (58) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Cổ Đô (61) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Vật Lại (31) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Bất Bạt (32) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Vật Lại (34) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Cổ Đô (111) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Bất Bạt (34) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Vật Lại (56) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Bất Bạt (37) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (38) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Vật Lại (63) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Phường Cầu Giấy (5) ⚠️ | Phường Cầu Giấy | 1 |
| Forêt de Xã Bất Bạt (43) ⚠️ | Xã Bất Bạt | 1 |
| Parc de Phường Long Biên (3) ⚠️ | Phường Long Biên | 1 |
| Forêt de Xã Đoài Phương (4) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (13) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (18) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Yên Bài (2) ⚠️ | Xã Yên Bài | 1 |
| Forêt de Xã Yên Bài (3) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Đoài Phương (8) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (15) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (18) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (29) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (32) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (38) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Yên Bài (11) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Bất Bạt (12) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Phường Sơn Tây (3) ⚠️ | Phường Sơn Tây | 1 |
| Forêt de Phường Sơn Tây (6) ⚠️ | Phường Sơn Tây | 1 |
| Forêt de Xã Bất Bạt (45) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (58) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Suối Hai (30) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Phường Tùng Thiện (10) ⚠️ | Phường Tùng Thiện | 1 |
| Forêt de Xã Đoài Phương (33) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (37) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (41) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Phường Tùng Thiện (33) ⚠️ | Phường Tùng Thiện | 1 |
| Forêt de Phường Sơn Tây (13) ⚠️ | Phường Sơn Tây | 1 |
| Forêt de Xã Suối Hai (32) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (37) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Bất Bạt (61) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (62) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (63) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (66) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (68) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Vật Lại (83) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Phường Từ Liêm (4) ⚠️ | Phường Từ Liêm | 1 |
| Forêt de Phường Từ Liêm (5) ⚠️ | Phường Từ Liêm | 1 |
| Forêt de Phường Từ Liêm (9) ⚠️ | Phường Từ Liêm | 1 |
| Parc de Phường Bạch Mai (7) ⚠️ | Phường Bạch Mai | 1 |
| Parc de Phường Tây Mỗ (7) ⚠️ | Phường Tây Mỗ | 1 |
| Forêt de Xã Cổ Đô (122) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Bất Bạt (75) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (77) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (79) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Bất Bạt (81) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Xã Suối Hai (41) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Bất Bạt (82) ⚠️ | Xã Bất Bạt | 1 |
| Bois de Xã Yên Xuân (3) ⚠️ | Xã Yên Xuân | 1 |
| Bien Ho Park ⚠️ | Xã Gia Lâm | 1 |
| Bois de Xã Gia Lâm ⚠️ | Xã Gia Lâm | 1 |
| Khu cảnh quan ⚠️ | Xã Gia Lâm | 1 |
| Parc de Xã Quang Minh ⚠️ | Xã Quang Minh | 1 |
| Parc de Xã Quang Minh (2) ⚠️ | Xã Quang Minh | 1 |
| Forêt de Phường Hồng Hà (2) ⚠️ | Phường Hồng Hà | 1 |
| Bois de Phường Ba Đình (30) ⚠️ | Phường Ba Đình | 1 |
| Parc de Xã Gia Lâm (27) ⚠️ | Xã Gia Lâm | 1 |
| Parc de Phường Long Biên (9) ⚠️ | Phường Long Biên | 1 |
| Forêt de Phường Tây Mỗ (8) ⚠️ | Phường Tây Mỗ | 1 |
| Parc de Phường Việt Hưng (23) ⚠️ | Phường Việt Hưng | 1 |
| Parc de Xã Sóc Sơn (2) ⚠️ | Xã Sóc Sơn | 1 |
| Công viên Gia Lâm ⚠️ | Xã Gia Lâm | 1 |
| Công Viên Hoa Hồng ⚠️ | Xã Đông Anh | 1 |
| Công Viên Boutique Park ⚠️ | Xã Đông Anh | 1 |
| Công Viên Ven Hồ ⚠️ | Xã Đông Anh | 1 |
| Parc de Xã Đông Anh (7) ⚠️ | Xã Đông Anh | 1 |
| Parc de Xã Đông Anh (8) ⚠️ | Xã Đông Anh | 1 |
| Công viên xứ sở thần tiên ⚠️ | Xã Đông Anh | 1 |
| Công Viên Rainbow Park ⚠️ | Xã Đông Anh | 1 |
| Công Viên Tropical Oasis Park ⚠️ | Xã Đông Anh | 1 |
| Parc de Xã Đông Anh (11) ⚠️ | Xã Đông Anh | 1 |
| Parc de Xã Phúc Thịnh (3) ⚠️ | Xã Phúc Thịnh | 1 |
| Parc de Xã Phúc Thịnh (4) ⚠️ | Xã Phúc Thịnh | 1 |
| Parc de Phường Hà Đông ⚠️ | Phường Hà Đông | 1 |
| Bois de Xã Thường Tín ⚠️ | Xã Thường Tín | 1 |
| Bois de Xã Đông Anh (8) ⚠️ | Xã Đông Anh | 1 |
| Parc de Phường Dương Nội (11) ⚠️ | Phường Dương Nội | 1 |
| Bois de Xã Đông Anh (15) ⚠️ | Xã Đông Anh | 1 |
| Bois de Phường Bồ Đề ⚠️ | Phường Bồ Đề | 1 |
| Bois de Xã Đông Anh (23) ⚠️ | Xã Đông Anh | 1 |
| Công viên Xuân Trạch ⚠️ | Xã Đông Anh | 1 |
| Bois de Phường Long Biên (2) ⚠️ | Phường Long Biên | 1 |
| Bois de Phường Long Biên (3) ⚠️ | Phường Long Biên | 1 |
| Bois de Xã Vĩnh Thanh (4) ⚠️ | Xã Vĩnh Thanh | 1 |
| Bois de Phường Việt Hưng (4) ⚠️ | Phường Việt Hưng | 1 |
| Bois de Xã Gia Lâm (2) ⚠️ | Xã Gia Lâm | 1 |
| Bois de Xã Đông Anh (42) ⚠️ | Xã Đông Anh | 1 |
| Bois de Phường Việt Hưng (5) ⚠️ | Phường Việt Hưng | 1 |
| Bois de Xã Vĩnh Thanh (5) ⚠️ | Xã Vĩnh Thanh | 1 |
| Parc de Xã Gia Lâm (31) ⚠️ | Xã Gia Lâm | 1 |
| Parc de Phường Phúc Lợi (9) ⚠️ | Phường Phúc Lợi | 1 |
| Parc de Phường Hoàng Mai (2) ⚠️ | Phường Hoàng Mai | 1 |
| Parc de Phường Việt Hưng (25) ⚠️ | Phường Việt Hưng | 1 |
| Công viên The Manor ⚠️ | Phường Định Công | 1 |
| Parc de Xã Quang Minh (7) ⚠️ | Xã Quang Minh | 1 |
| Forêt de Xã Thường Tín (6) ⚠️ | Xã Thường Tín | 1 |
| Parc de Xã Thanh Trì (3) ⚠️ | Xã Thanh Trì | 1 |
| Công viên Cây xanh Ao Bồ Kết ⚠️ | Phường Lĩnh Nam | 1 |
| Forêt de Phường Yên Sở (2) ⚠️ | Phường Yên Sở | 1 |
| Parc de Phường Thanh Liệt (6) ⚠️ | Phường Thanh Liệt | 1 |
| Parc de Phường Thanh Liệt (8) ⚠️ | Phường Thanh Liệt | 1 |
| Parc de Xã Phúc Thịnh (5) ⚠️ | Xã Phúc Thịnh | 1 |
| Khu khảo cổ học 18 Hoàng Diệu ⚠️ | Phường Ba Đình | 1 |
| Forêt de Xã Phù Đổng ⚠️ | Xã Phù Đổng | 1 |
| Bois de Xã Đông Anh (46) ⚠️ | Xã Đông Anh | 1 |
| Bois de Xã Phù Đổng (6) ⚠️ | Xã Phù Đổng | 1 |
| Bois de Xã Phù Đổng (14) ⚠️ | Xã Phù Đổng | 1 |
| Bois de Xã Hòa Lạc ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (2) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (6) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (10) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (11) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (13) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (14) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (15) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (16) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (18) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (19) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (20) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (21) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hạ Bằng (3) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (4) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (5) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hòa Lạc (25) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Đoài Phương (49) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (51) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (52) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (53) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Kiều Phú ⚠️ | Xã Kiều Phú | 1 |
| Bois de Xã Hạ Bằng (8) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (12) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (13) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (15) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (18) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Hạ Bằng (19) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Thạch Thất ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Hạ Bằng (23) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Kiều Phú (3) ⚠️ | Xã Kiều Phú | 1 |
| Bois de Xã Quốc Oai (2) ⚠️ | Xã Quốc Oai | 1 |
| Bois de Xã Quốc Oai (3) ⚠️ | Xã Quốc Oai | 1 |
| Bois de Xã Tây Phương (4) ⚠️ | Xã Tây Phương | 1 |
| Bois de Xã Tây Phương (5) ⚠️ | Xã Tây Phương | 1 |
| Bois de Xã Quốc Oai (5) ⚠️ | Xã Quốc Oai | 1 |
| Bois de Xã Quốc Oai (7) ⚠️ | Xã Quốc Oai | 1 |
| Bois de Xã Dương Hòa (8) ⚠️ | Xã Dương Hòa | 1 |
| Bois de Xã Sơn Đồng (3) ⚠️ | Xã Sơn Đồng | 1 |
| Bois de Xã Đoài Phương (60) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (61) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (62) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (64) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (65) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (68) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Hạ Bằng (25) ⚠️ | Xã Hạ Bằng | 1 |
| Bois de Xã Đoài Phương (72) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (74) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (76) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (77) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (79) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (83) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Thạch Thất (7) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Thạch Thất (8) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Đoài Phương (86) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (88) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (89) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Thạch Thất (10) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Đoài Phương (95) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (98) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (104) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (105) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Phúc Thọ (2) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (4) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (6) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (9) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (11) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (13) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Xã Phúc Thọ (16) ⚠️ | Xã Phúc Thọ | 1 |
| Bois de Phường Sơn Tây ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (2) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Phúc Lộc ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Phường Sơn Tây (5) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (7) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (11) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (13) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Hát Môn ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (2) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (4) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (6) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (7) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Tây Phương (12) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (8) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (9) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (11) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (12) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (15) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (20) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (21) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (22) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (25) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Liên Minh (2) ⚠️ | Xã Liên Minh | 1 |
| Bois de Xã Liên Minh (3) ⚠️ | Xã Liên Minh | 1 |
| Bois de Xã Tây Phương (13) ⚠️ | Xã Tây Phương | 1 |
| Bois de Xã Thạch Thất (19) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Thạch Thất (21) ⚠️ | Xã Tây Phương | 1 |
| Bois de Xã Thạch Thất (23) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Thạch Thất (24) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Hát Môn (32) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Thạch Thất (26) ⚠️ | Xã Thạch Thất | 1 |
| Bois de Xã Hát Môn (33) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Hát Môn (34) ⚠️ | Xã Hát Môn | 1 |
| Bois de Xã Phúc Lộc (6) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (7) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (8) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (9) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (10) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (12) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Đa Phúc (2) ⚠️ | Xã Đa Phúc | 1 |
| Forêt de Phường Tây Mỗ (9) ⚠️ | Phường Tây Mỗ | 1 |
| Công viên Nghĩa trang Mai Dịch ⚠️ | Phường Phú Diễn | 1 |
| Forêt de Phường Tây Mỗ (10) ⚠️ | Phường Tây Mỗ | 1 |
| Bois de Phường Việt Hưng (7) ⚠️ | Phường Việt Hưng | 1 |
| Bois de Xã Trung Giã (2) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (3) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (4) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (7) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (12) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (16) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (17) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (18) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (20) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (23) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (27) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (28) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (31) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (33) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (35) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (36) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (41) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (42) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (43) ⚠️ | Xã Trung Giã | 1 |
| Bois de Phường Sơn Tây (15) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Phúc Lộc (15) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Phúc Lộc (16) ⚠️ | Xã Phúc Lộc | 1 |
| Bois de Xã Sóc Sơn ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (2) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (6) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (7) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (8) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (9) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (13) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Trung Giã (49) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (50) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (52) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (53) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (54) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (56) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (57) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Hòa Lạc (32) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Kim Anh ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (3) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (8) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Trung Giã (64) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (65) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (66) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (74) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (76) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (77) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (79) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (80) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (83) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (85) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (86) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (92) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (97) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (99) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (111) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (112) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Trung Giã (115) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Kim Anh (13) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (17) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (22) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (24) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Kim Anh (25) ⚠️ | Xã Kim Anh | 1 |
| Bois de Xã Sóc Sơn (16) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (22) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (23) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Sóc Sơn (27) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Trung Giã (120) ⚠️ | Xã Trung Giã | 1 |
| Bois de Xã Yên Bài ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (3) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (5) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Suối Hai (15) ⚠️ | Xã Suối Hai | 1 |
| Bois de Xã Bất Bạt (14) ⚠️ | Xã Bất Bạt | 1 |
| Bois de Xã Ba Vì (6) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (10) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (21) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (22) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (24) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (26) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (29) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (30) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (31) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (34) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (37) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (39) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (47) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (51) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (52) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (53) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (55) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (57) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (58) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (60) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (63) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (65) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (66) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (70) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (71) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (74) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (77) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (83) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Ba Vì (85) ⚠️ | Xã Ba Vì | 1 |
| Bois de Xã Yên Xuân (6) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (7) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (11) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (12) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Bài (19) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (20) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (27) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (28) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (31) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (32) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (33) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (35) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (38) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (41) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (42) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (44) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (53) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (60) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (64) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (67) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (68) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (72) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (73) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (75) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (76) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (80) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (81) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (83) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (89) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (90) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (93) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (96) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (97) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Đoài Phương (110) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Yên Bài (99) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (103) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Đoài Phương (113) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Yên Bài (107) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (109) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (111) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (112) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (113) ⚠️ | Xã Yên Bài | 1 |
| Bois de Phường Sơn Tây (17) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Quảng Oai (10) ⚠️ | Xã Quảng Oai | 1 |
| Bois de Xã Quảng Oai (11) ⚠️ | Xã Quảng Oai | 1 |
| Bois de Phường Sơn Tây (21) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (22) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Quảng Oai (13) ⚠️ | Xã Quảng Oai | 1 |
| Bois de Phường Sơn Tây (23) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Xã Quảng Oai (15) ⚠️ | Xã Quảng Oai | 1 |
| Bois de Xã Quảng Oai (16) ⚠️ | Xã Quảng Oai | 1 |
| Bois de Xã Minh Châu (2) ⚠️ | Xã Minh Châu | 1 |
| Bois de Xã Minh Châu (4) ⚠️ | Xã Minh Châu | 1 |
| Bois de Xã Minh Châu (5) ⚠️ | Xã Minh Châu | 1 |
| Bois de Xã Minh Châu (6) ⚠️ | Xã Minh Châu | 1 |
| Bois de Xã Minh Châu (7) ⚠️ | Xã Minh Châu | 1 |
| Bois de Xã Yên Xuân (14) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Hòa Lạc (37) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Yên Xuân (18) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (19) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (21) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (22) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (24) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Yên Xuân (27) ⚠️ | Xã Yên Xuân | 1 |
| Bois de Xã Hòa Lạc (43) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Yên Bài (115) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (117) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Yên Bài (120) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Hòa Lạc (54) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Hòa Lạc (55) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Đoài Phương (116) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Hòa Lạc (56) ⚠️ | Xã Hòa Lạc | 1 |
| Bois de Xã Đoài Phương (126) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Yên Bài (131) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Đoài Phương (129) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (133) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (135) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (137) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Yên Bài (133) ⚠️ | Xã Yên Bài | 1 |
| Bois de Xã Đoài Phương (138) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (141) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (145) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (147) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (153) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (158) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (167) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (168) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (170) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (171) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (172) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Xã Đoài Phương (177) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Phường Tùng Thiện (2) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (5) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (6) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (7) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Xã Đoài Phương (187) ⚠️ | Xã Đoài Phương | 1 |
| Bois de Phường Tùng Thiện (8) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (10) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (12) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (16) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (20) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (21) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (22) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (24) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (26) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (30) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (31) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (33) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (35) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (37) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (38) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (40) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (41) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (42) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (28) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Tùng Thiện (48) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (31) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Tùng Thiện (50) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (51) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (33) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (34) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Tùng Thiện (52) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (35) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (36) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (38) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Tùng Thiện (53) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (40) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (54) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Tùng Thiện (55) ⚠️ | Phường Tùng Thiện | 1 |
| Bois de Phường Sơn Tây (42) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (43) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (44) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (47) ⚠️ | Phường Sơn Tây | 1 |
| Bois de Phường Sơn Tây (51) ⚠️ | Phường Sơn Tây | 1 |
| Forêt de Xã Sóc Sơn (4) ⚠️ | Xã Sóc Sơn | 1 |
| Bois de Xã Suối Hai (20) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Suối Hai (46) ⚠️ | Xã Suối Hai | 1 |
| Forêt de Xã Cổ Đô (145) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Vật Lại (106) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Vật Lại (109) ⚠️ | Xã Vật Lại | 1 |
| Forêt de Xã Cổ Đô (152) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Cổ Đô (154) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Cổ Đô (155) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Cổ Đô (158) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Bất Bạt (89) ⚠️ | Xã Bất Bạt | 1 |
| Forêt de Phường Cầu Giấy (22) ⚠️ | Phường Cầu Giấy | 1 |
| Forêt de Phường Cầu Giấy (23) ⚠️ | Phường Cầu Giấy | 1 |
| Forêt de Phường Tùng Thiện (47) ⚠️ | Phường Tùng Thiện | 1 |
| Forêt de Phường Tùng Thiện (48) ⚠️ | Phường Tùng Thiện | 1 |
| Forêt de Xã Đoài Phương (48) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Đoài Phương (49) ⚠️ | Xã Đoài Phương | 1 |
| Forêt de Xã Cổ Đô (160) ⚠️ | Xã Cổ Đô | 1 |
| Forêt de Xã Gia Lâm (14) ⚠️ | Xã Gia Lâm | 1 |
| Công viên Mỗ Lao ⚠️ | Phường Hà Đông | 1 |
| Forêt de Phường Hồng Hà (17) ⚠️ | Phường Hồng Hà | 1 |

1 944 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 2796 parc(s) hors de la fenêtre 10–125 cellules (2785 trop petit(s), 11 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 801 |
| airport | 319 |
| prison | 11 |
| **Total déclaré** | **1 131** |
| dont dans une zone de ce territoire | 988 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Xã Nội Bài | 171 |
| Xã Hòa Lạc | 139 |
| Xã Yên Bài | 130 |
| Xã Đoài Phương | 111 |
| Xã Trung Giã | 81 |
| Xã Phúc Sơn | 66 |
| Phường Tùng Thiện | 44 |
| Xã Bất Bạt | 43 |
| Phường Long Biên | 29 |
| Xã Quảng Oai | 29 |
| Xã Ba Vì | 19 |
| Xã Xuân Mai | 16 |
| Phường Xuân Phương | 16 |
| Xã Vật Lại | 16 |
| Phường Phương Liệt | 12 |
| Xã Suối Hai | 10 |
| Phường Ba Đình | 7 |
| Phường Bồ Đề | 7 |
| Xã Hoài Đức | 6 |
| Xã Thanh Oai | 5 |
| Xã Dân Hòa | 4 |
| Xã Yên Xuân | 4 |
| Xã Kim Anh | 4 |
| Xã Tam Hưng | 3 |
| Phường Cửa Nam | 3 |
| Phường Ngọc Hà | 3 |
| Phường Nghĩa Đô | 3 |
| Phường Sơn Tây | 3 |
| Phường Kim Liên | 2 |
| Xã Trần Phú | 1 |
| Phường Hoàn Kiếm | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
