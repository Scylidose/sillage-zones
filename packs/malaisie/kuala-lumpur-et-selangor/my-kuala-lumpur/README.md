# Kuala Lumpur (vallée de Klang)

Pack `my-kuala-lumpur` · version 1.1.0 · grille 200 m · Malaisie › Kuala Lumpur et Selangor

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 36 333 |
| dont restreintes (aéroport, militaire, prison) | 272 |
| dont sans chemin (aucune voie à moins de 60 m) | 626 |
| dont en forêt, sans chemin non plus | 5 769 |
| dont traversées par un cours d'eau, sans chemin non plus | 71 |
| Cellules retirées par le masque d'eau | 689 |
| Villes | 6 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 1 973 |
| Repères pratiques | 14 202 |
| Lignes de transport en commun | 166 |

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

## Villes (6)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Selayang | 13 197 | 181 | 13 016 | 20 | **12 996** | 512 (4 %) | 188 |
| Shah Alam | 7 607 | 164 | 7 443 | 152 | **7 291** | 63 (1 %) | 375 |
| Kuala Lumpur | 6 134 | 132 | 6 002 | 94 | **5 908** | 3 (0 %) | 764 |
| Subang Jaya | 4 101 | 119 | 3 982 | 6 | **3 976** | 8 (0 %) | 344 |
| Ampang Jaya | 3 509 | 65 | 3 444 | 0 | **3 444** | 18 (1 %) | 94 |
| Petaling Jaya | 2 474 | 28 | 2 446 | 0 | **2 446** | 22 (1 %) | 177 |

## Parcs (1973)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Ampang Jaya (35) ⚠️ | Ampang Jaya | 3 322 |
| Bois de Selayang (68) ⚠️ | Selayang | 1 629 |
| Bois de Selayang (67) ⚠️ | Selayang | 1 239 |
| Bois de Selayang (69) ⚠️ | Selayang | 1 159 |
| Bois de Selayang (71) ⚠️ | Selayang | 450 |
| Bois de Subang Jaya (82) ⚠️ | Subang Jaya | 345 |
| Bois de Shah Alam (107) ⚠️ | Shah Alam | 309 |
| Hutan Simpan Hulu Gombak ⚠️ | Ampang Jaya | 308 |
| Bois de Shah Alam (108) ⚠️ | Shah Alam | 227 |
| Bois de Kuala Lumpur (443) | Kuala Lumpur | 105 |
| Bois de Selayang (73) | Selayang | 95 |
| Taman Rimba Komuniti Kota Damansara | Petaling Jaya | 82 |
| Bois de Selayang (22) | Selayang | 76 |
| Bois de Kuala Lumpur (450) | Kuala Lumpur | 73 |
| Bois de Selayang (5) | Selayang | 68 |
| Bois de Selayang (62) | Selayang | 63 |
| Bois de Selayang (3) | Selayang | 51 |
| PJ West | Petaling Jaya | 48 |
| ParkCity Damansara (PJ East) | Petaling Jaya | 39 |
| Forêt de Selayang (3) | Selayang | 38 |
| Hutan Bukit Dinding | Kuala Lumpur | 34 |
| Bois de Shah Alam (112) | Shah Alam | 33 |
| Bukit Lanjan East | Petaling Jaya | 32 |
| Bois de Kuala Lumpur (444) | Kuala Lumpur | 31 |
| Kayangan Heights | Shah Alam | 30 |
| Bois de Ampang Jaya (34) | Ampang Jaya | 30 |
| Rizab Melayu Sungai Kuyoh | Subang Jaya | 30 |
| Bois de Shah Alam (113) | Shah Alam | 30 |
| Bois de Ampang Jaya (36) | Ampang Jaya | 27 |
| Forêt de Subang Jaya | Subang Jaya | 26 |
| Rubber Research Institute of Malaysia | Shah Alam | 26 |
| Bois de Selayang (36) | Selayang | 26 |
| Forêt de Kuala Lumpur (21) | Kuala Lumpur | 23 |
| Pantai Peak | Kuala Lumpur | 18 |
| Kepong Botanical Garden | Selayang | 17 |
| Bois de Shah Alam (94) | Shah Alam | 16 |
| Bois de Selayang (72) | Selayang | 16 |
| Bois de Kuala Lumpur (449) | Kuala Lumpur | 14 |
| Bois de Shah Alam (20) | Shah Alam | 13 |
| Taman Botani Perdana | Kuala Lumpur | 12 |
| Sentul Park | Kuala Lumpur | 12 |
| Forêt de Selayang (21) | Selayang | 12 |
| Bois de Selayang (77) | Selayang | 12 |
| Taman Tasik Permaisuri | Kuala Lumpur | 11 |
| Bois de Selayang (2) | Selayang | 11 |
| Bois de Selayang (74) | Selayang | 11 |
| Bukit Lanjan West | Petaling Jaya | 11 |
| Bois de Subang Jaya | Subang Jaya | 10 |
| Forêt de Kuala Lumpur | Kuala Lumpur | 10 |
| Bois de Ampang Jaya (3) | Ampang Jaya | 10 |
| Worldwide Landfills Park | Subang Jaya | 10 |
| Hutan Pendidikan Bukit Gasing | Petaling Jaya | 10 |
| Bois de Petaling Jaya (63) ⚠️ | Petaling Jaya | 9 |
| Taman Rekreasi Bukit Jalil ⚠️ | Kuala Lumpur | 8 |
| Bois de Kuala Lumpur (3) ⚠️ | Kuala Lumpur | 8 |
| Bois de Selayang (10) ⚠️ | Selayang | 8 |
| Bois de Petaling Jaya (47) ⚠️ | Petaling Jaya | 8 |
| Bois de Ampang Jaya (29) ⚠️ | Ampang Jaya | 8 |
| Bois de Kuala Lumpur (459) ⚠️ | Kuala Lumpur | 8 |
| Bois de Subang Jaya (3) ⚠️ | Subang Jaya | 7 |
| Taman Tasik Metropolitan Kepong ⚠️ | Kuala Lumpur | 7 |
| Bois de Shah Alam (77) ⚠️ | Shah Alam | 7 |
| Bois de Subang Jaya (83) ⚠️ | Subang Jaya | 7 |
| Bois de Petaling Jaya (69) ⚠️ | Petaling Jaya | 7 |
| Alam Damai Recreational Park ⚠️ | Kuala Lumpur | 6 |
| Taman Tasik Titiwangsa ⚠️ | Kuala Lumpur | 6 |
| Bois de Kuala Lumpur (23) ⚠️ | Kuala Lumpur | 6 |
| Bois de Kuala Lumpur (25) ⚠️ | Kuala Lumpur | 6 |
| Forêt de Kuala Lumpur (46) ⚠️ | Kuala Lumpur | 6 |
| Bois de Selayang (26) ⚠️ | Selayang | 6 |
| Bois de Selayang (35) ⚠️ | Selayang | 6 |
| Bois de Selayang (61) ⚠️ | Selayang | 6 |
| Parc de Shah Alam (191) ⚠️ | Shah Alam | 6 |
| Bois de Petaling Jaya ⚠️ | Petaling Jaya | 5 |
| Taman Eko Ara Damansara ⚠️ | Shah Alam | 5 |
| Bois de Selayang (4) ⚠️ | Selayang | 5 |
| Bois de Subang Jaya (4) ⚠️ | Subang Jaya | 5 |
| Taman Pudu Ulu ⚠️ | Kuala Lumpur | 5 |
| Bois de Kuala Lumpur (14) ⚠️ | Kuala Lumpur | 5 |
| Taman Metropolitan Batu ⚠️ | Kuala Lumpur | 5 |
| Bois de Kuala Lumpur (16) ⚠️ | Kuala Lumpur | 5 |
| Bois de Shah Alam (19) ⚠️ | Shah Alam | 5 |
| Bois de Kuala Lumpur (74) ⚠️ | Kuala Lumpur | 5 |
| Bois de Petaling Jaya (14) ⚠️ | Petaling Jaya | 5 |
| Taman Ekspo Pertanian Malaysia ⚠️ | Subang Jaya | 5 |
| Bois de Selayang (70) ⚠️ | Selayang | 5 |
| Kampung Orang Asli Air Kuning ⚠️ | Shah Alam | 5 |
| Taman Tugu ⚠️ | Kuala Lumpur | 5 |
| Bois de Shah Alam (115) ⚠️ | Shah Alam | 5 |
| Zoo Negara ⚠️ | Ampang Jaya | 5 |
| KLCC Park ⚠️ | Kuala Lumpur | 4 |
| Bukit Komanwel ⚠️ | Kuala Lumpur | 4 |
| Bois de Shah Alam ⚠️ | Shah Alam | 4 |
| Tasik Seksyen 7 ⚠️ | Shah Alam | 4 |
| Pantai Eco Park ⚠️ | Kuala Lumpur | 4 |
| Bois de Kuala Lumpur (24) ⚠️ | Kuala Lumpur | 4 |
| Bois de Kuala Lumpur (27) ⚠️ | Kuala Lumpur | 4 |
| Forêt de Kuala Lumpur (40) ⚠️ | Kuala Lumpur | 4 |
| Parc de Shah Alam (97) ⚠️ | Shah Alam | 4 |
| Forêt de Kuala Lumpur (48) ⚠️ | Kuala Lumpur | 4 |
| Bois de Subang Jaya (38) ⚠️ | Subang Jaya | 4 |
| Bois de Selayang (39) ⚠️ | Selayang | 4 |
| Bois de Shah Alam (49) ⚠️ | Shah Alam | 4 |
| Bois de Kuala Lumpur (261) ⚠️ | Kuala Lumpur | 4 |
| Bois de Shah Alam (73) ⚠️ | Shah Alam | 4 |
| Bois de Selayang (58) ⚠️ | Selayang | 4 |
| Bois de Selayang (63) ⚠️ | Selayang | 4 |
| Forêt de Subang Jaya (9) ⚠️ | Subang Jaya | 4 |
| Parc de Shah Alam (187) ⚠️ | Shah Alam | 4 |
| Setia Alam Central Park ⚠️ | Shah Alam | 4 |
| Bois de Kuala Lumpur (445) ⚠️ | Kuala Lumpur | 4 |
| Bois de Kuala Lumpur (448) ⚠️ | Kuala Lumpur | 4 |
| Kenny Heights ⚠️ | Kuala Lumpur | 4 |
| Forêt de Kuala Lumpur (88) ⚠️ | Kuala Lumpur | 4 |
| Bois de Kuala Lumpur (456) ⚠️ | Kuala Lumpur | 4 |
| Forêt de Subang Jaya (10) ⚠️ | Subang Jaya | 4 |
| Bois de Selayang (75) ⚠️ | Selayang | 4 |
| Forêt de Kuala Lumpur (89) ⚠️ | Kuala Lumpur | 4 |
| Taman Rekreasi Permai ⚠️ | Shah Alam | 3 |
| Taman Eko Rimba Kuala Lumpur ⚠️ | Kuala Lumpur | 3 |
| Forêt de Selayang (2) ⚠️ | Selayang | 3 |
| Puteri Central Park ⚠️ | Selayang | 3 |
| The Central Park ⚠️ | Kuala Lumpur | 3 |
| Parc de Subang Jaya (30) ⚠️ | Subang Jaya | 3 |
| Forêt de Selayang (4) ⚠️ | Selayang | 3 |
| Bukit Ekspo UPM ⚠️ | Subang Jaya | 3 |
| Taman Tasik Kota Kemuning ⚠️ | Shah Alam | 3 |
| Bois de Shah Alam (10) ⚠️ | Shah Alam | 3 |
| Forêt de Selayang (17) ⚠️ | Selayang | 3 |
| Forêt de Kuala Lumpur (14) ⚠️ | Kuala Lumpur | 3 |
| Bois de Subang Jaya (6) ⚠️ | Subang Jaya | 3 |
| Taman Lembah Bukit SUK Shah Alam ⚠️ | Shah Alam | 3 |
| Forêt de Kuala Lumpur (28) ⚠️ | Kuala Lumpur | 3 |
| Forêt de Kuala Lumpur (34) ⚠️ | Kuala Lumpur | 3 |
| Bois de Kuala Lumpur (36) ⚠️ | Kuala Lumpur | 3 |
| Bois de Kuala Lumpur (59) ⚠️ | Kuala Lumpur | 3 |
| Bois de Selayang (24) ⚠️ | Selayang | 3 |
| Elmina Valley Central Park ⚠️ | Shah Alam | 3 |
| Parc de Selayang (40) ⚠️ | Selayang | 3 |
| Bois de Kuala Lumpur (95) ⚠️ | Kuala Lumpur | 3 |
| Bois de Kuala Lumpur (114) ⚠️ | Kuala Lumpur | 3 |
| Forêt de Kuala Lumpur (59) ⚠️ | Kuala Lumpur | 3 |
| Bois de Kuala Lumpur (151) ⚠️ | Kuala Lumpur | 3 |
| Taman Bandar Kwasa Damansara ⚠️ | Shah Alam | 3 |
| Bois de Kuala Lumpur (200) ⚠️ | Kuala Lumpur | 3 |
| Bois de Petaling Jaya (24) ⚠️ | Petaling Jaya | 3 |
| Taman Rimba Templer ⚠️ | Selayang | 3 |
| Bois de Shah Alam (54) ⚠️ | Shah Alam | 3 |
| Bois de Shah Alam (55) ⚠️ | Shah Alam | 3 |
| Bois de Kuala Lumpur (255) ⚠️ | Kuala Lumpur | 3 |
| Parc de Shah Alam (132) ⚠️ | Shah Alam | 3 |
| Bois de Shah Alam (69) ⚠️ | Shah Alam | 3 |
| Bois de Selayang (48) ⚠️ | Selayang | 3 |
| Bois de Kuala Lumpur (334) ⚠️ | Kuala Lumpur | 3 |
| Bois de Shah Alam (90) ⚠️ | Shah Alam | 3 |
| Bois de Kuala Lumpur (451) ⚠️ | Kuala Lumpur | 3 |
| Bois de Shah Alam (109) ⚠️ | Shah Alam | 3 |
| LakePoint Park @ Setia AlamImpian ⚠️ | Shah Alam | 3 |
| Taman Jaya ⚠️ | Petaling Jaya | 3 |
| Taman Kota @ PJ ⚠️ | Petaling Jaya | 3 |
| Bois de Selayang (79) ⚠️ | Selayang | 3 |
| Taman Rekreasi Indah ⚠️ | Shah Alam | 2 |
| Taman Rekreasi Raja Lumu ⚠️ | Shah Alam | 2 |
| Forêt de Shah Alam (2) ⚠️ | Shah Alam | 2 |
| Bois de Shah Alam (2) ⚠️ | Shah Alam | 2 |
| Mutiara Damansara Recreational Park ⚠️ | Petaling Jaya | 2 |
| Forêt de Subang Jaya (2) ⚠️ | Subang Jaya | 2 |
| Bois de Kuala Lumpur ⚠️ | Kuala Lumpur | 2 |
| Taman Bandaran Kelana Jaya ⚠️ | Petaling Jaya | 2 |
| Taman Tasik Menjalara ⚠️ | Kuala Lumpur | 2 |
| Forêt de Petaling Jaya ⚠️ | Petaling Jaya | 2 |
| Parc de Subang Jaya (27) ⚠️ | Subang Jaya | 2 |
| Parc de Subang Jaya (28) ⚠️ | Subang Jaya | 2 |
| Bandar Kinrara 3 Park ⚠️ | Subang Jaya | 2 |
| Taman Subang Ria ⚠️ | Subang Jaya | 2 |
| Forêt de Kuala Lumpur (3) ⚠️ | Kuala Lumpur | 2 |
| Forêt de Selayang (14) ⚠️ | Selayang | 2 |
| Bois de Kuala Lumpur (8) ⚠️ | Kuala Lumpur | 2 |
| Forêt de Subang Jaya (5) ⚠️ | Subang Jaya | 2 |
| Bois de Kuala Lumpur (9) ⚠️ | Kuala Lumpur | 2 |
| Taman Tasik Seri Gombak ⚠️ | Selayang | 2 |
| Taman Seri Gombak Park ⚠️ | Selayang | 2 |
| Impian 7 Playground ⚠️ | Shah Alam | 2 |
| Bois de Petaling Jaya (11) ⚠️ | Petaling Jaya | 2 |
| Forêt de Kuala Lumpur (20) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (20) ⚠️ | Kuala Lumpur | 2 |
| Bois de Petaling Jaya (12) ⚠️ | Petaling Jaya | 2 |
| Enviroment Conservation Park ⚠️ | Subang Jaya | 2 |
| Bois de Ampang Jaya (6) ⚠️ | Ampang Jaya | 2 |
| Taman Rekreasi Putra Bistari 2 ⚠️ | Subang Jaya | 2 |
| Forêt de Kuala Lumpur (39) ⚠️ | Kuala Lumpur | 2 |
| Bois de Selayang (21) ⚠️ | Selayang | 2 |
| Bois de Petaling Jaya (13) ⚠️ | Petaling Jaya | 2 |
| Taman Rekreasi Kawasan Seri Kembangan ⚠️ | Subang Jaya | 2 |
| Bois de Selayang (28) ⚠️ | Selayang | 2 |
| Bois de Kuala Lumpur (75) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (84) ⚠️ | Kuala Lumpur | 2 |
| Bois de Shah Alam (21) ⚠️ | Shah Alam | 2 |
| Parc de Shah Alam (92) ⚠️ | Shah Alam | 2 |
| Bois de Selayang (30) ⚠️ | Selayang | 2 |
| Bois de Shah Alam (23) ⚠️ | Shah Alam | 2 |
| Stelvio Bukit Antarabangsa ⚠️ | Ampang Jaya | 2 |
| Bois de Kuala Lumpur (108) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (110) ⚠️ | Kuala Lumpur | 2 |
| Bois de Subang Jaya (16) ⚠️ | Subang Jaya | 2 |
| Bois de Shah Alam (27) ⚠️ | Shah Alam | 2 |
| Bois de Selayang (32) ⚠️ | Selayang | 2 |
| Parc de Kuala Lumpur (74) ⚠️ | Kuala Lumpur | 2 |
| Bois de Subang Jaya (40) ⚠️ | Subang Jaya | 2 |
| Bois de Subang Jaya (41) ⚠️ | Subang Jaya | 2 |
| Bois de Subang Jaya (44) ⚠️ | Subang Jaya | 2 |
| Bois de Kuala Lumpur (205) ⚠️ | Kuala Lumpur | 2 |
| Dataran Kemerdakaan Shah Alam ⚠️ | Shah Alam | 2 |
| Forêt de Kuala Lumpur (69) ⚠️ | Kuala Lumpur | 2 |
| Forêt de Kuala Lumpur (73) ⚠️ | Kuala Lumpur | 2 |
| Forêt de Shah Alam (5) ⚠️ | Shah Alam | 2 |
| Bois de Kuala Lumpur (251) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (253) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (256) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (257) ⚠️ | Kuala Lumpur | 2 |
| Forêt de Shah Alam (6) ⚠️ | Shah Alam | 2 |
| Bois de Kuala Lumpur (269) ⚠️ | Kuala Lumpur | 2 |
| KL East Park ⚠️ | Kuala Lumpur | 2 |
| Bois de Petaling Jaya (32) ⚠️ | Petaling Jaya | 2 |
| Forêt de Kuala Lumpur (74) ⚠️ | Kuala Lumpur | 2 |
| Bois de Shah Alam (64) ⚠️ | Shah Alam | 2 |
| Bois de Petaling Jaya (44) ⚠️ | Petaling Jaya | 2 |
| Bois de Ampang Jaya (16) ⚠️ | Ampang Jaya | 2 |
| Bois de Ampang Jaya (22) ⚠️ | Ampang Jaya | 2 |
| Bois de Petaling Jaya (54) ⚠️ | Petaling Jaya | 2 |
| Bois de Kuala Lumpur (338) ⚠️ | Kuala Lumpur | 2 |
| Bois de Selayang (57) ⚠️ | Selayang | 2 |
| Bois de Kuala Lumpur (359) ⚠️ | Kuala Lumpur | 2 |
| Bois de Shah Alam (93) ⚠️ | Shah Alam | 2 |
| Bois de Shah Alam (101) ⚠️ | Shah Alam | 2 |
| Forêt de Kuala Lumpur (87) ⚠️ | Kuala Lumpur | 2 |
| Ara Damansara Park ⚠️ | Petaling Jaya | 2 |
| Bois de Kuala Lumpur (447) ⚠️ | Kuala Lumpur | 2 |
| Bois de Subang Jaya (80) ⚠️ | Subang Jaya | 2 |
| Bois de Kuala Lumpur (453) ⚠️ | Kuala Lumpur | 2 |
| Bois de Kuala Lumpur (454) ⚠️ | Kuala Lumpur | 2 |
| Bois de Shah Alam (110) ⚠️ | Shah Alam | 2 |
| Parc de Shah Alam (192) ⚠️ | Shah Alam | 2 |
| Maya Park ⚠️ | Shah Alam | 2 |
| Milla Park ⚠️ | Shah Alam | 2 |
| Taman Aman ⚠️ | Petaling Jaya | 2 |
| Bois de Selayang (76) ⚠️ | Selayang | 2 |
| Bois de Selayang (78) ⚠️ | Selayang | 2 |
| Taman TTDI ⚠️ | Kuala Lumpur | 2 |
| Bois de Subang Jaya (86) ⚠️ | Subang Jaya | 2 |
| Bois de Kuala Lumpur (460) ⚠️ | Kuala Lumpur | 2 |
| Bois de Subang Jaya (87) ⚠️ | Subang Jaya | 2 |
| Parc de Shah Alam (2) ⚠️ | Shah Alam | 1 |
| Taman Tasik @ 7/1F Shah Alam ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (6) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (8) ⚠️ | Shah Alam | 1 |
| Padang A ⚠️ | Shah Alam | 1 |
| Urban Park ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (2) ⚠️ | Petaling Jaya | 1 |
| Bois de Selayang ⚠️ | Selayang | 1 |
| Parc de Selayang (2) ⚠️ | Selayang | 1 |
| Bois de Petaling Jaya (3) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (4) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (5) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (7) ⚠️ | Petaling Jaya | 1 |
| Parc de Subang Jaya (20) ⚠️ | Subang Jaya | 1 |
| BK1 Park ⚠️ | Subang Jaya | 1 |
| Taman Tasik Ampang Hilir ⚠️ | Kuala Lumpur | 1 |
| ASEAN Sculpture Garden ⚠️ | Kuala Lumpur | 1 |
| Parc de Kuala Lumpur (2) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (24) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (25) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (29) ⚠️ | Subang Jaya | 1 |
| Parc de Shah Alam (17) ⚠️ | Shah Alam | 1 |
| Forêt de Subang Jaya (4) ⚠️ | Subang Jaya | 1 |
| Taman Wawasan 2 ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (32) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (36) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (37) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (40) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (49) ⚠️ | Subang Jaya | 1 |
| USJ4 Park ⚠️ | Subang Jaya | 1 |
| USJ 6 Park ⚠️ | Subang Jaya | 1 |
| Laman Sukan MBSJ USJ1 ⚠️ | Subang Jaya | 1 |
| Taman Sri Puchong ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (56) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (57) ⚠️ | Subang Jaya | 1 |
| Taman Bandar Pandan Indah ⚠️ | Ampang Jaya | 1 |
| Datuk Sulaiman Playground ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (2) ⚠️ | Kuala Lumpur | 1 |
| Taman Dusun Bandar ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (6) ⚠️ | Kuala Lumpur | 1 |
| Medan Athinahapan Park ⚠️ | Kuala Lumpur | 1 |
| Forêt de Selayang (8) ⚠️ | Selayang | 1 |
| Forêt de Selayang (10) ⚠️ | Selayang | 1 |
| Forêt de Selayang (13) ⚠️ | Selayang | 1 |
| Forêt de Selayang (15) ⚠️ | Selayang | 1 |
| Bois de Selayang (8) ⚠️ | Selayang | 1 |
| Forêt de Kuala Lumpur (6) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (4) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (5) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (9) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (13) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (14) ⚠️ | Shah Alam | 1 |
| Taman Tasik Puchong Perdana ⚠️ | Subang Jaya | 1 |
| Parc de Shah Alam (30) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (34) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (41) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (48) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (50) ⚠️ | Shah Alam | 1 |
| Taman Permainan Seksyen 7 ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (52) ⚠️ | Shah Alam | 1 |
| Bukit Bandaraya Park ⚠️ | Kuala Lumpur | 1 |
| SS 24 Gated Park ⚠️ | Petaling Jaya | 1 |
| Parc de Shah Alam (56) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (10) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (11) ⚠️ | Kuala Lumpur | 1 |
| Tropicana Park ⚠️ | Petaling Jaya | 1 |
| USJ 2/6 Park ⚠️ | Subang Jaya | 1 |
| Parc de Selayang (8) ⚠️ | Selayang | 1 |
| Taman Tasik Danau Kota ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (67) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (68) ⚠️ | Shah Alam | 1 |
| Padang Perbandaran Ampang Jaya ⚠️ | Ampang Jaya | 1 |
| Parc de Kuala Lumpur (9) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (73) ⚠️ | Subang Jaya | 1 |
| Parc de Selayang (12) ⚠️ | Selayang | 1 |
| Parc de Kuala Lumpur (11) ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (9) ⚠️ | Selayang | 1 |
| Tasik Sri Rampai ⚠️ | Kuala Lumpur | 1 |
| Parc de Ampang Jaya (8) ⚠️ | Ampang Jaya | 1 |
| Maze Garden Taman Melati ⚠️ | Kuala Lumpur | 1 |
| Parc de Kuala Lumpur (13) ⚠️ | Kuala Lumpur | 1 |
| Taman Rekreasi Puncak Jalil ⚠️ | Subang Jaya | 1 |
| Parc de Petaling Jaya (17) ⚠️ | Petaling Jaya | 1 |
| Sri petaling Recreational Park ⚠️ | Kuala Lumpur | 1 |
| Taman Tasik Sri Serdang ⚠️ | Subang Jaya | 1 |
| Parc de Kuala Lumpur (24) ⚠️ | Kuala Lumpur | 1 |
| Taman Sungai Bunus ⚠️ | Kuala Lumpur | 1 |
| Taman Sejahtera Park ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (78) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (17) ⚠️ | Kuala Lumpur | 1 |
| Bois de Ampang Jaya (4) ⚠️ | Ampang Jaya | 1 |
| Taman Rekreasi Medan Idaman ⚠️ | Kuala Lumpur | 1 |
| Forêt de Shah Alam (3) ⚠️ | Shah Alam | 1 |
| The West Park ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (19) ⚠️ | Kuala Lumpur | 1 |
| USJ18 Playground and Park ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (8) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (21) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (22) ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (30) ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (31) ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (32) ⚠️ | Kuala Lumpur | 1 |
| Parc de Selayang (28) ⚠️ | Selayang | 1 |
| Damansara Foresta Condominium Open Park ⚠️ | Petaling Jaya | 1 |
| Parc de Subang Jaya (81) ⚠️ | Subang Jaya | 1 |
| Parc de Kuala Lumpur (49) ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (20) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (26) ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (84) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (28) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (29) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (86) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (87) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (93) ⚠️ | Subang Jaya | 1 |
| Forêt de Kuala Lumpur (45) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (32) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (35) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (9) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (39) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (41) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (42) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (44) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (45) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (46) ⚠️ | Kuala Lumpur | 1 |
| Taman Tiong Nam ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (49) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (52) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (55) ⚠️ | Kuala Lumpur | 1 |
| M-Residence 2 Clubhouse ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (58) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (61) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (95) ⚠️ | Subang Jaya | 1 |
| Jalan Badam Park ⚠️ | Kuala Lumpur | 1 |
| Parc de Selayang (33) ⚠️ | Selayang | 1 |
| Parc de Kuala Lumpur (63) ⚠️ | Kuala Lumpur | 1 |
| Parc de Selayang (36) ⚠️ | Selayang | 1 |
| Parc de Selayang (37) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (62) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (66) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (70) ⚠️ | Kuala Lumpur | 1 |
| Parc de Kuala Lumpur (67) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (97) ⚠️ | Subang Jaya | 1 |
| Bois de Selayang (27) ⚠️ | Selayang | 1 |
| Bois de Selayang (29) ⚠️ | Selayang | 1 |
| Parc de Petaling Jaya (27) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (79) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (81) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (82) ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (87) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (87) ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (31) ⚠️ | Selayang | 1 |
| Bois de Subang Jaya (12) ⚠️ | Shah Alam | 1 |
| Bois de Petaling Jaya (18) ⚠️ | Petaling Jaya | 1 |
| Forêt de Kuala Lumpur (54) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (90) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (101) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (102) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (103) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (107) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (14) ⚠️ | Subang Jaya | 1 |
| Parc de Kuala Lumpur (71) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (112) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (115) ⚠️ | Kuala Lumpur | 1 |
| Bois de Petaling Jaya (20) ⚠️ | Petaling Jaya | 1 |
| Bois de Subang Jaya (18) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (117) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (118) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (28) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (31) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (120) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (121) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (130) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (23) ⚠️ | Subang Jaya | 1 |
| Bois de Petaling Jaya (22) ⚠️ | Petaling Jaya | 1 |
| Bois de Subang Jaya (27) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (28) ⚠️ | Subang Jaya | 1 |
| Laman Beringin Selayang Utama ⚠️ | Selayang | 1 |
| Bois de Shah Alam (35) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (131) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (36) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (37) ⚠️ | Shah Alam | 1 |
| Small Park ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (107) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (112) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (116) ⚠️ | Shah Alam | 1 |
| Forêt de Kuala Lumpur (58) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (43) ⚠️ | Shah Alam | 1 |
| Parc de Selayang (41) ⚠️ | Selayang | 1 |
| Jalan Desa Bakti Public Playground ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (32) ⚠️ | Subang Jaya | 1 |
| Forêt de Kuala Lumpur (63) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (141) ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (33) ⚠️ | Selayang | 1 |
| Bois de Selayang (34) ⚠️ | Selayang | 1 |
| Bois de Ampang Jaya (7) ⚠️ | Ampang Jaya | 1 |
| Bois de Kuala Lumpur (145) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (34) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (35) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (36) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (37) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (39) ⚠️ | Subang Jaya | 1 |
| Bois de Selayang (37) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (150) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (43) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (112) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (45) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (46) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (117) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (157) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (158) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (173) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (175) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (118) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (119) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (197) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (123) ⚠️ | Subang Jaya | 1 |
| Parc de Shah Alam (118) ⚠️ | Shah Alam | 1 |
| Bois de Subang Jaya (49) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (202) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (203) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (204) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (130) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (218) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (132) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (147) ⚠️ | Subang Jaya | 1 |
| Parc de Petaling Jaya (36) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (231) ⚠️ | Kuala Lumpur | 1 |
| Parc de Subang Jaya (160) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (162) ⚠️ | Subang Jaya | 1 |
| Parc de Subang Jaya (164) ⚠️ | Subang Jaya | 1 |
| Bois de Shah Alam (48) ⚠️ | Shah Alam | 1 |
| Bois de Subang Jaya (51) ⚠️ | Subang Jaya | 1 |
| SkySanctuary Central Park ⚠️ | Kuala Lumpur | 1 |
| Taman Pinggiran Sungai Bunus ⚠️ | Kuala Lumpur | 1 |
| Parc de Kuala Lumpur (80) ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (66) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (241) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (242) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (50) ⚠️ | Shah Alam | 1 |
| Parc de Selayang (45) ⚠️ | Selayang | 1 |
| TRX City Park ⚠️ | Kuala Lumpur | 1 |
| Parc de Selayang (46) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (248) ⚠️ | Selayang | 1 |
| Bois de Subang Jaya (52) ⚠️ | Subang Jaya | 1 |
| Bois de Shah Alam (52) ⚠️ | Shah Alam | 1 |
| Bois de Subang Jaya (53) ⚠️ | Subang Jaya | 1 |
| Forêt de Subang Jaya (8) ⚠️ | Subang Jaya | 1 |
| Dusun Bandar Railway Park ⚠️ | Petaling Jaya | 1 |
| Dusun Bandar Railway Park (2) ⚠️ | Petaling Jaya | 1 |
| Parc de Kuala Lumpur (91) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (57) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (265) ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (40) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (273) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (278) ⚠️ | Kuala Lumpur | 1 |
| Bois de Petaling Jaya (31) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (283) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (284) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (290) ⚠️ | Kuala Lumpur | 1 |
| Bois de Petaling Jaya (36) ⚠️ | Petaling Jaya | 1 |
| Parc de Shah Alam (143) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (65) ⚠️ | Shah Alam | 1 |
| Meadow Park ⚠️ | Selayang | 1 |
| Bois de Shah Alam (66) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (68) ⚠️ | Shah Alam | 1 |
| Parc de Kuala Lumpur (94) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (70) ⚠️ | Shah Alam | 1 |
| Bois de Ampang Jaya (13) ⚠️ | Ampang Jaya | 1 |
| Parc de Shah Alam (154) ⚠️ | Shah Alam | 1 |
| Parc de Petaling Jaya (52) ⚠️ | Petaling Jaya | 1 |
| Forêt de Shah Alam (7) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (299) ⚠️ | Kuala Lumpur | 1 |
| The Stonor SOHO (Proposed) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (300) ⚠️ | Kuala Lumpur | 1 |
| Elmina Urban Park ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (306) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (307) ⚠️ | Kuala Lumpur | 1 |
| Lembah Ledang ⚠️ | Kuala Lumpur | 1 |
| Bois de Selayang (47) ⚠️ | Selayang | 1 |
| Bois de Petaling Jaya (43) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (45) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (48) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (51) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (52) ⚠️ | Petaling Jaya | 1 |
| Bois de Petaling Jaya (53) ⚠️ | Petaling Jaya | 1 |
| Bois de Ampang Jaya (17) ⚠️ | Ampang Jaya | 1 |
| Bois de Ampang Jaya (20) ⚠️ | Ampang Jaya | 1 |
| Bois de Ampang Jaya (21) ⚠️ | Ampang Jaya | 1 |
| Bois de Kuala Lumpur (320) ⚠️ | Kuala Lumpur | 1 |
| Bois de Petaling Jaya (57) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (327) ⚠️ | Kuala Lumpur | 1 |
| Bois de Petaling Jaya (58) ⚠️ | Petaling Jaya | 1 |
| Forêt de Kuala Lumpur (79) ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (172) ⚠️ | Shah Alam | 1 |
| Bois de Selayang (51) ⚠️ | Selayang | 1 |
| Bois de Selayang (52) ⚠️ | Selayang | 1 |
| Bois de Selayang (55) ⚠️ | Selayang | 1 |
| Bois de Selayang (56) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (345) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (60) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (61) ⚠️ | Subang Jaya | 1 |
| Bois de Shah Alam (79) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (81) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (84) ⚠️ | Shah Alam | 1 |
| Bois de Shah Alam (86) ⚠️ | Shah Alam | 1 |
| Taman Warisan ⚠️ | Shah Alam | 1 |
| Bois de Selayang (59) ⚠️ | Selayang | 1 |
| Bois de Selayang (60) ⚠️ | Selayang | 1 |
| Bois de Petaling Jaya (59) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (352) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (358) ⚠️ | Kuala Lumpur | 1 |
| Pusat Rekreasi Bahagian Segambut ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (361) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (91) ⚠️ | Shah Alam | 1 |
| Parc de Kuala Lumpur (106) ⚠️ | Kuala Lumpur | 1 |
| Parc de Ampang Jaya (37) ⚠️ | Ampang Jaya | 1 |
| Forêt de Kuala Lumpur (81) ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (82) ⚠️ | Kuala Lumpur | 1 |
| Bois de Ampang Jaya (24) ⚠️ | Ampang Jaya | 1 |
| Bois de Ampang Jaya (30) ⚠️ | Ampang Jaya | 1 |
| Parc de Selayang (51) ⚠️ | Selayang | 1 |
| Bois de Shah Alam (92) ⚠️ | Shah Alam | 1 |
| Parc de Selayang (52) ⚠️ | Selayang | 1 |
| Bois de Kuala Lumpur (366) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (372) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (381) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (64) ⚠️ | Subang Jaya | 1 |
| Bois de Shah Alam (97) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (384) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (99) ⚠️ | Shah Alam | 1 |
| Parc de Shah Alam (178) ⚠️ | Shah Alam | 1 |
| Bois de Subang Jaya (65) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (391) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (395) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (400) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (402) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (406) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (412) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (413) ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (180) ⚠️ | Shah Alam | 1 |
| Bois de Subang Jaya (68) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (72) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (73) ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (418) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (423) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (427) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (428) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (432) ⚠️ | Kuala Lumpur | 1 |
| BK2 Park ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (433) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (102) ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (440) ⚠️ | Kuala Lumpur | 1 |
| Bois de Shah Alam (105) ⚠️ | Shah Alam | 1 |
| Bois de Ampang Jaya (31) ⚠️ | Ampang Jaya | 1 |
| Bois de Ampang Jaya (32) ⚠️ | Ampang Jaya | 1 |
| Bois de Subang Jaya (76) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (78) ⚠️ | Subang Jaya | 1 |
| University Square ⚠️ | Subang Jaya | 1 |
| Bois de Kuala Lumpur (446) ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (188) ⚠️ | Shah Alam | 1 |
| Bois de Petaling Jaya (68) ⚠️ | Petaling Jaya | 1 |
| Trees ⚠️ | Shah Alam | 1 |
| Bois de Kuala Lumpur (455) ⚠️ | Kuala Lumpur | 1 |
| National Science Centre Park ⚠️ | Kuala Lumpur | 1 |
| Parc de Shah Alam (190) ⚠️ | Shah Alam | 1 |
| Island of Life Wetland ⚠️ | Shah Alam | 1 |
| Parc de Petaling Jaya (61) ⚠️ | Petaling Jaya | 1 |
| Parc de Petaling Jaya (66) ⚠️ | Petaling Jaya | 1 |
| Bois de Kuala Lumpur (457) ⚠️ | Kuala Lumpur | 1 |
| Bois de Kuala Lumpur (458) ⚠️ | Kuala Lumpur | 1 |
| Bois de Subang Jaya (84) ⚠️ | Subang Jaya | 1 |
| Bois de Subang Jaya (85) ⚠️ | Subang Jaya | 1 |
| Parc de Shah Alam (193) ⚠️ | Shah Alam | 1 |
| Taman Rimba Kiara ⚠️ | Kuala Lumpur | 1 |
| Forêt de Kuala Lumpur (90) ⚠️ | Kuala Lumpur | 1 |

1 346 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1930 parc(s) hors de la fenêtre 10–125 cellules (1921 trop petit(s), 9 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 204 |
| airport | 113 |
| prison | 46 |
| **Total déclaré** | **363** |
| dont dans une zone de ce territoire | 272 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Shah Alam | 152 |
| Kuala Lumpur | 94 |
| Selayang | 20 |
| Subang Jaya | 6 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
