# Hô Chi Minh-Ville

Pack `vn-ho-chi-minh-ville` · version 1.1.0 · grille 200 m · Viêt Nam › Sud

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 46 490 |
| dont restreintes (aéroport, militaire, prison) | 451 |
| dont sans chemin (aucune voie à moins de 60 m) | 11 102 |
| dont en forêt, sans chemin non plus | 119 |
| dont traversées par un cours d'eau, sans chemin non plus | 1 401 |
| Cellules retirées par le masque d'eau | 6 202 |
| Villes | 101 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 1 053 |
| Repères pratiques | 7 771 |
| Lignes de transport en commun | 293 |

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

## Villes (101)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Xã An Thới Đông | 6 212 | 1 621 | 4 591 | 0 | **4 591** | 2 719 (59 %) | 53 |
| Xã Cần Giờ | 4 233 | 674 | 3 559 | 0 | **3 559** | 2 197 (62 %) | 16 |
| Xã Bình Khánh | 4 134 | 953 | 3 181 | 0 | **3 181** | 2 281 (72 %) | 53 |
| Xã Thạnh An | 2 773 | 734 | 2 039 | 0 | **2 039** | 1 973 (97 %) |  |
| Xã An Nhơn Tây | 2 020 | 43 | 1 977 | 20 | **1 957** | 229 (12 %) | 1 |
| Xã Củ Chi | 1 691 | 17 | 1 674 | 109 | **1 565** | 99 (6 %) |  |
| Xã Thái Mỹ | 1 628 | 9 | 1 619 | 0 | **1 619** | 106 (7 %) | 4 |
| Xã Nhuận Đức | 1 622 | 8 | 1 614 | 16 | **1 598** | 129 (8 %) | 5 |
| Xã Phú Hòa Đông | 1 553 | 26 | 1 527 | 0 | **1 527** | 74 (5 %) | 5 |
| Xã Bình Lợi | 1 410 | 22 | 1 388 | 0 | **1 388** | 61 (4 %) | 6 |
| Xã Tân An Hội | 1 393 | 6 | 1 387 | 58 | **1 329** | 178 (13 %) | 7 |
| Xã Bình Mỹ | 1 425 | 95 | 1 330 | 0 | **1 330** | 29 (2 %) | 2 |
| Xã Hiệp Phước | 1 652 | 325 | 1 327 | 0 | **1 327** | 297 (22 %) | 4 |
| Xã Tân Nhựt | 1 136 | 26 | 1 110 | 0 | **1 110** | 31 (3 %) | 10 |
| Xã Xuân Thới Sơn | 917 | 10 | 907 | 1 | **906** | 142 (16 %) | 2 |
| Xã Tân Vĩnh Lộc | 884 | 10 | 874 | 0 | **874** | 58 (7 %) | 13 |
| Xã Vĩnh Lộc | 796 | 6 | 790 | 0 | **790** | 102 (13 %) | 1 |
| Xã Bình Hưng | 854 | 71 | 783 | 0 | **783** | 78 (10 %) | 36 |
| Xã Đông Thạnh | 794 | 31 | 763 | 0 | **763** | 6 (1 %) | 3 |
| Xã Nhà Bè | 972 | 234 | 738 | 0 | **738** | 104 (14 %) | 13 |
| Xã Bà Điểm | 713 | 7 | 706 | 0 | **706** | 64 (9 %) |  |
| Phường Long Phước | 894 | 230 | 664 | 0 | **664** | 43 (6 %) | 3 |
| Phường Long Bình | 698 | 109 | 589 | 3 | **586** | 11 (2 %) | 51 |
| Xã Bình Chánh | 563 | 7 | 556 | 0 | **556** | 2 (0 %) | 3 |
| Phường Long Trường | 637 | 86 | 551 | 0 | **551** | 37 (7 %) | 3 |
| Phường Tăng Nhơn Phú | 507 | 16 | 491 | 0 | **491** |  | 10 |
| Xã Hóc Môn | 425 | 10 | 415 | 13 | **402** | 17 (4 %) | 2 |
| Phường Cát Lái | 518 | 121 | 397 | 7 | **390** | 10 (3 %) | 14 |
| Phường Tân Tạo | 387 | 4 | 383 | 0 | **383** | 9 (2 %) | 11 |
| Phường Thới An | 387 | 9 | 378 | 0 | **378** |  | 1 |
| Phường Hiệp Bình | 415 | 42 | 373 | 0 | **373** |  | 10 |
| Phường Bình Trưng | 384 | 20 | 364 | 0 | **364** | 8 (2 %) | 24 |
| Phường An Phú Đông | 385 | 48 | 337 | 0 | **337** |  | 5 |
| Phường An Khánh | 400 | 77 | 323 | 0 | **323** | 2 (1 %) | 45 |
| Phường Linh Xuân | 323 | 4 | 319 | 0 | **319** |  | 20 |
| Phường Bình Tân | 289 | 5 | 284 | 0 | **284** |  | 8 |
| Phường Tam Bình | 279 | 11 | 268 | 0 | **268** |  | 5 |
| Phường An Lạc | 273 | 6 | 267 | 0 | **267** |  | 34 |
| Phường Tân Sơn | 261 | 5 | 256 | 150 | **106** |  | 3 |
| Phường Phước Long | 241 | 11 | 230 | 0 | **230** |  | 7 |
| Phường Thủ Đức | 224 | 11 | 213 | 0 | **213** |  | 14 |
| Phường Đông Hưng Thuận | 215 | 2 | 213 | 0 | **213** |  | 8 |
| Phường Bình Hưng Hòa | 221 | 12 | 209 | 0 | **209** |  | 13 |
| Phường Tân Thới Hiệp | 208 | 0 | 208 | 0 | **208** |  | 4 |
| Phường Tân Thuận | 266 | 60 | 206 | 0 | **206** |  | 8 |
| Phường Bình Đông | 231 | 29 | 202 | 0 | **202** |  | 15 |
| Phường Tân Hưng | 219 | 25 | 194 | 0 | **194** |  | 79 |
| Phường Bình Trị Đông | 188 | 0 | 188 | 0 | **188** |  |  |
| Phường Trung Mỹ Tây | 179 | 0 | 179 | 7 | **172** |  | 11 |
| Phường Tân Mỹ | 170 | 11 | 159 | 0 | **159** |  | 32 |
| Phường Phú Thuận | 265 | 114 | 151 | 0 | **151** | 6 (4 %) | 2 |
| Phường Phú Định | 152 | 20 | 132 | 0 | **132** |  | 5 |
| Phường Bình Quới | 169 | 51 | 118 | 0 | **118** |  | 4 |
| Phường Chánh Hưng | 122 | 11 | 111 | 0 | **111** |  | 13 |
| Phường Tây Thạnh | 103 | 2 | 101 | 0 | **101** |  | 12 |
| Phường Thạnh Mỹ Tây | 118 | 20 | 98 | 0 | **98** |  | 13 |
| Phường An Hội Tây | 101 | 4 | 97 | 0 | **97** |  | 1 |
| Phường Bình Lợi Trung | 103 | 12 | 91 | 0 | **91** |  | 9 |
| Phường Tân Sơn Nhì | 90 | 0 | 90 | 0 | **90** |  | 17 |
| Phường Hạnh Thông | 84 | 0 | 84 | 7 | **77** |  | 12 |
| Phường Thông Tây Hội | 84 | 0 | 84 | 0 | **84** |  | 7 |
| Phường An Hội Đông | 89 | 6 | 83 | 0 | **83** |  | 4 |
| Phường Bình Thạnh | 87 | 5 | 82 | 0 | **82** |  | 6 |
| Phường An Nhơn | 86 | 5 | 81 | 0 | **81** |  | 5 |
| Phường Tân Sơn Nhất | 82 | 1 | 81 | 22 | **59** |  | 8 |
| Phường Phú Thọ Hòa | 80 | 0 | 80 | 0 | **80** |  | 9 |
| Phường Phú Thạnh | 77 | 0 | 77 | 0 | **77** |  | 15 |
| Phường Bảy Hiền | 74 | 0 | 74 | 2 | **72** |  | 8 |
| Phường Gò Vấp | 73 | 0 | 73 | 10 | **63** |  | 6 |
| Phường Gia Định | 72 | 3 | 69 | 0 | **69** |  | 1 |
| Phường Hòa Hưng | 69 | 0 | 69 | 3 | **66** |  | 8 |
| Phường Sài Gòn | 78 | 9 | 69 | 0 | **69** |  | 22 |
| Phường Bình Phú | 73 | 5 | 68 | 0 | **68** |  | 27 |
| Phường Tân Sơn Hòa | 67 | 0 | 67 | 10 | **57** |  | 6 |
| Phường Tân Phú | 65 | 0 | 65 | 0 | **65** |  | 4 |
| Phường Tân Bình | 58 | 0 | 58 | 0 | **58** |  | 7 |
| Phường Đức Nhuận | 57 | 0 | 57 | 13 | **44** |  | 4 |
| Phường Xuân Hòa | 56 | 0 | 56 | 0 | **56** |  | 5 |
| Phường Phú Lâm | 52 | 0 | 52 | 0 | **52** |  | 5 |
| Phường Diên Hồng | 49 | 0 | 49 | 0 | **49** |  | 2 |
| Phường Bến Thành | 49 | 1 | 48 | 0 | **48** |  | 4 |
| Phường Nhiêu Lộc | 46 | 1 | 45 | 0 | **45** |  |  |
| Phường Chợ Lớn | 41 | 0 | 41 | 0 | **41** |  | 8 |
| Phường Bình Tiên | 43 | 3 | 40 | 0 | **40** |  | 4 |
| Phường Cầu Ông Lãnh | 41 | 2 | 39 | 0 | **39** |  | 2 |
| Phường Tân Hòa | 39 | 0 | 39 | 0 | **39** |  | 5 |
| Phường Phú Nhuận | 39 | 1 | 38 | 0 | **38** |  | 2 |
| Phường Xóm Chiếu | 53 | 15 | 38 | 0 | **38** |  | 9 |
| Phường Bình Thới | 39 | 2 | 37 | 0 | **37** |  | 6 |
| Phường Phú Thọ | 35 | 1 | 34 | 0 | **34** |  | 7 |
| Phường An Đông | 34 | 1 | 33 | 0 | **33** |  | 11 |
| Phường Chợ Quán | 35 | 2 | 33 | 0 | **33** |  | 4 |
| Phường Minh Phụng | 33 | 0 | 33 | 0 | **33** |  | 1 |
| Phường Vườn Lài | 31 | 0 | 31 | 0 | **31** |  | 2 |
| Phường Cầu Kiệu | 32 | 2 | 30 | 0 | **30** |  | 1 |
| Phường Tân Định | 32 | 3 | 29 | 0 | **29** |  | 3 |
| Phường Vĩnh Hội | 30 | 1 | 29 | 0 | **29** |  | 9 |
| Phường Khánh Hội | 28 | 0 | 28 | 0 | **28** |  | 6 |
| Phường Bàn Cờ | 27 | 0 | 27 | 0 | **27** |  |  |
| Phường Hòa Bình | 27 | 0 | 27 | 0 | **27** |  | 3 |
| Phường Bình Tây | 26 | 0 | 26 | 0 | **26** |  | 2 |

## Parcs (1053)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Xã Bình Lợi (4) | Xã Bình Lợi | 65 |
| Forêt de Xã Nhuận Đức | Xã Nhuận Đức | 48 |
| Forêt de Xã Nhuận Đức (2) | Xã Nhuận Đức | 39 |
| Forêt de Xã Nhuận Đức (3) | Xã Nhuận Đức | 30 |
| Địa đạo Bến Dược | Xã An Nhơn Tây | 25 |
| Forêt de Xã Bình Lợi (2) | Xã Bình Lợi | 25 |
| Forêt de Xã Phú Hòa Đông (5) | Xã Phú Hòa Đông | 19 |
| Forêt de Xã Bình Lợi | Xã Bình Lợi | 17 |
| Bois de Phường Long Bình | Phường Long Bình | 16 |
| Forêt de Phường An Khánh (22) | Phường An Khánh | 14 |
| Bois de Phường Long Bình (7) | Phường Long Bình | 11 |
| Công viên Văn hóa Gò Vấp | Phường An Nhơn | 10 |
| Forêt de Phường An Khánh (12) | Phường An Khánh | 10 |
| Forêt de Xã Bình Khánh (13) | Xã Bình Khánh | 10 |
| Forêt de Xã Nhuận Đức (4) ⚠️ | Xã Nhuận Đức | 9 |
| Forêt de Phường Cát Lái (2) ⚠️ | Phường Cát Lái | 9 |
| Forêt de Xã Phú Hòa Đông ⚠️ | Xã Phú Hòa Đông | 8 |
| Forêt de Xã Phú Hòa Đông (3) ⚠️ | Xã Phú Hòa Đông | 8 |
| Forêt de Xã Phú Hòa Đông (4) ⚠️ | Xã Phú Hòa Đông | 8 |
| Forêt de Xã Bình Lợi (3) ⚠️ | Xã Bình Lợi | 8 |
| Bois de Phường Long Bình (6) ⚠️ | Phường Long Bình | 7 |
| Forêt de Phường Bình Hưng Hòa ⚠️ | Phường Bình Hưng Hòa | 7 |
| Bois de Xã Hiệp Phước ⚠️ | Xã Hiệp Phước | 7 |
| Forêt de Xã An Thới Đông (38) ⚠️ | Xã An Thới Đông | 7 |
| Công viên Lịch sử - Văn hóa Dân tộc ⚠️ | Phường Long Bình | 6 |
| Công viên Văn hóa Láng Le - Bàu Cò ⚠️ | Xã Bình Lợi | 6 |
| Forêt de Phường Cát Lái ⚠️ | Phường Cát Lái | 6 |
| Forêt de Phường An Khánh (20) ⚠️ | Phường An Khánh | 6 |
| Forêt de Xã Bình Khánh (42) ⚠️ | Xã Bình Khánh | 6 |
| Forêt de Xã An Thới Đông (51) ⚠️ | Xã An Thới Đông | 6 |
| Công viên Gia Định ⚠️ | Phường Đức Nhuận | 6 |
| Thảo Cầm Viên Sài Gòn ⚠️ | Phường Sài Gòn | 5 |
| Forêt de Xã Phú Hòa Đông (2) ⚠️ | Xã Phú Hòa Đông | 5 |
| Địa đạo Bến Đình ⚠️ | Xã Nhuận Đức | 4 |
| Công viên Vinhomes Central Park ⚠️ | Phường Thạnh Mỹ Tây | 4 |
| Forêt de Xã Bình Khánh (48) ⚠️ | Xã Bình Khánh | 4 |
| Forêt de Xã An Thới Đông (47) ⚠️ | Xã An Thới Đông | 4 |
| Parc de Phường An Khánh (19) ⚠️ | Phường An Khánh | 4 |
| Khu du lịch Kỳ Hòa ⚠️ | Phường Hòa Hưng | 3 |
| Công viên Tao Đàn ⚠️ | Phường Bến Thành | 3 |
| Bois de Xã Cần Giờ (13) ⚠️ | Xã Cần Giờ | 3 |
| Forêt de Xã An Thới Đông (27) ⚠️ | Xã An Thới Đông | 3 |
| Forêt de Xã Bình Khánh (55) ⚠️ | Xã Bình Khánh | 3 |
| Forêt de Xã Bình Khánh (56) ⚠️ | Xã Bình Khánh | 3 |
| Forêt de Xã An Thới Đông (56) ⚠️ | Xã An Thới Đông | 3 |
| Công viên 23 tháng 9 ⚠️ | Phường Bến Thành | 3 |
| Công viên Lê Thị Riêng ⚠️ | Phường Hòa Hưng | 2 |
| Khu du lịch Văn Thánh ⚠️ | Phường Thạnh Mỹ Tây | 2 |
| Công viên Wonderland ⚠️ | Phường Tân Hưng | 2 |
| Bois de Phường Long Bình (29) ⚠️ | Phường Long Bình | 2 |
| Parc de Phường Bình Trưng (2) ⚠️ | Phường Bình Trưng | 2 |
| Forêt de Phường An Khánh (19) ⚠️ | Phường An Khánh | 2 |
| Forêt de Phường An Khánh (21) ⚠️ | Phường An Khánh | 2 |
| Forêt de Xã Bình Khánh (3) ⚠️ | Xã Bình Khánh | 2 |
| Forêt de Xã Bình Khánh (10) ⚠️ | Xã Bình Khánh | 2 |
| Forêt de Xã Bình Khánh (19) ⚠️ | Xã Bình Khánh | 2 |
| Forêt de Xã Bình Khánh (38) ⚠️ | Xã Bình Khánh | 2 |
| Forêt de Xã Bình Khánh (43) ⚠️ | Xã Bình Khánh | 2 |
| Forêt de Xã An Thới Đông (33) ⚠️ | Xã An Thới Đông | 2 |
| Forêt de Xã An Thới Đông (35) ⚠️ | Xã An Thới Đông | 2 |
| Forêt de Xã An Thới Đông (54) ⚠️ | Xã An Thới Đông | 2 |
| Forêt de Xã An Thới Đông (55) ⚠️ | Xã An Thới Đông | 2 |
| Forêt de Phường An Phú Đông ⚠️ | Phường An Phú Đông | 2 |
| Công viên Celadon ⚠️ | Phường Tân Sơn Nhì | 2 |
| Công viên Hoàng Văn Thụ ⚠️ | Phường Tân Sơn Hòa | 2 |
| Công viên Lê Văn Tám ⚠️ | Phường Tân Định | 1 |
| Công viên Phú Lâm ⚠️ | Phường Phú Lâm | 1 |
| Công viên số 1 Lý Thái Tổ ⚠️ | Phường Vườn Lài | 1 |
| Parc de Phường Tân Hưng ⚠️ | Phường Tân Hưng | 1 |
| Công viên Hồ Bán Nguyệt ⚠️ | Phường Tân Hưng | 1 |
| Parc de Phường Chợ Lớn ⚠️ | Phường Chợ Lớn | 1 |
| Công viên Nhà thi đấu Phan Đình Phùng ⚠️ | Phường Xuân Hòa | 1 |
| Công viên Tôn Thất Thuyết ⚠️ | Phường Xóm Chiếu | 1 |
| Parc de Phường Xóm Chiếu ⚠️ | Phường Xóm Chiếu | 1 |
| Parc de Phường Thạnh Mỹ Tây (2) ⚠️ | Phường Thạnh Mỹ Tây | 1 |
| Parc de Phường Tân Hưng (6) ⚠️ | Phường Tân Hưng | 1 |
| Parc de Phường Tân Mỹ (2) ⚠️ | Phường Tân Mỹ | 1 |
| Parc de Phường Tân Hưng (8) ⚠️ | Phường Tân Hưng | 1 |
| Parc de Phường Tân Mỹ (4) ⚠️ | Phường Tân Mỹ | 1 |
| Parc de Phường Tân Hưng (30) ⚠️ | Phường Tân Hưng | 1 |
| Parc de Xã Bình Chánh ⚠️ | Phường Bình Đông | 1 |
| Parc de Phường Tăng Nhơn Phú ⚠️ | Phường Tăng Nhơn Phú | 1 |
| Parc de Phường Sài Gòn (6) ⚠️ | Phường Sài Gòn | 1 |
| Công Viên Khối C ⚠️ | Xã Tân Vĩnh Lộc | 1 |
| Công viên Tạ Quang Bữu ⚠️ | Phường Chánh Hưng | 1 |
| Công viên Thảo Điền ⚠️ | Phường An Khánh | 1 |
| Công viên Bình Phú ⚠️ | Phường Bình Phú | 1 |
| Bois de Xã Vĩnh Lộc ⚠️ | Xã Vĩnh Lộc | 1 |
| Bois de Phường Long Bình (8) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (9) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (15) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (17) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (22) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (25) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (26) ⚠️ | Phường Long Bình | 1 |
| Bois de Phường Long Bình (27) ⚠️ | Phường Long Bình | 1 |
| Parc de Phường Bình Phú (7) ⚠️ | Phường Bình Phú | 1 |
| Parc de Xã Bình Hưng (9) ⚠️ | Xã Bình Hưng | 1 |
| Parc de Phường Bình Đông (3) ⚠️ | Phường Bình Đông | 1 |
| Công viên Tân Phú ⚠️ | Phường Tân Phú | 1 |
| Parc de Phường Hạnh Thông (4) ⚠️ | Phường Hạnh Thông | 1 |
| Parc de Phường Minh Phụng ⚠️ | Phường Minh Phụng | 1 |
| Công viên Nhà thi đấu Tân Bình ⚠️ | Phường Tân Sơn Nhất | 1 |
| Parc de Phường Tân Tạo ⚠️ | Phường Tân Tạo | 1 |
| Parc de Phường Tân Tạo (2) ⚠️ | Phường Tân Tạo | 1 |
| Khu tưởng niệm Bến Nọc ⚠️ | Phường Tăng Nhơn Phú | 1 |
| Công viên Ao Sen ⚠️ | Phường An Lạc | 1 |
| Parc de Xã Tân Vĩnh Lộc (8) ⚠️ | Xã Tân Vĩnh Lộc | 1 |
| Công viên dạ cầu Sài Gòn ⚠️ | Phường An Khánh | 1 |
| Công viên Tầm Vu ⚠️ | Phường Bình Thạnh | 1 |
| Parc de Phường Bình Phú (16) ⚠️ | Phường Bình Phú | 1 |
| Parc de Phường Hiệp Bình ⚠️ | Phường Hiệp Bình | 1 |
| Công viên Khánh Hội (2) ⚠️ | Phường Vĩnh Hội | 1 |
| Parc de Phường Xóm Chiếu (3) ⚠️ | Phường Xóm Chiếu | 1 |
| Forêt de Phường Linh Xuân ⚠️ | Phường Linh Xuân | 1 |
| Parc de Phường Tăng Nhơn Phú (5) ⚠️ | Phường Tăng Nhơn Phú | 1 |
| Forêt de Phường Long Bình ⚠️ | Phường Long Bình | 1 |
| Công viên Thống Nhất ⚠️ | Phường Thủ Đức | 1 |
| Parc de Phường Khánh Hội (6) ⚠️ | Phường Khánh Hội | 1 |
| Công viên Tân Cảng (2) ⚠️ | Phường Thạnh Mỹ Tây | 1 |
| Công Viên Cần Thạnh ⚠️ | Xã Cần Giờ | 1 |
| Diamond Island Green area ⚠️ | Phường Bình Trưng | 1 |
| Parc de Phường Tân Mỹ (19) ⚠️ | Phường Tân Mỹ | 1 |
| Công viên bờ sông Thanh Đa ⚠️ | Phường Bình Quới | 1 |
| Bois de Xã Cần Giờ (8) ⚠️ | Xã Cần Giờ | 1 |
| Parc de Phường Hiệp Bình (2) ⚠️ | Phường Hiệp Bình | 1 |
| Parc de Xã Tân Nhựt (6) ⚠️ | Xã Tân Nhựt | 1 |
| Forêt de Phường An Khánh (4) ⚠️ | Phường An Khánh | 1 |
| Forêt de Phường Bình Hưng Hòa (2) ⚠️ | Phường Bình Hưng Hòa | 1 |
| Parc de Phường Tân Sơn Nhì (11) ⚠️ | Phường Tân Sơn Nhì | 1 |
| Công viên Lovera Park ⚠️ | Xã Bình Hưng | 1 |
| Parc de Phường Tân Sơn Nhì (12) ⚠️ | Phường Tân Sơn Nhì | 1 |
| Parc de Phường Tân Tạo (3) ⚠️ | Phường Tân Tạo | 1 |
| Parc de Phường Tân Tạo (6) ⚠️ | Phường Tân Tạo | 1 |
| Parc de Phường Tân Tạo (9) ⚠️ | Phường Tân Tạo | 1 |
| Công viên Hồ trái tim ⚠️ | Phường Bình Tân | 1 |
| Forêt de Xã Hiệp Phước (4) ⚠️ | Xã Hiệp Phước | 1 |
| Forêt de Xã Thái Mỹ ⚠️ | Xã Thái Mỹ | 1 |
| Parc de Phường Tân Hòa (2) ⚠️ | Phường Tân Hòa | 1 |
| Parc de Xã Bình Hưng (26) ⚠️ | Xã Bình Hưng | 1 |
| Forêt de Phường An Khánh (15) ⚠️ | Phường An Khánh | 1 |
| Forêt de Phường An Khánh (16) ⚠️ | Phường An Khánh | 1 |
| Forêt de Phường An Khánh (18) ⚠️ | Phường An Khánh | 1 |
| Công viên Thuận Kiều ⚠️ | Phường Đông Hưng Thuận | 1 |
| Forêt de Xã Bình Khánh (4) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (7) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (8) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (12) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (14) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (16) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (21) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (25) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (33) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (36) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (37) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (40) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã Bình Khánh (47) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã An Thới Đông ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (3) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (4) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã Bình Khánh (51) ⚠️ | Xã Bình Khánh | 1 |
| Forêt de Xã An Thới Đông (7) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (9) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (11) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (14) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (15) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (16) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (20) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (23) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (24) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (26) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (28) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (29) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (31) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (32) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (34) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (39) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (46) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã An Thới Đông (52) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Xã Bình Khánh (53) ⚠️ | Xã Bình Khánh | 1 |
| Công viên du lịch sinh thái Hóc Môn ⚠️ | Xã Xuân Thới Sơn | 1 |
| Forêt de Xã An Thới Đông (57) ⚠️ | Xã An Thới Đông | 1 |
| Forêt de Phường Long Bình (4) ⚠️ | Phường Long Bình | 1 |
| Công viên Đường số 25 ⚠️ | Phường An Lạc | 1 |
| Parc de Phường An Lạc (26) ⚠️ | Phường An Lạc | 1 |
| Bois de Xã Bình Chánh ⚠️ | Xã Bình Chánh | 1 |
| Công viên bờ sông Sài Gòn (2) ⚠️ | Phường An Khánh | 1 |

866 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1039 parc(s) hors de la fenêtre 10–125 cellules (1039 trop petit(s), 0 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 271 |
| airport | 164 |
| prison | 16 |
| **Total déclaré** | **451** |
| dont dans une zone de ce territoire | 451 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Phường Tân Sơn | 150 |
| Xã Củ Chi | 109 |
| Xã Tân An Hội | 58 |
| Phường Tân Sơn Nhất | 22 |
| Xã An Nhơn Tây | 20 |
| Xã Nhuận Đức | 16 |
| Phường Đức Nhuận | 13 |
| Xã Hóc Môn | 13 |
| Phường Tân Sơn Hòa | 10 |
| Phường Gò Vấp | 10 |
| Phường Cát Lái | 7 |
| Phường Hạnh Thông | 7 |
| Phường Trung Mỹ Tây | 7 |
| Phường Hòa Hưng | 3 |
| Phường Long Bình | 3 |
| Phường Bảy Hiền | 2 |
| Xã Xuân Thới Sơn | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
