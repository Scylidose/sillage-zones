# Singapour

Pack `sg-singapore` · version 1.1.0 · grille 200 m · Singapour

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 18 242 |
| dont restreintes (aéroport, militaire, prison) | 3 421 |
| dont sans chemin (aucune voie à moins de 60 m) | 679 |
| dont en forêt, sans chemin non plus | 171 |
| dont traversées par un cours d'eau, sans chemin non plus | 15 |
| Cellules retirées par le masque d'eau | 1 496 |
| Villes | 55 |
| Arrondissements et quartiers | 0 |
| Îles | 5 |
| Parcs | 1 973 |
| Repères pratiques | 15 583 |
| Lignes de transport en commun | 913 |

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

## Îles

| Île | Cellules | Composition |
|---|---:|---|
| Région Centre | 3 321 | somme de 22 villes |
| Région Est | 2 847 | somme de 6 villes |
| Région Nord | 3 022 | somme de 8 villes |
| Région Nord-Est | 3 039 | somme de 7 villes |
| Région Ouest | 6 014 | somme de 12 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (55)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Western Water Catchment | 1 752 | 244 | 1 508 | 997 | **511** | 3 (1 %) | 55 |
| North-Eastern Islands | 1 622 | 267 | 1 355 | 1 124 | **231** | 11 (5 %) | 79 |
| Tuas | 1 196 | 87 | 1 109 | 0 | **1 109** | 305 (28 %) | 1 |
| Western Islands | 1 135 | 43 | 1 092 | 0 | **1 092** | 118 (11 %) | 11 |
| Changi | 1 043 | 18 | 1 025 | 591 | **434** | 91 (21 %) | 38 |
| Central Water Catchment | 933 | 196 | 737 | 44 | **693** | 1 (0 %) | 50 |
| Queenstown | 547 | 0 | 547 | 0 | **547** |  | 111 |
| Bedok | 542 | 26 | 516 | 4 | **512** |  | 109 |
| Tampines | 519 | 12 | 507 | 0 | **507** |  | 83 |
| Bukit Timah | 442 | 1 | 441 | 5 | **436** |  | 79 |
| Yishun | 526 | 87 | 439 | 41 | **398** | 3 (1 %) | 111 |
| Lim Chu Kang | 441 | 59 | 382 | 48 | **334** | 10 (3 %) | 33 |
| Sungei Kadut | 445 | 65 | 380 | 29 | **351** | 3 (1 %) | 84 |
| Pasir Ris | 399 | 31 | 368 | 16 | **352** | 5 (1 %) | 29 |
| Jurong East | 459 | 92 | 367 | 0 | **367** |  | 34 |
| Jurong West | 369 | 3 | 366 | 30 | **336** |  | 37 |
| Bukit Merah | 360 | 1 | 359 | 0 | **359** | 1 (0 %) | 46 |
| Ang Mo Kio | 349 | 0 | 349 | 11 | **338** | 2 (1 %) | 62 |
| Hougang | 348 | 6 | 342 | 0 | **342** | 3 (1 %) | 44 |
| Woodlands | 340 | 1 | 339 | 0 | **339** |  | 43 |
| Sembawang | 320 | 10 | 310 | 12 | **298** |  | 38 |
| Pioneer | 309 | 1 | 308 | 15 | **293** |  | 1 |
| Mandai | 300 | 1 | 299 | 156 | **143** |  | 11 |
| Paya Lebar | 295 | 10 | 285 | 168 | **117** | 2 (2 %) | 5 |
| Bukit Batok | 279 | 3 | 276 | 36 | **240** |  | 38 |
| Sengkang | 271 | 5 | 266 | 0 | **266** |  | 50 |
| Serangoon | 258 | 1 | 257 | 0 | **257** |  | 47 |
| Seletar | 277 | 22 | 255 | 50 | **205** | 2 (1 %) | 30 |
| Geylang | 242 | 3 | 239 | 0 | **239** |  | 32 |
| Clementi | 237 | 8 | 229 | 5 | **224** |  | 61 |
| Novena | 227 | 1 | 226 | 0 | **226** |  | 36 |
| Bukit Panjang | 226 | 3 | 223 | 0 | **223** |  | 47 |
| Punggol | 233 | 18 | 215 | 0 | **215** |  | 53 |
| Boon Lay | 207 | 2 | 205 | 0 | **205** | 12 (6 %) | 8 |
| Toa Payoh | 206 | 1 | 205 | 6 | **199** |  | 39 |
| Kallang | 217 | 23 | 194 | 0 | **194** |  | 33 |
| Tanglin | 190 | 0 | 190 | 0 | **190** |  | 26 |
| Bishan | 191 | 2 | 189 | 0 | **189** |  | 38 |
| Tengah | 183 | 3 | 180 | 0 | **180** | 3 (2 %) | 27 |
| Marine Parade | 160 | 3 | 157 | 0 | **157** |  | 22 |
| Choa Chu Kang | 153 | 2 | 151 | 7 | **144** |  | 26 |
| Changi Bay | 146 | 0 | 146 | 26 | **120** | 94 (78 %) | 4 |
| Southern Islands | 159 | 15 | 144 | 0 | **144** |  | 57 |
| Simpang | 210 | 74 | 136 | 0 | **136** | 9 (7 %) | 2 |
| Downtown Core | 131 | 13 | 118 | 0 | **118** |  | 25 |
| Newton | 51 | 0 | 51 | 0 | **51** |  | 9 |
| Rochor | 38 | 0 | 38 | 0 | **38** |  | 8 |
| River Valley | 37 | 1 | 36 | 0 | **36** |  | 4 |
| Marina East | 46 | 11 | 35 | 0 | **35** |  | 6 |
| Outram | 33 | 0 | 33 | 0 | **33** |  | 17 |
| Marina South | 41 | 10 | 31 | 0 | **31** |  | 5 |
| Orchard | 27 | 0 | 27 | 0 | **27** |  | 7 |
| Straits View | 28 | 7 | 21 | 0 | **21** | 1 (5 %) | 2 |
| Museum | 20 | 0 | 20 | 0 | **20** |  | 4 |
| Singapore River | 24 | 4 | 20 | 0 | **20** |  | 2 |

## Parcs (1973)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Central Water Catchment (12) ⚠️ | Central Water Catchment › Région Nord | 471 |
| Forêt de North-Eastern Islands (8) ⚠️ | North-Eastern Islands › Région Nord-Est | 210 |
| Mandai Restricted Area | Mandai › Région Nord | 82 |
| Bois de Bukit Panjang (9) | Bukit Panjang › Région Ouest | 82 |
| Forêt de Simpang (2) | Simpang › Région Nord | 71 |
| Forêt de Western Water Catchment (27) | Western Water Catchment › Région Ouest | 51 |
| East Coast Park | Bedok › Région Est | 51 |
| Forêt de Tengah (9) | Tengah › Région Ouest | 49 |
| Bois de Western Water Catchment (12) | Western Water Catchment › Région Ouest | 48 |
| Forêt de Central Water Catchment (10) | Central Water Catchment › Région Nord | 36 |
| Forêt de Sungei Kadut (24) | Sungei Kadut › Région Nord | 31 |
| Forêt de Western Islands | Western Islands › Région Ouest | 26 |
| Forêt de Ang Mo Kio | Ang Mo Kio › Région Nord-Est | 25 |
| Forêt de Sungei Kadut (21) | Sungei Kadut › Région Nord | 25 |
| Forêt de Ang Mo Kio (2) | Ang Mo Kio › Région Nord-Est | 24 |
| Forêt de Simpang | Simpang › Région Nord | 24 |
| Chestnut Nature Park | Central Water Catchment › Région Nord | 24 |
| Coney Island Park | Punggol › Région Nord-Est | 24 |
| Forêt de Punggol (5) | Punggol › Région Nord-Est | 22 |
| Kampong Teban Forest | Sengkang › Région Nord-Est | 21 |
| Mount Faber Park | Bukit Merah › Région Centre | 20 |
| Forêt de Yishun (27) | Yishun › Région Nord | 19 |
| Forêt de Central Water Catchment (13) | Central Water Catchment › Région Nord | 19 |
| Pasir Ris Park | Pasir Ris › Région Est | 19 |
| Dairy Farm Nature Park | Bukit Panjang › Région Ouest | 19 |
| Jardins botaniques de Singapour | Tanglin › Région Centre | 18 |
| Jurong Lake Gardens | Jurong East › Région Ouest | 18 |
| Bois de Western Water Catchment (10) | Western Water Catchment › Région Ouest | 17 |
| Bois de Bukit Merah (3) | Bukit Merah › Région Centre | 17 |
| Clementi Forest | Bukit Timah › Région Centre | 16 |
| Windsor Nature Park | Bishan › Région Centre | 16 |
| Toh Tuck Forest | Bukit Batok › Région Ouest | 15 |
| Forêt de Seletar | Seletar › Région Nord-Est | 15 |
| SAFTI Live IF | Western Water Catchment › Région Ouest | 15 |
| Bukit Brown Municipal Cemetery | Novena › Région Centre | 15 |
| Forêt de Southern Islands (21) | Southern Islands › Région Centre | 15 |
| Forêt de Bukit Batok (13) | Bukit Batok › Région Ouest | 15 |
| Tampines Quarry Park | Paya Lebar › Région Est | 15 |
| Forêt de Paya Lebar (3) | Paya Lebar › Région Est | 15 |
| Lakeside Garden (2) | Jurong East › Région Ouest | 15 |
| Forêt de Yishun (9) | Yishun › Région Nord | 14 |
| Forêt de Central Water Catchment (16) | Central Water Catchment › Région Nord | 14 |
| Forêt de Ang Mo Kio (20) | Ang Mo Kio › Région Nord-Est | 14 |
| Thomson Nature Park | Ang Mo Kio › Région Nord-Est | 14 |
| Telok Blangah Hill Park | Bukit Merah › Région Centre | 14 |
| Bedok Reservoir Park | Bedok › Région Est | 13 |
| Bois de Lim Chu Kang (17) | Lim Chu Kang › Région Nord | 13 |
| Gardens by the Bay | Marina South › Région Centre | 13 |
| Forêt de Bukit Merah (14) | Bukit Merah › Région Centre | 12 |
| Lau Sua | Novena › Région Centre | 12 |
| West Coast Park (3) | Queenstown › Région Centre | 12 |
| Forêt de Changi Bay | Changi Bay › Région Est | 11 |
| Sungei Blukar Forest | Pasir Ris › Région Est | 11 |
| Bois de Lim Chu Kang (12) | Lim Chu Kang › Région Nord | 11 |
| Forêt de Western Water Catchment (25) | Western Water Catchment › Région Ouest | 11 |
| Bukit Batok Town Park | Bukit Batok › Région Ouest | 10 |
| Forêt de Southern Islands (22) | Southern Islands › Région Centre | 10 |
| Bukit Batok Town Park (2) | Bukit Batok › Région Ouest | 10 |
| East Coast Park (Zone C) ⚠️ | Marine Parade › Région Centre | 9 |
| Bishan-Ang Mo Kio Park ⚠️ | Bishan › Région Centre | 9 |
| Domain of the Istana ⚠️ | Newton › Région Centre | 9 |
| Admiralty Park ⚠️ | Woodlands › Région Nord | 9 |
| West Coast Park (2) ⚠️ | Queenstown › Région Centre | 9 |
| Forêt de Southern Islands ⚠️ | Southern Islands › Région Centre | 9 |
| Lorong Halus ⚠️ | Pasir Ris › Région Est | 9 |
| Forêt de Tengah (10) ⚠️ | Tengah › Région Ouest | 9 |
| Seh Ong Cemetery ⚠️ | Novena › Région Centre | 9 |
| Bois de Pasir Ris ⚠️ | Pasir Ris › Région Est | 8 |
| Bois de Marine Parade ⚠️ | Marine Parade › Région Centre | 8 |
| Forêt de Tanglin ⚠️ | Tanglin › Région Centre | 8 |
| Forêt de Bukit Timah (4) ⚠️ | Bukit Timah › Région Centre | 8 |
| East Coast Park (Zone E) ⚠️ | Bedok › Région Est | 8 |
| Forêt de Seletar (2) ⚠️ | Seletar › Région Nord-Est | 8 |
| Gardens by the Bay East ⚠️ | Marina East › Région Centre | 8 |
| Lorong Halus (2) ⚠️ | Pasir Ris › Région Est | 8 |
| Kent Ridge Park ⚠️ | Queenstown › Région Centre | 7 |
| East Coast Park (Zone B) ⚠️ | Marine Parade › Région Centre | 7 |
| East Coast Park (Zone D) ⚠️ | Bedok › Région Est | 7 |
| East Coast Park (Zone F) ⚠️ | Bedok › Région Est | 7 |
| Tampines Eco Green ⚠️ | Tampines › Région Est | 7 |
| Forêt de Seletar (3) ⚠️ | Seletar › Région Nord-Est | 7 |
| Forêt de Yishun (10) ⚠️ | Yishun › Région Nord | 7 |
| East Coast Park (Zone A) ⚠️ | Marina East › Région Centre | 7 |
| Bois de Western Water Catchment (14) ⚠️ | Western Water Catchment › Région Ouest | 7 |
| Bois de Western Islands ⚠️ | Western Islands › Région Ouest | 7 |
| Sengkang Riverside Park ⚠️ | Sengkang › Région Nord-Est | 7 |
| Forêt de Tampines (14) ⚠️ | Tampines › Région Est | 7 |
| Bois de Seletar (12) ⚠️ | Seletar › Région Nord-Est | 7 |
| Fort Canning Park ⚠️ | Museum › Région Centre | 6 |
| Ang Mo Kio Town Garden West ⚠️ | Ang Mo Kio › Région Nord-Est | 6 |
| Maju Forest ⚠️ | Clementi › Région Ouest | 6 |
| Forêt de Bukit Merah (3) ⚠️ | Bukit Merah › Région Centre | 6 |
| East Coast Park (Zone G) ⚠️ | Bedok › Région Est | 6 |
| Clementi Woods ⚠️ | Clementi › Région Ouest | 6 |
| Forêt de Pasir Ris (2) ⚠️ | Pasir Ris › Région Est | 6 |
| Bois de Punggol ⚠️ | Punggol › Région Nord-Est | 6 |
| Forêt de Changi (5) ⚠️ | Changi › Région Est | 6 |
| Bois de Lim Chu Kang (14) ⚠️ | Lim Chu Kang › Région Nord | 6 |
| Forêt de Woodlands (8) ⚠️ | Woodlands › Région Nord | 6 |
| Forêt de Sembawang (11) ⚠️ | Sembawang › Région Nord | 6 |
| Labrador Nature Reserve ⚠️ | Bukit Merah › Région Centre | 6 |
| Bishan-Ang Mo Kio Park (2) ⚠️ | Bishan › Région Centre | 5 |
| Jurong Hill Park ⚠️ | Boon Lay › Région Ouest | 5 |
| Sembawang Park ⚠️ | Sembawang › Région Nord | 5 |
| Dover Forest West ⚠️ | Queenstown › Région Centre | 5 |
| Forêt de Bukit Timah (3) ⚠️ | Bukit Timah › Région Centre | 5 |
| Bedok Town Park ⚠️ | Bedok › Région Est | 5 |
| Punggol Waterway Park ⚠️ | Punggol › Région Nord-Est | 5 |
| Forêt de Queenstown (4) ⚠️ | Queenstown › Région Centre | 5 |
| Forêt de Western Islands (10) ⚠️ | Western Islands › Région Ouest | 5 |
| Forêt de Western Water Catchment (24) ⚠️ | Western Water Catchment › Région Ouest | 5 |
| Bois de Sungei Kadut (6) ⚠️ | Sungei Kadut › Région Nord | 5 |
| Forêt de Central Water Catchment (15) ⚠️ | Central Water Catchment › Région Nord | 5 |
| Forêt de Bukit Batok (12) ⚠️ | Bukit Batok › Région Ouest | 5 |
| Former Hock Eng Seng Cemetery Forest ⚠️ | Bukit Timah › Région Centre | 5 |
| Forêt de Woodlands (12) ⚠️ | Woodlands › Région Nord | 5 |
| MacRitchie Reservoir Park ⚠️ | Central Water Catchment › Région Nord | 5 |
| Forêt de Queenstown (38) ⚠️ | Queenstown › Région Centre | 5 |
| Forêt de Queenstown (42) ⚠️ | Queenstown › Région Centre | 5 |
| Punggol Park ⚠️ | Hougang › Région Nord-Est | 4 |
| Pearl's Hill City Park ⚠️ | Outram › Région Centre | 4 |
| Lorong Banir Forest ⚠️ | Yishun › Région Nord | 4 |
| Forêt de Southern Islands (3) ⚠️ | Southern Islands › Région Centre | 4 |
| Forêt de Bukit Batok (3) ⚠️ | Bukit Batok › Région Ouest | 4 |
| Changi Beach Park ⚠️ | Changi › Région Est | 4 |
| Forêt de Sungei Kadut (7) ⚠️ | Sungei Kadut › Région Nord | 4 |
| Bois de Bedok (2) ⚠️ | Bedok › Région Est | 4 |
| Forêt de Changi (4) ⚠️ | Changi › Région Est | 4 |
| Forêt de Bukit Timah (6) ⚠️ | Bukit Timah › Région Centre | 4 |
| Parc de Jurong East (3) ⚠️ | Jurong East › Région Ouest | 4 |
| Forêt de Yishun (8) ⚠️ | Yishun › Région Nord | 4 |
| Bois de Yishun (46) ⚠️ | Yishun › Région Nord | 4 |
| Bois de Boon Lay (2) ⚠️ | Boon Lay › Région Ouest | 4 |
| Forêt de Yishun (17) ⚠️ | Yishun › Région Nord | 4 |
| Forêt de Lim Chu Kang (8) ⚠️ | Lim Chu Kang › Région Nord | 4 |
| Parc de Downtown Core (11) ⚠️ | Downtown Core › Région Centre | 4 |
| Forêt de Sembawang (9) ⚠️ | Sembawang › Région Nord | 4 |
| Bois de Western Water Catchment (15) ⚠️ | Western Water Catchment › Région Ouest | 4 |
| Forêt de Bukit Merah (15) ⚠️ | Bukit Merah › Région Centre | 4 |
| Kopi Sua ⚠️ | Novena › Région Centre | 4 |
| Yishun Park ⚠️ | Yishun › Région Nord | 3 |
| Pasir Ris Town Park ⚠️ | Pasir Ris › Région Est | 3 |
| HortPark ⚠️ | Queenstown › Région Centre | 3 |
| Forêt de Western Islands (2) ⚠️ | Western Islands › Région Ouest | 3 |
| Jurong Central Park ⚠️ | Jurong West › Région Ouest | 3 |
| West Coast Park ⚠️ | Queenstown › Région Centre | 3 |
| Forêt de Yishun (2) ⚠️ | Yishun › Région Nord | 3 |
| Lorong Halus Wetland ⚠️ | Pasir Ris › Région Est | 3 |
| Yishun Neighbourhood Park ⚠️ | Yishun › Région Nord | 3 |
| Marsiling Park ⚠️ | Woodlands › Région Nord | 3 |
| Forêt de Sembawang ⚠️ | Sembawang › Région Nord | 3 |
| Bedok Reservoir Road Neighbourhood Park ⚠️ | Bedok › Région Est | 3 |
| Forêt de Clementi ⚠️ | Bukit Timah › Région Centre | 3 |
| Bukit Canberra ⚠️ | Sembawang › Région Nord | 3 |
| Bois de Lim Chu Kang (4) ⚠️ | Lim Chu Kang › Région Nord | 3 |
| Recreation Park ⚠️ | Tampines › Région Est | 3 |
| Forêt de Tampines (5) ⚠️ | Tampines › Région Est | 3 |
| Forêt de Lim Chu Kang ⚠️ | Lim Chu Kang › Région Nord | 3 |
| Bois de Southern Islands (5) ⚠️ | Southern Islands › Région Centre | 3 |
| Forêt de Yishun (11) ⚠️ | Yishun › Région Nord | 3 |
| Bois de Toa Payoh (7) ⚠️ | Toa Payoh › Région Centre | 3 |
| Forêt de Central Water Catchment (2) ⚠️ | Central Water Catchment › Région Nord | 3 |
| Forêt de Western Water Catchment (14) ⚠️ | Western Water Catchment › Région Ouest | 3 |
| Bois de Woodlands ⚠️ | Woodlands › Région Nord | 3 |
| Forêt de Bukit Timah (8) ⚠️ | Bukit Timah › Région Centre | 3 |
| Mandai Wildlife West ⚠️ | Central Water Catchment › Région Nord | 3 |
| Bois de Seletar (5) ⚠️ | Seletar › Région Nord-Est | 3 |
| Bois de Seletar (7) ⚠️ | Seletar › Région Nord-Est | 3 |
| Parc de Western Water Catchment (2) ⚠️ | Western Water Catchment › Région Ouest | 3 |
| Bois de Bukit Panjang (12) ⚠️ | Bukit Panjang › Région Ouest | 3 |
| Bois de Bukit Panjang (13) ⚠️ | Bukit Panjang › Région Ouest | 3 |
| Upper Seletar Reservoir Park ⚠️ | Central Water Catchment › Région Nord | 3 |
| Bois de Western Water Catchment (17) ⚠️ | Western Water Catchment › Région Ouest | 3 |
| Forêt de Sungei Kadut (54) ⚠️ | Sungei Kadut › Région Nord | 3 |
| Bois de Changi (14) ⚠️ | Changi › Région Est | 3 |
| Forêt de Seletar (14) ⚠️ | Seletar › Région Nord-Est | 3 |
| Bois de Tengah (7) ⚠️ | Tengah › Région Ouest | 3 |
| Bidadari Park ⚠️ | Toa Payoh › Région Centre | 3 |
| Forêt de Sengkang ⚠️ | Sengkang › Région Nord-Est | 2 |
| Haw Par Villa ⚠️ | Queenstown › Région Centre | 2 |
| Forêt de Yishun ⚠️ | Yishun › Région Nord | 2 |
| MGS Forest ⚠️ | Bukit Timah › Région Centre | 2 |
| Bukit Batok Hillside Park ⚠️ | Bukit Batok › Région Ouest | 2 |
| Forêt de Outram ⚠️ | Outram › Région Centre | 2 |
| Fragile Forest ⚠️ | Marina South › Région Centre | 2 |
| Woodlands Town Park East ⚠️ | Woodlands › Région Nord | 2 |
| Woodlands Waterfront Park ⚠️ | Woodlands › Région Nord | 2 |
| Changi Beach Park (2) ⚠️ | Changi › Région Est | 2 |
| Road Safety Community Park ⚠️ | Marine Parade › Région Centre | 2 |
| Sun Plaza Park ⚠️ | Tampines › Région Est | 2 |
| Dover Meadow ⚠️ | Queenstown › Région Centre | 2 |
| Kuala Loyang (Old Tampines Road) Forest ⚠️ | Pasir Ris › Région Est | 2 |
| Lower Seletar Reservoir Park ⚠️ | Yishun › Région Nord | 2 |
| Forêt de Changi (9) ⚠️ | Changi › Région Est | 2 |
| Forêt de Changi (11) ⚠️ | Changi › Région Est | 2 |
| Bukit Panjang Park ⚠️ | Bukit Panjang › Région Ouest | 2 |
| Forêt de Punggol ⚠️ | Punggol › Région Nord-Est | 2 |
| SpringLeaf Nature Park ⚠️ | Yishun › Région Nord | 2 |
| Tampines Central Park ⚠️ | Tampines › Région Est | 2 |
| Bois de Marina East ⚠️ | Marina East › Région Centre | 2 |
| Jurong Eco-Garden ⚠️ | Western Water Catchment › Région Ouest | 2 |
| Choa Chu Kang Park ⚠️ | Choa Chu Kang › Région Ouest | 2 |
| Forêt de Sembawang (2) ⚠️ | Sembawang › Région Nord | 2 |
| Lower Peirce Reservoir Park ⚠️ | Central Water Catchment › Région Nord | 2 |
| Bois de Lim Chu Kang (5) ⚠️ | Lim Chu Kang › Région Nord | 2 |
| Bois de Lim Chu Kang (6) ⚠️ | Lim Chu Kang › Région Nord | 2 |
| Forêt de Yishun (3) ⚠️ | Yishun › Région Nord | 2 |
| Forêt de Yishun (4) ⚠️ | Yishun › Région Nord | 2 |
| Tampines Boulevard Park (East) ⚠️ | Tampines › Région Est | 2 |
| Forêt de Ang Mo Kio (5) ⚠️ | Ang Mo Kio › Région Nord-Est | 2 |
| Parry Avenue Park ⚠️ | Hougang › Région Nord-Est | 2 |
| Singapore Botanic Gardens Gallop Extension ⚠️ | Tanglin › Région Centre | 2 |
| Chinese Garden ⚠️ | Jurong East › Région Ouest | 2 |
| Forêt de Tengah (2) ⚠️ | Tengah › Région Ouest | 2 |
| Forêt de Novena (2) ⚠️ | Novena › Région Centre | 2 |
| Forêt de Western Islands (4) ⚠️ | Western Islands › Région Ouest | 2 |
| Bois de Western Water Catchment (6) ⚠️ | Western Water Catchment › Région Ouest | 2 |
| Bois de Marine Parade (5) ⚠️ | Marine Parade › Région Centre | 2 |
| Forêt de Kallang ⚠️ | Kallang › Région Centre | 2 |
| Bois de Bukit Timah (5) ⚠️ | Bukit Timah › Région Centre | 2 |
| Forêt de Bukit Timah (12) ⚠️ | Bukit Timah › Région Centre | 2 |
| Forêt de Seletar (7) ⚠️ | Seletar › Région Nord-Est | 2 |
| Bukit Timah Node ⚠️ | Bukit Timah › Région Centre | 2 |
| Bois de Seletar (3) ⚠️ | Seletar › Région Nord-Est | 2 |
| Forêt de Lim Chu Kang (5) ⚠️ | Lim Chu Kang › Région Nord | 2 |
| Forêt de Changi (20) ⚠️ | Changi › Région Est | 2 |
| Bois de Bukit Timah (24) ⚠️ | Bukit Timah › Région Centre | 2 |
| Simpang Kiri Park Connector ⚠️ | Sembawang › Région Nord | 2 |
| Forêt de Lim Chu Kang (9) ⚠️ | Lim Chu Kang › Région Nord | 2 |
| Forêt de Tengah (4) ⚠️ | Tengah › Région Ouest | 2 |
| Forêt de Tuas ⚠️ | Tuas › Région Ouest | 2 |
| Forêt de Boon Lay (3) ⚠️ | Boon Lay › Région Ouest | 2 |
| Forêt de Pioneer ⚠️ | Pioneer › Région Ouest | 2 |
| Forêt de Central Water Catchment (11) ⚠️ | Central Water Catchment › Région Nord | 2 |
| Forêt de Sungei Kadut (23) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Forêt de Sungei Kadut (27) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Bois de Bukit Panjang (11) ⚠️ | Bukit Panjang › Région Ouest | 2 |
| Forêt de Sungei Kadut (40) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Forêt de Sungei Kadut (49) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Forêt de Sungei Kadut (50) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Forêt de Bukit Panjang (12) ⚠️ | Bukit Panjang › Région Ouest | 2 |
| Forêt de Woodlands (13) ⚠️ | Woodlands › Région Nord | 2 |
| Bois de Southern Islands (30) ⚠️ | Southern Islands › Région Centre | 2 |
| Forêt de Paya Lebar (4) ⚠️ | Paya Lebar › Région Est | 2 |
| Forêt de Queenstown (39) ⚠️ | Queenstown › Région Centre | 2 |
| Bois de Tanglin (18) ⚠️ | Tanglin › Région Centre | 2 |
| Bois de Bukit Timah (27) ⚠️ | Bukit Timah › Région Centre | 2 |
| Forêt de Southern Islands (23) ⚠️ | Southern Islands › Région Centre | 2 |
| Bois de Sengkang (2) ⚠️ | Sengkang › Région Nord-Est | 2 |
| Plantation Farmway ⚠️ | Tengah › Région Ouest | 2 |
| Japanese Garden ⚠️ | Jurong East › Région Ouest | 2 |
| Bois de Sungei Kadut (8) ⚠️ | Sungei Kadut › Région Nord | 2 |
| Bois de Tengah (4) ⚠️ | Tengah › Région Ouest | 2 |
| Bois de Tengah (5) ⚠️ | Tengah › Région Ouest | 2 |
| Garden Farmway ⚠️ | Tengah › Région Ouest | 2 |
| Ang Mo Kio Town Garden East ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Parc de Orchard ⚠️ | Orchard › Région Centre | 1 |
| Forêt de Bukit Merah ⚠️ | Bukit Merah › Région Centre | 1 |
| Raffles Place Park ⚠️ | Downtown Core › Région Centre | 1 |
| Forêt de Jurong East ⚠️ | Jurong East › Région Ouest | 1 |
| Bois de Lim Chu Kang (2) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Forêt de Tampines ⚠️ | Tampines › Région Est | 1 |
| Taman Jurong Greens ⚠️ | Jurong West › Région Ouest | 1 |
| Forêt de Western Water Catchment (3) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| The Lawn@Marina Bay ⚠️ | Downtown Core › Région Centre | 1 |
| Soo Chow Garden ⚠️ | Bishan › Région Centre | 1 |
| Tanjong Pagar Park ⚠️ | Downtown Core › Région Centre | 1 |
| Fu Shan Garden ⚠️ | Woodlands › Région Nord | 1 |
| Forêt de Bukit Batok ⚠️ | Bukit Batok › Région Ouest | 1 |
| Bois de Bukit Panjang ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Aroozoo Avenue Playground ⚠️ | Hougang › Région Nord-Est | 1 |
| Parc de Downtown Core (3) ⚠️ | Downtown Core › Région Centre | 1 |
| Circle Green ⚠️ | Woodlands › Région Nord | 1 |
| Mimosa Terrace Playground ⚠️ | Serangoon › Région Nord-Est | 1 |
| Neram Crescent Playground ⚠️ | Serangoon › Région Nord-Est | 1 |
| Saraca Road Playground ⚠️ | Serangoon › Région Nord-Est | 1 |
| Forêt de Bukit Merah (2) ⚠️ | Bukit Merah › Région Centre | 1 |
| Forêt de Southern Islands (4) ⚠️ | Southern Islands › Région Centre | 1 |
| Forêt de Southern Islands (5) ⚠️ | Southern Islands › Région Centre | 1 |
| Alexandra Canal Linear Park ⚠️ | Bukit Merah › Région Centre | 1 |
| Parc de Bukit Batok ⚠️ | Bukit Batok › Région Ouest | 1 |
| Forêt de Bukit Batok (5) ⚠️ | Bukit Batok › Région Ouest | 1 |
| Vanda Miss Joaquim Park ⚠️ | Outram › Région Centre | 1 |
| Forêt de Bukit Merah (6) ⚠️ | Bukit Merah › Région Centre | 1 |
| Forêt de Bukit Merah (7) ⚠️ | Bukit Merah › Région Centre | 1 |
| one-north Park ⚠️ | Queenstown › Région Centre | 1 |
| Forêt de Pasir Ris ⚠️ | Pasir Ris › Région Est | 1 |
| Forêt de Changi (3) ⚠️ | Changi › Région Est | 1 |
| Forêt de Queenstown (3) ⚠️ | Queenstown › Région Centre | 1 |
| Hougang Avenue 5 Park ⚠️ | Hougang › Région Nord-Est | 1 |
| Telok Kurau Park ⚠️ | Bedok › Région Est | 1 |
| Forêt de Sungei Kadut (4) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Treehaus Park ⚠️ | Woodlands › Région Nord | 1 |
| Bukit Panjang Neighbourhood Park ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Clover Way Playground ⚠️ | Bishan › Région Centre | 1 |
| Aljunied Park ⚠️ | Geylang › Région Centre | 1 |
| Changi Business Park ⚠️ | Tampines › Région Est | 1 |
| Parc de Tampines ⚠️ | Tampines › Région Est | 1 |
| Montreal Green ⚠️ | Sembawang › Région Nord | 1 |
| Bois de Marine Parade (2) ⚠️ | Marine Parade › Région Centre | 1 |
| Tembusu Park ⚠️ | Choa Chu Kang › Région Ouest | 1 |
| Parc de Bukit Merah ⚠️ | Bukit Merah › Région Centre | 1 |
| Forêt de Tampines (2) ⚠️ | Tampines › Région Est | 1 |
| Forêt de Choa Chu Kang ⚠️ | Choa Chu Kang › Région Ouest | 1 |
| Forêt de River Valley (2) ⚠️ | River Valley › Région Centre | 1 |
| Forêt de Jurong West ⚠️ | Jurong West › Région Ouest | 1 |
| Forêt de Jurong West (2) ⚠️ | Jurong West › Région Ouest | 1 |
| Teban Neighbourhood Park ⚠️ | Jurong East › Région Ouest | 1 |
| Nee Soon Link Park ⚠️ | Yishun › Région Nord | 1 |
| Yishun N8 Park ⚠️ | Yishun › Région Nord | 1 |
| Parc de Woodlands ⚠️ | Woodlands › Région Nord | 1 |
| Bois de Bukit Timah ⚠️ | Bukit Timah › Région Centre | 1 |
| Bois de Bukit Panjang (2) ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Forêt de Changi (7) ⚠️ | Changi › Région Est | 1 |
| Forêt de Bedok ⚠️ | Bedok › Région Est | 1 |
| Forêt de Pasir Ris (3) ⚠️ | Pasir Ris › Région Est | 1 |
| Surin Ave Neighborhood Park ⚠️ | Hougang › Région Nord-Est | 1 |
| Richards Avenue Park ⚠️ | Hougang › Région Nord-Est | 1 |
| Toa Payoh Lorong 7 Park ⚠️ | Toa Payoh › Région Centre | 1 |
| Teck Whye Gardens ⚠️ | Choa Chu Kang › Région Ouest | 1 |
| Yishun Pond Park ⚠️ | Yishun › Région Nord | 1 |
| Tiong Bahru Park ⚠️ | Bukit Merah › Région Centre | 1 |
| Kallang Riverside Park North ⚠️ | Kallang › Région Centre | 1 |
| Kallang Riverside Park East ⚠️ | Kallang › Région Centre | 1 |
| Nepal Park ⚠️ | Queenstown › Région Centre | 1 |
| Shelford Road Playground ⚠️ | Bukit Timah › Région Centre | 1 |
| Rain Forest ⚠️ | Tanglin › Région Centre | 1 |
| Bois de Tanglin (4) ⚠️ | Tanglin › Région Centre | 1 |
| Bois de Tanglin (6) ⚠️ | Tanglin › Région Centre | 1 |
| Bois de Newton (2) ⚠️ | Newton › Région Centre | 1 |
| Bois de Newton (3) ⚠️ | Newton › Région Centre | 1 |
| Chartwell Drive Park ⚠️ | Serangoon › Région Nord-Est | 1 |
| Parc de Bedok (2) ⚠️ | Bedok › Région Est | 1 |
| Taman Kembangan Park ⚠️ | Bedok › Région Est | 1 |
| Bois de Western Water Catchment (5) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Youth Olympic Park ⚠️ | Downtown Core › Région Centre | 1 |
| Parc de Queenstown (5) ⚠️ | Queenstown › Région Centre | 1 |
| one-north Park Fusionopolis South ⚠️ | Queenstown › Région Centre | 1 |
| Mount Emily Park ⚠️ | Newton › Région Centre | 1 |
| Rockridge Park ⚠️ | Yishun › Région Nord | 1 |
| Chestnut Point ⚠️ | Central Water Catchment › Région Nord | 1 |
| War Memorial Park ⚠️ | Downtown Core › Région Centre | 1 |
| Vista Park Open Space ⚠️ | Queenstown › Région Centre | 1 |
| Lakeside Garden ⚠️ | Jurong East › Région Ouest | 1 |
| Gelenggang Park ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Jelutung Harbour Park ⚠️ | Sembawang › Région Nord | 1 |
| Forêt de Woodlands (2) ⚠️ | Woodlands › Région Nord | 1 |
| Bishan Kallang PCN Park ⚠️ | Bishan › Région Centre | 1 |
| Bois de Hougang ⚠️ | Hougang › Région Nord-Est | 1 |
| Buangkok Crescent Park ⚠️ | Hougang › Région Nord-Est | 1 |
| Zhenghua Nature Park ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Jalan Pari Burong Playground ⚠️ | Bedok › Région Est | 1 |
| Eastwood Park Playground ⚠️ | Bedok › Région Est | 1 |
| Faber Park ⚠️ | Clementi › Région Ouest | 1 |
| Countryside Park ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Limau Dog Park ⚠️ | Bedok › Région Est | 1 |
| Forêt de Bukit Batok (6) ⚠️ | Bukit Batok › Région Ouest | 1 |
| Tras Link Park ⚠️ | Outram › Région Centre | 1 |
| Forêt de Clementi (4) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Clementi (6) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Clementi (7) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Clementi (9) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Clementi (11) ⚠️ | Clementi › Région Ouest | 1 |
| Parc de Bedok (4) ⚠️ | Bedok › Région Est | 1 |
| Bois de Lim Chu Kang (7) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Bois de Lim Chu Kang (8) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Forêt de Bukit Batok (8) ⚠️ | Bukit Batok › Région Ouest | 1 |
| Ang Mo Kio Linear Park ⚠️ | Serangoon › Région Nord-Est | 1 |
| West Coast Green Playground ⚠️ | Clementi › Région Ouest | 1 |
| Jalna Yasin Interim Park ⚠️ | Bedok › Région Est | 1 |
| Parc de Pasir Ris ⚠️ | Pasir Ris › Région Est | 1 |
| Forêt de Ang Mo Kio (4) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Tampines Boulevard Park (West) ⚠️ | Tampines › Région Est | 1 |
| Springside Park ⚠️ | Yishun › Région Nord | 1 |
| Parc de Jurong West (3) ⚠️ | Jurong West › Région Ouest | 1 |
| Villa Verde Park ⚠️ | Choa Chu Kang › Région Ouest | 1 |
| Toa Payoh Jungle ⚠️ | Toa Payoh › Région Centre | 1 |
| Clementi West Tower Park ⚠️ | Clementi › Région Ouest | 1 |
| Eastlawn @ Canberra ⚠️ | Sembawang › Région Nord | 1 |
| Joo Chiat Terrace Interim Park ⚠️ | Geylang › Région Centre | 1 |
| Forêt de Queenstown (8) ⚠️ | Queenstown › Région Centre | 1 |
| Parc de Sembawang (2) ⚠️ | Sembawang › Région Nord | 1 |
| Parc de Punggol (7) ⚠️ | Punggol › Région Nord-Est | 1 |
| Kaki Bukit Garden Residents' Park ⚠️ | Bedok › Région Est | 1 |
| The Inglewood Neighbourhood Park ⚠️ | Bishan › Région Centre | 1 |
| Sungei Serangoon Park ⚠️ | Sengkang › Région Nord-Est | 1 |
| Sengkang Neighbourhood 1 Park ⚠️ | Sengkang › Région Nord-Est | 1 |
| Parc de Punggol (11) ⚠️ | Punggol › Région Nord-Est | 1 |
| Forêt de Punggol (2) ⚠️ | Punggol › Région Nord-Est | 1 |
| East Coast Park (Zone H) ⚠️ | Tampines › Région Est | 1 |
| Parc de Jurong West (6) ⚠️ | Jurong West › Région Ouest | 1 |
| Parc de Tampines (7) ⚠️ | Tampines › Région Est | 1 |
| Parc de Yishun ⚠️ | Yishun › Région Nord | 1 |
| Kheam Hock Park ⚠️ | Novena › Région Centre | 1 |
| Forêt de Bedok (4) ⚠️ | Bedok › Région Est | 1 |
| Forêt de Ang Mo Kio (7) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Bois de Queenstown (3) ⚠️ | Queenstown › Région Centre | 1 |
| Forêt de Ang Mo Kio (15) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Rower's Bay ⚠️ | Yishun › Région Nord | 1 |
| Bois de Toa Payoh (6) ⚠️ | Toa Payoh › Région Centre | 1 |
| Bois de Southern Islands (6) ⚠️ | Southern Islands › Région Centre | 1 |
| Bois de Southern Islands (10) ⚠️ | Southern Islands › Région Centre | 1 |
| Bois de Southern Islands (17) ⚠️ | Southern Islands › Région Centre | 1 |
| Forêt de Southern Islands (12) ⚠️ | Southern Islands › Région Centre | 1 |
| Bois de Tampines ⚠️ | Tampines › Région Est | 1 |
| Parc de Jurong West (8) ⚠️ | Jurong West › Région Ouest | 1 |
| Everspring Park ⚠️ | Yishun › Région Nord | 1 |
| Sengkang East Sport-In-Precinct ⚠️ | Sengkang › Région Nord-Est | 1 |
| Kim Pong Park ⚠️ | Bukit Merah › Région Centre | 1 |
| Cashew Link Playground ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Parc de Jurong West (10) ⚠️ | Jurong West › Région Ouest | 1 |
| Alexandra Canal Linear Park (2) ⚠️ | Queenstown › Région Centre | 1 |
| Parc de Tampines (10) ⚠️ | Tampines › Région Est | 1 |
| Sembawang Hot Spring Park ⚠️ | Mandai › Région Nord | 1 |
| Forêt de Western Water Catchment (16) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Forêt de Western Water Catchment (20) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Parc de Woodlands (14) ⚠️ | Woodlands › Région Nord | 1 |
| Bois de Central Water Catchment ⚠️ | Central Water Catchment › Région Nord | 1 |
| Forêt de Bukit Panjang (2) ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Simei Neighbourhood Park ⚠️ | Tampines › Région Est | 1 |
| Parc de Novena (4) ⚠️ | Novena › Région Centre | 1 |
| Forêt de Novena ⚠️ | Novena › Région Centre | 1 |
| Forêt de Western Islands (5) ⚠️ | Western Islands › Région Ouest | 1 |
| Bois de Marina East (4) ⚠️ | Marina East › Région Centre | 1 |
| Bois de Straits View ⚠️ | Straits View › Région Centre | 1 |
| Parc de Kallang (8) ⚠️ | Kallang › Région Centre | 1 |
| Bois de Bukit Timah (3) ⚠️ | Bukit Timah › Région Centre | 1 |
| Forêt de Ang Mo Kio (17) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Bois de Changi (4) ⚠️ | Changi › Région Est | 1 |
| Bois de Sungei Kadut (2) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Parc de Jurong East (8) ⚠️ | Jurong East › Région Ouest | 1 |
| Forêt de North-Eastern Islands (7) ⚠️ | North-Eastern Islands › Région Nord-Est | 1 |
| Forêt de Outram (2) ⚠️ | Outram › Région Centre | 1 |
| Boardwalk Park @ Yishun ⚠️ | Yishun › Région Nord | 1 |
| Bois de Tanglin (9) ⚠️ | Tanglin › Région Centre | 1 |
| Bois de Tanglin (11) ⚠️ | Tanglin › Région Centre | 1 |
| Forêt de Queenstown (12) ⚠️ | Queenstown › Région Centre | 1 |
| Forêt de Bukit Timah (11) ⚠️ | Bukit Timah › Région Centre | 1 |
| Forêt de Clementi (12) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Yishun (13) ⚠️ | Yishun › Région Nord | 1 |
| Punggol Green ⚠️ | Punggol › Région Nord-Est | 1 |
| Bois de Yishun (47) ⚠️ | Yishun › Région Nord | 1 |
| My Waterway@Punggol (2) ⚠️ | Punggol › Région Nord-Est | 1 |
| Forêt de Tampines (8) ⚠️ | Tampines › Région Est | 1 |
| Bois de Tanglin (13) ⚠️ | Tanglin › Région Centre | 1 |
| Pandan Gardens Leisure Park ⚠️ | Jurong East › Région Ouest | 1 |
| Forêt de Seletar (5) ⚠️ | Seletar › Région Nord-Est | 1 |
| Realty Park Playground ⚠️ | Hougang › Région Nord-Est | 1 |
| Bois de Bukit Timah (13) ⚠️ | Bukit Timah › Région Centre | 1 |
| Forêt de Clementi (13) ⚠️ | Clementi › Région Ouest | 1 |
| Mount Faber Grace Park ⚠️ | Bukit Merah › Région Centre | 1 |
| Bois de Ang Mo Kio (2) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Bois de Queenstown (8) ⚠️ | Queenstown › Région Centre | 1 |
| Bois de Western Water Catchment (8) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Forêt de Southern Islands (16) ⚠️ | Southern Islands › Région Centre | 1 |
| Forêt de Queenstown (25) ⚠️ | Queenstown › Région Centre | 1 |
| Parc de Clementi (8) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Queenstown (28) ⚠️ | Queenstown › Région Centre | 1 |
| Parc de Sengkang (12) ⚠️ | Sengkang › Région Nord-Est | 1 |
| Forêt de Western Water Catchment (22) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Forêt de Seletar (8) ⚠️ | Seletar › Région Nord-Est | 1 |
| Parc de Toa Payoh (9) ⚠️ | Toa Payoh › Région Centre | 1 |
| King's Dock Park ⚠️ | Bukit Merah › Région Centre | 1 |
| Bois de Sembawang (3) ⚠️ | Sembawang › Région Nord | 1 |
| Bois de Jurong East (9) ⚠️ | Jurong East › Région Ouest | 1 |
| Bois de Jurong East (15) ⚠️ | Jurong East › Région Ouest | 1 |
| Bois de Seletar (4) ⚠️ | Seletar › Région Nord-Est | 1 |
| Forêt de Sungei Kadut (18) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Forêt de Lim Chu Kang (6) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Tampines Park Connector ⚠️ | Tampines › Région Est | 1 |
| Punggol Heritage Trail Park ⚠️ | Punggol › Région Nord-Est | 1 |
| Campus Heart ⚠️ | Punggol › Région Nord-Est | 1 |
| Woodlands (SLE) Park Connector ⚠️ | Woodlands › Région Nord | 1 |
| Sungei Serangoon Park Connector (2) ⚠️ | Sengkang › Région Nord-Est | 1 |
| Forêt de Yishun (16) ⚠️ | Yishun › Région Nord | 1 |
| Bois de Toa Payoh (8) ⚠️ | Toa Payoh › Région Centre | 1 |
| Bois de Novena (8) ⚠️ | Novena › Région Centre | 1 |
| Lim Chu Kang Nature Park ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Parc de Kallang (13) ⚠️ | Kallang › Région Centre | 1 |
| Parc de Sengkang (16) ⚠️ | Sengkang › Région Nord-Est | 1 |
| Canberra Park Connector ⚠️ | Sembawang › Région Nord | 1 |
| Parc de Choa Chu Kang (2) ⚠️ | Choa Chu Kang › Région Ouest | 1 |
| Parc de Bedok (9) ⚠️ | Bedok › Région Est | 1 |
| Forêt de Serangoon (2) ⚠️ | Serangoon › Région Nord-Est | 1 |
| Forêt de Yishun (25) ⚠️ | Yishun › Région Nord | 1 |
| Forêt de Lim Chu Kang (11) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Forêt de Clementi (14) ⚠️ | Clementi › Région Ouest | 1 |
| Forêt de Tengah (5) ⚠️ | Tengah › Région Ouest | 1 |
| Buona Vista Node ⚠️ | Queenstown › Région Centre | 1 |
| Bois de Bukit Merah (2) ⚠️ | Bukit Merah › Région Centre | 1 |
| Bois de Tanglin (16) ⚠️ | Tanglin › Région Centre | 1 |
| Forêt de Yishun (26) ⚠️ | Yishun › Région Nord | 1 |
| Bois de Marina South ⚠️ | Marina South › Région Centre | 1 |
| Bois de Geylang (8) ⚠️ | Geylang › Région Centre | 1 |
| Bois de Bukit Batok ⚠️ | Bukit Batok › Région Ouest | 1 |
| Ganges Avenue Open Space ⚠️ | Bukit Merah › Région Centre | 1 |
| Parc de Tampines (21) ⚠️ | Tampines › Région Est | 1 |
| How Sun Linear Park ⚠️ | Serangoon › Région Nord-Est | 1 |
| Parc de Toa Payoh (10) ⚠️ | Toa Payoh › Région Centre | 1 |
| Bois de Tampines (16) ⚠️ | Tampines › Région Est | 1 |
| Parc de Ang Mo Kio (8) ⚠️ | Ang Mo Kio › Région Nord-Est | 1 |
| Bulim Park ⚠️ | Jurong West › Région Ouest | 1 |
| Bois de Seletar (8) ⚠️ | Seletar › Région Nord-Est | 1 |
| Bois de Western Water Catchment (9) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Parc de Bukit Merah (7) ⚠️ | Bukit Merah › Région Centre | 1 |
| Forêt de Sengkang (3) ⚠️ | Sengkang › Région Nord-Est | 1 |
| Parc de Geylang (9) ⚠️ | Geylang › Région Centre | 1 |
| Forêt de Clementi (30) ⚠️ | Clementi › Région Ouest | 1 |
| Bois de Bukit Timah (25) ⚠️ | Bukit Timah › Région Centre | 1 |
| Forêt de Bedok (7) ⚠️ | Bedok › Région Est | 1 |
| Bois de Pasir Ris (3) ⚠️ | Pasir Ris › Région Est | 1 |
| Bois de Pasir Ris (4) ⚠️ | Pasir Ris › Région Est | 1 |
| Forêt de Woodlands (7) ⚠️ | Woodlands › Région Nord | 1 |
| Bois de North-Eastern Islands (69) ⚠️ | North-Eastern Islands › Région Nord-Est | 1 |
| Forêt de Sungei Kadut (22) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Forêt de Central Water Catchment (14) ⚠️ | Central Water Catchment › Région Nord | 1 |
| Bois de Lim Chu Kang (13) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Bois de Lim Chu Kang (15) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Bois de Lim Chu Kang (16) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Forêt de Western Water Catchment (26) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Greenfield Drive Playground ⚠️ | Bedok › Région Est | 1 |
| Forêt de Central Water Catchment (17) ⚠️ | Central Water Catchment › Région Nord | 1 |
| Esplanade Park ⚠️ | Downtown Core › Région Centre | 1 |
| Forêt de Bukit Panjang (3) ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Zhenghua Nature Park (2) ⚠️ | Bukit Panjang › Région Ouest | 1 |
| Forêt de Sungei Kadut (38) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Forêt de Sungei Kadut (39) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Forêt de Western Water Catchment (30) ⚠️ | Western Water Catchment › Région Ouest | 1 |
| Forêt de Lim Chu Kang (12) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Forêt de Woodlands (9) ⚠️ | Woodlands › Région Nord | 1 |
| Former Fong Yun Thai Cemetery Forest ⚠️ | Bukit Timah › Région Centre | 1 |
| Forêt de Sungei Kadut (57) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Kallang Park Connector (2) ⚠️ | Kallang › Région Centre | 1 |
| Forêt de Woodlands (10) ⚠️ | Woodlands › Région Nord | 1 |
| Forêt de Woodlands (11) ⚠️ | Woodlands › Région Nord | 1 |
| Forêt de Clementi (34) ⚠️ | Clementi › Région Ouest | 1 |
| Bois de Queenstown (17) ⚠️ | Queenstown › Région Centre | 1 |
| Forêt de Queenstown (41) ⚠️ | Queenstown › Région Centre | 1 |
| Sengkang Sculpture Park ⚠️ | Sengkang › Région Nord-Est | 1 |
| Bois de Southern Islands (32) ⚠️ | Southern Islands › Région Centre | 1 |
| Forêt de Changi (22) ⚠️ | Changi › Région Est | 1 |
| Pasir Panjang Park ⚠️ | Queenstown › Région Centre | 1 |
| Bois de Novena (10) ⚠️ | Novena › Région Centre | 1 |
| Bois de Novena (11) ⚠️ | Novena › Région Centre | 1 |
| Bois de Sungei Kadut (7) ⚠️ | Sungei Kadut › Région Nord | 1 |
| Bois de Tengah (6) ⚠️ | Tengah › Région Ouest | 1 |
| Forêt de Lim Chu Kang (14) ⚠️ | Lim Chu Kang › Région Nord | 1 |
| Yew Tee Lifestyle Corridor ⚠️ | Choa Chu Kang › Région Ouest | 1 |

1 425 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1917 parc(s) hors de la fenêtre 10–125 cellules (1915 trop petit(s), 2 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 2 816 |
| airport | 1 104 |
| prison | 9 |
| **Total déclaré** | **3 929** |
| dont dans une zone de ce territoire | 3 421 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| North-Eastern Islands | 1 124 |
| Western Water Catchment | 997 |
| Changi | 591 |
| Paya Lebar | 168 |
| Mandai | 156 |
| Seletar | 50 |
| Lim Chu Kang | 48 |
| Central Water Catchment | 44 |
| Yishun | 41 |
| Bukit Batok | 36 |
| Jurong West | 30 |
| Sungei Kadut | 29 |
| Changi Bay | 26 |
| Pasir Ris | 16 |
| Pioneer | 15 |
| Sembawang | 12 |
| Ang Mo Kio | 11 |
| Choa Chu Kang | 7 |
| Toa Payoh | 6 |
| Bukit Timah | 5 |
| Clementi | 5 |
| Bedok | 4 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
