# Séoul

Pack `kr-seoul` · version 1.1.0 · grille 200 m · Corée du Sud › Séoul et Gyeonggi

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 22 861 |
| dont restreintes (aéroport, militaire, prison) | 504 |
| dont sans chemin (aucune voie à moins de 60 m) | 35 |
| dont en forêt, sans chemin non plus | 465 |
| dont traversées par un cours d'eau, sans chemin non plus | 2 |
| Cellules retirées par le masque d'eau | 1 285 |
| Villes | 25 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 3 798 |
| Repères pratiques | 61 861 |
| Lignes de transport en commun | 488 |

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

## Villes (25)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Seocho-gu | 1 860 | 48 | 1 812 | 68 | **1 744** | 1 (0 %) | 269 |
| Gangseo-gu | 1 655 | 133 | 1 522 | 220 | **1 302** |  | 169 |
| Gangnam-gu | 1 604 | 124 | 1 480 | 0 | **1 480** | 1 (0 %) | 195 |
| Nowon-gu | 1 424 | 14 | 1 410 | 41 | **1 369** | 15 (1 %) | 170 |
| Songpa-gu | 1 348 | 151 | 1 197 | 3 | **1 194** |  | 228 |
| Gwanak-gu | 1 191 | 1 | 1 190 | 37 | **1 153** |  | 141 |
| Eunpyeong-gu | 1 189 | 3 | 1 186 | 9 | **1 177** |  | 121 |
| Seongbuk-gu | 985 | 6 | 979 | 0 | **979** |  | 193 |
| Jongno-gu | 960 | 1 | 959 | 13 | **946** |  | 299 |
| Gangbuk-gu | 950 | 2 | 948 | 0 | **948** |  | 24 |
| Gangdong-gu | 977 | 76 | 901 | 0 | **901** | 1 (0 %) | 133 |
| Dobong-gu | 825 | 2 | 823 | 0 | **823** |  | 80 |
| Guro-gu | 809 | 14 | 795 | 5 | **790** | 2 (0 %) | 93 |
| Mapo-gu | 954 | 176 | 778 | 0 | **778** |  | 175 |
| Yeongdeungpo-gu | 967 | 194 | 773 | 0 | **773** | 4 (1 %) | 108 |
| Jungnang-gu | 727 | 4 | 723 | 1 | **722** |  | 85 |
| Yongsan-gu | 866 | 144 | 722 | 99 | **623** | 11 (2 %) | 119 |
| Seodaemun-gu | 704 | 3 | 701 | 0 | **701** |  | 317 |
| Yangcheon-gu | 692 | 6 | 686 | 4 | **682** |  | 111 |
| Dongjak-gu | 664 | 22 | 642 | 0 | **642** |  | 133 |
| Gwangjin-gu | 677 | 74 | 603 | 0 | **603** |  | 89 |
| Seongdong-gu | 637 | 69 | 568 | 0 | **568** |  | 146 |
| Dongdaemun-gu | 573 | 10 | 563 | 0 | **563** |  | 107 |
| Geumcheon-gu | 511 | 6 | 505 | 4 | **501** |  | 89 |
| Jung-gu | 399 | 2 | 397 | 0 | **397** |  | 194 |

## Parcs (3798)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Gangbuk-gu (7) ⚠️ | Gangbuk-gu | 1 072 |
| Bois de Gwanak-gu (25) ⚠️ | Gwanak-gu | 575 |
| Bois de Dobong-gu (5) ⚠️ | Dobong-gu | 410 |
| Bois de Nowon-gu (36) ⚠️ | Nowon-gu | 263 |
| Bois de Gangnam-gu (19) ⚠️ | Gangnam-gu | 216 |
| 불암산 (2) ⚠️ | Nowon-gu | 198 |
| Bois de Jongno-gu (172) ⚠️ | Jongno-gu | 195 |
| Bois de Jungnang-gu (11) ⚠️ | Jungnang-gu | 177 |
| Bois de Seocho-gu (48) ⚠️ | Seocho-gu | 167 |
| 우면산 ⚠️ | Seocho-gu | 162 |
| Bois de Seocho-gu (49) ⚠️ | Seocho-gu | 136 |
| Namsan Park | Yongsan-gu | 90 |
| Bois de Jongno-gu (174) | Jongno-gu | 82 |
| Bois de Seodaemun-gu (120) | Seodaemun-gu | 76 |
| 봉산 | Eunpyeong-gu | 59 |
| Yeouido Hangang Park | Yeongdeungpo-gu | 56 |
| Olympic Park | Songpa-gu | 55 |
| Bois de Nowon-gu (34) | Nowon-gu | 52 |
| 안양천 체육 생태공원 | Yeongdeungpo-gu | 49 |
| 개화산공원 | Gangseo-gu | 49 |
| Bois de Seodaemun-gu | Seodaemun-gu | 48 |
| Bois de Eunpyeong-gu (23) | Eunpyeong-gu | 45 |
| Bois de Eunpyeong-gu (2) | Eunpyeong-gu | 44 |
| Bois de Eunpyeong-gu | Eunpyeong-gu | 43 |
| Parc de Gangseo-gu (37) | Gangseo-gu | 39 |
| Noeul Park | Mapo-gu | 36 |
| Bois de Guro-gu | Guro-gu | 35 |
| 봉화산 | Jungnang-gu | 34 |
| Bois de Nowon-gu (35) | Nowon-gu | 33 |
| Bois de Seongbuk-gu (61) | Seongbuk-gu | 33 |
| Seoul Children's Grand Park | Gwangjin-gu | 30 |
| Bois de Guro-gu (27) | Guro-gu | 30 |
| Bois de Gwanak-gu (27) | Gwanak-gu | 30 |
| Bois de Guro-gu (2) | Guro-gu | 29 |
| Haneul Park | Mapo-gu | 28 |
| Forêt de Dongjak-gu | Dongjak-gu | 27 |
| Nanji Hangang Park | Mapo-gu | 26 |
| Seoul Forest | Seongdong-gu | 26 |
| Yeouido Saetgang Ecological Park | Yeongdeungpo-gu | 23 |
| World Cup Park | Mapo-gu | 23 |
| Cheongnyongsan Mountain | Gwanak-gu | 22 |
| Jamwon Hangang Park | Gangnam-gu | 22 |
| 광나루한강공원 | Songpa-gu | 20 |
| Bois de Mapo-gu (45) | Mapo-gu | 20 |
| Bois de Yangcheon-gu (3) | Yangcheon-gu | 19 |
| Forêt de Gangbuk-gu | Gangbuk-gu | 18 |
| Kkachisan Park | Dongjak-gu | 18 |
| Hyeonchungwon Forest (2) | Dongjak-gu | 17 |
| Banpo Hangang Park | Seocho-gu | 17 |
| Bois de Seongbuk-gu (2) | Seongbuk-gu | 17 |
| Maebongsan | Yongsan-gu | 17 |
| Jamsil Hanriver park | Songpa-gu | 17 |
| Bois de Guro-gu (23) | Guro-gu | 17 |
| 충숙근린공원 | Nowon-gu | 16 |
| Bois de Jung-gu (19) | Jung-gu | 16 |
| Myeongil Neighborhood Park (2) | Gangdong-gu | 16 |
| Bois de Gangdong-gu (19) | Gangdong-gu | 16 |
| Bois de Gangseo-gu (14) | Gangseo-gu | 16 |
| Bois de Nowon-gu (41) | Nowon-gu | 16 |
| Bois de Seongbuk-gu | Seongbuk-gu | 15 |
| Ichon Hangang Park | Yongsan-gu | 15 |
| Bois de Gangnam-gu (4) | Gangnam-gu | 15 |
| 말죽거리공원 | Seocho-gu | 15 |
| 쌍문근린공원 | Dobong-gu | 15 |
| Bois de Jongno-gu (173) | Jongno-gu | 15 |
| Bois de Gwanak-gu (26) | Gwanak-gu | 15 |
| Ttukseom Hangang Park | Gwangjin-gu | 14 |
| Gyenam Neighbourhood Park | Yangcheon-gu | 14 |
| Boramae Park | Dongjak-gu | 14 |
| Seoripul Park (2) | Seocho-gu | 14 |
| Bois de Gangdong-gu | Gangdong-gu | 14 |
| Bois de Gangseo-gu (13) | Gangseo-gu | 14 |
| Yongsan Children's Garden | Yongsan-gu | 14 |
| 도곡근린공원 | Gangnam-gu | 13 |
| 일자산해맞이공원 | Gangdong-gu | 13 |
| Bois de Gwanak-gu (15) | Gwanak-gu | 13 |
| Forêt de Seongdong-gu (46) | Seongdong-gu | 13 |
| Bois de Gangdong-gu (17) | Gangdong-gu | 13 |
| Bois de Gangnam-gu (21) | Gangnam-gu | 13 |
| Bois de Guro-gu (28) | Yangcheon-gu | 13 |
| Bois de Guro-gu (29) | Guro-gu | 13 |
| Gyenam Neighbourhood Park 1 | Yangcheon-gu | 12 |
| Myeongil Neighborhood Park | Gangdong-gu | 12 |
| 세곡공원 | Gangnam-gu | 12 |
| Bois de Dongdaemun-gu (13) | Dongdaemun-gu | 12 |
| Bois de Gangdong-gu (5) | Gangdong-gu | 12 |
| Bois de Seocho-gu (35) | Seocho-gu | 12 |
| Bois de Seocho-gu (46) | Seocho-gu | 12 |
| Bois de Gangdong-gu (18) | Gangdong-gu | 12 |
| Bois de Yangcheon-gu (14) | Yangcheon-gu | 12 |
| Hyeonchungwon Forest | Dongjak-gu | 11 |
| 영축산근린공원 | Nowon-gu | 11 |
| Bois de Jungnang-gu | Jungnang-gu | 11 |
| Bois de Gangbuk-gu (4) | Gangbuk-gu | 11 |
| Pyeonghwa Park | Mapo-gu | 11 |
| Bois de Seocho-gu (45) | Seocho-gu | 11 |
| 강동아름숲 | Gangdong-gu | 10 |
| Yanghwa Hangang Park | Yeongdeungpo-gu | 10 |
| 암사생태공원 | Gangdong-gu | 10 |
| Bois de Yangcheon-gu (10) | Yangcheon-gu | 10 |
| Bois de Seodaemun-gu (3) ⚠️ | Seodaemun-gu | 9 |
| Yangjae Citizen's Forest ⚠️ | Seocho-gu | 9 |
| 길동공원 ⚠️ | Gangdong-gu | 9 |
| Yeouido Park ⚠️ | Yeongdeungpo-gu | 9 |
| Seonjeongneung ⚠️ | Gangnam-gu | 9 |
| Bois de Gangnam-gu (20) ⚠️ | Gangnam-gu | 9 |
| Ogeum Park ⚠️ | Songpa-gu | 8 |
| Seoripul Park ⚠️ | Seocho-gu | 8 |
| Bois de Gangbuk-gu ⚠️ | Gangbuk-gu | 8 |
| Bois de Seocho-gu (3) ⚠️ | Seocho-gu | 8 |
| 달터공원 ⚠️ | Gangnam-gu | 8 |
| Bois de Seocho-gu (12) ⚠️ | Seocho-gu | 8 |
| 서남물재생센터공원 ⚠️ | Gangseo-gu | 8 |
| 게내수변공원 ⚠️ | Gangdong-gu | 8 |
| Nanjicheon Park ⚠️ | Mapo-gu | 8 |
| Bois de Gangnam-gu (17) ⚠️ | Gangnam-gu | 8 |
| Bois de Jungnang-gu (10) ⚠️ | Jungnang-gu | 8 |
| 상암근린공원 ⚠️ | Mapo-gu | 8 |
| Bois de Yangcheon-gu (13) ⚠️ | Yangcheon-gu | 8 |
| 불암산 ⚠️ | Nowon-gu | 7 |
| Bois de Seocho-gu (15) ⚠️ | Seocho-gu | 7 |
| 우장산 (2) ⚠️ | Gangseo-gu | 7 |
| Bois de Seongbuk-gu (3) ⚠️ | Seongbuk-gu | 7 |
| 용마공원 ⚠️ | Jungnang-gu | 7 |
| 위례호수공원 ⚠️ | Songpa-gu | 7 |
| Doksan Nature Park ⚠️ | Geumcheon-gu | 7 |
| 매봉산공원 ⚠️ | Yongsan-gu | 7 |
| Bois de Yangcheon-gu ⚠️ | Yangcheon-gu | 6 |
| West Seoul Lake Park ⚠️ | Yangcheon-gu | 6 |
| 향림근린공원 ⚠️ | Eunpyeong-gu | 6 |
| Mangwon Hangang Park ⚠️ | Mapo-gu | 6 |
| 오동공원 ⚠️ | Seongbuk-gu | 6 |
| 대모산 ⚠️ | Gangnam-gu | 6 |
| Jungang Camping Forest ⚠️ | Jungnang-gu | 6 |
| Bois de Mapo-gu (18) ⚠️ | Mapo-gu | 6 |
| 천마공원 ⚠️ | Songpa-gu | 6 |
| Yongsan Family Park ⚠️ | Yongsan-gu | 6 |
| Bois de Gangdong-gu (6) ⚠️ | Gangdong-gu | 6 |
| Parc de Jongno-gu (29) ⚠️ | Jongno-gu | 6 |
| Seonyudo Park ⚠️ | Yeongdeungpo-gu | 6 |
| 응봉산공원 ⚠️ | Seongdong-gu | 6 |
| Songpa Naru Park ⚠️ | Songpa-gu | 5 |
| Janggunbong Neighborhood Park ⚠️ | Gwanak-gu | 5 |
| Bois de Seocho-gu ⚠️ | Seocho-gu | 5 |
| Hyochang Park ⚠️ | Yongsan-gu | 5 |
| Bois de Seodaemun-gu (2) ⚠️ | Seodaemun-gu | 5 |
| Dalteo Park ⚠️ | Gangnam-gu | 5 |
| Gocheok Neighborhood Park ⚠️ | Guro-gu | 5 |
| Parc de Gangnam-gu (3) ⚠️ | Gangnam-gu | 5 |
| Forêt de Dongdaemun-gu (16) ⚠️ | Dongdaemun-gu | 5 |
| Bois de Geumcheon-gu (2) ⚠️ | Geumcheon-gu | 5 |
| Bois de Geumcheon-gu (3) ⚠️ | Geumcheon-gu | 5 |
| Amsa-dong Prehistoric Settlement Site ⚠️ | Gangdong-gu | 5 |
| Bois de Gangdong-gu (3) ⚠️ | Gangdong-gu | 5 |
| 우장산 ⚠️ | Gangseo-gu | 5 |
| Bois de Gangbuk-gu (6) ⚠️ | Gangbuk-gu | 5 |
| 봉화산근린공원 ⚠️ | Jungnang-gu | 5 |
| Parc de Nowon-gu (48) ⚠️ | Nowon-gu | 5 |
| Bois de Dongjak-gu (16) ⚠️ | Gwanak-gu | 5 |
| 솔뜨락공원 ⚠️ | Gangdong-gu | 5 |
| 장지공원 ⚠️ | Songpa-gu | 5 |
| Bois de Seongdong-gu (19) ⚠️ | Seongdong-gu | 5 |
| 불광근린공원 ⚠️ | Eunpyeong-gu | 5 |
| 수명산 ⚠️ | Gangseo-gu | 5 |
| Forêt de Seodaemun-gu (69) ⚠️ | Seodaemun-gu | 5 |
| Seoul Fortress Naksan Mountain Park ⚠️ | Jongno-gu | 5 |
| Yongmasan ⚠️ | Dongjak-gu | 5 |
| 고구동산 ⚠️ | Dongjak-gu | 5 |
| 신사근린공원 ⚠️ | Eunpyeong-gu | 4 |
| Bois de Eunpyeong-gu (4) ⚠️ | Eunpyeong-gu | 4 |
| Noryangjin Neighbourhood Park ⚠️ | Dongjak-gu | 4 |
| Gungsan Park ⚠️ | Gangseo-gu | 4 |
| Heonilleung ⚠️ | Seocho-gu | 4 |
| Seocho Culture & Art Park ⚠️ | Seocho-gu | 4 |
| Yongma Waterfall Park ⚠️ | Jungnang-gu | 4 |
| Bois de Seocho-gu (9) ⚠️ | Seocho-gu | 4 |
| Bois de Gwanak-gu (13) ⚠️ | Gwanak-gu | 4 |
| Forêt de Seodaemun-gu ⚠️ | Seodaemun-gu | 4 |
| Bois de Gangseo-gu (2) ⚠️ | Gangseo-gu | 4 |
| Dream Forest Park ⚠️ | Gangbuk-gu | 4 |
| Bois de Jung-gu (18) ⚠️ | Jung-gu | 4 |
| Bois de Gangdong-gu (4) ⚠️ | Gangdong-gu | 4 |
| Parc de Geumcheon-gu (19) ⚠️ | Geumcheon-gu | 4 |
| 고덕 수변생태공원 ⚠️ | Gangdong-gu | 4 |
| Bois de Jungnang-gu (4) ⚠️ | Jungnang-gu | 4 |
| Parc de Gangnam-gu (70) ⚠️ | Gangnam-gu | 4 |
| Parc de Seocho-gu (76) ⚠️ | Seocho-gu | 4 |
| Bois de Seocho-gu (47) ⚠️ | Seocho-gu | 4 |
| Eungbong Mountain Park ⚠️ | Seongdong-gu | 4 |
| Asia Park ⚠️ | Songpa-gu | 3 |
| 와우산 ⚠️ | Dongjak-gu | 3 |
| Wau Neighborhood Park ⚠️ | Mapo-gu | 3 |
| 안산도시자연공원 ⚠️ | Seodaemun-gu | 3 |
| Forêt de Seongdong-gu (23) ⚠️ | Seongdong-gu | 3 |
| Bois de Yangcheon-gu (5) ⚠️ | Yangcheon-gu | 3 |
| Bois de Songpa-gu ⚠️ | Songpa-gu | 3 |
| Dorimcheon ⚠️ | Yeongdeungpo-gu | 3 |
| Bois de Mapo-gu ⚠️ | Mapo-gu | 3 |
| Bois de Mapo-gu (2) ⚠️ | Mapo-gu | 3 |
| Bois de Seongdong-gu ⚠️ | Seongdong-gu | 3 |
| 마들근린공원 ⚠️ | Nowon-gu | 3 |
| 대현산 배수지공원 ⚠️ | Seongdong-gu | 3 |
| 아차산배수지공원 ⚠️ | Gwangjin-gu | 3 |
| Cheongdam Park ⚠️ | Gangnam-gu | 3 |
| Bois de Gangseo-gu (3) ⚠️ | Gangseo-gu | 3 |
| 푸른수목원 ⚠️ | Guro-gu | 3 |
| 산책로 ⚠️ | Geumcheon-gu | 3 |
| 초안산근린공원 ⚠️ | Dobong-gu | 3 |
| 초안산생태공원 ⚠️ | Dobong-gu | 3 |
| 마들근린공원 (2) ⚠️ | Nowon-gu | 3 |
| 율현공원 ⚠️ | Gangnam-gu | 3 |
| Bois de Jung-gu (14) ⚠️ | Jung-gu | 3 |
| Bois de Jung-gu (17) ⚠️ | Jung-gu | 3 |
| 삼청공원 ⚠️ | Jongno-gu | 3 |
| Bois de Gwangjin-gu (40) ⚠️ | Gwangjin-gu | 3 |
| 일자산허브천문공원 ⚠️ | Gangdong-gu | 3 |
| Seongsan Mountain ⚠️ | Mapo-gu | 3 |
| Oil Reservoir Culture Park ⚠️ | Mapo-gu | 3 |
| Maebongsan Mountain ⚠️ | Mapo-gu | 3 |
| 경희궁공원 ⚠️ | Jongno-gu | 3 |
| Parc de Guro-gu (19) ⚠️ | Guro-gu | 3 |
| Forêt de Songpa-gu (9) ⚠️ | Songpa-gu | 3 |
| Bois de Dongjak-gu (15) ⚠️ | Dongjak-gu | 3 |
| 벌말근린공원 ⚠️ | Gangdong-gu | 3 |
| Parc de Seocho-gu (28) ⚠️ | Seocho-gu | 3 |
| Yongsan Park ⚠️ | Yongsan-gu | 3 |
| Yeomchang Park ⚠️ | Gangseo-gu | 3 |
| Parc de Gangnam-gu (45) ⚠️ | Gangnam-gu | 3 |
| 경춘숲공원 ⚠️ | Nowon-gu | 3 |
| 공암나루근린공원 ⚠️ | Gangseo-gu | 3 |
| Bois de Gangdong-gu (10) ⚠️ | Gangdong-gu | 3 |
| Bois de Gangdong-gu (13) ⚠️ | Gangdong-gu | 3 |
| 강빛숲공원 ⚠️ | Gangdong-gu | 3 |
| Bois de Gangdong-gu (16) ⚠️ | Gangdong-gu | 3 |
| Bois de Jungnang-gu (9) ⚠️ | Jungnang-gu | 3 |
| Bois de Seongbuk-gu (59) ⚠️ | Seongbuk-gu | 3 |
| Bois de Guro-gu (24) ⚠️ | Guro-gu | 3 |
| Namsangol Park ⚠️ | Jung-gu | 3 |
| Bois de Yangcheon-gu (12) ⚠️ | Yangcheon-gu | 3 |
| Gyeongui Line Forest Park ⚠️ | Mapo-gu | 3 |
| Bois de Nowon-gu (40) ⚠️ | Nowon-gu | 3 |
| 서울장미공원 ⚠️ | Jungnang-gu | 3 |
| Seodaemun Independence Park ⚠️ | Seodaemun-gu | 3 |
| Dongdaemun History & Culture Park ⚠️ | Jung-gu | 3 |
| 대현산공원 ⚠️ | Seongdong-gu | 3 |
| Cheonggyecheon Stream Park ⚠️ | Jung-gu | 3 |
| Seorae Island ⚠️ | Seocho-gu | 2 |
| Seokchon-dong Ancient Tombs ⚠️ | Songpa-gu | 2 |
| Bangidong Baekje tombs ⚠️ | Songpa-gu | 2 |
| 문정 근린공원 ⚠️ | Songpa-gu | 2 |
| Sajik Park ⚠️ | Jongno-gu | 2 |
| Naksan park ⚠️ | Jongno-gu | 2 |
| Beodeulgol ⚠️ | Gwanak-gu | 2 |
| Bois de Gwangjin-gu ⚠️ | Gwangjin-gu | 2 |
| Bois de Gwangjin-gu (6) ⚠️ | Gwangjin-gu | 2 |
| Bois de Eunpyeong-gu (3) ⚠️ | Eunpyeong-gu | 2 |
| 방화근린공원 ⚠️ | Gangseo-gu | 2 |
| Yeongdeungpo Park ⚠️ | Yeongdeungpo-gu | 2 |
| Boramae Bukdongsan ⚠️ | Dongjak-gu | 2 |
| Bois de Dongjak-gu (2) ⚠️ | Dongjak-gu | 2 |
| 노들나루공원 ⚠️ | Dongjak-gu | 2 |
| Seoul Iris Garden (Seoul Botanical Garden) ⚠️ | Dobong-gu | 2 |
| Forêt de Seocho-gu ⚠️ | Seocho-gu | 2 |
| 마루공원 ⚠️ | Gangnam-gu | 2 |
| 갈말근린공원 ⚠️ | Nowon-gu | 2 |
| 양재근린공원 ⚠️ | Seocho-gu | 2 |
| Bois de Jungnang-gu (2) ⚠️ | Jungnang-gu | 2 |
| 홍릉근린공원 ⚠️ | Dongdaemun-gu | 2 |
| Bois de Dobong-gu ⚠️ | Dobong-gu | 2 |
| Bois de Dobong-gu (2) ⚠️ | Dobong-gu | 2 |
| Junggye neighborhood park ⚠️ | Nowon-gu | 2 |
| Bois de Gangbuk-gu (3) ⚠️ | Gangbuk-gu | 2 |
| Forêt de Gwanak-gu (6) ⚠️ | Gwanak-gu | 2 |
| Bois de Geumcheon-gu ⚠️ | Geumcheon-gu | 2 |
| Yongdu Neighbourhood Park ⚠️ | Dongdaemun-gu | 2 |
| 서일대뒷산공원 ⚠️ | Jungnang-gu | 2 |
| Dogumeori Park ⚠️ | Seocho-gu | 2 |
| Bois de Gangdong-gu (2) ⚠️ | Gangdong-gu | 2 |
| 동명근린공원 (2) ⚠️ | Gangdong-gu | 2 |
| Bois de Jongno-gu (2) ⚠️ | Jongno-gu | 2 |
| Yeolrin Songhyeon Green Plaza ⚠️ | Jongno-gu | 2 |
| Forêt de Gwanak-gu (8) ⚠️ | Gwanak-gu | 2 |
| Bois de Gangnam-gu (8) ⚠️ | Gangnam-gu | 2 |
| 샛터근린공원 ⚠️ | Mapo-gu | 2 |
| Bois de Yangcheon-gu (6) ⚠️ | Yangcheon-gu | 2 |
| Parc de Gangseo-gu (12) ⚠️ | Gangseo-gu | 2 |
| 스카이파크 ⚠️ | Gangseo-gu | 2 |
| Parc de Gangdong-gu (6) ⚠️ | Gangdong-gu | 2 |
| 우장산근린공원 ⚠️ | Gangseo-gu | 2 |
| Parc de Nowon-gu (9) ⚠️ | Nowon-gu | 2 |
| 부리근린공원 ⚠️ | Songpa-gu | 2 |
| Bois de Gangbuk-gu (5) ⚠️ | Gangbuk-gu | 2 |
| 기자촌1구역근린공원 ⚠️ | Eunpyeong-gu | 2 |
| 기자촌2구역근린공원 ⚠️ | Eunpyeong-gu | 2 |
| Forêt de Seodaemun-gu (2) ⚠️ | Seodaemun-gu | 2 |
| Forêt de Gwangjin-gu (4) ⚠️ | Gwangjin-gu | 2 |
| Parc de Songpa-gu (21) ⚠️ | Songpa-gu | 2 |
| Waryong Park ⚠️ | Jongno-gu | 2 |
| Yulhyeon Park ⚠️ | Gangnam-gu | 2 |
| Parc de Dongjak-gu (8) ⚠️ | Dongjak-gu | 2 |
| Bois de Yongsan-gu ⚠️ | Yongsan-gu | 2 |
| Bois de Jung-gu (15) ⚠️ | Jung-gu | 2 |
| Bois de Jung-gu (21) ⚠️ | Jung-gu | 2 |
| Bois de Jung-gu (22) ⚠️ | Jung-gu | 2 |
| Bois de Gwangjin-gu (37) ⚠️ | Gwangjin-gu | 2 |
| Bois de Gwangjin-gu (46) ⚠️ | Gwangjin-gu | 2 |
| Ilwon Ecopark ⚠️ | Gangnam-gu | 2 |
| 양재천 근린공원 ⚠️ | Seocho-gu | 2 |
| 길동생태공원 ⚠️ | Gangdong-gu | 2 |
| Urban Agriculture Park ⚠️ | Gangdong-gu | 2 |
| 마곡중앙광장 ⚠️ | Gangseo-gu | 2 |
| Bois de Seodaemun-gu (19) ⚠️ | Seodaemun-gu | 2 |
| 중랑천(이문동 방면) 체육공원 ⚠️ | Dongdaemun-gu | 2 |
| Bois de Dongjak-gu (12) ⚠️ | Dongjak-gu | 2 |
| Bois de Seongbuk-gu (6) ⚠️ | Seongbuk-gu | 2 |
| 봉수대 공원 ⚠️ | Jungnang-gu | 2 |
| 능골근린공원 ⚠️ | Gangdong-gu | 2 |
| Parc de Jung-gu (11) ⚠️ | Jung-gu | 2 |
| 도림천 체육공원-신림지구 ⚠️ | Gwanak-gu | 2 |
| Bois de Jongno-gu (80) ⚠️ | Jongno-gu | 2 |
| Parc de Geumcheon-gu (18) ⚠️ | Geumcheon-gu | 2 |
| Bois de Jongno-gu (88) ⚠️ | Jongno-gu | 2 |
| Parc de Seongdong-gu (26) ⚠️ | Seongdong-gu | 2 |
| Amsa Historical Park ⚠️ | Gangdong-gu | 2 |
| 잠실 생태화공원 ⚠️ | Songpa-gu | 2 |
| 다락원 체육공원 ⚠️ | Dobong-gu | 2 |
| Bois de Seocho-gu (20) ⚠️ | Seocho-gu | 2 |
| Bois de Seocho-gu (23) ⚠️ | Seocho-gu | 2 |
| 위례호수공원 치유공원 ⚠️ | Songpa-gu | 2 |
| Bois de Gwangjin-gu (49) ⚠️ | Gwangjin-gu | 2 |
| Bois de Gangdong-gu (9) ⚠️ | Gangdong-gu | 2 |
| 양평유수지생태공원 ⚠️ | Yeongdeungpo-gu | 2 |
| Sillim Neighborhood Park ⚠️ | Gwanak-gu | 2 |
| Bois de Seocho-gu (27) ⚠️ | Seocho-gu | 2 |
| Bois de Jongno-gu (106) ⚠️ | Jongno-gu | 2 |
| Haenuri Sports Park ⚠️ | Yangcheon-gu | 2 |
| Bois de Gangnam-gu (14) ⚠️ | Gangnam-gu | 2 |
| Parc de Gwanak-gu (41) ⚠️ | Gwanak-gu | 2 |
| Bois de Jung-gu (57) ⚠️ | Jung-gu | 2 |
| Bois de Seongdong-gu (20) ⚠️ | Seongdong-gu | 2 |
| Forêt de Eunpyeong-gu (11) ⚠️ | Eunpyeong-gu | 2 |
| Bois de Seongbuk-gu (38) ⚠️ | Seongbuk-gu | 2 |
| Bois de Seongbuk-gu (55) ⚠️ | Seongbuk-gu | 2 |
| Bois de Guro-gu (25) ⚠️ | Guro-gu | 2 |
| Bois de Yangcheon-gu (11) ⚠️ | Yangcheon-gu | 2 |
| Bois de Nowon-gu (37) ⚠️ | Nowon-gu | 2 |
| Parc de Jongno-gu (30) ⚠️ | Jongno-gu | 2 |
| 널문공원 ⚠️ | Songpa-gu | 2 |
| Bois de Nowon-gu (42) ⚠️ | Nowon-gu | 2 |
| 간데메공원 ⚠️ | Dongdaemun-gu | 1 |
| Paris Park ⚠️ | Yangcheon-gu | 1 |
| Bois de Dongjak-gu ⚠️ | Dongjak-gu | 1 |
| Seongnae Flood Reservoir Sports Park ⚠️ | Songpa-gu | 1 |
| 돌마리 어린이공원 ⚠️ | Songpa-gu | 1 |
| 아름 어린이공원 ⚠️ | Songpa-gu | 1 |
| 곰말 어린이공원 ⚠️ | Songpa-gu | 1 |
| 솥밭 어린이공원 ⚠️ | Songpa-gu | 1 |
| 가락근린공원 ⚠️ | Songpa-gu | 1 |
| 웃말공원 ⚠️ | Songpa-gu | 1 |
| Geulsaem Park ⚠️ | Songpa-gu | 1 |
| 건너말공원 ⚠️ | Songpa-gu | 1 |
| 훼밀리 근린공원 ⚠️ | Songpa-gu | 1 |
| 연화 근린공원 ⚠️ | Songpa-gu | 1 |
| 한샘어린이공원 ⚠️ | Songpa-gu | 1 |
| 두댐이공원 ⚠️ | Songpa-gu | 1 |
| Guro Geori Park ⚠️ | Guro-gu | 1 |
| Dosan Park ⚠️ | Gangnam-gu | 1 |
| Ankara Park ⚠️ | Yeongdeungpo-gu | 1 |
| Sejonggno Park ⚠️ | Jongno-gu | 1 |
| 손기정체육공원 ⚠️ | Jung-gu | 1 |
| 만리 배수지 공원 ⚠️ | Mapo-gu | 1 |
| 녹번동 근린공원 ⚠️ | Eunpyeong-gu | 1 |
| 은평구 자연학습장 ⚠️ | Eunpyeong-gu | 1 |
| 북한산생태공원 ⚠️ | Eunpyeong-gu | 1 |
| Bois de Jongno-gu ⚠️ | Jongno-gu | 1 |
| Marronnier Park ⚠️ | Jongno-gu | 1 |
| Forêt de Dongdaemun-gu (4) ⚠️ | Dongdaemun-gu | 1 |
| Forêt de Jongno-gu ⚠️ | Jongno-gu | 1 |
| Nohae neighborhood park ⚠️ | Nowon-gu | 1 |
| 빡빡산 ⚠️ | Guro-gu | 1 |
| Bois de Guro-gu (3) ⚠️ | Guro-gu | 1 |
| Parc de Guro-gu ⚠️ | Guro-gu | 1 |
| Parc de Gwanak-gu (2) ⚠️ | Gwanak-gu | 1 |
| 까치산 근린공원 ⚠️ | Gangseo-gu | 1 |
| Bois de Guro-gu (4) ⚠️ | Guro-gu | 1 |
| Bois de Guro-gu (5) ⚠️ | Guro-gu | 1 |
| Bois de Gwangjin-gu (3) ⚠️ | Gwangjin-gu | 1 |
| Bois de Gwangjin-gu (7) ⚠️ | Gwangjin-gu | 1 |
| 구산근린공원 ⚠️ | Eunpyeong-gu | 1 |
| Bois de Gangbuk-gu (2) ⚠️ | Gangbuk-gu | 1 |
| Sinteuri Park ⚠️ | Yangcheon-gu | 1 |
| Omok Park ⚠️ | Yangcheon-gu | 1 |
| 꿈동산어린이공원 ⚠️ | Dongjak-gu | 1 |
| Bond-dong Children park ⚠️ | Dongjak-gu | 1 |
| Yongbongjeong Neighborhood park ⚠️ | Dongjak-gu | 1 |
| Sayuksin Park ⚠️ | Dongjak-gu | 1 |
| Bois de Dongjak-gu (3) ⚠️ | Dongjak-gu | 1 |
| Forêt de Gwanak-gu (3) ⚠️ | Gwanak-gu | 1 |
| Parc de Dongjak-gu ⚠️ | Dongjak-gu | 1 |
| 백로어린이공원 ⚠️ | Dongjak-gu | 1 |
| Parc de Mapo-gu (2) ⚠️ | Mapo-gu | 1 |
| Bois de Eunpyeong-gu (5) ⚠️ | Eunpyeong-gu | 1 |
| Forêt de Songpa-gu ⚠️ | Songpa-gu | 1 |
| 배꽃근린공원 ⚠️ | Gangnam-gu | 1 |
| Bois de Dongdaemun-gu (5) ⚠️ | Dongdaemun-gu | 1 |
| Bois de Gangnam-gu ⚠️ | Gangnam-gu | 1 |
| 대헌문화공원 ⚠️ | Seodaemun-gu | 1 |
| 신사근린공원 (2) ⚠️ | Gangnam-gu | 1 |
| Parc de Gangnam-gu ⚠️ | Gangnam-gu | 1 |
| 바우뫼공원 ⚠️ | Seocho-gu | 1 |
| Parc de Seocho-gu (2) ⚠️ | Seocho-gu | 1 |
| 늘벗공원 ⚠️ | Gangnam-gu | 1 |
| Parc de Gangnam-gu (2) ⚠️ | Gangnam-gu | 1 |
| Forêt de Dongdaemun-gu (17) ⚠️ | Dongdaemun-gu | 1 |
| Parc de Seongdong-gu (4) ⚠️ | Seongdong-gu | 1 |
| 갈울근린공원 ⚠️ | Nowon-gu | 1 |
| 온수근린공원 ⚠️ | Nowon-gu | 1 |
| 상계근린공원 ⚠️ | Nowon-gu | 1 |
| Bois de Nowon-gu ⚠️ | Nowon-gu | 1 |
| 수락산당고개지구공원 ⚠️ | Nowon-gu | 1 |
| 가재울 근린공원 ⚠️ | Nowon-gu | 1 |
| 양지근린공원 (2) ⚠️ | Nowon-gu | 1 |
| Golmaeul neighborhood park ⚠️ | Nowon-gu | 1 |
| Deungnamu neighborhood park ⚠️ | Nowon-gu | 1 |
| Parc de Nowon-gu (2) ⚠️ | Nowon-gu | 1 |
| Bois de Nowon-gu (2) ⚠️ | Nowon-gu | 1 |
| Parc de Gangbuk-gu ⚠️ | Gangbuk-gu | 1 |
| 원터근린공원 ⚠️ | Gangdong-gu | 1 |
| 풍납백제문화공원 ⚠️ | Songpa-gu | 1 |
| 대치은행나무공원 ⚠️ | Gangnam-gu | 1 |
| Mountainside Park ⚠️ | Geumcheon-gu | 1 |
| Bois de Yeongdeungpo-gu (5) ⚠️ | Yeongdeungpo-gu | 1 |
| Parc de Gangnam-gu (5) ⚠️ | Gangnam-gu | 1 |
| Parc de Gangnam-gu (6) ⚠️ | Gangnam-gu | 1 |
| Yeouido Park Forest of Natural Ecology ⚠️ | Yeongdeungpo-gu | 1 |
| Yeouido Park Korean Traditional Forest ⚠️ | Yeongdeungpo-gu | 1 |
| Forêt de Gangdong-gu (2) ⚠️ | Gangdong-gu | 1 |
| 한울어린이공원 ⚠️ | Seongbuk-gu | 1 |
| 장안근린공원 ⚠️ | Dongdaemun-gu | 1 |
| Parc de Gwangjin-gu (2) ⚠️ | Gwangjin-gu | 1 |
| Hakdong Park ⚠️ | Gangnam-gu | 1 |
| 목련공원 ⚠️ | Gangnam-gu | 1 |
| Parc de Gangnam-gu (7) ⚠️ | Gangnam-gu | 1 |
| 동산 근린 공원 ⚠️ | Songpa-gu | 1 |
| Gaerong Neighborhood Park ⚠️ | Songpa-gu | 1 |
| 목련공원 (2) ⚠️ | Songpa-gu | 1 |
| 늘봄어린이공원 ⚠️ | Songpa-gu | 1 |
| 동명근린공원 ⚠️ | Gangdong-gu | 1 |
| 삼일공원 ⚠️ | Dongjak-gu | 1 |
| Parc de Seongdong-gu (5) ⚠️ | Seongdong-gu | 1 |
| Noksan ⚠️ | Jongno-gu | 1 |
| Forêt de Gwanak-gu (9) ⚠️ | Gwanak-gu | 1 |
| Bois de Seocho-gu (11) ⚠️ | Seocho-gu | 1 |
| Bois de Gangnam-gu (6) ⚠️ | Gangnam-gu | 1 |
| Bois de Seocho-gu (13) ⚠️ | Seocho-gu | 1 |
| Bois de Gangnam-gu (7) ⚠️ | Gangnam-gu | 1 |
| Parc de Gwanak-gu (13) ⚠️ | Gwanak-gu | 1 |
| Forêt de Gwanak-gu (10) ⚠️ | Gwanak-gu | 1 |
| Forêt de Gwanak-gu (11) ⚠️ | Gwanak-gu | 1 |
| Gurori Park ⚠️ | Guro-gu | 1 |
| Parc de Seodaemun-gu ⚠️ | Seodaemun-gu | 1 |
| 증산체육공원 ⚠️ | Eunpyeong-gu | 1 |
| 실락어린이공원 ⚠️ | Seodaemun-gu | 1 |
| Bois de Jongno-gu (41) ⚠️ | Jongno-gu | 1 |
| Bois de Jongno-gu (43) ⚠️ | Jongno-gu | 1 |
| Parc de Yangcheon-gu (6) ⚠️ | Yangcheon-gu | 1 |
| 등촌근린공원 ⚠️ | Gangseo-gu | 1 |
| 서낭당근린공원 ⚠️ | Gangseo-gu | 1 |
| 오솔길공원 ⚠️ | Yangcheon-gu | 1 |
| 한울근린공원 ⚠️ | Yangcheon-gu | 1 |
| 궁동저수지 생태공원 ⚠️ | Guro-gu | 1 |
| Yangcheon Park ⚠️ | Yangcheon-gu | 1 |
| 송학대공원 ⚠️ | Dongjak-gu | 1 |
| 노량진 근린공원 ⚠️ | Dongjak-gu | 1 |
| Parc de Yeongdeungpo-gu ⚠️ | Yeongdeungpo-gu | 1 |
| 영일어린이공원 ⚠️ | Yeongdeungpo-gu | 1 |
| 경부 제3 녹지 지하주차장 ⚠️ | Yeongdeungpo-gu | 1 |
| 목동아파트 14단지 테니스장 ⚠️ | Yangcheon-gu | 1 |
| 경의선숲길공원 ⚠️ | Mapo-gu | 1 |
| 놀이터 (2) ⚠️ | Songpa-gu | 1 |
| 삼각숲 ⚠️ | Nowon-gu | 1 |
| 뒷벌공원 ⚠️ | Seocho-gu | 1 |
| 신내어울공원 ⚠️ | Jungnang-gu | 1 |
| Nanu Park ⚠️ | Gwanak-gu | 1 |
| 연지근린공원 ⚠️ | Guro-gu | 1 |
| 신광명어린이공원 ⚠️ | Gangseo-gu | 1 |
| 중앙공원 ⚠️ | Guro-gu | 1 |
| Central Square ⚠️ | Seongbuk-gu | 1 |
| Parc de Songpa-gu (12) ⚠️ | Songpa-gu | 1 |
| Magoknaru Park ⚠️ | Gangseo-gu | 1 |
| Chungdu Children's Park ⚠️ | Seocho-gu | 1 |
| 구암근린공원 ⚠️ | Gangseo-gu | 1 |
| Parc de Gwanak-gu (14) ⚠️ | Gwanak-gu | 1 |
| Parc de Gangdong-gu (7) ⚠️ | Gangdong-gu | 1 |
| 시흥계곡복합환경생태공원 ⚠️ | Geumcheon-gu | 1 |
| Forêt de Gangnam-gu (2) ⚠️ | Gangnam-gu | 1 |
| Parc de Gangnam-gu (9) ⚠️ | Gangnam-gu | 1 |
| Bois de Gangnam-gu (10) ⚠️ | Gangnam-gu | 1 |
| Bois de Jongno-gu (45) ⚠️ | Jongno-gu | 1 |
| 쉼터 ⚠️ | Yangcheon-gu | 1 |
| 거여공원 ⚠️ | Songpa-gu | 1 |
| 소리공원 ⚠️ | Songpa-gu | 1 |
| Parc de Seodaemun-gu (7) ⚠️ | Seodaemun-gu | 1 |
| 샘말공원 ⚠️ | Gwanak-gu | 1 |
| Wansimni Square ⚠️ | Seongdong-gu | 1 |
| Parc de Gangnam-gu (10) ⚠️ | Gangnam-gu | 1 |
| 성황당어린이공원 ⚠️ | Mapo-gu | 1 |
| Parc de Seongdong-gu (11) ⚠️ | Seongdong-gu | 1 |
| 활터 어린이공원 ⚠️ | Dongdaemun-gu | 1 |
| 한티근린공원 ⚠️ | Gangnam-gu | 1 |
| Magokhanui Park ⚠️ | Gangseo-gu | 1 |
| Forêt de Dongjak-gu (2) ⚠️ | Dongjak-gu | 1 |
| DalbitChildrenPark ⚠️ | Nowon-gu | 1 |
| 잠실근린공원 ⚠️ | Songpa-gu | 1 |
| 독산근린공원 ⚠️ | Geumcheon-gu | 1 |
| Geumcheon Waterfall Park ⚠️ | Geumcheon-gu | 1 |
| 창골 어린이 공원 ⚠️ | Dobong-gu | 1 |
| Parc de Dobong-gu (10) ⚠️ | Dobong-gu | 1 |
| Bois de Seongbuk-gu (4) ⚠️ | Seongbuk-gu | 1 |
| 정말 어린이공원 ⚠️ | Gwangjin-gu | 1 |
| Parc de Gangseo-gu (31) ⚠️ | Gangseo-gu | 1 |
| Parc de Gangseo-gu (32) ⚠️ | Gangseo-gu | 1 |
| 명달공원 ⚠️ | Seocho-gu | 1 |
| 고무래어린이공원 ⚠️ | Seocho-gu | 1 |
| 금나래 중앙공원 ⚠️ | Geumcheon-gu | 1 |
| 삼성산자연공원 ⚠️ | Geumcheon-gu | 1 |
| Parc de Seodaemun-gu (9) ⚠️ | Seodaemun-gu | 1 |
| 청운답원 ⚠️ | Gangbuk-gu | 1 |
| 자연보호공원 (2) ⚠️ | Mapo-gu | 1 |
| 서울대 정문 예술 공원 ⚠️ | Gwanak-gu | 1 |
| Parc de Seocho-gu (12) ⚠️ | Seocho-gu | 1 |
| Bois de Eunpyeong-gu (6) ⚠️ | Eunpyeong-gu | 1 |
| Bois de Jongno-gu (59) ⚠️ | Jongno-gu | 1 |
| 망루근린공원 ⚠️ | Seocho-gu | 1 |
| Forêt de Seongbuk-gu (3) ⚠️ | Seongbuk-gu | 1 |
| Hotel Shilla Sculpture Park ⚠️ | Jung-gu | 1 |
| Salgoji Sport Park ⚠️ | Seongdong-gu | 1 |
| Parc de Nowon-gu (19) ⚠️ | Nowon-gu | 1 |
| 우면공원 ⚠️ | Seocho-gu | 1 |
| 솔말공원 ⚠️ | Seocho-gu | 1 |
| Bois de Seongbuk-gu (5) ⚠️ | Seongbuk-gu | 1 |
| Parc de Gangnam-gu (21) ⚠️ | Gangnam-gu | 1 |
| Seongsam Park ⚠️ | Seongdong-gu | 1 |
| 문정 근린공원 (2) ⚠️ | Songpa-gu | 1 |
| 문정 근린공원 (3) ⚠️ | Songpa-gu | 1 |
| Parc de Gwanak-gu (19) ⚠️ | Gwanak-gu | 1 |
| Parc de Seocho-gu (13) ⚠️ | Seocho-gu | 1 |
| 잠원스포츠파크 ⚠️ | Seocho-gu | 1 |
| 사평리공원 ⚠️ | Seocho-gu | 1 |
| Bois de Yeongdeungpo-gu (10) ⚠️ | Yeongdeungpo-gu | 1 |
| 청담도로공원 ⚠️ | Gangnam-gu | 1 |
| Parc de Gangseo-gu (36) ⚠️ | Gangseo-gu | 1 |
| Bois de Jung-gu (16) ⚠️ | Jung-gu | 1 |
| Bois de Jung-gu (23) ⚠️ | Jung-gu | 1 |
| 싸리고개공원 ⚠️ | Gangnam-gu | 1 |
| Bois de Gwangjin-gu (18) ⚠️ | Gwangjin-gu | 1 |
| Bois de Gwangjin-gu (34) ⚠️ | Gwangjin-gu | 1 |
| Bois de Gwangjin-gu (39) ⚠️ | Gwangjin-gu | 1 |
| 만리동광장 ⚠️ | Jung-gu | 1 |
| Parc de Gangnam-gu (28) ⚠️ | Gangnam-gu | 1 |
| Bois de Mapo-gu (17) ⚠️ | Mapo-gu | 1 |
| 송례근린공원 ⚠️ | Songpa-gu | 1 |
| Parc de Songpa-gu (24) ⚠️ | Songpa-gu | 1 |
| Parc de Nowon-gu (36) ⚠️ | Nowon-gu | 1 |
| Bois de Guro-gu (8) ⚠️ | Guro-gu | 1 |
| Bois de Yongsan-gu (13) ⚠️ | Yongsan-gu | 1 |
| Bois de Guro-gu (9) ⚠️ | Guro-gu | 1 |
| 영등포생태공원 ⚠️ | Yeongdeungpo-gu | 1 |
| 대방천가로녹지 ⚠️ | Yeongdeungpo-gu | 1 |
| 자유어린이공원 ⚠️ | Yeongdeungpo-gu | 1 |
| 헬리오시티 파크밴드 ⚠️ | Songpa-gu | 1 |
| 구릉근린공원 ⚠️ | Mapo-gu | 1 |
| Bois de Mapo-gu (19) ⚠️ | Mapo-gu | 1 |
| Gaon Culture Park ⚠️ | Mapo-gu | 1 |
| 송림근린공원 ⚠️ | Gangdong-gu | 1 |
| 중랑천(중화동 방면) 체육공원 ⚠️ | Jungnang-gu | 1 |
| Samseong Haemaji Sunrise Park ⚠️ | Gangnam-gu | 1 |
| Parc de Seocho-gu (21) ⚠️ | Seocho-gu | 1 |
| 위례별근린공원 ⚠️ | Songpa-gu | 1 |
| 우산각어린이공원 ⚠️ | Dongdaemun-gu | 1 |
| Bois de Gangnam-gu (11) ⚠️ | Gangnam-gu | 1 |
| Parc de Dongdaemun-gu (7) ⚠️ | Dongdaemun-gu | 1 |
| 불암산 공원 ⚠️ | Nowon-gu | 1 |
| 천왕 근린공원 ⚠️ | Guro-gu | 1 |
| Parc de Seongbuk-gu (19) ⚠️ | Seongbuk-gu | 1 |
| 화랑어린이공원 ⚠️ | Seongbuk-gu | 1 |
| 망우리 역사문화공원 ⚠️ | Jungnang-gu | 1 |
| 능산공원 ⚠️ | Jungnang-gu | 1 |
| 양지어린이공원 ⚠️ | Jungnang-gu | 1 |
| 예장자락 공원 ⚠️ | Jung-gu | 1 |
| Bois de Guro-gu (12) ⚠️ | Guro-gu | 1 |
| 상일근린공원 ⚠️ | Gangdong-gu | 1 |
| 게내어린이공원 ⚠️ | Gangdong-gu | 1 |
| 샘터공원 ⚠️ | Gangdong-gu | 1 |
| Bois de Jung-gu (27) ⚠️ | Jung-gu | 1 |
| Parc de Jongno-gu (8) ⚠️ | Jongno-gu | 1 |
| 북한산 아이파크 공원 ⚠️ | Dobong-gu | 1 |
| 해맞이공원 ⚠️ | Gangdong-gu | 1 |
| Forêt de Jung-gu (24) ⚠️ | Jung-gu | 1 |
| Bois de Jung-gu (43) ⚠️ | Jung-gu | 1 |
| Parc de Gwanak-gu (27) ⚠️ | Gwanak-gu | 1 |
| Bois de Jongno-gu (78) ⚠️ | Jongno-gu | 1 |
| Bois de Jongno-gu (82) ⚠️ | Jongno-gu | 1 |
| Bois de Seongbuk-gu (7) ⚠️ | Seongbuk-gu | 1 |
| Bois de Seongbuk-gu (9) ⚠️ | Seongbuk-gu | 1 |
| 청수근린공원 ⚠️ | Gangnam-gu | 1 |
| Bois de Songpa-gu (4) ⚠️ | Songpa-gu | 1 |
| Parc de Seongbuk-gu (34) ⚠️ | Seongbuk-gu | 1 |
| 수서목련공원 ⚠️ | Gangnam-gu | 1 |
| 누에머리공원 ⚠️ | Songpa-gu | 1 |
| 늘푸른공원 (2) ⚠️ | Jungnang-gu | 1 |
| Forêt de Seongbuk-gu (5) ⚠️ | Seongbuk-gu | 1 |
| Parc de Mapo-gu (31) ⚠️ | Mapo-gu | 1 |
| Bois de Jung-gu (47) ⚠️ | Jung-gu | 1 |
| 풍납근린공원 ⚠️ | Songpa-gu | 1 |
| 고현공원 ⚠️ | Gangdong-gu | 1 |
| Parc de Seongdong-gu (24) ⚠️ | Seongdong-gu | 1 |
| Parc de Yangcheon-gu (35) ⚠️ | Yangcheon-gu | 1 |
| Parc de Yangcheon-gu (36) ⚠️ | Yangcheon-gu | 1 |
| 다람쥐 어린이공원 ⚠️ | Yangcheon-gu | 1 |
| Bois de Yeongdeungpo-gu (23) ⚠️ | Yeongdeungpo-gu | 1 |
| Parc de Seongdong-gu (27) ⚠️ | Seongdong-gu | 1 |
| 금실어린이공원 ⚠️ | Yangcheon-gu | 1 |
| Bois de Songpa-gu (12) ⚠️ | Songpa-gu | 1 |
| Bois de Songpa-gu (14) ⚠️ | Songpa-gu | 1 |
| Parc de Gangnam-gu (40) ⚠️ | Gangnam-gu | 1 |
| Parc de Songpa-gu (28) ⚠️ | Songpa-gu | 1 |
| Forêt de Seongbuk-gu (6) ⚠️ | Seongbuk-gu | 1 |
| 말죽거리근린공원 ⚠️ | Seocho-gu | 1 |
| 누리숲 어린이공원 ⚠️ | Seocho-gu | 1 |
| Hwanggeumnea Neighborhood Park ⚠️ | Gangseo-gu | 1 |
| 가양7단지 공원 ⚠️ | Gangseo-gu | 1 |
| Parc de Seongbuk-gu (43) ⚠️ | Seongbuk-gu | 1 |
| Parc de Songpa-gu (30) ⚠️ | Songpa-gu | 1 |
| 매화근린광장 ⚠️ | Gangseo-gu | 1 |
| rose park ⚠️ | Dongdaemun-gu | 1 |
| Parc de Seongdong-gu (28) ⚠️ | Seongdong-gu | 1 |
| 푸른수목원 (4) ⚠️ | Guro-gu | 1 |
| Nodeul Forest ⚠️ | Yongsan-gu | 1 |
| Parc de Seocho-gu (32) ⚠️ | Seocho-gu | 1 |
| Bois de Jongno-gu (90) ⚠️ | Jongno-gu | 1 |
| Parc de Songpa-gu (33) ⚠️ | Songpa-gu | 1 |
| Parc de Jungnang-gu (11) ⚠️ | Jungnang-gu | 1 |
| Parc de Gangnam-gu (58) ⚠️ | Gangnam-gu | 1 |
| 620 역사문화공원 ⚠️ | Dongdaemun-gu | 1 |
| 위례호수공원 건강공원 ⚠️ | Songpa-gu | 1 |
| 배말공원 ⚠️ | Jungnang-gu | 1 |
| 근린공원 (5) ⚠️ | Gangnam-gu | 1 |
| Bois de Seongdong-gu (12) ⚠️ | Seongdong-gu | 1 |
| Bois de Seongdong-gu (15) ⚠️ | Seongdong-gu | 1 |
| 나비소공원 ⚠️ | Dongjak-gu | 1 |
| Mokdong Inline Skating Park ⚠️ | Yangcheon-gu | 1 |
| Bois de Dongjak-gu (25) ⚠️ | Dongjak-gu | 1 |
| Parc de Eunpyeong-gu (38) ⚠️ | Eunpyeong-gu | 1 |
| Bois de Songpa-gu (19) ⚠️ | Songpa-gu | 1 |
| Bois de Songpa-gu (20) ⚠️ | Songpa-gu | 1 |
| Bois de Songpa-gu (21) ⚠️ | Songpa-gu | 1 |
| Bois de Gangdong-gu (11) ⚠️ | Gangdong-gu | 1 |
| Bois de Jongno-gu (96) ⚠️ | Jongno-gu | 1 |
| Bois de Yongsan-gu (17) ⚠️ | Yongsan-gu | 1 |
| Parc de Nowon-gu (53) ⚠️ | Nowon-gu | 1 |
| Parc de Yeongdeungpo-gu (15) ⚠️ | Yeongdeungpo-gu | 1 |
| Parc de Seongdong-gu (30) ⚠️ | Seongdong-gu | 1 |
| Umyeonsan Ecological Park ⚠️ | Seocho-gu | 1 |
| 안개근린공원 ⚠️ | Gangnam-gu | 1 |
| 대모산 도시자연공원 ⚠️ | Gangnam-gu | 1 |
| 마실공원 ⚠️ | Nowon-gu | 1 |
| 잣절공원 ⚠️ | Guro-gu | 1 |
| 화랑대철도공원 ⚠️ | Nowon-gu | 1 |
| Parc de Jungnang-gu (14) ⚠️ | Jungnang-gu | 1 |
| Parc de Dobong-gu (18) ⚠️ | Dobong-gu | 1 |
| Bois de Songpa-gu (25) ⚠️ | Songpa-gu | 1 |
| Parc de Songpa-gu (39) ⚠️ | Songpa-gu | 1 |
| 서강어린이공원 ⚠️ | Yeongdeungpo-gu | 1 |
| Yeonghwiwon and Sunginwon Royal Tombs, Seoul ⚠️ | Dongdaemun-gu | 1 |
| Bois de Yongsan-gu (24) ⚠️ | Yongsan-gu | 1 |
| Bois de Yongsan-gu (26) ⚠️ | Yongsan-gu | 1 |
| Bois de Yongsan-gu (27) ⚠️ | Yongsan-gu | 1 |
| Bois de Yongsan-gu (30) ⚠️ | Yongsan-gu | 1 |
| Bois de Jung-gu (49) ⚠️ | Jongno-gu | 1 |
| Bois de Jongno-gu (109) ⚠️ | Jongno-gu | 1 |
| Bois de Yongsan-gu (33) ⚠️ | Yongsan-gu | 1 |
| Bois de Yongsan-gu (34) ⚠️ | Yongsan-gu | 1 |
| Bois de Yongsan-gu (43) ⚠️ | Yongsan-gu | 1 |
| Bois de Jongno-gu (124) ⚠️ | Jongno-gu | 1 |
| Bois de Jongno-gu (135) ⚠️ | Jongno-gu | 1 |
| Bois de Songpa-gu (26) ⚠️ | Songpa-gu | 1 |
| Bois de Dongjak-gu (28) ⚠️ | Dongjak-gu | 1 |
| 효령어린이공원 ⚠️ | Seocho-gu | 1 |
| Bois de Gangdong-gu (14) ⚠️ | Gangdong-gu | 1 |
| 길빛근린공원 ⚠️ | Seongbuk-gu | 1 |
| Parc de Seodaemun-gu (24) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (7) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (13) ⚠️ | Seodaemun-gu | 1 |
| Bois de Seodaemun-gu (30) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (20) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (22) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (23) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Seodaemun-gu (27) ⚠️ | Seodaemun-gu | 1 |
| Parc de Gangnam-gu (71) ⚠️ | Gangnam-gu | 1 |
| Bois de Seocho-gu (30) ⚠️ | Seocho-gu | 1 |
| 경춘숲공원 (2) ⚠️ | Nowon-gu | 1 |
| Parc de Geumcheon-gu (22) ⚠️ | Geumcheon-gu | 1 |
| Parc de Geumcheon-gu (24) ⚠️ | Geumcheon-gu | 1 |
| Parc de Gangnam-gu (76) ⚠️ | Gangnam-gu | 1 |
| 쌈지공원 (3) ⚠️ | Jung-gu | 1 |
| Bois de Yongsan-gu (50) ⚠️ | Yongsan-gu | 1 |
| Bois de Jongno-gu (142) ⚠️ | Jongno-gu | 1 |
| Bois de Yeongdeungpo-gu (35) ⚠️ | Yeongdeungpo-gu | 1 |
| Bois de Gangdong-gu (15) ⚠️ | Gangdong-gu | 1 |
| Parc de Geumcheon-gu (45) ⚠️ | Geumcheon-gu | 1 |
| Parc de Yeongdeungpo-gu (27) ⚠️ | Yeongdeungpo-gu | 1 |
| Bois de Mapo-gu (28) ⚠️ | Mapo-gu | 1 |
| Parc de Gangdong-gu (36) ⚠️ | Gangdong-gu | 1 |
| Parc de Gangdong-gu (38) ⚠️ | Gangdong-gu | 1 |
| 계남공원 ⚠️ | Yangcheon-gu | 1 |
| Forêt de Yeongdeungpo-gu (4) ⚠️ | Yeongdeungpo-gu | 1 |
| Bois de Seodaemun-gu (43) ⚠️ | Seodaemun-gu | 1 |
| Bois de Eunpyeong-gu (21) ⚠️ | Eunpyeong-gu | 1 |
| Bois de Yongsan-gu (51) ⚠️ | Yongsan-gu | 1 |
| Parc de Gangnam-gu (78) ⚠️ | Gangnam-gu | 1 |
| Bois de Seongbuk-gu (29) ⚠️ | Seongbuk-gu | 1 |
| Forêt de Dobong-gu ⚠️ | Dobong-gu | 1 |
| Forêt de Dobong-gu (2) ⚠️ | Dobong-gu | 1 |
| Forêt de Seocho-gu (59) ⚠️ | Seocho-gu | 1 |
| Bois de Seocho-gu (36) ⚠️ | Seocho-gu | 1 |
| Bois de Nowon-gu (24) ⚠️ | Nowon-gu | 1 |
| Bois de Jongno-gu (156) ⚠️ | Jongno-gu | 1 |
| Parc de Seongbuk-gu (53) ⚠️ | Seongbuk-gu | 1 |
| Bois de Dongjak-gu (40) ⚠️ | Dongjak-gu | 1 |
| 쉼터 (15) ⚠️ | Seodaemun-gu | 1 |
| Forêt de Jongno-gu (22) ⚠️ | Jongno-gu | 1 |
| Bois de Yeongdeungpo-gu (37) ⚠️ | Yeongdeungpo-gu | 1 |
| 숭인근린공원 ⚠️ | Jongno-gu | 1 |
| Bois de Jung-gu (70) ⚠️ | Jung-gu | 1 |
| 동작주차공원 ⚠️ | Dongjak-gu | 1 |
| Bois de Guro-gu (26) ⚠️ | Guro-gu | 1 |
| Bois de Seongbuk-gu (60) ⚠️ | Seongbuk-gu | 1 |
| 연의생태공원 ⚠️ | Yangcheon-gu | 1 |
| Bois de Dongjak-gu (47) ⚠️ | Dongjak-gu | 1 |
| Bois de Nowon-gu (39) ⚠️ | Nowon-gu | 1 |
| 태봉산공원 ⚠️ | Seocho-gu | 1 |
| Forêt de Jung-gu (53) ⚠️ | Jung-gu | 1 |
| Tapgol Park ⚠️ | Jongno-gu | 1 |
| Hullyeonwon Park ⚠️ | Jung-gu | 1 |
| 상일근린공원 (2) ⚠️ | Gangdong-gu | 1 |
| Bois de Gangdong-gu (20) ⚠️ | Gangdong-gu | 1 |
| Parc de Geumcheon-gu (48) ⚠️ | Geumcheon-gu | 1 |
| Parc de Dobong-gu (33) ⚠️ | Dobong-gu | 1 |

3 049 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 3709 parc(s) hors de la fenêtre 10–125 cellules (3698 trop petit(s), 11 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 1 014 |
| airport | 389 |
| prison | 5 |
| **Total déclaré** | **1 408** |
| dont dans une zone de ce territoire | 504 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Gangseo-gu | 220 |
| Yongsan-gu | 99 |
| Seocho-gu | 68 |
| Nowon-gu | 41 |
| Gwanak-gu | 37 |
| Jongno-gu | 13 |
| Eunpyeong-gu | 9 |
| Guro-gu | 5 |
| Geumcheon-gu | 4 |
| Yangcheon-gu | 4 |
| Songpa-gu | 3 |
| Jungnang-gu | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
