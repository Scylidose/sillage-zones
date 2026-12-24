# Andorre

Pack `ad-andorre` · version 1.1.0 · grille 200 m · Andorre

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 21 433 |
| dont restreintes (aéroport, militaire, prison) | 0 |
| dont sans chemin (aucune voie à moins de 60 m) | 5 161 |
| dont en forêt, sans chemin non plus | 3 658 |
| dont traversées par un cours d'eau, sans chemin non plus | 526 |
| Cellules retirées par le masque d'eau | 114 |
| Villes | 7 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 981 |
| Repères pratiques | 1 035 |
| Lignes de transport en commun | 17 |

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
| Canillo | 5 017 | 34 | 4 983 | 0 | **4 983** | 1 608 (32 %) | 162 |
| Ordino | 3 923 | 15 | 3 908 | 0 | **3 908** | 1 091 (28 %) | 97 |
| Encamp | 3 800 | 39 | 3 761 | 0 | **3 761** | 1 104 (29 %) | 71 |
| La Massana | 2 976 | 9 | 2 967 | 0 | **2 967** | 311 (10 %) | 151 |
| Sant Julià de Lòria | 2 511 | 5 | 2 506 | 0 | **2 506** | 248 (10 %) | 68 |
| Escaldes-Engordany | 2 193 | 6 | 2 187 | 0 | **2 187** | 681 (31 %) | 241 |
| Andorra la Vella | 1 127 | 6 | 1 121 | 0 | **1 121** | 118 (11 %) | 185 |

## Parcs (981)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Ordino (9) ⚠️ | Ordino | 536 |
| Forêt de Ordino (13) ⚠️ | Ordino | 536 |
| Forêt de Encamp (29) ⚠️ | Encamp | 430 |
| Forêt de Ordino (12) ⚠️ | Ordino | 404 |
| Forêt de Andorra la Vella (62) ⚠️ | Andorra la Vella | 389 |
| Forêt de La Massana (25) ⚠️ | La Massana | 368 |
| Forêt de Sant Julià de Lòria (10) ⚠️ | Sant Julià de Lòria | 334 |
| Forêt de Escaldes-Engordany (32) ⚠️ | Escaldes-Engordany | 326 |
| Forêt de Sant Julià de Lòria (9) ⚠️ | Sant Julià de Lòria | 270 |
| Bois de Canillo (40) ⚠️ | Canillo | 252 |
| Bois de Escaldes-Engordany (198) ⚠️ | Escaldes-Engordany | 220 |
| Forêt de Encamp (28) ⚠️ | Encamp | 202 |
| Forêt de Canillo (124) ⚠️ | Canillo | 191 |
| Forêt de Andorra la Vella ⚠️ | Andorra la Vella | 175 |
| Forêt de Sant Julià de Lòria (11) ⚠️ | Sant Julià de Lòria | 174 |
| Forêt de Escaldes-Engordany (35) ⚠️ | Escaldes-Engordany | 173 |
| Forêt de Ordino (8) ⚠️ | Ordino | 167 |
| Forêt de Ordino (30) ⚠️ | Ordino | 164 |
| Forêt de La Massana (27) ⚠️ | La Massana | 161 |
| Forêt de Canillo (5) ⚠️ | Canillo | 153 |
| Forêt de Escaldes-Engordany (34) ⚠️ | Escaldes-Engordany | 139 |
| Forêt de Ordino (10) ⚠️ | Ordino | 128 |
| Forêt de La Massana (2) | La Massana | 118 |
| Bois de La Massana (105) | La Massana | 115 |
| Forêt de La Massana | La Massana | 94 |
| Forêt de Sant Julià de Lòria (2) | Sant Julià de Lòria | 92 |
| Forêt de Canillo (119) | Canillo | 90 |
| Forêt de Ordino (11) | Ordino | 86 |
| Forêt de La Massana (24) | La Massana | 85 |
| Forêt de Sant Julià de Lòria (19) | Sant Julià de Lòria | 79 |
| Bois de Canillo | Canillo | 69 |
| Forêt de Canillo (118) | Canillo | 61 |
| Forêt de La Massana (29) | La Massana | 61 |
| Forêt de Sant Julià de Lòria (5) | Sant Julià de Lòria | 60 |
| Forêt de La Massana (34) | La Massana | 58 |
| Forêt de Sant Julià de Lòria | Sant Julià de Lòria | 57 |
| Forêt de Sant Julià de Lòria (28) | Sant Julià de Lòria | 57 |
| Forêt de Escaldes-Engordany (33) | Escaldes-Engordany | 53 |
| Forêt de Sant Julià de Lòria (27) | Sant Julià de Lòria | 53 |
| Bosc de Padern | La Massana | 52 |
| Forêt de Encamp (12) | Encamp | 48 |
| Forêt de Canillo (120) | Canillo | 48 |
| Bois de Andorra la Vella (107) | Andorra la Vella | 44 |
| Forêt de Sant Julià de Lòria (3) | Sant Julià de Lòria | 43 |
| Forêt de Sant Julià de Lòria (25) | Sant Julià de Lòria | 43 |
| Forêt de Canillo (123) | Canillo | 36 |
| Forêt de La Massana (33) | La Massana | 32 |
| Bosc de la Caülla | Andorra la Vella | 31 |
| Forêt de Ordino (16) | Ordino | 31 |
| Forêt de Encamp | Encamp | 30 |
| Bosc de l'Avier | Andorra la Vella | 30 |
| Bosc de la Quera | La Massana | 30 |
| Bosc dels Maians | Andorra la Vella | 29 |
| Bois de La Massana (102) | La Massana | 28 |
| Forêt de Canillo (19) | Canillo | 27 |
| Bois de Encamp (35) | Encamp | 27 |
| Forêt de Canillo (4) | Canillo | 25 |
| Bois de Sant Julià de Lòria (9) | Sant Julià de Lòria | 25 |
| Bosc Negre | Andorra la Vella | 24 |
| Forêt de Canillo (6) | Canillo | 22 |
| Bosc de la Bartra | Andorra la Vella | 22 |
| Bosc de Llevat | La Massana | 22 |
| Bois de Ordino (45) | Ordino | 21 |
| Forêt de La Massana (31) | La Massana | 20 |
| Forêt de La Massana (32) | La Massana | 20 |
| Forêt de Ordino (17) | Ordino | 20 |
| Forêt de Canillo (79) | Canillo | 19 |
| Bois de Sant Julià de Lòria (11) | Sant Julià de Lòria | 19 |
| Forêt de Encamp (2) | Encamp | 18 |
| Forêt de Canillo (20) | Canillo | 18 |
| Forêt de Encamp (13) | Encamp | 18 |
| Bois de Sant Julià de Lòria (5) | Sant Julià de Lòria | 18 |
| Forêt de Sant Julià de Lòria (7) | Sant Julià de Lòria | 18 |
| Forêt de Andorra la Vella (63) | Andorra la Vella | 18 |
| Forêt de La Massana (7) | La Massana | 17 |
| Forêt de Encamp (16) | Encamp | 17 |
| Bois de La Massana (104) | La Massana | 17 |
| Bois de La Massana (35) | La Massana | 16 |
| Bois de Sant Julià de Lòria (18) | Sant Julià de Lòria | 16 |
| Forêt de Canillo (35) | Canillo | 15 |
| Bois de Escaldes-Engordany (7) | Escaldes-Engordany | 15 |
| Bois de Sant Julià de Lòria (17) | Sant Julià de Lòria | 15 |
| Forêt de La Massana (23) | La Massana | 14 |
| Bois de Escaldes-Engordany (197) | Escaldes-Engordany | 14 |
| Bois de Canillo (15) | Canillo | 13 |
| Bois de Sant Julià de Lòria (16) | Sant Julià de Lòria | 13 |
| Bois de Escaldes-Engordany (202) | Escaldes-Engordany | 13 |
| Forêt de Canillo (7) | Canillo | 12 |
| Forêt de Encamp (4) | Encamp | 12 |
| Bosc de la Bixellosa | La Massana | 12 |
| Forêt de Sant Julià de Lòria (20) | Sant Julià de Lòria | 12 |
| Bois de La Massana (2) | La Massana | 11 |
| Forêt de Canillo (17) | Canillo | 11 |
| Forêt de Canillo (21) | Canillo | 11 |
| Forêt de La Massana (20) | La Massana | 11 |
| Forêt de La Massana (6) | La Massana | 10 |
| Forêt de Canillo (36) | Canillo | 10 |
| Forêt de Encamp (11) | Encamp | 10 |
| Forêt de La Massana (19) | La Massana | 10 |
| Bosc de Coma | La Massana | 10 |
| Bois de La Massana (38) ⚠️ | La Massana | 9 |
| Bois de Andorra la Vella (75) ⚠️ | Andorra la Vella | 9 |
| Bois de Encamp (9) ⚠️ | Encamp | 9 |
| Bois de Encamp (19) ⚠️ | Encamp | 9 |
| Forêt de Canillo (77) ⚠️ | Canillo | 8 |
| Bois de Escaldes-Engordany (2) ⚠️ | Escaldes-Engordany | 8 |
| Forêt de La Massana (9) ⚠️ | La Massana | 8 |
| Bois de Andorra la Vella (76) ⚠️ | Andorra la Vella | 8 |
| Bois de La Massana (72) ⚠️ | La Massana | 8 |
| Forêt de La Massana (21) ⚠️ | La Massana | 8 |
| Forêt de Ordino (26) ⚠️ | Ordino | 8 |
| Bois de Encamp (37) ⚠️ | Encamp | 8 |
| Forêt de Canillo (18) ⚠️ | Canillo | 7 |
| Forêt de Canillo (29) ⚠️ | Canillo | 7 |
| Forêt de Encamp (7) ⚠️ | Encamp | 7 |
| Bois de Andorra la Vella (90) ⚠️ | Andorra la Vella | 7 |
| Bosc del Felegrill ⚠️ | La Massana | 7 |
| Bois de Sant Julià de Lòria (6) ⚠️ | Sant Julià de Lòria | 7 |
| Bois de Escaldes-Engordany (200) ⚠️ | Escaldes-Engordany | 7 |
| Forêt de Sant Julià de Lòria (15) ⚠️ | Sant Julià de Lòria | 7 |
| Forêt de Ordino (28) ⚠️ | Ordino | 7 |
| Forêt de Ordino (29) ⚠️ | Ordino | 7 |
| Bois de Canillo (2) ⚠️ | Canillo | 6 |
| Forêt de Canillo (46) ⚠️ | Canillo | 6 |
| Forêt de Ordino (2) ⚠️ | Ordino | 6 |
| Forêt de Ordino (3) ⚠️ | Ordino | 6 |
| Bois de Andorra la Vella (77) ⚠️ | Andorra la Vella | 6 |
| Bosquet de la Plana ⚠️ | Andorra la Vella | 6 |
| Bois de Andorra la Vella (78) ⚠️ | Andorra la Vella | 6 |
| Bois de Andorra la Vella (79) ⚠️ | Andorra la Vella | 6 |
| Bois de Ordino (47) ⚠️ | Ordino | 6 |
| Bois de Sant Julià de Lòria (32) ⚠️ | Sant Julià de Lòria | 6 |
| Forêt de Sant Julià de Lòria (18) ⚠️ | Sant Julià de Lòria | 6 |
| Forêt de Canillo (22) ⚠️ | Canillo | 5 |
| Bois de Escaldes-Engordany (8) ⚠️ | Escaldes-Engordany | 5 |
| Bois de Ordino (44) ⚠️ | Ordino | 5 |
| Bois de Encamp (23) ⚠️ | Encamp | 5 |
| Bois de Ordino (60) ⚠️ | Ordino | 5 |
| Bois de Escaldes-Engordany (199) ⚠️ | Escaldes-Engordany | 5 |
| Bois de Ordino (62) ⚠️ | Ordino | 5 |
| Forêt de La Massana (28) ⚠️ | La Massana | 5 |
| Forêt de Ordino (24) ⚠️ | Ordino | 5 |
| Bois de La Massana (24) ⚠️ | La Massana | 4 |
| Bois de La Massana (30) ⚠️ | La Massana | 4 |
| Forêt de Canillo (11) ⚠️ | Canillo | 4 |
| Forêt de Canillo (15) ⚠️ | Canillo | 4 |
| Forêt de Canillo (32) ⚠️ | Canillo | 4 |
| Forêt de Canillo (50) ⚠️ | Canillo | 4 |
| Forêt de Canillo (55) ⚠️ | Canillo | 4 |
| Bois de Andorra la Vella (39) ⚠️ | Andorra la Vella | 4 |
| Forêt de Andorra la Vella (7) ⚠️ | Andorra la Vella | 4 |
| Forêt de Andorra la Vella (16) ⚠️ | Andorra la Vella | 4 |
| Bois de Andorra la Vella (84) ⚠️ | Sant Julià de Lòria | 4 |
| Bois de La Massana (74) ⚠️ | La Massana | 4 |
| Bois de Encamp (12) ⚠️ | Encamp | 4 |
| Bois de Ordino (43) ⚠️ | Ordino | 4 |
| Bois de Encamp (27) ⚠️ | Encamp | 4 |
| Bois de Sant Julià de Lòria (31) ⚠️ | Sant Julià de Lòria | 4 |
| Forêt de La Massana (26) ⚠️ | La Massana | 4 |
| Forêt de Canillo (122) ⚠️ | Canillo | 4 |
| Forêt de Canillo (3) ⚠️ | Canillo | 3 |
| Bois de La Massana ⚠️ | La Massana | 3 |
| Forêt de La Massana (4) ⚠️ | La Massana | 3 |
| Forêt de La Massana (5) ⚠️ | La Massana | 3 |
| Forêt de Canillo (42) ⚠️ | Canillo | 3 |
| Forêt de Encamp (6) ⚠️ | Encamp | 3 |
| Forêt de Canillo (73) ⚠️ | Canillo | 3 |
| Forêt de Canillo (89) ⚠️ | Canillo | 3 |
| Bois de Escaldes-Engordany ⚠️ | Escaldes-Engordany | 3 |
| Bois de Canillo (7) ⚠️ | Canillo | 3 |
| Forêt de Escaldes-Engordany (5) ⚠️ | Escaldes-Engordany | 3 |
| Bois de Sant Julià de Lòria (14) ⚠️ | Sant Julià de Lòria | 3 |
| Bois de La Massana (99) ⚠️ | La Massana | 3 |
| Bois de Ordino (52) ⚠️ | Ordino | 3 |
| Bois de Escaldes-Engordany (196) ⚠️ | Escaldes-Engordany | 3 |
| Bois de Andorra la Vella (104) ⚠️ | Andorra la Vella | 3 |
| Forêt de Sant Julià de Lòria (12) ⚠️ | Sant Julià de Lòria | 3 |
| Forêt de Ordino (21) ⚠️ | Ordino | 3 |
| Forêt de Encamp (30) ⚠️ | Encamp | 3 |
| Forêt de Sant Julià de Lòria (31) ⚠️ | Sant Julià de Lòria | 3 |
| Forêt de Canillo (2) ⚠️ | Canillo | 2 |
| Bois de La Massana (3) ⚠️ | La Massana | 2 |
| Bois de La Massana (9) ⚠️ | La Massana | 2 |
| Bois de La Massana (11) ⚠️ | La Massana | 2 |
| Bois de La Massana (22) ⚠️ | La Massana | 2 |
| Forêt de Canillo (10) ⚠️ | Canillo | 2 |
| Forêt de Canillo (24) ⚠️ | Canillo | 2 |
| Forêt de Canillo (30) ⚠️ | Canillo | 2 |
| Forêt de Canillo (31) ⚠️ | Canillo | 2 |
| Forêt de Canillo (47) ⚠️ | Canillo | 2 |
| Forêt de Canillo (49) ⚠️ | Canillo | 2 |
| Forêt de Canillo (52) ⚠️ | Canillo | 2 |
| Forêt de Canillo (69) ⚠️ | Canillo | 2 |
| Forêt de Canillo (80) ⚠️ | Canillo | 2 |
| Forêt de Canillo (84) ⚠️ | Canillo | 2 |
| Forêt de Canillo (86) ⚠️ | Canillo | 2 |
| Forêt de Canillo (92) ⚠️ | Canillo | 2 |
| Forêt de Canillo (96) ⚠️ | Canillo | 2 |
| Bois de Sant Julià de Lòria ⚠️ | Sant Julià de Lòria | 2 |
| Bois de Encamp (2) ⚠️ | Encamp | 2 |
| Forêt de La Massana (8) ⚠️ | La Massana | 2 |
| Forêt de Ordino ⚠️ | Ordino | 2 |
| Bois de Escaldes-Engordany (3) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Andorra la Vella (35) ⚠️ | Andorra la Vella | 2 |
| Bois de Andorra la Vella (37) ⚠️ | Andorra la Vella | 2 |
| Bois de Andorra la Vella (41) ⚠️ | Andorra la Vella | 2 |
| Bois de Andorra la Vella (56) ⚠️ | Andorra la Vella | 2 |
| Forêt de Andorra la Vella (21) ⚠️ | Andorra la Vella | 2 |
| Forêt de Escaldes-Engordany (13) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Escaldes-Engordany (25) ⚠️ | Escaldes-Engordany | 2 |
| Bois de La Massana (78) ⚠️ | La Massana | 2 |
| Bois de Escaldes-Engordany (43) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Escaldes-Engordany (63) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Escaldes-Engordany (144) ⚠️ | Escaldes-Engordany | 2 |
| Forêt de Encamp (14) ⚠️ | Encamp | 2 |
| Forêt de Encamp (15) ⚠️ | Encamp | 2 |
| Bois de Encamp (8) ⚠️ | Encamp | 2 |
| Forêt de La Massana (22) ⚠️ | La Massana | 2 |
| Bois de La Massana (93) ⚠️ | La Massana | 2 |
| Forêt de Canillo (100) ⚠️ | Canillo | 2 |
| Bois de Sant Julià de Lòria (15) ⚠️ | Sant Julià de Lòria | 2 |
| Bois de Escaldes-Engordany (187) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Encamp (11) ⚠️ | Encamp | 2 |
| Bois de Encamp (20) ⚠️ | Encamp | 2 |
| Bois de Sant Julià de Lòria (20) ⚠️ | Sant Julià de Lòria | 2 |
| Bois de Canillo (26) ⚠️ | Canillo | 2 |
| Bois de Encamp (28) ⚠️ | Encamp | 2 |
| Bois de Encamp (29) ⚠️ | Encamp | 2 |
| Bois de Encamp (33) ⚠️ | Encamp | 2 |
| Bois de Sant Julià de Lòria (26) ⚠️ | Sant Julià de Lòria | 2 |
| Bois de La Massana (103) ⚠️ | La Massana | 2 |
| Bois de Andorra la Vella (108) ⚠️ | Andorra la Vella | 2 |
| Forêt de La Massana (30) ⚠️ | La Massana | 2 |
| Forêt de Sant Julià de Lòria (17) ⚠️ | Sant Julià de Lòria | 2 |
| Forêt de Sant Julià de Lòria (23) ⚠️ | Sant Julià de Lòria | 2 |
| Forêt de Ordino (25) ⚠️ | Ordino | 2 |
| Bois de Escaldes-Engordany (201) ⚠️ | Escaldes-Engordany | 2 |
| Bois de Encamp (36) ⚠️ | Encamp | 2 |
| Parc Central ⚠️ | Andorra la Vella | 1 |
| Forêt de Canillo ⚠️ | Canillo | 1 |
| Bois de La Massana (4) ⚠️ | La Massana | 1 |
| Bois de La Massana (8) ⚠️ | La Massana | 1 |
| Forêt de Sant Julià de Lòria (4) ⚠️ | Sant Julià de Lòria | 1 |
| Forêt de Canillo (9) ⚠️ | Canillo | 1 |
| Bois de La Massana (13) ⚠️ | La Massana | 1 |
| Bois de La Massana (15) ⚠️ | La Massana | 1 |
| Bois de La Massana (18) ⚠️ | La Massana | 1 |
| Bois de La Massana (21) ⚠️ | La Massana | 1 |
| Bois de La Massana (27) ⚠️ | La Massana | 1 |
| Bois de La Massana (29) ⚠️ | La Massana | 1 |
| Bois de La Massana (31) ⚠️ | La Massana | 1 |
| Bois de La Massana (36) ⚠️ | La Massana | 1 |
| Forêt de Canillo (12) ⚠️ | Canillo | 1 |
| Forêt de Canillo (13) ⚠️ | Canillo | 1 |
| Forêt de Canillo (14) ⚠️ | Canillo | 1 |
| Forêt de Canillo (16) ⚠️ | Canillo | 1 |
| Forêt de Canillo (23) ⚠️ | Canillo | 1 |
| Forêt de Canillo (27) ⚠️ | Canillo | 1 |
| Forêt de Canillo (44) ⚠️ | Canillo | 1 |
| Forêt de Canillo (48) ⚠️ | Canillo | 1 |
| Forêt de Canillo (51) ⚠️ | Canillo | 1 |
| Forêt de Canillo (68) ⚠️ | Canillo | 1 |
| Forêt de Canillo (72) ⚠️ | Canillo | 1 |
| Forêt de Canillo (74) ⚠️ | Canillo | 1 |
| Forêt de Canillo (78) ⚠️ | Canillo | 1 |
| Forêt de Canillo (81) ⚠️ | Canillo | 1 |
| Forêt de Canillo (83) ⚠️ | Canillo | 1 |
| Forêt de Canillo (85) ⚠️ | Canillo | 1 |
| Forêt de Canillo (88) ⚠️ | Canillo | 1 |
| Forêt de Escaldes-Engordany (2) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de Escaldes-Engordany (3) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de Escaldes-Engordany (4) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de Canillo (93) ⚠️ | Canillo | 1 |
| Forêt de Canillo (95) ⚠️ | Canillo | 1 |
| Bois de Encamp ⚠️ | Encamp | 1 |
| Bois de Escaldes-Engordany (6) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de La Massana (11) ⚠️ | Ordino | 1 |
| Bois de La Massana (42) ⚠️ | La Massana | 1 |
| Bois de La Massana (44) ⚠️ | La Massana | 1 |
| Farga Rossell ⚠️ | La Massana | 1 |
| Plaça Lidia Armengol ⚠️ | Andorra la Vella | 1 |
| Forêt de Andorra la Vella (2) ⚠️ | Andorra la Vella | 1 |
| Forêt de Andorra la Vella (6) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (31) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (34) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (40) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (52) ⚠️ | Andorra la Vella | 1 |
| Forêt de Andorra la Vella (8) ⚠️ | Andorra la Vella | 1 |
| Forêt de Escaldes-Engordany (6) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de Escaldes-Engordany (7) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Andorra la Vella (80) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (89) ⚠️ | Andorra la Vella | 1 |
| Bois de Escaldes-Engordany (13) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (21) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (22) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (23) ⚠️ | Escaldes-Engordany | 1 |
| Bois de La Massana (79) ⚠️ | La Massana | 1 |
| Bois de La Massana (80) ⚠️ | La Massana | 1 |
| Bois de La Massana (82) ⚠️ | La Massana | 1 |
| Bois de Ordino (11) ⚠️ | Ordino | 1 |
| Bois de Ordino (31) ⚠️ | Ordino | 1 |
| Forêt de Andorra la Vella (27) ⚠️ | Andorra la Vella | 1 |
| Bois de Escaldes-Engordany (29) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (51) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (60) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (75) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Andorra la Vella (102) ⚠️ | Andorra la Vella | 1 |
| Bois de Andorra la Vella (103) ⚠️ | Andorra la Vella | 1 |
| Bois de Escaldes-Engordany (142) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (143) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (168) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (169) ⚠️ | Escaldes-Engordany | 1 |
| Forêt de Encamp (17) ⚠️ | Encamp | 1 |
| Bois de Encamp (7) ⚠️ | Encamp | 1 |
| Forêt de Ordino (4) ⚠️ | Ordino | 1 |
| Bois de Sant Julià de Lòria (4) ⚠️ | Sant Julià de Lòria | 1 |
| Forêt de Encamp (20) ⚠️ | Encamp | 1 |
| Bois de La Massana (94) ⚠️ | La Massana | 1 |
| Bois de La Massana (96) ⚠️ | La Massana | 1 |
| Bois de Canillo (11) ⚠️ | Canillo | 1 |
| Bois de Canillo (13) ⚠️ | Canillo | 1 |
| Bois de Canillo (14) ⚠️ | Canillo | 1 |
| Bois de La Massana (100) ⚠️ | La Massana | 1 |
| Bois de Canillo (17) ⚠️ | Canillo | 1 |
| Bois de Canillo (18) ⚠️ | Canillo | 1 |
| Parc de Encamp (2) ⚠️ | Encamp | 1 |
| Bois de Encamp (13) ⚠️ | Encamp | 1 |
| Bois de Encamp (16) ⚠️ | Encamp | 1 |
| Bois de Sant Julià de Lòria (19) ⚠️ | Sant Julià de Lòria | 1 |
| Bois de Encamp (18) ⚠️ | Encamp | 1 |
| Bois de Encamp (21) ⚠️ | Encamp | 1 |
| Bois de Canillo (21) ⚠️ | Canillo | 1 |
| Bois de Sant Julià de Lòria (21) ⚠️ | Sant Julià de Lòria | 1 |
| Bois de Sant Julià de Lòria (22) ⚠️ | Sant Julià de Lòria | 1 |
| Bois de La Massana (101) ⚠️ | La Massana | 1 |
| Bois de Escaldes-Engordany (191) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Canillo (28) ⚠️ | Canillo | 1 |
| Bois de Canillo (29) ⚠️ | Canillo | 1 |
| Bois de Canillo (30) ⚠️ | Canillo | 1 |
| Bois de Escaldes-Engordany (193) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Ordino (49) ⚠️ | Ordino | 1 |
| Bois de Ordino (51) ⚠️ | Ordino | 1 |
| Bois de Canillo (34) ⚠️ | Canillo | 1 |
| Bois de Encamp (32) ⚠️ | Encamp | 1 |
| Bois de Escaldes-Engordany (194) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Escaldes-Engordany (195) ⚠️ | Escaldes-Engordany | 1 |
| Bois de Encamp (34) ⚠️ | Encamp | 1 |
| Forêt de Canillo (112) ⚠️ | Canillo | 1 |
| Forêt de Canillo (113) ⚠️ | Canillo | 1 |
| Bois de Sant Julià de Lòria (33) ⚠️ | Andorra la Vella | 1 |
| Bois de Ordino (53) ⚠️ | Ordino | 1 |
| Bois de Ordino (54) ⚠️ | Ordino | 1 |
| Bois de Canillo (36) ⚠️ | Canillo | 1 |
| Bois de Andorra la Vella (105) ⚠️ | Andorra la Vella | 1 |
| Bois de Ordino (55) ⚠️ | Ordino | 1 |
| Bois de Ordino (56) ⚠️ | Ordino | 1 |
| Forêt de Encamp (26) ⚠️ | Encamp | 1 |
| Forêt de Canillo (117) ⚠️ | Canillo | 1 |
| Bois de Ordino (61) ⚠️ | Ordino | 1 |
| Forêt de Sant Julià de Lòria (21) ⚠️ | Sant Julià de Lòria | 1 |
| Forêt de Sant Julià de Lòria (24) ⚠️ | Sant Julià de Lòria | 1 |
| Forêt de Ordino (14) ⚠️ | Ordino | 1 |
| Forêt de Ordino (15) ⚠️ | Ordino | 1 |
| Forêt de Ordino (18) ⚠️ | Ordino | 1 |
| Forêt de Ordino (20) ⚠️ | Ordino | 1 |
| Forêt de Ordino (22) ⚠️ | Ordino | 1 |
| Forêt de Ordino (23) ⚠️ | Ordino | 1 |
| Forêt de Ordino (27) ⚠️ | Ordino | 1 |
| Forêt de Sant Julià de Lòria (29) ⚠️ | Sant Julià de Lòria | 1 |
| Forêt de Sant Julià de Lòria (30) ⚠️ | Sant Julià de Lòria | 1 |

611 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 903 parc(s) hors de la fenêtre 10–125 cellules (881 trop petit(s), 22 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 0 |
| military | 0 |
| prison | 0 |
| **Total déclaré** | **0** |
| dont dans une zone de ce territoire | 0 |


---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
