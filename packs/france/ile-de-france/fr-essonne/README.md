# Essonne

Pack `fr-essonne` · version 1.1.0 · grille 200 m · France › Île-de-France

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 102 770 |
| dont restreintes (aéroport, militaire, prison) | 1 077 |
| dont sans chemin (aucune voie à moins de 60 m) | 16 187 |
| dont en forêt, sans chemin non plus | 3 554 |
| dont traversées par un cours d'eau, sans chemin non plus | 164 |
| Cellules retirées par le masque d'eau | 865 |
| Villes | 194 |
| Arrondissements et quartiers | 0 |
| Îles | 13 |
| Parcs | 5 164 |
| Repères pratiques | 10 723 |
| Lignes de transport en commun | 743 |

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
| Communauté Paris-Saclay | 10 622 | somme de 27 villes |
| Grand Paris Sud Seine Essonne Sénart (Essonne) | 6 895 | somme de 15 villes |
| Val d'Yerres Val de Seine | 3 717 | somme de 9 villes |
| Versailles Grand Parc (Essonne) | 553 | somme de 1 villes |
| Étampois Sud-Essonne | 27 741 | somme de 37 villes |
| Entre Juine et Renarde | 6 876 | somme de 16 villes |
| Le Dourdannais en Hurepoix | 8 207 | somme de 11 villes |
| Orée de la Brie (Essonne) | 315 | somme de 1 villes |
| 2 Vallées | 10 670 | somme de 15 villes |
| Pays de Limours | 6 800 | somme de 14 villes |
| Val d'Essonne | 10 873 | somme de 21 villes |
| Cœur d'Essonne Agglomération | 7 556 | somme de 21 villes |
| Grand-Orly Seine Bièvre (Essonne) | 1 956 | somme de 6 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (194)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Étampes | 2 604 | 6 | 2 598 | 0 | **2 598** | 575 (22 %) | 80 |
| Milly-la-Forêt | 1 921 | 3 | 1 918 | 0 | **1 918** | 217 (11 %) | 22 |
| Le Mérévillois | 1 877 | 9 | 1 868 | 0 | **1 868** | 604 (32 %) | 29 |
| Morigny-Champigny | 1 762 | 3 | 1 759 | 0 | **1 759** | 314 (18 %) | 28 |
| Dourdan | 1 741 | 4 | 1 737 | 0 | **1 737** | 99 (6 %) | 53 |
| Chalo-Saint-Mars | 1 661 | 0 | 1 661 | 0 | **1 661** | 535 (32 %) | 31 |
| Angerville | 1 460 | 0 | 1 460 | 0 | **1 460** | 502 (34 %) | 33 |
| Maisse | 1 212 | 9 | 1 203 | 0 | **1 203** | 242 (20 %) | 24 |
| Bouville | 1 186 | 3 | 1 183 | 12 | **1 171** | 187 (16 %) | 11 |
| Boissy-le-Sec | 1 106 | 0 | 1 106 | 0 | **1 106** | 167 (15 %) | 20 |
| Valpuiseaux | 1 064 | 0 | 1 064 | 0 | **1 064** | 307 (29 %) | 49 |
| Guillerval | 985 | 0 | 985 | 72 | **913** | 321 (35 %) | 31 |
| Cerny | 976 | 2 | 974 | 18 | **956** | 55 (6 %) | 22 |
| Marcoussis | 962 | 3 | 959 | 0 | **959** | 59 (6 %) | 35 |
| Champcueil | 940 | 0 | 940 | 0 | **940** | 94 (10 %) | 62 |
| Boutigny-sur-Essonne | 924 | 0 | 924 | 0 | **924** | 147 (16 %) | 14 |
| Vert-le-Grand | 917 | 2 | 915 | 3 | **912** | 230 (25 %) | 28 |
| Corbreuse | 909 | 2 | 907 | 0 | **907** | 286 (32 %) | 10 |
| Buno-Bonnevaux | 906 | 5 | 901 | 13 | **888** | 139 (16 %) | 20 |
| Boigneville | 891 | 10 | 881 | 0 | **881** | 160 (18 %) | 51 |
| Abbéville-la-Rivière | 858 | 2 | 856 | 0 | **856** | 371 (43 %) | 22 |
| Draveil | 917 | 62 | 855 | 0 | **855** | 2 (0 %) | 56 |
| Forges-les-Bains | 838 | 3 | 835 | 0 | **835** | 56 (7 %) | 25 |
| Brétigny-sur-Orge | 837 | 14 | 823 | 13 | **810** | 41 (5 %) | 54 |
| Villeconin | 820 | 0 | 820 | 0 | **820** | 150 (18 %) | 24 |
| Limours | 818 | 2 | 816 | 0 | **816** | 103 (13 %) | 37 |
| Étréchy | 811 | 0 | 811 | 0 | **811** | 69 (9 %) | 23 |
| Sermaise | 791 | 0 | 791 | 0 | **791** | 113 (14 %) | 25 |
| Roinville | 770 | 2 | 768 | 0 | **768** | 130 (17 %) | 15 |
| Saclas | 770 | 5 | 765 | 0 | **765** | 182 (24 %) | 26 |
| Saclay | 790 | 37 | 753 | 38 | **715** | 124 (17 %) | 50 |
| Gironville-sur-Essonne | 748 | 3 | 745 | 0 | **745** | 276 (37 %) | 25 |
| Les Granges-le-Roi | 731 | 0 | 731 | 0 | **731** | 129 (18 %) | 9 |
| Évry-Courcouronnes | 752 | 26 | 726 | 0 | **726** |  | 102 |
| Bruyères-le-Châtel | 735 | 14 | 721 | 75 | **646** | 11 (2 %) | 7 |
| Le Val-Saint-Germain | 722 | 1 | 721 | 0 | **721** | 72 (10 %) | 11 |
| Auvers-Saint-Georges | 724 | 5 | 719 | 0 | **719** | 68 (9 %) | 4 |
| Boissy-la-Rivière | 708 | 3 | 705 | 0 | **705** | 294 (42 %) | 15 |
| Saint-Escobille | 689 | 2 | 687 | 0 | **687** | 295 (43 %) | 9 |
| Moigny-sur-École | 686 | 0 | 686 | 0 | **686** | 53 (8 %) | 5 |
| Gif-sur-Yvette | 680 | 2 | 678 | 0 | **678** |  | 67 |
| Itteville | 696 | 30 | 666 | 13 | **653** | 31 (5 %) | 31 |
| Saint-Pierre-du-Perray | 670 | 7 | 663 | 0 | **663** | 118 (18 %) | 87 |
| Palaiseau | 669 | 7 | 662 | 8 | **654** | 13 (2 %) | 127 |
| Étiolles | 673 | 11 | 662 | 0 | **662** | 3 (0 %) | 61 |
| Soisy-sur-École | 659 | 0 | 659 | 0 | **659** | 103 (16 %) | 10 |
| Saint-Chéron | 658 | 1 | 657 | 0 | **657** | 19 (3 %) | 44 |
| Pussay | 655 | 0 | 655 | 0 | **655** | 202 (31 %) | 23 |
| Ollainville | 654 | 1 | 653 | 196 | **457** | 46 (10 %) | 32 |
| Montgeron | 649 | 5 | 644 | 0 | **644** | 1 (0 %) | 50 |
| Puiselet-le-Marais | 642 | 0 | 642 | 0 | **642** | 152 (24 %) | 29 |
| Saint-Vrain | 656 | 17 | 639 | 0 | **639** | 78 (12 %) | 68 |
| Ballancourt-sur-Essonne | 644 | 9 | 635 | 0 | **635** | 96 (15 %) | 74 |
| Briis-sous-Forges | 636 | 2 | 634 | 0 | **634** | 82 (13 %) | 60 |
| Le Coudray-Montceaux | 661 | 27 | 634 | 0 | **634** | 103 (16 %) | 64 |
| Mennecy | 640 | 17 | 623 | 0 | **623** | 67 (11 %) | 111 |
| Corbeil-Essonnes | 632 | 25 | 607 | 0 | **607** | 7 (1 %) | 51 |
| Janville-sur-Juine | 603 | 0 | 603 | 0 | **603** | 69 (11 %) | 10 |
| Richarville | 600 | 0 | 600 | 0 | **600** | 168 (28 %) | 12 |
| Mérobert | 599 | 0 | 599 | 0 | **599** | 213 (36 %) | 3 |
| Authon-la-Plaine | 598 | 0 | 598 | 0 | **598** | 271 (45 %) | 4 |
| Chalou-Moulineux | 605 | 7 | 598 | 0 | **598** | 214 (36 %) | 11 |
| Lisses | 599 | 3 | 596 | 0 | **596** | 52 (9 %) | 42 |
| Ormoy-la-Rivière | 593 | 0 | 593 | 0 | **593** | 154 (26 %) | 8 |
| Chevannes | 590 | 0 | 590 | 0 | **590** | 156 (26 %) | 35 |
| Saint-Cyr-sous-Dourdan | 576 | 2 | 574 | 0 | **574** | 54 (9 %) | 12 |
| Verrières-le-Buisson | 569 | 2 | 567 | 0 | **567** |  | 49 |
| Mespuits | 565 | 0 | 565 | 0 | **565** | 254 (45 %) | 46 |
| Yerres | 571 | 7 | 564 | 0 | **564** |  | 44 |
| D'Huison-Longueville | 566 | 4 | 562 | 0 | **562** | 37 (7 %) | 1 |
| Fontenay-lès-Briis | 564 | 2 | 562 | 0 | **562** | 58 (10 %) | 21 |
| Bièvres | 561 | 8 | 553 | 101 | **452** | 36 (8 %) | 36 |
| Gometz-la-Ville | 555 | 2 | 553 | 0 | **553** | 179 (32 %) | 29 |
| Massy | 541 | 2 | 539 | 0 | **539** | 6 (1 %) | 71 |
| Sainte-Geneviève-des-Bois | 540 | 4 | 536 | 0 | **536** |  | 23 |
| Tigery | 540 | 6 | 534 | 0 | **534** | 33 (6 %) | 53 |
| Avrainville | 528 | 1 | 527 | 0 | **527** | 94 (18 %) | 21 |
| Guigneville-sur-Essonne | 524 | 1 | 523 | 0 | **523** | 112 (21 %) | 9 |
| Angervilliers | 526 | 4 | 522 | 0 | **522** | 38 (7 %) | 17 |
| Plessis-Saint-Benoist | 521 | 0 | 521 | 0 | **521** | 161 (31 %) | 6 |
| Wissous | 523 | 3 | 520 | 93 | **427** | 15 (4 %) | 51 |
| Saint-Maurice-Montcouronne | 521 | 9 | 512 | 0 | **512** | 29 (6 %) | 32 |
| Saint-Cyr-la-Rivière | 498 | 0 | 498 | 0 | **498** | 101 (20 %) | 6 |
| Videlles | 496 | 0 | 496 | 0 | **496** | 106 (21 %) | 6 |
| Brières-les-Scellés | 492 | 0 | 492 | 0 | **492** | 68 (14 %) | 11 |
| Congerville-Thionville | 484 | 0 | 484 | 0 | **484** | 173 (36 %) | 9 |
| Brouy | 480 | 0 | 480 | 0 | **480** | 232 (48 %) | 19 |
| Dannemois | 480 | 0 | 480 | 0 | **480** | 44 (9 %) | 7 |
| Janvry | 480 | 1 | 479 | 0 | **479** | 98 (20 %) | 36 |
| Soisy-sur-Seine | 492 | 14 | 478 | 0 | **478** |  | 9 |
| Vayres-sur-Essonne | 477 | 0 | 477 | 0 | **477** | 46 (10 %) | 4 |
| Athis-Mons | 492 | 18 | 474 | 73 | **401** |  | 45 |
| Vigneux-sur-Seine | 512 | 42 | 470 | 0 | **470** | 12 (3 %) | 61 |
| Monnerville | 467 | 0 | 467 | 0 | **467** | 213 (46 %) | 11 |
| Boissy-sous-Saint-Yon | 464 | 0 | 464 | 0 | **464** | 56 (12 %) | 20 |
| Courances | 469 | 5 | 464 | 0 | **464** | 77 (17 %) | 12 |
| Ris-Orangis | 474 | 11 | 463 | 0 | **463** | 12 (3 %) | 28 |
| Baulne | 468 | 7 | 461 | 0 | **461** | 77 (17 %) | 6 |
| La Forêt-le-Roi | 454 | 0 | 454 | 0 | **454** | 108 (24 %) | 9 |
| Leudeville | 453 | 0 | 453 | 0 | **453** | 118 (26 %) | 31 |
| Blandy | 445 | 0 | 445 | 0 | **445** | 147 (33 %) | 3 |
| Lardy | 442 | 0 | 442 | 0 | **442** | 19 (4 %) | 16 |
| Saulx-les-Chartreux | 440 | 6 | 434 | 0 | **434** |  | 69 |
| Villebon-sur-Yvette | 433 | 0 | 433 | 0 | **433** | 1 (0 %) | 43 |
| Champmotteux | 429 | 0 | 429 | 0 | **429** | 94 (22 %) | 46 |
| Arrancourt | 428 | 0 | 428 | 0 | **428** | 208 (49 %) | 7 |
| Le Plessis-Pâté | 429 | 2 | 427 | 17 | **410** | 19 (5 %) | 12 |
| Linas | 431 | 4 | 427 | 30 | **397** | 13 (3 %) | 45 |
| Pecqueuse | 427 | 0 | 427 | 0 | **427** | 134 (31 %) | 16 |
| Souzy-la-Briche | 426 | 0 | 426 | 0 | **426** | 43 (10 %) | 8 |
| Nozay | 422 | 0 | 422 | 0 | **422** | 57 (14 %) | 16 |
| Orsay | 423 | 2 | 421 | 0 | **421** |  | 98 |
| Bouray-sur-Juine | 414 | 3 | 411 | 0 | **411** | 37 (9 %) | 11 |
| Cheptainville | 409 | 0 | 409 | 0 | **409** | 36 (9 %) | 41 |
| Villeneuve-sur-Auvers | 403 | 0 | 403 | 0 | **403** | 41 (10 %) | 3 |
| Roinvilliers | 401 | 0 | 401 | 0 | **401** | 147 (37 %) | 10 |
| Savigny-sur-Orge | 402 | 3 | 399 | 0 | **399** |  | 19 |
| Les Molières | 399 | 1 | 398 | 0 | **398** | 106 (27 %) | 11 |
| Boutervilliers | 397 | 1 | 396 | 0 | **396** | 105 (27 %) | 2 |
| Bondoufle | 394 | 6 | 388 | 0 | **388** | 9 (2 %) | 9 |
| Saint-Hilaire | 384 | 0 | 384 | 0 | **384** | 93 (24 %) | 1 |
| Mondeville | 380 | 0 | 380 | 0 | **380** | 72 (19 %) | 5 |
| Breuillet | 388 | 10 | 378 | 0 | **378** | 6 (2 %) | 33 |
| Brunoy | 380 | 4 | 376 | 0 | **376** |  | 102 |
| Écharcon | 392 | 17 | 375 | 0 | **375** | 104 (28 %) | 36 |
| Marolles-en-Hurepoix | 371 | 1 | 370 | 0 | **370** | 78 (21 %) | 35 |
| Fontenay-le-Vicomte | 393 | 24 | 369 | 0 | **369** | 60 (16 %) | 33 |
| Auvernaux | 368 | 1 | 367 | 0 | **367** | 106 (29 %) | 6 |
| Fleury-Mérogis | 365 | 4 | 361 | 19 | **342** | 4 (1 %) | 17 |
| Vert-le-Petit | 390 | 32 | 358 | 0 | **358** | 45 (13 %) | 23 |
| Saint-Germain-lès-Arpajon | 359 | 2 | 357 | 22 | **335** | 16 (5 %) | 41 |
| Paray-Vieille-Poste | 351 | 0 | 351 | 215 | **136** |  | 15 |
| Villiers-le-Bâcle | 349 | 1 | 348 | 0 | **348** | 91 (26 %) | 30 |
| Vaugrigneuse | 348 | 3 | 345 | 0 | **345** | 51 (15 %) | 18 |
| Marolles-en-Beauce | 341 | 0 | 341 | 0 | **341** | 146 (43 %) | 1 |
| Nainville-les-Roches | 342 | 1 | 341 | 0 | **341** | 55 (16 %) | 18 |
| Viry-Châtillon | 353 | 24 | 329 | 0 | **329** |  | 25 |
| Chamarande | 329 | 1 | 328 | 0 | **328** | 24 (7 %) | 17 |
| Courdimanche-sur-Essonne | 328 | 2 | 326 | 0 | **326** | 49 (15 %) | 5 |
| Chilly-Mazarin | 323 | 0 | 323 | 27 | **296** | 3 (1 %) | 27 |
| Varennes-Jarcy | 324 | 9 | 315 | 0 | **315** | 56 (18 %) | 28 |
| Villejust | 313 | 1 | 312 | 0 | **312** | 23 (7 %) | 11 |
| Les Ulis | 312 | 2 | 310 | 0 | **310** |  | 31 |
| Oncy-sur-École | 309 | 0 | 309 | 0 | **309** | 23 (7 %) | 4 |
| La Forêt-Sainte-Croix | 308 | 0 | 308 | 0 | **308** | 81 (26 %) | 8 |
| Saint-Michel-sur-Orge | 307 | 1 | 306 | 0 | **306** | 1 (0 %) | 44 |
| Quincy-sous-Sénart | 301 | 1 | 300 | 0 | **300** |  | 31 |
| Prunay-sur-Essonne | 298 | 0 | 298 | 0 | **298** | 91 (31 %) | 11 |
| Chatignonville | 291 | 0 | 291 | 0 | **291** | 117 (40 %) |  |
| Longpont-sur-Orge | 294 | 3 | 291 | 0 | **291** | 5 (2 %) | 23 |
| Gometz-le-Châtel | 290 | 0 | 290 | 0 | **290** | 19 (7 %) | 19 |
| Boullay-les-Troux | 280 | 0 | 280 | 0 | **280** | 59 (21 %) | 5 |
| Morangis | 278 | 0 | 278 | 4 | **274** | 2 (1 %) | 10 |
| Chauffour-lès-Étréchy | 273 | 0 | 273 | 0 | **273** | 57 (21 %) | 4 |
| Longjumeau | 275 | 2 | 273 | 0 | **273** |  | 15 |
| Saint-Yon | 270 | 0 | 270 | 0 | **270** | 28 (10 %) | 4 |
| Breux-Jouy | 268 | 1 | 267 | 0 | **267** | 12 (4 %) | 17 |
| Boissy-le-Cutté | 266 | 0 | 266 | 0 | **266** | 9 (3 %) | 2 |
| Villabé | 269 | 6 | 263 | 0 | **263** | 8 (3 %) | 18 |
| La Norville | 262 | 0 | 262 | 0 | **262** | 29 (11 %) | 7 |
| La Ferté-Alais | 263 | 3 | 260 | 0 | **260** | 39 (15 %) | 5 |
| Bures-sur-Yvette | 261 | 2 | 259 | 0 | **259** |  | 26 |
| Grigny | 285 | 33 | 252 | 0 | **252** |  | 27 |
| Saint-Sulpice-de-Favières | 252 | 0 | 252 | 0 | **252** | 40 (16 %) | 2 |
| Morsang-sur-Orge | 251 | 1 | 250 | 0 | **250** |  | 13 |
| Épinay-sur-Orge | 248 | 1 | 247 | 0 | **247** | 2 (1 %) | 18 |
| Orveau | 242 | 0 | 242 | 15 | **227** | 26 (11 %) |  |
| Saint-Jean-de-Beauregard | 231 | 0 | 231 | 0 | **231** | 37 (16 %) | 13 |
| Morsang-sur-Seine | 250 | 20 | 230 | 0 | **230** | 1 (0 %) | 11 |
| Ballainvilliers | 229 | 0 | 229 | 0 | **229** | 8 (3 %) | 10 |
| Saint-Germain-lès-Corbeil | 229 | 3 | 226 | 0 | **226** |  | 19 |
| Égly | 226 | 3 | 223 | 0 | **223** | 11 (5 %) | 132 |
| Bois-Herpin | 218 | 0 | 218 | 0 | **218** | 100 (46 %) | 21 |
| Igny | 219 | 1 | 218 | 0 | **218** |  | 17 |
| Champlan | 216 | 0 | 216 | 0 | **216** |  | 48 |
| Fontaine-la-Rivière | 212 | 1 | 211 | 0 | **211** | 83 (39 %) |  |
| Courson-Monteloup | 213 | 7 | 206 | 0 | **206** | 24 (12 %) | 33 |
| Torfou | 205 | 0 | 205 | 0 | **205** | 29 (14 %) | 5 |
| Épinay-sous-Sénart | 207 | 3 | 204 | 0 | **204** |  | 64 |
| Saint-Aubin | 206 | 3 | 203 | 0 | **203** | 12 (6 %) | 3 |
| La Ville-du-Bois | 198 | 2 | 196 | 0 | **196** |  | 7 |
| Vauhallan | 193 | 1 | 192 | 0 | **192** | 17 (9 %) | 12 |
| Montlhéry | 192 | 1 | 191 | 0 | **191** |  | 14 |
| Mauchamps | 183 | 0 | 183 | 0 | **183** | 27 (15 %) | 3 |
| Saintry-sur-Seine | 192 | 19 | 173 | 0 | **173** |  | 16 |
| Boussy-Saint-Antoine | 169 | 2 | 167 | 0 | **167** | 7 (4 %) | 43 |
| Guibeville | 148 | 0 | 148 | 0 | **148** | 35 (24 %) | 6 |
| Leuville-sur-Orge | 144 | 1 | 143 | 0 | **143** | 1 (1 %) | 11 |
| Arpajon | 137 | 0 | 137 | 0 | **137** |  | 22 |
| Crosne | 142 | 5 | 137 | 0 | **137** |  | 18 |
| Villemoisson-sur-Orge | 132 | 0 | 132 | 0 | **132** |  | 14 |
| Juvisy-sur-Orge | 128 | 3 | 125 | 0 | **125** |  | 24 |
| Ormoy | 104 | 1 | 103 | 0 | **103** | 2 (2 %) | 1 |
| Villiers-sur-Orge | 102 | 0 | 102 | 0 | **102** | 4 (4 %) | 10 |

## Parcs (5164)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt domaniale de Sénart ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 338 |
| Forêt de Dourdan (34) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 909 |
| Forêt de Milly-la-Forêt (13) ⚠️ | Milly-la-Forêt › 2 Vallées | 847 |
| Forêt de Vayres-sur-Essonne (4) ⚠️ | Vayres-sur-Essonne › Val d'Essonne | 799 |
| Forêt de Milly-la-Forêt (14) ⚠️ | Milly-la-Forêt › 2 Vallées | 588 |
| Forêt de Saint-Cyr-la-Rivière (6) ⚠️ | Saint-Cyr-la-Rivière › Étampois Sud-Essonne | 577 |
| Forêt départementale de la Roche Turpin ⚠️ | Bruyères-le-Châtel › Cœur d'Essonne Agglomération | 550 |
| Forêt de Saint-Arnoult ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 500 |
| Forêt de Champcueil (58) ⚠️ | Champcueil › Val d'Essonne | 472 |
| Forêt de Cerny (19) ⚠️ | Cerny › Val d'Essonne | 464 |
| Forêt de Chalo-Saint-Mars (23) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 452 |
| Forêt de Buno-Bonnevaux (20) ⚠️ | Buno-Bonnevaux › 2 Vallées | 443 |
| Forêt de l'Ouye ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 409 |
| Forêt de Baulne (6) ⚠️ | Baulne › Val d'Essonne | 405 |
| Forêt régionale de Cheptainville (3) ⚠️ | Lardy › Entre Juine et Renarde | 376 |
| Forêt de Fontenay-le-Vicomte (29) ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 332 |
| Forêt de Étréchy (8) ⚠️ | Étréchy › Entre Juine et Renarde | 330 |
| Forêt de Morigny-Champigny (24) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 325 |
| Forêt régionale de Rougeau ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 307 |
| Forêt de Verrières ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 286 |
| Forêt de Saint-Chéron (40) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 280 |
| Forêt de Forges-les-Bains (18) ⚠️ | Forges-les-Bains › Pays de Limours | 257 |
| Forêt de Bouville (10) ⚠️ | Bouville › Étampois Sud-Essonne | 214 |
| Forêt de Dannemois (2) ⚠️ | Dannemois › 2 Vallées | 207 |
| Forêt de Janville-sur-Juine ⚠️ | Janville-sur-Juine › Entre Juine et Renarde | 204 |
| Forêt de Quincy-sous-Sénart ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 204 |
| Forêt de Saint-Vrain (53) ⚠️ | Saint-Vrain › Val d'Essonne | 200 |
| Forêt du Val-Saint-Germain ⚠️ | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 196 |
| Bois Labette ⚠️ | Bruyères-le-Châtel › Cœur d'Essonne Agglomération | 196 |
| Forêt de Moigny-sur-École ⚠️ | Moigny-sur-École › 2 Vallées | 188 |
| Forêt de Auvers-Saint-Georges (2) ⚠️ | Auvers-Saint-Georges › Entre Juine et Renarde | 179 |
| Bois de Baville ⚠️ | Saint-Yon › Entre Juine et Renarde | 176 |
| Bois des Bezelles ⚠️ | Janvry › Pays de Limours | 175 |
| Forêt du Val-Saint-Germain (2) ⚠️ | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 174 |
| Forêt de Limours (4) ⚠️ | Limours › Pays de Limours | 171 |
| Forêt de Yerres (31) ⚠️ | Yerres › Val d'Yerres Val de Seine | 167 |
| Forêt domaniale d'Angervilliers ⚠️ | Angervilliers › Pays de Limours | 166 |
| Forêt de Roinville (14) ⚠️ | Roinville › Le Dourdannais en Hurepoix | 153 |
| Forêt du Mérévillois (25) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 151 |
| Forêt de Courdimanche-sur-Essonne (3) ⚠️ | Courdimanche-sur-Essonne › 2 Vallées | 148 |
| Forêt de Bouray-sur-Juine (2) ⚠️ | Bouray-sur-Juine › Entre Juine et Renarde | 147 |
| Forêt de Champcueil (56) ⚠️ | Champcueil › Val d'Essonne | 145 |
| Forêt de Buno-Bonnevaux (21) ⚠️ | Buno-Bonnevaux › 2 Vallées | 143 |
| Bois de la Guyonnerie ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 140 |
| Forêt de Courances (11) | Courances › 2 Vallées | 125 |
| Bois du Chat Noir | Bièvres › Versailles Grand Parc (Essonne) | 122 |
| Forêt de Bouville (9) | Bouville › Étampois Sud-Essonne | 118 |
| Forêt de Saint-Cyr-sous-Dourdan (11) | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 115 |
| Forêt de Oncy-sur-École (3) | Oncy-sur-École › 2 Vallées | 107 |
| Forêt de Champcueil (2) | Champcueil › Val d'Essonne | 107 |
| Bois du Boulay | Breux-Jouy › Le Dourdannais en Hurepoix | 102 |
| Forêt de Breux-Jouy (8) | Breux-Jouy › Le Dourdannais en Hurepoix | 102 |
| Forêt de Moigny-sur-École (5) | Moigny-sur-École › 2 Vallées | 100 |
| Forêt départementale du Rocher de Saulx | Saulx-les-Chartreux › Communauté Paris-Saclay | 97 |
| Forêt de Souzy-la-Briche (8) | Souzy-la-Briche › Entre Juine et Renarde | 97 |
| Forêt de Boullay-les-Troux | Boullay-les-Troux › Pays de Limours | 96 |
| Forêt de Saint-Cyr-sous-Dourdan (10) | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 96 |
| Forêt de Roinville (10) | Roinville › Le Dourdannais en Hurepoix | 93 |
| Forêt de Chalo-Saint-Mars | Chalo-Saint-Mars › Étampois Sud-Essonne | 89 |
| Forêt de Guigneville-sur-Essonne | Guigneville-sur-Essonne › Val d'Essonne | 86 |
| Forêt de Gironville-sur-Essonne | Gironville-sur-Essonne › 2 Vallées | 80 |
| Forêt régionale de Cheptainville | Lardy › Entre Juine et Renarde | 80 |
| Forêt de Cerny | Cerny › Val d'Essonne | 79 |
| Forêt de Maisse (23) | Maisse › 2 Vallées | 78 |
| Forêt de Puiselet-le-Marais (2) | Puiselet-le-Marais › Étampois Sud-Essonne | 77 |
| Forêt de Étampes (70) | Étampes › Étampois Sud-Essonne | 77 |
| Forêt de Souzy-la-Briche (7) | Souzy-la-Briche › Entre Juine et Renarde | 76 |
| Forêt de Linas (20) | Linas › Communauté Paris-Saclay | 76 |
| Forêt de Boutigny-sur-Essonne | Boutigny-sur-Essonne › 2 Vallées | 75 |
| Forêt de Villeconin (24) | Villeconin › Entre Juine et Renarde | 75 |
| Forêt de Morigny-Champigny (3) | Morigny-Champigny › Étampois Sud-Essonne | 74 |
| Base de loisirs du Port-aux-Cerises | Draveil › Val d'Yerres Val de Seine | 74 |
| Forêt de Sermaise (25) | Sermaise › Le Dourdannais en Hurepoix | 72 |
| Forêt de Corbreuse (8) | Corbreuse › Le Dourdannais en Hurepoix | 71 |
| Forêt de Boissy-le-Sec | Boissy-le-Sec › Étampois Sud-Essonne | 70 |
| Le Bois de Saint-Eutrope | Fleury-Mérogis › Cœur d'Essonne Agglomération | 69 |
| Bois des Fossés | Marcoussis › Communauté Paris-Saclay | 69 |
| Bois de la Grange | Yerres › Val d'Yerres Val de Seine | 66 |
| Forêt de Maisse (3) | Maisse › 2 Vallées | 63 |
| Bois des Carrés | Marcoussis › Communauté Paris-Saclay | 62 |
| Bois de Guillerval (2) | Guillerval › Étampois Sud-Essonne | 60 |
| Forêt de Puiselet-le-Marais | Puiselet-le-Marais › Étampois Sud-Essonne | 59 |
| Forêt de Lisses | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 58 |
| Forêt communale de Gif-sur-Yvette | Gif-sur-Yvette › Communauté Paris-Saclay | 58 |
| Forêt de Angervilliers (4) | Angervilliers › Pays de Limours | 57 |
| Parc de Villeroy | Mennecy › Val d'Essonne | 56 |
| Domaine départemental de Chamarande | Chamarande › Entre Juine et Renarde | 56 |
| Forêt de Maisse (2) | Maisse › 2 Vallées | 55 |
| Forêt de Boissy-sous-Saint-Yon | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 55 |
| Forêt de Villeconin (23) | Villeconin › Entre Juine et Renarde | 54 |
| Forêt de Puiselet-le-Marais (29) | Puiselet-le-Marais › Étampois Sud-Essonne | 54 |
| Forêt de Cerny (2) | Cerny › Val d'Essonne | 53 |
| Forêt de Dourdan (40) | Roinville › Le Dourdannais en Hurepoix | 53 |
| Forêt de Étréchy (9) | Étréchy › Entre Juine et Renarde | 51 |
| Forêt de Fontenay-lès-Briis (15) | Fontenay-lès-Briis › Pays de Limours | 51 |
| Forêt de Itteville (25) | Itteville › Val d'Essonne | 51 |
| Forêt de Boissy-le-Sec (13) | Boissy-le-Sec › Étampois Sud-Essonne | 50 |
| Le Bois des Trous | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 49 |
| Forêt domaniale de Saint-Eutrope | Fleury-Mérogis › Cœur d'Essonne Agglomération | 49 |
| Forêt de la Coudraye | Champcueil › Val d'Essonne | 48 |
| Base Régionale de Loisirs d'Étampes | Étampes › Étampois Sud-Essonne | 47 |
| Bois des Nots | Vaugrigneuse › Pays de Limours | 47 |
| Forêt de Boissy-le-Sec (17) | Boissy-le-Sec › Étampois Sud-Essonne | 47 |
| Forêt de Brétigny-sur-Orge (2) | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 46 |
| Forêt des Granges-le-Roi (4) | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 46 |
| Bois d'Aigrefoin | Gif-sur-Yvette › Communauté Paris-Saclay | 45 |
| Forêt de Villeconin (13) | Villeconin › Entre Juine et Renarde | 45 |
| Forêt de Saclas (23) | Saclas › Étampois Sud-Essonne | 44 |
| Forêt de Mennecy (104) | Mennecy › Val d'Essonne | 44 |
| Forêt de Courances (10) | Courances › 2 Vallées | 44 |
| Forêt départementale de la Tête-Ronde | Villiers-le-Bâcle › Communauté Paris-Saclay | 44 |
| Forêt de Guigneville-sur-Essonne (3) | Guigneville-sur-Essonne › Val d'Essonne | 43 |
| Bois du Loup Pendu | Bièvres › Versailles Grand Parc (Essonne) | 43 |
| Forêt de Ollainville (13) | Ollainville › Cœur d'Essonne Agglomération | 42 |
| Forêt régionale de Saint-Vrain | Saint-Vrain › Val d'Essonne | 42 |
| Forêt de Morigny-Champigny (25) | Morigny-Champigny › Étampois Sud-Essonne | 41 |
| Forêt de Cerny (6) | Cerny › Val d'Essonne | 40 |
| Forêt de Saint-Germain-lès-Corbeil (7) | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 39 |
| Parc de Montmirault | Cerny › Val d'Essonne | 38 |
| Forêt de Sermaise (6) | Sermaise › Le Dourdannais en Hurepoix | 37 |
| Forêt de Boigneville (50) | Boigneville › 2 Vallées | 37 |
| Forêt de Gometz-la-Ville (21) | Gometz-la-Ville › Pays de Limours | 37 |
| Forêt de Limours (2) | Limours › Pays de Limours | 36 |
| Forêt de Lisses (30) | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 36 |
| Parc de Trousseau | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 35 |
| Forêt de Saint-Maurice-Montcouronne (32) | Saint-Maurice-Montcouronne › Pays de Limours | 34 |
| Forêt de Fontenay-lès-Briis (3) | Fontenay-lès-Briis › Pays de Limours | 33 |
| Forêt de Saint-Chéron | Saint-Chéron › Le Dourdannais en Hurepoix | 33 |
| Forêt de Courson-Monteloup (5) | Courson-Monteloup › Pays de Limours | 33 |
| Bois du Gros Chêne | La Ville-du-Bois › Communauté Paris-Saclay | 33 |
| Bois de Itteville | Itteville › Val d'Essonne | 32 |
| Forêt de Saint-Maurice-Montcouronne (17) | Saint-Maurice-Montcouronne › Pays de Limours | 32 |
| Forêt de Itteville (26) | Itteville › Val d'Essonne | 32 |
| Forêt de Limours | Limours › Pays de Limours | 31 |
| Forêt de Dourdan (38) | Dourdan › Le Dourdannais en Hurepoix | 31 |
| Forêt de Saint-Vrain (54) | Saint-Vrain › Val d'Essonne | 31 |
| Forêt de Brières-les-Scellés | Brières-les-Scellés › Étampois Sud-Essonne | 30 |
| Forêt du Mérévillois (3) | Le Mérévillois › Étampois Sud-Essonne | 30 |
| Forêt de Villebon-sur-Yvette (8) | Villebon-sur-Yvette › Communauté Paris-Saclay | 30 |
| Forêt de Briis-sous-Forges | Briis-sous-Forges › Pays de Limours | 29 |
| Forêt des Molières (2) | Les Molières › Pays de Limours | 29 |
| Domaine départemental de Méréville | Le Mérévillois › Étampois Sud-Essonne | 29 |
| Forêt du Val-Saint-Germain (6) | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 29 |
| Forêt de Guigneville-sur-Essonne (2) | Guigneville-sur-Essonne › Val d'Essonne | 28 |
| Bois Bouligneau | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 28 |
| Forêt de Angervilliers | Angervilliers › Pays de Limours | 28 |
| Forêt de Chauffour-lès-Étréchy (3) | Étréchy › Entre Juine et Renarde | 28 |
| Forêt de Boutervilliers | Boutervilliers › Étampois Sud-Essonne | 28 |
| Forêt de Lisses (32) | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 28 |
| Forêt de Boigneville (52) | Boigneville › 2 Vallées | 28 |
| Forêt de Fontenay-lès-Briis | Fontenay-lès-Briis › Pays de Limours | 27 |
| Forêt de Valpuiseaux (2) | Valpuiseaux › Étampois Sud-Essonne | 27 |
| Forêt de Dourdan (18) | Dourdan › Le Dourdannais en Hurepoix | 27 |
| Forêt de Montgeron (36) | Montgeron › Val d'Yerres Val de Seine | 27 |
| Forêt départementale du Bois des Gelles | Villebon-sur-Yvette › Communauté Paris-Saclay | 27 |
| Forêt domaniale de Palaiseau | Palaiseau › Communauté Paris-Saclay | 27 |
| Forêt de Montgeron | Montgeron › Val d'Yerres Val de Seine | 26 |
| Forêt de Limours (3) | Limours › Pays de Limours | 26 |
| Forêt de Angervilliers (10) | Angervilliers › Pays de Limours | 26 |
| Forêt de Corbreuse (7) | Corbreuse › Le Dourdannais en Hurepoix | 26 |
| Forêt de Janville-sur-Juine (4) | Janville-sur-Juine › Entre Juine et Renarde | 25 |
| Forêt du Coudray-Montceaux (2) | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 25 |
| Forêt de La Forêt-le-Roi | La Forêt-le-Roi › Le Dourdannais en Hurepoix | 25 |
| Forêt de Boigneville (51) | Boigneville › 2 Vallées | 25 |
| Forêt de Janville-sur-Juine (3) | Janville-sur-Juine › Entre Juine et Renarde | 24 |
| Bois des Prés-Hauts | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 24 |
| Forêt de Valpuiseaux | Valpuiseaux › Étampois Sud-Essonne | 24 |
| Forêt de Étampes | Étampes › Étampois Sud-Essonne | 24 |
| Forêt de Écharcon (4) | Écharcon › Val d'Essonne | 24 |
| Forêt de Étiolles (2) | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 24 |
| Forêt de Marolles-en-Hurepoix (33) | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 24 |
| Forêt de Étampes (71) | Étampes › Étampois Sud-Essonne | 24 |
| Forêt de Tigery (50) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 24 |
| Forêt de Itteville (2) | Itteville › Val d'Essonne | 23 |
| Forêt de Boutigny-sur-Essonne (2) | Boutigny-sur-Essonne › 2 Vallées | 23 |
| Parc Nord | Les Ulis › Communauté Paris-Saclay | 23 |
| Forêt de Valpuiseaux (31) | Valpuiseaux › Étampois Sud-Essonne | 23 |
| Forêt de Tigery (48) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 23 |
| Parc Départemental de Fontenay-le-Vicomte | Fontenay-le-Vicomte › Val d'Essonne | 23 |
| Forêt de Dourdan (43) | Dourdan › Le Dourdannais en Hurepoix | 23 |
| Forêt de Marolles-en-Hurepoix (2) | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 22 |
| Forêt de Bures-sur-Yvette | Bures-sur-Yvette › Communauté Paris-Saclay | 22 |
| Parc Urbain Georges Brassens | Massy › Communauté Paris-Saclay | 22 |
| Forêt de Sermaise (20) | Sermaise › Le Dourdannais en Hurepoix | 22 |
| Bois de Sainte-Radegonde | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 21 |
| Forêt de Auvers-Saint-Georges | Villeneuve-sur-Auvers › Entre Juine et Renarde | 20 |
| Forêt de Maisse | Maisse › 2 Vallées | 20 |
| Forêt du Val-Saint-Germain (4) | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 20 |
| Forêt de Boussy-Saint-Antoine (19) | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 20 |
| Forêt de Roinville (11) | Roinville › Le Dourdannais en Hurepoix | 20 |
| Forêt de Igny (11) | Vauhallan › Communauté Paris-Saclay | 20 |
| Bois de Draveil (20) | Draveil › Val d'Yerres Val de Seine | 20 |
| Bois de la Grille Noire | Orsay › Communauté Paris-Saclay | 19 |
| Forêt de Chamarande (8) | Chamarande › Entre Juine et Renarde | 19 |
| Forêt de Dannemois (4) | Dannemois › 2 Vallées | 19 |
| Bois de la Vauve | Palaiseau › Communauté Paris-Saclay | 19 |
| Forêt de Cheptainville | Cheptainville › Cœur d'Essonne Agglomération | 18 |
| Forêt de Saint-Chéron (16) | Saint-Chéron › Le Dourdannais en Hurepoix | 18 |
| Bois de Linas | Linas › Communauté Paris-Saclay | 18 |
| Forêt de Dourdan (21) | Dourdan › Le Dourdannais en Hurepoix | 18 |
| Forêt de Tigery (31) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 18 |
| Forêt de Saint-Maurice-Montcouronne (31) | Saint-Maurice-Montcouronne › Pays de Limours | 18 |
| Forêt de Gironville-sur-Essonne (23) | Gironville-sur-Essonne › 2 Vallées | 18 |
| Forêt de Dourdan (41) | Dourdan › Le Dourdannais en Hurepoix | 18 |
| Parc François Mitterrand | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 17 |
| Domaine de Montjean | Wissous › Communauté Paris-Saclay | 17 |
| Forêt de Maisse (9) | Maisse › 2 Vallées | 17 |
| Bois de Guillerval (3) | Guillerval › Étampois Sud-Essonne | 17 |
| Forêt de Boissy-le-Sec (14) | Boissy-le-Sec › Étampois Sud-Essonne | 17 |
| Forêt de Dourdan (14) | Dourdan › Le Dourdannais en Hurepoix | 17 |
| Forêt de Montéclin | Bièvres › Versailles Grand Parc (Essonne) | 17 |
| Forêt de Quincy-sous-Sénart (20) | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 17 |
| Forêt de Tigery (33) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 17 |
| Forêt de Tigery (39) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 17 |
| Forêt de Villiers-le-Bâcle (24) | Villiers-le-Bâcle › Communauté Paris-Saclay | 17 |
| Forêt de Évry-Courcouronnes (25) | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 17 |
| Bois de la Garenne | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 16 |
| Bois Courtin | Villebon-sur-Yvette › Communauté Paris-Saclay | 16 |
| Forêt de Breux-Jouy (4) | Breux-Jouy › Le Dourdannais en Hurepoix | 16 |
| Forêt de Cerny (8) | Cerny › Val d'Essonne | 16 |
| Forêt de Saint-Maurice-Montcouronne (11) | Saint-Maurice-Montcouronne › Pays de Limours | 16 |
| Forêt de Tigery (47) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 16 |
| Bois de la Cyprenne | Orsay › Communauté Paris-Saclay | 16 |
| Bois de la Turaude | La Ville-du-Bois › Communauté Paris-Saclay | 16 |
| Parc des Coquibus | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 15 |
| Grand Val | Varennes-Jarcy › Orée de la Brie (Essonne) | 15 |
| Parc du Gros Buisson | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 15 |
| Forêt de Draveil (5) | Draveil › Val d'Yerres Val de Seine | 15 |
| Forêt de Vert-le-Grand (5) | Vert-le-Grand › Val d'Essonne | 15 |
| Bois du Mérévillois | Le Mérévillois › Étampois Sud-Essonne | 15 |
| Forêt de Milly-la-Forêt (4) | Milly-la-Forêt › 2 Vallées | 15 |
| Forêt de Breuillet (13) | Breuillet › Cœur d'Essonne Agglomération | 15 |
| Forêt de Vert-le-Grand (8) | Vert-le-Grand › Val d'Essonne | 15 |
| Forêt de Sermaise (23) | Sermaise › Le Dourdannais en Hurepoix | 15 |
| Forêt de Quincy-sous-Sénart (24) | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 15 |
| Bois Persan | Orsay › Communauté Paris-Saclay | 15 |
| Forêt de Saint-Pierre-du-Perray (51) | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 15 |
| Bois de Beaulieu | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 14 |
| Parc de Chanteloup | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 14 |
| Forêt du Plessis-Pâté | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 14 |
| Forêt de Saint-Chéron (23) | Saint-Chéron › Le Dourdannais en Hurepoix | 14 |
| Forêt de Étiolles | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 14 |
| Bois de Wissous (4) | Wissous › Communauté Paris-Saclay | 14 |
| Forêt du Coudray-Montceaux (56) | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 14 |
| Forêt de Dourdan (35) | Dourdan › Le Dourdannais en Hurepoix | 14 |
| Forêt de Saint-Cyr-sous-Dourdan (12) | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 14 |
| Forêt de Ballancourt-sur-Essonne (77) | Ballancourt-sur-Essonne › Val d'Essonne | 14 |
| Forêt de Varennes-Jarcy | Varennes-Jarcy › Orée de la Brie (Essonne) | 13 |
| Forêt de Morigny-Champigny (2) | Morigny-Champigny › Étampois Sud-Essonne | 13 |
| Forêt de Valpuiseaux (3) | Valpuiseaux › Étampois Sud-Essonne | 13 |
| Forêt de Boissy-le-Sec (3) | Boissy-le-Sec › Étampois Sud-Essonne | 13 |
| Forêt de Bures-sur-Yvette (2) | Bures-sur-Yvette › Communauté Paris-Saclay | 13 |
| Forêt de Villeneuve-sur-Auvers (2) | Villeneuve-sur-Auvers › Entre Juine et Renarde | 13 |
| Forêt des Ulis (4) | Les Ulis › Communauté Paris-Saclay | 13 |
| Domaine Régional du Bois Chardon | Draveil › Val d'Yerres Val de Seine | 13 |
| Parc de la Grange | Yerres › Val d'Yerres Val de Seine | 13 |
| Forêt de Quincy-sous-Sénart (25) | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 13 |
| Forêt domaniale du Bréau | Dourdan › Le Dourdannais en Hurepoix | 13 |
| Parc naturel du Perray | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 13 |
| Parc de Saint-Vrain (2) | Saint-Vrain › Val d'Essonne | 13 |
| Bois de Yerres (2) | Yerres › Val d'Yerres Val de Seine | 12 |
| Forêt de Vigneux-sur-Seine (5) | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 12 |
| Forêt de Cheptainville (8) | Cheptainville › Cœur d'Essonne Agglomération | 12 |
| Forêt de Étiolles (10) | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 12 |
| Bois de Corbeville | Orsay › Communauté Paris-Saclay | 12 |
| Forêt Départementale de Bellejame | Linas › Communauté Paris-Saclay | 12 |
| Forêt de Dannemois | Dannemois › 2 Vallées | 11 |
| Forêt de Chalou-Moulineux | Chalou-Moulineux › Étampois Sud-Essonne | 11 |
| Forêt de Forges-les-Bains | Forges-les-Bains › Pays de Limours | 11 |
| Forêt de Draveil (4) | Draveil › Val d'Yerres Val de Seine | 11 |
| Parc de la Galanderie | La Norville › Cœur d'Essonne Agglomération | 11 |
| Bois de la Garenne (3) | La Norville › Cœur d'Essonne Agglomération | 11 |
| Domaine de Gillevoisin | Janville-sur-Juine › Entre Juine et Renarde | 11 |
| Forêt de Dourdan (19) | Dourdan › Le Dourdannais en Hurepoix | 11 |
| Forêt de Dourdan (20) | Dourdan › Le Dourdannais en Hurepoix | 11 |
| Forêt de Ris-Orangis (7) | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 11 |
| Forêt de Sainte-Geneviève-des-Bois (7) | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 11 |
| Forêt de Fontenay-le-Vicomte (31) | Fontenay-le-Vicomte › Val d'Essonne | 11 |
| Forêt de Évry-Courcouronnes | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 10 |
| Bois de Sillery | Épinay-sur-Orge › Communauté Paris-Saclay | 10 |
| Forêt de Fleury-Mérogis | Fleury-Mérogis › Cœur d'Essonne Agglomération | 10 |
| Forêt de Bouville | Bouville › Étampois Sud-Essonne | 10 |
| Parc Henri Fabre (2) | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 10 |
| Forêt de Abbéville-la-Rivière (8) | Abbéville-la-Rivière › Étampois Sud-Essonne | 10 |
| Forêt de Villeconin (19) | Villeconin › Entre Juine et Renarde | 10 |
| Espace Naturel de Vilgénis | Massy › Communauté Paris-Saclay | 10 |
| Forêt de Marcoussis (11) | Marcoussis › Communauté Paris-Saclay | 10 |
| Bois de Saint-Eloi | La Ville-du-Bois › Communauté Paris-Saclay | 10 |
| Forêt de Tigery (34) | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 10 |
| Forêt du Val-Saint-Germain (9) | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 10 |
| Forêt de Forges-les-Bains (19) | Forges-les-Bains › Pays de Limours | 10 |
| Forêt de Valpuiseaux (48) | Valpuiseaux › Étampois Sud-Essonne | 10 |
| Forêt de Saint-Maurice-Montcouronne (33) | Saint-Maurice-Montcouronne › Pays de Limours | 10 |
| Les Blairies | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 10 |
| Parc des Loges ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 9 |
| Forêt de Fleury-Mérogis (2) ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 9 |
| Forêt de Vaugrigneuse ⚠️ | Vaugrigneuse › Pays de Limours | 9 |
| Forêt de Saint-Yon ⚠️ | Saint-Yon › Entre Juine et Renarde | 9 |
| Forêt de Pussay (11) ⚠️ | Pussay › Étampois Sud-Essonne | 9 |
| Bois des Templiers ⚠️ | Longjumeau › Communauté Paris-Saclay | 9 |
| Butte Chaumont ⚠️ | Champlan › Communauté Paris-Saclay | 9 |
| Forêt des Granges-le-Roi (8) ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 9 |
| Forêt de Forges-les-Bains (6) ⚠️ | Forges-les-Bains › Pays de Limours | 9 |
| Forêt de Saclay (10) ⚠️ | Saclay › Communauté Paris-Saclay | 9 |
| Domaine de Bel Air ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 9 |
| Forêt de Épinay-sous-Sénart (50) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 9 |
| Forêt de Dourdan (30) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 9 |
| Coulée verte du sud parisien ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 9 |
| Coteau des Vignes ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 9 |
| Forêt de Vert-le-Grand ⚠️ | Vert-le-Grand › Val d'Essonne | 8 |
| Forêt de Boussy-Saint-Antoine ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 8 |
| Bois de Athis-Mons ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 8 |
| Bois de Graville ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 8 |
| Forêt de Draveil ⚠️ | Draveil › Val d'Yerres Val de Seine | 8 |
| Bois de Croulard ⚠️ | Briis-sous-Forges › Pays de Limours | 8 |
| Le Parc des Tourelles ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 8 |
| Forêt de Villebon-sur-Yvette (3) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 8 |
| Forêt de Champmotteux ⚠️ | Champmotteux › Étampois Sud-Essonne | 8 |
| Forêt de Congerville-Thionville ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 8 |
| Forêt de Videlles (5) ⚠️ | Videlles › 2 Vallées | 8 |
| Forêt de Milly-la-Forêt (3) ⚠️ | Milly-la-Forêt › 2 Vallées | 8 |
| Parc du lac ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 8 |
| Forêt de Angervilliers (3) ⚠️ | Angervilliers › Pays de Limours | 8 |
| Forêt de Marcoussis (10) ⚠️ | Marcoussis › Communauté Paris-Saclay | 8 |
| Forêt de Chalou-Moulineux (4) ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 8 |
| Forêt de Fontenay-lès-Briis (11) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 8 |
| Forêt de Plessis-Saint-Benoist (2) ⚠️ | Plessis-Saint-Benoist › Étampois Sud-Essonne | 8 |
| Forêt du Coudray-Montceaux (27) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 8 |
| Forêt de Massy (16) ⚠️ | Massy › Communauté Paris-Saclay | 8 |
| Forêt des Molières (7) ⚠️ | Les Molières › Pays de Limours | 8 |
| Forêt de Maisse (19) ⚠️ | Maisse › 2 Vallées | 8 |
| Forêt de Courances (7) ⚠️ | Courances › 2 Vallées | 8 |
| Bois de Saint-Jean-de-Beauregard (4) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 8 |
| Bois de Villebon-sur-Yvette (21) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 8 |
| Forêt de Quincy-sous-Sénart (22) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 8 |
| Forêt de Tigery (41) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 8 |
| Forêt de Dourdan (31) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 8 |
| Forêt de Brières-les-Scellés (11) ⚠️ | Brières-les-Scellés › Étampois Sud-Essonne | 8 |
| Forêt de Dourdan (39) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 8 |
| Forêt de Palaiseau (38) ⚠️ | Palaiseau › Communauté Paris-Saclay | 8 |
| Forêt de Baulne ⚠️ | Baulne › Val d'Essonne | 7 |
| Forêt de D'Huison-Longueville ⚠️ | D'Huison-Longueville › Val d'Essonne | 7 |
| Forêt de Vigneux-sur-Seine ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 7 |
| Forêt de Gironville-sur-Essonne (2) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 7 |
| Bois des Genoux Blancs ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 7 |
| Forêt de Limours (6) ⚠️ | Limours › Pays de Limours | 7 |
| Forêt de Saint-Chéron (10) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 7 |
| Forêt de Saint-Maurice-Montcouronne (5) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 7 |
| Forêt de Longpont-sur-Orge (3) ⚠️ | Villiers-sur-Orge › Cœur d'Essonne Agglomération | 7 |
| Forêt de Ollainville (3) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 7 |
| Bois de Guillerval ⚠️ | Guillerval › Étampois Sud-Essonne | 7 |
| Forêt de Guillerval (12) ⚠️ | Guillerval › Étampois Sud-Essonne | 7 |
| Forêt de Étréchy (4) ⚠️ | Étréchy › Entre Juine et Renarde | 7 |
| Forêt de Limours (10) ⚠️ | Limours › Pays de Limours | 7 |
| Bois des Gallaines ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 7 |
| Domaine départemental de Montauger ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 7 |
| Forêt de Évry-Courcouronnes (18) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 7 |
| Parc Léonard de Vinci ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 7 |
| Forêt de Longpont-sur-Orge (10) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 7 |
| Forêt de Longpont-sur-Orge (12) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 7 |
| Forêt de Dourdan (25) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 7 |
| Forêt de Ballancourt-sur-Essonne (72) ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 7 |
| Forêt de Leudeville (29) ⚠️ | Leudeville › Val d'Essonne | 7 |
| Bois de Monsieur ⚠️ | La Ville-du-Bois › Communauté Paris-Saclay | 7 |
| Forêt de Vigneux-sur-Seine (15) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 7 |
| Domaine de la Saussaie ⚠️ | Vert-le-Grand › Val d'Essonne | 7 |
| Forêt de Maisse (17) ⚠️ | Maisse › 2 Vallées | 7 |
| Bois de Bures-sur-Yvette (4) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 7 |
| Bois de Bures-sur-Yvette (7) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 7 |
| Forêt de Tigery (45) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 7 |
| Bois de la Gilquinière ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 7 |
| Forêt de Savigny-sur-Orge (9) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 7 |
| Forêt de Dourdan (33) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 7 |
| Forêt du Mérévillois (27) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 7 |
| Forêt de Longpont-sur-Orge (19) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 7 |
| Forêt du Coudray-Montceaux (61) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 7 |
| Forêt de Champcueil (57) ⚠️ | Champcueil › Val d'Essonne | 7 |
| Forêt de Varennes-Jarcy (27) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 7 |
| Parc des Templiers ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 6 |
| Bois de Fourcherolles ⚠️ | Palaiseau › Communauté Paris-Saclay | 6 |
| Forêt de La Ville-du-Bois ⚠️ | La Ville-du-Bois › Communauté Paris-Saclay | 6 |
| Forêt de Saint-Germain-lès-Arpajon ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 6 |
| Forêt de Gometz-le-Châtel ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 6 |
| Parc des Deux Lacs ⚠️ | Villejust › Communauté Paris-Saclay | 6 |
| Parc du Château de l'Arbalète ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 6 |
| Parc Morel d’Arleux ⚠️ | Brunoy › Val d'Yerres Val de Seine | 6 |
| Forêt de Oncy-sur-École (2) ⚠️ | Oncy-sur-École › 2 Vallées | 6 |
| Forêt de Limours (5) ⚠️ | Limours › Pays de Limours | 6 |
| Bois de Draveil (7) ⚠️ | Draveil › Val d'Yerres Val de Seine | 6 |
| Sablière ⚠️ | Étréchy › Entre Juine et Renarde | 6 |
| Forêt de Gometz-le-Châtel (4) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 6 |
| Forêt de Gometz-le-Châtel (5) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 6 |
| Forêt de Janvry (8) ⚠️ | Janvry › Pays de Limours | 6 |
| Bois de Saint-Chéron (2) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 6 |
| Parc de Petit-Vaux ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 6 |
| Forêt de Étréchy (3) ⚠️ | Étréchy › Entre Juine et Renarde | 6 |
| Forêt de Étampes (8) ⚠️ | Étampes › Étampois Sud-Essonne | 6 |
| Forêt de Guigneville-sur-Essonne (8) ⚠️ | Guigneville-sur-Essonne › Val d'Essonne | 6 |
| Forêt de Palaiseau (5) ⚠️ | Palaiseau › Communauté Paris-Saclay | 6 |
| Parc des Célestins ⚠️ | Marcoussis › Communauté Paris-Saclay | 6 |
| Parc du Grand Veneur ⚠️ | Soisy-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 6 |
| Parc de Brétigny-sur-Orge (2) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 6 |
| Forêt de Grigny (7) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 6 |
| Forêt de Boullay-les-Troux (4) ⚠️ | Boullay-les-Troux › Pays de Limours | 6 |
| Parc Clause Bois-Badeau ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 6 |
| Forêt de Richarville (5) ⚠️ | Richarville › Le Dourdannais en Hurepoix | 6 |
| Forêt de Milly-la-Forêt (12) ⚠️ | Milly-la-Forêt › 2 Vallées | 6 |
| Bois de Champcueil ⚠️ | Champcueil › Val d'Essonne | 6 |
| Forêt des Ulis (9) ⚠️ | Les Ulis › Communauté Paris-Saclay | 6 |
| Forêt de Moigny-sur-École (2) ⚠️ | Moigny-sur-École › 2 Vallées | 6 |
| Forêt de Boigneville (46) ⚠️ | Boigneville › 2 Vallées | 6 |
| Forêt de Tigery (38) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 6 |
| Forêt de Angervilliers (15) ⚠️ | Angervilliers › Pays de Limours | 6 |
| Forêt de Longpont-sur-Orge (18) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 6 |
| Le Bois des Roches ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 6 |
| Forêt de Dourdan (42) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 6 |
| Forêt de Vert-le-Petit (20) ⚠️ | Vert-le-Petit › Val d'Essonne | 6 |
| Forêt de Varennes-Jarcy (26) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 6 |
| Forêt de Vigneux-sur-Seine (41) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 6 |
| Forêt de La Ferté-Alais ⚠️ | La Ferté-Alais › Val d'Essonne | 5 |
| Forêt de Guigneville-sur-Essonne (5) ⚠️ | Guigneville-sur-Essonne › Val d'Essonne | 5 |
| Forêt de Cerny (3) ⚠️ | Cerny › Val d'Essonne | 5 |
| Forêt de Vert-le-Grand (2) ⚠️ | Vert-le-Grand › Val d'Essonne | 5 |
| Forêt de Leudeville (3) ⚠️ | Leudeville › Val d'Essonne | 5 |
| Parc du Rondeau ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 5 |
| Forêt de Ballancourt-sur-Essonne (7) ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 5 |
| Domaine Les Étangs - Espace Arthur Clark ⚠️ | Wissous › Communauté Paris-Saclay | 5 |
| Bois de la Couleuvre ⚠️ | Villeconin › Entre Juine et Renarde | 5 |
| Bois du Poil du Loup ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 5 |
| Forêt de Roinville (4) ⚠️ | Roinville › Le Dourdannais en Hurepoix | 5 |
| Parc Caillebotte ⚠️ | Yerres › Val d'Yerres Val de Seine | 5 |
| Forêt de Vigneux-sur-Seine (3) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 5 |
| Forêt de Angerville (3) ⚠️ | Angerville › Étampois Sud-Essonne | 5 |
| Forêt de Angerville (8) ⚠️ | Angerville › Étampois Sud-Essonne | 5 |
| Forêt de Roinvilliers (2) ⚠️ | Roinvilliers › Étampois Sud-Essonne | 5 |
| Forêt de Maisse (8) ⚠️ | Maisse › 2 Vallées | 5 |
| Forêt de Champmotteux (22) ⚠️ | Champmotteux › Étampois Sud-Essonne | 5 |
| Parc du Moulin ⚠️ | Crosne › Val d'Yerres Val de Seine | 5 |
| Forêt de Valpuiseaux (34) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 5 |
| Forêt du Mérévillois (24) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 5 |
| Forêt de Villemoisson-sur-Orge (3) ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 5 |
| Forêt de Milly-la-Forêt (9) ⚠️ | Milly-la-Forêt › 2 Vallées | 5 |
| Forêt de Villeconin (21) ⚠️ | Villeconin › Entre Juine et Renarde | 5 |
| Forêt de Prunay-sur-Essonne (8) ⚠️ | Prunay-sur-Essonne › 2 Vallées | 5 |
| Forêt de Marolles-en-Hurepoix (19) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 5 |
| Forêt de Avrainville (8) ⚠️ | Avrainville › Cœur d'Essonne Agglomération | 5 |
| Forêt de Saint-Michel-sur-Orge (10) ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 5 |
| Forêt de Saint-Jean-de-Beauregard (7) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 5 |
| parc d'Orgemont ⚠️ | Cerny › Val d'Essonne | 5 |
| Forêt de Mennecy (61) ⚠️ | Mennecy › Val d'Essonne | 5 |
| Forêt de Varennes-Jarcy (7) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 5 |
| Forêt de Boussy-Saint-Antoine (6) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 5 |
| Forêt de Boussy-Saint-Antoine (7) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 5 |
| Forêt de Linas (7) ⚠️ | Linas › Communauté Paris-Saclay | 5 |
| Forêt des Ulis (6) ⚠️ | Les Ulis › Communauté Paris-Saclay | 5 |
| Forêt de Saclay (26) ⚠️ | Saclay › Communauté Paris-Saclay | 5 |
| Forêt de Brétigny-sur-Orge (34) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 5 |
| Forêt de Yerres (32) ⚠️ | Yerres › Val d'Yerres Val de Seine | 5 |
| Forêt de Linas (21) ⚠️ | Linas › Communauté Paris-Saclay | 5 |
| Bois de Montlhéry (11) ⚠️ | Montlhéry › Communauté Paris-Saclay | 5 |
| Forêt de Gironville-sur-Essonne (24) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 5 |
| Forêt de Courdimanche-sur-Essonne ⚠️ | Courdimanche-sur-Essonne › 2 Vallées | 4 |
| Forêt de Saclay (2) ⚠️ | Saclay › Communauté Paris-Saclay | 4 |
| Forêt de Janville-sur-Juine (2) ⚠️ | Janville-sur-Juine › Entre Juine et Renarde | 4 |
| Forêt de Saint-Germain-lès-Arpajon (4) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 4 |
| Forêt de Leudeville (4) ⚠️ | Leudeville › Val d'Essonne | 4 |
| Forêt de Ballancourt-sur-Essonne (6) ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 4 |
| Forêt de Viry-Châtillon (2) ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 4 |
| Forêt de Ris-Orangis (2) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Parc Reigate and Banstead ⚠️ | Brunoy › Val d'Yerres Val de Seine | 4 |
| Forêt de Brétigny-sur-Orge ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 4 |
| Forêt de Ris-Orangis (3) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Athis-Mons ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 4 |
| Parc de la Grande Maison ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 4 |
| Forêt de Palaiseau ⚠️ | Palaiseau › Communauté Paris-Saclay | 4 |
| Forêt de Gironville-sur-Essonne (3) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 4 |
| Parc Pierre ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 4 |
| Bois de la Garenne (2) ⚠️ | Pussay › Étampois Sud-Essonne | 4 |
| Arboretum municipal Roger de Vilmorin ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 4 |
| Forêt de Saint-Chéron (2) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 4 |
| Forêt de Pussay (2) ⚠️ | Pussay › Étampois Sud-Essonne | 4 |
| Forêt de Congerville-Thionville (3) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 4 |
| Forêt de Janvry (3) ⚠️ | Janvry › Pays de Limours | 4 |
| Forêt de Saint-Maurice-Montcouronne (7) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 4 |
| Forêt de Brunoy ⚠️ | Brunoy › Val d'Yerres Val de Seine | 4 |
| Forêt de Crosne (2) ⚠️ | Crosne › Val d'Yerres Val de Seine | 4 |
| Forêt de Abbéville-la-Rivière (2) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 4 |
| Forêt de Angerville (5) ⚠️ | Angerville › Étampois Sud-Essonne | 4 |
| Forêt de Roinvilliers (3) ⚠️ | Roinvilliers › Étampois Sud-Essonne | 4 |
| Parc de l'Eau ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 4 |
| Forêt de Brouy (9) ⚠️ | Brouy › Étampois Sud-Essonne | 4 |
| Forêt de Torfou (3) ⚠️ | Torfou › Entre Juine et Renarde | 4 |
| Forêt de Mespuits (7) ⚠️ | Mespuits › Étampois Sud-Essonne | 4 |
| Forêt de Champmotteux (37) ⚠️ | Champmotteux › Étampois Sud-Essonne | 4 |
| Forêt de Morigny-Champigny (7) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 4 |
| Forêt de Mauchamps (2) ⚠️ | Mauchamps › Entre Juine et Renarde | 4 |
| Forêt de La Forêt-le-Roi (3) ⚠️ | La Forêt-le-Roi › Le Dourdannais en Hurepoix | 4 |
| Forêt de Soisy-sur-École (4) ⚠️ | Soisy-sur-École › 2 Vallées | 4 |
| Forêt de Forges-les-Bains (5) ⚠️ | Forges-les-Bains › Pays de Limours | 4 |
| Parc urbain ⚠️ | Les Ulis › Communauté Paris-Saclay | 4 |
| Forêt de Limours (9) ⚠️ | Limours › Pays de Limours | 4 |
| Parc de Saintry-sur-Seine ⚠️ | Saintry-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Parc des Mares Yvon ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 4 |
| Forêt de Buno-Bonnevaux (6) ⚠️ | Buno-Bonnevaux › 2 Vallées | 4 |
| Forêt de Draveil (8) ⚠️ | Draveil › Val d'Yerres Val de Seine | 4 |
| Forêt de Villabé (4) ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Crosne (3) ⚠️ | Crosne › Val d'Yerres Val de Seine | 4 |
| Domaine géorgien de Leuville-sur-Orge ⚠️ | Leuville-sur-Orge › Cœur d'Essonne Agglomération | 4 |
| Forêt de Forges-les-Bains (10) ⚠️ | Forges-les-Bains › Pays de Limours | 4 |
| Forêt de Bièvres (9) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 4 |
| Forêt de Boigneville (36) ⚠️ | Boigneville › 2 Vallées | 4 |
| Parc des Trois Parts ⚠️ | Bondoufle › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Parc des Bordes ⚠️ | Bondoufle › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Briis-sous-Forges (18) ⚠️ | Briis-sous-Forges › Pays de Limours | 4 |
| Forêt de Congerville-Thionville (7) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 4 |
| Forêt de Étampes (17) ⚠️ | Étampes › Étampois Sud-Essonne | 4 |
| Forêt de Étampes (52) ⚠️ | Étampes › Étampois Sud-Essonne | 4 |
| Forêt de Étampes (65) ⚠️ | Étampes › Étampois Sud-Essonne | 4 |
| Forêt de Richarville (11) ⚠️ | Richarville › Le Dourdannais en Hurepoix | 4 |
| Parc animalier de Janvry ⚠️ | Janvry › Pays de Limours | 4 |
| Parc de Villiers-le-Bâcle ⚠️ | Villiers-le-Bâcle › Communauté Paris-Saclay | 4 |
| Forêt de Plessis-Saint-Benoist ⚠️ | Plessis-Saint-Benoist › Étampois Sud-Essonne | 4 |
| Forêt de Chalo-Saint-Mars (22) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 4 |
| Forêt du Coudray-Montceaux (46) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Vaugrigneuse (6) ⚠️ | Vaugrigneuse › Pays de Limours | 4 |
| Forêt de Vaugrigneuse (7) ⚠️ | Vaugrigneuse › Pays de Limours | 4 |
| Bois de Draveil (10) ⚠️ | Draveil › Val d'Yerres Val de Seine | 4 |
| Bois de Étiolles (15) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Palaiseau (13) ⚠️ | Palaiseau › Communauté Paris-Saclay | 4 |
| Bois de Saint-Pierre-du-Perray (20) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Saclay (19) ⚠️ | Saclay › Communauté Paris-Saclay | 4 |
| Forêt de Morigny-Champigny (23) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 4 |
| Bois de Saclay (12) ⚠️ | Saclay › Communauté Paris-Saclay | 4 |
| Bois de Breuillet (2) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 4 |
| Bois de Breux-Jouy (5) ⚠️ | Breux-Jouy › Le Dourdannais en Hurepoix | 4 |
| Forêt de Tigery (32) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Tigery (35) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Tigery (40) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Tigery (43) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Forêt de Grigny (11) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Bois de Morsang-sur-Orge (6) ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 4 |
| Forêt de Vauhallan (5) ⚠️ | Vauhallan › Communauté Paris-Saclay | 4 |
| Parc Gaston-Jankiewicz ⚠️ | Paray-Vieille-Poste › Grand-Orly Seine Bièvre (Essonne) | 4 |
| Forêt de Saulx-les-Chartreux (12) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 4 |
| Parc d'Avaucourt ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 4 |
| Forêt de Champlan (10) ⚠️ | Champlan › Communauté Paris-Saclay | 4 |
| Forêt de Nozay (7) ⚠️ | Marcoussis › Communauté Paris-Saclay | 4 |
| Forêt de Lisses (29) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 4 |
| Bois Meurier ⚠️ | Égly › Cœur d'Essonne Agglomération | 4 |
| Forêt de Quincy-sous-Sénart (29) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 4 |
| Bois de Nozay ⚠️ | Nozay › Communauté Paris-Saclay | 3 |
| Forêt de Ballancourt-sur-Essonne (2) ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 3 |
| Le Bois des Mares ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 3 |
| Forêt de Saint-Pierre-du-Perray (6) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Fontenay-lès-Briis (2) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 3 |
| Parc de la Noisette ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 3 |
| Forêt de Corbeil-Essonnes ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Bois de Place ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Parc de la Butte aux Grès ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 3 |
| Espace Marcel Dassault ⚠️ | Wissous › Communauté Paris-Saclay | 3 |
| Bois de Montjean ⚠️ | Wissous › Communauté Paris-Saclay | 3 |
| Parc de l'Hôtel de Ville ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 3 |
| Pièce des 30 Arpents ⚠️ | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 3 |
| Pièce de l'Hôtel Dieu ⚠️ | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 3 |
| Forêt des Molières ⚠️ | Les Molières › Pays de Limours | 3 |
| Le Bois Marmotin ⚠️ | Chevannes › Val d'Essonne | 3 |
| Forêt de Torfou ⚠️ | Torfou › Entre Juine et Renarde | 3 |
| Forêt de Gometz-le-Châtel (3) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 3 |
| Forêt de Gif-sur-Yvette (4) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Saclay (4) ⚠️ | Saclay › Communauté Paris-Saclay | 3 |
| Bois de Verrières-le-Buisson (3) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 3 |
| Forêt de Bures-sur-Yvette (3) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Pussay ⚠️ | Pussay › Étampois Sud-Essonne | 3 |
| Forêt de Janvry (7) ⚠️ | Janvry › Pays de Limours | 3 |
| Bois de Saint-Chéron ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 3 |
| Forêt de Saint-Chéron (29) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 3 |
| Parc de Viry-Châtillon (4) ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 3 |
| Bois Badeau ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Forêt des Molières (3) ⚠️ | Les Molières › Pays de Limours | 3 |
| Parc de Étiolles ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Parc de Vigneux-sur-Seine (3) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 3 |
| Le Bouquet de Verrières ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 3 |
| Parc de la Tuilerie ⚠️ | Massy › Communauté Paris-Saclay | 3 |
| Parc de l'Hôtel de Ville (2) ⚠️ | Lardy › Entre Juine et Renarde | 3 |
| Forêt de Angerville (4) ⚠️ | Angerville › Étampois Sud-Essonne | 3 |
| Le Bois d'Arblay ⚠️ | Angerville › Étampois Sud-Essonne | 3 |
| Forêt de Roinvilliers (5) ⚠️ | Roinvilliers › Étampois Sud-Essonne | 3 |
| Forêt de Maisse (4) ⚠️ | Maisse › 2 Vallées | 3 |
| Forêt de Maisse (7) ⚠️ | Maisse › 2 Vallées | 3 |
| Forêt de Puiselet-le-Marais (15) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 3 |
| Forêt de Puiselet-le-Marais (26) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 3 |
| Forêt de Valpuiseaux (11) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 3 |
| Forêt de Guillerval (25) ⚠️ | Guillerval › Étampois Sud-Essonne | 3 |
| Le Grand Parc ⚠️ | Bondoufle › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Boissy-le-Sec (9) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 3 |
| Forêt de Saint-Cyr-sous-Dourdan (3) ⚠️ | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 3 |
| Forêt de Saint-Cyr-sous-Dourdan (6) ⚠️ | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 3 |
| Bois de Montgeron ⚠️ | Montgeron › Val d'Yerres Val de Seine | 3 |
| Forêt de Brétigny-sur-Orge (5) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Parc de Villebon-sur-Yvette (2) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Bois de Authon-la-Plaine (3) ⚠️ | Authon-la-Plaine › Étampois Sud-Essonne | 3 |
| Parc de la Nattée ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Sainte-Geneviève-des-Bois (2) ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 3 |
| Parc des Érables ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Parc de Dourdan (2) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 3 |
| Forêt des Granges-le-Roi (2) ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 3 |
| Les Batonneaux ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 3 |
| Bois de Feularde ⚠️ | Saint-Vrain › Val d'Essonne | 3 |
| Forêt de Angervilliers (2) ⚠️ | Angervilliers › Pays de Limours | 3 |
| Bois de Saint Escobille ⚠️ | Plessis-Saint-Benoist › Étampois Sud-Essonne | 3 |
| Forêt de Saint-Maurice-Montcouronne (16) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 3 |
| Forêt de Saclay (8) ⚠️ | Saclay › Communauté Paris-Saclay | 3 |
| Forêt de Saclay (9) ⚠️ | Saclay › Communauté Paris-Saclay | 3 |
| Parc Descartes ⚠️ | Massy › Communauté Paris-Saclay | 3 |
| Parc de la mairie ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 3 |
| Bois de Orsay (4) ⚠️ | Orsay › Communauté Paris-Saclay | 3 |
| Parc Ratel ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 3 |
| Forêt de Verrières-le-Buisson (3) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 3 |
| Bois de Lisses (6) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Parc Jean Vilar ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Forêt de Villebon-sur-Yvette (4) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Cheptainville (14) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 3 |
| Forêt de Cheptainville (31) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 3 |
| Forêt de Saint-Germain-lès-Arpajon (11) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 3 |
| Forêt de Leuville-sur-Orge (8) ⚠️ | Leuville-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Forêt de Brétigny-sur-Orge (21) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 3 |
| Parc de Saintry-sur-Seine (2) ⚠️ | Saintry-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Dourdan (24) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 3 |
| Forêt de Ris-Orangis (4) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Ris-Orangis (6) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt du Coudray-Montceaux (32) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Chevannes (16) ⚠️ | Chevannes › Val d'Essonne | 3 |
| Bois de Brunoy (3) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 3 |
| Bois de Wissous (8) ⚠️ | Wissous › Communauté Paris-Saclay | 3 |
| Bois de Brunoy (4) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 3 |
| Forêt de Boutigny-sur-Essonne (10) ⚠️ | Boutigny-sur-Essonne › 2 Vallées | 3 |
| Forêt de Brunoy (37) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 3 |
| Forêt de Brunoy (40) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 3 |
| Forêt de Yerres (12) ⚠️ | Yerres › Val d'Yerres Val de Seine | 3 |
| Forêt de Yerres (15) ⚠️ | Yerres › Val d'Yerres Val de Seine | 3 |
| Forêt de Boussy-Saint-Antoine (15) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 3 |
| Parc de Saint Perier ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 3 |
| Forêt de Maisse (16) ⚠️ | Maisse › 2 Vallées | 3 |
| Forêt de Massy (13) ⚠️ | Massy › Communauté Paris-Saclay | 3 |
| Forêt de Vauhallan (2) ⚠️ | Vauhallan › Communauté Paris-Saclay | 3 |
| Bois de Corbeil-Essonnes (8) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Janvry (29) ⚠️ | Janvry › Pays de Limours | 3 |
| Forêt de Marcoussis (18) ⚠️ | Marcoussis › Communauté Paris-Saclay | 3 |
| Forêt de Vigneux-sur-Seine (23) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 3 |
| Bois de Villebon-sur-Yvette ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Bois de Vert-le-Grand (3) ⚠️ | Vert-le-Grand › Val d'Essonne | 3 |
| Parc urbain des Bourguignons ⚠️ | Égly › Cœur d'Essonne Agglomération | 3 |
| Forêt de Angerville (26) ⚠️ | Angerville › Étampois Sud-Essonne | 3 |
| Forêt de Moigny-sur-École (4) ⚠️ | Moigny-sur-École › 2 Vallées | 3 |
| Forêt de Gironville-sur-Essonne (18) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 3 |
| Bois de Palaiseau (11) ⚠️ | Palaiseau › Communauté Paris-Saclay | 3 |
| Bois de Palaiseau (28) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Bois de Villebon-sur-Yvette (9) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Bois de Villebon-sur-Yvette (11) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Bois de Bures-sur-Yvette (5) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 3 |
| Parc de la Coulée Verte (2) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Bois de Bures-sur-Yvette (9) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Quincy-sous-Sénart (4) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 3 |
| Forêt de Quincy-sous-Sénart (14) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 3 |
| Forêt de Tigery (46) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Tigery (49) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 3 |
| Forêt de Boussy-Saint-Antoine (23) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 3 |
| Forêt de Dourdan (32) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 3 |
| Forêt de Saint-Chéron (38) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 3 |
| Forêt de Breux-Jouy (6) ⚠️ | Breux-Jouy › Le Dourdannais en Hurepoix | 3 |
| Forêt de Breux-Jouy (7) ⚠️ | Breux-Jouy › Le Dourdannais en Hurepoix | 3 |
| Forêt de Dourdan (36) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 3 |
| Forêt de Plessis-Saint-Benoist (4) ⚠️ | Plessis-Saint-Benoist › Étampois Sud-Essonne | 3 |
| Forêt de Guillerval (28) ⚠️ | Guillerval › Étampois Sud-Essonne | 3 |
| Forêt de Saulx-les-Chartreux (13) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 3 |
| Forêt de Boussy-Saint-Antoine (45) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 3 |
| Forêt de Roinville (13) ⚠️ | Roinville › Le Dourdannais en Hurepoix | 3 |
| Forêt de Villebon-sur-Yvette (7) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 3 |
| Forêt de Orsay (27) ⚠️ | Orsay › Communauté Paris-Saclay | 3 |
| Forêt de Cheptainville (39) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 3 |
| Forêt de Linas (19) ⚠️ | Linas › Communauté Paris-Saclay | 3 |
| Bois de Draveil (19) ⚠️ | Draveil › Val d'Yerres Val de Seine | 3 |
| Parc intercommunal Eugène Chanlon ⚠️ | Palaiseau › Communauté Paris-Saclay | 3 |
| Bois de Viry-Châtillon (8) ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 3 |
| Bois de Marcoussis (6) ⚠️ | Marcoussis › Communauté Paris-Saclay | 3 |
| Forêt Départementale des Bois Chauveaux ⚠️ | Saclay › Communauté Paris-Saclay | 2 |
| Forêt de Milly-la-Forêt ⚠️ | Milly-la-Forêt › 2 Vallées | 2 |
| Forêt de Milly-la-Forêt (2) ⚠️ | Milly-la-Forêt › 2 Vallées | 2 |
| Forêt de Ballancourt-sur-Essonne ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 2 |
| Forêt de Chevannes ⚠️ | Chevannes › Val d'Essonne | 2 |
| Forêt de Saint-Germain-lès-Arpajon (2) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 2 |
| Forêt de Mennecy ⚠️ | Mennecy › Val d'Essonne | 2 |
| Forêt de Saint-Germain-lès-Corbeil ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois du Chesnay ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Guigneville-sur-Essonne (6) ⚠️ | Guigneville-sur-Essonne › Val d'Essonne | 2 |
| Forêt de Guigneville-sur-Essonne (7) ⚠️ | Guigneville-sur-Essonne › Val d'Essonne | 2 |
| Forêt de Épinay-sous-Sénart ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 2 |
| Bois de Brétigny-sur-Orge ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Île Panchout ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Bois de Yerres ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Parc du pré aux bœufs ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Viry-Châtillon ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Parc de Évry-Courcouronnes ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Le Bois d'Amour ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Saint-Germain-lès-Corbeil (2) ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Leudeville (9) ⚠️ | Leudeville › Val d'Essonne | 2 |
| Forêt de Lisses (2) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Grigny (4) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Morigny-Champigny ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 2 |
| Parc des Champs Foux ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 2 |
| Forêt de Wissous ⚠️ | Wissous › Communauté Paris-Saclay | 2 |
| Forêt de Saulx-les-Chartreux ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 2 |
| Parc de la Theuillerie ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Parc des Grottes ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Saint-Michel-sur-Orge ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Saint-Michel-sur-Orge (2) ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Parc Saint-Michel ⚠️ | Morangis › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Pièce de la Tremblaie ⚠️ | Vert-le-Grand › Val d'Essonne | 2 |
| Forêt de Viry-Châtillon (3) ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Parc du Moulin Roger Moessner ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 2 |
| Parc de la résidence Saint-Jean-Baptiste de la Salle ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Bruyères-le-Châtel ⚠️ | Bruyères-le-Châtel › Cœur d'Essonne Agglomération | 2 |
| Forêt de Boissy-le-Sec (4) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 2 |
| Forêt de Gometz-le-Châtel (2) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 2 |
| Le Parterre - Parc François Mitterand ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 2 |
| Bois de Chalou-Moulineux (2) ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 2 |
| Bois de Chalou-Moulineux (5) ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 2 |
| Parc de Gometz-la-Ville ⚠️ | Gometz-la-Ville › Pays de Limours | 2 |
| Parc de Jaumeron ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Gif-sur-Yvette (10) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Parc de Gif-sur-Yvette ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Dourdan (5) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 2 |
| Forêt de Dourdan (6) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 2 |
| Forêt de Souzy-la-Briche (6) ⚠️ | Souzy-la-Briche › Entre Juine et Renarde | 2 |
| Esplanade de la Mairie ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 2 |
| Parc de Champagne ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Congerville-Thionville (2) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 2 |
| Forêt de Pussay (12) ⚠️ | Pussay › Étampois Sud-Essonne | 2 |
| Forêt de Janvry (2) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Janvry (12) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 2 |
| Forêt de Sermaise (18) ⚠️ | Sermaise › Le Dourdannais en Hurepoix | 2 |
| Forêt de Villiers-sur-Orge ⚠️ | Villiers-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Parc de la Greffière ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 2 |
| Parc Municipal Gravelin ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Parc Entre les Deux Rivières ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Gif-sur-Yvette (14) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Brunoy (2) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 2 |
| Forêt de Longpont-sur-Orge (4) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Étampes (3) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Angerville (7) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Angerville (9) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Angerville (16) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Angerville (18) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Guillerval (4) ⚠️ | Guillerval › Étampois Sud-Essonne | 2 |
| Forêt de Guillerval (8) ⚠️ | Guillerval › Étampois Sud-Essonne | 2 |
| Forêt de Mespuits (2) ⚠️ | Roinvilliers › Étampois Sud-Essonne | 2 |
| Forêt de Bois-Herpin (7) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 2 |
| Forêt de Bois-Herpin (21) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 2 |
| Forêt de Maisse (10) ⚠️ | Maisse › 2 Vallées | 2 |
| Forêt de Saint-Germain-lès-Arpajon (5) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 2 |
| Forêt de Puiselet-le-Marais (6) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 2 |
| Forêt de Boissy-la-Rivière ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 2 |
| Forêt de Puiselet-le-Marais (13) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 2 |
| Forêt de Puiselet-le-Marais (24) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 2 |
| Forêt de Champmotteux (7) ⚠️ | Champmotteux › Étampois Sud-Essonne | 2 |
| Forêt de Prunay-sur-Essonne (3) ⚠️ | Prunay-sur-Essonne › 2 Vallées | 2 |
| Forêt de Gironville-sur-Essonne (5) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 2 |
| Forêt de Champmotteux (31) ⚠️ | Champmotteux › Étampois Sud-Essonne | 2 |
| Forêt de Mespuits (9) ⚠️ | Mespuits › Étampois Sud-Essonne | 2 |
| Forêt de Gironville-sur-Essonne (12) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 2 |
| Forêt de Mespuits (15) ⚠️ | Mespuits › Étampois Sud-Essonne | 2 |
| Forêt de Mespuits (21) ⚠️ | Mespuits › Étampois Sud-Essonne | 2 |
| Forêt de Valpuiseaux (23) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 2 |
| Forêt de Champmotteux (43) ⚠️ | Champmotteux › Étampois Sud-Essonne | 2 |
| Forêt de Champmotteux (44) ⚠️ | Champmotteux › Étampois Sud-Essonne | 2 |
| Forêt de Yerres (4) ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Forêt de Vayres-sur-Essonne ⚠️ | Vayres-sur-Essonne › Val d'Essonne | 2 |
| Forêt de Vayres-sur-Essonne (2) ⚠️ | Vayres-sur-Essonne › Val d'Essonne | 2 |
| Forêt de Valpuiseaux (33) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 2 |
| Forêt de Courdimanche-sur-Essonne (5) ⚠️ | Courdimanche-sur-Essonne › 2 Vallées | 2 |
| Forêt de Bouville (4) ⚠️ | Bouville › Étampois Sud-Essonne | 2 |
| Forêt de Valpuiseaux (46) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 2 |
| Forêt de Boigneville (28) ⚠️ | Boigneville › 2 Vallées | 2 |
| Forêt de Morigny-Champigny (12) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 2 |
| Forêt de Morigny-Champigny (14) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 2 |
| Forêt de Montgeron (8) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 2 |
| Forêt de Guillerval (11) ⚠️ | Guillerval › Étampois Sud-Essonne | 2 |
| Forêt de Monnerville (6) ⚠️ | Monnerville › Étampois Sud-Essonne | 2 |
| Forêt de Abbéville-la-Rivière (15) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 2 |
| Forêt de Guillerval (20) ⚠️ | Guillerval › Étampois Sud-Essonne | 2 |
| Forêt de Guillerval (23) ⚠️ | Guillerval › Étampois Sud-Essonne | 2 |
| Bois de Soisy-sur-Seine ⚠️ | Soisy-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Chalou-Moulineux (2) ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 2 |
| Forêt de Chalo-Saint-Mars (8) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 2 |
| Forêt de Villeconin (17) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 2 |
| Forêt de Étréchy (5) ⚠️ | Étréchy › Entre Juine et Renarde | 2 |
| Forêt de Cerny (4) ⚠️ | Cerny › Val d'Essonne | 2 |
| Forêt de Boullay-les-Troux (2) ⚠️ | Boullay-les-Troux › Pays de Limours | 2 |
| Forêt de Janvry (16) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Briis-sous-Forges (4) ⚠️ | Briis-sous-Forges › Pays de Limours | 2 |
| Forêt de Boissy-le-Sec (15) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 2 |
| Forêt des Molières (4) ⚠️ | Les Molières › Pays de Limours | 2 |
| Forêt de Saint-Cyr-sous-Dourdan (5) ⚠️ | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 2 |
| Bois de Évry-Courcouronnes (9) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Évry-Courcouronnes (10) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Lisses ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Centre de Loisirs de la Ville de Massy ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 2 |
| Forêt de Maisse (15) ⚠️ | Maisse › 2 Vallées | 2 |
| Forêt de Saclay (6) ⚠️ | Saclay › Communauté Paris-Saclay | 2 |
| Forêt de Angerville (21) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Angerville (22) ⚠️ | Angerville › Étampois Sud-Essonne | 2 |
| Forêt de Pussay (14) ⚠️ | Pussay › Étampois Sud-Essonne | 2 |
| Forêt de Bures-sur-Yvette (5) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Janvry (20) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Saint-Pierre-du-Perray (12) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Bures-sur-Yvette (7) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 2 |
| Bois Pelletier ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Parc de la Tour ⚠️ | Montlhéry › Communauté Paris-Saclay | 2 |
| Forêt de Villejust (3) ⚠️ | Villejust › Communauté Paris-Saclay | 2 |
| Forêt de Nozay (2) ⚠️ | Nozay › Communauté Paris-Saclay | 2 |
| Bois de Saulx-les-Chartreux (45) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 2 |
| Bois de Champlan ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Forêt de Buno-Bonnevaux (2) ⚠️ | Buno-Bonnevaux › 2 Vallées | 2 |
| Bois de Abbéville-la-Rivière ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 2 |
| Forêt de Ollainville (5) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 2 |
| Forêt de Champlan (3) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Forêt de Fleury-Mérogis (5) ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 2 |
| Forêt de Saint-Germain-lès-Arpajon (7) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 2 |
| Forêt de Villabé ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Limours (11) ⚠️ | Limours › Pays de Limours | 2 |
| Forêt de Breux-Jouy (5) ⚠️ | Breux-Jouy › Le Dourdannais en Hurepoix | 2 |
| Bois de Villiers-le-Bâcle (2) ⚠️ | Villiers-le-Bâcle › Communauté Paris-Saclay | 2 |
| Parc de la Martinière ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 2 |
| Coteau Vlaminck ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Parc de Launay ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Boutigny-sur-Essonne (9) ⚠️ | Boutigny-sur-Essonne › 2 Vallées | 2 |
| Parc de Limours (3) ⚠️ | Limours › Pays de Limours | 2 |
| Forêt de Chalo-Saint-Mars (11) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 2 |
| Forêt de Saint-Maurice-Montcouronne (10) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 2 |
| Forêt de Saint-Maurice-Montcouronne (25) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 2 |
| Boisement de Compensation Nord ⚠️ | Saclay › Communauté Paris-Saclay | 2 |
| Jardin d'Essences ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Linas (3) ⚠️ | Linas › Communauté Paris-Saclay | 2 |
| Parc du PiedeFer ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Parc des Rives de l'Oly ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 2 |
| Forêt de Longpont-sur-Orge (5) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Bois de Lisses (8) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Montlhéry ⚠️ | Montlhéry › Communauté Paris-Saclay | 2 |
| Bois de Montlhéry (2) ⚠️ | Montlhéry › Communauté Paris-Saclay | 2 |
| Parc de Saint-Michel-sur-Orge ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Paray-Vieille-Poste (2) ⚠️ | Paray-Vieille-Poste › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Lisses (4) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Parc Jean Teillac ⚠️ | Orsay › Communauté Paris-Saclay | 2 |
| Forêt de Boissy-le-Sec (16) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 2 |
| Forêt de Bièvres (16) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 2 |
| Forêt de Boigneville (37) ⚠️ | Boigneville › 2 Vallées | 2 |
| Parc de Gif-sur-Yvette (5) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Varennes-Jarcy (6) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 2 |
| Bois de Vert-le-Grand (2) ⚠️ | Vert-le-Grand › Val d'Essonne | 2 |
| Forêt de Angervilliers (6) ⚠️ | Angervilliers › Pays de Limours | 2 |
| Forêt de Angervilliers (7) ⚠️ | Angervilliers › Pays de Limours | 2 |
| Forêt de Champlan (5) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Forêt de Orsay (2) ⚠️ | Orsay › Communauté Paris-Saclay | 2 |
| Bois de Épinay-sur-Orge (5) ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 2 |
| Forêt de Briis-sous-Forges (19) ⚠️ | Briis-sous-Forges › Pays de Limours | 2 |
| Forêt de Forges-les-Bains (11) ⚠️ | Forges-les-Bains › Pays de Limours | 2 |
| Forêt de Marolles-en-Hurepoix (16) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 2 |
| Forêt de Saint-Vrain (23) ⚠️ | Saint-Vrain › Val d'Essonne | 2 |
| Forêt de Saint-Vrain (38) ⚠️ | Saint-Vrain › Val d'Essonne | 2 |
| Forêt de Cheptainville (29) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 2 |
| Forêt de Étampes (21) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Étampes (31) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Étampes (37) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Étampes (41) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Étampes (55) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Forêt de Brétigny-sur-Orge (11) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Marcoussis (14) ⚠️ | Marcoussis › Communauté Paris-Saclay | 2 |
| Forêt de Leuville-sur-Orge (10) ⚠️ | Leuville-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Saint-Michel-sur-Orge (11) ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Brétigny-sur-Orge (33) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Forêt de Pecqueuse (9) ⚠️ | Pecqueuse › Pays de Limours | 2 |
| Forêt de Pecqueuse (11) ⚠️ | Pecqueuse › Pays de Limours | 2 |
| Parc de la Coulée Verte ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 2 |
| Bois de Milly-la-Forêt (4) ⚠️ | Milly-la-Forêt › 2 Vallées | 2 |
| Forêt de Janvry (22) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Fontenay-lès-Briis (12) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 2 |
| Forêt de Chalo-Saint-Mars (14) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 2 |
| Forêt de Dourdan (26) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 2 |
| Forêt de Écharcon (17) ⚠️ | Écharcon › Val d'Essonne | 2 |
| Forêt de Ris-Orangis (5) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Brunoy (2) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 2 |
| Bois de Massy (16) ⚠️ | Massy › Communauté Paris-Saclay | 2 |
| Bois de Champlan (2) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Bois de Champlan (3) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Bois de Champlan (5) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Bois de Chilly-Mazarin (11) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Forêt de Draveil (9) ⚠️ | Draveil › Val d'Yerres Val de Seine | 2 |
| Bois de Saint-Jean-de-Beauregard (2) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 2 |
| Bois de Draveil (11) ⚠️ | Draveil › Val d'Yerres Val de Seine | 2 |
| Forêt de Tigery (18) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Tigery (19) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Boussy-Saint-Antoine (5) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 2 |
| Forêt de Vaugrigneuse (11) ⚠️ | Vaugrigneuse › Pays de Limours | 2 |
| Forêt de Brunoy (36) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 2 |
| Forêt de Boussy-Saint-Antoine (9) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 2 |
| Forêt de Yerres (17) ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Forêt de Épinay-sous-Sénart (31) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 2 |
| Bois de Linas (8) ⚠️ | Linas › Communauté Paris-Saclay | 2 |
| Bois de Linas (11) ⚠️ | Linas › Communauté Paris-Saclay | 2 |
| Parc de Yerres (3) ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Forêt de Boigneville (40) ⚠️ | Boigneville › 2 Vallées | 2 |
| Forêt de Palaiseau (7) ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Forêt de Palaiseau (10) ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Forêt de Boissy-sous-Saint-Yon (12) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 2 |
| Forêt de Briis-sous-Forges (43) ⚠️ | Briis-sous-Forges › Pays de Limours | 2 |
| Forêt de Janvry (24) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Janvry (26) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Janvry (27) ⚠️ | Janvry › Pays de Limours | 2 |
| Forêt de Longpont-sur-Orge (15) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 2 |
| Parc du Colombier ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 2 |
| Forêt de Évry-Courcouronnes (23) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Étiolles (6) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Étiolles (10) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Étiolles (12) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Étiolles (23) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Étampes (69) ⚠️ | Étampes › Étampois Sud-Essonne | 2 |
| Bois de Évry-Courcouronnes (16) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Yerres (21) ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Forêt des Ulis (5) ⚠️ | Les Ulis › Communauté Paris-Saclay | 2 |
| Forêt de Palaiseau (12) ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Bois de Chalo-Saint-Mars (4) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 2 |
| Bois de Corbeil-Essonnes (13) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Morsang-sur-Seine ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois du Coudray-Montceaux (2) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Marcoussis (3) ⚠️ | Marcoussis › Communauté Paris-Saclay | 2 |
| Forêt de Vaugrigneuse (13) ⚠️ | Vaugrigneuse › Pays de Limours | 2 |
| Forêt de Marcoussis (17) ⚠️ | Marcoussis › Communauté Paris-Saclay | 2 |
| Parc du Clos des Chênes ⚠️ | Leudeville › Val d'Essonne | 2 |
| Bois de Soisy-sur-Seine (3) ⚠️ | Draveil › Val d'Yerres Val de Seine | 2 |
| Forêt de Palaiseau (17) ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Zone de Compensation de la ligne 18 du Grand Paris Express ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Forêt de Vigneux-sur-Seine (16) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 2 |
| Forêt de Vigneux-sur-Seine (18) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 2 |
| Forêt de Corbeil-Essonnes (21) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Bois de Ormoy-la-Rivière (2) ⚠️ | Ormoy-la-Rivière › Étampois Sud-Essonne | 2 |
| Forêt de Draveil (18) ⚠️ | Draveil › Val d'Yerres Val de Seine | 2 |
| Forêt de Maisse (20) ⚠️ | Maisse › 2 Vallées | 2 |
| Forêt de Moigny-sur-École (3) ⚠️ | Moigny-sur-École › 2 Vallées | 2 |
| Bois de Palaiseau (4) ⚠️ | Palaiseau › Communauté Paris-Saclay | 2 |
| Bois de Villebon-sur-Yvette (8) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 2 |
| Bois de Gif-sur-Yvette (2) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Forêt de Courances (5) ⚠️ | Courances › 2 Vallées | 2 |
| Bois de Chamarande ⚠️ | Chamarande › Entre Juine et Renarde | 2 |
| Forêt de Yerres (29) ⚠️ | Yerres › Val d'Yerres Val de Seine | 2 |
| Bois de Gif-sur-Yvette (9) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 2 |
| Bois de Breuillet (6) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 2 |
| Bois de Ollainville (12) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 2 |
| Bois de Longjumeau (4) ⚠️ | Longjumeau › Communauté Paris-Saclay | 2 |
| Bois de Villebon-sur-Yvette (20) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 2 |
| Bois de Soisy-sur-École (2) ⚠️ | Soisy-sur-École › 2 Vallées | 2 |
| Bois de Soisy-sur-École (3) ⚠️ | Soisy-sur-École › 2 Vallées | 2 |
| Bois de Villebon-sur-Yvette (24) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 2 |
| Bois de Champlan (32) ⚠️ | Champlan › Communauté Paris-Saclay | 2 |
| Forêt de Quincy-sous-Sénart (3) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 2 |
| Forêt de Quincy-sous-Sénart (5) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 2 |
| Bois de Égly (123) ⚠️ | Saint-Yon › Entre Juine et Renarde | 2 |
| Forêt de Varennes-Jarcy (22) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 2 |
| Forêt de Angervilliers (14) ⚠️ | Angervilliers › Pays de Limours | 2 |
| Forêt de Auvers-Saint-Georges (4) ⚠️ | Auvers-Saint-Georges › Entre Juine et Renarde | 2 |
| Forêt de Courson-Monteloup (15) ⚠️ | Courson-Monteloup › Pays de Limours | 2 |
| Bois de Orsay (39) ⚠️ | Orsay › Communauté Paris-Saclay | 2 |
| Forêt du Mérévillois (26) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 2 |
| Lac des Docks de Ris ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Parc de Paray-Vieille-Poste (2) ⚠️ | Paray-Vieille-Poste › Grand-Orly Seine Bièvre (Essonne) | 2 |
| Forêt de Saint-Pierre-du-Perray (49) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 2 |
| Forêt de Champcueil (61) ⚠️ | Champcueil › Val d'Essonne | 2 |
| Forêt de Épinay-sous-Sénart (57) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 2 |
| Forêt de Brunoy (80) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 2 |
| Bois de Montlhéry (10) ⚠️ | Montlhéry › Communauté Paris-Saclay | 2 |
| Forêt de Verrières-le-Buisson (14) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 2 |
| Forêt de Gironville-sur-Essonne (25) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 2 |
| Parc de Marcoussis ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Soisy-sur-École ⚠️ | Soisy-sur-École › 2 Vallées | 1 |
| Square public des Prés ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Leudeville ⚠️ | Leudeville › Val d'Essonne | 1 |
| Forêt de Auvernaux ⚠️ | Auvernaux › Val d'Essonne | 1 |
| Bois de Draveil (2) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Bois de Draveil (5) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Saint-Vrain ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Lardy ⚠️ | Lardy › Entre Juine et Renarde | 1 |
| Forêt de Marolles-en-Hurepoix ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Marolles-en-Hurepoix (3) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Écharcon ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Itteville ⚠️ | Itteville › Val d'Essonne | 1 |
| Forêt de Fontenay-le-Vicomte ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 1 |
| Forêt de Bouray-sur-Juine ⚠️ | Bouray-sur-Juine › Entre Juine et Renarde | 1 |
| Forêt de Lardy (2) ⚠️ | Lardy › Entre Juine et Renarde | 1 |
| Parc Christian Imbert ⚠️ | Itteville › Val d'Essonne | 1 |
| Forêt de Ballancourt-sur-Essonne (3) ⚠️ | Ballancourt-sur-Essonne › Val d'Essonne | 1 |
| Forêt de Chevannes (2) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt du Coudray-Montceaux ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Boissy-le-Cutté ⚠️ | Boissy-le-Cutté › Entre Juine et Renarde | 1 |
| Parc Henri Fabre ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Évry-Courcouronnes (2) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de la Chataigneraie ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 1 |
| Forêt de Boussy-Saint-Antoine (2) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Forêt de Écharcon (2) ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Vert-le-Petit (4) ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Forêt de Vert-le-Petit (5) ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Square Capitaine Jean D’Hers ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de Tigery ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Pierre-du-Perray (3) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Pierre-du-Perray (4) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Leudeville (2) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Forêt de Leudeville (8) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Forêt de Leudeville (11) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Forêt de Leudeville (12) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Forêt de Leudeville (13) ⚠️ | Leudeville › Val d'Essonne | 1 |
| La Marronneraie ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Fontenay-le-Vicomte (2) ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 1 |
| Bois de Viry-Châtillon ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Bondoufle (2) ⚠️ | Bondoufle › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Évry-Courcouronnes (3) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Évry-Courcouronnes (4) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Évry-Courcouronnes (5) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Gif-sur-Yvette ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Parc de Viry-Châtillon ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Grigny ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Grigny (5) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Draveil (2) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Parc Pablo Picasso ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Lardy (7) ⚠️ | Lardy › Entre Juine et Renarde | 1 |
| Forêt de Morangis ⚠️ | Morangis › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Saint-Jean-de-Beauregard ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Forêt de Saint-Jean-de-Beauregard (2) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Forêt de Saint-Jean-de-Beauregard (3) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Forêt de Saint-Jean-de-Beauregard (4) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Forêt de Vert-le-Grand (3) ⚠️ | Vert-le-Grand › Val d'Essonne | 1 |
| Parc du Général Pierre Lelong ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Parc d'Ozonville ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Ollainville ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Pierre-du-Perray (7) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Baulne (3) ⚠️ | Baulne › Val d'Essonne | 1 |
| Forêt de Grigny (6) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc du château Gaillard ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Forêt de Massy ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Villemoisson-sur-Orge ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Le Parc de Villemoisson ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Île aux Paveurs ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Île aux Paveurs (2) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Vigneux-sur-Seine (2) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Parc de Vigneux-sur-Seine ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Saclas ⚠️ | Saclas › Étampois Sud-Essonne | 1 |
| Forêt du Plessis-Pâté (2) ⚠️ | Vert-le-Grand › Val d'Essonne | 1 |
| Parc de Juvisy-sur-Orge (2) ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc Camille Flammarion ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de la Mairie ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Villemoisson-sur-Orge ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Vert-le-Petit (8) ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Parc de Saclay (2) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Grand Parc ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Marcoussis ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Limours (7) ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Marcoussis (3) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Marcoussis (5) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Forges-les-Bains (3) ⚠️ | Forges-les-Bains › Pays de Limours | 1 |
| Forêt de Limours (8) ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Angerville (2) ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (2) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Parc Lejars-Rouillon ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Bois d'Aubry ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 1 |
| Bois de Chalou-Moulineux (3) ⚠️ | Chalou-Moulineux › Étampois Sud-Essonne | 1 |
| Forêt de Gif-sur-Yvette (2) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (5) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (6) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (8) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (9) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (11) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Saint-Vrain (6) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Roinville ⚠️ | Roinville › Le Dourdannais en Hurepoix | 1 |
| Parc de Dourdan ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Dourdan (3) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Parc Régnier ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Forêt de Verrières-le-Buisson (2) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Parc de Verrières-le-Buisson ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Parc Vaillant ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Parc de Orsay ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Forêt de Palaiseau (2) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Parc de Verrières-le-Buisson (4) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (12) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (13) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Saint-Sulpice-de-Favières ⚠️ | Saint-Sulpice-de-Favières › Entre Juine et Renarde | 1 |
| Forêt de Villeconin (3) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Forêt de Boutigny-sur-Essonne (6) ⚠️ | Boutigny-sur-Essonne › 2 Vallées | 1 |
| Forêt de Dourdan (4) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (8) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Dourdan (9) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Dourdan (10) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Sermaise (15) ⚠️ | Sermaise › Le Dourdannais en Hurepoix | 1 |
| Forêt de Breux-Jouy ⚠️ | Breux-Jouy › Le Dourdannais en Hurepoix | 1 |
| Forêt de Étréchy (2) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Forêt de Villeconin (11) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Forêt de Villeconin (14) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Forêt de Courdimanche-sur-Essonne (2) ⚠️ | Courdimanche-sur-Essonne › 2 Vallées | 1 |
| Forêt de Savigny-sur-Orge ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| La Coulée Verte ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Parc de Savigny-sur-Orge (2) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de Épinay-sur-Orge ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 1 |
| Parc de la Cité des Oiseaux ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Pussay (6) ⚠️ | Pussay › Étampois Sud-Essonne | 1 |
| Forêt de Pussay (8) ⚠️ | Pussay › Étampois Sud-Essonne | 1 |
| Forêt de Pussay (9) ⚠️ | Pussay › Étampois Sud-Essonne | 1 |
| Forêt de Congerville-Thionville (4) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 1 |
| Forêt de Congerville-Thionville (5) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 1 |
| Forêt de Congerville-Thionville (6) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 1 |
| Bois de Monnerville ⚠️ | Monnerville › Étampois Sud-Essonne | 1 |
| Bois de Monnerville (4) ⚠️ | Monnerville › Étampois Sud-Essonne | 1 |
| Forêt de Courances ⚠️ | Courances › 2 Vallées | 1 |
| Forêt de Janvry ⚠️ | Janvry › Pays de Limours | 1 |
| Forêt de Janvry (5) ⚠️ | Janvry › Pays de Limours | 1 |
| Forêt de Janvry (6) ⚠️ | Janvry › Pays de Limours | 1 |
| Forêt de Janvry (11) ⚠️ | Janvry › Pays de Limours | 1 |
| Forêt du Coudray-Montceaux (3) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Maurice-Montcouronne (2) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Forêt de Saint-Chéron (17) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (26) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (27) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (33) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt du Coudray-Montceaux (5) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (6) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (8) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (9) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (12) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (14) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (17) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (18) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Mennecy (2) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Parc de Viry-Châtillon (3) ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de Étréchy ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Parc de Saclay (6) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Parc de Saclay (7) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Parc de Ris-Orangis ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc Jean-Pierre Chabrol ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Parc de Évry-Courcouronnes (5) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Montgeron (2) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Montgeron (3) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Yerres ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Mennecy (3) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Abbéville-la-Rivière ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt de Roinvilliers ⚠️ | Roinvilliers › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (2) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de Abbéville-la-Rivière (3) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 1 |
| Place des Anciens Combattants d'Afrique du Nord et d'Indochine ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc Saint-Marc ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Parc de la Maison de l'Environnement ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Parc Ampère ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Parc Nativelle ⚠️ | Longjumeau › Communauté Paris-Saclay | 1 |
| Forêt de Roinville (5) ⚠️ | Roinville › Le Dourdannais en Hurepoix | 1 |
| Square Docteur Jacques Calley ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Parc Guyot ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Parc Fromont ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Place Jean Malézieux ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Évry-Courcouronnes (5) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Évry-Courcouronnes (7) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Pierre-du-Perray (4) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Janvry ⚠️ | Janvry › Pays de Limours | 1 |
| Parc de Étréchy (4) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Forêt de Corbeil-Essonnes (3) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Savigny-sur-Orge (2) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de Juvisy-sur-Orge (5) ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc Lussiana ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Longpont-sur-Orge ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Longpont-sur-Orge (2) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Bois de Massy (6) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Massy (7) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Épinay-sous-Sénart (3) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (4) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (6) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Yerres (2) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Brunoy (5) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Forêt de Brunoy (6) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Parc de Saint-Vrain ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Mail Vilmorin ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Leudeville (17) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Bois de l'Ardelet ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 1 |
| Forêt de Briis-sous-Forges (3) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Angerville (13) ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Bois Girault ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Forêt de Monnerville ⚠️ | Monnerville › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Monnerville (5) ⚠️ | Monnerville › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (2) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval (3) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Abbéville-la-Rivière (6) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 1 |
| Parc du Clos Renaudin ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Mespuits (3) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (8) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (9) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (16) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de Puiselet-le-Marais (5) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (19) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de Bois-Herpin (20) ⚠️ | Bois-Herpin › Étampois Sud-Essonne | 1 |
| Forêt de La Forêt-Sainte-Croix ⚠️ | La Forêt-Sainte-Croix › Étampois Sud-Essonne | 1 |
| Forêt de La Forêt-Sainte-Croix (3) ⚠️ | La Forêt-Sainte-Croix › Étampois Sud-Essonne | 1 |
| Forêt de Gironville-sur-Essonne (4) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 1 |
| Forêt de La Forêt-le-Roi (2) ⚠️ | La Forêt-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt de Puiselet-le-Marais (10) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 1 |
| Forêt de Puiselet-le-Marais (14) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 1 |
| Forêt de La Forêt-Sainte-Croix (6) ⚠️ | La Forêt-Sainte-Croix › Étampois Sud-Essonne | 1 |
| Forêt de Puiselet-le-Marais (18) ⚠️ | Puiselet-le-Marais › Étampois Sud-Essonne | 1 |
| Forêt de Bouville (2) ⚠️ | Bouville › Étampois Sud-Essonne | 1 |
| Forêt de Bouville (3) ⚠️ | Bouville › Étampois Sud-Essonne | 1 |
| Forêt de Champmotteux (2) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Champmotteux (6) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Boigneville (5) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Boigneville (6) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Boigneville (8) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Boigneville (9) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Gironville-sur-Essonne (6) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 1 |
| Forêt de Brouy (10) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Boigneville (14) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Boigneville (16) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Champmotteux (23) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Brouy (12) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Champmotteux (24) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Gironville-sur-Essonne (10) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 1 |
| Forêt de Champmotteux (25) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Brouy (15) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Boigneville (24) ⚠️ | Boigneville › 2 Vallées | 1 |
| Place de l'Église ⚠️ | Saint-Escobille › Étampois Sud-Essonne | 1 |
| Forêt de Torfou (2) ⚠️ | Torfou › Entre Juine et Renarde | 1 |
| Forêt de Torfou (5) ⚠️ | Torfou › Entre Juine et Renarde | 1 |
| Forêt de Avrainville (2) ⚠️ | Avrainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Chamarande (5) ⚠️ | Chamarande › Entre Juine et Renarde | 1 |
| Forêt de Champmotteux (30) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Valpuiseaux (5) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (11) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Brouy (16) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Champmotteux (36) ⚠️ | Champmotteux › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (19) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Valpuiseaux (9) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (25) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Valpuiseaux (18) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (33) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (36) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (38) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (39) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (40) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (41) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Vaches écossaises ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Valpuiseaux (32) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Forêt de Courdimanche-sur-Essonne (4) ⚠️ | Courdimanche-sur-Essonne › 2 Vallées | 1 |
| Forêt de Valpuiseaux (44) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Parc du Château ⚠️ | Ballainvilliers › Communauté Paris-Saclay | 1 |
| Forêt de Dannemois (3) ⚠️ | Dannemois › 2 Vallées | 1 |
| Forêt de Soisy-sur-École (3) ⚠️ | Soisy-sur-École › 2 Vallées | 1 |
| Forêt de Boigneville (33) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Morigny-Champigny (13) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 1 |
| Forêt de Montgeron (9) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Guillerval (9) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Arrancourt ⚠️ | Arrancourt › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (5) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (6) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Saint-Cyr-la-Rivière ⚠️ | Saint-Cyr-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (7) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-la-Rivière (7) ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (11) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (12) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (13) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval (16) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval (17) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Saclas (11) ⚠️ | Saclas › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (17) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval (21) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Arrancourt (4) ⚠️ | Arrancourt › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (18) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-la-Rivière (10) ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt de Saclas (15) ⚠️ | Saclas › Étampois Sud-Essonne | 1 |
| Forêt de Arrancourt (5) ⚠️ | Arrancourt › Étampois Sud-Essonne | 1 |
| Forêt de Guillerval (24) ⚠️ | Guillerval › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-la-Rivière (11) ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt de Abbéville-la-Rivière (18) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (20) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt du Mérévillois (21) ⚠️ | Le Mérévillois › Étampois Sud-Essonne | 1 |
| Forêt de Saclas (18) ⚠️ | Saclas › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-la-Rivière (12) ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt de Blandy ⚠️ | Blandy › Étampois Sud-Essonne | 1 |
| Forêt de Abbéville-la-Rivière (21) ⚠️ | Abbéville-la-Rivière › Étampois Sud-Essonne | 1 |
| Bois de Évry-Courcouronnes (8) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de Évry-Courcouronnes (12) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc Georges Pompidou ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Baulne (5) ⚠️ | Baulne › Val d'Essonne | 1 |
| Forêt de Évry-Courcouronnes (16) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Leudeville (20) ⚠️ | Leudeville › Val d'Essonne | 1 |
| Parc de Étréchy (5) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Square du Dragon ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Chalo-Saint-Mars (7) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 1 |
| Forêt de Chalo-Saint-Mars (9) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 1 |
| Petit Bois ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Lisses (3) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Brouy (17) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Brouy (18) ⚠️ | Brouy › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (44) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Mespuits (46) ⚠️ | Mespuits › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-le-Sec (7) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-le-Sec (8) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-le-Sec (11) ⚠️ | Boissy-le-Sec › Étampois Sud-Essonne | 1 |
| Parc de Draveil (2) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Villeconin (18) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Forêt de Chauffour-lès-Étréchy (4) ⚠️ | Chauffour-lès-Étréchy › Entre Juine et Renarde | 1 |
| Forêt de Étampes (9) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-la-Rivière (13) ⚠️ | Boissy-la-Rivière › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (11) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (13) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Cheptainville (3) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Cheptainville (4) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt du Val-Saint-Germain (3) ⚠️ | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 1 |
| Forêt de Vauhallan ⚠️ | Vauhallan › Communauté Paris-Saclay | 1 |
| Forêt de Soisy-sur-École (7) ⚠️ | Soisy-sur-École › 2 Vallées | 1 |
| Forêt de Janvry (19) ⚠️ | Janvry › Pays de Limours | 1 |
| Forêt de Briis-sous-Forges (5) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Dourdan (15) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Janville-sur-Juine (5) ⚠️ | Janville-sur-Juine › Entre Juine et Renarde | 1 |
| Forêt de Saint-Pierre-du-Perray (11) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Villejust ⚠️ | Villejust › Communauté Paris-Saclay | 1 |
| Forêt du Val-Saint-Germain (5) ⚠️ | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Cyr-sous-Dourdan (4) ⚠️ | Saint-Cyr-sous-Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Morigny-Champigny (15) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 1 |
| L'hexagone ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Forêt de Boussy-Saint-Antoine (4) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Parc de Moulon ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Square du Moulin Vert ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Bures-sur-Yvette (4) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 1 |
| Parc de Gif-sur-Yvette (2) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Angerville (20) ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Forêt de Angerville (23) ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Parc des Cendrières ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Bures-sur-Yvette (6) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 1 |
| Parc privé Charron ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Forêt de Briis-sous-Forges (7) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Parc du Val-Fleury ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Pecqueuse (2) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Parc de la Mairie (3) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Janville-sur-Juine (6) ⚠️ | Janville-sur-Juine › Entre Juine et Renarde | 1 |
| Parc des Closeaux ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Bois de Milly-la-Forêt ⚠️ | Milly-la-Forêt › 2 Vallées | 1 |
| Bois de Milly-la-Forêt (2) ⚠️ | Milly-la-Forêt › 2 Vallées | 1 |
| Forêt de Marcoussis (7) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| La Coulée Verte (2) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| La Coulée Verte (4) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (5) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (8) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Parc Jean Ferrat ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (15) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (25) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (36) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (42) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (46) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (48) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Square Bassompierre ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Courances (2) ⚠️ | Courances › 2 Vallées | 1 |
| Forêt de Morsang-sur-Orge (2) ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Buno-Bonnevaux ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Milly-la-Forêt (5) ⚠️ | Milly-la-Forêt › 2 Vallées | 1 |
| Forêt de Milly-la-Forêt (6) ⚠️ | Milly-la-Forêt › 2 Vallées | 1 |
| Forêt de Buno-Bonnevaux (4) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Buno-Bonnevaux (5) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Valpuiseaux (47) ⚠️ | Valpuiseaux › Étampois Sud-Essonne | 1 |
| Forêt de Bouville (5) ⚠️ | Bouville › Étampois Sud-Essonne | 1 |
| Bois de Étampes ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Parc de la Source (2) ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Pecqueuse (3) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Forêt des Molières (5) ⚠️ | Les Molières › Pays de Limours | 1 |
| Espace vert de la Pointe Genête ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Espace Vert de la Blancharde ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Angerville (4) ⚠️ | Angerville › Étampois Sud-Essonne | 1 |
| Forêt de Dourdan (16) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Villabé (3) ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Fontenay-le-Vicomte (10) ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 1 |
| Forêt de Roinville (9) ⚠️ | Roinville › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Jean-de-Beauregard (5) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Forêt de Pecqueuse (4) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Forêt de Pecqueuse (7) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Forêt de Gif-sur-Yvette (16) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Fontenay-lès-Briis (5) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Forêt de Fontenay-lès-Briis (8) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Forêt du Val-Saint-Germain (8) ⚠️ | Le Val-Saint-Germain › Le Dourdannais en Hurepoix | 1 |
| Forêt de Marcoussis (9) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Avrainville (3) ⚠️ | Avrainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Fleury-Mérogis (6) ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 1 |
| Forêt de Guigneville-sur-Essonne (9) ⚠️ | Guigneville-sur-Essonne › Val d'Essonne | 1 |
| Forêt de Richarville ⚠️ | Richarville › Le Dourdannais en Hurepoix | 1 |
| Forêt de Boissy-sous-Saint-Yon (3) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Parc de Villemoisson-sur-Orge ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt des Granges-le-Roi ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt des Granges-le-Roi (5) ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt des Granges-le-Roi (6) ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt des Granges-le-Roi (7) ⚠️ | Les Granges-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Bois Château Gaillard ⚠️ | Villemoisson-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Breuillet (5) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Square du Colombier ⚠️ | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Vrain (20) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Bois de Massy (10) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Massy (11) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Parc des Ulis (6) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Bois de Bures-sur-Yvette ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 1 |
| Parc du Carouge ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Parc de Chalo-Saint-Mars ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 1 |
| Bois de Saint-Vrain (7) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Bois de Saint-Vrain (8) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Bois de Saint-Vrain (9) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Villeconin (20) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Bois Perrichon ⚠️ | Saint-Escobille › Étampois Sud-Essonne | 1 |
| Bois du Bout du Parc ⚠️ | Saint-Escobille › Étampois Sud-Essonne | 1 |
| Parc de Limours ⚠️ | Limours › Pays de Limours | 1 |
| Square Jean-Moulin ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de La Forêt-le-Roi (4) ⚠️ | La Forêt-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt de Villeconin (22) ⚠️ | Villeconin › Entre Juine et Renarde | 1 |
| Forêt de Breuillet (11) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Maurice-Montcouronne (14) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Forêt de Saint-Maurice-Montcouronne (15) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Forêt de Saint-Maurice-Montcouronne (20) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Forêt de Saint-Maurice-Montcouronne (26) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Forêt de Saint-Maurice-Montcouronne (28) ⚠️ | Saint-Maurice-Montcouronne › Pays de Limours | 1 |
| Bois de Verrières-le-Buisson (4) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Forêt de Vert-le-Grand (6) ⚠️ | Vert-le-Grand › Val d'Essonne | 1 |
| Forêt de Saclay (7) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Bois de Dourdan ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Bois de la Croix de Bures ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Forêt de Ollainville (9) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Ollainville (11) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Ollainville (12) ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 1 |
| Parc Théophile Guesdon ⚠️ | Arpajon › Cœur d'Essonne Agglomération | 1 |
| Bois de Verrières-le-Buisson (12) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Parc de l'Hôtel de ville ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Orsay (5) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Parc des Ulis (7) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Forêt de Forges-les-Bains (9) ⚠️ | Forges-les-Bains › Pays de Limours | 1 |
| Bois de Athis-Mons (3) ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Bois de Linas (2) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Parc François Mitterrand (2) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Boissy-sous-Saint-Yon (4) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Bièvres ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (2) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt domaniale de Versailles ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (6) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (7) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (8) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Parc de Corbeil-Essonnes (2) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Mont Pipau ⚠️ | Saint-Michel-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Bois de Ballainvilliers (2) ⚠️ | Ballainvilliers › Communauté Paris-Saclay | 1 |
| Square Dalimier ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc Chantemerle ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de Villabé ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Lisses (7) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Briis-sous-Forges (11) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Massy (4) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Massy (6) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Paray-Vieille-Poste ⚠️ | Paray-Vieille-Poste › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Gif-sur-Yvette (17) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Morigny-Champigny (16) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 1 |
| Bois de Athis-Mons (5) ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc de Athis-Mons (11) ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Square de l'Aunette ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc du Moustier ⚠️ | Milly-la-Forêt › 2 Vallées | 1 |
| Forêt de Briis-sous-Forges (14) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Fontenay-lès-Briis (9) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Forêt de Bièvres (11) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (15) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (17) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Bièvres (18) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Bois de Briis-sous-Forges ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Boigneville (35) ⚠️ | Boigneville › 2 Vallées | 1 |
| Bois de Brunoy ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Forêt de Nainville-les-Roches (3) ⚠️ | Nainville-les-Roches › Val d'Essonne | 1 |
| Forêt de Gif-sur-Yvette (18) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Saclay (5) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Bois de Saclay (6) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Bois de Saclay (7) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Bois de Saclay (9) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Parc de la Forêt ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Ballainvilliers ⚠️ | Ballainvilliers › Communauté Paris-Saclay | 1 |
| Forêt de Saulx-les-Chartreux (4) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Forêt de Orsay (4) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Forêt de Orsay (5) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Wissous (5) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Forêt de Orsay (6) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Forêt de Savigny-sur-Orge (5) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Square ZAC des Gatines ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Parc des Larris ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Forêt de Congerville-Thionville (8) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 1 |
| Forêt de Congerville-Thionville (9) ⚠️ | Congerville-Thionville › Étampois Sud-Essonne | 1 |
| Forêt de Gif-sur-Yvette (19) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Saulx-les-Chartreux (5) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Forêt de Saint-Vrain (21) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Marolles-en-Hurepoix (22) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Marolles-en-Hurepoix (25) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Marolles-en-Hurepoix (27) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Vrain (25) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Saint-Vrain (27) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Saint-Vrain (34) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Cheptainville (10) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Cheptainville (18) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Cheptainville (19) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Vrain (49) ⚠️ | Saint-Vrain › Val d'Essonne | 1 |
| Forêt de Marolles-en-Hurepoix (30) ⚠️ | Marolles-en-Hurepoix › Cœur d'Essonne Agglomération | 1 |
| Forêt de Vert-le-Petit (12) ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Forêt de Vert-le-Petit (13) ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Forêt de Vert-le-Grand (11) ⚠️ | Vert-le-Grand › Val d'Essonne | 1 |
| Forêt de Vert-le-Grand (12) ⚠️ | Vert-le-Grand › Val d'Essonne | 1 |
| Forêt de Étampes (22) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (25) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (34) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (36) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Morigny-Champigny (18) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (43) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (53) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (57) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Étampes (60) ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de La Forêt-le-Roi (8) ⚠️ | La Forêt-le-Roi › Le Dourdannais en Hurepoix | 1 |
| Forêt de Richarville (12) ⚠️ | Corbreuse › Le Dourdannais en Hurepoix | 1 |
| Forêt de Briis-sous-Forges (24) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Saint-Germain-lès-Arpajon (15) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Germain-lès-Arpajon (16) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Nozay (4) ⚠️ | Nozay › Communauté Paris-Saclay | 1 |
| Forêt de Villiers-sur-Orge (5) ⚠️ | Villiers-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Ballainvilliers (4) ⚠️ | Ballainvilliers › Communauté Paris-Saclay | 1 |
| Forêt de Brétigny-sur-Orge (19) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Brétigny-sur-Orge (20) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Longpont-sur-Orge (6) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Longpont-sur-Orge (7) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Montlhéry ⚠️ | Montlhéry › Communauté Paris-Saclay | 1 |
| Forêt de Leuville-sur-Orge (9) ⚠️ | Leuville-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Brétigny-sur-Orge (27) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Germain-lès-Arpajon (19) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Germain-lès-Arpajon (23) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Brétigny-sur-Orge (31) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Parc de Étréchy (7) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Forêt de Corbeil-Essonnes (8) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Vaugrigneuse (3) ⚠️ | Vaugrigneuse › Pays de Limours | 1 |
| Bois des Molières (3) ⚠️ | Les Molières › Pays de Limours | 1 |
| Forêt de Saint-Pierre-du-Perray (16) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (2) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Germain-lès-Corbeil (6) ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (3) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saintry-sur-Seine ⚠️ | Saintry-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (6) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (10) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (11) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (12) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Pecqueuse (12) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Forêt de Pecqueuse (15) ⚠️ | Pecqueuse › Pays de Limours | 1 |
| Forêt de Fleury-Mérogis (7) ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 1 |
| Bois de Épinay-sur-Orge (7) ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 1 |
| Parc de la Mairie (5) ⚠️ | Épinay-sur-Orge › Communauté Paris-Saclay | 1 |
| Parc de Sainte-Geneviève-des-Bois (5) ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 1 |
| Parc de Draveil (4) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de La Ferté-Alais (3) ⚠️ | La Ferté-Alais › Val d'Essonne | 1 |
| Forêt de Mennecy (5) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Briis-sous-Forges (27) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Briis-sous-Forges (31) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Bois de Vigneux-sur-Seine (2) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Chalo-Saint-Mars (13) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 1 |
| Forêt de Chalo-Saint-Mars (21) ⚠️ | Chalo-Saint-Mars › Étampois Sud-Essonne | 1 |
| Forêt de Boissy-sous-Saint-Yon (5) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (6) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (8) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Dourdan (22) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Square du Clos du Pileu ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Lardy (10) ⚠️ | Lardy › Entre Juine et Renarde | 1 |
| Forêt de Briis-sous-Forges (32) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Parc Argeliès ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Villabé (12) ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Cerny (9) ⚠️ | Cerny › Val d'Essonne | 1 |
| Forêt de Cerny (14) ⚠️ | Cerny › Val d'Essonne | 1 |
| Forêt de Écharcon (6) ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Écharcon (9) ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Écharcon (26) ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Écharcon (27) ⚠️ | Écharcon › Val d'Essonne | 1 |
| Forêt de Lisses (20) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Lisses (21) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Lisses (24) ⚠️ | Lisses › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Villabé (13) ⚠️ | Villabé › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Corbeil-Essonnes (17) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (28) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (30) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (41) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt du Coudray-Montceaux (44) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Mennecy (10) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Chevannes (8) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt de Chevannes (9) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt de Chevannes (10) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt de Chevannes (11) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt de Chevannes (12) ⚠️ | Chevannes › Val d'Essonne | 1 |
| Forêt de Mennecy (11) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Mennecy (12) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Champcueil (16) ⚠️ | Champcueil › Val d'Essonne | 1 |
| Forêt de Champcueil (17) ⚠️ | Champcueil › Val d'Essonne | 1 |
| Bois de Juvisy-sur-Orge (2) ⚠️ | Juvisy-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt du Coudray-Montceaux (54) ⚠️ | Le Coudray-Montceaux › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Nainville-les-Roches (11) ⚠️ | Nainville-les-Roches › Val d'Essonne | 1 |
| Forêt de Champcueil (35) ⚠️ | Champcueil › Val d'Essonne | 1 |
| Forêt de Saclay (14) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Forêt de Saclay (15) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Forêt de Champcueil (41) ⚠️ | Champcueil › Val d'Essonne | 1 |
| Parc Toussaint Louverture ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Mennecy (16) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Fontenay-lès-Briis (14) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Forêt de Fontenay-le-Vicomte (15) ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 1 |
| Forêt de Mennecy (18) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Mennecy (19) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Mennecy (34) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Mennecy (37) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Mennecy (91) ⚠️ | Mennecy › Val d'Essonne | 1 |
| Bois de Itteville (2) ⚠️ | Itteville › Val d'Essonne | 1 |
| Bois de Juvisy-sur-Orge (3) ⚠️ | Athis-Mons › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Ris-Orangis (8) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Wissous (9) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Wissous (12) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Wissous (13) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Wissous (15) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Massy (17) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Massy (19) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Vaugrigneuse (9) ⚠️ | Vaugrigneuse › Pays de Limours | 1 |
| Bois de Massy (20) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Champlan (4) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (7) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Chilly-Mazarin (6) ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 1 |
| Bois de Chilly-Mazarin (10) ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 1 |
| Bois de Chilly-Mazarin (13) ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 1 |
| Bois de Chilly-Mazarin (16) ⚠️ | Chilly-Mazarin › Communauté Paris-Saclay | 1 |
| Bois de Champlan (9) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (12) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (15) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (16) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (19) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (21) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Champlan (26) ⚠️ | Champlan › Communauté Paris-Saclay | 1 |
| Bois de Massy (21) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Massy (23) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Bois de Grigny ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Villiers-le-Bâcle (3) ⚠️ | Villiers-le-Bâcle › Communauté Paris-Saclay | 1 |
| Forêt de Yerres (7) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Yerres (8) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Bois de Évry-Courcouronnes (12) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Ris-Orangis (2) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Ris-Orangis (4) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de Étréchy (9) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Parc de Étréchy (10) ⚠️ | Étréchy › Entre Juine et Renarde | 1 |
| Bois de Saclas (2) ⚠️ | Saclas › Étampois Sud-Essonne | 1 |
| Bois de Wissous (16) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Square René-Piketty ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Verger Communal Auguste Pailleux ⚠️ | Crosne › Val d'Yerres Val de Seine | 1 |
| Forêt de Boussy-Saint-Antoine (8) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (13) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Tigery (20) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (21) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Square Monet ⚠️ | Crosne › Val d'Yerres Val de Seine | 1 |
| Forêt de Vaugrigneuse (12) ⚠️ | Vaugrigneuse › Pays de Limours | 1 |
| Forêt de Vigneux-sur-Seine (6) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Brunoy (38) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (22) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Yerres (13) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Parc de l’Ardrouillère ⚠️ | Ollainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Boussy-Saint-Antoine (18) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (30) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (33) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Montgeron (11) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Brunoy (44) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Jardin de la Ferme-Neuve ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Yerres (18) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Épinay-sous-Sénart (34) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Bois de Linas (9) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Square Jack Têtedoux ⚠️ | Étampes › Étampois Sud-Essonne | 1 |
| Forêt de Cerny (15) ⚠️ | Cerny › Val d'Essonne | 1 |
| Parc de Ris-Orangis (5) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois du Pileu ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Paray-Vieille-Poste (8) ⚠️ | Paray-Vieille-Poste › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Gironville-sur-Essonne (16) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 1 |
| Forêt de Boigneville (39) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Gironville-sur-Essonne (17) ⚠️ | Gironville-sur-Essonne › 2 Vallées | 1 |
| Bois de Linas (14) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Bois de Wissous (25) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Wissous (28) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Bois de Montjean (2) ⚠️ | Wissous › Communauté Paris-Saclay | 1 |
| Forêt de Palaiseau (9) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Verrières-le-Buisson (5) ⚠️ | Igny › Communauté Paris-Saclay | 1 |
| Forêt de Massy (7) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Massy (10) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Massy (12) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Verrières-le-Buisson (7) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (28) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Linas (5) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Forêt de Boissy-sous-Saint-Yon (9) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (10) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (11) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (13) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (15) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Boissy-sous-Saint-Yon (16) ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Forêt de Verrières-le-Buisson (10) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Massy (17) ⚠️ | Massy › Communauté Paris-Saclay | 1 |
| Forêt de Igny (8) ⚠️ | Igny › Communauté Paris-Saclay | 1 |
| Forêt de Briis-sous-Forges (42) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Épinay-sous-Sénart (38) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Longpont-sur-Orge (14) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Bois de Longpont-sur-Orge (4) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Square Aristide Briand ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc des chenneivères ⚠️ | Soisy-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| AgroParisTech (2) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Parc des Archers ⚠️ | Montlhéry › Communauté Paris-Saclay | 1 |
| Forêt de Linas (8) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Bois de Étiolles (7) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (8) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc du château ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (13) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Germain-lès-Corbeil ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (14) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Étiolles (3) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (19) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (21) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Étiolles (4) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (27) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (28) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Étiolles (29) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Germain-lès-Corbeil (2) ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Germain-lès-Corbeil (9) ⚠️ | Saint-Germain-lès-Corbeil › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de Étiolles (2) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Étiolles (5) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Morigny-Champigny (22) ⚠️ | Morigny-Champigny › Étampois Sud-Essonne | 1 |
| Forêt régionale de Cheptainville (2) ⚠️ | Lardy › Entre Juine et Renarde | 1 |
| Forêt de Épinay-sous-Sénart (43) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Vigneux-sur-Seine (7) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Vigneux-sur-Seine (12) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Yerres (19) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Forêt de Boutigny-sur-Essonne (11) ⚠️ | Boutigny-sur-Essonne › 2 Vallées | 1 |
| Bois de Évry-Courcouronnes (14) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Évry-Courcouronnes (17) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Évry-Courcouronnes (21) ⚠️ | Évry-Courcouronnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Grigny (10) ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt des Ulis (7) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Parc de la Bretonnière ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Marcoussis (16) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Bois de la Vallée ⚠️ | Saint-Escobille › Étampois Sud-Essonne | 1 |
| Forêt de Varennes-Jarcy (8) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| square du Pileu ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Bouray-sur-Juine (8) ⚠️ | Bouray-sur-Juine › Entre Juine et Renarde | 1 |
| Parc de l'Ormeteau ⚠️ | Boissy-sous-Saint-Yon › Entre Juine et Renarde | 1 |
| Bois de Saint-Pierre-du-Perray (5) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Pierre-du-Perray (7) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Corbeil-Essonnes (10) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Morsang-sur-Seine (2) ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Morsang-sur-Seine (4) ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Morsang-sur-Seine (7) ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Morsang-sur-Seine (8) ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Morsang-sur-Seine (10) ⚠️ | Morsang-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Fontenay-lès-Briis (2) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Parc André Leblanc ⚠️ | Viry-Châtillon › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Bois de Fontenay-lès-Briis (4) ⚠️ | Fontenay-lès-Briis › Pays de Limours | 1 |
| Forêt de Palaiseau (14) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Briis-sous-Forges (44) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Briis-sous-Forges (45) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Palaiseau (16) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Parc de Cheptainville ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Dourdan (27) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Forêt de Dourdan (28) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Bois de Saint-Pierre-du-Perray (15) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Pierre-du-Perray (18) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Pierre-du-Perray (21) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saclay (20) ⚠️ | Saclay › Communauté Paris-Saclay | 1 |
| Forêt de Palaiseau (19) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Parc des Aiglons ⚠️ | Grigny › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Zone de Compensation de la ligne 18 du Grand Paris Express (2) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Tigery (28) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Aubin (2) ⚠️ | Saint-Aubin › Communauté Paris-Saclay | 1 |
| Forêt de Brunoy (59) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Forêt de Vigneux-sur-Seine (20) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Bois de Draveil (15) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Bois de Vigneux-sur-Seine (7) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Bois de Vigneux-sur-Seine (8) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Bois de Vigneux-sur-Seine (9) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Bois de Vigneux-sur-Seine (15) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Gometz-le-Châtel (13) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 1 |
| Forêt de Limours (16) ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Longpont-sur-Orge (17) ⚠️ | Longpont-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Bois de Ballainvilliers (4) ⚠️ | Ballainvilliers › Communauté Paris-Saclay | 1 |
| Forêt de Savigny-sur-Orge (8) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Bois de Linas (18) ⚠️ | Linas › Communauté Paris-Saclay | 1 |
| Bois de Nozay (6) ⚠️ | Nozay › Communauté Paris-Saclay | 1 |
| Forêt de Marcoussis (19) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Bois Gallieni ⚠️ | Vert-le-Petit › Val d'Essonne | 1 |
| Bois de Villebon-sur-Yvette (3) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Égly (2) ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Parc de Mennecy ⚠️ | Mennecy › Val d'Essonne | 1 |
| Forêt de Crosne (10) ⚠️ | Crosne › Val d'Yerres Val de Seine | 1 |
| Forêt de Vigneux-sur-Seine (32) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Draveil (11) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Draveil (13) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Vigneux-sur-Seine (34) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Forêt de Montgeron (29) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Montgeron (30) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Brunoy (71) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Bois de Égly (7) ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Espace Pierre Corneille ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Bois de Avrainville (2) ⚠️ | Avrainville › Cœur d'Essonne Agglomération | 1 |
| Bois de Égly (38) ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Bois de Égly (43) ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Forêt de Varennes-Jarcy (13) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Varennes-Jarcy (14) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Varennes-Jarcy (15) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Varennes-Jarcy (18) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Varennes-Jarcy (21) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Buno-Bonnevaux (9) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Buno-Bonnevaux (12) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Prunay-sur-Essonne (11) ⚠️ | Prunay-sur-Essonne › 2 Vallées | 1 |
| Forêt de Buno-Bonnevaux (16) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Forêt de Boigneville (47) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Boigneville (49) ⚠️ | Boigneville › 2 Vallées | 1 |
| Forêt de Buno-Bonnevaux (17) ⚠️ | Buno-Bonnevaux › 2 Vallées | 1 |
| Bois de Marcoussis (4) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (31) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Gif-sur-Yvette (32) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Palaiseau (26) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Orsay (24) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Orsay (13) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Orsay (14) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (2) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (3) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Palaiseau (34) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Montgeron (35) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Bois de Palaiseau (14) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (19) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (23) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (25) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Villebon-sur-Yvette (6) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Villebon-sur-Yvette (12) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Villebon-sur-Yvette (13) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Gif-sur-Yvette (3) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (31) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Forêt de Courances (6) ⚠️ | Courances › 2 Vallées | 1 |
| Bois de Bures-sur-Yvette (6) ⚠️ | Bures-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Orsay (23) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Villebon-sur-Yvette (14) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Orsay (25) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Orsay (26) ⚠️ | Orsay › Communauté Paris-Saclay | 1 |
| Bois de Gometz-le-Châtel (3) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 1 |
| Bois de Gometz-le-Châtel (5) ⚠️ | Gometz-le-Châtel › Communauté Paris-Saclay | 1 |
| Bois des Ulis (2) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Bois de Chamarande (2) ⚠️ | Chamarande › Entre Juine et Renarde | 1 |
| Bois de Chamarande (4) ⚠️ | Chamarande › Entre Juine et Renarde | 1 |
| Bois de Igny (2) ⚠️ | Igny › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (44) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois de Palaiseau (46) ⚠️ | Palaiseau › Communauté Paris-Saclay | 1 |
| Bois des Ulis (4) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Bois des Ulis (5) ⚠️ | Les Ulis › Communauté Paris-Saclay | 1 |
| Bois de Gif-sur-Yvette (10) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Bois de Breuillet (3) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Bois de Breuillet (4) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Bois de Breuillet (7) ⚠️ | Breuillet › Cœur d'Essonne Agglomération | 1 |
| Bois de La Norville (3) ⚠️ | Avrainville › Cœur d'Essonne Agglomération | 1 |
| Bois de La Norville (4) ⚠️ | La Norville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Fleury-Mérogis (9) ⚠️ | Fleury-Mérogis › Cœur d'Essonne Agglomération | 1 |
| Bois de Saint-Jean-de-Beauregard (3) ⚠️ | Saint-Jean-de-Beauregard › Pays de Limours | 1 |
| Bois de Marcoussis (5) ⚠️ | Marcoussis › Communauté Paris-Saclay | 1 |
| Bois de Chilly-Mazarin (23) ⚠️ | Morangis › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Bois de Longjumeau (5) ⚠️ | Longjumeau › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (49) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Saulx-les-Chartreux (50) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Bois de Villebon-sur-Yvette (22) ⚠️ | Villebon-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Dourdan (29) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Parc de Itteville ⚠️ | Itteville › Val d'Essonne | 1 |
| Square Jacques Merle ⚠️ | Angervilliers › Pays de Limours | 1 |
| Parc de Corbeil-Essonnes (6) ⚠️ | Corbeil-Essonnes › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Parc de Étiolles (3) ⚠️ | Étiolles › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Montgeron (37) ⚠️ | Montgeron › Val d'Yerres Val de Seine | 1 |
| Forêt de Quincy-sous-Sénart (8) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Quincy-sous-Sénart (9) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Quincy-sous-Sénart (19) ⚠️ | Quincy-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Tigery (29) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (36) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Tigery (42) ⚠️ | Tigery › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Limours (18) ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Soisy-sur-Seine ⚠️ | Soisy-sur-Seine › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Boussy-Saint-Antoine (21) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Forêt de Varennes-Jarcy (24) ⚠️ | Varennes-Jarcy › Orée de la Brie (Essonne) | 1 |
| Forêt de Boussy-Saint-Antoine (22) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Forêt de Briis-sous-Forges (50) ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Épinay-sous-Sénart (56) ⚠️ | Épinay-sous-Sénart › Val d'Yerres Val de Seine | 1 |
| Forêt de Sermaise (24) ⚠️ | Sermaise › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (37) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Saint-Chéron (39) ⚠️ | Saint-Chéron › Le Dourdannais en Hurepoix | 1 |
| Forêt de Ris-Orangis (10) ⚠️ | Ris-Orangis › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois du Plessis-Pâté (3) ⚠️ | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Pierre-du-Perray (30) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Bois de Saint-Pierre-du-Perray (35) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Pierre-du-Perray (32) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Courson-Monteloup (26) ⚠️ | Courson-Monteloup › Pays de Limours | 1 |
| Bois de Morsang-sur-Orge (3) ⚠️ | Morsang-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Bois de Savigny-sur-Orge (2) ⚠️ | Savigny-sur-Orge › Grand-Orly Seine Bièvre (Essonne) | 1 |
| Forêt de Draveil (20) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Forêt de Draveil (22) ⚠️ | Draveil › Val d'Yerres Val de Seine | 1 |
| Bois de Saint-Germain-lès-Arpajon ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Bois de Saint-Germain-lès-Arpajon (3) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Brunoy (79) ⚠️ | Brunoy › Val d'Yerres Val de Seine | 1 |
| Bois de Limours (2) ⚠️ | Limours › Pays de Limours | 1 |
| Bois de Dourdan (3) ⚠️ | Dourdan › Le Dourdannais en Hurepoix | 1 |
| Orée du Bois (2) ⚠️ | Limours › Pays de Limours | 1 |
| Forêt de Yerres (30) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |
| Résidence les Aulnettes ⚠️ | Briis-sous-Forges › Pays de Limours | 1 |
| Forêt de Bièvres (25) ⚠️ | Bièvres › Versailles Grand Parc (Essonne) | 1 |
| Forêt de Saulx-les-Chartreux (14) ⚠️ | Saulx-les-Chartreux › Communauté Paris-Saclay | 1 |
| Forêt de Cheptainville (38) ⚠️ | Cheptainville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Guibeville (5) ⚠️ | Guibeville › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Germain-lès-Arpajon (32) ⚠️ | Saint-Germain-lès-Arpajon › Cœur d'Essonne Agglomération | 1 |
| Forêt de Nozay (6) ⚠️ | Nozay › Communauté Paris-Saclay | 1 |
| Forêt de Villiers-le-Bâcle (25) ⚠️ | Villiers-le-Bâcle › Communauté Paris-Saclay | 1 |
| Forêt de Brétigny-sur-Orge (35) ⚠️ | Brétigny-sur-Orge › Cœur d'Essonne Agglomération | 1 |
| Forêt de Sainte-Geneviève-des-Bois (8) ⚠️ | Sainte-Geneviève-des-Bois › Cœur d'Essonne Agglomération | 1 |
| Forêt de Saint-Pierre-du-Perray (50) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Saint-Pierre-du-Perray (52) ⚠️ | Saint-Pierre-du-Perray › Grand Paris Sud Seine Essonne Sénart (Essonne) | 1 |
| Forêt de Gif-sur-Yvette (33) ⚠️ | Gif-sur-Yvette › Communauté Paris-Saclay | 1 |
| Forêt de Nainville-les-Roches (16) ⚠️ | Nainville-les-Roches › Val d'Essonne | 1 |
| Forêt de Fontenay-le-Vicomte (30) ⚠️ | Fontenay-le-Vicomte › Val d'Essonne | 1 |
| Forêt de Boussy-Saint-Antoine (46) ⚠️ | Boussy-Saint-Antoine › Val d'Yerres Val de Seine | 1 |
| Parc du Plessis-Pâté (3) ⚠️ | Le Plessis-Pâté › Cœur d'Essonne Agglomération | 1 |
| Bois de Longjumeau (7) ⚠️ | Longjumeau › Communauté Paris-Saclay | 1 |
| Bois de Verrières-le-Buisson (22) ⚠️ | Verrières-le-Buisson › Communauté Paris-Saclay | 1 |
| Bois de Vigneux-sur-Seine (16) ⚠️ | Vigneux-sur-Seine › Val d'Yerres Val de Seine | 1 |
| Bois de Égly (127) ⚠️ | Égly › Cœur d'Essonne Agglomération | 1 |
| Bois de Yerres (3) ⚠️ | Yerres › Val d'Yerres Val de Seine | 1 |

3 235 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 4914 parc(s) hors de la fenêtre 10–125 cellules (4870 trop petit(s), 44 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 619 |
| military | 442 |
| prison | 19 |
| **Total déclaré** | **1 080** |
| dont dans une zone de ce territoire | 1 077 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Paray-Vieille-Poste | 215 |
| Ollainville | 196 |
| Bièvres | 101 |
| Wissous | 93 |
| Bruyères-le-Châtel | 75 |
| Athis-Mons | 73 |
| Guillerval | 72 |
| Saclay | 38 |
| Linas | 30 |
| Chilly-Mazarin | 27 |
| Saint-Germain-lès-Arpajon | 22 |
| Fleury-Mérogis | 19 |
| Cerny | 18 |
| Le Plessis-Pâté | 17 |
| Orveau | 15 |
| Buno-Bonnevaux | 13 |
| Itteville | 13 |
| Brétigny-sur-Orge | 13 |
| Bouville | 12 |
| Palaiseau | 8 |
| Morangis | 4 |
| Vert-le-Grand | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
