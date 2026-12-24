# Malacca

Pack `my-melaka` · version 1.1.0 · grille 200 m · Malaisie › Malacca

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 41 708 |
| dont restreintes (aéroport, militaire, prison) | 530 |
| dont sans chemin (aucune voie à moins de 60 m) | 13 278 |
| dont en forêt, sans chemin non plus | 1 021 |
| dont traversées par un cours d'eau, sans chemin non plus | 361 |
| Cellules retirées par le masque d'eau | 937 |
| Villes | 3 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 262 |
| Repères pratiques | 1 764 |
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

## Villes (3)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jasin District | 17 372 | 165 | 17 207 | 0 | **17 207** | 7 106 (41 %) | 16 |
| Alor Gajah | 16 929 | 214 | 16 715 | 321 | **16 394** | 5 652 (34 %) | 94 |
| Central Malacca | 8 344 | 558 | 7 786 | 209 | **7 577** | 520 (7 %) | 147 |

## Parcs (262)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Hutan Simpan Kekal Bukit Sedanan ⚠️ | Jasin District | 382 |
| Hutan Simpan Kekal Bukit Senggeh ⚠️ | Jasin District | 367 |
| Hutan Simpan Kekal Batang Melaka ⚠️ | Jasin District | 334 |
| Bois de Alor Gajah (13) | Alor Gajah | 72 |
| Forêt de Alor Gajah (5) | Alor Gajah | 58 |
| Forêt de Alor Gajah (3) | Alor Gajah | 41 |
| Forêt de Alor Gajah (6) | Alor Gajah | 40 |
| Bois de Alor Gajah (16) | Alor Gajah | 39 |
| Forêt de Alor Gajah (7) | Alor Gajah | 38 |
| Bois de Alor Gajah (40) | Alor Gajah | 36 |
| Forêt de Alor Gajah | Alor Gajah | 30 |
| Bois de Alor Gajah | Alor Gajah | 22 |
| Bois de Central Malacca (54) | Central Malacca | 20 |
| Hutan Simpan Kekal Bukit Beruang | Central Malacca | 19 |
| Forêt de Central Malacca (2) | Central Malacca | 17 |
| Bois de Alor Gajah (38) | Alor Gajah | 16 |
| Hutan Rekreasi Ayer Keroh | Central Malacca | 15 |
| Bois de Alor Gajah (42) | Alor Gajah | 15 |
| Forêt de Central Malacca | Central Malacca | 14 |
| Bois de Alor Gajah (15) ⚠️ | Alor Gajah | 9 |
| Forêt de Alor Gajah (9) ⚠️ | Alor Gajah | 9 |
| Bois de Jasin District ⚠️ | Jasin District | 7 |
| Bois de Alor Gajah (39) ⚠️ | Alor Gajah | 7 |
| Bois de Alor Gajah (14) ⚠️ | Alor Gajah | 6 |
| Forêt de Alor Gajah (8) ⚠️ | Alor Gajah | 6 |
| Bois de Alor Gajah (2) ⚠️ | Alor Gajah | 5 |
| Bois de Central Malacca (35) ⚠️ | Central Malacca | 5 |
| Forêt de Alor Gajah (22) ⚠️ | Alor Gajah | 5 |
| Bois de Central Malacca (23) ⚠️ | Central Malacca | 4 |
| Melaka City Council Bukit Serindit Recreational Park ⚠️ | Central Malacca | 4 |
| Gunung Ledang Johor National Park ⚠️ | Jasin District | 4 |
| Bois de Alor Gajah (6) ⚠️ | Alor Gajah | 3 |
| Bois de Alor Gajah (18) ⚠️ | Alor Gajah | 3 |
| Bois de Central Malacca (48) ⚠️ | Central Malacca | 3 |
| Bois de Central Malacca (68) ⚠️ | Central Malacca | 3 |
| Parc de Jasin District (8) ⚠️ | Jasin District | 3 |
| Bois de Alor Gajah (41) ⚠️ | Alor Gajah | 3 |
| Bois de Alor Gajah (44) ⚠️ | Alor Gajah | 3 |
| Taman Rimba ⚠️ | Central Malacca | 2 |
| Bois de Central Malacca (3) ⚠️ | Central Malacca | 2 |
| Bois de Central Malacca (25) ⚠️ | Central Malacca | 2 |
| Bois de Alor Gajah (7) ⚠️ | Alor Gajah | 2 |
| Bois de Alor Gajah (30) ⚠️ | Alor Gajah | 2 |
| Taman Seribu Bunga ⚠️ | Central Malacca | 2 |
| Nangka Island ⚠️ | Central Malacca | 2 |
| Parc de Jasin District (9) ⚠️ | Jasin District | 2 |
| Parc de Alor Gajah ⚠️ | Alor Gajah | 1 |
| Parc de Alor Gajah (2) ⚠️ | Alor Gajah | 1 |
| Krubong Perdana Park ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (4) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (6) ⚠️ | Central Malacca | 1 |
| Forêt de Central Malacca (3) ⚠️ | Central Malacca | 1 |
| Parc de Central Malacca (5) ⚠️ | Central Malacca | 1 |
| Sentosa Temple Park ⚠️ | Central Malacca | 1 |
| Taman Seri Pandan ⚠️ | Central Malacca | 1 |
| Forbidden Garden ⚠️ | Central Malacca | 1 |
| Parc de Central Malacca (10) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (12) ⚠️ | Central Malacca | 1 |
| Taman Rekreasi Datuk Wira Poh Ah Tiam Machap ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (15) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (19) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (24) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (29) ⚠️ | Central Malacca | 1 |
| Bois de Alor Gajah (8) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (9) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (11) ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (38) ⚠️ | Central Malacca | 1 |
| Parc de Alor Gajah (5) ⚠️ | Alor Gajah | 1 |
| Parc de Jasin District ⚠️ | Jasin District | 1 |
| Parc de Alor Gajah (16) ⚠️ | Alor Gajah | 1 |
| Parc de Jasin District (5) ⚠️ | Jasin District | 1 |
| Bois de Alor Gajah (21) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (26) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (29) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (31) ⚠️ | Alor Gajah | 1 |
| Parc de Central Malacca (31) ⚠️ | Central Malacca | 1 |
| Dataran Ayer Keroh ⚠️ | Central Malacca | 1 |
| Bois de Alor Gajah (32) ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (49) ⚠️ | Central Malacca | 1 |
| Parc de Central Malacca (32) ⚠️ | Central Malacca | 1 |
| Bois de Alor Gajah (33) ⚠️ | Alor Gajah | 1 |
| Bois de Alor Gajah (34) ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (70) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (71) ⚠️ | Central Malacca | 1 |
| Bois de Central Malacca (72) ⚠️ | Central Malacca | 1 |
| Forêt de Alor Gajah (10) ⚠️ | Alor Gajah | 1 |
| Forêt de Alor Gajah (15) ⚠️ | Alor Gajah | 1 |
| Forêt de Alor Gajah (16) ⚠️ | Alor Gajah | 1 |
| Forêt de Alor Gajah (17) ⚠️ | Alor Gajah | 1 |
| Forêt de Alor Gajah (19) ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (76) ⚠️ | Central Malacca | 1 |
| ARBORETUM ⚠️ | Jasin District | 1 |
| Dodol Island ⚠️ | Central Malacca | 1 |
| Parc de Alor Gajah (22) ⚠️ | Alor Gajah | 1 |
| Bois de Central Malacca (82) ⚠️ | Alor Gajah | 1 |

167 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 246 parc(s) hors de la fenêtre 10–125 cellules (243 trop petit(s), 3 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 3 071 |
| airport | 34 |
| prison | 18 |
| **Total déclaré** | **3 123** |
| dont dans une zone de ce territoire | 530 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Alor Gajah | 321 |
| Central Malacca | 209 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
