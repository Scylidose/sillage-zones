# Busan

Pack `kr-busan` · version 1.1.0 · grille 200 m · Corée du Sud › Gyeongsang

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 28 205 |
| dont restreintes (aéroport, militaire, prison) | 408 |
| dont sans chemin (aucune voie à moins de 60 m) | 819 |
| dont en forêt, sans chemin non plus | 2 636 |
| dont traversées par un cours d'eau, sans chemin non plus | 46 |
| Cellules retirées par le masque d'eau | 47 472 |
| Villes | 16 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 1 219 |
| Repères pratiques | 5 841 |
| Lignes de transport en commun | 24 |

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

## Villes (16)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Gijang-gun | 21 276 | 13 034 | 8 242 | 23 | **8 219** | 299 (4 %) | 253 |
| Gangseo-gu | 17 069 | 10 724 | 6 345 | 240 | **6 105** | 350 (6 %) | 190 |
| Geumjeong-gu | 2 507 | 81 | 2 426 | 2 | **2 424** | 41 (2 %) | 94 |
| Haeundae-gu | 4 204 | 2 276 | 1 928 | 86 | **1 842** | 2 (0 %) | 100 |
| Saha-gu | 13 871 | 12 402 | 1 469 | 0 | **1 469** | 65 (4 %) | 119 |
| Buk-gu | 1 485 | 88 | 1 397 | 0 | **1 397** | 4 (0 %) | 85 |
| Sasang-gu | 1 387 | 133 | 1 254 | 3 | **1 251** | 19 (2 %) | 14 |
| Busanjin-gu | 1 114 | 2 | 1 112 | 0 | **1 112** |  | 50 |
| Nam-gu | 3 251 | 2 228 | 1 023 | 32 | **991** | 14 (1 %) | 104 |
| Dongnae-gu | 628 | 6 | 622 | 0 | **622** |  | 36 |
| Yeongdo-gu | 4 107 | 3 567 | 540 | 10 | **530** | 4 (1 %) | 25 |
| Seo-gu | 3 177 | 2 656 | 521 | 3 | **518** | 6 (1 %) | 40 |
| Yeonje-gu | 454 | 2 | 452 | 0 | **452** |  | 29 |
| Suyeong-gu | 562 | 173 | 389 | 0 | **389** |  | 58 |
| Dong-gu | 433 | 64 | 369 | 9 | **360** | 15 (4 %) | 12 |
| Jung-gu | 152 | 36 | 116 | 0 | **116** |  | 5 |

## Parcs (1219)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Haeundae-gu (28) ⚠️ | Haeundae-gu | 1 317 |
| Bois de Gijang-gun (127) ⚠️ | Gijang-gun | 1 032 |
| Bois de Gijang-gun (137) ⚠️ | Gijang-gun | 958 |
| Bois de Geumjeong-gu (26) ⚠️ | Geumjeong-gu | 948 |
| Bois de Gijang-gun (129) ⚠️ | Gijang-gun | 871 |
| 구포무장애숲길 ⚠️ | Busanjin-gu | 779 |
| Bois de Gijang-gun (138) ⚠️ | Gijang-gun | 651 |
| 금정산 ⚠️ | Buk-gu | 615 |
| Bois de Gangseo-gu (53) ⚠️ | Gangseo-gu | 478 |
| Bois de Saha-gu (32) ⚠️ | Saha-gu | 360 |
| Bois de Seo-gu (3) ⚠️ | Dong-gu | 345 |
| 황령산 (2) ⚠️ | Nam-gu | 269 |
| Bois de Gangseo-gu (50) ⚠️ | Gangseo-gu | 239 |
| Bois de Gangseo-gu (49) ⚠️ | Gangseo-gu | 198 |
| Bois de Gangseo-gu (51) ⚠️ | Gangseo-gu | 158 |
| Bois de Geumjeong-gu ⚠️ | Geumjeong-gu | 157 |
| Bois de Gijang-gun (130) ⚠️ | Gijang-gun | 139 |
| 삼락공원 | Sasang-gu | 118 |
| Bois de Gijang-gun (139) | Gijang-gun | 112 |
| Bois de Gangseo-gu (52) | Gangseo-gu | 112 |
| Bois de Geumjeong-gu (11) | Geumjeong-gu | 110 |
| Bois de Haeundae-gu (4) | Haeundae-gu | 95 |
| Bois de Gangseo-gu (4) | Gangseo-gu | 95 |
| Bois de Yeongdo-gu (7) | Yeongdo-gu | 84 |
| 이기대 도시자연공원 | Nam-gu | 79 |
| Bois de Gijang-gun (131) | Gijang-gun | 77 |
| Bois de Haeundae-gu (29) | Haeundae-gu | 76 |
| Bois de Saha-gu | Saha-gu | 66 |
| Bois de Gijang-gun (140) | Gijang-gun | 60 |
| Bois de Gangseo-gu | Gangseo-gu | 54 |
| Bois de Geumjeong-gu (27) | Geumjeong-gu | 54 |
| Parc de Gangseo-gu (7) | Gangseo-gu | 53 |
| Taejongdae Resort Park | Yeongdo-gu | 51 |
| Bois de Gangseo-gu (28) | Gangseo-gu | 51 |
| Hwamyeong Ecology Park | Buk-gu | 43 |
| Bois de Gijang-gun (133) | Gijang-gun | 41 |
| Bois de Seo-gu (4) | Seo-gu | 39 |
| 을숙도 생태공원 | Saha-gu | 38 |
| Bois de Gijang-gun (128) | Gijang-gun | 38 |
| Bois de Yeonje-gu (4) | Busanjin-gu | 37 |
| Bois de Geumjeong-gu (25) | Geumjeong-gu | 36 |
| Bois de Seo-gu | Seo-gu | 33 |
| Forêt de Gijang-gun | Gijang-gun | 32 |
| Bois de Gijang-gun (83) | Gijang-gun | 30 |
| Sinseondae Terrace | Nam-gu | 30 |
| Bois de Gijang-gun (134) | Gijang-gun | 29 |
| Bois de Gijang-gun (155) | Gijang-gun | 29 |
| Parc de Saha-gu | Saha-gu | 27 |
| Bois de Yeongdo-gu | Yeongdo-gu | 27 |
| Bois de Yeonje-gu (3) | Yeonje-gu | 26 |
| Bois de Saha-gu (5) | Saha-gu | 25 |
| Bois de Saha-gu (11) | Saha-gu | 25 |
| Bois de Haeundae-gu (30) | Haeundae-gu | 25 |
| Parc de Gangseo-gu (6) | Gangseo-gu | 24 |
| 낙동강하구 탐방체험장 | Saha-gu | 22 |
| Bois de Gijang-gun (157) | Gijang-gun | 22 |
| Bois de Gangseo-gu (2) | Gangseo-gu | 20 |
| Bois de Haeundae-gu | Haeundae-gu | 19 |
| Bois de Nam-gu (3) | Nam-gu | 19 |
| Busan citizen park | Busanjin-gu | 19 |
| 맥도자연생태공원 | Gangseo-gu | 19 |
| Forêt de Gijang-gun (15) | Gijang-gun | 18 |
| 몰운대 | Saha-gu | 18 |
| Bois de Gijang-gun (135) | Gijang-gun | 18 |
| Bois de Gijang-gun (158) | Gijang-gun | 18 |
| 아홉산숲 | Gijang-gun | 18 |
| Bois de Haeundae-gu (5) | Haeundae-gu | 17 |
| 낙동강 하류 철새도래지 | Saha-gu | 17 |
| Bois de Gijang-gun (47) | Gijang-gun | 16 |
| Bois de Gijang-gun (56) | Gijang-gun | 16 |
| Bois de Gijang-gun (65) | Gijang-gun | 16 |
| 암남공원 | Seo-gu | 15 |
| Bois de Gijang-gun (58) | Gijang-gun | 15 |
| Bois de Haeundae-gu (32) | Haeundae-gu | 15 |
| Bois de Saha-gu (3) | Saha-gu | 14 |
| 동매산 | Saha-gu | 13 |
| 화명수목원 | Buk-gu | 13 |
| Bois de Gijang-gun (27) | Gijang-gun | 13 |
| Bois de Geumjeong-gu (28) | Geumjeong-gu | 13 |
| Bois de Geumjeong-gu (30) | Geumjeong-gu | 13 |
| Bois de Geumjeong-gu (3) | Geumjeong-gu | 12 |
| Bois de Gijang-gun (57) | Gijang-gun | 12 |
| Bois de Gijang-gun (149) | Gijang-gun | 12 |
| 황령산 | Nam-gu | 11 |
| Bois de Nam-gu (48) | Nam-gu | 11 |
| Bois de Saha-gu (9) | Saha-gu | 10 |
| Bois de Gijang-gun (7) | Gijang-gun | 10 |
| 해운대 달맞이공원 | Haeundae-gu | 10 |
| 을숙도 습지 공원 | Saha-gu | 10 |
| Bois de Gijang-gun (15) | Gijang-gun | 10 |
| Bois de Gijang-gun (21) | Gijang-gun | 10 |
| 1차 쓰레기 매립장 생태복원지 | Saha-gu | 10 |
| 북항친수공원 | Dong-gu | 10 |
| Bois de Geumjeong-gu (29) | Geumjeong-gu | 10 |
| 백양산 산림욕장 ⚠️ | Busanjin-gu | 9 |
| 부산어린이대공원 ⚠️ | Busanjin-gu | 9 |
| Bois de Gijang-gun (35) ⚠️ | Gijang-gun | 9 |
| 동매산 (3) ⚠️ | Saha-gu | 8 |
| 동래사적공원 ⚠️ | Dongnae-gu | 8 |
| Jungang Park ⚠️ | Dong-gu | 8 |
| Bois de Geumjeong-gu (6) ⚠️ | Geumjeong-gu | 8 |
| Parc de Gangseo-gu (38) ⚠️ | Gangseo-gu | 8 |
| Bois de Gijang-gun ⚠️ | Gijang-gun | 7 |
| Bois de Nam-gu (2) ⚠️ | Nam-gu | 7 |
| Bois de Gijang-gun (29) ⚠️ | Gijang-gun | 7 |
| 명지 오션시티 근린공원 ⚠️ | Gangseo-gu | 7 |
| 을숙도 공원 ⚠️ | Saha-gu | 7 |
| Bois de Gijang-gun (46) ⚠️ | Gijang-gun | 7 |
| Bois de Gijang-gun (49) ⚠️ | Gijang-gun | 7 |
| Bois de Gijang-gun (80) ⚠️ | Gijang-gun | 7 |
| 백산 ⚠️ | Suyeong-gu | 7 |
| Bois de Gijang-gun (144) ⚠️ | Gijang-gun | 7 |
| Bois de Gijang-gun (151) ⚠️ | Gijang-gun | 7 |
| Bois de Saha-gu (2) ⚠️ | Saha-gu | 6 |
| 동매산 (2) ⚠️ | Saha-gu | 6 |
| Bois de Gijang-gun (3) ⚠️ | Gijang-gun | 6 |
| Bois de Gijang-gun (4) ⚠️ | Gijang-gun | 6 |
| 좌광천 생태학습체험 및 산책로 ⚠️ | Gijang-gun | 6 |
| 동래읍성 ⚠️ | Dongnae-gu | 6 |
| 2차 쓰레기 매립장 생태복원지 ⚠️ | Saha-gu | 6 |
| Bois de Gijang-gun (48) ⚠️ | Gijang-gun | 6 |
| Bois de Gijang-gun (59) ⚠️ | Gijang-gun | 6 |
| Bois de Geumjeong-gu (15) ⚠️ | Geumjeong-gu | 6 |
| Bois de Gangseo-gu (34) ⚠️ | Gangseo-gu | 6 |
| 가리새수변공원 ⚠️ | Gangseo-gu | 6 |
| 강서체육공원 ⚠️ | Gangseo-gu | 6 |
| 대신공원 ⚠️ | Seo-gu | 6 |
| Bois de Gijang-gun (142) ⚠️ | Gijang-gun | 6 |
| Bois de Gijang-gun (152) ⚠️ | Gijang-gun | 6 |
| Bois de Gijang-gun (159) ⚠️ | Gijang-gun | 6 |
| Bois de Gijang-gun (161) ⚠️ | Gijang-gun | 6 |
| Bois de Nam-gu ⚠️ | Nam-gu | 5 |
| Bois de Gijang-gun (6) ⚠️ | Gijang-gun | 5 |
| Bois de Haeundae-gu (3) ⚠️ | Haeundae-gu | 5 |
| Parc de Gangseo-gu (8) ⚠️ | Gangseo-gu | 5 |
| Bois de Gijang-gun (20) ⚠️ | Gijang-gun | 5 |
| Bois de Gijang-gun (50) ⚠️ | Gijang-gun | 5 |
| Bois de Gijang-gun (61) ⚠️ | Gijang-gun | 5 |
| Bois de Gijang-gun (85) ⚠️ | Gijang-gun | 5 |
| Democracy Park ⚠️ | Jung-gu | 5 |
| Bois de Nam-gu (47) ⚠️ | Nam-gu | 5 |
| Bois de Gijang-gun (141) ⚠️ | Gijang-gun | 5 |
| Bois de Geumjeong-gu (2) ⚠️ | Geumjeong-gu | 4 |
| Bois de Gangseo-gu (5) ⚠️ | Gangseo-gu | 4 |
| 망월산 ⚠️ | Dongnae-gu | 4 |
| Bois de Gangseo-gu (13) ⚠️ | Gangseo-gu | 4 |
| Bois de Gangseo-gu (30) ⚠️ | Gangseo-gu | 4 |
| 의성산 ⚠️ | Buk-gu | 4 |
| 다대포 해변공원 ⚠️ | Saha-gu | 4 |
| Bois de Buk-gu (2) ⚠️ | Buk-gu | 4 |
| 수영 환경공원 ⚠️ | Dongnae-gu | 4 |
| Geumgang Park ⚠️ | Dongnae-gu | 4 |
| United Nations Memorial Cemetery in Korea ⚠️ | Nam-gu | 4 |
| Bois de Gijang-gun (23) ⚠️ | Gijang-gun | 4 |
| Bois de Gijang-gun (26) ⚠️ | Gijang-gun | 4 |
| Bois de Gijang-gun (34) ⚠️ | Gijang-gun | 4 |
| Bois de Gijang-gun (52) ⚠️ | Gijang-gun | 4 |
| Bois de Nam-gu (16) ⚠️ | Nam-gu | 4 |
| Parc de Gangseo-gu (20) ⚠️ | Gangseo-gu | 4 |
| Bois de Gijang-gun (87) ⚠️ | Gijang-gun | 4 |
| Bois de Gangseo-gu (47) ⚠️ | Gangseo-gu | 4 |
| Bois de Gijang-gun (125) ⚠️ | Gijang-gun | 4 |
| Bois de Gijang-gun (136) ⚠️ | Gijang-gun | 4 |
| Bois de Sasang-gu (5) ⚠️ | Sasang-gu | 4 |
| Bois de Gijang-gun (156) ⚠️ | Gijang-gun | 4 |
| 동래 수영강변공원 ⚠️ | Dongnae-gu | 4 |
| 초원근린공원 ⚠️ | Busanjin-gu | 3 |
| 에덴 공원 ⚠️ | Saha-gu | 3 |
| Bois de Saha-gu (6) ⚠️ | Saha-gu | 3 |
| Bois de Saha-gu (8) ⚠️ | Saha-gu | 3 |
| Bois de Yeongdo-gu (5) ⚠️ | Yeongdo-gu | 3 |
| Bois de Gijang-gun (5) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (9) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (11) ⚠️ | Gijang-gun | 3 |
| Bois de Gangseo-gu (26) ⚠️ | Gangseo-gu | 3 |
| Bois de Gangseo-gu (31) ⚠️ | Gangseo-gu | 3 |
| APEC Naru Park ⚠️ | Haeundae-gu | 3 |
| 진조말산 ⚠️ | Suyeong-gu | 3 |
| Bois de Haeundae-gu (6) ⚠️ | Haeundae-gu | 3 |
| 함지골 청소년 수련관 ⚠️ | Yeongdo-gu | 3 |
| 만리산 체육 공원 ⚠️ | Busanjin-gu | 3 |
| 마안산 ⚠️ | Dongnae-gu | 3 |
| 금정 수영강변공원 ⚠️ | Geumjeong-gu | 3 |
| Bois de Gijang-gun (28) ⚠️ | Gijang-gun | 3 |
| 낙동 가람끝 공원 ⚠️ | Saha-gu | 3 |
| 국립 청소년 생태체험 센터 ⚠️ | Saha-gu | 3 |
| Parc de Gangseo-gu (11) ⚠️ | Gangseo-gu | 3 |
| Bois de Saha-gu (24) ⚠️ | Saha-gu | 3 |
| Bois de Sasang-gu ⚠️ | Sasang-gu | 3 |
| Bois de Nam-gu (14) ⚠️ | Nam-gu | 3 |
| Bois de Gijang-gun (42) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (53) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (62) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (77) ⚠️ | Gijang-gun | 3 |
| Bois de Gangseo-gu (33) ⚠️ | Gangseo-gu | 3 |
| Parc de Gangseo-gu (21) ⚠️ | Gangseo-gu | 3 |
| Bois de Gangseo-gu (45) ⚠️ | Gangseo-gu | 3 |
| 오시리아생태공원 ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (114) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (143) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (147) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (148) ⚠️ | Gijang-gun | 3 |
| Bois de Gijang-gun (153) ⚠️ | Gijang-gun | 3 |
| Bois de Buk-gu (8) ⚠️ | Buk-gu | 3 |
| Bois de Saha-gu (33) ⚠️ | Saha-gu | 3 |
| Forêt de Geumjeong-gu ⚠️ | Geumjeong-gu | 2 |
| Bois de Saha-gu (4) ⚠️ | Saha-gu | 2 |
| Bois de Saha-gu (12) ⚠️ | Saha-gu | 2 |
| Bois de Gijang-gun (2) ⚠️ | Gijang-gun | 2 |
| Bois de Yeongdo-gu (4) ⚠️ | Yeongdo-gu | 2 |
| 오륙도 해맞이공원 ⚠️ | Nam-gu | 2 |
| Bois de Haeundae-gu (2) ⚠️ | Haeundae-gu | 2 |
| Bois de Gijang-gun (8) ⚠️ | Gijang-gun | 2 |
| Forêt de Suyeong-gu ⚠️ | Suyeong-gu | 2 |
| Yongdusan Park ⚠️ | Jung-gu | 2 |
| 거님길 공원 ⚠️ | Gijang-gun | 2 |
| Bois de Gangseo-gu (12) ⚠️ | Gangseo-gu | 2 |
| 희망공원 ⚠️ | Gangseo-gu | 2 |
| 완층녹지 ⚠️ | Nam-gu | 2 |
| Bois de Gijang-gun (14) ⚠️ | Gijang-gun | 2 |
| 신호공원 ⚠️ | Gangseo-gu | 2 |
| 백운포 체육공원 ⚠️ | Nam-gu | 2 |
| Forêt de Nam-gu ⚠️ | Nam-gu | 2 |
| Parc de Haeundae-gu (5) ⚠️ | Haeundae-gu | 2 |
| Forêt de Gijang-gun (5) ⚠️ | Gijang-gun | 2 |
| 어린이 회관 ⚠️ | Busanjin-gu | 2 |
| 동내 복천동 고분군 ⚠️ | Dongnae-gu | 2 |
| 우룡산 공원 ⚠️ | Nam-gu | 2 |
| 남구 공원지 ⚠️ | Nam-gu | 2 |
| 아미산 자생식물원 ⚠️ | Saha-gu | 2 |
| 소두방공원 ⚠️ | Gijang-gun | 2 |
| Bois de Dongnae-gu ⚠️ | Dongnae-gu | 2 |
| Bois de Gijang-gun (18) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (19) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (22) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (24) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (30) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (31) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (36) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (37) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (39) ⚠️ | Gijang-gun | 2 |
| Parc de Gangseo-gu (10) ⚠️ | Gangseo-gu | 2 |
| 울림공원 ⚠️ | Gangseo-gu | 2 |
| 장림 생태공원 ⚠️ | Saha-gu | 2 |
| 북구 문화 빙상센터 ⚠️ | Buk-gu | 2 |
| Parc de Buk-gu (9) ⚠️ | Buk-gu | 2 |
| Bois de Nam-gu (15) ⚠️ | Nam-gu | 2 |
| Bois de Gijang-gun (43) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (55) ⚠️ | Gijang-gun | 2 |
| Bois de Geumjeong-gu (7) ⚠️ | Geumjeong-gu | 2 |
| Bois de Gijang-gun (67) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (68) ⚠️ | Gijang-gun | 2 |
| Bois de Geumjeong-gu (8) ⚠️ | Geumjeong-gu | 2 |
| Bois de Gijang-gun (72) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (73) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (74) ⚠️ | Gijang-gun | 2 |
| Bois de Gijang-gun (76) ⚠️ | Gijang-gun | 2 |
| 금련산 청소년수련원 ⚠️ | Suyeong-gu | 2 |
| Parc de Gangseo-gu (16) ⚠️ | Gangseo-gu | 2 |
| Parc de Gangseo-gu (18) ⚠️ | Gangseo-gu | 2 |
| Bois de Gijang-gun (86) ⚠️ | Gijang-gun | 2 |
| 화명근린공원 ⚠️ | Buk-gu | 2 |
| 요트경기장 ⚠️ | Haeundae-gu | 2 |
| Bois de Haeundae-gu (16) ⚠️ | Haeundae-gu | 2 |
| 구서 온천천 시민공원 ⚠️ | Geumjeong-gu | 2 |
| Bois de Gijang-gun (146) ⚠️ | Gijang-gun | 2 |
| Bois de Geumjeong-gu (31) ⚠️ | Geumjeong-gu | 2 |
| 기장 수영강변공원 ⚠️ | Geumjeong-gu | 2 |
| 안락 온천천시민공원 ⚠️ | Dongnae-gu | 2 |
| 명륜 온천천시민공원 ⚠️ | Dongnae-gu | 2 |
| 반송 수영강변공원 ⚠️ | Haeundae-gu | 2 |
| Bois de Yeongdo-gu (2) ⚠️ | Yeongdo-gu | 1 |
| Bois de Saha-gu (10) ⚠️ | Saha-gu | 1 |
| Bois de Yeongdo-gu (3) ⚠️ | Yeongdo-gu | 1 |
| Bois de Saha-gu (13) ⚠️ | Saha-gu | 1 |
| Bois de Busanjin-gu ⚠️ | Busanjin-gu | 1 |
| Bois de Gangseo-gu (3) ⚠️ | Gangseo-gu | 1 |
| 장미원 ⚠️ | Buk-gu | 1 |
| 수영사적공원 ⚠️ | Suyeong-gu | 1 |
| Parc de Yeongdo-gu (2) ⚠️ | Yeongdo-gu | 1 |
| Olympics Park ⚠️ | Haeundae-gu | 1 |
| Parc de Seo-gu ⚠️ | Seo-gu | 1 |
| Bois de Gijang-gun (13) ⚠️ | Gijang-gun | 1 |
| 명진근린공원 ⚠️ | Buk-gu | 1 |
| Bois de Gangseo-gu (15) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (17) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (20) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (22) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (23) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (24) ⚠️ | Gangseo-gu | 1 |
| Parc de Gangseo-gu (2) ⚠️ | Gangseo-gu | 1 |
| 토마빌리지 ⚠️ | Gangseo-gu | 1 |
| Parc de Gangseo-gu (4) ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (27) ⚠️ | Gangseo-gu | 1 |
| 송정공원 ⚠️ | Gangseo-gu | 1 |
| 보람공원 ⚠️ | Gangseo-gu | 1 |
| Bois de Gangseo-gu (32) ⚠️ | Gangseo-gu | 1 |
| Bois de Nam-gu (5) ⚠️ | Nam-gu | 1 |
| 아시아드 조각공원 ⚠️ | Dongnae-gu | 1 |
| 아미르공원 ⚠️ | Yeongdo-gu | 1 |
| 망미공원 ⚠️ | Suyeong-gu | 1 |
| 한빛공원 ⚠️ | Haeundae-gu | 1 |
| 수정공원 ⚠️ | Buk-gu | 1 |
| 부산진성공원 ⚠️ | Dong-gu | 1 |
| 잔디구장B ⚠️ | Buk-gu | 1 |
| 환경공원 ⚠️ | Nam-gu | 1 |
| 돌산공원 ⚠️ | Busanjin-gu | 1 |
| Forêt de Geumjeong-gu (9) ⚠️ | Geumjeong-gu | 1 |
| Parc de Geumjeong-gu (10) ⚠️ | Geumjeong-gu | 1 |
| 중앙공원 ⚠️ | Gijang-gun | 1 |
| 윗골공원 ⚠️ | Gijang-gun | 1 |
| 구목정공원 ⚠️ | Gijang-gun | 1 |
| 한밭공원 ⚠️ | Gijang-gun | 1 |
| 강변공원 ⚠️ | Gijang-gun | 1 |
| 물너울근린공원 ⚠️ | Gijang-gun | 1 |
| 나무누리근린공원 ⚠️ | Gijang-gun | 1 |
| 죽향공원 ⚠️ | Gijang-gun | 1 |
| 솔마루근린공원 ⚠️ | Gijang-gun | 1 |
| Forêt de Buk-gu ⚠️ | Buk-gu | 1 |
| Forêt de Buk-gu (2) ⚠️ | Buk-gu | 1 |
| 75square ⚠️ | Yeongdo-gu | 1 |
| Dongnae Cultural Center ⚠️ | Dongnae-gu | 1 |
| 복병산 공원 ⚠️ | Jung-gu | 1 |
| 송정 ⚠️ | Haeundae-gu | 1 |
| 증산공원 ⚠️ | Dong-gu | 1 |
| 키득키득파크 ⚠️ | Busanjin-gu | 1 |
| 수변 공원 ⚠️ | Suyeong-gu | 1 |
| 우암 도시숲 ⚠️ | Nam-gu | 1 |
| 부곡 온천천시민공원 ⚠️ | Dongnae-gu | 1 |
| 부산시 수목전시원 ⚠️ | Nam-gu | 1 |
| 평화공원 ⚠️ | Nam-gu | 1 |
| Bois de Gijang-gun (16) ⚠️ | Gijang-gun | 1 |
| 부흥공원 ⚠️ | Haeundae-gu | 1 |
| Bois de Geumjeong-gu (4) ⚠️ | Geumjeong-gu | 1 |
| 햇살공원 ⚠️ | Haeundae-gu | 1 |
| Bois de Haeundae-gu (11) ⚠️ | Haeundae-gu | 1 |
| Bois de Gijang-gun (17) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (32) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (38) ⚠️ | Gijang-gun | 1 |
| Parc de Gijang-gun (6) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (40) ⚠️ | Gijang-gun | 1 |
| Parc de Sasang-gu (2) ⚠️ | Sasang-gu | 1 |
| 버드나무숲 ⚠️ | Saha-gu | 1 |
| 야생조류 치료센터 ⚠️ | Saha-gu | 1 |
| Bois de Saha-gu (16) ⚠️ | Saha-gu | 1 |
| Forêt de Saha-gu (4) ⚠️ | Saha-gu | 1 |
| Bois de Saha-gu (20) ⚠️ | Saha-gu | 1 |
| UN Art Park ⚠️ | Nam-gu | 1 |
| 명장배수지상부체육공원 인라인스케이트장 ⚠️ | Haeundae-gu | 1 |
| 기장생활체육공원 ⚠️ | Gijang-gun | 1 |
| 동부근린공원 ⚠️ | Gijang-gun | 1 |
| Bois de Saha-gu (23) ⚠️ | Saha-gu | 1 |
| Forêt de Saha-gu (9) ⚠️ | Saha-gu | 1 |
| Parc de Gangseo-gu (12) ⚠️ | Gangseo-gu | 1 |
| Parc de Saha-gu (10) ⚠️ | Saha-gu | 1 |
| 무궁화 공원 ⚠️ | Saha-gu | 1 |
| 강변 환경공원 ⚠️ | Saha-gu | 1 |
| 쌈지공원 ⚠️ | Saha-gu | 1 |
| Parc de Saha-gu (13) ⚠️ | Saha-gu | 1 |
| 개금1배수지 체육공원 ⚠️ | Busanjin-gu | 1 |
| Parc de Busanjin-gu (9) ⚠️ | Busanjin-gu | 1 |
| Forêt de Saha-gu (17) ⚠️ | Saha-gu | 1 |
| 거님길 공원 뒤쪽 ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (44) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (45) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (51) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (60) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (63) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (64) ⚠️ | Gijang-gun | 1 |
| Bois de Geumjeong-gu (10) ⚠️ | Geumjeong-gu | 1 |
| Bois de Gijang-gun (70) ⚠️ | Gijang-gun | 1 |
| Forêt de Nam-gu (4) ⚠️ | Nam-gu | 1 |
| 새마을공원 ⚠️ | Gijang-gun | 1 |
| 월드컵기념등대공원 ⚠️ | Gijang-gun | 1 |
| Forêt de Gangseo-gu (10) ⚠️ | Gangseo-gu | 1 |
| Forêt de Gangseo-gu (15) ⚠️ | Gangseo-gu | 1 |
| Forêt de Gangseo-gu (21) ⚠️ | Gangseo-gu | 1 |
| Forêt de Gangseo-gu (23) ⚠️ | Gangseo-gu | 1 |
| 명지제1공원 ⚠️ | Gangseo-gu | 1 |
| Forêt de Gangseo-gu (43) ⚠️ | Gangseo-gu | 1 |
| 토곡근린공원 ⚠️ | Yeonje-gu | 1 |
| 동그라미 어린이 공원 ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (81) ⚠️ | Gijang-gun | 1 |
| Bois de Geumjeong-gu (14) ⚠️ | Geumjeong-gu | 1 |
| Bois de Geumjeong-gu (16) ⚠️ | Geumjeong-gu | 1 |
| Bois de Geumjeong-gu (17) ⚠️ | Geumjeong-gu | 1 |
| Bois de Gijang-gun (84) ⚠️ | Gijang-gun | 1 |
| Bois de Seo-gu (2) ⚠️ | Seo-gu | 1 |
| 괴정 오작교 체육공원 ⚠️ | Saha-gu | 1 |
| 물떼새공원 ⚠️ | Gangseo-gu | 1 |
| Parc de Gangseo-gu (25) ⚠️ | Gangseo-gu | 1 |
| Bois de Geumjeong-gu (18) ⚠️ | Geumjeong-gu | 1 |
| Bois de Dongnae-gu (3) ⚠️ | Dongnae-gu | 1 |
| Bois de Buk-gu (4) ⚠️ | Buk-gu | 1 |
| 그린레일 산책로 (2) ⚠️ | Haeundae-gu | 1 |
| Parc de Buk-gu (23) ⚠️ | Buk-gu | 1 |
| 교리근린공원 ⚠️ | Gijang-gun | 1 |
| 참그린길 (2) ⚠️ | Busanjin-gu | 1 |
| 참그린길 (3) ⚠️ | Busanjin-gu | 1 |
| 참그린길 (5) ⚠️ | Yeonje-gu | 1 |
| 참그린길 (7) ⚠️ | Yeonje-gu | 1 |
| Parc de Buk-gu (28) ⚠️ | Buk-gu | 1 |
| Bois de Gangseo-gu (48) ⚠️ | Gangseo-gu | 1 |
| Bois de Haeundae-gu (14) ⚠️ | Haeundae-gu | 1 |
| Bois de Gijang-gun (89) ⚠️ | Gijang-gun | 1 |
| 부산시청공원 ⚠️ | Yeonje-gu | 1 |
| 하늘 어린이공원 ⚠️ | Dongnae-gu | 1 |
| 반송공원 ⚠️ | Haeundae-gu | 1 |
| 구포생태공원 ⚠️ | Buk-gu | 1 |
| 국립달음산자연휴양림 ⚠️ | Gijang-gun | 1 |
| Yongho Star Light Park ⚠️ | Nam-gu | 1 |
| Bois de Nam-gu (33) ⚠️ | Nam-gu | 1 |
| Bois de Nam-gu (35) ⚠️ | Nam-gu | 1 |
| 해오라기공원 ⚠️ | Gangseo-gu | 1 |
| Bois de Suyeong-gu (19) ⚠️ | Suyeong-gu | 1 |
| 감고개공원 ⚠️ | Busanjin-gu | 1 |
| Parc de Gangseo-gu (32) ⚠️ | Gangseo-gu | 1 |
| Bois de Gijang-gun (107) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (111) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (113) ⚠️ | Gijang-gun | 1 |
| 중앙공원 (3) ⚠️ | Dong-gu | 1 |
| 921호 공원 ⚠️ | Haeundae-gu | 1 |
| Bois de Saha-gu (31) ⚠️ | Saha-gu | 1 |
| 연천공원 ⚠️ | Yeonje-gu | 1 |
| 송상현광장 ⚠️ | Busanjin-gu | 1 |
| 하단 유수지 주민 어울마당 ⚠️ | Saha-gu | 1 |
| Forêt de Gangseo-gu (65) ⚠️ | Gangseo-gu | 1 |
| Bois de Gijang-gun (132) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (145) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (150) ⚠️ | Gijang-gun | 1 |
| Bois de Gijang-gun (154) ⚠️ | Gijang-gun | 1 |
| Bois de Busanjin-gu (11) ⚠️ | Busanjin-gu | 1 |
| 연산 온천천시민공원 ⚠️ | Yeonje-gu | 1 |
| 해운대 수영강변공원 ⚠️ | Haeundae-gu | 1 |
| Bois de Nam-gu (50) ⚠️ | Nam-gu | 1 |
| Bois de Gijang-gun (160) ⚠️ | Gijang-gun | 1 |
| Bois de Jung-gu ⚠️ | Jung-gu | 1 |
| 오산공원 ⚠️ | Haeundae-gu | 1 |

781 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1142 parc(s) hors de la fenêtre 10–125 cellules (1125 trop petit(s), 17 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 239 |
| military | 238 |
| prison | 4 |
| **Total déclaré** | **481** |
| dont dans une zone de ce territoire | 408 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Gangseo-gu | 240 |
| Haeundae-gu | 86 |
| Nam-gu | 32 |
| Gijang-gun | 23 |
| Yeongdo-gu | 10 |
| Dong-gu | 9 |
| Seo-gu | 3 |
| Sasang-gu | 3 |
| Geumjeong-gu | 2 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
