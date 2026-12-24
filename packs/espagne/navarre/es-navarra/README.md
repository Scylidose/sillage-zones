# Navarre

Pack `es-navarra` · version 1.1.0 · grille 200 m · Espagne › Navarre

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 469 714 |
| dont restreintes (aéroport, militaire, prison) | 1 409 |
| dont sans chemin (aucune voie à moins de 60 m) | 71 289 |
| dont en forêt, sans chemin non plus | 59 914 |
| dont traversées par un cours d'eau, sans chemin non plus | 8 168 |
| Cellules retirées par le masque d'eau | 2 403 |
| Villes | 276 |
| Arrondissements et quartiers | 0 |
| Îles | 12 |
| Parcs | 8 258 |
| Repères pratiques | 7 933 |
| Lignes de transport en commun | 196 |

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
| Baztan-Bidasoa | 37 403 | somme de 21 villes |
| Comarca de Pamplona | 46 549 | somme de 36 villes |
| Comarca de Sangüesa | 30 437 | somme de 16 villes |
| Larraun-Leitzaldea | 22 536 | somme de 11 villes |
| Pirineo | 57 914 | somme de 30 villes |
| Prepirineo | 33 136 | somme de 12 villes |
| Ribera | 60 024 | somme de 20 villes |
| Ribera Alta | 18 762 | somme de 8 villes |
| Sakana | 21 679 | somme de 17 villes |
| Tierra Estella | 75 011 | somme de 66 villes |
| Valdizarbe-Novenera | 23 012 | somme de 20 villes |
| Zona Media | 43 259 | somme de 19 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (276)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Bardenas Reales | 19 141 | 50 | 19 091 | 1 297 | **17 794** | 7 681 (43 %) | 40 |
| Baztan | 17 596 | 5 | 17 591 | 0 | **17 591** | 839 (5 %) | 608 |
| Tudela | 9 768 | 126 | 9 642 | 7 | **9 635** | 2 292 (24 %) | 200 |
| Isaba / Izaba | 6 880 | 7 | 6 873 | 0 | **6 873** | 824 (12 %) | 125 |
| Erro | 6 760 | 0 | 6 760 | 0 | **6 760** | 540 (8 %) | 46 |
| Esteribar | 6 791 | 59 | 6 732 | 0 | **6 732** | 172 (3 %) | 184 |
| Arce / Artzi | 6 775 | 190 | 6 585 | 0 | **6 585** | 579 (9 %) | 49 |
| Urraúl Alto | 6 541 | 0 | 6 541 | 0 | **6 541** | 1 278 (20 %) | 31 |
| Ochagavía / Otsagabia | 5 384 | 26 | 5 358 | 0 | **5 358** | 448 (8 %) | 51 |
| Urbasa mendia | 5 336 | 1 | 5 335 | 0 | **5 335** | 297 (6 %) | 20 |
| Falces | 5 298 | 21 | 5 277 | 0 | **5 277** | 1 822 (35 %) | 32 |
| Ujué / Uxue | 5 147 | 5 | 5 142 | 0 | **5 142** | 1 365 (27 %) | 58 |
| Larraun | 5 016 | 0 | 5 016 | 0 | **5 016** | 107 (2 %) | 57 |
| Ultzama | 4 547 | 3 | 4 544 | 0 | **4 544** | 154 (3 %) | 50 |
| Tafalla | 4 524 | 4 | 4 520 | 0 | **4 520** | 1 031 (23 %) | 80 |
| Lerín | 4 516 | 0 | 4 516 | 0 | **4 516** | 1 633 (36 %) | 41 |
| Navascués / Nabaskoze | 4 443 | 0 | 4 443 | 0 | **4 443** | 705 (16 %) | 44 |
| Carcastillo | 4 446 | 33 | 4 413 | 0 | **4 413** | 974 (22 %) | 61 |
| Leoz / Leotz | 4 411 | 0 | 4 411 | 0 | **4 411** | 575 (13 %) | 45 |
| Valle de Yerri / Deierri | 4 370 | 55 | 4 315 | 0 | **4 315** | 640 (15 %) | 95 |
| Romanzado / Erromantzatua | 4 234 | 1 | 4 233 | 0 | **4 233** | 918 (22 %) | 23 |
| Goizueta | 4 235 | 23 | 4 212 | 0 | **4 212** | 81 (2 %) | 146 |
| Peralta / Azkoien | 4 058 | 18 | 4 040 | 0 | **4 040** | 841 (21 %) | 36 |
| Cáseda | 3 947 | 21 | 3 926 | 0 | **3 926** | 1 333 (34 %) | 31 |
| Lónguida / Longida | 4 203 | 286 | 3 917 | 0 | **3 917** | 833 (21 %) | 20 |
| Basaburua | 3 892 | 0 | 3 892 | 0 | **3 892** | 66 (2 %) | 32 |
| Olite / Erriberri | 3 859 | 5 | 3 854 | 0 | **3 854** | 1 076 (28 %) | 53 |
| Orbaizeta | 3 819 | 12 | 3 807 | 0 | **3 807** | 360 (9 %) | 30 |
| Corella | 3 814 | 20 | 3 794 | 0 | **3 794** | 652 (17 %) | 61 |
| Caparroso | 3 703 | 30 | 3 673 | 0 | **3 673** | 1 099 (30 %) | 29 |
| Viana | 3 626 | 43 | 3 583 | 0 | **3 583** | 709 (20 %) | 48 |
| Mendavia | 3 584 | 35 | 3 549 | 0 | **3 549** | 907 (26 %) | 45 |
| Larraga | 3 552 | 26 | 3 526 | 0 | **3 526** | 1 008 (29 %) | 53 |
| Ablitas | 3 510 | 14 | 3 496 | 27 | **3 469** | 912 (26 %) | 9 |
| Guesálaz / Gesalatz | 3 581 | 103 | 3 478 | 0 | **3 478** | 299 (9 %) | 49 |
| Sesma | 3 274 | 0 | 3 274 | 0 | **3 274** | 1 117 (34 %) | 29 |
| Sangüesa / Zangoza | 3 139 | 27 | 3 112 | 0 | **3 112** | 535 (17 %) | 150 |
| Artajona | 3 092 | 6 | 3 086 | 0 | **3 086** | 851 (28 %) | 39 |
| Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti | 3 045 | 0 | 3 045 | 0 | **3 045** | 355 (12 %) | 71 |
| Arguedas | 3 046 | 14 | 3 032 | 0 | **3 032** | 864 (28 %) | 72 |
| Fustiñana | 3 022 | 15 | 3 007 | 0 | **3 007** | 1 092 (36 %) | 2 |
| Burgui / Burgi | 2 984 | 12 | 2 972 | 0 | **2 972** | 63 (2 %) | 22 |
| Anue | 2 870 | 0 | 2 870 | 0 | **2 870** | 115 (4 %) | 34 |
| Cascante | 2 860 | 16 | 2 844 | 0 | **2 844** | 639 (22 %) | 5 |
| Urraúl Bajo | 2 772 | 9 | 2 763 | 0 | **2 763** | 575 (21 %) | 29 |
| Izagaondoa | 2 754 | 0 | 2 754 | 0 | **2 754** | 670 (24 %) | 32 |
| Leitza | 2 737 | 0 | 2 737 | 0 | **2 737** | 23 (1 %) | 44 |
| Miranda de Arga | 2 753 | 23 | 2 730 | 0 | **2 730** | 831 (30 %) | 56 |
| Uztárroz / Uztarroze | 2 717 | 0 | 2 717 | 0 | **2 717** | 197 (7 %) | 14 |
| Los Arcos | 2 662 | 1 | 2 661 | 0 | **2 661** | 866 (33 %) | 13 |
| Murillo el Cuende | 2 685 | 25 | 2 660 | 0 | **2 660** | 505 (19 %) | 33 |
| Lumbier | 2 628 | 11 | 2 617 | 4 | **2 613** | 285 (11 %) | 31 |
| Lesaka | 2 617 | 28 | 2 589 | 0 | **2 589** | 51 (2 %) | 126 |
| Gallipienzo / Galipentzu | 2 588 | 37 | 2 551 | 0 | **2 551** | 671 (26 %) | 26 |
| Arróniz | 2 542 | 0 | 2 542 | 0 | **2 542** | 634 (25 %) | 4 |
| Ibargoiti | 2 509 | 1 | 2 508 | 0 | **2 508** | 285 (11 %) | 67 |
| Valle de Egüés / Eguesibar | 2 483 | 9 | 2 474 | 0 | **2 474** | 229 (9 %) | 162 |
| Arakil | 2 467 | 5 | 2 462 | 0 | **2 462** | 80 (3 %) | 59 |
| Iza / Itza | 2 383 | 2 | 2 381 | 0 | **2 381** | 239 (10 %) | 86 |
| Funes | 2 388 | 29 | 2 359 | 0 | **2 359** | 496 (21 %) | 44 |
| Andosilla | 2 365 | 11 | 2 354 | 0 | **2 354** | 526 (22 %) | 18 |
| Lana | 2 318 | 0 | 2 318 | 0 | **2 318** | 102 (4 %) | 4 |
| San Martín de Unx | 2 303 | 0 | 2 303 | 0 | **2 303** | 186 (8 %) | 17 |
| Valtierra | 2 298 | 19 | 2 279 | 0 | **2 279** | 383 (17 %) | 57 |
| Valle de Elorz / Elortzibar | 2 231 | 0 | 2 231 | 23 | **2 208** | 330 (15 %) | 70 |
| Oteiza | 2 212 | 1 | 2 211 | 0 | **2 211** | 855 (39 %) | 72 |
| Aibar / Oibar | 2 210 | 0 | 2 210 | 0 | **2 210** | 387 (18 %) | 14 |
| Etxalar | 2 187 | 2 | 2 185 | 0 | **2 185** | 41 (2 %) | 96 |
| Améscoa Baja | 2 163 | 0 | 2 163 | 0 | **2 163** | 14 (1 %) | 6 |
| Cizur | 2 157 | 3 | 2 154 | 0 | **2 154** | 355 (16 %) | 60 |
| Javier | 2 152 | 4 | 2 148 | 0 | **2 148** | 340 (16 %) | 43 |
| Ezprogui | 2 140 | 2 | 2 138 | 0 | **2 138** | 60 (3 %) | 17 |
| Villafranca | 2 139 | 22 | 2 117 | 0 | **2 117** | 402 (19 %) | 34 |
| Luzaide / Valcarlos | 2 100 | 1 | 2 099 | 0 | **2 099** | 270 (13 %) | 41 |
| Galar | 2 077 | 1 | 2 076 | 39 | **2 037** | 285 (14 %) | 80 |
| Lodosa | 2 077 | 36 | 2 041 | 0 | **2 041** | 357 (17 %) | 19 |
| Andia mendia | 2 039 | 0 | 2 039 | 0 | **2 039** | 636 (31 %) | 3 |
| Garde | 2 031 | 0 | 2 031 | 0 | **2 031** | 66 (3 %) | 27 |
| Allín / Allin | 2 001 | 0 | 2 001 | 0 | **2 001** | 97 (5 %) | 31 |
| Gallués / Galoze | 1 993 | 0 | 1 993 | 0 | **1 993** | 190 (10 %) | 7 |
| Imotz | 1 988 | 0 | 1 988 | 0 | **1 988** | 95 (5 %) | 27 |
| Ergoiena | 1 960 | 0 | 1 960 | 0 | **1 960** | 73 (4 %) | 49 |
| Fitero | 1 964 | 4 | 1 960 | 0 | **1 960** | 116 (6 %) | 71 |
| Val de Goñi / Goñerri | 1 948 | 0 | 1 948 | 0 | **1 948** | 210 (11 %) | 23 |
| Cirauqui / Zirauki | 1 921 | 1 | 1 920 | 0 | **1 920** | 503 (26 %) | 11 |
| Cendea de Olza / Oltza Zendea | 1 918 | 24 | 1 894 | 0 | **1 894** | 220 (12 %) | 57 |
| Olóriz / Oloritz | 1 877 | 8 | 1 869 | 0 | **1 869** | 216 (12 %) | 47 |
| Bertizarana | 1 865 | 0 | 1 865 | 0 | **1 865** | 13 (1 %) | 37 |
| Cárcar | 1 861 | 0 | 1 861 | 0 | **1 861** | 525 (28 %) | 10 |
| Pitillas | 1 948 | 90 | 1 858 | 0 | **1 858** | 343 (18 %) | 14 |
| Vidángoz / Bidankoze | 1 845 | 0 | 1 845 | 0 | **1 845** | 51 (3 %) | 11 |
| Aranguren | 1 867 | 31 | 1 836 | 0 | **1 836** | 185 (10 %) | 64 |
| Araitz | 1 829 | 0 | 1 829 | 0 | **1 829** | 73 (4 %) | 69 |
| Puente la Reina / Gares | 1 841 | 28 | 1 813 | 0 | **1 813** | 125 (7 %) | 40 |
| Mendigorria | 1 820 | 16 | 1 804 | 0 | **1 804** | 577 (32 %) | 16 |
| Roncal / Erronkari | 1 804 | 5 | 1 799 | 0 | **1 799** | 71 (4 %) | 7 |
| Uharte Arakil | 1 769 | 0 | 1 769 | 0 | **1 769** | 62 (4 %) | 16 |
| Unciti | 1 726 | 1 | 1 725 | 0 | **1 725** | 306 (18 %) | 24 |
| Valle de Ollo / Ollaran | 1 733 | 10 | 1 723 | 0 | **1 723** | 183 (11 %) | 31 |
| Cintruénigo | 1 693 | 13 | 1 680 | 0 | **1 680** | 243 (14 %) | 38 |
| Bera | 1 675 | 5 | 1 670 | 0 | **1 670** | 31 (2 %) | 109 |
| Allo | 1 666 | 0 | 1 666 | 0 | **1 666** | 418 (25 %) | 9 |
| Cortes | 1 658 | 15 | 1 643 | 0 | **1 643** | 228 (14 %) | 8 |
| Cabanillas | 1 615 | 19 | 1 596 | 0 | **1 596** | 365 (23 %) | 43 |
| Ezcabarte | 1 594 | 3 | 1 591 | 0 | **1 591** | 110 (7 %) | 62 |
| Buñuel | 1 637 | 48 | 1 589 | 0 | **1 589** | 248 (16 %) |  |
| Dicastillo | 1 540 | 0 | 1 540 | 0 | **1 540** | 385 (25 %) | 22 |
| Etxarri Aranatz | 1 540 | 0 | 1 540 | 0 | **1 540** | 16 (1 %) | 25 |
| Murillo el Fruto | 1 555 | 20 | 1 535 | 0 | **1 535** | 476 (31 %) | 14 |
| Santacara | 1 556 | 24 | 1 532 | 0 | **1 532** | 550 (36 %) | 20 |
| Mendaza | 1 521 | 0 | 1 521 | 0 | **1 521** | 143 (9 %) | 23 |
| Azagra | 1 538 | 28 | 1 510 | 0 | **1 510** | 232 (15 %) | 14 |
| Arantza | 1 491 | 0 | 1 491 | 0 | **1 491** | 32 (2 %) | 57 |
| Juslapeña / Txulapain | 1 463 | 0 | 1 463 | 0 | **1 463** | 169 (12 %) | 33 |
| Jaurrieta | 1 413 | 0 | 1 413 | 0 | **1 413** | 152 (11 %) | 39 |
| Ezcároz / Ezkaroze | 1 341 | 4 | 1 337 | 0 | **1 337** | 45 (3 %) | 8 |
| Ribaforada | 1 331 | 12 | 1 319 | 0 | **1 319** | 62 (5 %) | 4 |
| Beintza-Labaien | 1 316 | 1 | 1 315 | 0 | **1 315** | 33 (3 %) | 19 |
| Petilla de Aragón | 1 294 | 0 | 1 294 | 0 | **1 294** | 159 (12 %) | 47 |
| Milagro | 1 299 | 37 | 1 262 | 0 | **1 262** | 146 (12 %) | 22 |
| Altsasu / Alsasua | 1 253 | 0 | 1 253 | 0 | **1 253** | 3 (0 %) | 48 |
| Güesa / Gorza | 1 242 | 0 | 1 242 | 0 | **1 242** | 53 (4 %) | 6 |
| Esparza de Salazar / Espartza Zaraitzu | 1 235 | 1 | 1 234 | 0 | **1 234** | 30 (2 %) | 9 |
| Cadreita | 1 231 | 0 | 1 231 | 0 | **1 231** | 168 (14 %) | 16 |
| Atetz | 1 230 | 0 | 1 230 | 0 | **1 230** | 73 (6 %) | 7 |
| Eratsun | 1 207 | 0 | 1 207 | 0 | **1 207** | 29 (2 %) | 32 |
| Berrioplano / Berriobeiti | 1 198 | 1 | 1 197 | 1 | **1 196** | 78 (7 %) | 53 |
| Castillonuevo / Gazteluberri | 1 191 | 0 | 1 191 | 0 | **1 191** | 159 (13 %) | 16 |
| Bargota | 1 174 | 0 | 1 174 | 0 | **1 174** | 237 (20 %) | 13 |
| Mélida | 1 186 | 21 | 1 165 | 0 | **1 165** | 322 (28 %) | 9 |
| Pamplona / Iruña | 1 165 | 15 | 1 150 | 7 | **1 143** | 8 (1 %) | 209 |
| Odieta | 1 129 | 0 | 1 129 | 0 | **1 129** | 77 (7 %) | 16 |
| Guirguillano | 1 137 | 12 | 1 125 | 0 | **1 125** | 37 (3 %) | 10 |
| Ezkurra | 1 114 | 0 | 1 114 | 0 | **1 114** | 43 (4 %) | 56 |
| Añorbe | 1 114 | 4 | 1 110 | 0 | **1 110** | 135 (12 %) | 24 |
| Oroz-Betelu / Orotz-Betelu | 1 122 | 16 | 1 106 | 0 | **1 106** | 173 (16 %) | 2 |
| Donamaria | 1 104 | 0 | 1 104 | 0 | **1 104** | 28 (3 %) | 16 |
| Villatuerta | 1 103 | 0 | 1 103 | 0 | **1 103** | 180 (16 %) | 29 |
| Sarriés / Sartze | 1 063 | 0 | 1 063 | 0 | **1 063** | 8 (1 %) | 3 |
| Monreal / Elo | 1 048 | 5 | 1 043 | 0 | **1 043** | 130 (12 %) | 21 |
| Metauten | 1 042 | 0 | 1 042 | 0 | **1 042** | 117 (11 %) | 12 |
| Beire | 1 030 | 4 | 1 026 | 0 | **1 026** | 271 (26 %) | 1 |
| Aralar mendia | 1 013 | 0 | 1 013 | 0 | **1 013** | 33 (3 %) | 27 |
| Lerga | 1 008 | 0 | 1 008 | 0 | **1 008** | 173 (17 %) | 7 |
| Garralda | 1 002 | 1 | 1 001 | 0 | **1 001** | 82 (8 %) | 1 |
| Yesa | 1 042 | 44 | 998 | 0 | **998** | 59 (6 %) | 40 |
| Hiriberri / Villanueva de Aezkoa | 996 | 0 | 996 | 0 | **996** | 118 (12 %) | 2 |
| Abaurregaina / Abaurrea Alta | 989 | 0 | 989 | 0 | **989** | 73 (7 %) | 7 |
| Tiebas-Muruarte de Reta | 989 | 0 | 989 | 0 | **989** | 78 (8 %) | 27 |
| Garaioa | 988 | 0 | 988 | 0 | **988** | 40 (4 %) | 3 |
| Fontellas | 1 003 | 17 | 986 | 0 | **986** | 49 (5 %) | 28 |
| Aberin | 984 | 0 | 984 | 0 | **984** | 239 (24 %) | 7 |
| Pueyo / Puiu | 983 | 0 | 983 | 0 | **983** | 166 (17 %) | 13 |
| Urzainqui / Urzainki | 972 | 4 | 968 | 0 | **968** | 71 (7 %) | 12 |
| Marcilla | 992 | 26 | 966 | 0 | **966** | 165 (17 %) | 13 |
| San Adrián | 965 | 11 | 954 | 0 | **954** | 117 (12 %) | 47 |
| Obanos | 914 | 0 | 914 | 0 | **914** | 135 (15 %) | 26 |
| Lapoblación | 904 | 0 | 904 | 0 | **904** | 98 (11 %) | 5 |
| Olazti / Olazagutía | 898 | 0 | 898 | 0 | **898** | 27 (3 %) | 9 |
| Auritz / Burguete | 894 | 0 | 894 | 0 | **894** | 44 (5 %) | 8 |
| Eslava | 885 | 0 | 885 | 0 | **885** | 130 (15 %) | 4 |
| Lezaun | 881 | 0 | 881 | 0 | **881** | 72 (8 %) | 8 |
| Unzué / Untzue | 871 | 0 | 871 | 0 | **871** | 86 (10 %) | 16 |
| Aguilar de Codés | 865 | 0 | 865 | 0 | **865** | 116 (13 %) | 20 |
| Liédena | 878 | 13 | 865 | 0 | **865** | 127 (15 %) | 19 |
| Igúzquiza | 842 | 0 | 842 | 0 | **842** | 78 (9 %) | 15 |
| Zubieta | 839 | 0 | 839 | 0 | **839** | 11 (1 %) | 50 |
| Aras | 814 | 0 | 814 | 0 | **814** | 37 (5 %) | 21 |
| Torralba del Río | 807 | 0 | 807 | 0 | **807** | 42 (5 %) | 14 |
| Lantz | 793 | 0 | 793 | 0 | **793** | 33 (4 %) | 7 |
| Lazagurría | 784 | 0 | 784 | 0 | **784** | 239 (30 %) | 15 |
| Arellano | 779 | 0 | 779 | 0 | **779** | 173 (22 %) | 3 |
| Biurrun-Olcoz | 777 | 0 | 777 | 0 | **777** | 136 (18 %) | 17 |
| Igantzi | 781 | 6 | 775 | 0 | **775** | 1 (0 %) | 47 |
| Oláibar | 743 | 1 | 742 | 0 | **742** | 27 (4 %) | 40 |
| Orreaga / Roncesvalles | 714 | 0 | 714 | 0 | **714** | 38 (5 %) | 11 |
| Estella-Lizarra | 720 | 9 | 711 | 0 | **711** | 22 (3 %) | 35 |
| Urdiain | 708 | 0 | 708 | 0 | **708** | 4 (1 %) | 20 |
| Ituren | 710 | 4 | 706 | 0 | **706** | 17 (2 %) | 51 |
| Abárzuza / Abartzuza | 682 | 0 | 682 | 0 | **682** | 27 (4 %) | 11 |
| Ziordia | 690 | 8 | 682 | 0 | **682** | 13 (2 %) | 14 |
| Castejón | 703 | 22 | 681 | 0 | **681** | 113 (17 %) | 26 |
| Leache / Leatxe | 678 | 0 | 678 | 0 | **678** | 57 (8 %) | 3 |
| Mues | 671 | 0 | 671 | 0 | **671** | 166 (25 %) | 7 |
| Arbizu | 669 | 0 | 669 | 0 | **669** | 8 (1 %) | 17 |
| Sartaguda | 687 | 21 | 666 | 0 | **666** | 55 (8 %) | 32 |
| Zabalza / Zabaltza | 652 | 5 | 647 | 0 | **647** | 71 (11 %) | 13 |
| Salinas de Oro / Jaitz | 642 | 0 | 642 | 0 | **642** | 45 (7 %) | 19 |
| Arano | 642 | 1 | 641 | 0 | **641** | 7 (1 %) | 19 |
| Barásoain | 641 | 1 | 640 | 0 | **640** | 130 (20 %) | 15 |
| Desojo | 637 | 0 | 637 | 0 | **637** | 178 (28 %) | 6 |
| Aoiz / Agoitz | 634 | 7 | 627 | 0 | **627** | 57 (9 %) | 11 |
| Sansol | 626 | 0 | 626 | 0 | **626** | 210 (34 %) | 7 |
| Etayo | 622 | 0 | 622 | 0 | **622** | 159 (26 %) | 7 |
| Etxauri | 624 | 2 | 622 | 0 | **622** | 150 (24 %) | 11 |
| Villamayor de Monjardín | 616 | 1 | 615 | 0 | **615** | 128 (21 %) | 6 |
| Berbinzana | 599 | 2 | 597 | 0 | **597** | 74 (12 %) | 14 |
| Mañeru | 600 | 4 | 596 | 0 | **596** | 129 (22 %) | 10 |
| Murchante | 596 | 3 | 593 | 0 | **593** | 21 (4 %) | 2 |
| Sada | 583 | 0 | 583 | 0 | **583** | 42 (7 %) | 5 |
| Armañanzas | 572 | 0 | 572 | 0 | **572** | 165 (29 %) | 2 |
| Torres del Río | 572 | 0 | 572 | 0 | **572** | 165 (29 %) | 11 |
| Areso | 566 | 0 | 566 | 0 | **566** | 6 (1 %) | 21 |
| Úcar | 556 | 0 | 556 | 0 | **556** | 105 (19 %) | 22 |
| Bakaiku | 550 | 0 | 550 | 0 | **550** |  | 8 |
| Cabredo | 553 | 7 | 546 | 0 | **546** | 29 (5 %) | 10 |
| Zúñiga | 542 | 0 | 542 | 0 | **542** | 18 (3 %) | 25 |
| Oronz / Orontze | 538 | 0 | 538 | 0 | **538** | 8 (1 %) | 3 |
| Urroz Villa / Urrotz | 522 | 0 | 522 | 0 | **522** | 157 (30 %) | 13 |
| Piedramillera | 519 | 0 | 519 | 0 | **519** | 164 (32 %) | 3 |
| Lakuntza | 514 | 0 | 514 | 0 | **514** | 12 (2 %) | 10 |
| Abaurrepea / Abaurrea Baja | 510 | 0 | 510 | 0 | **510** | 15 (3 %) | 8 |
| Larraona | 494 | 0 | 494 | 0 | **494** | 5 (1 %) | 6 |
| Monteagudo | 492 | 1 | 491 | 0 | **491** | 71 (14 %) |  |
| Eulate | 482 | 0 | 482 | 0 | **482** | 5 (1 %) | 5 |
| Azuelo | 481 | 0 | 481 | 0 | **481** | 16 (3 %) | 15 |
| Sunbilla | 493 | 13 | 480 | 0 | **480** | 2 (0 %) | 49 |
| Urroz | 484 | 4 | 480 | 0 | **480** | 12 (2 %) | 6 |
| Garínoain | 470 | 0 | 470 | 0 | **470** | 67 (14 %) | 9 |
| Iturmendi | 458 | 0 | 458 | 0 | **458** | 4 (1 %) | 8 |
| Ayegui / Aiegi | 441 | 0 | 441 | 0 | **441** | 10 (2 %) | 15 |
| Enériz / Eneritz | 441 | 1 | 440 | 0 | **440** | 53 (12 %) | 11 |
| Uterga | 428 | 0 | 428 | 0 | **428** | 30 (7 %) | 16 |
| Saldias | 419 | 0 | 419 | 0 | **419** | 1 (0 %) | 13 |
| Morentin | 413 | 0 | 413 | 0 | **413** | 75 (18 %) | 30 |
| Ancín / Antzin | 411 | 0 | 411 | 0 | **411** | 40 (10 %) | 11 |
| Orbara | 409 | 0 | 409 | 0 | **409** | 53 (13 %) | 1 |
| Luquin | 408 | 0 | 408 | 0 | **408** | 100 (25 %) | 2 |
| Espronceda | 405 | 0 | 405 | 0 | **405** | 75 (19 %) | 9 |
| Irañeta | 403 | 0 | 403 | 0 | **403** | 12 (3 %) | 10 |
| Doneztebe / Santesteban | 402 | 3 | 399 | 0 | **399** | 10 (3 %) | 52 |
| Genevilla | 399 | 1 | 398 | 0 | **398** | 39 (10 %) | 17 |
| Aria | 388 | 0 | 388 | 0 | **388** | 40 (10 %) |  |
| Barbarin | 385 | 0 | 385 | 0 | **385** | 63 (16 %) | 1 |
| Legarda | 385 | 0 | 385 | 0 | **385** | 22 (6 %) | 5 |
| Oiz | 381 | 0 | 381 | 0 | **381** | 8 (2 %) | 6 |
| Adiós | 379 | 0 | 379 | 0 | **379** | 68 (18 %) | 10 |
| Urdazubi / Urdax | 362 | 0 | 362 | 0 | **362** | 15 (4 %) | 33 |
| Izalzu / Itzaltzu | 344 | 0 | 344 | 0 | **344** | 31 (9 %) | 9 |
| Orísoain | 334 | 0 | 334 | 0 | **334** | 44 (13 %) | 8 |
| Betelu | 332 | 0 | 332 | 0 | **332** | 6 (2 %) | 8 |
| El Busto | 329 | 0 | 329 | 0 | **329** | 133 (40 %) | 3 |
| Lekunberri | 310 | 0 | 310 | 0 | **310** | 5 (2 %) | 17 |
| Nazar | 294 | 0 | 294 | 0 | **294** | 31 (11 %) | 7 |
| Muruzábal | 290 | 0 | 290 | 0 | **290** | 21 (7 %) | 15 |
| Sorlada | 282 | 0 | 282 | 0 | **282** | 66 (23 %) | 1 |
| Artazu | 280 | 4 | 276 | 0 | **276** | 21 (8 %) | 3 |
| Belascoáin | 284 | 9 | 275 | 0 | **275** | 10 (4 %) | 13 |
| Arruazu | 269 | 0 | 269 | 0 | **269** | 4 (1 %) | 5 |
| Marañón | 264 | 0 | 264 | 0 | **264** | 1 (0 %) | 1 |
| Orkoien | 263 | 0 | 263 | 0 | **263** | 21 (8 %) | 19 |
| Tirapu | 260 | 0 | 260 | 0 | **260** | 48 (18 %) | 7 |
| Zugarramurdi | 255 | 1 | 254 | 0 | **254** | 14 (6 %) | 22 |
| Beriáin | 251 | 4 | 247 | 0 | **247** | 39 (16 %) | 11 |
| Aranarache / Aranaratxe | 240 | 0 | 240 | 0 | **240** | 1 (0 %) | 1 |
| Bidaurreta | 240 | 2 | 238 | 0 | **238** | 3 (1 %) | 10 |
| Zizur Mayor / Zizur Nagusia | 237 | 0 | 237 | 0 | **237** | 4 (2 %) | 24 |
| Abáigar | 226 | 0 | 226 | 0 | **226** | 52 (23 %) | 4 |
| Legaria | 226 | 0 | 226 | 0 | **226** | 62 (27 %) | 4 |
| Murieta | 207 | 0 | 207 | 0 | **207** | 19 (9 %) | 2 |
| Olejua | 199 | 0 | 199 | 0 | **199** | 47 (24 %) | 1 |
| Aribe | 194 | 5 | 189 | 0 | **189** | 2 (1 %) | 1 |
| Elgorriaga | 177 | 0 | 177 | 0 | **177** |  | 21 |
| Huarte / Uharte | 181 | 5 | 176 | 0 | **176** | 1 (1 %) | 27 |
| Tulebras | 173 | 0 | 173 | 0 | **173** | 4 (2 %) |  |
| Ciriza / Ziritza | 172 | 1 | 171 | 0 | **171** | 29 (17 %) | 7 |
| Irurtzun | 170 | 0 | 170 | 0 | **170** | 1 (1 %) | 15 |
| Oco | 154 | 0 | 154 | 0 | **154** | 45 (29 %) | 1 |
| Barillas | 128 | 0 | 128 | 0 | **128** | 20 (16 %) |  |
| Berriozar | 124 | 0 | 124 | 4 | **120** |  | 26 |
| Mirafuentes | 122 | 0 | 122 | 0 | **122** | 8 (7 %) | 4 |
| Echarri / Etxarri | 103 | 3 | 100 | 0 | **100** | 12 (12 %) | 2 |
| Burlada / Burlata | 100 | 2 | 98 | 0 | **98** |  | 10 |
| Ansoáin / Antsoain | 91 | 0 | 91 | 0 | **91** |  | 7 |
| Barañáin / Barañain | 65 | 1 | 64 | 0 | **64** |  | 41 |
| Villava / Atarrabia | 52 | 3 | 49 | 0 | **49** |  | 18 |

## Parcs (8258)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Urbasa mendia (14) ⚠️ | Urbasa mendia › Tierra Estella | 11 493 |
| Bois de Urraúl Alto (9) ⚠️ | Urraúl Alto › Pirineo | 10 615 |
| Forêt de Arce / Artzi (32) ⚠️ | Arce / Artzi › Pirineo | 6 164 |
| Forêt de Erro (41) ⚠️ | Erro › Pirineo | 4 186 |
| Forêt de Ultzama (13) ⚠️ | Ultzama › Baztan-Bidasoa | 3 770 |
| Forêt de Imotz (14) ⚠️ | Imotz › Comarca de Pamplona | 3 549 |
| Forêt de Garde (25) ⚠️ | Garde › Pirineo | 2 719 |
| Bois de Ochagavía / Otsagabia (12) ⚠️ | Ochagavía / Otsagabia › Pirineo | 2 581 |
| Forêt de Burgui / Burgi (22) ⚠️ | Burgui / Burgi › Pirineo | 2 541 |
| Forêt de Baztan (446) ⚠️ | Baztan › Baztan-Bidasoa | 1 898 |
| Forêt de Ezprogui (9) ⚠️ | Ezprogui › Comarca de Sangüesa | 1 891 |
| Forêt de Isaba / Izaba (32) ⚠️ | Isaba / Izaba › Pirineo | 1 883 |
| Forêt de Anue (2) ⚠️ | Anue › Comarca de Pamplona | 1 776 |
| Bois de Güesa / Gorza ⚠️ | Güesa / Gorza › Pirineo | 1 768 |
| Forêt de Anue (25) ⚠️ | Anue › Comarca de Pamplona | 1 727 |
| Forêt de Ergoiena (49) ⚠️ | Ergoiena › Sakana | 1 642 |
| Forêt de Monreal / Elo (17) ⚠️ | Monreal / Elo › Prepirineo | 1 592 |
| Forêt de Romanzado / Erromantzatua (19) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 1 579 |
| Forêt de Goizueta (125) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 417 |
| Forêt de Torralba del Río (7) ⚠️ | Torralba del Río › Tierra Estella | 1 347 |
| Bois de Larraun ⚠️ | Larraun › Larraun-Leitzaldea | 1 345 |
| Forêt de Larraun (21) ⚠️ | Larraun › Larraun-Leitzaldea | 1 315 |
| Forêt de Leitza (17) ⚠️ | Leitza › Larraun-Leitzaldea | 1 313 |
| Forêt de Esteribar (176) ⚠️ | Esteribar › Comarca de Pamplona | 1 307 |
| Forêt de Esteribar (2) ⚠️ | Esteribar › Comarca de Pamplona | 1 192 |
| Bois de Jaurrieta (2) ⚠️ | Jaurrieta › Pirineo | 1 142 |
| Forêt de Eratsun (25) ⚠️ | Eratsun › Baztan-Bidasoa | 1 127 |
| Forêt de Etxarri Aranatz (22) ⚠️ | Etxarri Aranatz › Sakana | 1 084 |
| Forêt de Basaburua (10) ⚠️ | Basaburua › Baztan-Bidasoa | 984 |
| Forêt de Olazti / Olazagutía (6) ⚠️ | Olazti / Olazagutía › Sakana | 931 |
| Forêt de Navascués / Nabaskoze (19) ⚠️ | Navascués / Nabaskoze › Pirineo | 919 |
| Forêt de Bertizarana (29) ⚠️ | Bertizarana › Baztan-Bidasoa | 889 |
| Forêt de Orbaizeta (25) ⚠️ | Orbaizeta › Pirineo | 849 |
| Forêt de Arce / Artzi (33) ⚠️ | Arce / Artzi › Prepirineo | 774 |
| Forêt de Basaburua (11) ⚠️ | Basaburua › Larraun-Leitzaldea | 767 |
| Forêt de Baztan (450) ⚠️ | Baztan › Baztan-Bidasoa | 763 |
| Forêt de Vidángoz / Bidankoze (3) ⚠️ | Vidángoz / Bidankoze › Pirineo | 750 |
| Forêt de Ochagavía / Otsagabia (32) ⚠️ | Ochagavía / Otsagabia › Pirineo | 735 |
| Forêt de Erro (42) ⚠️ | Erro › Pirineo | 723 |
| Forêt de Guesálaz / Gesalatz (12) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 694 |
| Forêt de Orbaizeta (24) ⚠️ | Orbaizeta › Pirineo | 687 |
| Forêt de Guesálaz / Gesalatz (11) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 685 |
| Forêt de Uharte Arakil (16) ⚠️ | Uharte Arakil › Sakana | 669 |
| Forêt de Uharte Arakil (3) ⚠️ | Uharte Arakil › Larraun-Leitzaldea | 661 |
| Forêt de Larraun (13) ⚠️ | Larraun › Larraun-Leitzaldea | 659 |
| Forêt de Baztan (445) ⚠️ | Baztan › Baztan-Bidasoa | 644 |
| Forêt de Larraun (12) ⚠️ | Larraun › Larraun-Leitzaldea | 617 |
| Forêt de Isaba / Izaba (6) ⚠️ | Isaba / Izaba › Pirineo | 605 |
| Saioako Oihana ⚠️ | Baztan › Baztan-Bidasoa | 599 |
| Forêt de Burgui / Burgi (9) ⚠️ | Burgui / Burgi › Pirineo | 580 |
| Forêt de Baztan (447) ⚠️ | Baztan › Baztan-Bidasoa | 554 |
| Forêt de Anue (26) ⚠️ | Anue › Comarca de Pamplona | 542 |
| Forêt de Urzainqui / Urzainki (2) ⚠️ | Urzainqui / Urzainki › Pirineo | 514 |
| Forêt de Imotz (16) ⚠️ | Imotz › Larraun-Leitzaldea | 512 |
| Forêt de Larraun (23) ⚠️ | Larraun › Larraun-Leitzaldea | 481 |
| Forêt de Larraun (25) ⚠️ | Larraun › Larraun-Leitzaldea | 480 |
| Forêt de Larraun (22) ⚠️ | Larraun › Larraun-Leitzaldea | 479 |
| Forêt de Larraun (24) ⚠️ | Larraun › Larraun-Leitzaldea | 476 |
| Araneko zubia ⚠️ | Basaburua › Larraun-Leitzaldea | 475 |
| Forêt de Arbizu (15) ⚠️ | Arbizu › Sakana | 473 |
| Forêt de Orreaga / Roncesvalles (4) ⚠️ | Orreaga / Roncesvalles › Pirineo | 469 |
| Forêt de Lapoblación (4) ⚠️ | Lapoblación › Tierra Estella | 464 |
| Forêt de Javier (33) ⚠️ | Javier › Comarca de Sangüesa | 455 |
| Forêt de Anue (27) ⚠️ | Anue › Comarca de Pamplona | 452 |
| Forêt de Valle de Ollo / Ollaran (2) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 434 |
| Forêt de Puente la Reina / Gares (6) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 426 |
| Forêt de Baztan (448) ⚠️ | Baztan › Baztan-Bidasoa | 423 |
| Forêt de Basaburua (12) ⚠️ | Basaburua › Larraun-Leitzaldea | 420 |
| Forêt de Leoz / Leotz (18) ⚠️ | Leoz / Leotz › Zona Media | 419 |
| Forêt de Basaburua (2) ⚠️ | Basaburua › Larraun-Leitzaldea | 416 |
| Forêt de Ochagavía / Otsagabia (33) ⚠️ | Ochagavía / Otsagabia › Pirineo | 415 |
| Forêt de Oláibar (40) ⚠️ | Oláibar › Comarca de Pamplona | 412 |
| Forêt de Lesaka (83) ⚠️ | Lesaka › Baztan-Bidasoa | 403 |
| Forêt de Javier (6) ⚠️ | Javier › Comarca de Sangüesa | 398 |
| Forêt de Val de Goñi / Goñerri (3) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 394 |
| Forêt de Arce / Artzi (12) ⚠️ | Arce / Artzi › Prepirineo | 384 |
| Forêt de Puente la Reina / Gares (5) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 380 |
| Forêt de Arbizu ⚠️ | Arbizu › Sakana | 366 |
| Forêt de Castillonuevo / Gazteluberri (9) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 365 |
| Forêt de Iturmendi (7) ⚠️ | Iturmendi › Sakana | 363 |
| Forêt de Unciti (4) ⚠️ | Unciti › Prepirineo | 357 |
| Forêt de Cendea de Olza / Oltza Zendea ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 354 |
| Forêt de Anue ⚠️ | Anue › Comarca de Pamplona | 354 |
| Forêt de Araitz (12) ⚠️ | Araitz › Larraun-Leitzaldea | 340 |
| Forêt de Bardenas Reales (18) ⚠️ | Bardenas Reales › Ribera | 336 |
| Forêt de Etxarri Aranatz (3) ⚠️ | Etxarri Aranatz › Sakana | 335 |
| Forêt de Imotz ⚠️ | Imotz › Larraun-Leitzaldea | 325 |
| Forêt de Mendaza (15) ⚠️ | Mendaza › Tierra Estella | 324 |
| Forêt de Arantza (55) ⚠️ | Arantza › Baztan-Bidasoa | 324 |
| Forêt de Isaba / Izaba (12) ⚠️ | Isaba / Izaba › Pirineo | 319 |
| Forêt de Imotz (15) ⚠️ | Imotz › Larraun-Leitzaldea | 317 |
| Bois de Lezaun (2) ⚠️ | Lezaun › Tierra Estella | 309 |
| Forêt de Erro (23) ⚠️ | Erro › Pirineo | 297 |
| Forêt de Lakuntza (11) ⚠️ | Arruazu › Sakana | 297 |
| Forêt de Ayegui / Aiegi ⚠️ | Ayegui / Aiegi › Tierra Estella | 296 |
| Forêt de Lakuntza (10) ⚠️ | Lakuntza › Sakana | 295 |
| Forêt de Isaba / Izaba (4) ⚠️ | Isaba / Izaba › Pirineo | 293 |
| Bois de Cirauqui / Zirauki (7) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 291 |
| Forêt de Ochagavía / Otsagabia (36) ⚠️ | Ochagavía / Otsagabia › Pirineo | 287 |
| Forêt de Romanzado / Erromantzatua (4) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 286 |
| Bois de San Martín de Unx (3) ⚠️ | San Martín de Unx › Zona Media | 281 |
| Forêt de Erro (17) ⚠️ | Erro › Prepirineo | 278 |
| Forêt de Ochagavía / Otsagabia (19) ⚠️ | Ochagavía / Otsagabia › Pirineo | 276 |
| Forêt de Arakil (57) ⚠️ | Arakil › Sakana | 271 |
| Forêt de Luzaide / Valcarlos (42) ⚠️ | Luzaide / Valcarlos › Pirineo | 269 |
| Forêt de Guesálaz / Gesalatz (5) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 265 |
| Forêt de Tudela (5) ⚠️ | Tudela › Ribera | 264 |
| Forêt de Arce / Artzi (31) ⚠️ | Arce / Artzi › Prepirineo | 264 |
| Forêt de Romanzado / Erromantzatua (18) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 262 |
| Forêt de Tudela (9) ⚠️ | Tudela › Ribera | 259 |
| Forêt de Ultzama (14) ⚠️ | Ultzama › Comarca de Pamplona | 257 |
| Forêt de Altsasu / Alsasua (40) ⚠️ | Altsasu / Alsasua › Sakana | 254 |
| Forêt de Lónguida / Longida (4) ⚠️ | Lónguida / Longida › Prepirineo | 242 |
| Forêt de Orbaizeta (26) ⚠️ | Orbaizeta › Pirineo | 242 |
| Bois de Guesálaz / Gesalatz (22) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 241 |
| Bois de Guesálaz / Gesalatz (4) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 237 |
| Forêt de Fitero (16) ⚠️ | Fitero › Ribera | 233 |
| Forêt de Urraúl Alto (6) ⚠️ | Urraúl Alto › Prepirineo | 230 |
| Bois de Gallués / Galoze ⚠️ | Gallués / Galoze › Pirineo | 228 |
| Forêt de Valle de Egüés / Eguesibar (3) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 227 |
| Bois de Baztan (26) ⚠️ | Baztan › Baztan-Bidasoa | 224 |
| Forêt de Araitz (26) ⚠️ | Araitz › Larraun-Leitzaldea | 217 |
| Forêt de Goizueta (8) ⚠️ | Goizueta › Larraun-Leitzaldea | 211 |
| Forêt de Arakil (3) ⚠️ | Arakil › Sakana | 211 |
| Forêt de Goizueta (128) ⚠️ | Goizueta › Baztan-Bidasoa | 210 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (70) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 209 |
| Forêt de Romanzado / Erromantzatua (2) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 208 |
| Forêt de Zubieta (38) ⚠️ | Zubieta › Baztan-Bidasoa | 207 |
| Forêt de Uztárroz / Uztarroze (6) ⚠️ | Uztárroz / Uztarroze › Pirineo | 206 |
| Bois de Oteiza (5) ⚠️ | Oteiza › Tierra Estella | 206 |
| Forêt de Olóriz / Oloritz (5) ⚠️ | Olóriz / Oloritz › Zona Media | 205 |
| Forêt de Guirguillano ⚠️ | Guirguillano › Valdizarbe-Novenera | 203 |
| Forêt de Villamayor de Monjardín ⚠️ | Villamayor de Monjardín › Tierra Estella | 203 |
| Bois de Unzué / Untzue (5) ⚠️ | Unzué / Untzue › Zona Media | 203 |
| Forêt de Cabredo (4) ⚠️ | Cabredo › Tierra Estella | 202 |
| Forêt de Arce / Artzi (2) ⚠️ | Arce / Artzi › Prepirineo | 201 |
| Forêt de Cizur ⚠️ | Cizur › Comarca de Pamplona | 200 |
| Forêt de Romanzado / Erromantzatua (5) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 200 |
| Forêt de Iza / Itza (74) ⚠️ | Iza / Itza › Comarca de Pamplona | 199 |
| Forêt de Valle de Egüés / Eguesibar (97) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 198 |
| Forêt de Aranguren (22) ⚠️ | Aranguren › Comarca de Pamplona | 198 |
| Forêt de Bardenas Reales (31) ⚠️ | Bardenas Reales › Ribera | 197 |
| Forêt de Larraun (4) ⚠️ | Larraun › Larraun-Leitzaldea | 197 |
| Forêt de Valle de Ollo / Ollaran (3) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 196 |
| Forêt de Larraun (20) ⚠️ | Larraun › Larraun-Leitzaldea | 196 |
| Forêt de Igantzi (42) ⚠️ | Igantzi › Baztan-Bidasoa | 195 |
| Forêt de Urdiain (2) ⚠️ | Urdiain › Sakana | 194 |
| Forêt de Esteribar (177) ⚠️ | Esteribar › Comarca de Pamplona | 191 |
| Forêt de Ibargoiti (9) ⚠️ | Ibargoiti › Prepirineo | 190 |
| Forêt de Ochagavía / Otsagabia (35) ⚠️ | Ochagavía / Otsagabia › Pirineo | 190 |
| Forêt de Oláibar (39) ⚠️ | Oláibar › Comarca de Pamplona | 189 |
| Forêt de Carcastillo (3) ⚠️ | Carcastillo › Zona Media | 187 |
| Bois de Cáseda (14) ⚠️ | Cáseda › Comarca de Sangüesa | 187 |
| Forêt de Aralar mendia (2) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 187 |
| Forêt de Etxalar (98) ⚠️ | Etxalar › Baztan-Bidasoa | 187 |
| Bois de Navascués / Nabaskoze (2) ⚠️ | Navascués / Nabaskoze › Pirineo | 185 |
| Bois de Leoz / Leotz (6) ⚠️ | Leoz / Leotz › Zona Media | 185 |
| Forêt de Úcar (2) ⚠️ | Úcar › Valdizarbe-Novenera | 184 |
| Forêt de Esteribar (178) ⚠️ | Esteribar › Comarca de Pamplona | 184 |
| Forêt de Erro (20) ⚠️ | Erro › Pirineo | 182 |
| Forêt de Basaburua (9) ⚠️ | Basaburua › Larraun-Leitzaldea | 178 |
| Forêt de Izagaondoa (5) ⚠️ | Izagaondoa › Prepirineo | 177 |
| Forêt de Lónguida / Longida (7) ⚠️ | Lónguida / Longida › Prepirineo | 175 |
| Forêt de Araitz (10) ⚠️ | Araitz › Larraun-Leitzaldea | 175 |
| Forêt de Ezkurra (51) ⚠️ | Ezkurra › Baztan-Bidasoa | 173 |
| Forêt de Arantza (57) ⚠️ | Arantza › Baztan-Bidasoa | 172 |
| Forêt de Ibargoiti (4) ⚠️ | Ibargoiti › Prepirineo | 170 |
| Forêt de Altsasu / Alsasua (4) ⚠️ | Altsasu / Alsasua › Sakana | 170 |
| Forêt de Baztan (457) ⚠️ | Baztan › Baztan-Bidasoa | 170 |
| Bois de Guesálaz / Gesalatz (28) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 169 |
| Bois de Aras ⚠️ | Aras › Tierra Estella | 169 |
| Forêt de San Martín de Unx ⚠️ | San Martín de Unx › Zona Media | 168 |
| Forêt de Esteribar (12) ⚠️ | Esteribar › Comarca de Pamplona | 168 |
| Forêt de Olite / Erriberri ⚠️ | Olite / Erriberri › Zona Media | 168 |
| Forêt de Berrioplano / Berriobeiti (2) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 159 |
| Forêt de Lekunberri ⚠️ | Lekunberri › Larraun-Leitzaldea | 159 |
| Bois de Puente la Reina / Gares ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 158 |
| Bois de Ujué / Uxue (13) ⚠️ | Ujué / Uxue › Zona Media | 152 |
| Bois de Ujué / Uxue (45) ⚠️ | Ujué / Uxue › Zona Media | 152 |
| Forêt de Esteribar (19) ⚠️ | Esteribar › Comarca de Pamplona | 151 |
| Forêt de Araitz (11) ⚠️ | Araitz › Larraun-Leitzaldea | 151 |
| Forêt de Arce / Artzi (36) ⚠️ | Arce / Artzi › Prepirineo | 151 |
| Forêt de Ochagavía / Otsagabia (15) ⚠️ | Ochagavía / Otsagabia › Pirineo | 149 |
| Forêt de Leitza (9) ⚠️ | Leitza › Larraun-Leitzaldea | 148 |
| Bois de Ujué / Uxue (44) ⚠️ | Ujué / Uxue › Zona Media | 148 |
| Forêt de Orbaizeta (27) ⚠️ | Orbaizeta › Pirineo | 147 |
| Forêt de Baztan (460) ⚠️ | Baztan › Baztan-Bidasoa | 147 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 145 |
| Forêt de Arbizu (16) ⚠️ | Arbizu › Sakana | 144 |
| Forêt de Isaba / Izaba (2) ⚠️ | Isaba / Izaba › Pirineo | 143 |
| Forêt de Cáseda (5) ⚠️ | Cáseda › Comarca de Sangüesa | 140 |
| Forêt de Valle de Yerri / Deierri (9) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 140 |
| Bois de Dicastillo (10) ⚠️ | Dicastillo › Tierra Estella | 140 |
| Forêt de Tafalla (4) ⚠️ | Tafalla › Zona Media | 139 |
| Bois de Bargota (2) ⚠️ | Bargota › Tierra Estella | 139 |
| Forêt de Etxalar (86) ⚠️ | Etxalar › Baztan-Bidasoa | 139 |
| Bois de Guirguillano (2) ⚠️ | Guirguillano › Valdizarbe-Novenera | 138 |
| Forêt de Larraun (19) ⚠️ | Larraun › Larraun-Leitzaldea | 138 |
| Forêt de Arano (6) ⚠️ | Arano › Larraun-Leitzaldea | 137 |
| Forêt de Iza / Itza (5) ⚠️ | Iza / Itza › Comarca de Pamplona | 137 |
| Forêt de Arantza (47) ⚠️ | Arantza › Baztan-Bidasoa | 137 |
| Forêt de Gallipienzo / Galipentzu (2) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 136 |
| Forêt de Romanzado / Erromantzatua ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 135 |
| Forêt de Isaba / Izaba (5) ⚠️ | Isaba / Izaba › Pirineo | 134 |
| Forêt de Navascués / Nabaskoze (13) ⚠️ | Navascués / Nabaskoze › Pirineo | 132 |
| Forêt de Andia mendia ⚠️ | Andia mendia › Sakana | 132 |
| Bois de Ujué / Uxue ⚠️ | Ujué / Uxue › Zona Media | 132 |
| Forêt de Fitero (63) ⚠️ | Fitero › Ribera | 132 |
| Forêt de Guirguillano (3) ⚠️ | Guirguillano › Valdizarbe-Novenera | 131 |
| Forêt de Gallipienzo / Galipentzu (4) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 131 |
| Forêt de Leoz / Leotz (6) ⚠️ | Leoz / Leotz › Zona Media | 130 |
| Forêt de Saldias ⚠️ | Saldias › Baztan-Bidasoa | 130 |
| Forêt de Navascués / Nabaskoze (17) ⚠️ | Navascués / Nabaskoze › Pirineo | 130 |
| Forêt de Esteribar (6) ⚠️ | Esteribar › Comarca de Pamplona | 129 |
| Forêt de Lapoblación (3) ⚠️ | Lapoblación › Tierra Estella | 128 |
| Bois de Gallipienzo / Galipentzu (18) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 128 |
| Bois de Olejua ⚠️ | Olejua › Tierra Estella | 128 |
| Forêt de Etxalar (2) | Etxalar › Baztan-Bidasoa | 124 |
| Bois de Petilla de Aragón | Petilla de Aragón › Comarca de Sangüesa | 124 |
| Bois de Aguilar de Codés | Aguilar de Codés › Tierra Estella | 124 |
| Forêt de Esteribar (13) | Esteribar › Comarca de Pamplona | 122 |
| Forêt de Isaba / Izaba (3) | Isaba / Izaba › Pirineo | 121 |
| Forêt de Navascués / Nabaskoze (7) | Navascués / Nabaskoze › Pirineo | 121 |
| Forêt de Baztan (493) | Baztan › Baztan-Bidasoa | 121 |
| Bois de Navascués / Nabaskoze | Navascués / Nabaskoze › Pirineo | 120 |
| Bois de Eslava | Eslava › Comarca de Sangüesa | 120 |
| Bois de Améscoa Baja | Améscoa Baja › Tierra Estella | 120 |
| Forêt de Caparroso (9) | Caparroso › Zona Media | 119 |
| Forêt de Ituren (40) | Ituren › Baztan-Bidasoa | 119 |
| Bois de Arano (7) | Arano › Larraun-Leitzaldea | 118 |
| Forêt de Igantzi (47) | Igantzi › Baztan-Bidasoa | 118 |
| Bois de Cárcar (2) | Cárcar › Tierra Estella | 116 |
| Forêt de Metauten | Metauten › Tierra Estella | 115 |
| Forêt de Isaba / Izaba (57) | Isaba / Izaba › Pirineo | 115 |
| Forêt de Urdiain | Urdiain › Sakana | 114 |
| Forêt de Ujué / Uxue | Ujué / Uxue › Zona Media | 113 |
| Bois de Falces (6) | Falces › Ribera Alta | 112 |
| Bois de Valle de Ollo / Ollaran (8) | Valle de Ollo / Ollaran › Comarca de Pamplona | 111 |
| Bois de Ochagavía / Otsagabia | Ochagavía / Otsagabia › Pirineo | 110 |
| Forêt de Navascués / Nabaskoze (9) | Navascués / Nabaskoze › Pirineo | 110 |
| Forêt de Leoz / Leotz (12) | Leoz / Leotz › Zona Media | 109 |
| Forêt de Villafranca (7) | Villafranca › Ribera Alta | 108 |
| Bois de Peralta / Azkoien (4) | Peralta / Azkoien › Ribera Alta | 108 |
| Forêt de Funes | Funes › Ribera Alta | 106 |
| Bois de Aibar / Oibar (5) | Aibar / Oibar › Comarca de Sangüesa | 106 |
| Forêt de Cáseda (3) | Cáseda › Comarca de Sangüesa | 105 |
| Bois de Valle de Ollo / Ollaran (5) | Valle de Ollo / Ollaran › Comarca de Pamplona | 105 |
| Forêt de Cadreita (16) | Cadreita › Ribera | 105 |
| Forêt de Lesaka (111) | Lesaka › Baztan-Bidasoa | 104 |
| Forêt de Carcastillo (2) | Carcastillo › Zona Media | 103 |
| Forêt de Tudela (10) | Tudela › Ribera | 103 |
| Bois de Legarda (2) | Legarda › Valdizarbe-Novenera | 103 |
| Forêt de Esteribar (175) | Esteribar › Comarca de Pamplona | 103 |
| Bois de Estella-Lizarra (2) | Estella-Lizarra › Tierra Estella | 102 |
| Bois de Larraun (7) | Larraun › Larraun-Leitzaldea | 102 |
| Forêt de Leoz / Leotz (8) | Leoz / Leotz › Zona Media | 101 |
| Bois de Etayo (3) | Etayo › Tierra Estella | 101 |
| Bois de Izalzu / Itzaltzu | Izalzu / Itzaltzu › Pirineo | 100 |
| Forêt de Arguedas | Arguedas › Ribera | 99 |
| Forêt de Falces (7) | Falces › Ribera Alta | 99 |
| Forêt de Basaburua (4) | Basaburua › Larraun-Leitzaldea | 99 |
| Forêt de Bera (85) | Bera › Baztan-Bidasoa | 98 |
| Forêt de Baztan (490) | Baztan › Baztan-Bidasoa | 98 |
| Forêt de Lumbier (7) | Lumbier › Comarca de Sangüesa | 97 |
| Bois de Oiz | Oiz › Baztan-Bidasoa | 97 |
| Forêt de Sangüesa / Zangoza (4) | Sangüesa / Zangoza › Comarca de Sangüesa | 96 |
| Forêt de Aibar / Oibar (8) | Aibar / Oibar › Comarca de Sangüesa | 96 |
| Bois de Cárcar (7) | Cárcar › Tierra Estella | 96 |
| Forêt de Los Arcos (2) | Los Arcos › Tierra Estella | 94 |
| Forêt de Yesa (7) | Yesa › Comarca de Sangüesa | 94 |
| Forêt de Liédena (15) | Liédena › Comarca de Sangüesa | 94 |
| Bois de Arce / Artzi | Arce / Artzi › Prepirineo | 93 |
| Bois de Unzué / Untzue (6) | Unzué / Untzue › Zona Media | 93 |
| Bois de Valle de Yerri / Deierri (2) | Valle de Yerri / Deierri › Tierra Estella | 93 |
| Forêt de Lesaka (82) | Lesaka › Baztan-Bidasoa | 93 |
| Forêt de Lesaka (94) | Lesaka › Baztan-Bidasoa | 93 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (3) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 92 |
| Forêt de Gallués / Galoze (4) | Gallués / Galoze › Pirineo | 92 |
| Forêt de Leoz / Leotz (11) | Leoz / Leotz › Zona Media | 92 |
| Forêt de Arce / Artzi (11) | Arce / Artzi › Prepirineo | 91 |
| Forêt de Abaurrepea / Abaurrea Baja | Abaurrepea / Abaurrea Baja › Pirineo | 91 |
| Forêt de Lesaka (91) | Lesaka › Baztan-Bidasoa | 91 |
| Bois de Baztan (97) | Baztan › Baztan-Bidasoa | 90 |
| Forêt de Aranguren | Aranguren › Comarca de Pamplona | 89 |
| Forêt de Leoz / Leotz (17) | Leoz / Leotz › Zona Media | 89 |
| Forêt de Urraúl Bajo (10) | Urraúl Bajo › Prepirineo | 88 |
| Forêt de Tudela (32) | Tudela › Ribera | 88 |
| Bois de Basaburua (16) | Basaburua › Larraun-Leitzaldea | 88 |
| Bois de Dicastillo (2) | Dicastillo › Tierra Estella | 88 |
| Forêt de Arakil (58) | Arakil › Sakana | 88 |
| Forêt de Urraúl Bajo (5) | Urraúl Bajo › Prepirineo | 87 |
| Forêt de Ibargoiti (8) | Urraúl Bajo › Prepirineo | 87 |
| Bois de Caparroso (10) | Caparroso › Zona Media | 87 |
| Bois de Baztan (27) | Baztan › Baztan-Bidasoa | 87 |
| Bois de Bargota | Bargota › Tierra Estella | 87 |
| Forêt de Etxalar (87) | Etxalar › Baztan-Bidasoa | 87 |
| Forêt de Ochagavía / Otsagabia (34) | Ochagavía / Otsagabia › Pirineo | 86 |
| Forêt de Javier | Javier › Comarca de Sangüesa | 85 |
| Bois de Baztan (90) | Baztan › Baztan-Bidasoa | 85 |
| Bois de Ancín / Antzin (2) | Ancín / Antzin › Tierra Estella | 85 |
| Bois de Garde | Garde › Pirineo | 84 |
| Bois de Zubieta (3) | Zubieta › Baztan-Bidasoa | 84 |
| Forêt de Sunbilla (50) | Sunbilla › Baztan-Bidasoa | 84 |
| Forêt de Aibar / Oibar (4) | Aibar / Oibar › Comarca de Sangüesa | 83 |
| Forêt de Urzainqui / Urzainki | Urzainqui / Urzainki › Pirineo | 83 |
| Bois de Caparroso (2) | Caparroso › Zona Media | 83 |
| Forêt de Galar (4) | Galar › Comarca de Pamplona | 82 |
| Forêt de Etayo (2) | Etayo › Tierra Estella | 82 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (69) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 82 |
| Bois de Doneztebe / Santesteban (4) | Doneztebe / Santesteban › Baztan-Bidasoa | 82 |
| Bois de Azuelo (8) | Azuelo › Tierra Estella | 82 |
| Forêt de Isaba / Izaba (39) | Isaba / Izaba › Pirineo | 81 |
| Bois de Gallipienzo / Galipentzu (10) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 81 |
| Forêt de Lesaka (104) | Lesaka › Baztan-Bidasoa | 81 |
| Forêt de Lerín (11) | Lerín › Tierra Estella | 81 |
| Forêt de Javier (8) | Javier › Comarca de Sangüesa | 80 |
| Bois de Baztan (106) | Baztan › Baztan-Bidasoa | 80 |
| Forêt de Lezaun | Lezaun › Tierra Estella | 79 |
| Forêt de Arce / Artzi (6) | Arce / Artzi › Prepirineo | 79 |
| Bois de Pitillas (5) | Pitillas › Zona Media | 79 |
| Forêt de Ezcabarte (5) | Ezcabarte › Comarca de Pamplona | 78 |
| Forêt de Burgui / Burgi (5) | Burgui / Burgi › Pirineo | 78 |
| Forêt de Ujué / Uxue (6) | Ujué / Uxue › Zona Media | 78 |
| Forêt de Bera (48) | Bera › Baztan-Bidasoa | 78 |
| Bois de Arróniz (2) | Arróniz › Tierra Estella | 78 |
| Forêt de Igantzi (48) | Igantzi › Baztan-Bidasoa | 78 |
| Forêt de Esteribar (17) | Esteribar › Comarca de Pamplona | 77 |
| Forêt de Ezcabarte (8) | Ezcabarte › Comarca de Pamplona | 77 |
| Bois de Caparroso (11) | Caparroso › Zona Media | 77 |
| Forêt de Leoz / Leotz (2) | Leoz / Leotz › Zona Media | 76 |
| Forêt de Arano (4) | Arano › Larraun-Leitzaldea | 76 |
| Forêt de Esteribar (169) | Esteribar › Comarca de Pamplona | 76 |
| Bois de Olóriz / Oloritz (13) | Olóriz / Oloritz › Zona Media | 76 |
| Bois de Leitza (3) | Leitza › Larraun-Leitzaldea | 76 |
| Forêt de Erro (7) | Erro › Pirineo | 75 |
| Forêt de Esteribar (11) | Esteribar › Comarca de Pamplona | 75 |
| Forêt de Romanzado / Erromantzatua (3) | Romanzado / Erromantzatua › Comarca de Sangüesa | 75 |
| Forêt de Arce / Artzi (13) | Arce / Artzi › Prepirineo | 75 |
| Forêt de Erro (13) | Erro › Pirineo | 74 |
| Forêt de Baztan (113) | Baztan › Baztan-Bidasoa | 74 |
| Bois de Sada (2) | Sada › Comarca de Sangüesa | 74 |
| Bois de Baztan (34) | Baztan › Baztan-Bidasoa | 74 |
| Forêt de Gallipienzo / Galipentzu | Gallipienzo / Galipentzu › Comarca de Sangüesa | 73 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (4) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 73 |
| Forêt de Güesa / Gorza (3) | Güesa / Gorza › Pirineo | 73 |
| Forêt de Araitz (4) | Araitz › Larraun-Leitzaldea | 73 |
| Bois de Urraúl Bajo | Urraúl Bajo › Prepirineo | 73 |
| Bois de Cáseda (9) | Cáseda › Comarca de Sangüesa | 73 |
| Bois de Baztan (102) | Baztan › Baztan-Bidasoa | 73 |
| Bois de Basaburua (14) | Basaburua › Larraun-Leitzaldea | 73 |
| Forêt de Baztan (459) | Baztan › Baztan-Bidasoa | 73 |
| Forêt de Larraun (2) | Larraun › Larraun-Leitzaldea | 72 |
| Bois de Jaurrieta | Jaurrieta › Pirineo | 72 |
| Bois de Ujué / Uxue (4) | Ujué / Uxue › Zona Media | 72 |
| Bois de Baztan (77) | Baztan › Baztan-Bidasoa | 72 |
| Pinar de Rada | Murillo el Cuende › Zona Media | 71 |
| Forêt de Ezprogui | Ezprogui › Comarca de Sangüesa | 71 |
| Forêt de Lezaun (2) | Lezaun › Tierra Estella | 71 |
| Bois de Val de Goñi / Goñerri (11) | Val de Goñi / Goñerri › Comarca de Pamplona | 71 |
| Forêt de Goizueta (2) | Goizueta › Larraun-Leitzaldea | 70 |
| Bois de Lerín (27) | Lerín › Tierra Estella | 70 |
| Forêt de Baztan (469) | Baztan › Baztan-Bidasoa | 70 |
| Forêt de Arellano | Arellano › Tierra Estella | 69 |
| Bois de Izagaondoa (2) | Izagaondoa › Prepirineo | 69 |
| Bois de Ujué / Uxue (14) | Ujué / Uxue › Zona Media | 69 |
| Bois de Caparroso (5) | Caparroso › Zona Media | 69 |
| Bois de Améscoa Baja (3) | Améscoa Baja › Tierra Estella | 69 |
| Forêt de Castillonuevo / Gazteluberri (6) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 68 |
| Forêt de Garde (2) | Garde › Pirineo | 68 |
| Forêt de Lesaka (106) | Lesaka › Baztan-Bidasoa | 68 |
| Forêt de Peralta / Azkoien (2) | Peralta / Azkoien › Ribera Alta | 67 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (2) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 67 |
| Forêt de Uharte Arakil (5) | Uharte Arakil › Sakana | 67 |
| Bois de Mélida (2) | Mélida › Zona Media | 67 |
| Bois de Guesálaz / Gesalatz (24) | Salinas de Oro / Jaitz › Tierra Estella | 67 |
| Bois de Estella-Lizarra (6) | Estella-Lizarra › Tierra Estella | 67 |
| Forêt de Unciti | Unciti › Prepirineo | 66 |
| Forêt de Gallués / Galoze (2) | Gallués / Galoze › Pirineo | 66 |
| Forêt de Santacara | Santacara › Zona Media | 66 |
| Forêt de Bardenas Reales (29) | Bardenas Reales › Zona Media | 66 |
| Bois de Navascués / Nabaskoze (3) | Navascués / Nabaskoze › Pirineo | 66 |
| Bois de Olóriz / Oloritz (23) | Olóriz / Oloritz › Zona Media | 66 |
| Bois de Urbasa mendia (8) | Urbasa mendia › Sakana | 66 |
| Forêt de Lónguida / Longida | Lónguida / Longida › Prepirineo | 65 |
| Forêt de Güesa / Gorza | Güesa / Gorza › Pirineo | 65 |
| Forêt de Esteribar (165) | Esteribar › Comarca de Pamplona | 65 |
| Forêt de Aribe | Aribe › Pirineo | 65 |
| Forêt de Baztan (465) | Baztan › Baztan-Bidasoa | 65 |
| Forêt de Arce / Artzi (35) | Arce / Artzi › Prepirineo | 65 |
| Forêt de Isaba / Izaba (33) | Isaba / Izaba › Pirineo | 64 |
| Forêt de Ezcabarte (4) | Ezcabarte › Comarca de Pamplona | 64 |
| Forêt de Erro (14) | Erro › Pirineo | 64 |
| Forêt de Erro (34) | Erro › Pirineo | 64 |
| Bois de Urraúl Bajo (8) | Urraúl Bajo › Prepirineo | 64 |
| Bois de Ezprogui (3) | Ezprogui › Comarca de Sangüesa | 64 |
| Bois de Ujué / Uxue (23) | Ujué / Uxue › Zona Media | 64 |
| Forêt de Juslapeña / Txulapain | Juslapeña / Txulapain › Comarca de Pamplona | 63 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (8) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 63 |
| Forêt de Valtierra (13) | Valtierra › Ribera | 63 |
| Forêt de Fitero (6) | Fitero › Ribera | 63 |
| Bois de Petilla de Aragón (2) | Petilla de Aragón › Comarca de Sangüesa | 62 |
| Forêt de Bera (82) | Bera › Baztan-Bidasoa | 62 |
| Forêt de Orbaizeta | Orbaizeta › Pirineo | 61 |
| Forêt de Petilla de Aragón (4) | Petilla de Aragón › Comarca de Sangüesa | 61 |
| Forêt de Ezprogui (4) | Ezprogui › Comarca de Sangüesa | 61 |
| Forêt de Lesaka (13) | Lesaka › Baztan-Bidasoa | 61 |
| Bois de Ujué / Uxue (29) | Ujué / Uxue › Zona Media | 61 |
| Forêt de Navascués / Nabaskoze (3) | Navascués / Nabaskoze › Pirineo | 60 |
| Forêt de Javier (9) | Javier › Comarca de Sangüesa | 60 |
| Forêt de Arakil (53) | Arakil › Sakana | 60 |
| Bois de Gallipienzo / Galipentzu (5) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 60 |
| Bois de Larraga | Larraga › Valdizarbe-Novenera | 60 |
| Bois de Puente la Reina / Gares (11) | Puente la Reina / Gares › Valdizarbe-Novenera | 60 |
| Forêt de Valtierra (32) | Valtierra › Ribera | 60 |
| Bois de Leoz / Leotz (17) | Leoz / Leotz › Zona Media | 60 |
| Forêt de Val de Goñi / Goñerri | Val de Goñi / Goñerri › Comarca de Pamplona | 59 |
| Forêt de Oláibar | Oláibar › Comarca de Pamplona | 59 |
| Forêt de Marcilla (2) | Marcilla › Ribera Alta | 59 |
| Forêt de Ergoiena (2) | Ergoiena › Sakana | 59 |
| Forêt de Carcastillo (5) | Carcastillo › Zona Media | 59 |
| Forêt de Javier (7) | Javier › Comarca de Sangüesa | 59 |
| Forêt de Gallués / Galoze (6) | Gallués / Galoze › Pirineo | 59 |
| Forêt de Lumbier (15) | Lumbier › Comarca de Sangüesa | 59 |
| Forêt de Cendea de Olza / Oltza Zendea (3) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 58 |
| Bois de Aras (2) | Aras › Tierra Estella | 58 |
| Bois de Arróniz (3) | Arróniz › Tierra Estella | 58 |
| Forêt de Valtierra (21) | Valtierra › Ribera | 58 |
| Forêt de Olóriz / Oloritz (2) | Olóriz / Oloritz › Zona Media | 57 |
| Forêt de Ezcabarte (6) | Ezcabarte › Comarca de Pamplona | 57 |
| Forêt de Galar (5) | Galar › Comarca de Pamplona | 57 |
| Bois de Baztan (50) | Baztan › Baztan-Bidasoa | 57 |
| Bois de Leitza (9) | Leitza › Larraun-Leitzaldea | 57 |
| Bois de Estella-Lizarra (4) | Estella-Lizarra › Tierra Estella | 57 |
| Bois de Azuelo (6) | Azuelo › Tierra Estella | 57 |
| Bois de San Adrián (8) | Azagra › Ribera Alta | 57 |
| Forêt de Arantza (50) | Arantza › Baztan-Bidasoa | 57 |
| Bois de Los Arcos (5) | Los Arcos › Tierra Estella | 56 |
| Forêt de Ochagavía / Otsagabia (4) | Ochagavía / Otsagabia › Pirineo | 55 |
| Forêt de Ablitas | Ablitas › Ribera | 55 |
| Forêt de Fitero (3) | Fitero › Ribera | 55 |
| Forêt de Ezcabarte (3) | Ezcabarte › Comarca de Pamplona | 55 |
| Forêt de Lumbier (5) | Lumbier › Comarca de Sangüesa | 55 |
| Forêt de Burgui / Burgi (3) | Burgui / Burgi › Pirineo | 55 |
| Forêt de Aranguren (3) | Aranguren › Comarca de Pamplona | 55 |
| Bois de Petilla de Aragón (3) | Petilla de Aragón › Comarca de Sangüesa | 55 |
| Bois de Ujué / Uxue (30) | Ujué / Uxue › Zona Media | 55 |
| Forêt de Valtierra (6) | Valtierra › Ribera | 54 |
| Forêt de Murillo el Cuende (3) | Murillo el Cuende › Zona Media | 54 |
| Forêt de Ibargoiti (10) | Ibargoiti › Prepirineo | 54 |
| Forêt de Zubieta | Zubieta › Baztan-Bidasoa | 54 |
| Bois de Vidángoz / Bidankoze (2) | Vidángoz / Bidankoze › Pirineo | 54 |
| Bois de Peralta / Azkoien (12) | Peralta / Azkoien › Ribera Alta | 54 |
| Forêt de Leoz / Leotz (14) | Leoz / Leotz › Zona Media | 53 |
| Forêt de Betelu | Betelu › Larraun-Leitzaldea | 53 |
| Forêt de Roncal / Erronkari (3) | Roncal / Erronkari › Pirineo | 53 |
| Forêt de Zubieta (41) | Zubieta › Baztan-Bidasoa | 53 |
| Forêt de Arce / Artzi (34) | Arce / Artzi › Prepirineo | 53 |
| Forêt de Urraúl Alto | Urraúl Alto › Prepirineo | 52 |
| Forêt de Berrioplano / Berriobeiti | Berrioplano / Berriobeiti › Comarca de Pamplona | 52 |
| Forêt de Arguedas (2) | Arguedas › Ribera | 52 |
| Forêt de Luzaide / Valcarlos (9) | Luzaide / Valcarlos › Pirineo | 52 |
| Forêt de Isaba / Izaba (60) | Isaba / Izaba › Pirineo | 52 |
| Bois de Andia mendia (2) | Andia mendia › Sakana | 52 |
| Bois de Cirauqui / Zirauki (4) | Cirauqui / Zirauki › Valdizarbe-Novenera | 52 |
| Bois de Allín / Allin (8) | Allín / Allin › Tierra Estella | 52 |
| Forêt de Bera (91) | Bera › Baztan-Bidasoa | 52 |
| Forêt de Lesaka (112) | Lesaka › Baztan-Bidasoa | 52 |
| Forêt de Arakil | Arakil › Sakana | 51 |
| Forêt de Cárcar (2) | Cárcar › Tierra Estella | 51 |
| Forêt de Galar (3) | Galar › Comarca de Pamplona | 51 |
| Forêt de Sangüesa / Zangoza (15) | Sangüesa / Zangoza › Comarca de Sangüesa | 51 |
| Forêt de Goizueta (112) | Goizueta › Larraun-Leitzaldea | 51 |
| Bois de San Martín de Unx (8) | San Martín de Unx › Zona Media | 51 |
| Bois de Ujué / Uxue (5) | Ujué / Uxue › Zona Media | 51 |
| Bois de Ujué / Uxue (27) | Ujué / Uxue › Zona Media | 51 |
| Bois de Baztan (99) | Baztan › Baztan-Bidasoa | 51 |
| Forêt de Arguedas (26) | Arguedas › Ribera | 51 |
| Orgi | Ultzama › Comarca de Pamplona | 51 |
| Forêt de Liédena | Liédena › Comarca de Sangüesa | 50 |
| Forêt de Urraúl Bajo (8) | Urraúl Bajo › Prepirineo | 50 |
| Forêt de Arce / Artzi (18) | Arce / Artzi › Prepirineo | 50 |
| Forêt de Zubieta (2) | Zubieta › Baztan-Bidasoa | 50 |
| Forêt de Tafalla (8) | Tafalla › Zona Media | 50 |
| Bois de San Martín de Unx (9) | San Martín de Unx › Zona Media | 50 |
| Bois de Guesálaz / Gesalatz (25) | Guesálaz / Gesalatz › Tierra Estella | 50 |
| Bois de Lerín | Lerín › Tierra Estella | 50 |
| Forêt de Garaioa (3) | Garaioa › Pirineo | 50 |
| Forêt de Falces | Falces › Ribera Alta | 49 |
| Forêt de Izagaondoa (3) | Izagaondoa › Prepirineo | 49 |
| Forêt de Oláibar (2) | Oláibar › Comarca de Pamplona | 49 |
| Forêt de Baztan (186) | Baztan › Baztan-Bidasoa | 49 |
| Forêt de Petilla de Aragón (34) | Petilla de Aragón › Comarca de Sangüesa | 49 |
| Bois de Igúzquiza (2) | Igúzquiza › Tierra Estella | 49 |
| Bois de Villatuerta (3) | Villatuerta › Tierra Estella | 49 |
| Forêt de Etxalar (91) | Etxalar › Baztan-Bidasoa | 49 |
| Forêt de Larraun (26) | Larraun › Larraun-Leitzaldea | 49 |
| Forêt de Yesa (34) | Yesa › Comarca de Sangüesa | 49 |
| Forêt de Yesa | Yesa › Comarca de Sangüesa | 48 |
| Forêt de Lumbier (3) | Lumbier › Comarca de Sangüesa | 48 |
| Forêt de Urraúl Alto (5) | Urraúl Alto › Prepirineo | 48 |
| Forêt de Añorbe | Añorbe › Valdizarbe-Novenera | 48 |
| Forêt de San Martín de Unx (2) | San Martín de Unx › Zona Media | 48 |
| Forêt de Ibargoiti (11) | Ibargoiti › Prepirineo | 48 |
| Forêt de Allín / Allin | Allín / Allin › Tierra Estella | 48 |
| Bois de Enériz / Eneritz | Enériz / Eneritz › Valdizarbe-Novenera | 48 |
| Bois de Cirauqui / Zirauki | Cirauqui / Zirauki › Valdizarbe-Novenera | 48 |
| Bois de Larraun (4) | Larraun › Larraun-Leitzaldea | 48 |
| Bois de Lodosa (3) | Lodosa › Tierra Estella | 48 |
| Forêt de Lumbier | Lumbier › Comarca de Sangüesa | 47 |
| Forêt de Ibargoiti | Ibargoiti › Prepirineo | 47 |
| Forêt de Ezcabarte | Ezcabarte › Comarca de Pamplona | 47 |
| Forêt de Navascués / Nabaskoze (6) | Navascués / Nabaskoze › Pirineo | 47 |
| Forêt de Ibargoiti (7) | Ibargoiti › Prepirineo | 47 |
| Bois de Ujué / Uxue (7) | Ujué / Uxue › Zona Media | 47 |
| Bois de Murillo el Cuende | Murillo el Cuende › Zona Media | 47 |
| Bois de Larraga (7) | Larraga › Valdizarbe-Novenera | 47 |
| Bois de Bertizarana (3) | Bertizarana › Baztan-Bidasoa | 47 |
| Forêt de Esteribar (9) | Esteribar › Comarca de Pamplona | 46 |
| Forêt de Unciti (3) | Unciti › Prepirineo | 46 |
| Forêt de Lakuntza (2) | Lakuntza › Sakana | 46 |
| Bois de Urzainqui / Urzainki | Urzainqui / Urzainki › Pirineo | 46 |
| Bois de Valle de Yerri / Deierri (31) | Valle de Yerri / Deierri › Tierra Estella | 46 |
| Bois de Arano (4) | Arano › Larraun-Leitzaldea | 46 |
| Bois de Torralba del Río (5) | Torralba del Río › Tierra Estella | 46 |
| Forêt de Etxalar (97) | Etxalar › Baztan-Bidasoa | 46 |
| Forêt de Arce / Artzi (4) | Arce / Artzi › Prepirineo | 45 |
| Forêt de Baztan (41) | Baztan › Baztan-Bidasoa | 45 |
| Forêt de Valtierra (11) | Valtierra › Ribera | 45 |
| Bois de Ibargoiti (2) | Ibargoiti › Prepirineo | 45 |
| Bois de Tafalla (22) | Tafalla › Zona Media | 45 |
| Bois de Olóriz / Oloritz (29) | Olóriz / Oloritz › Zona Media | 45 |
| Bois de Lezaun (4) | Lezaun › Tierra Estella | 45 |
| Bois de Allín / Allin (4) | Allín / Allin › Tierra Estella | 45 |
| Bois de Mues (4) | Mues › Tierra Estella | 45 |
| Bois de Torralba del Río (3) | Torralba del Río › Tierra Estella | 45 |
| Forêt de Ezprogui (11) | Ezprogui › Comarca de Sangüesa | 45 |
| Bois de Garínoain (4) | Garínoain › Zona Media | 45 |
| Forêt de Leoz / Leotz (4) | Leoz / Leotz › Zona Media | 44 |
| Forêt de Javier (4) | Javier › Comarca de Sangüesa | 44 |
| Forêt de Leoz / Leotz (9) | Leoz / Leotz › Zona Media | 44 |
| Forêt de Gallipienzo / Galipentzu (3) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 44 |
| Forêt de Arce / Artzi (14) | Arce / Artzi › Prepirineo | 44 |
| Forêt de Caparroso (6) | Caparroso › Zona Media | 44 |
| Forêt de Etxarri Aranatz (2) | Etxarri Aranatz › Sakana | 44 |
| Bois de Leoz / Leotz (9) | Leoz / Leotz › Zona Media | 44 |
| Bois de Mañeru | Mañeru › Valdizarbe-Novenera | 44 |
| Bois de Goizueta (7) | Goizueta › Larraun-Leitzaldea | 44 |
| Bois de Etayo (5) | Etayo › Tierra Estella | 44 |
| Bois de Aras (6) | Aras › Tierra Estella | 44 |
| Bois de Peralta / Azkoien (15) | Peralta / Azkoien › Ribera Alta | 44 |
| Forêt de Arantza (53) | Arantza › Baztan-Bidasoa | 44 |
| Forêt de Baztan (454) | Baztan › Baztan-Bidasoa | 44 |
| Forêt de Jaurrieta | Jaurrieta › Pirineo | 43 |
| Forêt de Tiebas-Muruarte de Reta | Tiebas-Muruarte de Reta › Comarca de Pamplona | 43 |
| Forêt de Gallués / Galoze (3) | Gallués / Galoze › Pirineo | 43 |
| Forêt de Oroz-Betelu / Orotz-Betelu | Oroz-Betelu / Orotz-Betelu › Prepirineo | 43 |
| Forêt de Tafalla (3) | Tafalla › Zona Media | 43 |
| Forêt de Arce / Artzi (16) | Arce / Artzi › Prepirineo | 43 |
| Forêt de Ujué / Uxue (7) | Ujué / Uxue › Zona Media | 43 |
| Forêt de Ezcabarte (36) | Ezcabarte › Comarca de Pamplona | 43 |
| Bois de Burgui / Burgi | Burgui / Burgi › Pirineo | 43 |
| Bois de Arce / Artzi (3) | Arce / Artzi › Prepirineo | 43 |
| Bois de Lerga (4) | Lerga › Comarca de Sangüesa | 43 |
| Bois de Ezprogui (4) | Ezprogui › Comarca de Sangüesa | 43 |
| Bois de Abárzuza / Abartzuza (8) | Abárzuza / Abartzuza › Tierra Estella | 43 |
| Forêt de Lesaka (88) | Lesaka › Baztan-Bidasoa | 43 |
| Forêt de Valle de Egüés / Eguesibar (98) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 43 |
| Forêt de Erro (6) | Erro › Pirineo | 42 |
| Forêt de Guirguillano (4) | Guirguillano › Valdizarbe-Novenera | 42 |
| Forêt de Iza / Itza (15) | Iza / Itza › Comarca de Pamplona | 42 |
| Forêt de Fitero (15) | Fitero › Ribera | 42 |
| Bois de Javier (2) | Javier › Comarca de Sangüesa | 42 |
| Bois de Leoz / Leotz (10) | Leoz / Leotz › Zona Media | 42 |
| Bois de Valle de Yerri / Deierri | Valle de Yerri / Deierri › Tierra Estella | 42 |
| Bois de Milagro (2) | Milagro › Ribera Alta | 42 |
| Bois de Lodosa (8) | Lodosa › Tierra Estella | 42 |
| Forêt de Orreaga / Roncesvalles (6) | Orreaga / Roncesvalles › Pirineo | 42 |
| Forêt de Guirguillano (2) | Guirguillano › Valdizarbe-Novenera | 41 |
| Forêt de Isaba / Izaba (22) | Isaba / Izaba › Pirineo | 41 |
| Forêt de Ujué / Uxue (5) | Ujué / Uxue › Zona Media | 41 |
| Forêt de Mélida | Mélida › Zona Media | 41 |
| Forêt de Funes (14) | Funes › Ribera Alta | 41 |
| Forêt de Monreal / Elo (2) | Monreal / Elo › Prepirineo | 41 |
| Forêt de Larraun (5) | Larraun › Larraun-Leitzaldea | 41 |
| Forêt de Larraun (8) | Larraun › Larraun-Leitzaldea | 41 |
| Forêt de Baztan (433) | Baztan › Baztan-Bidasoa | 41 |
| Forêt de Fitero (14) | Fitero › Ribera | 41 |
| Bois de Ujué / Uxue (18) | Ujué / Uxue › Zona Media | 41 |
| Bois de Bertizarana (4) | Bertizarana › Baztan-Bidasoa | 41 |
| Forêt de Lesaka (95) | Lesaka › Baztan-Bidasoa | 41 |
| Forêt de Bera (87) | Bera › Baztan-Bidasoa | 41 |
| Forêt de Lesaka (100) | Lesaka › Baztan-Bidasoa | 41 |
| Forêt de Ezprogui (10) | Ezprogui › Comarca de Sangüesa | 41 |
| Forêt de Ujué / Uxue (3) | Ujué / Uxue › Zona Media | 40 |
| Forêt de Esteribar (3) | Esteribar › Comarca de Pamplona | 40 |
| Forêt de Lerga | Lerga › Comarca de Sangüesa | 40 |
| Forêt de Dicastillo | Dicastillo › Tierra Estella | 40 |
| Forêt de Erro (11) | Erro › Pirineo | 40 |
| Forêt de Milagro (4) | Milagro › Ribera Alta | 40 |
| Forêt de Castillonuevo / Gazteluberri (7) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 40 |
| Forêt de Araitz (5) | Araitz › Larraun-Leitzaldea | 40 |
| Forêt de Bera (66) | Bera › Baztan-Bidasoa | 40 |
| Forêt de Berrioplano / Berriobeiti (23) | Berrioplano / Berriobeiti › Comarca de Pamplona | 40 |
| Forêt de Valle de Ollo / Ollaran (14) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 40 |
| Bois de Falces (8) | Falces › Ribera Alta | 40 |
| Bois de Artajona (17) | Artajona › Valdizarbe-Novenera | 40 |
| Bois de Mañeru (2) | Mañeru › Valdizarbe-Novenera | 40 |
| Bois de Falces (14) | Falces › Ribera Alta | 40 |
| Bois de Lodosa | Lodosa › Tierra Estella | 40 |
| Forêt de Lesaka (89) | Lesaka › Baztan-Bidasoa | 40 |
| Forêt de Baztan (462) | Baztan › Baztan-Bidasoa | 40 |
| Forêt de Pueyo / Puiu | Pueyo / Puiu › Zona Media | 39 |
| Forêt de Luzaide / Valcarlos (11) | Luzaide / Valcarlos › Pirineo | 39 |
| Forêt de Urraúl Alto (7) | Urraúl Alto › Prepirineo | 39 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (6) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 39 |
| Forêt de Caparroso (7) | Caparroso › Zona Media | 39 |
| Forêt de Larraun (7) | Larraun › Larraun-Leitzaldea | 39 |
| Forêt de Baztan (375) | Baztan › Baztan-Bidasoa | 39 |
| Forêt de Esteribar (79) | Esteribar › Comarca de Pamplona | 39 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (66) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 39 |
| Forêt de Arguedas (14) | Arguedas › Ribera | 39 |
| Bois de Goizueta | Goizueta › Larraun-Leitzaldea | 39 |
| Bois de Viana (5) | Viana › Tierra Estella | 39 |
| Bois de Bargota (7) | Bargota › Tierra Estella | 39 |
| Bois de Dicastillo (9) | Dicastillo › Tierra Estella | 39 |
| Forêt de Lesaka (84) | Lesaka › Baztan-Bidasoa | 39 |
| Forêt de Los Arcos (5) | Los Arcos › Tierra Estella | 39 |
| Forêt de Arce / Artzi | Arce / Artzi › Prepirineo | 38 |
| Forêt de Lónguida / Longida (3) | Lónguida / Longida › Prepirineo | 38 |
| Forêt de Guesálaz / Gesalatz | Guesálaz / Gesalatz › Tierra Estella | 38 |
| Forêt de Luzaide / Valcarlos (16) | Luzaide / Valcarlos › Pirineo | 38 |
| Forêt de Tudela (6) | Tudela › Ribera | 38 |
| Forêt de Erro (22) | Erro › Pirineo | 38 |
| Forêt de Imotz (4) | Imotz › Larraun-Leitzaldea | 38 |
| Bois de Añorbe (11) | Añorbe › Valdizarbe-Novenera | 38 |
| Bois de Caparroso (6) | Caparroso › Zona Media | 38 |
| Forêt de Bertizarana (30) | Bertizarana › Baztan-Bidasoa | 38 |
| Forêt de Isaba / Izaba | Isaba / Izaba › Pirineo | 37 |
| Forêt de Valle de Yerri / Deierri | Valle de Yerri / Deierri › Tierra Estella | 37 |
| Forêt de Esteribar (8) | Esteribar › Comarca de Pamplona | 37 |
| Forêt de Valle de Yerri / Deierri (3) | Valle de Yerri / Deierri › Tierra Estella | 37 |
| Forêt de Iza / Itza (2) | Iza / Itza › Comarca de Pamplona | 37 |
| Forêt de Arce / Artzi (10) | Arce / Artzi › Prepirineo | 37 |
| Forêt de Burgui / Burgi (4) | Burgui / Burgi › Pirineo | 37 |
| Forêt de Urraúl Alto (12) | Urraúl Alto › Prepirineo | 37 |
| Forêt de Baztan (422) | Baztan › Baztan-Bidasoa | 37 |
| Bois de Gallipienzo / Galipentzu (3) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 37 |
| Bois de Ujué / Uxue (25) | Ujué / Uxue › Zona Media | 37 |
| Bois de Murillo el Cuende (20) | Murillo el Cuende › Zona Media | 37 |
| Bois de Lerín (25) | Lerín › Tierra Estella | 37 |
| Forêt de Bera (89) | Bera › Baztan-Bidasoa | 37 |
| Forêt de Etxalar (99) | Etxalar › Baztan-Bidasoa | 37 |
| Forêt de Baztan (483) | Baztan › Baztan-Bidasoa | 37 |
| Forêt de Baztan (489) | Baztan › Baztan-Bidasoa | 37 |
| Forêt de Leitza | Leitza › Larraun-Leitzaldea | 36 |
| Forêt de Urraúl Bajo | Urraúl Bajo › Prepirineo | 36 |
| Forêt de Arce / Artzi (3) | Arce / Artzi › Prepirineo | 36 |
| Forêt de Esteribar (7) | Esteribar › Comarca de Pamplona | 36 |
| Forêt de Miranda de Arga | Miranda de Arga › Valdizarbe-Novenera | 36 |
| Forêt de Aibar / Oibar (2) | Aibar / Oibar › Comarca de Sangüesa | 36 |
| Forêt de Lónguida / Longida (6) | Lónguida / Longida › Prepirineo | 36 |
| Forêt de San Martín de Unx (3) | San Martín de Unx › Zona Media | 36 |
| Forêt de Unzué / Untzue (3) | Unzué / Untzue › Zona Media | 36 |
| Forêt de Esteribar (20) | Esteribar › Comarca de Pamplona | 36 |
| Forêt de Baztan (267) | Baztan › Baztan-Bidasoa | 36 |
| Forêt de Lumbier (18) | Lumbier › Comarca de Sangüesa | 36 |
| Bois de Ibargoiti | Ibargoiti › Prepirineo | 36 |
| Bois de Gallipienzo / Galipentzu (21) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 36 |
| Bois de Guesálaz / Gesalatz (16) | Guesálaz / Gesalatz › Tierra Estella | 36 |
| Bois de Leitza | Leitza › Larraun-Leitzaldea | 36 |
| Forêt de Bera (97) | Bera › Baztan-Bidasoa | 36 |
| Ardoiko Pinudi | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 36 |
| Forêt de Esteribar (5) | Esteribar › Comarca de Pamplona | 35 |
| Forêt de Sansol | Sansol › Tierra Estella | 35 |
| Forêt de Unciti (6) | Unciti › Prepirineo | 35 |
| Forêt de Estella-Lizarra | Estella-Lizarra › Tierra Estella | 35 |
| Forêt de Tafalla (7) | Tafalla › Zona Media | 35 |
| Forêt de Leache / Leatxe | Leache / Leatxe › Comarca de Sangüesa | 35 |
| Forêt de Larraun (6) | Larraun › Larraun-Leitzaldea | 35 |
| Forêt de Bera (61) | Bera › Baztan-Bidasoa | 35 |
| Forêt de Esteribar (147) | Esteribar › Comarca de Pamplona | 35 |
| Bois de Urbasa mendia (6) | Urbasa mendia › Sakana | 35 |
| Bois de Urbasa mendia (10) | Urbasa mendia › Sakana | 35 |
| Bois de Torres del Río (4) | Torres del Río › Tierra Estella | 35 |
| Forêt de Valtierra (27) | Valtierra › Ribera | 35 |
| Forêt de Lesaka (103) | Lesaka › Baztan-Bidasoa | 35 |
| Forêt de Arantza (52) | Arantza › Baztan-Bidasoa | 35 |
| Forêt de Baztan (452) | Baztan › Baztan-Bidasoa | 35 |
| Forêt de Peralta / Azkoien | Peralta / Azkoien › Ribera Alta | 34 |
| Forêt de Orbaizeta (3) | Orbaizeta › Pirineo | 34 |
| Forêt de Jaurrieta (2) | Jaurrieta › Pirineo | 34 |
| Forêt de Lumbier (6) | Lumbier › Comarca de Sangüesa | 34 |
| Forêt de Igúzquiza (2) | Igúzquiza › Tierra Estella | 34 |
| Forêt de Marcilla (3) | Marcilla › Ribera Alta | 34 |
| Bois de Leoz / Leotz (4) | Leoz / Leotz › Zona Media | 34 |
| Bois de Murillo el Cuende (5) | Murillo el Cuende › Zona Media | 34 |
| Bois de Andia mendia | Andia mendia › Sakana | 34 |
| Bois de Beintza-Labaien | Beintza-Labaien › Baztan-Bidasoa | 34 |
| Bois de San Adrián | San Adrián › Tierra Estella | 33 |
| Forêt de Ujué / Uxue (2) | Ujué / Uxue › Zona Media | 33 |
| Forêt de Lumbier (2) | Lumbier › Comarca de Sangüesa | 33 |
| Forêt de Enériz / Eneritz | Enériz / Eneritz › Valdizarbe-Novenera | 33 |
| Forêt de Valle de Egüés / Eguesibar (2) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 33 |
| Forêt de Javier (5) | Javier › Comarca de Sangüesa | 33 |
| Forêt de Izagaondoa (6) | Izagaondoa › Prepirineo | 33 |
| Forêt de Areso (2) | Areso › Larraun-Leitzaldea | 33 |
| Bois de Petilla de Aragón (6) | Petilla de Aragón › Comarca de Sangüesa | 33 |
| Forêt de Urdazubi / Urdax (27) | Urdazubi / Urdax › Baztan-Bidasoa | 33 |
| Bois de Romanzado / Erromantzatua | Romanzado / Erromantzatua › Comarca de Sangüesa | 33 |
| Bois de Estella-Lizarra | Estella-Lizarra › Tierra Estella | 33 |
| Bois de Mendigorria (5) | Mendigorria › Valdizarbe-Novenera | 33 |
| Bois de Oteiza (24) | Oteiza › Tierra Estella | 33 |
| Bois de Mendavia (4) | Mendavia › Tierra Estella | 33 |
| Forêt de Ezcároz / Ezkaroze (5) | Ezcároz / Ezkaroze › Pirineo | 33 |
| Forêt de Marcilla (5) | Marcilla › Ribera Alta | 33 |
| Forêt de Arantza (51) | Arantza › Baztan-Bidasoa | 33 |
| Forêt de Arantza (56) | Arantza › Baztan-Bidasoa | 33 |
| Forêt de Elgorriaga (22) | Elgorriaga › Baztan-Bidasoa | 33 |
| Bois de Ultzama (32) | Ultzama › Comarca de Pamplona | 33 |
| Bois de Olóriz / Oloritz (32) | Olóriz / Oloritz › Zona Media | 33 |
| Forêt de Esteribar (10) | Esteribar › Comarca de Pamplona | 32 |
| Forêt de Arce / Artzi (8) | Arce / Artzi › Prepirineo | 32 |
| Forêt de Navascués / Nabaskoze (5) | Navascués / Nabaskoze › Pirineo | 32 |
| Forêt de Garralda | Garralda › Pirineo | 32 |
| Forêt de Cascante | Cascante › Ribera | 32 |
| Forêt de Aibar / Oibar (5) | Aibar / Oibar › Comarca de Sangüesa | 32 |
| Forêt de Vidángoz / Bidankoze (7) | Vidángoz / Bidankoze › Pirineo | 32 |
| Forêt de Orbaizeta (9) | Orbaizeta › Pirineo | 32 |
| Forêt de Sangüesa / Zangoza (7) | Sangüesa / Zangoza › Comarca de Sangüesa | 32 |
| Forêt de Valle de Egüés / Eguesibar (80) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 32 |
| Forêt de Guesálaz / Gesalatz (10) | Guesálaz / Gesalatz › Tierra Estella | 32 |
| Bois de Cáseda (15) | Cáseda › Comarca de Sangüesa | 32 |
| Bois de Ujué / Uxue (21) | Ujué / Uxue › Zona Media | 32 |
| Bois de Mélida | Mélida › Zona Media | 32 |
| Forêt de Berbinzana (6) | Berbinzana › Valdizarbe-Novenera | 32 |
| Bois de Val de Goñi / Goñerri (2) | Val de Goñi / Goñerri › Comarca de Pamplona | 32 |
| Bois de Arano (3) | Arano › Larraun-Leitzaldea | 32 |
| Bois de Villatuerta (13) | Villatuerta › Tierra Estella | 32 |
| Bois de Funes (7) | Funes › Ribera Alta | 32 |
| Forêt de Tudela (54) | Tudela › Ribera | 32 |
| Forêt de Tudela (132) | Tudela › Ribera | 32 |
| Forêt de Fontellas (24) | Fontellas › Ribera | 32 |
| Forêt de Bera (90) | Bera › Baztan-Bidasoa | 32 |
| Forêt de Baztan (6) | Baztan › Baztan-Bidasoa | 31 |
| Forêt de Navascués / Nabaskoze (2) | Navascués / Nabaskoze › Pirineo | 31 |
| Forêt de Petilla de Aragón (2) | Petilla de Aragón › Comarca de Sangüesa | 31 |
| Forêt de Petilla de Aragón (7) | Petilla de Aragón › Comarca de Sangüesa | 31 |
| Forêt de Arce / Artzi (15) | Arce / Artzi › Prepirineo | 31 |
| Forêt de Tafalla (6) | Tafalla › Zona Media | 31 |
| Forêt de Etxalar (49) | Etxalar › Baztan-Bidasoa | 31 |
| Forêt de Galar (36) | Galar › Comarca de Pamplona | 31 |
| Forêt de Goizueta (65) | Goizueta › Larraun-Leitzaldea | 31 |
| Forêt de Ibargoiti (34) | Ibargoiti › Prepirineo | 31 |
| Bois de Arce / Artzi (7) | Arce / Artzi › Prepirineo | 31 |
| Bois de Gallipienzo / Galipentzu (4) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 31 |
| Bois de Falces (7) | Falces › Ribera Alta | 31 |
| Bois de Goizueta (4) | Goizueta › Larraun-Leitzaldea | 31 |
| Bois de Azagra | Azagra › Ribera Alta | 31 |
| Forêt de Isaba / Izaba (106) | Isaba / Izaba › Pirineo | 31 |
| Forêt de Lesaka (90) | Lesaka › Baztan-Bidasoa | 31 |
| Forêt de Bera (98) | Bera › Baztan-Bidasoa | 31 |
| Forêt de Doneztebe / Santesteban (44) | Doneztebe / Santesteban › Baztan-Bidasoa | 31 |
| Bois de Ezprogui (6) | Ezprogui › Comarca de Sangüesa | 31 |
| Bois de Villafranca (2) | Villafranca › Ribera Alta | 30 |
| Forêt de Vidángoz / Bidankoze (2) | Vidángoz / Bidankoze › Pirineo | 30 |
| Forêt de Fitero (5) | Fitero › Ribera | 30 |
| Forêt de Auritz / Burguete (4) | Auritz / Burguete › Pirineo | 30 |
| Forêt de Ezprogui (8) | Ezprogui › Comarca de Sangüesa | 30 |
| Forêt de Ultzama (2) | Ultzama › Comarca de Pamplona | 30 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (17) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 30 |
| Forêt de Goizueta (68) | Goizueta › Larraun-Leitzaldea | 30 |
| Bois de Santacara (17) | Murillo el Cuende › Zona Media | 30 |
| Bois de Tirapu | Tirapu › Valdizarbe-Novenera | 30 |
| Bois de Orísoain (4) | Orísoain › Zona Media | 30 |
| Bois de Baztan (98) | Baztan › Baztan-Bidasoa | 30 |
| Bois de Eratsun (2) | Eratsun › Baztan-Bidasoa | 30 |
| Bois de Larraun (20) | Larraun › Larraun-Leitzaldea | 30 |
| Bois de Ultzama (10) | Ultzama › Comarca de Pamplona | 30 |
| Bois de Espronceda (4) | Espronceda › Tierra Estella | 30 |
| Bois de Aras (4) | Aras › Tierra Estella | 30 |
| Bois de San Adrián (9) | San Adrián › Tierra Estella | 30 |
| Forêt de Baztan (491) | Baztan › Baztan-Bidasoa | 30 |
| Forêt de Arce / Artzi (37) | Arce / Artzi › Prepirineo | 30 |
| Forêt de Baztan (4) | Baztan › Baztan-Bidasoa | 29 |
| Forêt de Cáseda | Cáseda › Comarca de Sangüesa | 29 |
| Forêt de Izagaondoa (2) | Izagaondoa › Prepirineo | 29 |
| Forêt de Cáseda (4) | Cáseda › Comarca de Sangüesa | 29 |
| Forêt de Leitza (3) | Leitza › Larraun-Leitzaldea | 29 |
| Forêt de Gallués / Galoze (5) | Gallués / Galoze › Pirineo | 29 |
| Forêt de Irañeta | Irañeta › Sakana | 29 |
| Forêt de Baztan (92) | Baztan › Baztan-Bidasoa | 29 |
| Forêt de Marcilla (4) | Marcilla › Ribera Alta | 29 |
| Forêt de Urraúl Bajo (11) | Urraúl Bajo › Prepirineo | 29 |
| Bois de Ochagavía / Otsagabia (4) | Ochagavía / Otsagabia › Pirineo | 29 |
| Bois de Ochagavía / Otsagabia (8) | Ochagavía / Otsagabia › Pirineo | 29 |
| Bois de Ochagavía / Otsagabia (10) | Ochagavía / Otsagabia › Pirineo | 29 |
| Bois de Gallipienzo / Galipentzu (22) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 29 |
| Bois de Artajona (21) | Artajona › Valdizarbe-Novenera | 29 |
| Bois de Artazu | Artazu › Valdizarbe-Novenera | 29 |
| Bois de Valle de Yerri / Deierri (66) | Valle de Yerri / Deierri › Tierra Estella | 29 |
| Bois de Améscoa Baja (2) | Améscoa Baja › Tierra Estella | 29 |
| Bois de Urroz (4) | Urroz › Baztan-Bidasoa | 29 |
| Bois de Basaburua (13) | Basaburua › Larraun-Leitzaldea | 29 |
| Bois de Sesma (24) | Sesma › Tierra Estella | 29 |
| Forêt de Ezcároz / Ezkaroze | Ezcároz / Ezkaroze › Pirineo | 29 |
| Forêt de Lantz (3) | Lantz › Comarca de Pamplona | 29 |
| Forêt de Esteribar | Esteribar › Comarca de Pamplona | 28 |
| Forêt de Andosilla | Andosilla › Tierra Estella | 28 |
| Forêt de Goizueta (3) | Goizueta › Larraun-Leitzaldea | 28 |
| Forêt de Los Arcos | Los Arcos › Tierra Estella | 28 |
| Forêt de Izagaondoa (4) | Izagaondoa › Prepirineo | 28 |
| Forêt de Atetz (2) | Atetz › Comarca de Pamplona | 28 |
| Bois de Urraúl Bajo (9) | Urraúl Bajo › Prepirineo | 28 |
| Bois de San Martín de Unx (5) | San Martín de Unx › Zona Media | 28 |
| Bois de Leoz / Leotz (5) | Leoz / Leotz › Zona Media | 28 |
| Bois de Baztan (67) | Baztan › Baztan-Bidasoa | 28 |
| Bois de Lantz (2) | Lantz › Comarca de Pamplona | 28 |
| Forêt de Atetz (4) | Atetz › Comarca de Pamplona | 28 |
| Forêt de Igantzi (43) | Igantzi › Baztan-Bidasoa | 28 |
| Forêt de Ituren (42) | Ituren › Baztan-Bidasoa | 28 |
| Forêt de Mues | Mues › Tierra Estella | 27 |
| Forêt de Iza / Itza | Iza / Itza › Comarca de Pamplona | 27 |
| Forêt de Juslapeña / Txulapain (2) | Juslapeña / Txulapain › Comarca de Pamplona | 27 |
| Forêt de Urraúl Alto (4) | Urraúl Alto › Prepirineo | 27 |
| Forêt de Yesa (4) | Yesa › Comarca de Sangüesa | 27 |
| Forêt de Güesa / Gorza (2) | Güesa / Gorza › Pirineo | 27 |
| Forêt de Vidángoz / Bidankoze (5) | Vidángoz / Bidankoze › Pirineo | 27 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (5) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 27 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (9) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 27 |
| Forêt de Aoiz / Agoitz | Aoiz / Agoitz › Prepirineo | 27 |
| Forêt de Lumbier (8) | Lumbier › Comarca de Sangüesa | 27 |
| Forêt de Iza / Itza (6) | Iza / Itza › Comarca de Pamplona | 27 |
| Otxoa | Ochagavía / Otsagabia › Pirineo | 27 |
| Bois de Izalzu / Itzaltzu (2) | Izalzu / Itzaltzu › Pirineo | 27 |
| Forêt de Berrioplano / Berriobeiti (18) | Berrioplano / Berriobeiti › Comarca de Pamplona | 27 |
| Forêt de Yesa (23) | Yesa › Comarca de Sangüesa | 27 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (61) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 27 |
| Forêt de Esteribar (164) | Esteribar › Comarca de Pamplona | 27 |
| Bois de Lónguida / Longida | Lónguida / Longida › Prepirineo | 27 |
| Bois de Ujué / Uxue (2) | Ujué / Uxue › Zona Media | 27 |
| Bois de Baztan (60) | Baztan › Baztan-Bidasoa | 27 |
| Bois de Aras (21) | Aras › Tierra Estella | 27 |
| Bois de Funes (8) | Funes › Ribera Alta | 27 |
| Bois de Falces (17) | Falces › Ribera Alta | 27 |
| Bois de Mendavia | Mendavia › Tierra Estella | 27 |
| Bois de Sesma (18) | Sesma › Tierra Estella | 27 |
| Bois de Araitz (39) | Araitz › Larraun-Leitzaldea | 27 |
| Forêt de Zugarramurdi (22) | Zugarramurdi › Baztan-Bidasoa | 27 |
| Forêt de Baztan (3) | Baztan › Baztan-Bidasoa | 26 |
| Forêt de Etxauri | Etxauri › Comarca de Pamplona | 26 |
| Forêt de Bardenas Reales (5) | Bardenas Reales › Ribera | 26 |
| Forêt de Urraúl Alto (2) | Urraúl Alto › Prepirineo | 26 |
| Forêt de Arce / Artzi (5) | Arce / Artzi › Prepirineo | 26 |
| Forêt de Lumbier (4) | Lumbier › Comarca de Sangüesa | 26 |
| Forêt de Leoz / Leotz (5) | Leoz / Leotz › Zona Media | 26 |
| Forêt de Isaba / Izaba (44) | Isaba / Izaba › Pirineo | 26 |
| Forêt de Orbaizeta (6) | Orbaizeta › Pirineo | 26 |
| Forêt de Olóriz / Oloritz (4) | Olóriz / Oloritz › Zona Media | 26 |
| Forêt de Lana (2) | Lana › Tierra Estella | 26 |
| Forêt de Arce / Artzi (20) | Arce / Artzi › Prepirineo | 26 |
| Forêt de Garde (8) | Garde › Pirineo | 26 |
| Forêt de Ezcabarte (10) | Ezcabarte › Comarca de Pamplona | 26 |
| Bois de Izagaondoa (5) | Izagaondoa › Prepirineo | 26 |
| Bois de Caparroso | Caparroso › Zona Media | 26 |
| Bois de Pueyo / Puiu (6) | Pueyo / Puiu › Zona Media | 26 |
| Bois de Guesálaz / Gesalatz (12) | Guesálaz / Gesalatz › Tierra Estella | 26 |
| Bois de Baztan (105) | Baztan › Baztan-Bidasoa | 26 |
| Bois de Zubieta (4) | Zubieta › Baztan-Bidasoa | 26 |
| Bois de Beintza-Labaien (5) | Beintza-Labaien › Baztan-Bidasoa | 26 |
| Bois de Ezkurra (2) | Ezkurra › Baztan-Bidasoa | 26 |
| Bois de Mues | Mues › Tierra Estella | 26 |
| Bois de Lerín (3) | Lerín › Tierra Estella | 26 |
| Bois de Azagra (3) | Azagra › Ribera Alta | 26 |
| Forêt de Jaurrieta (12) | Jaurrieta › Pirineo | 26 |
| Forêt de Jaurrieta (28) | Jaurrieta › Pirineo | 26 |
| Forêt de Bertizarana (33) | Bertizarana › Baztan-Bidasoa | 26 |
| Forêt de Baztan (468) | Baztan › Baztan-Bidasoa | 26 |
| Forêt de Baztan (471) | Baztan › Baztan-Bidasoa | 26 |
| Forêt de Goizueta (139) | Goizueta › Larraun-Leitzaldea | 26 |
| Bois de Legarda (4) | Legarda › Valdizarbe-Novenera | 26 |
| Forêt de Basaburua | Basaburua › Larraun-Leitzaldea | 25 |
| Forêt de Valle de Egüés / Eguesibar | Valle de Egüés / Eguesibar › Comarca de Pamplona | 25 |
| Forêt de Erro (4) | Erro › Pirineo | 25 |
| Forêt de Villatuerta | Villatuerta › Tierra Estella | 25 |
| Forêt de Baztan (54) | Baztan › Baztan-Bidasoa | 25 |
| Forêt de Arakil (2) | Arakil › Sakana | 25 |
| Forêt de Leoz / Leotz (10) | Leoz / Leotz › Zona Media | 25 |
| Forêt de Cendea de Olza / Oltza Zendea (4) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 25 |
| Forêt de Luzaide / Valcarlos (22) | Luzaide / Valcarlos › Pirineo | 25 |
| Forêt de Unzué / Untzue (2) | Unzué / Untzue › Zona Media | 25 |
| Forêt de Isaba / Izaba (64) | Isaba / Izaba › Pirineo | 25 |
| Forêt de Leoz / Leotz (15) | Leoz / Leotz › Zona Media | 25 |
| Forêt de Lesaka (9) | Lesaka › Baztan-Bidasoa | 25 |
| Bois de Lesaka (6) | Lesaka › Baztan-Bidasoa | 25 |
| Forêt de Yesa (16) | Yesa › Comarca de Sangüesa | 25 |
| Forêt de Juslapeña / Txulapain (19) | Juslapeña / Txulapain › Comarca de Pamplona | 25 |
| Forêt de Esteribar (124) | Esteribar › Comarca de Pamplona | 25 |
| Bois de Aibar / Oibar (4) | Aibar / Oibar › Comarca de Sangüesa | 25 |
| Bois de Murillo el Fruto | Murillo el Fruto › Zona Media | 25 |
| Bois de Pitillas (7) | Pitillas › Zona Media | 25 |
| Bois de Santacara (16) | Santacara › Zona Media | 25 |
| Bois de Olóriz / Oloritz (4) | Olóriz / Oloritz › Zona Media | 25 |
| Bois de Leoz / Leotz (15) | Leoz / Leotz › Zona Media | 25 |
| Bois de Baztan (96) | Baztan › Baztan-Bidasoa | 25 |
| Bois de Beintza-Labaien (9) | Beintza-Labaien › Baztan-Bidasoa | 25 |
| Bois de Leitza (2) | Leitza › Larraun-Leitzaldea | 25 |
| Bois de Ultzama (12) | Ultzama › Comarca de Pamplona | 25 |
| Bois de Oteiza (43) | Allo › Tierra Estella | 25 |
| Bois de Mendavia (3) | Mendavia › Tierra Estella | 25 |
| Bois de Lodosa (10) | Lodosa › Tierra Estella | 25 |
| Bois de Lodosa (11) | Lodosa › Tierra Estella | 25 |
| Bois de Cárcar (6) | Cárcar › Tierra Estella | 25 |
| Bois de Viana (17) | Viana › Tierra Estella | 25 |
| Forêt de Arce / Artzi (27) | Lónguida / Longida › Prepirineo | 25 |
| Forêt de Igantzi (46) | Igantzi › Baztan-Bidasoa | 25 |
| Forêt de Sunbilla (51) | Sunbilla › Baztan-Bidasoa | 25 |
| Forêt de Arce / Artzi (9) | Arce / Artzi › Prepirineo | 24 |
| Forêt de Andosilla (2) | Andosilla › Tierra Estella | 24 |
| Forêt de Ultzama | Ultzama › Comarca de Pamplona | 24 |
| Forêt de Urraúl Alto (8) | Urraúl Alto › Prepirineo | 24 |
| Forêt de Eslava | Eslava › Comarca de Sangüesa | 24 |
| Forêt de Romanzado / Erromantzatua (6) | Romanzado / Erromantzatua › Comarca de Sangüesa | 24 |
| Forêt de Altsasu / Alsasua | Altsasu / Alsasua › Sakana | 24 |
| Forêt de Lesaka (35) | Lesaka › Baztan-Bidasoa | 24 |
| Forêt de Baztan (440) | Baztan › Baztan-Bidasoa | 24 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (39) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 24 |
| Forêt de Esteribar (104) | Esteribar › Comarca de Pamplona | 24 |
| Bois de Navascués / Nabaskoze (23) | Navascués / Nabaskoze › Pirineo | 24 |
| Bois de Leoz / Leotz | Leoz / Leotz › Zona Media | 24 |
| Bois de Baztan (48) | Baztan › Baztan-Bidasoa | 24 |
| Bois de Baztan (66) | Baztan › Baztan-Bidasoa | 24 |
| Bois de Araitz (33) | Araitz › Larraun-Leitzaldea | 24 |
| Bois de Basaburua (9) | Basaburua › Larraun-Leitzaldea | 24 |
| Bois de Cabredo (4) | Cabredo › Tierra Estella | 24 |
| Bois de Azuelo | Azuelo › Tierra Estella | 24 |
| Bois de Valle de Yerri / Deierri (67) | Valle de Yerri / Deierri › Tierra Estella | 24 |
| Bois de Sesma (13) | Sesma › Tierra Estella | 24 |
| Superparrako muinoa | Araitz › Larraun-Leitzaldea | 24 |
| Forêt de Ituren (47) | Ituren › Baztan-Bidasoa | 24 |
| Forêt de Baztan (488) | Baztan › Baztan-Bidasoa | 24 |
| Forêt de Corella (44) | Corella › Ribera | 24 |
| Forêt de Erro | Erro › Pirineo | 23 |
| Forêt de Lónguida / Longida (2) | Lónguida / Longida › Prepirineo | 23 |
| Forêt de Baztan (24) | Baztan › Baztan-Bidasoa | 23 |
| Forêt de Olóriz / Oloritz | Olóriz / Oloritz › Zona Media | 23 |
| Forêt de Viana | Viana › Tierra Estella | 23 |
| Forêt de Castillonuevo / Gazteluberri (2) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 23 |
| Forêt de Castejón | Castejón › Ribera | 23 |
| Forêt de Roncal / Erronkari (2) | Roncal / Erronkari › Pirineo | 23 |
| Forêt de Guesálaz / Gesalatz (3) | Guesálaz / Gesalatz › Tierra Estella | 23 |
| Forêt de Puente la Reina / Gares (4) | Puente la Reina / Gares › Valdizarbe-Novenera | 23 |
| Forêt de Urraúl Bajo (6) | Urraúl Bajo › Prepirineo | 23 |
| Forêt de Goizueta (9) | Goizueta › Larraun-Leitzaldea | 23 |
| Forêt de Castillonuevo / Gazteluberri (8) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 23 |
| Forêt de Valle de Elorz / Elortzibar (30) | Valle de Elorz / Elortzibar › Comarca de Pamplona | 23 |
| Forêt de Valle de Egüés / Eguesibar (79) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 23 |
| Forêt de Goizueta (38) | Goizueta › Larraun-Leitzaldea | 23 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (64) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 23 |
| Bois de Arce / Artzi (9) | Arce / Artzi › Prepirineo | 23 |
| Bois de Gallipienzo / Galipentzu | Gallipienzo / Galipentzu › Comarca de Sangüesa | 23 |
| Bois de Gallipienzo / Galipentzu (2) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 23 |
| Bois de Sada | Sada › Comarca de Sangüesa | 23 |
| Bois de Úcar (7) | Úcar › Valdizarbe-Novenera | 23 |
| Bois de Muruzábal | Muruzábal › Valdizarbe-Novenera | 23 |
| Bois de Mañeru (3) | Mañeru › Valdizarbe-Novenera | 23 |
| Bois de Valle de Yerri / Deierri (15) | Valle de Yerri / Deierri › Tierra Estella | 23 |
| Bois de Beintza-Labaien (2) | Beintza-Labaien › Baztan-Bidasoa | 23 |
| Bois de Leitza (17) | Leitza › Larraun-Leitzaldea | 23 |
| Bois de Larraun (31) | Larraun › Larraun-Leitzaldea | 23 |
| Bois de Atetz | Atetz › Comarca de Pamplona | 23 |
| Bois de Villamayor de Monjardín (3) | Villamayor de Monjardín › Tierra Estella | 23 |
| Bois de Sesma (8) | Sesma › Tierra Estella | 23 |
| Forêt de Bera (83) | Bera › Baztan-Bidasoa | 23 |
| Forêt de Baztan (486) | Baztan › Baztan-Bidasoa | 23 |
| Forêt de Ezkurra (49) | Ezkurra › Baztan-Bidasoa | 23 |
| Forêt de Esteribar (180) | Esteribar › Comarca de Pamplona | 23 |
| Forêt de Galar | Galar › Valdizarbe-Novenera | 22 |
| Forêt de Gallués / Galoze | Gallués / Galoze › Pirineo | 22 |
| Forêt de Esteribar (4) | Esteribar › Comarca de Pamplona | 22 |
| Forêt de Urraúl Alto (3) | Urraúl Alto › Prepirineo | 22 |
| Forêt de Auritz / Burguete (3) | Auritz / Burguete › Pirineo | 22 |
| Forêt de Cendea de Olza / Oltza Zendea (2) | Etxauri › Comarca de Pamplona | 22 |
| Forêt de Arano (5) | Arano › Larraun-Leitzaldea | 22 |
| Forêt de Esteribar (14) | Esteribar › Comarca de Pamplona | 22 |
| Forêt de Monreal / Elo (3) | Monreal / Elo › Prepirineo | 22 |
| Forêt de Etxarri Aranatz | Etxarri Aranatz › Sakana | 22 |
| Forêt de Urraúl Alto (9) | Urraúl Alto › Prepirineo | 22 |
| Forêt de Lerga (2) | Lerga › Comarca de Sangüesa | 22 |
| Forêt de Urraúl Alto (10) | Urraúl Alto › Prepirineo | 22 |
| Forêt de Guirguillano (6) | Salinas de Oro / Jaitz › Tierra Estella | 22 |
| Forêt de Baztan (293) | Baztan › Baztan-Bidasoa | 22 |
| Forêt de Liédena (7) | Liédena › Comarca de Sangüesa | 22 |
| Forêt de Etxauri (3) | Etxauri › Comarca de Pamplona | 22 |
| Forêt de Miranda de Arga (4) | Miranda de Arga › Valdizarbe-Novenera | 22 |
| Bois de Lerga (5) | Lerga › Comarca de Sangüesa | 22 |
| Bois de Ujué / Uxue (17) | Ujué / Uxue › Zona Media | 22 |
| Bois de Murillo el Fruto (4) | Murillo el Fruto › Zona Media | 22 |
| Bois de Tafalla (16) | Tafalla › Zona Media | 22 |
| Bois de Olóriz / Oloritz (22) | Olóriz / Oloritz › Zona Media | 22 |
| Bois de Betelu (2) | Betelu › Larraun-Leitzaldea | 22 |
| Bois de Larraun (14) | Larraun › Larraun-Leitzaldea | 22 |
| Bois de Larraun (17) | Larraun › Larraun-Leitzaldea | 22 |
| Bois de Ultzama (17) | Ultzama › Comarca de Pamplona | 22 |
| Bois de Villatuerta (12) | Villatuerta › Tierra Estella | 22 |
| Bois de Lerín (5) | Lerín › Tierra Estella | 22 |
| Forêt de Bera (101) | Bera › Baztan-Bidasoa | 22 |
| Forêt de Etxalar (94) | Etxalar › Baztan-Bidasoa | 22 |
| Forêt de Doneztebe / Santesteban (45) | Doneztebe / Santesteban › Baztan-Bidasoa | 22 |
| Forêt de Zubieta (40) | Zubieta › Baztan-Bidasoa | 22 |
| Forêt de Baztan (455) | Baztan › Baztan-Bidasoa | 22 |
| Forêt de Puente la Reina / Gares | Puente la Reina / Gares › Valdizarbe-Novenera | 21 |
| Forêt de Petilla de Aragón | Petilla de Aragón › Comarca de Sangüesa | 21 |
| Forêt de Larraun | Larraun › Larraun-Leitzaldea | 21 |
| Forêt de Valle de Ollo / Ollaran | Valle de Ollo / Ollaran › Comarca de Pamplona | 21 |
| Forêt de Valle de Yerri / Deierri (8) | Valle de Yerri / Deierri › Tierra Estella | 21 |
| Forêt de Berrioplano / Berriobeiti (4) | Berrioplano / Berriobeiti › Comarca de Pamplona | 21 |
| Forêt de Bardenas Reales (26) | Bardenas Reales › Ribera | 21 |
| Forêt de Larraga (2) | Larraga › Valdizarbe-Novenera | 21 |
| Forêt de Ziordia | Ziordia › Sakana | 21 |
| Forêt de Lónguida / Longida (8) | Lónguida / Longida › Prepirineo | 21 |
| Forêt de Arantza (45) | Arantza › Baztan-Bidasoa | 21 |
| Forêt de Baztan (384) | Baztan › Baztan-Bidasoa | 21 |
| Forêt de Valle de Elorz / Elortzibar (32) | Valle de Elorz / Elortzibar › Comarca de Pamplona | 21 |
| Forêt de Goizueta (94) | Goizueta › Larraun-Leitzaldea | 21 |
| Forêt de Larraun (16) | Larraun › Larraun-Leitzaldea | 21 |
| Bois de Miranda de Arga (2) | Miranda de Arga › Valdizarbe-Novenera | 21 |
| Bois de Navascués / Nabaskoze (22) | Navascués / Nabaskoze › Pirineo | 21 |
| Bois de Gallipienzo / Galipentzu (6) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 21 |
| Bois de Gallipienzo / Galipentzu (20) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 21 |
| Bois de Lerga (2) | Lerga › Comarca de Sangüesa | 21 |
| Bois de Pitillas | Pitillas › Zona Media | 21 |
| Bois de Caparroso (9) | Caparroso › Zona Media | 21 |
| Bois de Areso (4) | Areso › Larraun-Leitzaldea | 21 |
| Bois de Anue (6) | Anue › Comarca de Pamplona | 21 |
| Bois de Desojo (5) | Desojo › Tierra Estella | 21 |
| Bois de Azuelo (2) | Azuelo › Tierra Estella | 21 |
| Bois de Mendavia (16) | Mendavia › Tierra Estella | 21 |
| Bois de Lazagurría (9) | Lazagurría › Tierra Estella | 21 |
| Bois de Falces (19) | Falces › Ribera Alta | 21 |
| Forêt de Fitero (26) | Fitero › Ribera | 21 |
| Forêt de Bera (84) | Bera › Baztan-Bidasoa | 21 |
| Forêt de Aibar / Oibar | Aibar / Oibar › Comarca de Sangüesa | 20 |
| Forêt de Araitz (3) | Araitz › Larraun-Leitzaldea | 20 |
| Forêt de Milagro | Milagro › Ribera Alta | 20 |
| Forêt de Leoz / Leotz (3) | Leoz / Leotz › Zona Media | 20 |
| Forêt de Ibargoiti (6) | Ibargoiti › Prepirineo | 20 |
| Forêt de Artajona | Artajona › Valdizarbe-Novenera | 20 |
| Forêt de Leoz / Leotz (7) | Leoz / Leotz › Zona Media | 20 |
| Forêt de Aibar / Oibar (3) | Aibar / Oibar › Comarca de Sangüesa | 20 |
| Forêt de Mélida (3) | Mélida › Zona Media | 20 |
| Forêt de Jaurrieta (3) | Jaurrieta › Pirineo | 20 |
| Forêt de Erro (15) | Erro › Pirineo | 20 |
| Forêt de Urraúl Alto (11) | Urraúl Alto › Prepirineo | 20 |
| Forêt de Larraun (10) | Larraun › Larraun-Leitzaldea | 20 |
| Forêt de Lesaka (28) | Lesaka › Baztan-Bidasoa | 20 |
| Forêt de Bera (24) | Bera › Baztan-Bidasoa | 20 |
| Forêt de Bidaurreta (8) | Bidaurreta › Comarca de Pamplona | 20 |
| Forêt de Arakil (43) | Arakil › Sakana | 20 |
| Forêt de Uharte Arakil (11) | Uharte Arakil › Sakana | 20 |
| Bois de Gallipienzo / Galipentzu (11) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 20 |
| Bois de Leoz / Leotz (3) | Leoz / Leotz › Zona Media | 20 |
| Bois de Artajona (7) | Artajona › Valdizarbe-Novenera | 20 |
| Bois de Barásoain | Barásoain › Zona Media | 20 |
| Bois de Leoz / Leotz (8) | Leoz / Leotz › Zona Media | 20 |
| Bois de Añorbe (13) | Añorbe › Valdizarbe-Novenera | 20 |
| Bois de Guesálaz / Gesalatz (17) | Guesálaz / Gesalatz › Tierra Estella | 20 |
| Bois de Salinas de Oro / Jaitz (14) | Salinas de Oro / Jaitz › Tierra Estella | 20 |
| Bois de Estella-Lizarra (3) | Estella-Lizarra › Tierra Estella | 20 |
| Bois de Beintza-Labaien (3) | Beintza-Labaien › Baztan-Bidasoa | 20 |
| Bois de Eratsun | Eratsun › Baztan-Bidasoa | 20 |
| Bois de Betelu (3) | Betelu › Larraun-Leitzaldea | 20 |
| Bois de Betelu (6) | Betelu › Larraun-Leitzaldea | 20 |
| Bois de Cabredo (5) | Cabredo › Tierra Estella | 20 |
| Bois de Larraga (16) | Larraga › Valdizarbe-Novenera | 20 |
| Bois de Lazagurría (10) | Lazagurría › Tierra Estella | 20 |
| Bois de Arróniz | Arróniz › Tierra Estella | 20 |
| Forêt de Isaba / Izaba (96) | Isaba / Izaba › Pirineo | 20 |
| Forêt de Ezcároz / Ezkaroze (3) | Ezcároz / Ezkaroze › Pirineo | 20 |
| Forêt de Etxalar (95) | Etxalar › Baztan-Bidasoa | 20 |
| Forêt de Arantza (48) | Arantza › Baztan-Bidasoa | 20 |
| Forêt de Arantza (54) | Arantza › Baztan-Bidasoa | 20 |
| Forêt de Elgorriaga (21) | Elgorriaga › Baztan-Bidasoa | 20 |
| Forêt de Biurrun-Olcoz | Biurrun-Olcoz › Valdizarbe-Novenera | 19 |
| Forêt de Ochagavía / Otsagabia (6) | Ochagavía / Otsagabia › Pirineo | 19 |
| Forêt de Unciti (2) | Unciti › Prepirineo | 19 |
| Forêt de Castillonuevo / Gazteluberri (4) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 19 |
| Forêt de Goizueta (5) | Goizueta › Larraun-Leitzaldea | 19 |
| Forêt de Iza / Itza (3) | Iza / Itza › Comarca de Pamplona | 19 |
| Forêt de Vidángoz / Bidankoze (6) | Vidángoz / Bidankoze › Pirineo | 19 |
| Forêt de Baztan (77) | Baztan › Baztan-Bidasoa | 19 |
| Forêt de Leitza (7) | Leitza › Larraun-Leitzaldea | 19 |
| Forêt de Baztan (83) | Baztan › Baztan-Bidasoa | 19 |
| Forêt de Berrioplano / Berriobeiti (3) | Berrioplano / Berriobeiti › Comarca de Pamplona | 19 |
| Forêt de Urraúl Bajo (9) | Urraúl Bajo › Prepirineo | 19 |
| Forêt de Milagro (6) | Milagro › Ribera Alta | 19 |
| Forêt de Mendavia (5) | Mendavia › Tierra Estella | 19 |
| Forêt de Navascués / Nabaskoze (12) | Navascués / Nabaskoze › Pirineo | 19 |
| Forêt de Peralta / Azkoien (11) | Peralta / Azkoien › Ribera Alta | 19 |
| Forêt de Úcar (3) | Úcar › Valdizarbe-Novenera | 19 |
| Forêt de Araitz (9) | Araitz › Larraun-Leitzaldea | 19 |
| Forêt de Goizueta (13) | Goizueta › Larraun-Leitzaldea | 19 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (19) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 19 |
| Forêt de Etxauri (4) | Etxauri › Comarca de Pamplona | 19 |
| Forêt de Odieta (4) | Odieta › Comarca de Pamplona | 19 |
| Forêt de Romanzado / Erromantzatua (15) | Romanzado / Erromantzatua › Comarca de Sangüesa | 19 |
| Forêt de Arguedas (16) | Arguedas › Ribera | 19 |
| Forêt de Ibargoiti (58) | Ibargoiti › Prepirineo | 19 |
| Bois de Castillonuevo / Gazteluberri | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 19 |
| Bois de Castillonuevo / Gazteluberri (2) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 19 |
| Bois de Lónguida / Longida (5) | Lónguida / Longida › Prepirineo | 19 |
| Bois de Gallipienzo / Galipentzu (9) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 19 |
| Bois de Ujué / Uxue (32) | Ujué / Uxue › Zona Media | 19 |
| Bois de Beire | Beire › Zona Media | 19 |
| Bois de Carcastillo (3) | Carcastillo › Zona Media | 19 |
| Bois de Tafalla (8) | Tafalla › Zona Media | 19 |
| Bois de Larraga (6) | Larraga › Valdizarbe-Novenera | 19 |
| Bois de Bardenas Reales (3) | Bardenas Reales › Ribera | 19 |
| Bois de Valle de Ollo / Ollaran (6) | Valle de Ollo / Ollaran › Comarca de Pamplona | 19 |
| Bois de Villatuerta (2) | Estella-Lizarra › Tierra Estella | 19 |
| Bois de Urroz (3) | Urroz › Baztan-Bidasoa | 19 |
| Bois de Eratsun (3) | Ezkurra › Baztan-Bidasoa | 19 |
| Bois de Leitza (5) | Leitza › Larraun-Leitzaldea | 19 |
| Bois de Ultzama (23) | Ultzama › Comarca de Pamplona | 19 |
| Bois de Ultzama (27) | Ultzama › Comarca de Pamplona | 19 |
| Forêt de Estella-Lizarra (2) | Estella-Lizarra › Tierra Estella | 19 |
| Bois de Aguilar de Codés (2) | Aguilar de Codés › Tierra Estella | 19 |
| Bois de Azuelo (5) | Azuelo › Tierra Estella | 19 |
| Bois de Oteiza (8) | Oteiza › Tierra Estella | 19 |
| Bois de Peralta / Azkoien (8) | Peralta / Azkoien › Ribera Alta | 19 |
| Bois de Mendavia (22) | Mendavia › Tierra Estella | 19 |
| Bois de Sesma (21) | Sesma › Tierra Estella | 19 |
| Bois de Sesma (22) | Sesma › Tierra Estella | 19 |
| Bois de Dicastillo (4) | Dicastillo › Tierra Estella | 19 |
| Bois de Allo | Allo › Tierra Estella | 19 |
| Forêt de Tudela (40) | Tudela › Ribera | 19 |
| Forêt de Cabanillas (36) | Cabanillas › Ribera | 19 |
| Forêt de Lesaka (85) | Lesaka › Baztan-Bidasoa | 19 |
| Forêt de Baztan (467) | Baztan › Baztan-Bidasoa | 19 |
| Forêt de Baztan (470) | Baztan › Baztan-Bidasoa | 19 |
| Forêt de Nazar (4) | Nazar › Tierra Estella | 19 |
| Bois de Olóriz / Oloritz (31) | Olóriz / Oloritz › Zona Media | 19 |
| Forêt de Erro (2) | Erro › Pirineo | 18 |
| Forêt de Ibargoiti (2) | Ibargoiti › Prepirineo | 18 |
| Forêt de Tudela (3) | Tudela › Ribera | 18 |
| Forêt de Fitero | Fitero › Ribera | 18 |
| Forêt de Urraúl Bajo (3) | Urraúl Bajo › Prepirineo | 18 |
| Forêt de Bardenas Reales (8) | Bardenas Reales › Zona Media | 18 |
| Forêt de Huarte / Uharte | Huarte / Uharte › Comarca de Pamplona | 18 |
| Forêt de Lazagurría | Lazagurría › Tierra Estella | 18 |
| Forêt de Azuelo (4) | Azuelo › Tierra Estella | 18 |
| Forêt de Baztan (70) | Baztan › Baztan-Bidasoa | 18 |
| Forêt de Unciti (5) | Unciti › Prepirineo | 18 |
| Forêt de Goizueta (7) | Goizueta › Larraun-Leitzaldea | 18 |
| Forêt de Val de Goñi / Goñerri (4) | Val de Goñi / Goñerri › Comarca de Pamplona | 18 |
| Forêt de Baztan (94) | Baztan › Baztan-Bidasoa | 18 |
| Forêt de Juslapeña / Txulapain (7) | Juslapeña / Txulapain › Comarca de Pamplona | 18 |
| Forêt de Dicastillo (2) | Dicastillo › Tierra Estella | 18 |
| Forêt de Altsasu / Alsasua (5) | Altsasu / Alsasua › Sakana | 18 |
| Forêt de Etxalar (72) | Etxalar › Baztan-Bidasoa | 18 |
| Forêt de Baztan (286) | Baztan › Baztan-Bidasoa | 18 |
| Bois de Ziordia (2) | Ziordia › Sakana | 18 |
| Forêt de Ezcabarte (17) | Ezcabarte › Comarca de Pamplona | 18 |
| Forêt de Oláibar (10) | Oláibar › Comarca de Pamplona | 18 |
| Forêt de Monreal / Elo (4) | Monreal / Elo › Prepirineo | 18 |
| Forêt de Baztan (426) | Baztan › Baztan-Bidasoa | 18 |
| Forêt de Saldias (3) | Saldias › Baztan-Bidasoa | 18 |
| Forêt de Ibargoiti (53) | Ibargoiti › Prepirineo | 18 |
| Bois de Roncal / Erronkari | Roncal / Erronkari › Pirineo | 18 |
| Bois de Lónguida / Longida (6) | Lónguida / Longida › Prepirineo | 18 |
| Bois de Javier (6) | Javier › Comarca de Sangüesa | 18 |
| Bois de Ezprogui | Ezprogui › Comarca de Sangüesa | 18 |
| Bois de San Martín de Unx (11) | San Martín de Unx › Zona Media | 18 |
| Bois de Ujué / Uxue (22) | Ujué / Uxue › Zona Media | 18 |
| Bois de Murillo el Fruto (2) | Murillo el Fruto › Zona Media | 18 |
| Bois de Santacara (3) | Santacara › Zona Media | 18 |
| Bois de Olóriz / Oloritz | Olóriz / Oloritz › Zona Media | 18 |
| Bois de Carcastillo (9) | Carcastillo › Zona Media | 18 |
| Bois de Caparroso (3) | Caparroso › Zona Media | 18 |
| Bois de Guesálaz / Gesalatz (11) | Guesálaz / Gesalatz › Tierra Estella | 18 |
| Bois de Eulate (4) | Eulate › Tierra Estella | 18 |
| Bois de Beintza-Labaien (4) | Beintza-Labaien › Baztan-Bidasoa | 18 |
| Bois de Leitza (21) | Leitza › Larraun-Leitzaldea | 18 |
| Bois de Imotz (2) | Imotz › Larraun-Leitzaldea | 18 |
| Bois de Aguilar de Codés (5) | Aguilar de Codés › Tierra Estella | 18 |
| Bois de Torres del Río (3) | Torres del Río › Tierra Estella | 18 |
| Bois de Funes (10) | Funes › Ribera Alta | 18 |
| Bois de Barbarin | Barbarin › Tierra Estella | 18 |
| Bois de Sesma (29) | Sesma › Tierra Estella | 18 |
| Forêt de Isaba / Izaba (95) | Isaba / Izaba › Pirineo | 18 |
| Forêt de Valtierra (44) | Valtierra › Ribera | 18 |
| Forêt de Tudela (92) | Tudela › Ribera | 18 |
| Forêt de Tudela (125) | Tudela › Ribera | 18 |
| Forêt de Cintruénigo (29) | Cintruénigo › Ribera | 18 |
| Forêt de Etxalar (92) | Etxalar › Baztan-Bidasoa | 18 |
| Forêt de Baztan (464) | Baztan › Baztan-Bidasoa | 18 |
| Forêt de Ezkurra (50) | Ezkurra › Baztan-Bidasoa | 18 |
| Forêt de Falces (2) | Falces › Ribera Alta | 17 |
| Bois de Cárcar | Cárcar › Tierra Estella | 17 |
| Forêt de Burgui / Burgi | Burgui / Burgi › Pirineo | 17 |
| Forêt de Yesa (2) | Yesa › Comarca de Sangüesa | 17 |
| Forêt de Baztan (15) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Burgui / Burgi (2) | Burgui / Burgi › Pirineo | 17 |
| Forêt de Guesálaz / Gesalatz (2) | Guesálaz / Gesalatz › Tierra Estella | 17 |
| Forêt de Galar (2) | Galar › Comarca de Pamplona | 17 |
| Forêt de Uharte Arakil | Uharte Arakil › Sakana | 17 |
| Forêt de Roncal / Erronkari | Roncal / Erronkari › Pirineo | 17 |
| Forêt de Uztárroz / Uztarroze (2) | Uztárroz / Uztarroze › Pirineo | 17 |
| Forêt de Puente la Reina / Gares (2) | Puente la Reina / Gares › Valdizarbe-Novenera | 17 |
| Forêt de Valtierra (7) | Valtierra › Ribera | 17 |
| Forêt de Petilla de Aragón (5) | Petilla de Aragón › Comarca de Sangüesa | 17 |
| Forêt de Baztan (58) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Caparroso (5) | Caparroso › Zona Media | 17 |
| Forêt de Sorlada | Sorlada › Tierra Estella | 17 |
| Forêt de Mendaza (7) | Mendaza › Tierra Estella | 17 |
| Forêt de Tudela (7) | Tudela › Ribera | 17 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (7) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 17 |
| Forêt de Esteribar (16) | Esteribar › Comarca de Pamplona | 17 |
| Forêt de Urraúl Bajo (7) | Izagaondoa › Prepirineo | 17 |
| Forêt de Azagra (7) | Azagra › Ribera Alta | 17 |
| Forêt de Obanos | Obanos › Valdizarbe-Novenera | 17 |
| Forêt de Güesa / Gorza (4) | Güesa / Gorza › Pirineo | 17 |
| Forêt de Ezcabarte (7) | Ezcabarte › Comarca de Pamplona | 17 |
| Forêt de Arce / Artzi (19) | Arce / Artzi › Prepirineo | 17 |
| Forêt de Mues (3) | Mues › Tierra Estella | 17 |
| Forêt de Altsasu / Alsasua (2) | Altsasu / Alsasua › Sakana | 17 |
| Forêt de Lesaka (8) | Lesaka › Baztan-Bidasoa | 17 |
| Forêt de Larraun (9) | Larraun › Larraun-Leitzaldea | 17 |
| Forêt de Larraun (14) | Larraun › Larraun-Leitzaldea | 17 |
| Forêt de Ituren | Ituren › Baztan-Bidasoa | 17 |
| Forêt de Baztan (282) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Esteribar (66) | Esteribar › Comarca de Pamplona | 17 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (11) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 17 |
| Forêt de Leitza (15) | Leitza › Larraun-Leitzaldea | 17 |
| Forêt de Anue (17) | Anue › Comarca de Pamplona | 17 |
| Forêt de Garde (21) | Garde › Pirineo | 17 |
| Forêt de Ibargoiti (25) | Ibargoiti › Prepirineo | 17 |
| Bois de Navascués / Nabaskoze (5) | Navascués / Nabaskoze › Pirineo | 17 |
| Bois de Lónguida / Longida (9) | Lónguida / Longida › Prepirineo | 17 |
| Bois de Ezprogui (2) | Ezprogui › Comarca de Sangüesa | 17 |
| Bois de Lerga (3) | Lerga › Comarca de Sangüesa | 17 |
| Bois de Ujué / Uxue (6) | Ujué / Uxue › Zona Media | 17 |
| Bois de Murillo el Cuende (4) | Murillo el Cuende › Zona Media | 17 |
| Bois de Urbasa mendia (7) | Urbasa mendia › Sakana | 17 |
| Bois de Guesálaz / Gesalatz (5) | Guesálaz / Gesalatz › Tierra Estella | 17 |
| Bois de Valle de Yerri / Deierri (50) | Valle de Yerri / Deierri › Tierra Estella | 17 |
| Bois de Baztan (85) | Baztan › Baztan-Bidasoa | 17 |
| Bois de Leitza (7) | Leitza › Larraun-Leitzaldea | 17 |
| Bois de Araitz (26) | Araitz › Larraun-Leitzaldea | 17 |
| Bois de Araitz (36) | Betelu › Larraun-Leitzaldea | 17 |
| Bois de Basaburua (10) | Basaburua › Larraun-Leitzaldea | 17 |
| Bois de Ultzama (30) | Ultzama › Comarca de Pamplona | 17 |
| Bois de Larraga (27) | Larraga › Valdizarbe-Novenera | 17 |
| Bois de Peralta / Azkoien (2) | Peralta / Azkoien › Ribera Alta | 17 |
| Bois de Peralta / Azkoien (11) | Peralta / Azkoien › Ribera Alta | 17 |
| Bois de Lazagurría (3) | Lazagurría › Tierra Estella | 17 |
| Bois de Sesma (3) | Sesma › Tierra Estella | 17 |
| Bois de Lerín (26) | Lerín › Tierra Estella | 17 |
| Forêt de Bera (95) | Bera › Baztan-Bidasoa | 17 |
| Forêt de Etxalar (89) | Etxalar › Baztan-Bidasoa | 17 |
| Forêt de Arantza (49) | Arantza › Baztan-Bidasoa | 17 |
| Forêt de Baztan (456) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Baztan (461) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Baztan (463) | Baztan › Baztan-Bidasoa | 17 |
| Forêt de Eratsun (28) | Eratsun › Baztan-Bidasoa | 17 |
| Bois de Funes (2) | Funes › Ribera Alta | 16 |
| Forêt de Ibargoiti (3) | Ibargoiti › Prepirineo | 16 |
| Forêt de Úcar | Úcar › Valdizarbe-Novenera | 16 |
| Forêt de Ibargoiti (5) | Ibargoiti › Prepirineo | 16 |
| Forêt de Garde | Garde › Pirineo | 16 |
| Forêt de Garaioa | Garaioa › Pirineo | 16 |
| Forêt de Olóriz / Oloritz (3) | Olóriz / Oloritz › Zona Media | 16 |
| Forêt de Juslapeña / Txulapain (3) | Juslapeña / Txulapain › Comarca de Pamplona | 16 |
| Forêt de Valle de Yerri / Deierri (4) | Valle de Yerri / Deierri › Tierra Estella | 16 |
| Forêt de Mélida (2) | Mélida › Zona Media | 16 |
| Forêt de Igúzquiza | Igúzquiza › Tierra Estella | 16 |
| Forêt de Zabalza / Zabaltza | Zabalza / Zabaltza › Comarca de Pamplona | 16 |
| Forêt de Ezprogui (6) | Ezprogui › Comarca de Sangüesa | 16 |
| Forêt de Navascués / Nabaskoze (11) | Navascués / Nabaskoze › Pirineo | 16 |
| Forêt de Basaburua (3) | Basaburua › Larraun-Leitzaldea | 16 |
| Forêt de Erro (19) | Erro › Pirineo | 16 |
| Forêt de Javier (11) | Javier › Comarca de Sangüesa | 16 |
| Forêt de Bera (8) | Bera › Baztan-Bidasoa | 16 |
| Bois de Baztan | Baztan › Baztan-Bidasoa | 16 |
| Forêt de Sunbilla (23) | Sunbilla › Baztan-Bidasoa | 16 |
| Forêt de Baztan (287) | Baztan › Baztan-Bidasoa | 16 |
| Bois de Petilla de Aragón (5) | Petilla de Aragón › Comarca de Sangüesa | 16 |
| Forêt de Baztan (421) | Baztan › Baztan-Bidasoa | 16 |
| Forêt de Valle de Elorz / Elortzibar (36) | Valle de Elorz / Elortzibar › Comarca de Pamplona | 16 |
| Forêt de Valle de Ollo / Ollaran (7) | Valle de Ollo / Ollaran › Comarca de Pamplona | 16 |
| Forêt de Cizur (25) | Cizur › Comarca de Pamplona | 16 |
| Forêt de Romanzado / Erromantzatua (9) | Romanzado / Erromantzatua › Comarca de Sangüesa | 16 |
| Forêt de Esteribar (158) | Esteribar › Comarca de Pamplona | 16 |
| Bois de Navascués / Nabaskoze (4) | Navascués / Nabaskoze › Pirineo | 16 |
| Bois de Urraúl Bajo (2) | Urraúl Bajo › Prepirineo | 16 |
| Bois de Javier (5) | Javier › Comarca de Sangüesa | 16 |
| Bois de Ujué / Uxue (43) | Ujué / Uxue › Zona Media | 16 |
| Bois de Guirguillano | Guirguillano › Valdizarbe-Novenera | 16 |
| Bois de Baztan (31) | Baztan › Baztan-Bidasoa | 16 |
| Bois de Baztan (108) | Baztan › Baztan-Bidasoa | 16 |
| Bois de Beintza-Labaien (10) | Beintza-Labaien › Baztan-Bidasoa | 16 |
| Bois de Arano (6) | Arano › Larraun-Leitzaldea | 16 |
| Bois de Aguilar de Codés (11) | Aguilar de Codés › Tierra Estella | 16 |
| Bois de Larraga (20) | Larraga › Valdizarbe-Novenera | 16 |
| Bois de Peralta / Azkoien (9) | Peralta / Azkoien › Ribera Alta | 16 |
| Bois de San Adrián (12) | San Adrián › Tierra Estella | 16 |
| Bois de Lazagurría (13) | Lazagurría › Tierra Estella | 16 |
| Forêt de Arce / Artzi (25) | Arce / Artzi › Prepirineo | 16 |
| Forêt de Bera (81) | Bera › Baztan-Bidasoa | 16 |
| Forêt de Lesaka (110) | Lesaka › Baztan-Bidasoa | 16 |
| Forêt de Baztan (458) | Baztan › Baztan-Bidasoa | 16 |
| Forêt de Saldias (12) | Saldias › Baztan-Bidasoa | 16 |
| Forêt de Eratsun (29) | Eratsun › Baztan-Bidasoa | 16 |
| Forêt de Goizueta (129) | Goizueta › Larraun-Leitzaldea | 16 |
| Forêt de Goizueta (140) | Goizueta › Larraun-Leitzaldea | 16 |
| Forêt de Baztan | Baztan › Baztan-Bidasoa | 15 |
| Forêt de Tudela (2) | Tudela › Ribera | 15 |
| Forêt de Azuelo | Azuelo › Tierra Estella | 15 |
| Forêt de Urroz Villa / Urrotz | Urroz Villa / Urrotz › Prepirineo | 15 |
| Forêt de Funes (5) | Funes › Ribera Alta | 15 |
| Forêt de Izagaondoa | Izagaondoa › Prepirineo | 15 |
| Forêt de Milagro (2) | Milagro › Ribera Alta | 15 |
| Forêt de Valle de Yerri / Deierri (2) | Valle de Yerri / Deierri › Tierra Estella | 15 |
| Forêt de Castillonuevo / Gazteluberri | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 15 |
| Forêt de Unzué / Untzue | Unzué / Untzue › Zona Media | 15 |
| Forêt de Urraúl Bajo (4) | Urraúl Bajo › Prepirineo | 15 |
| Forêt de Azagra (5) | Azagra › Ribera Alta | 15 |
| Forêt de Mendaza (6) | Mendaza › Tierra Estella | 15 |
| Forêt de Etayo | Etayo › Tierra Estella | 15 |
| Forêt de Pueyo / Puiu (2) | Pueyo / Puiu › Zona Media | 15 |
| Forêt de Baztan (78) | Baztan › Baztan-Bidasoa | 15 |
| Forêt de Tafalla (5) | Tafalla › Zona Media | 15 |
| Forêt de Petilla de Aragón (9) | Petilla de Aragón › Comarca de Sangüesa | 15 |
| Forêt de Navascués / Nabaskoze (10) | Navascués / Nabaskoze › Pirineo | 15 |
| Forêt de Javier (10) | Javier › Comarca de Sangüesa | 15 |
| Forêt de Villafranca (4) | Villafranca › Ribera Alta | 15 |
| Forêt de Burgui / Burgi (6) | Burgui / Burgi › Pirineo | 15 |
| Forêt de Cizur (2) | Cizur › Comarca de Pamplona | 15 |
| Forêt de Lesaka (10) | Lesaka › Baztan-Bidasoa | 15 |
| Forêt de Etxalar (67) | Etxalar › Baztan-Bidasoa | 15 |
| Bois de Ochagavía / Otsagabia (5) | Ochagavía / Otsagabia › Pirineo | 15 |
| Forêt de Cendea de Olza / Oltza Zendea (10) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 15 |
| Forêt de Galar (30) | Galar › Comarca de Pamplona | 15 |
| Forêt de Valle de Egüés / Eguesibar (70) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 15 |
| Forêt de Goizueta (109) | Goizueta › Larraun-Leitzaldea | 15 |
| Forêt de Ibargoiti (13) | Ibargoiti › Prepirineo | 15 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (67) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 15 |
| Forêt de Tudela (31) | Tudela › Ribera | 15 |
| Forêt de Erro (27) | Erro › Pirineo | 15 |
| Bois de Urraúl Alto (3) | Urraúl Alto › Prepirineo | 15 |
| Bois de Javier (7) | Javier › Comarca de Sangüesa | 15 |
| Bois de San Martín de Unx (2) | San Martín de Unx › Zona Media | 15 |
| Bois de Pitillas (3) | Pitillas › Zona Media | 15 |
| Bois de Murillo el Fruto (11) | Murillo el Fruto › Zona Media | 15 |
| Bois de Obanos | Obanos › Valdizarbe-Novenera | 15 |
| Bois de Valle de Ollo / Ollaran | Valle de Ollo / Ollaran › Comarca de Pamplona | 15 |
| Bois de Carcastillo (32) | Carcastillo › Zona Media | 15 |
| Bois de Mélida (3) | Mélida › Zona Media | 15 |
| Bois de Caparroso (7) | Caparroso › Zona Media | 15 |
| Bois de Guesálaz / Gesalatz (3) | Guesálaz / Gesalatz › Tierra Estella | 15 |
| Bois de Baztan (51) | Baztan › Baztan-Bidasoa | 15 |
| Bois de Baztan (103) | Baztan › Baztan-Bidasoa | 15 |
| Bois de Arano | Arano › Larraun-Leitzaldea | 15 |
| Bois de Larraun (6) | Larraun › Larraun-Leitzaldea | 15 |
| Bois de Larraun (24) | Larraun › Larraun-Leitzaldea | 15 |
| Bois de Mendaza (8) | Mendaza › Tierra Estella | 15 |
| Bois de Igúzquiza (4) | Igúzquiza › Tierra Estella | 15 |
| Bois de Etayo (2) | Etayo › Tierra Estella | 15 |
| Bois de Aras (7) | Aras › Tierra Estella | 15 |
| Bois de Oteiza (28) | Oteiza › Tierra Estella | 15 |
| Bois de Lodosa (5) | Lodosa › Tierra Estella | 15 |
| Sorginaritzaga | Orreaga / Roncesvalles › Pirineo | 15 |
| Bois de Sesma (27) | Sesma › Tierra Estella | 15 |
| Forêt de Isaba / Izaba (92) | Isaba / Izaba › Pirineo | 15 |
| Forêt de Isaba / Izaba (98) | Isaba / Izaba › Pirineo | 15 |
| Forêt de Fitero (39) | Fitero › Ribera | 15 |
| Forêt de Arguedas (67) | Arguedas › Ribera | 15 |
| Forêt de Tudela (49) | Tudela › Ribera | 15 |
| Forêt de Lesaka (87) | Lesaka › Baztan-Bidasoa | 15 |
| Parc de Pamplona / Iruña (11) | Pamplona / Iruña › Comarca de Pamplona | 14 |
| Bois de Milagro | Milagro › Ribera Alta | 14 |
| Forêt de Valtierra | Valtierra › Ribera | 14 |
| Forêt de Bargota | Bargota › Tierra Estella | 14 |
| Forêt de Isaba / Izaba (15) | Isaba / Izaba › Pirineo | 14 |
| Forêt de Urbasa mendia | Urbasa mendia › Sakana | 14 |
| Forêt de Ergoiena | Ergoiena › Sakana | 14 |
| Forêt de Cáseda (2) | Cáseda › Comarca de Sangüesa | 14 |
| Forêt de Lana | Lana › Tierra Estella | 14 |
| Forêt de Ezprogui (2) | Ezprogui › Comarca de Sangüesa | 14 |
| Forêt de Leitza (4) | Leitza › Larraun-Leitzaldea | 14 |
| Forêt de Arce / Artzi (7) | Arce / Artzi › Prepirineo | 14 |
| Forêt de Genevilla | Genevilla › Tierra Estella | 14 |
| Forêt de Navascués / Nabaskoze (4) | Navascués / Nabaskoze › Pirineo | 14 |
| Forêt de Tudela (4) | Tudela › Ribera | 14 |
| Forêt de Erro (8) | Erro › Pirineo | 14 |
| Bois de Ochagavía / Otsagabia (2) | Ochagavía / Otsagabia › Pirineo | 14 |
| Forêt de Carcastillo (4) | Carcastillo › Zona Media | 14 |
| Forêt de Mendavia (3) | Mendavia › Tierra Estella | 14 |
| Forêt de Legarda | Legarda › Valdizarbe-Novenera | 14 |
| Forêt de Mendigorria (2) | Mendigorria › Valdizarbe-Novenera | 14 |
| Forêt de Goizueta (10) | Goizueta › Larraun-Leitzaldea | 14 |
| Forêt de Valle de Yerri / Deierri (13) | Valle de Yerri / Deierri › Tierra Estella | 14 |
| Bois de Ezcabarte | Ezcabarte › Comarca de Pamplona | 14 |
| Forêt de Arantza (25) | Arantza › Baztan-Bidasoa | 14 |
| Forêt de Oláibar (9) | Oláibar › Comarca de Pamplona | 14 |
| Forêt de Valle de Elorz / Elortzibar (17) | Valle de Elorz / Elortzibar › Comarca de Pamplona | 14 |
| Forêt de Valle de Egüés / Eguesibar (74) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 14 |
| Forêt de Lumbier (11) | Lumbier › Comarca de Sangüesa | 14 |
| Forêt de Esteribar (95) | Esteribar › Comarca de Pamplona | 14 |
| Forêt de Petilla de Aragón (36) | Petilla de Aragón › Comarca de Sangüesa | 14 |
| Forêt de Esteribar (155) | Esteribar › Comarca de Pamplona | 14 |
| Forêt de Ibargoiti (35) | Ibargoiti › Prepirineo | 14 |
| Bois de Lumbier | Lumbier › Comarca de Sangüesa | 14 |
| Bois de Urraúl Alto | Urraúl Alto › Prepirineo | 14 |
| Bois de Urraúl Alto (2) | Urraúl Alto › Prepirineo | 14 |
| Bois de Unciti (2) | Izagaondoa › Prepirineo | 14 |
| Bois de Unciti (4) | Unciti › Prepirineo | 14 |
| Bois de Izagaondoa (8) | Izagaondoa › Prepirineo | 14 |
| Bois de Urraúl Bajo (11) | Urraúl Bajo › Prepirineo | 14 |
| Bois de Pitillas (4) | Pitillas › Zona Media | 14 |
| Bois de Artajona | Artajona › Valdizarbe-Novenera | 14 |
| Bois de Tafalla (25) | Tafalla › Zona Media | 14 |
| Forêt de Larraga (7) | Larraga › Valdizarbe-Novenera | 14 |
| Bois de Añorbe | Añorbe › Valdizarbe-Novenera | 14 |
| Bois de Olóriz / Oloritz (27) | Olóriz / Oloritz › Zona Media | 14 |
| Bois de Olóriz / Oloritz (30) | Olóriz / Oloritz › Zona Media | 14 |
| Bois de Valle de Ollo / Ollaran (2) | Valle de Ollo / Ollaran › Comarca de Pamplona | 14 |
| Bois de Valle de Yerri / Deierri (65) | Valle de Yerri / Deierri › Tierra Estella | 14 |
| Bois de Baztan (43) | Baztan › Baztan-Bidasoa | 14 |
| Bois de Ituren (2) | Ituren › Baztan-Bidasoa | 14 |
| Bois de Arano (8) | Arano › Larraun-Leitzaldea | 14 |
| Bois de Goizueta (3) | Goizueta › Larraun-Leitzaldea | 14 |
| Bois de Areso (5) | Areso › Larraun-Leitzaldea | 14 |
| Bois de Leitza (15) | Leitza › Larraun-Leitzaldea | 14 |
| Bois de Larraun (12) | Larraun › Larraun-Leitzaldea | 14 |
| Bois de Aguilar de Codés (3) | Aguilar de Codés › Tierra Estella | 14 |
| Bois de Sartaguda | Sartaguda › Tierra Estella | 14 |
| Bois de Mendavia (29) | Mendavia › Tierra Estella | 14 |
| Bois de Cárcar (5) | Cárcar › Tierra Estella | 14 |
| Forêt de Arantza (46) | Arantza › Baztan-Bidasoa | 14 |
| Forêt de Etxalar (96) | Etxalar › Baztan-Bidasoa | 14 |
| Forêt de Ituren (45) | Ituren › Baztan-Bidasoa | 14 |
| Forêt de Goizueta (130) | Goizueta › Larraun-Leitzaldea | 14 |
| Bois de Lerín (29) | Lerín › Tierra Estella | 14 |
| Forêt de Zabalza / Zabaltza (11) | Zabalza / Zabaltza › Comarca de Pamplona | 14 |
| Bois de Ezprogui (5) | Ezprogui › Comarca de Sangüesa | 14 |
| Forêt de Bardenas Reales (2) | Bardenas Reales › Ribera | 13 |
| Forêt de Urraúl Bajo (2) | Urraúl Bajo › Prepirineo | 13 |
| Forêt de Valtierra (4) | Valtierra › Ribera | 13 |
| Forêt de San Adrián (4) | San Adrián › Tierra Estella | 13 |
| Forêt de Mendigorria | Mendigorria › Valdizarbe-Novenera | 13 |
| Forêt de Murillo el Fruto | Murillo el Fruto › Zona Media | 13 |
| Forêt de Baztan (34) | Baztan › Baztan-Bidasoa | 13 |
| Forêt de Sangüesa / Zangoza (3) | Sangüesa / Zangoza › Comarca de Sangüesa | 13 |
| Forêt de Castillonuevo / Gazteluberri (3) | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 13 |
| Forêt de Baztan (63) | Baztan › Baztan-Bidasoa | 13 |
| Forêt de Ezprogui (5) | Ezprogui › Comarca de Sangüesa | 13 |
| Forêt de Juslapeña / Txulapain (4) | Juslapeña / Txulapain › Comarca de Pamplona | 13 |
| Forêt de Valle de Yerri / Deierri (6) | Valle de Yerri / Deierri › Tierra Estella | 13 |
| Forêt de Arguedas (3) | Arguedas › Ribera | 13 |
| Forêt de Juslapeña / Txulapain (6) | Juslapeña / Txulapain › Comarca de Pamplona | 13 |
| Forêt de Tudela (8) | Tudela › Ribera | 13 |
| Forêt de Mendavia (4) | Mendavia › Tierra Estella | 13 |
| Forêt de Baztan (100) | Baztan › Baztan-Bidasoa | 13 |
| Forêt de Erro (21) | Erro › Pirineo | 13 |
| Forêt de Luzaide / Valcarlos (30) | Luzaide / Valcarlos › Pirineo | 13 |
| Forêt de Ultzama (3) | Ultzama › Comarca de Pamplona | 13 |
| Bois de Lesaka (4) | Lesaka › Baztan-Bidasoa | 13 |
| Forêt de Baztan (119) | Baztan › Baztan-Bidasoa | 13 |
| Forêt de Ezcabarte (14) | Ezcabarte › Comarca de Pamplona | 13 |
| Forêt de Sangüesa / Zangoza (89) | Sangüesa / Zangoza › Comarca de Sangüesa | 13 |
| Forêt de Tiebas-Muruarte de Reta (6) | Tiebas-Muruarte de Reta › Comarca de Pamplona | 13 |
| Forêt de Baztan (436) | Baztan › Baztan-Bidasoa | 13 |
| Forêt de Arakil (47) | Arakil › Sakana | 13 |
| Forêt de Petilla de Aragón (25) | Petilla de Aragón › Comarca de Sangüesa | 13 |
| Forêt de Yesa (30) | Yesa › Comarca de Sangüesa | 13 |
| Forêt de Cendea de Olza / Oltza Zendea (26) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 13 |
| Forêt de Arguedas (21) | Arguedas › Ribera | 13 |
| Forêt de Valtierra (19) | Valtierra › Ribera | 13 |
| Forêt de Altsasu / Alsasua (39) | Altsasu / Alsasua › Sakana | 13 |
| Bois de Lónguida / Longida (2) | Lónguida / Longida › Prepirineo | 13 |
| Bois de Arce / Artzi (8) | Arce / Artzi › Prepirineo | 13 |
| Forêt de Urraúl Alto (13) | Urraúl Alto › Prepirineo | 13 |
| Bois de Urraúl Bajo (7) | Urraúl Bajo › Prepirineo | 13 |
| Bois de Cáseda (8) | Cáseda › Comarca de Sangüesa | 13 |
| Bois de Gallipienzo / Galipentzu (8) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 13 |
| Bois de Aibar / Oibar (2) | Aibar / Oibar › Comarca de Sangüesa | 13 |
| Bois de Santacara (5) | Santacara › Zona Media | 13 |
| Bois de Larraga (2) | Larraga › Valdizarbe-Novenera | 13 |
| Bois de Larraga (5) | Larraga › Valdizarbe-Novenera | 13 |
| Bois de Artajona (2) | Artajona › Valdizarbe-Novenera | 13 |
| Bois de Tafalla (28) | Tafalla › Zona Media | 13 |
| Bois de Leoz / Leotz (7) | Leoz / Leotz › Zona Media | 13 |
| Bois de Pueyo / Puiu (11) | Pueyo / Puiu › Zona Media | 13 |
| Bois de Puente la Reina / Gares (13) | Puente la Reina / Gares › Valdizarbe-Novenera | 13 |
| Bois de Artajona (31) | Artajona › Valdizarbe-Novenera | 13 |
| Bois de Murillo el Cuende (11) | Murillo el Cuende › Zona Media | 13 |
| Bois de Murillo el Cuende (16) | Murillo el Cuende › Zona Media | 13 |
| Bois de Valle de Ollo / Ollaran (4) | Valle de Ollo / Ollaran › Comarca de Pamplona | 13 |
| Bois de Baztan (29) | Baztan › Baztan-Bidasoa | 13 |
| Bois de Ezkurra | Ezkurra › Baztan-Bidasoa | 13 |
| Bois de Areso (2) | Areso › Larraun-Leitzaldea | 13 |
| Bois de Allín / Allin | Allín / Allin › Tierra Estella | 13 |
| Bois de Metauten (3) | Metauten › Tierra Estella | 13 |
| Bois de Sansol (5) | Sansol › Tierra Estella | 13 |
| Bois de Aguilar de Codés (12) | Aguilar de Codés › Tierra Estella | 13 |
| Bois de Aberin | Aberin › Tierra Estella | 13 |
| Bois de Andosilla (7) | Andosilla › Tierra Estella | 13 |
| Bois de Lazagurría (8) | Lazagurría › Tierra Estella | 13 |
| Bois de Lerín (24) | Lerín › Tierra Estella | 13 |
| Bois de Sesma (10) | Sesma › Tierra Estella | 13 |
| Forêt de Ablitas (7) | Ablitas › Ribera | 13 |
| Forêt de Fitero (59) | Fitero › Ribera | 13 |
| Forêt de Larraona | Larraona › Tierra Estella | 13 |
| Forêt de Sunbilla (52) | Sunbilla › Baztan-Bidasoa | 13 |
| Forêt de Zubieta (42) | Zubieta › Baztan-Bidasoa | 13 |
| Forêt de Irurtzun (12) | Irurtzun › Sakana | 13 |
| Forêt de Ochagavía / Otsagabia (37) | Ochagavía / Otsagabia › Pirineo | 13 |
| Forêt de Galar (64) | Galar › Comarca de Pamplona | 13 |
| Bois de Olite / Erriberri (4) | Olite / Erriberri › Zona Media | 13 |
| Forêt de Corella (42) | Corella › Ribera | 13 |
| Forêt de Larraga | Larraga › Valdizarbe-Novenera | 12 |
| Forêt de Lodosa | Lodosa › Tierra Estella | 12 |
| Forêt de Olazti / Olazagutía | Olazti / Olazagutía › Sakana | 12 |
| Forêt de Corella | Corella › Ribera | 12 |
| Forêt de Murillo el Cuende | Murillo el Cuende › Zona Media | 12 |
| Forêt de Ezcabarte (2) | Ezcabarte › Comarca de Pamplona | 12 |
| Forêt de Baztan (37) | Baztan › Baztan-Bidasoa | 12 |
| Forêt de Monreal / Elo | Monreal / Elo › Prepirineo | 12 |
| Forêt de Viana (2) | Viana › Tierra Estella | 12 |
| Forêt de Leitza (6) | Leitza › Larraun-Leitzaldea | 12 |
| Forêt de Lakuntza | Lakuntza › Sakana | 12 |
| Forêt de Lapoblación (2) | Lapoblación › Tierra Estella | 12 |
| Forêt de Azuelo (5) | Azuelo › Tierra Estella | 12 |
| Forêt de Abaurregaina / Abaurrea Alta | Abaurregaina / Abaurrea Alta › Pirineo | 12 |
| Forêt de Lónguida / Longida (5) | Lónguida / Longida › Prepirineo | 12 |
| Forêt de Mendigorria (3) | Mendigorria › Valdizarbe-Novenera | 12 |
| Forêt de Zúñiga (2) | Zúñiga › Tierra Estella | 12 |
| Forêt de Caparroso (8) | Caparroso › Zona Media | 12 |
| Forêt de Azagra (8) | Azagra › Ribera Alta | 12 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (10) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 12 |
| Forêt de Aranguren (2) | Aranguren › Comarca de Pamplona | 12 |
| Forêt de Aralar mendia | Etxarri Aranatz › Sakana | 12 |
| Forêt de Esteribar (21) | Esteribar › Comarca de Pamplona | 12 |
| Forêt de Ultzama (4) | Ultzama › Comarca de Pamplona | 12 |
| Forêt de Baztan (169) | Baztan › Baztan-Bidasoa | 12 |
| Bois de Ochagavía / Otsagabia (9) | Ochagavía / Otsagabia › Pirineo | 12 |
| Bois de Etxauri | Etxauri › Comarca de Pamplona | 12 |
| Forêt de Belascoáin (2) | Belascoáin › Comarca de Pamplona | 12 |
| Forêt de Aranguren (15) | Aranguren › Comarca de Pamplona | 12 |
| Forêt de Ezcabarte (35) | Ezcabarte › Comarca de Pamplona | 12 |
| Forêt de Sangüesa / Zangoza (22) | Sangüesa / Zangoza › Comarca de Sangüesa | 12 |
| Forêt de Esteribar (77) | Esteribar › Comarca de Pamplona | 12 |
| Forêt de Arakil (24) | Arakil › Sakana | 12 |
| Forêt de Uharte Arakil (6) | Uharte Arakil › Sakana | 12 |
| Forêt de Beintza-Labaien (2) | Beintza-Labaien › Baztan-Bidasoa | 12 |
| Forêt de Romanzado / Erromantzatua (8) | Romanzado / Erromantzatua › Comarca de Sangüesa | 12 |
| Forêt de Romanzado / Erromantzatua (12) | Romanzado / Erromantzatua › Comarca de Sangüesa | 12 |
| Forêt de Ibargoiti (45) | Ibargoiti › Prepirineo | 12 |
| Bois de Romanzado / Erromantzatua (3) | Romanzado / Erromantzatua › Comarca de Sangüesa | 12 |
| Bois de Vidángoz / Bidankoze (3) | Vidángoz / Bidankoze › Pirineo | 12 |
| Bois de Cáseda (11) | Cáseda › Comarca de Sangüesa | 12 |
| Bois de Ujué / Uxue (11) | Ujué / Uxue › Zona Media | 12 |
| Bois de Ujué / Uxue (16) | Ujué / Uxue › Zona Media | 12 |
| Bois de Ujué / Uxue (19) | Ujué / Uxue › Zona Media | 12 |
| Bois de Ujué / Uxue (50) | Ujué / Uxue › Zona Media | 12 |
| Bois de Tafalla (11) | Tafalla › Zona Media | 12 |
| Bois de Marcilla | Marcilla › Ribera Alta | 12 |
| Bois de Artajona (6) | Artajona › Valdizarbe-Novenera | 12 |
| Forêt de Berbinzana (13) | Berbinzana › Valdizarbe-Novenera | 12 |
| Bois de Olóriz / Oloritz (14) | Olóriz / Oloritz › Zona Media | 12 |
| Bois de Artajona (36) | Artajona › Valdizarbe-Novenera | 12 |
| Bois de Valle de Yerri / Deierri (5) | Valle de Yerri / Deierri › Tierra Estella | 12 |
| Bois de Valle de Yerri / Deierri (53) | Valle de Yerri / Deierri › Tierra Estella | 12 |
| Bois de Baztan (62) | Baztan › Baztan-Bidasoa | 12 |
| Bois de Baztan (70) | Baztan › Baztan-Bidasoa | 12 |
| Bois de Goizueta (2) | Goizueta › Larraun-Leitzaldea | 12 |
| Bois de Larraun (13) | Larraun › Larraun-Leitzaldea | 12 |
| Bois de Larraun (26) | Larraun › Larraun-Leitzaldea | 12 |
| Bois de Basaburua (6) | Basaburua › Larraun-Leitzaldea | 12 |
| Bois de Basaburua (17) | Basaburua › Larraun-Leitzaldea | 12 |
| Bois de Ultzama (29) | Ultzama › Comarca de Pamplona | 12 |
| Bois de Desojo (2) | Desojo › Tierra Estella | 12 |
| Bois de Desojo (3) | Desojo › Tierra Estella | 12 |
| Bois de Desojo (4) | Desojo › Tierra Estella | 12 |
| Bois de Torralba del Río (6) | Torralba del Río › Tierra Estella | 12 |
| Bois de Aras (18) | Aras › Tierra Estella | 12 |
| Bois de Peralta / Azkoien (5) | Peralta / Azkoien › Ribera Alta | 12 |
| Bois de Mendavia (19) | Mendavia › Tierra Estella | 12 |
| Bois de Allo (2) | Allo › Tierra Estella | 12 |
| Forêt de Isaba / Izaba (105) | Isaba / Izaba › Pirineo | 12 |
| Forêt de Uztárroz / Uztarroze (8) | Uztárroz / Uztarroze › Pirineo | 12 |
| Forêt de Fitero (29) | Fitero › Ribera | 12 |
| Forêt de Valtierra (26) | Valtierra › Ribera | 12 |
| Forêt de Valtierra (33) | Valtierra › Ribera | 12 |
| Forêt de Corella (13) | Corella › Ribera | 12 |
| Forêt de Bera (88) | Bera › Baztan-Bidasoa | 12 |
| Forêt de Lesaka (105) | Lesaka › Baztan-Bidasoa | 12 |
| Forêt de Bera (100) | Bera › Baztan-Bidasoa | 12 |
| Forêt de Baztan (466) | Baztan › Baztan-Bidasoa | 12 |
| Forêt de Baztan (473) | Baztan › Baztan-Bidasoa | 12 |
| Forêt de Berrioplano / Berriobeiti (28) | Berrioplano / Berriobeiti › Comarca de Pamplona | 12 |
| Forêt de Lantz (4) | Lantz › Comarca de Pamplona | 12 |
| Bois de San Adrián (2) | San Adrián › Tierra Estella | 11 |
| Forêt de Abáigar | Abáigar › Tierra Estella | 11 |
| Forêt de Tafalla (2) | Tafalla › Zona Media | 11 |
| Forêt de Ujué / Uxue (4) | Ujué / Uxue › Zona Media | 11 |
| Forêt de Goizueta (4) | Goizueta › Larraun-Leitzaldea | 11 |
| Forêt de Corella (2) | Corella › Ribera | 11 |
| Forêt de Cabanillas | Cabanillas › Ribera | 11 |
| Forêt de Juslapeña / Txulapain (5) | Juslapeña / Txulapain › Comarca de Pamplona | 11 |
| Forêt de San Adrián (5) | San Adrián › Tierra Estella | 11 |
| Forêt de Navascués / Nabaskoze (8) | Navascués / Nabaskoze › Pirineo | 11 |
| Forêt de Luzaide / Valcarlos (23) | Luzaide / Valcarlos › Pirineo | 11 |
| Forêt de Villafranca (6) | Villafranca › Ribera Alta | 11 |
| Forêt de Burgui / Burgi (8) | Burgui / Burgi › Pirineo | 11 |
| Forêt de Unzué / Untzue (4) | Unzué / Untzue › Zona Media | 11 |
| Forêt de Baztan (114) | Baztan › Baztan-Bidasoa | 11 |
| Forêt de Milagro (8) | Milagro › Ribera Alta | 11 |
| Forêt de Lesaka (7) | Lesaka › Baztan-Bidasoa | 11 |
| Forêt de Valle de Elorz / Elortzibar (2) | Valle de Elorz / Elortzibar › Comarca de Pamplona | 11 |
| Forêt de Lesaka (12) | Lesaka › Baztan-Bidasoa | 11 |
| Forêt de Bera (17) | Bera › Baztan-Bidasoa | 11 |
| Bois de Baztan (11) | Baztan › Baztan-Bidasoa | 11 |
| Forêt de Doneztebe / Santesteban (3) | Doneztebe / Santesteban › Baztan-Bidasoa | 11 |
| Forêt de Baztan (274) | Baztan › Baztan-Bidasoa | 11 |
| Forêt de Areso (11) | Areso › Larraun-Leitzaldea | 11 |
| Bois de Ezcabarte (4) | Ezcabarte › Comarca de Pamplona | 11 |
| Forêt de Ezcabarte (9) | Ezcabarte › Comarca de Pamplona | 11 |
| Forêt de Esteribar (24) | Esteribar › Comarca de Pamplona | 11 |
| Forêt de Arce / Artzi (21) | Arce / Artzi › Prepirineo | 11 |
| Forêt de Esteribar (55) | Esteribar › Comarca de Pamplona | 11 |
| Forêt de Baztan (428) | Baztan › Baztan-Bidasoa | 11 |
| Forêt de Iza / Itza (71) | Iza / Itza › Comarca de Pamplona | 11 |
| Forêt de Cendea de Olza / Oltza Zendea (37) | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 11 |
| Forêt de Petilla de Aragón (29) | Petilla de Aragón › Comarca de Sangüesa | 11 |
| Forêt de Etxarri Aranatz (9) | Etxarri Aranatz › Sakana | 11 |
| Forêt de Anue (6) | Anue › Comarca de Pamplona | 11 |
| Forêt de Urroz Villa / Urrotz (5) | Urroz Villa / Urrotz › Prepirineo | 11 |
| Forêt de Esteribar (159) | Esteribar › Comarca de Pamplona | 11 |
| Forêt de Arguedas (18) | Arguedas › Ribera | 11 |
| Forêt de Ibargoiti (38) | Ibargoiti › Prepirineo | 11 |
| Forêt de Imotz (5) | Imotz › Larraun-Leitzaldea | 11 |
| Forêt de Imotz (6) | Imotz › Larraun-Leitzaldea | 11 |
| Bois de Falces | Falces › Ribera Alta | 11 |
| Bois de Navascués / Nabaskoze (20) | Navascués / Nabaskoze › Pirineo | 11 |
| Bois de Urraúl Bajo (4) | Urraúl Bajo › Prepirineo | 11 |
| Forêt de Lerín (7) | Lerín › Tierra Estella | 11 |
| Bois de Izagaondoa | Izagaondoa › Prepirineo | 11 |
| Bois de Ujué / Uxue (15) | Ujué / Uxue › Zona Media | 11 |
| Bois de Ujué / Uxue (46) | Ujué / Uxue › Zona Media | 11 |
| Bois de Murillo el Fruto (9) | Murillo el Fruto › Zona Media | 11 |
| Bois de Ujué / Uxue (51) | Ujué / Uxue › Zona Media | 11 |
| Bois de Santacara (14) | Santacara › Zona Media | 11 |
| Bois de Unzué / Untzue (9) | Unzué / Untzue › Zona Media | 11 |
| Bois de Mendigorria | Mendigorria › Valdizarbe-Novenera | 11 |
| Bois de Carcastillo (26) | Carcastillo › Zona Media | 11 |
| Bois de Carcastillo (39) | Carcastillo › Zona Media | 11 |
| Bois de Murillo el Cuende (19) | Murillo el Cuende › Zona Media | 11 |
| Bois de Mélida (4) | Mélida › Zona Media | 11 |
| Bois de Guesálaz / Gesalatz (6) | Guesálaz / Gesalatz › Tierra Estella | 11 |
| Bois de Baztan (69) | Baztan › Baztan-Bidasoa | 11 |
| Bois de Saldias (2) | Saldias › Baztan-Bidasoa | 11 |
| Bois de Leitza (24) | Leitza › Larraun-Leitzaldea | 11 |
| Bois de Araitz (27) | Araitz › Larraun-Leitzaldea | 11 |
| Bois de Araitz (29) | Araitz › Larraun-Leitzaldea | 11 |
| Bois de Lekunberri | Lekunberri › Larraun-Leitzaldea | 11 |
| Bois de Larraun (30) | Larraun › Larraun-Leitzaldea | 11 |
| Bois de Ultzama (15) | Ultzama › Comarca de Pamplona | 11 |
| Bois de Basaburua (18) | Basaburua › Larraun-Leitzaldea | 11 |
| Bois de Villamayor de Monjardín | Villamayor de Monjardín › Tierra Estella | 11 |
| Bois de Mendigorria (11) | Mendigorria › Valdizarbe-Novenera | 11 |
| Bois de Larraga (28) | Larraga › Valdizarbe-Novenera | 11 |
| Bois de Lerín (13) | Lerín › Tierra Estella | 11 |
| Bois de Milagro (4) | Milagro › Ribera Alta | 11 |
| Bois de Mendavia (9) | Mendavia › Tierra Estella | 11 |
| Bois de Torres del Río (7) | Torres del Río › Tierra Estella | 11 |
| Bois de Sesma (20) | Sesma › Tierra Estella | 11 |
| Forêt de Hiriberri / Villanueva de Aezkoa (2) | Hiriberri / Villanueva de Aezkoa › Pirineo | 11 |
| Forêt de Isaba / Izaba (104) | Isaba / Izaba › Pirineo | 11 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu (7) | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 11 |
| Forêt de Arce / Artzi (24) | Arce / Artzi › Prepirineo | 11 |
| Forêt de Villafranca (26) | Villafranca › Ribera Alta | 11 |
| Forêt de Cadreita (2) | Cadreita › Ribera Alta | 11 |
| Forêt de Puente la Reina / Gares (8) | Puente la Reina / Gares › Valdizarbe-Novenera | 11 |
| Forêt de Tudela (120) | Tudela › Ribera | 11 |
| Forêt de Cabanillas (32) | Cabanillas › Ribera | 11 |
| Forêt de Ribaforada (3) | Ribaforada › Ribera | 11 |
| Forêt de Araitz (27) | Araitz › Larraun-Leitzaldea | 11 |
| Forêt de Goizueta (127) | Goizueta › Larraun-Leitzaldea | 11 |
| Forêt de Etxalar (93) | Etxalar › Baztan-Bidasoa | 11 |
| Forêt de Elgorriaga (20) | Elgorriaga › Baztan-Bidasoa | 11 |
| Forêt de Baztan (482) | Baztan › Baztan-Bidasoa | 11 |
| Forêt de Leitza (2) | Leitza › Larraun-Leitzaldea | 10 |
| Forêt de Mendaza (3) | Mendaza › Tierra Estella | 10 |
| Forêt de Valle de Yerri / Deierri (5) | Valle de Yerri / Deierri › Tierra Estella | 10 |
| Forêt de Isaba / Izaba (54) | Isaba / Izaba › Pirineo | 10 |
| Forêt de Zúñiga (3) | Zúñiga › Tierra Estella | 10 |
| Forêt de Ergoiena (4) | Ergoiena › Sakana | 10 |
| Forêt de Viana (10) | Viana › Tierra Estella | 10 |
| Forêt de Galar (22) | Galar › Comarca de Pamplona | 10 |
| Forêt de Falces (9) | Falces › Ribera Alta | 10 |
| Bois de Sangüesa / Zangoza (5) | Sangüesa / Zangoza › Comarca de Sangüesa | 10 |
| Forêt de Garde (9) | Garde › Pirineo | 10 |
| Bois de Sangüesa / Zangoza (6) | Sangüesa / Zangoza › Comarca de Sangüesa | 10 |
| Forêt de Ezcabarte (16) | Ezcabarte › Comarca de Pamplona | 10 |
| Forêt de Esteribar (37) | Esteribar › Comarca de Pamplona | 10 |
| Forêt de Valle de Egüés / Eguesibar (44) | Valle de Egüés / Eguesibar › Comarca de Pamplona | 10 |
| Forêt de Iza / Itza (12) | Iza / Itza › Comarca de Pamplona | 10 |
| Forêt de Arakil (32) | Arakil › Sakana | 10 |
| Forêt de Galar (51) | Galar › Comarca de Pamplona | 10 |
| Forêt de Iza / Itza (40) | Iza / Itza › Comarca de Pamplona | 10 |
| Forêt de Uharte Arakil (14) | Uharte Arakil › Sakana | 10 |
| Forêt de Zúñiga (18) | Zúñiga › Tierra Estella | 10 |
| Forêt de Ezkurra (46) | Ezkurra › Baztan-Bidasoa | 10 |
| Forêt de Goizueta (83) | Goizueta › Larraun-Leitzaldea | 10 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (54) | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 10 |
| Forêt de Odieta (12) | Odieta › Comarca de Pamplona | 10 |
| Forêt de Lumbier (20) | Lumbier › Comarca de Sangüesa | 10 |
| Bois de Navascués / Nabaskoze (10) | Navascués / Nabaskoze › Pirineo | 10 |
| Bois de Lónguida / Longida (8) | Lónguida / Longida › Prepirineo | 10 |
| Forêt de Lerín (4) | Lerín › Tierra Estella | 10 |
| Bois de Unciti | Unciti › Prepirineo | 10 |
| Bois de Gallipienzo / Galipentzu (15) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 10 |
| Bois de Gallipienzo / Galipentzu (17) | Gallipienzo / Galipentzu › Comarca de Sangüesa | 10 |
| Bois de Ujué / Uxue (3) | Ujué / Uxue › Zona Media | 10 |
| Bois de Ujué / Uxue (12) | Ujué / Uxue › Zona Media | 10 |
| Bois de Pitillas (14) | Pitillas › Zona Media | 10 |
| Bois de Tafalla (13) | Tafalla › Zona Media | 10 |
| Forêt de Berbinzana (11) | Berbinzana › Valdizarbe-Novenera | 10 |
| Bois de Artajona (15) | Artajona › Valdizarbe-Novenera | 10 |
| Bois de Añorbe (4) | Añorbe › Valdizarbe-Novenera | 10 |
| Bois de Olóriz / Oloritz (12) | Olóriz / Oloritz › Zona Media | 10 |
| Bois de Pueyo / Puiu (4) | Pueyo / Puiu › Zona Media | 10 |
| Bois de Puente la Reina / Gares (14) | Puente la Reina / Gares › Valdizarbe-Novenera | 10 |
| Bois de Artajona (19) | Artajona › Valdizarbe-Novenera | 10 |
| Bois de Santacara (18) | Santacara › Zona Media | 10 |
| Bois de Murillo el Cuende (21) | Murillo el Cuende › Zona Media | 10 |
| Bois de Urbasa mendia (12) | Urbasa mendia › Sakana | 10 |
| Bois de Val de Goñi / Goñerri (6) | Val de Goñi / Goñerri › Comarca de Pamplona | 10 |
| Bois de Guesálaz / Gesalatz (10) | Guesálaz / Gesalatz › Tierra Estella | 10 |
| Bois de Guesálaz / Gesalatz (21) | Guesálaz / Gesalatz › Tierra Estella | 10 |
| Bois de Cirauqui / Zirauki (3) | Cirauqui / Zirauki › Valdizarbe-Novenera | 10 |
| Bois de Valle de Yerri / Deierri (32) | Valle de Yerri / Deierri › Tierra Estella | 10 |
| Bois de Valle de Yerri / Deierri (34) | Valle de Yerri / Deierri › Tierra Estella | 10 |
| Bois de Abárzuza / Abartzuza (7) | Abárzuza / Abartzuza › Tierra Estella | 10 |
| Bois de Beintza-Labaien (8) | Beintza-Labaien › Baztan-Bidasoa | 10 |
| Bois de Leitza (20) | Leitza › Larraun-Leitzaldea | 10 |
| Bois de Leitza (25) | Leitza › Larraun-Leitzaldea | 10 |
| Bois de Larraun (10) | Larraun › Larraun-Leitzaldea | 10 |
| Bois de Ultzama (7) | Ultzama › Comarca de Pamplona | 10 |
| Bois de Ultzama (24) | Ultzama › Comarca de Pamplona | 10 |
| Bois de Genevilla | Genevilla › Tierra Estella | 10 |
| Bois de Allín / Allin (11) | Allín / Allin › Tierra Estella | 10 |
| Bois de Etayo (4) | Etayo › Tierra Estella | 10 |
| Bois de Aguilar de Codés (4) | Aguilar de Codés › Tierra Estella | 10 |
| Bois de Aguilar de Codés (10) | Aguilar de Codés › Tierra Estella | 10 |
| Bois de Viana (14) | Viana › Tierra Estella | 10 |
| Bois de Allo (5) | Allo › Tierra Estella | 10 |
| Bois de Allo (7) | Allo › Tierra Estella | 10 |
| Forêt de Abaurregaina / Abaurrea Alta (6) | Abaurregaina / Abaurrea Alta › Pirineo | 10 |
| Forêt de Uztárroz / Uztarroze (9) | Uztárroz / Uztarroze › Pirineo | 10 |
| Forêt de Uztárroz / Uztarroze (11) | Uztárroz / Uztarroze › Pirineo | 10 |
| Forêt de Marcilla (6) | Marcilla › Ribera Alta | 10 |
| Forêt de Villafranca (30) | Villafranca › Ribera Alta | 10 |
| Forêt de Arguedas (55) | Arguedas › Ribera | 10 |
| Forêt de Tudela (66) | Tudela › Ribera | 10 |
| Forêt de Tudela (130) | Tudela › Ribera | 10 |
| Forêt de Cabanillas (26) | Cabanillas › Ribera | 10 |
| Forêt de Corella (9) | Corella › Ribera | 10 |
| Forêt de Larraona (2) | Larraona › Tierra Estella | 10 |
| Bois de Araitz (41) | Araitz › Larraun-Leitzaldea | 10 |
| Parque Aranzadi | Pamplona / Iruña › Comarca de Pamplona | 10 |
| Forêt de Lesaka (107) | Lesaka › Baztan-Bidasoa | 10 |
| Forêt de Bertizarana (32) | Bertizarana › Baztan-Bidasoa | 10 |
| Forêt de Zubieta (39) | Zubieta › Baztan-Bidasoa | 10 |
| Forêt de Baztan (474) | Baztan › Baztan-Bidasoa | 10 |
| Forêt de Urdazubi / Urdax (28) | Urdazubi / Urdax › Baztan-Bidasoa | 10 |
| Forêt de Eratsun (30) | Eratsun › Baztan-Bidasoa | 10 |
| Forêt de Baztan (492) | Baztan › Baztan-Bidasoa | 10 |
| Forêt de Lantz (5) | Lantz › Comarca de Pamplona | 10 |
| Forêt de Cabredo (5) | Cabredo › Tierra Estella | 10 |
| Bois de Funes ⚠️ | Funes › Ribera Alta | 9 |
| Forêt de Bardenas Reales ⚠️ | Bardenas Reales › Ribera | 9 |
| Forêt de Marcilla ⚠️ | Marcilla › Ribera Alta | 9 |
| Forêt de Torralba del Río (2) ⚠️ | Torralba del Río › Tierra Estella | 9 |
| Forêt de Isaba / Izaba (40) ⚠️ | Isaba / Izaba › Pirineo | 9 |
| Forêt de Uharte Arakil (2) ⚠️ | Uharte Arakil › Sakana | 9 |
| Forêt de Fitero (7) ⚠️ | Fitero › Ribera | 9 |
| Forêt de Uterga (2) ⚠️ | Uterga › Valdizarbe-Novenera | 9 |
| Forêt de Lesaka (6) ⚠️ | Lesaka › Baztan-Bidasoa | 9 |
| Forêt de Uharte Arakil (4) ⚠️ | Uharte Arakil › Sakana | 9 |
| Forêt de Bera (47) ⚠️ | Bera › Baztan-Bidasoa | 9 |
| Forêt de Igantzi (21) ⚠️ | Igantzi › Baztan-Bidasoa | 9 |
| Forêt de Etxalar (47) ⚠️ | Etxalar › Baztan-Bidasoa | 9 |
| Forêt de Etxalar (53) ⚠️ | Etxalar › Baztan-Bidasoa | 9 |
| Forêt de Baztan (335) ⚠️ | Baztan › Baztan-Bidasoa | 9 |
| Bois de Petilla de Aragón (8) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 9 |
| Forêt de Arakil (4) ⚠️ | Arakil › Sakana | 9 |
| Forêt de Guirguillano (7) ⚠️ | Guirguillano › Valdizarbe-Novenera | 9 |
| Forêt de Ezcabarte (12) ⚠️ | Ezcabarte › Comarca de Pamplona | 9 |
| Forêt de Zabalza / Zabaltza (4) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 9 |
| Forêt de Oláibar (4) ⚠️ | Oláibar › Comarca de Pamplona | 9 |
| Forêt de Valle de Egüés / Eguesibar (37) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 9 |
| Forêt de Sangüesa / Zangoza (101) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 9 |
| Forêt de Valle de Egüés / Eguesibar (47) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 9 |
| Forêt de Valle de Egüés / Eguesibar (92) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 9 |
| Forêt de Esteribar (67) ⚠️ | Esteribar › Comarca de Pamplona | 9 |
| Forêt de Esteribar (84) ⚠️ | Esteribar › Comarca de Pamplona | 9 |
| Forêt de Uharte Arakil (9) ⚠️ | Uharte Arakil › Sakana | 9 |
| Forêt de Zúñiga (20) ⚠️ | Zúñiga › Tierra Estella | 9 |
| Forêt de Liédena (16) ⚠️ | Liédena › Comarca de Sangüesa | 9 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (14) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 9 |
| Forêt de Goizueta (35) ⚠️ | Goizueta › Larraun-Leitzaldea | 9 |
| Forêt de Petilla de Aragón (30) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 9 |
| Forêt de Goizueta (102) ⚠️ | Goizueta › Larraun-Leitzaldea | 9 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (59) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 9 |
| Forêt de Esteribar (163) ⚠️ | Esteribar › Comarca de Pamplona | 9 |
| Forêt de Lumbier (17) ⚠️ | Lumbier › Comarca de Sangüesa | 9 |
| Forêt de Biurrun-Olcoz (3) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 9 |
| Forêt de Ibargoiti (57) ⚠️ | Ibargoiti › Prepirineo | 9 |
| Bois de Aoiz / Agoitz (3) ⚠️ | Aoiz / Agoitz › Prepirineo | 9 |
| Bois de Aoiz / Agoitz (4) ⚠️ | Aoiz / Agoitz › Prepirineo | 9 |
| Bois de Arce / Artzi (4) ⚠️ | Arce / Artzi › Prepirineo | 9 |
| Forêt de Tafalla (17) ⚠️ | Tafalla › Zona Media | 9 |
| Forêt de Tafalla (21) ⚠️ | Tafalla › Zona Media | 9 |
| Forêt de Lerín (10) ⚠️ | Lerín › Tierra Estella | 9 |
| Bois de Lumbier (5) ⚠️ | Lumbier › Comarca de Sangüesa | 9 |
| Bois de Cáseda (3) ⚠️ | Cáseda › Comarca de Sangüesa | 9 |
| Bois de Murillo el Fruto (7) ⚠️ | Murillo el Fruto › Zona Media | 9 |
| Bois de Murillo el Fruto (8) ⚠️ | Murillo el Fruto › Zona Media | 9 |
| Bois de Tafalla (18) ⚠️ | Tafalla › Zona Media | 9 |
| Bois de Tirapu (4) ⚠️ | Tirapu › Valdizarbe-Novenera | 9 |
| Bois de Pueyo / Puiu (10) ⚠️ | Pueyo / Puiu › Zona Media | 9 |
| Bois de Leoz / Leotz (11) ⚠️ | Leoz / Leotz › Zona Media | 9 |
| Bois de Puente la Reina / Gares (2) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 9 |
| Bois de Obanos (3) ⚠️ | Obanos › Valdizarbe-Novenera | 9 |
| Bois de Obanos (5) ⚠️ | Obanos › Valdizarbe-Novenera | 9 |
| Bois de Añorbe (15) ⚠️ | Añorbe › Valdizarbe-Novenera | 9 |
| Bois de Carcastillo (8) ⚠️ | Carcastillo › Zona Media | 9 |
| Bois de Valle de Ollo / Ollaran (7) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 9 |
| Bois de Guesálaz / Gesalatz (18) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 9 |
| Bois de Guesálaz / Gesalatz (20) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 9 |
| Bois de Guirguillano (3) ⚠️ | Guirguillano › Valdizarbe-Novenera | 9 |
| Bois de Valle de Yerri / Deierri (9) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 9 |
| Bois de Valle de Yerri / Deierri (10) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 9 |
| Bois de Valle de Yerri / Deierri (36) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 9 |
| Bois de Baztan (49) ⚠️ | Baztan › Baztan-Bidasoa | 9 |
| Bois de Baztan (75) ⚠️ | Baztan › Baztan-Bidasoa | 9 |
| Bois de Baztan (79) ⚠️ | Baztan › Baztan-Bidasoa | 9 |
| Bois de Oiz (3) ⚠️ | Oiz › Baztan-Bidasoa | 9 |
| Bois de Ituren (3) ⚠️ | Ituren › Baztan-Bidasoa | 9 |
| Bois de Zubieta (5) ⚠️ | Zubieta › Baztan-Bidasoa | 9 |
| Bois de Arano (10) ⚠️ | Arano › Larraun-Leitzaldea | 9 |
| Bois de Areso (3) ⚠️ | Areso › Larraun-Leitzaldea | 9 |
| Bois de Larraun (22) ⚠️ | Larraun › Larraun-Leitzaldea | 9 |
| Bois de Metauten (6) ⚠️ | Metauten › Tierra Estella | 9 |
| Bois de Mues (3) ⚠️ | Mues › Tierra Estella | 9 |
| Bois de Armañanzas ⚠️ | Armañanzas › Tierra Estella | 9 |
| Bois de Viana (7) ⚠️ | Viana › Tierra Estella | 9 |
| Bois de Viana (16) ⚠️ | Viana › Tierra Estella | 9 |
| Bois de Oteiza (3) ⚠️ | Oteiza › Tierra Estella | 9 |
| Bois de Oteiza (31) ⚠️ | Oteiza › Tierra Estella | 9 |
| Bois de Lerín (4) ⚠️ | Lerín › Tierra Estella | 9 |
| Bois de Lerín (11) ⚠️ | Lerín › Tierra Estella | 9 |
| Bois de Funes (9) ⚠️ | Funes › Ribera Alta | 9 |
| Bois de Los Arcos (3) ⚠️ | Los Arcos › Tierra Estella | 9 |
| Bois de Los Arcos (4) ⚠️ | Los Arcos › Tierra Estella | 9 |
| Bois de Lerín (21) ⚠️ | Lerín › Tierra Estella | 9 |
| Bois de Arellano (2) ⚠️ | Arellano › Tierra Estella | 9 |
| Bois de Dicastillo (11) ⚠️ | Dicastillo › Tierra Estella | 9 |
| Forêt de Jaurrieta (16) ⚠️ | Jaurrieta › Pirineo | 9 |
| Forêt de Uztárroz / Uztarroze (12) ⚠️ | Uztárroz / Uztarroze › Pirineo | 9 |
| Forêt de Ezcároz / Ezkaroze (6) ⚠️ | Ezcároz / Ezkaroze › Pirineo | 9 |
| Forêt de Urraúl Alto (21) ⚠️ | Urraúl Alto › Prepirineo | 9 |
| Forêt de Viana (18) ⚠️ | Viana › Tierra Estella | 9 |
| Forêt de Villafranca (22) ⚠️ | Villafranca › Ribera Alta | 9 |
| Forêt de Villafranca (23) ⚠️ | Villafranca › Ribera Alta | 9 |
| Forêt de Valtierra (24) ⚠️ | Valtierra › Ribera | 9 |
| Forêt de Tudela (39) ⚠️ | Tudela › Ribera | 9 |
| Forêt de Castejón (10) ⚠️ | Castejón › Ribera | 9 |
| Forêt de Cabanillas (28) ⚠️ | Cabanillas › Ribera | 9 |
| Bois de Orbaizeta (3) ⚠️ | Orbaizeta › Pirineo | 9 |
| Forêt de Ribaforada (2) ⚠️ | Ribaforada › Ribera | 9 |
| Forêt de Ituren (44) ⚠️ | Ituren › Baztan-Bidasoa | 9 |
| Forêt de Baztan (484) ⚠️ | Baztan › Baztan-Bidasoa | 9 |
| Forêt de Urdazubi / Urdax (31) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 9 |
| Forêt de Ezkurra (52) ⚠️ | Ezkurra › Baztan-Bidasoa | 9 |
| Forêt de Etxarri Aranatz (21) ⚠️ | Etxarri Aranatz › Sakana | 9 |
| Parc de Burlada / Burlata (6) ⚠️ | Burlada / Burlata › Comarca de Pamplona | 9 |
| Forêt de Lapoblación ⚠️ | Lapoblación › Tierra Estella | 8 |
| Forêt de Bardenas Reales (11) ⚠️ | Bardenas Reales › Ribera | 8 |
| Forêt de Lodosa (2) ⚠️ | Lodosa › Tierra Estella | 8 |
| Forêt de Lesaka (5) ⚠️ | Lesaka › Baztan-Bidasoa | 8 |
| Forêt de Lesaka (16) ⚠️ | Lesaka › Baztan-Bidasoa | 8 |
| Forêt de Lesaka (20) ⚠️ | Lesaka › Baztan-Bidasoa | 8 |
| Forêt de Bera (49) ⚠️ | Bera › Baztan-Bidasoa | 8 |
| Forêt de Etxalar (37) ⚠️ | Etxalar › Baztan-Bidasoa | 8 |
| Forêt de Sunbilla (3) ⚠️ | Sunbilla › Baztan-Bidasoa | 8 |
| Forêt de Doneztebe / Santesteban (8) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 8 |
| Forêt de Bertizarana (9) ⚠️ | Bertizarana › Baztan-Bidasoa | 8 |
| Forêt de Baztan (304) ⚠️ | Baztan › Baztan-Bidasoa | 8 |
| Forêt de Viana (14) ⚠️ | Viana › Tierra Estella | 8 |
| Forêt de Olazti / Olazagutía (4) ⚠️ | Olazti / Olazagutía › Sakana | 8 |
| Forêt de Valle de Egüés / Eguesibar (14) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 8 |
| Forêt de Oláibar (3) ⚠️ | Oláibar › Comarca de Pamplona | 8 |
| Forêt de Esteribar (52) ⚠️ | Esteribar › Comarca de Pamplona | 8 |
| Forêt de Valle de Egüés / Eguesibar (48) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 8 |
| Forêt de Valle de Egüés / Eguesibar (60) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 8 |
| Forêt de Valle de Egüés / Eguesibar (76) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 8 |
| Forêt de Valle de Egüés / Eguesibar (78) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 8 |
| Forêt de Iza / Itza (36) ⚠️ | Iza / Itza › Comarca de Pamplona | 8 |
| Forêt de Yesa (11) ⚠️ | Yesa › Comarca de Sangüesa | 8 |
| Forêt de Orbaizeta (15) ⚠️ | Orbaizeta › Pirineo | 8 |
| Forêt de Urdazubi / Urdax (25) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 8 |
| Forêt de Galar (54) ⚠️ | Galar › Comarca de Pamplona | 8 |
| Forêt de Galar (58) ⚠️ | Galar › Comarca de Pamplona | 8 |
| Forêt de Iza / Itza (58) ⚠️ | Iza / Itza › Comarca de Pamplona | 8 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (15) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 8 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (16) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 8 |
| Forêt de Petilla de Aragón (35) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 8 |
| Forêt de Goizueta (113) ⚠️ | Goizueta › Larraun-Leitzaldea | 8 |
| Forêt de Goizueta (123) ⚠️ | Goizueta › Larraun-Leitzaldea | 8 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (58) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 8 |
| Forêt de Altsasu / Alsasua (11) ⚠️ | Altsasu / Alsasua › Sakana | 8 |
| Forêt de Romanzado / Erromantzatua (11) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 8 |
| Forêt de Altsasu / Alsasua (12) ⚠️ | Altsasu / Alsasua › Sakana | 8 |
| Forêt de Odieta (9) ⚠️ | Odieta › Comarca de Pamplona | 8 |
| Forêt de Urroz Villa / Urrotz (9) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 8 |
| Forêt de Izagaondoa (11) ⚠️ | Izagaondoa › Prepirineo | 8 |
| Forêt de Tafalla (9) ⚠️ | Tafalla › Zona Media | 8 |
| Forêt de Romanzado / Erromantzatua (16) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 8 |
| Forêt de Anue (22) ⚠️ | Anue › Comarca de Pamplona | 8 |
| Forêt de Anue (23) ⚠️ | Anue › Comarca de Pamplona | 8 |
| Forêt de Larraun (17) ⚠️ | Imotz › Larraun-Leitzaldea | 8 |
| Bois de Navascués / Nabaskoze (6) ⚠️ | Navascués / Nabaskoze › Pirineo | 8 |
| Bois de Lumbier (2) ⚠️ | Lumbier › Comarca de Sangüesa | 8 |
| Bois de Urraúl Bajo (5) ⚠️ | Urraúl Bajo › Prepirineo | 8 |
| Bois de Lónguida / Longida (3) ⚠️ | Lónguida / Longida › Prepirineo | 8 |
| Forêt de Tafalla (18) ⚠️ | Tafalla › Zona Media | 8 |
| Bois de Izagaondoa (6) ⚠️ | Izagaondoa › Prepirineo | 8 |
| Bois de Cáseda (12) ⚠️ | Cáseda › Comarca de Sangüesa | 8 |
| Bois de Carcastillo ⚠️ | Carcastillo › Zona Media | 8 |
| Bois de Aibar / Oibar ⚠️ | Aibar / Oibar › Comarca de Sangüesa | 8 |
| Bois de Tafalla ⚠️ | Tafalla › Zona Media | 8 |
| Bois de Tafalla (6) ⚠️ | Tafalla › Zona Media | 8 |
| Bois de Murillo el Cuende (2) ⚠️ | Murillo el Cuende › Zona Media | 8 |
| Bois de Pitillas (6) ⚠️ | Pitillas › Zona Media | 8 |
| Bois de Pitillas (8) ⚠️ | Pitillas › Zona Media | 8 |
| Bois de Murillo el Cuende (7) ⚠️ | Murillo el Cuende › Zona Media | 8 |
| Bois de Funes (6) ⚠️ | Funes › Ribera Alta | 8 |
| Bois de Artajona (3) ⚠️ | Artajona › Valdizarbe-Novenera | 8 |
| Bois de Artajona (11) ⚠️ | Artajona › Valdizarbe-Novenera | 8 |
| Bois de Barásoain (3) ⚠️ | Barásoain › Zona Media | 8 |
| Bois de Garínoain ⚠️ | Garínoain › Zona Media | 8 |
| Bois de Olóriz / Oloritz (11) ⚠️ | Olóriz / Oloritz › Zona Media | 8 |
| Bois de Biurrun-Olcoz (5) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 8 |
| Bois de Muruzábal (4) ⚠️ | Muruzábal › Valdizarbe-Novenera | 8 |
| Bois de Enériz / Eneritz (4) ⚠️ | Enériz / Eneritz › Valdizarbe-Novenera | 8 |
| Bois de Mendigorria (3) ⚠️ | Mendigorria › Valdizarbe-Novenera | 8 |
| Bois de Larraga (8) ⚠️ | Larraga › Valdizarbe-Novenera | 8 |
| Bois de Carcastillo (37) ⚠️ | Carcastillo › Zona Media | 8 |
| Bois de Carcastillo (38) ⚠️ | Carcastillo › Zona Media | 8 |
| Bois de Valle de Ollo / Ollaran (10) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 8 |
| Bois de Val de Goñi / Goñerri (8) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 8 |
| Bois de Lezaun (6) ⚠️ | Lezaun › Tierra Estella | 8 |
| Bois de Guesálaz / Gesalatz (26) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 8 |
| Bois de Valle de Yerri / Deierri (54) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 8 |
| Bois de Valle de Yerri / Deierri (63) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 8 |
| Bois de Larraona (3) ⚠️ | Larraona › Tierra Estella | 8 |
| Bois de Baztan (76) ⚠️ | Baztan › Baztan-Bidasoa | 8 |
| Bois de Baztan (100) ⚠️ | Baztan › Baztan-Bidasoa | 8 |
| Bois de Baztan (107) ⚠️ | Baztan › Baztan-Bidasoa | 8 |
| Bois de Donamaria ⚠️ | Donamaria › Baztan-Bidasoa | 8 |
| Bois de Donamaria (3) ⚠️ | Donamaria › Baztan-Bidasoa | 8 |
| Bois de Urroz ⚠️ | Urroz › Baztan-Bidasoa | 8 |
| Bois de Arano (9) ⚠️ | Arano › Larraun-Leitzaldea | 8 |
| Bois de Areso (6) ⚠️ | Areso › Larraun-Leitzaldea | 8 |
| Bois de Leitza (11) ⚠️ | Leitza › Larraun-Leitzaldea | 8 |
| Bois de Larraun (5) ⚠️ | Larraun › Larraun-Leitzaldea | 8 |
| Bois de Basaburua (3) ⚠️ | Basaburua › Larraun-Leitzaldea | 8 |
| Bois de Ultzama (22) ⚠️ | Ultzama › Comarca de Pamplona | 8 |
| Forêt de Ultzama (10) ⚠️ | Ultzama › Comarca de Pamplona | 8 |
| Bois de Anue (5) ⚠️ | Anue › Comarca de Pamplona | 8 |
| Bois de Etayo ⚠️ | Etayo › Tierra Estella | 8 |
| Bois de Los Arcos ⚠️ | Los Arcos › Tierra Estella | 8 |
| Bois de Espronceda (3) ⚠️ | Espronceda › Tierra Estella | 8 |
| Bois de El Busto ⚠️ | El Busto › Tierra Estella | 8 |
| Bois de Aras (15) ⚠️ | Aras › Tierra Estella | 8 |
| Bois de Aras (17) ⚠️ | Aras › Tierra Estella | 8 |
| Bois de Viana (13) ⚠️ | Viana › Tierra Estella | 8 |
| Forêt de Cizur (29) ⚠️ | Cizur › Comarca de Pamplona | 8 |
| Bois de Villatuerta (11) ⚠️ | Villatuerta › Tierra Estella | 8 |
| Bois de Oteiza (22) ⚠️ | Oteiza › Tierra Estella | 8 |
| Bois de Oteiza (42) ⚠️ | Oteiza › Tierra Estella | 8 |
| Bois de Oteiza (52) ⚠️ | Oteiza › Tierra Estella | 8 |
| Bois de Oteiza (65) ⚠️ | Oteiza › Tierra Estella | 8 |
| Bois de Mendavia (10) ⚠️ | Mendavia › Tierra Estella | 8 |
| Bois de Mendavia (12) ⚠️ | Mendavia › Tierra Estella | 8 |
| Forêt de Roncal / Erronkari (4) ⚠️ | Roncal / Erronkari › Pirineo | 8 |
| Forêt de Isaba / Izaba (114) ⚠️ | Isaba / Izaba › Pirineo | 8 |
| Forêt de Villafranca (15) ⚠️ | Villafranca › Ribera Alta | 8 |
| Forêt de Valtierra (49) ⚠️ | Valtierra › Ribera | 8 |
| Forêt de Arguedas (54) ⚠️ | Arguedas › Ribera | 8 |
| Forêt de Tudela (79) ⚠️ | Tudela › Ribera | 8 |
| Forêt de Corella (8) ⚠️ | Corella › Ribera | 8 |
| Forêt de Corella (11) ⚠️ | Corella › Ribera | 8 |
| Forêt de Corella (30) ⚠️ | Corella › Ribera | 8 |
| Forêt de Juslapeña / Txulapain (31) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 8 |
| Forêt de Lesaka (109) ⚠️ | Lesaka › Baztan-Bidasoa | 8 |
| Forêt de Sunbilla (53) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 8 |
| Forêt de Ituren (46) ⚠️ | Ituren › Baztan-Bidasoa | 8 |
| Forêt de Goizueta (133) ⚠️ | Goizueta › Larraun-Leitzaldea | 8 |
| Gazteluko Ingurunearen parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 7 |
| Forêt de Falces (3) ⚠️ | Falces › Ribera Alta | 7 |
| Forêt de Baztan (2) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Forêt de Baztan (20) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Forêt de Isaba / Izaba (37) ⚠️ | Isaba / Izaba › Pirineo | 7 |
| Forêt de Baztan (81) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Forêt de Luzaide / Valcarlos (21) ⚠️ | Luzaide / Valcarlos › Pirineo | 7 |
| Forêt de Milagro (5) ⚠️ | Milagro › Ribera Alta | 7 |
| Forêt de Araitz (6) ⚠️ | Araitz › Larraun-Leitzaldea | 7 |
| Forêt de Araitz (8) ⚠️ | Araitz › Larraun-Leitzaldea | 7 |
| Forêt de Caparroso (14) ⚠️ | Caparroso › Zona Media | 7 |
| Forêt de Araitz (24) ⚠️ | Araitz › Larraun-Leitzaldea | 7 |
| Forêt de Lesaka (69) ⚠️ | Lesaka › Baztan-Bidasoa | 7 |
| Forêt de Zugarramurdi (9) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 7 |
| Forêt de Baztan (266) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Bois de Ochagavía / Otsagabia (11) ⚠️ | Ochagavía / Otsagabia › Pirineo | 7 |
| Forêt de Baztan (377) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Bois de Orkoien ⚠️ | Iza / Itza › Comarca de Pamplona | 7 |
| Bois de Olazti / Olazagutía (2) ⚠️ | Olazti / Olazagutía › Sakana | 7 |
| Forêt de Valle de Ollo / Ollaran (4) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 7 |
| Forêt de Ezcabarte (20) ⚠️ | Ezcabarte › Comarca de Pamplona | 7 |
| Forêt de Zabalza / Zabaltza (5) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 7 |
| Forêt de Oláibar (8) ⚠️ | Oláibar › Comarca de Pamplona | 7 |
| Forêt de Sangüesa / Zangoza (41) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 7 |
| Forêt de Esteribar (38) ⚠️ | Esteribar › Comarca de Pamplona | 7 |
| Forêt de Valle de Elorz / Elortzibar (24) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 7 |
| Forêt de Valle de Elorz / Elortzibar (26) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 7 |
| Forêt de Valle de Elorz / Elortzibar (35) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 7 |
| Forêt de Valle de Egüés / Eguesibar (85) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 7 |
| Forêt de Esteribar (75) ⚠️ | Esteribar › Comarca de Pamplona | 7 |
| Forêt de Arakil (41) ⚠️ | Arakil › Sakana | 7 |
| Forêt de Baztan (427) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Forêt de Valle de Ollo / Ollaran (9) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 7 |
| Forêt de Valle de Ollo / Ollaran (10) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 7 |
| Forêt de Uharte Arakil (12) ⚠️ | Uharte Arakil › Sakana | 7 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (12) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 7 |
| Forêt de Etxauri (5) ⚠️ | Etxauri › Comarca de Pamplona | 7 |
| Forêt de Ergoiena (10) ⚠️ | Ergoiena › Sakana | 7 |
| Forêt de Ergoiena (14) ⚠️ | Ergoiena › Sakana | 7 |
| Forêt de Ergoiena (17) ⚠️ | Ergoiena › Sakana | 7 |
| Forêt de Cendea de Olza / Oltza Zendea (29) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 7 |
| Forêt de Cendea de Olza / Oltza Zendea (38) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 7 |
| Forêt de Ergoiena (32) ⚠️ | Ergoiena › Sakana | 7 |
| Forêt de Bakaiku ⚠️ | Bakaiku › Sakana | 7 |
| Forêt de Urdiain (4) ⚠️ | Urdiain › Sakana | 7 |
| Forêt de Esteribar (114) ⚠️ | Esteribar › Comarca de Pamplona | 7 |
| Forêt de Esteribar (123) ⚠️ | Esteribar › Comarca de Pamplona | 7 |
| Forêt de Izagaondoa (12) ⚠️ | Izagaondoa › Prepirineo | 7 |
| Forêt de Cascante (2) ⚠️ | Cascante › Ribera | 7 |
| Bois de Larraun (2) ⚠️ | Larraun › Larraun-Leitzaldea | 7 |
| Forêt de Miranda de Arga (2) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 7 |
| Forêt de Miranda de Arga (5) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 7 |
| Bois de Navascués / Nabaskoze (17) ⚠️ | Navascués / Nabaskoze › Pirineo | 7 |
| Bois de Navascués / Nabaskoze (18) ⚠️ | Navascués / Nabaskoze › Pirineo | 7 |
| Bois de Miranda de Arga (16) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 7 |
| Bois de Urraúl Alto (5) ⚠️ | Urraúl Alto › Prepirineo | 7 |
| Forêt de Lerín (8) ⚠️ | Lerín › Tierra Estella | 7 |
| Bois de Cáseda (13) ⚠️ | Cáseda › Comarca de Sangüesa | 7 |
| Bois de Gallipienzo / Galipentzu (14) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 7 |
| Bois de Ujué / Uxue (36) ⚠️ | Ujué / Uxue › Zona Media | 7 |
| Bois de Santacara (8) ⚠️ | Santacara › Zona Media | 7 |
| Bois de Santacara (10) ⚠️ | Santacara › Zona Media | 7 |
| Bois de Olite / Erriberri ⚠️ | Olite / Erriberri › Zona Media | 7 |
| Bois de Falces (10) ⚠️ | Falces › Ribera Alta | 7 |
| Bois de Falces (11) ⚠️ | Falces › Ribera Alta | 7 |
| Forêt de Larraga (6) ⚠️ | Larraga › Valdizarbe-Novenera | 7 |
| Forêt de Larraga (10) ⚠️ | Larraga › Valdizarbe-Novenera | 7 |
| Bois de Artajona (10) ⚠️ | Artajona › Valdizarbe-Novenera | 7 |
| Bois de Unzué / Untzue (3) ⚠️ | Unzué / Untzue › Zona Media | 7 |
| Bois de Basaburua ⚠️ | Basaburua › Larraun-Leitzaldea | 7 |
| Bois de Garínoain (3) ⚠️ | Garínoain › Zona Media | 7 |
| Bois de Biurrun-Olcoz (4) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 7 |
| Bois de Úcar (2) ⚠️ | Úcar › Valdizarbe-Novenera | 7 |
| Bois de Carcastillo (31) ⚠️ | Carcastillo › Zona Media | 7 |
| Bois de Carcastillo (42) ⚠️ | Carcastillo › Zona Media | 7 |
| Bois de Murillo el Cuende (17) ⚠️ | Murillo el Cuende › Zona Media | 7 |
| Bois de Urbasa mendia (13) ⚠️ | Urbasa mendia › Sakana | 7 |
| Bois de Val de Goñi / Goñerri (4) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Val de Goñi / Goñerri (12) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Val de Goñi / Goñerri (14) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Val de Goñi / Goñerri (15) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Val de Goñi / Goñerri (16) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Val de Goñi / Goñerri (19) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 7 |
| Bois de Guesálaz / Gesalatz ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 7 |
| Bois de Guesálaz / Gesalatz (2) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 7 |
| Bois de Cirauqui / Zirauki (2) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 7 |
| Bois de Valle de Yerri / Deierri (52) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 7 |
| Bois de Valle de Yerri / Deierri (56) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 7 |
| Bois de Aranarache / Aranaratxe ⚠️ | Aranarache / Aranaratxe › Tierra Estella | 7 |
| Bois de Larraona ⚠️ | Larraona › Tierra Estella | 7 |
| Bois de Baztan (28) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Bois de Baztan (73) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Bois de Doneztebe / Santesteban (2) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 7 |
| Bois de Urroz (2) ⚠️ | Urroz › Baztan-Bidasoa | 7 |
| Bois de Saldias ⚠️ | Saldias › Baztan-Bidasoa | 7 |
| Bois de Leitza (8) ⚠️ | Leitza › Larraun-Leitzaldea | 7 |
| Bois de Leitza (19) ⚠️ | Leitza › Larraun-Leitzaldea | 7 |
| Bois de Araitz (31) ⚠️ | Araitz › Larraun-Leitzaldea | 7 |
| Bois de Araitz (38) ⚠️ | Araitz › Larraun-Leitzaldea | 7 |
| Bois de Lekunberri (2) ⚠️ | Lekunberri › Larraun-Leitzaldea | 7 |
| Bois de Larraun (23) ⚠️ | Larraun › Larraun-Leitzaldea | 7 |
| Bois de Larraun (29) ⚠️ | Larraun › Larraun-Leitzaldea | 7 |
| Bois de Basaburua (15) ⚠️ | Basaburua › Larraun-Leitzaldea | 7 |
| Bois de Ultzama (25) ⚠️ | Ultzama › Comarca de Pamplona | 7 |
| Bois de Lana ⚠️ | Lana › Tierra Estella | 7 |
| Bois de Mendaza (5) ⚠️ | Mendaza › Tierra Estella | 7 |
| Bois de Estella-Lizarra (5) ⚠️ | Estella-Lizarra › Tierra Estella | 7 |
| Bois de Sansol ⚠️ | Sansol › Tierra Estella | 7 |
| Bois de Sansol (3) ⚠️ | Sansol › Tierra Estella | 7 |
| Bois de Aguilar de Codés (7) ⚠️ | Aguilar de Codés › Tierra Estella | 7 |
| Bois de Bargota (8) ⚠️ | Bargota › Tierra Estella | 7 |
| Bois de Villatuerta (6) ⚠️ | Villatuerta › Tierra Estella | 7 |
| Bois de Cirauqui / Zirauki (9) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 7 |
| Bois de Villatuerta (14) ⚠️ | Villatuerta › Tierra Estella | 7 |
| Bois de Villatuerta (17) ⚠️ | Villatuerta › Tierra Estella | 7 |
| Bois de Oteiza (14) ⚠️ | Oteiza › Tierra Estella | 7 |
| Bois de Larraga (11) ⚠️ | Larraga › Valdizarbe-Novenera | 7 |
| Bois de Larraga (19) ⚠️ | Larraga › Valdizarbe-Novenera | 7 |
| Bois de Larraga (24) ⚠️ | Larraga › Valdizarbe-Novenera | 7 |
| Bois de Funes (13) ⚠️ | Funes › Ribera Alta | 7 |
| Bois de Andosilla (5) ⚠️ | Andosilla › Tierra Estella | 7 |
| Bois de Lerín (16) ⚠️ | Lerín › Tierra Estella | 7 |
| Bois de Falces (15) ⚠️ | Falces › Ribera Alta | 7 |
| Bois de Lodosa (6) ⚠️ | Lodosa › Tierra Estella | 7 |
| Bois de Mendavia (14) ⚠️ | Mendavia › Tierra Estella | 7 |
| Bois de Miranda de Arga (39) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 7 |
| Bois de Miranda de Arga (40) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 7 |
| Bois de Sesma (2) ⚠️ | Sesma › Tierra Estella | 7 |
| Bois de Sesma (12) ⚠️ | Sesma › Tierra Estella | 7 |
| Bois de Sesma (19) ⚠️ | Sesma › Tierra Estella | 7 |
| Bois de Sesma (26) ⚠️ | Sesma › Tierra Estella | 7 |
| Forêt de Isaba / Izaba (86) ⚠️ | Isaba / Izaba › Pirineo | 7 |
| Forêt de Morentin (20) ⚠️ | Morentin › Tierra Estella | 7 |
| Forêt de Garaioa (2) ⚠️ | Garaioa › Pirineo | 7 |
| Forêt de Isaba / Izaba (91) ⚠️ | Isaba / Izaba › Pirineo | 7 |
| Forêt de Valtierra (34) ⚠️ | Valtierra › Ribera | 7 |
| Forêt de Fontellas (13) ⚠️ | Fontellas › Ribera | 7 |
| Forêt de Cabanillas (13) ⚠️ | Cabanillas › Ribera | 7 |
| Forêt de Cabanillas (30) ⚠️ | Cabanillas › Ribera | 7 |
| Forêt de Cintruénigo (25) ⚠️ | Cintruénigo › Ribera | 7 |
| Forêt de Bardenas Reales (37) ⚠️ | Bardenas Reales › Ribera | 7 |
| Forêt de Arce / Artzi (30) ⚠️ | Arce / Artzi › Prepirineo | 7 |
| Forêt de Lesaka (86) ⚠️ | Lesaka › Baztan-Bidasoa | 7 |
| Forêt de Lesaka (96) ⚠️ | Lesaka › Baztan-Bidasoa | 7 |
| Forêt de Bera (86) ⚠️ | Bera › Baztan-Bidasoa | 7 |
| Forêt de Zugarramurdi (23) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 7 |
| Forêt de Baztan (487) ⚠️ | Baztan › Baztan-Bidasoa | 7 |
| Forêt de Goizueta (132) ⚠️ | Goizueta › Larraun-Leitzaldea | 7 |
| Forêt de Aranguren (23) ⚠️ | Aranguren › Comarca de Pamplona | 7 |
| Mugartea parkea ⚠️ | Aranguren › Comarca de Pamplona | 6 |
| Parc de Pamplona / Iruña (10) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 6 |
| Bois de Viana ⚠️ | Viana › Tierra Estella | 6 |
| Bois de Funes (3) ⚠️ | Funes › Ribera Alta | 6 |
| Forêt de Torralba del Río ⚠️ | Torralba del Río › Tierra Estella | 6 |
| Forêt de Isaba / Izaba (28) ⚠️ | Isaba / Izaba › Pirineo | 6 |
| Forêt de Orbaizeta (5) ⚠️ | Orbaizeta › Pirineo | 6 |
| Forêt de Valle de Yerri / Deierri (7) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 6 |
| Forêt de Villafranca (3) ⚠️ | Villafranca › Ribera Alta | 6 |
| Forêt de Zizur Mayor / Zizur Nagusia ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 6 |
| Forêt de Biurrun-Olcoz (2) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 6 |
| Parc de Pamplona / Iruña (24) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 6 |
| Forêt de Valle de Yerri / Deierri (12) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 6 |
| Forêt de Caparroso (10) ⚠️ | Caparroso › Zona Media | 6 |
| Forêt de Lakuntza (3) ⚠️ | Lakuntza › Sakana | 6 |
| Forêt de Etxarri Aranatz (4) ⚠️ | Etxarri Aranatz › Sakana | 6 |
| Forêt de Mendavia (13) ⚠️ | Mendavia › Tierra Estella | 6 |
| Forêt de Tudela (11) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Goizueta (15) ⚠️ | Goizueta › Larraun-Leitzaldea | 6 |
| Forêt de Lesaka (46) ⚠️ | Lesaka › Baztan-Bidasoa | 6 |
| Forêt de Bera (51) ⚠️ | Bera › Baztan-Bidasoa | 6 |
| Forêt de Bera (64) ⚠️ | Bera › Baztan-Bidasoa | 6 |
| Forêt de Etxalar (61) ⚠️ | Etxalar › Baztan-Bidasoa | 6 |
| Forêt de Igantzi (31) ⚠️ | Igantzi › Baztan-Bidasoa | 6 |
| Forêt de Ituren (22) ⚠️ | Ituren › Baztan-Bidasoa | 6 |
| Forêt de Zubieta (11) ⚠️ | Zubieta › Baztan-Bidasoa | 6 |
| Forêt de Baztan (208) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Bois de Ochagavía / Otsagabia (3) ⚠️ | Ochagavía / Otsagabia › Pirineo | 6 |
| Forêt de Baztan (374) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Bois de Petilla de Aragón (4) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 6 |
| Forêt de Etxauri (2) ⚠️ | Etxauri › Comarca de Pamplona | 6 |
| Forêt de Valle de Egüés / Eguesibar (18) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 6 |
| Forêt de Ezcabarte (22) ⚠️ | Ezcabarte › Comarca de Pamplona | 6 |
| Forêt de Ezcabarte (48) ⚠️ | Ezcabarte › Comarca de Pamplona | 6 |
| Forêt de Javier (17) ⚠️ | Javier › Comarca de Sangüesa | 6 |
| Forêt de Sangüesa / Zangoza (44) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 6 |
| Forêt de Sangüesa / Zangoza (53) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 6 |
| Forêt de Esteribar (36) ⚠️ | Esteribar › Comarca de Pamplona | 6 |
| Forêt de Valle de Elorz / Elortzibar (19) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 6 |
| Forêt de Unciti (7) ⚠️ | Unciti › Prepirineo | 6 |
| Forêt de Sangüesa / Zangoza (106) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 6 |
| Forêt de Esteribar (53) ⚠️ | Esteribar › Comarca de Pamplona | 6 |
| Forêt de Valle de Egüés / Eguesibar (41) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 6 |
| Forêt de Valle de Egüés / Eguesibar (49) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 6 |
| Forêt de Pamplona / Iruña (47) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 6 |
| Parc de Pamplona / Iruña (81) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 6 |
| Forêt de Arakil (8) ⚠️ | Arakil › Sakana | 6 |
| Forêt de Arakil (18) ⚠️ | Arakil › Sakana | 6 |
| Forêt de Iza / Itza (9) ⚠️ | Iza / Itza › Comarca de Pamplona | 6 |
| Forêt de Arakil (31) ⚠️ | Arakil › Sakana | 6 |
| Forêt de Iza / Itza (31) ⚠️ | Iza / Itza › Comarca de Pamplona | 6 |
| Forêt de Yesa (9) ⚠️ | Yesa › Comarca de Sangüesa | 6 |
| Forêt de Urdazubi / Urdax (14) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 6 |
| Forêt de Cendea de Olza / Oltza Zendea (17) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 6 |
| Forêt de Cendea de Olza / Oltza Zendea (19) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 6 |
| Forêt de Arakil (48) ⚠️ | Arakil › Sakana | 6 |
| Forêt de Yesa (26) ⚠️ | Yesa › Comarca de Sangüesa | 6 |
| Forêt de Goizueta (81) ⚠️ | Goizueta › Larraun-Leitzaldea | 6 |
| Forêt de Etxarri Aranatz (13) ⚠️ | Etxarri Aranatz › Sakana | 6 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (57) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 6 |
| Forêt de Esteribar (103) ⚠️ | Esteribar › Comarca de Pamplona | 6 |
| Forêt de Anue (8) ⚠️ | Anue › Comarca de Pamplona | 6 |
| Forêt de Monreal / Elo (14) ⚠️ | Monreal / Elo › Prepirineo | 6 |
| Forêt de Castillonuevo / Gazteluberri (14) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 6 |
| Forêt de Odieta (13) ⚠️ | Odieta › Comarca de Pamplona | 6 |
| Forêt de Arguedas (17) ⚠️ | Arguedas › Ribera | 6 |
| Forêt de Unciti (18) ⚠️ | Unciti › Prepirineo | 6 |
| Forêt de Garde (16) ⚠️ | Garde › Pirineo | 6 |
| Forêt de Lumbier (19) ⚠️ | Lumbier › Comarca de Sangüesa | 6 |
| Forêt de Erro (29) ⚠️ | Erro › Pirineo | 6 |
| Bois de Miranda de Arga (4) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 6 |
| Bois de Navascués / Nabaskoze (7) ⚠️ | Navascués / Nabaskoze › Pirineo | 6 |
| Bois de Navascués / Nabaskoze (13) ⚠️ | Navascués / Nabaskoze › Pirineo | 6 |
| Bois de Navascués / Nabaskoze (21) ⚠️ | Navascués / Nabaskoze › Pirineo | 6 |
| Bois de Vidángoz / Bidankoze (4) ⚠️ | Vidángoz / Bidankoze › Pirineo | 6 |
| Bois de Arce / Artzi (2) ⚠️ | Arce / Artzi › Prepirineo | 6 |
| Bois de Arce / Artzi (5) ⚠️ | Arce / Artzi › Prepirineo | 6 |
| Forêt de Urraúl Alto (14) ⚠️ | Urraúl Alto › Prepirineo | 6 |
| Bois de Miranda de Arga (13) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 6 |
| Bois de Urraúl Alto (8) ⚠️ | Urraúl Alto › Prepirineo | 6 |
| Forêt de Berbinzana (2) ⚠️ | Berbinzana › Valdizarbe-Novenera | 6 |
| Forêt de Lerín (5) ⚠️ | Lerín › Tierra Estella | 6 |
| Bois de Izagaondoa (4) ⚠️ | Izagaondoa › Prepirineo | 6 |
| Bois de Urraúl Bajo (10) ⚠️ | Urraúl Bajo › Prepirineo | 6 |
| Forêt de Javier (32) ⚠️ | Javier › Comarca de Sangüesa | 6 |
| Bois de Cáseda ⚠️ | Cáseda › Comarca de Sangüesa | 6 |
| Bois de Cáseda (2) ⚠️ | Cáseda › Comarca de Sangüesa | 6 |
| Bois de Cáseda (5) ⚠️ | Cáseda › Comarca de Sangüesa | 6 |
| Bois de Gallipienzo / Galipentzu (7) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 6 |
| Bois de Lerga ⚠️ | Lerga › Comarca de Sangüesa | 6 |
| Bois de Ujué / Uxue (20) ⚠️ | Ujué / Uxue › Zona Media | 6 |
| Bois de Ujué / Uxue (28) ⚠️ | Ujué / Uxue › Zona Media | 6 |
| Bois de Ujué / Uxue (35) ⚠️ | Ujué / Uxue › Zona Media | 6 |
| Bois de Pitillas (13) ⚠️ | Santacara › Zona Media | 6 |
| Bois de Tafalla (12) ⚠️ | Tafalla › Zona Media | 6 |
| Bois de Marcilla (3) ⚠️ | Marcilla › Ribera Alta | 6 |
| Bois de Úcar ⚠️ | Úcar › Valdizarbe-Novenera | 6 |
| Bois de Biurrun-Olcoz (2) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 6 |
| Bois de Pueyo / Puiu (2) ⚠️ | Pueyo / Puiu › Zona Media | 6 |
| Bois de Olóriz / Oloritz (6) ⚠️ | Olóriz / Oloritz › Zona Media | 6 |
| Bois de Orísoain (3) ⚠️ | Orísoain › Zona Media | 6 |
| Bois de Añorbe (12) ⚠️ | Añorbe › Valdizarbe-Novenera | 6 |
| Bois de Artajona (20) ⚠️ | Artajona › Valdizarbe-Novenera | 6 |
| Bois de Val de Goñi / Goñerri ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 6 |
| Bois de Carcastillo (17) ⚠️ | Carcastillo › Zona Media | 6 |
| Bois de Carcastillo (23) ⚠️ | Carcastillo › Zona Media | 6 |
| Bois de Bardenas Reales ⚠️ | Mélida › Zona Media | 6 |
| Bois de Carcastillo (33) ⚠️ | Carcastillo › Zona Media | 6 |
| Bois de Murillo el Cuende (10) ⚠️ | Murillo el Cuende › Zona Media | 6 |
| Bois de Caparroso (8) ⚠️ | Caparroso › Zona Media | 6 |
| Bois de Val de Goñi / Goñerri (18) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 6 |
| Bois de Lezaun (3) ⚠️ | Lezaun › Tierra Estella | 6 |
| Bois de Salinas de Oro / Jaitz (4) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 6 |
| Bois de Cirauqui / Zirauki (5) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 6 |
| Bois de Valle de Yerri / Deierri (14) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 6 |
| Bois de Valle de Yerri / Deierri (19) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 6 |
| Bois de Valle de Yerri / Deierri (25) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 6 |
| Bois de Baztan (46) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Bois de Baztan (68) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Bois de Zubieta (8) ⚠️ | Zubieta › Baztan-Bidasoa | 6 |
| Bois de Goizueta (5) ⚠️ | Goizueta › Larraun-Leitzaldea | 6 |
| Bois de Leitza (14) ⚠️ | Leitza › Larraun-Leitzaldea | 6 |
| Bois de Araitz (30) ⚠️ | Araitz › Larraun-Leitzaldea | 6 |
| Bois de Ultzama (9) ⚠️ | Ultzama › Comarca de Pamplona | 6 |
| Bois de Allín / Allin (2) ⚠️ | Allín / Allin › Tierra Estella | 6 |
| Bois de Ancín / Antzin (3) ⚠️ | Ancín / Antzin › Tierra Estella | 6 |
| Bois de Desojo (6) ⚠️ | Desojo › Tierra Estella | 6 |
| Bois de Torres del Río (2) ⚠️ | Torres del Río › Tierra Estella | 6 |
| Bois de Aguilar de Codés (13) ⚠️ | Aguilar de Codés › Tierra Estella | 6 |
| Bois de Aguilar de Codés (14) ⚠️ | Aguilar de Codés › Tierra Estella | 6 |
| Bois de Azuelo (7) ⚠️ | Azuelo › Tierra Estella | 6 |
| Bois de Aras (13) ⚠️ | Aras › Tierra Estella | 6 |
| Bois de Aras (14) ⚠️ | Aras › Tierra Estella | 6 |
| Bois de Mendigorria (10) ⚠️ | Mendigorria › Valdizarbe-Novenera | 6 |
| Bois de Villatuerta (9) ⚠️ | Villatuerta › Tierra Estella | 6 |
| Bois de Oteiza (51) ⚠️ | Oteiza › Tierra Estella | 6 |
| Bois de Lerín (15) ⚠️ | Lerín › Tierra Estella | 6 |
| Bois de Azagra (2) ⚠️ | Azagra › Ribera Alta | 6 |
| Bois de Peralta / Azkoien (3) ⚠️ | Peralta / Azkoien › Ribera Alta | 6 |
| Bois de Andosilla (2) ⚠️ | Andosilla › Tierra Estella | 6 |
| Bois de Peralta / Azkoien (13) ⚠️ | Peralta / Azkoien › Ribera Alta | 6 |
| Bois de Mendavia (5) ⚠️ | Mendavia › Tierra Estella | 6 |
| Bois de Mendavia (7) ⚠️ | Mendavia › Tierra Estella | 6 |
| Bois de San Adrián (10) ⚠️ | San Adrián › Tierra Estella | 6 |
| Bois de Cárcar (4) ⚠️ | Cárcar › Tierra Estella | 6 |
| Bois de Andosilla (8) ⚠️ | Andosilla › Tierra Estella | 6 |
| Bois de Andosilla (9) ⚠️ | Andosilla › Tierra Estella | 6 |
| Bois de Mendavia (21) ⚠️ | Mendavia › Tierra Estella | 6 |
| Parque San Cristóbal ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 6 |
| Bois de Sesma (17) ⚠️ | Sesma › Tierra Estella | 6 |
| Bois de Allo (8) ⚠️ | Allo › Tierra Estella | 6 |
| Forêt de Hiriberri / Villanueva de Aezkoa ⚠️ | Hiriberri / Villanueva de Aezkoa › Pirineo | 6 |
| Forêt de Luzaide / Valcarlos (34) ⚠️ | Luzaide / Valcarlos › Pirineo | 6 |
| Forêt de Isaba / Izaba (101) ⚠️ | Isaba / Izaba › Pirineo | 6 |
| Forêt de Jaurrieta (18) ⚠️ | Jaurrieta › Pirineo | 6 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu (3) ⚠️ | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 6 |
| Forêt de Abaurregaina / Abaurrea Alta (8) ⚠️ | Abaurregaina / Abaurrea Alta › Pirineo | 6 |
| Forêt de Urraúl Alto (19) ⚠️ | Urraúl Alto › Prepirineo | 6 |
| Forêt de Milagro (13) ⚠️ | Milagro › Ribera Alta | 6 |
| Forêt de Milagro (14) ⚠️ | Milagro › Ribera Alta | 6 |
| Forêt de Villafranca (9) ⚠️ | Villafranca › Ribera Alta | 6 |
| Forêt de Villafranca (18) ⚠️ | Villafranca › Ribera Alta | 6 |
| Forêt de Arguedas (30) ⚠️ | Arguedas › Ribera | 6 |
| Forêt de Arguedas (31) ⚠️ | Arguedas › Ribera | 6 |
| Forêt de Tudela (53) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Tudela (55) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Tudela (58) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Tudela (91) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Tudela (117) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Tudela (155) ⚠️ | Tudela › Ribera | 6 |
| Forêt de Cabanillas (29) ⚠️ | Cabanillas › Ribera | 6 |
| Forêt de Cintruénigo (30) ⚠️ | Cintruénigo › Ribera | 6 |
| Forêt de Baztan (449) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Forêt de Bera (94) ⚠️ | Bera › Baztan-Bidasoa | 6 |
| Forêt de Ituren (43) ⚠️ | Ituren › Baztan-Bidasoa | 6 |
| Forêt de Baztan (476) ⚠️ | Baztan › Baztan-Bidasoa | 6 |
| Forêt de Eratsun (27) ⚠️ | Eratsun › Baztan-Bidasoa | 6 |
| Forêt de Lesaka (113) ⚠️ | Lesaka › Baztan-Bidasoa | 6 |
| Forêt de Iza / Itza (73) ⚠️ | Iza / Itza › Comarca de Pamplona | 6 |
| Forêt de Arano ⚠️ | Arano › Larraun-Leitzaldea | 5 |
| Forêt de Vidángoz / Bidankoze ⚠️ | Vidángoz / Bidankoze › Pirineo | 5 |
| Forêt de Baztan (7) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Luzaide / Valcarlos (3) ⚠️ | Luzaide / Valcarlos › Pirineo | 5 |
| Forêt de Sangüesa / Zangoza ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 5 |
| Forêt de Baztan (17) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Javier (3) ⚠️ | Javier › Comarca de Sangüesa | 5 |
| Forêt de Azuelo (3) ⚠️ | Aguilar de Codés › Tierra Estella | 5 |
| Forêt de Yesa (3) ⚠️ | Yesa › Comarca de Sangüesa | 5 |
| Forêt de Luzaide / Valcarlos (19) ⚠️ | Luzaide / Valcarlos › Pirineo | 5 |
| Forêt de Ochagavía / Otsagabia (22) ⚠️ | Ochagavía / Otsagabia › Pirineo | 5 |
| Forêt de Baztan (87) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Sangüesa / Zangoza (6) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 5 |
| Forêt de Burgui / Burgi (7) ⚠️ | Burgui / Burgi › Pirineo | 5 |
| Forêt de Baztan (111) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Burgui / Burgi (10) ⚠️ | Burgui / Burgi › Pirineo | 5 |
| Parc de Esteribar ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Parque del Runa parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 5 |
| Forêt de Caparroso (11) ⚠️ | Caparroso › Zona Media | 5 |
| Forêt de Cizur (19) ⚠️ | Cizur › Comarca de Pamplona | 5 |
| Forêt de Bera (7) ⚠️ | Bera › Baztan-Bidasoa | 5 |
| Forêt de Bera (28) ⚠️ | Bera › Baztan-Bidasoa | 5 |
| Forêt de Bera (59) ⚠️ | Bera › Baztan-Bidasoa | 5 |
| Forêt de Bera (68) ⚠️ | Bera › Baztan-Bidasoa | 5 |
| Forêt de Igantzi (14) ⚠️ | Igantzi › Baztan-Bidasoa | 5 |
| Forêt de Igantzi (19) ⚠️ | Igantzi › Baztan-Bidasoa | 5 |
| Forêt de Arantza (4) ⚠️ | Arantza › Baztan-Bidasoa | 5 |
| Forêt de Igantzi (25) ⚠️ | Igantzi › Baztan-Bidasoa | 5 |
| Forêt de Arantza (30) ⚠️ | Arantza › Baztan-Bidasoa | 5 |
| Forêt de Arantza (39) ⚠️ | Arantza › Baztan-Bidasoa | 5 |
| Forêt de Etxalar (74) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Doneztebe / Santesteban (9) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 5 |
| Forêt de Ituren (32) ⚠️ | Ituren › Baztan-Bidasoa | 5 |
| Forêt de Doneztebe / Santesteban (29) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 5 |
| Forêt de Baztan (209) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Baztan (221) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Baztan (351) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Forêt de Valle de Egüés / Eguesibar (9) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 5 |
| Forêt de Zizur Mayor / Zizur Nagusia (4) ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 5 |
| Bois de Ziordia (3) ⚠️ | Ziordia › Sakana | 5 |
| Bois de Ciriza / Ziritza ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 5 |
| Forêt de Basaburua (6) ⚠️ | Basaburua › Larraun-Leitzaldea | 5 |
| Forêt de Berrioplano / Berriobeiti (5) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 5 |
| Forêt de Berrioplano / Berriobeiti (6) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 5 |
| Forêt de Orkoien (2) ⚠️ | Orkoien › Comarca de Pamplona | 5 |
| Forêt de Valle de Egüés / Eguesibar (11) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 5 |
| Robledal de Zuasti ⚠️ | Iza / Itza › Comarca de Pamplona | 5 |
| Bois de Ezcabarte (5) ⚠️ | Ezcabarte › Comarca de Pamplona | 5 |
| Forêt de Esteribar (28) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (31) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Bidaurreta (4) ⚠️ | Bidaurreta › Comarca de Pamplona | 5 |
| Forêt de Belascoáin (4) ⚠️ | Belascoáin › Comarca de Pamplona | 5 |
| Forêt de Aranguren (11) ⚠️ | Aranguren › Comarca de Pamplona | 5 |
| Forêt de Liédena (3) ⚠️ | Liédena › Comarca de Sangüesa | 5 |
| Forêt de Valle de Elorz / Elortzibar (18) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 5 |
| Forêt de Oláibar (17) ⚠️ | Oláibar › Comarca de Pamplona | 5 |
| Forêt de Valle de Elorz / Elortzibar (31) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (48) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (50) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (54) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Valle de Egüés / Eguesibar (81) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 5 |
| Forêt de Valle de Egüés / Eguesibar (87) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 5 |
| Forêt de Galar (37) ⚠️ | Galar › Comarca de Pamplona | 5 |
| Forêt de Galar (42) ⚠️ | Galar › Comarca de Pamplona | 5 |
| Forêt de Tiebas-Muruarte de Reta (12) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 5 |
| Forêt de Donamaria (10) ⚠️ | Donamaria › Baztan-Bidasoa | 5 |
| Forêt de Irurtzun (7) ⚠️ | Irurtzun › Sakana | 5 |
| Forêt de Yesa (8) ⚠️ | Yesa › Comarca de Sangüesa | 5 |
| Forêt de Yesa (10) ⚠️ | Yesa › Comarca de Sangüesa | 5 |
| Forêt de Urdazubi / Urdax (5) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 5 |
| Forêt de Cizur (24) ⚠️ | Cizur › Comarca de Pamplona | 5 |
| Forêt de Galar (53) ⚠️ | Galar › Comarca de Pamplona | 5 |
| Forêt de Iza / Itza (44) ⚠️ | Iza / Itza › Comarca de Pamplona | 5 |
| Forêt de Iza / Itza (45) ⚠️ | Iza / Itza › Comarca de Pamplona | 5 |
| Forêt de Beintza-Labaien (4) ⚠️ | Beintza-Labaien › Baztan-Bidasoa | 5 |
| Forêt de Irañeta (8) ⚠️ | Irañeta › Sakana | 5 |
| Forêt de Lumbier (14) ⚠️ | Lumbier › Comarca de Sangüesa | 5 |
| Forêt de Zúñiga (19) ⚠️ | Zúñiga › Tierra Estella | 5 |
| Forêt de Esteribar (90) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Liédena (19) ⚠️ | Liédena › Comarca de Sangüesa | 5 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (13) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 5 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (20) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 5 |
| Forêt de Ergoiena (5) ⚠️ | Ergoiena › Sakana | 5 |
| Forêt de Cendea de Olza / Oltza Zendea (30) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 5 |
| Forêt de Valle de Ollo / Ollaran (17) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 5 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (34) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 5 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (43) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 5 |
| Forêt de Goizueta (105) ⚠️ | Goizueta › Larraun-Leitzaldea | 5 |
| Forêt de Iturmendi ⚠️ | Iturmendi › Sakana | 5 |
| Forêt de Altsasu / Alsasua (8) ⚠️ | Altsasu / Alsasua › Sakana | 5 |
| Forêt de Esteribar (113) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (130) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Bois de Ultzama (2) ⚠️ | Ultzama › Comarca de Pamplona | 5 |
| Forêt de Juslapeña / Txulapain (30) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 5 |
| Forêt de Altsasu / Alsasua (24) ⚠️ | Altsasu / Alsasua › Sakana | 5 |
| Forêt de Ibargoiti (14) ⚠️ | Ibargoiti › Prepirineo | 5 |
| Forêt de Urroz Villa / Urrotz (2) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 5 |
| Forêt de Esteribar (146) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Esteribar (154) ⚠️ | Esteribar › Comarca de Pamplona | 5 |
| Forêt de Lumbier (16) ⚠️ | Lumbier › Comarca de Sangüesa | 5 |
| Forêt de Izagaondoa (7) ⚠️ | Izagaondoa › Prepirineo | 5 |
| Forêt de Cintruénigo (14) ⚠️ | Cintruénigo › Ribera | 5 |
| Forêt de Cintruénigo (18) ⚠️ | Cintruénigo › Ribera | 5 |
| Forêt de Arguedas (23) ⚠️ | Arguedas › Ribera | 5 |
| Forêt de Garde (18) ⚠️ | Garde › Pirineo | 5 |
| Forêt de Ibargoiti (49) ⚠️ | Ibargoiti › Prepirineo | 5 |
| Forêt de Ibargoiti (52) ⚠️ | Ibargoiti › Prepirineo | 5 |
| Forêt de Miranda de Arga (6) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 5 |
| Bois de Navascués / Nabaskoze (9) ⚠️ | Navascués / Nabaskoze › Pirineo | 5 |
| Bois de Lónguida / Longida (4) ⚠️ | Lónguida / Longida › Prepirineo | 5 |
| Bois de Aoiz / Agoitz (2) ⚠️ | Aoiz / Agoitz › Prepirineo | 5 |
| Bois de Arce / Artzi (6) ⚠️ | Arce / Artzi › Prepirineo | 5 |
| Forêt de Tafalla (11) ⚠️ | Tafalla › Zona Media | 5 |
| Bois de Urraúl Alto (4) ⚠️ | Urraúl Alto › Prepirineo | 5 |
| Bois de Urraúl Alto (6) ⚠️ | Urraúl Alto › Prepirineo | 5 |
| Bois de Cáseda (16) ⚠️ | Cáseda › Comarca de Sangüesa | 5 |
| Forêt de Aibar / Oibar (6) ⚠️ | Aibar / Oibar › Comarca de Sangüesa | 5 |
| Bois de Aibar / Oibar (3) ⚠️ | Aibar / Oibar › Comarca de Sangüesa | 5 |
| Bois de San Martín de Unx (10) ⚠️ | San Martín de Unx › Zona Media | 5 |
| Bois de Ujué / Uxue (31) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Ujué / Uxue (33) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Ujué / Uxue (34) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Ujué / Uxue (41) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Ujué / Uxue (47) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Ujué / Uxue (49) ⚠️ | Ujué / Uxue › Zona Media | 5 |
| Bois de Tafalla (4) ⚠️ | Tafalla › Zona Media | 5 |
| Bois de Carcastillo (2) ⚠️ | Carcastillo › Zona Media | 5 |
| Bois de Murillo el Fruto (5) ⚠️ | Murillo el Fruto › Zona Media | 5 |
| Bois de Murillo el Cuende (6) ⚠️ | Murillo el Cuende › Zona Media | 5 |
| Bois de Artajona (5) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Artajona (9) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Artajona (13) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Artajona (14) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Añorbe (6) ⚠️ | Añorbe › Valdizarbe-Novenera | 5 |
| Bois de Tirapu (5) ⚠️ | Tirapu › Valdizarbe-Novenera | 5 |
| Bois de Pueyo / Puiu ⚠️ | Pueyo / Puiu › Zona Media | 5 |
| Bois de Tafalla (29) ⚠️ | Tafalla › Zona Media | 5 |
| Bois de Muruzábal (3) ⚠️ | Muruzábal › Valdizarbe-Novenera | 5 |
| Bois de Muruzábal (5) ⚠️ | Muruzábal › Valdizarbe-Novenera | 5 |
| Bois de Puente la Reina / Gares (5) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 5 |
| Bois de Puente la Reina / Gares (10) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 5 |
| Bois de Enériz / Eneritz (5) ⚠️ | Enériz / Eneritz › Valdizarbe-Novenera | 5 |
| Bois de Artajona (23) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Artajona (35) ⚠️ | Artajona › Valdizarbe-Novenera | 5 |
| Bois de Carcastillo (6) ⚠️ | Carcastillo › Zona Media | 5 |
| Bois de Carcastillo (20) ⚠️ | Carcastillo › Zona Media | 5 |
| Bois de Carcastillo (35) ⚠️ | Carcastillo › Zona Media | 5 |
| Bois de Murillo el Cuende (14) ⚠️ | Murillo el Cuende › Zona Media | 5 |
| Bois de Murillo el Cuende (18) ⚠️ | Murillo el Cuende › Zona Media | 5 |
| Bois de Urbasa mendia (11) ⚠️ | Urbasa mendia › Sakana | 5 |
| Bois de Valle de Ollo / Ollaran (9) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 5 |
| Bois de Valle de Ollo / Ollaran (11) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 5 |
| Bois de Val de Goñi / Goñerri (7) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 5 |
| Bois de Val de Goñi / Goñerri (9) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 5 |
| Bois de Val de Goñi / Goñerri (10) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 5 |
| Bois de Salinas de Oro / Jaitz (3) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 5 |
| Bois de Salinas de Oro / Jaitz (10) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 5 |
| Bois de Salinas de Oro / Jaitz (12) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 5 |
| Bois de Guesálaz / Gesalatz (8) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 5 |
| Bois de Guesálaz / Gesalatz (23) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 5 |
| Bois de Salinas de Oro / Jaitz (17) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 5 |
| Bois de Valle de Yerri / Deierri (3) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 5 |
| Bois de Cirauqui / Zirauki (6) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 5 |
| Bois de Valle de Yerri / Deierri (8) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 5 |
| Bois de Valle de Yerri / Deierri (26) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 5 |
| Bois de Baztan (39) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (40) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (47) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (54) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (65) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (87) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (89) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (101) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Baztan (104) ⚠️ | Baztan › Baztan-Bidasoa | 5 |
| Bois de Doneztebe / Santesteban ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 5 |
| Bois de Oiz (5) ⚠️ | Oiz › Baztan-Bidasoa | 5 |
| Bois de Zubieta (6) ⚠️ | Zubieta › Baztan-Bidasoa | 5 |
| Bois de Beintza-Labaien (6) ⚠️ | Beintza-Labaien › Baztan-Bidasoa | 5 |
| Bois de Areso (8) ⚠️ | Areso › Larraun-Leitzaldea | 5 |
| Bois de Leitza (12) ⚠️ | Leitza › Larraun-Leitzaldea | 5 |
| Bois de Araitz (28) ⚠️ | Araitz › Larraun-Leitzaldea | 5 |
| Bois de Araitz (37) ⚠️ | Araitz › Larraun-Leitzaldea | 5 |
| Bois de Larraun (16) ⚠️ | Larraun › Larraun-Leitzaldea | 5 |
| Bois de Larraun (25) ⚠️ | Larraun › Larraun-Leitzaldea | 5 |
| Bois de Anue ⚠️ | Anue › Comarca de Pamplona | 5 |
| Bois de Anue (2) ⚠️ | Anue › Comarca de Pamplona | 5 |
| Bois de Allín / Allin (7) ⚠️ | Allín / Allin › Tierra Estella | 5 |
| Bois de Mendaza (3) ⚠️ | Mendaza › Tierra Estella | 5 |
| Bois de Oco ⚠️ | Oco › Tierra Estella | 5 |
| Bois de Ancín / Antzin (9) ⚠️ | Ancín / Antzin › Tierra Estella | 5 |
| Bois de Ancín / Antzin (10) ⚠️ | Ancín / Antzin › Tierra Estella | 5 |
| Bois de Azuelo (3) ⚠️ | Azuelo › Tierra Estella | 5 |
| Bois de Viana (4) ⚠️ | Viana › Tierra Estella | 5 |
| Bois de Bargota (11) ⚠️ | Bargota › Tierra Estella | 5 |
| Bois de Aras (11) ⚠️ | Aras › Tierra Estella | 5 |
| Bois de Viana (8) ⚠️ | Viana › Tierra Estella | 5 |
| Bois de Aras (16) ⚠️ | Aras › Tierra Estella | 5 |
| Bois de Viana (11) ⚠️ | Viana › Tierra Estella | 5 |
| Bois de Viana (15) ⚠️ | Viana › Tierra Estella | 5 |
| Bois de Oteiza (10) ⚠️ | Oteiza › Tierra Estella | 5 |
| Bois de Oteiza (26) ⚠️ | Oteiza › Tierra Estella | 5 |
| Bois de Oteiza (35) ⚠️ | Oteiza › Tierra Estella | 5 |
| Bois de Lerín (8) ⚠️ | Lerín › Tierra Estella | 5 |
| Bois de Oteiza (60) ⚠️ | Oteiza › Tierra Estella | 5 |
| Bois de Funes (12) ⚠️ | Funes › Ribera Alta | 5 |
| Bois de San Adrián (7) ⚠️ | San Adrián › Tierra Estella | 5 |
| Bois de Lazagurría (5) ⚠️ | Lazagurría › Tierra Estella | 5 |
| Bois de Lazagurría (14) ⚠️ | Lazagurría › Tierra Estella | 5 |
| Bois de Mendavia (28) ⚠️ | Mendavia › Tierra Estella | 5 |
| Bois de Lodosa (12) ⚠️ | Lodosa › Tierra Estella | 5 |
| Bois de Dicastillo (12) ⚠️ | Dicastillo › Tierra Estella | 5 |
| Bois de Isaba / Izaba ⚠️ | Isaba / Izaba › Pirineo | 5 |
| Forêt de Jaurrieta (6) ⚠️ | Jaurrieta › Pirineo | 5 |
| Forêt de Luzaide / Valcarlos (36) ⚠️ | Luzaide / Valcarlos › Pirineo | 5 |
| Forêt de Isaba / Izaba (97) ⚠️ | Isaba / Izaba › Pirineo | 5 |
| Forêt de Urzainqui / Urzainki (10) ⚠️ | Urzainqui / Urzainki › Pirineo | 5 |
| Forêt de Garde (22) ⚠️ | Garde › Pirineo | 5 |
| Forêt de Izalzu / Itzaltzu (5) ⚠️ | Izalzu / Itzaltzu › Pirineo | 5 |
| Forêt de Jaurrieta (20) ⚠️ | Jaurrieta › Pirineo | 5 |
| Forêt de Urraúl Alto (17) ⚠️ | Urraúl Alto › Prepirineo | 5 |
| Forêt de Urraúl Alto (18) ⚠️ | Urraúl Alto › Prepirineo | 5 |
| Forêt de Milagro (15) ⚠️ | Milagro › Ribera Alta | 5 |
| Forêt de Artazu ⚠️ | Artazu › Valdizarbe-Novenera | 5 |
| Forêt de Puente la Reina / Gares (12) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 5 |
| Forêt de Tudela (41) ⚠️ | Tudela › Ribera | 5 |
| Forêt de Tudela (71) ⚠️ | Tudela › Ribera | 5 |
| Forêt de Tudela (86) ⚠️ | Tudela › Ribera | 5 |
| Forêt de Cabanillas (4) ⚠️ | Cabanillas › Ribera | 5 |
| Forêt de Tudela (128) ⚠️ | Tudela › Ribera | 5 |
| Forêt de Tudela (159) ⚠️ | Tudela › Ribera | 5 |
| Forêt de Cabanillas (10) ⚠️ | Cabanillas › Ribera | 5 |
| Forêt de Cabanillas (31) ⚠️ | Cabanillas › Ribera | 5 |
| Forêt de Cabanillas (39) ⚠️ | Cabanillas › Ribera | 5 |
| Forêt de Ablitas (6) ⚠️ | Ablitas › Ribera | 5 |
| Forêt de Cintruénigo (26) ⚠️ | Cintruénigo › Ribera | 5 |
| Bengoda Parkea ⚠️ | Unzué / Untzue › Zona Media | 5 |
| Forêt de Castillonuevo / Gazteluberri (16) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 5 |
| Forêt de Lesaka (92) ⚠️ | Lesaka › Baztan-Bidasoa | 5 |
| Forêt de Doneztebe / Santesteban (42) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 5 |
| Forêt de Doneztebe / Santesteban (43) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 5 |
| Forêt de Ituren (41) ⚠️ | Ituren › Baztan-Bidasoa | 5 |
| Forêt de Urdazubi / Urdax (30) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 5 |
| Forêt de Leitza (18) ⚠️ | Leitza › Larraun-Leitzaldea | 5 |
| Forêt de Altsasu / Alsasua (41) ⚠️ | Altsasu / Alsasua › Sakana | 5 |
| Parque de los Mogotes ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 5 |
| Konstituzio parkea ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 4 |
| Parque MTM ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 4 |
| Parc de Valle de Egüés / Eguesibar (2) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 4 |
| Parque Ibaialde ⚠️ | Aranguren › Comarca de Pamplona | 4 |
| Forêt de Isaba / Izaba (7) ⚠️ | Isaba / Izaba › Pirineo | 4 |
| Forêt de Ochagavía / Otsagabia (2) ⚠️ | Ochagavía / Otsagabia › Pirineo | 4 |
| Forêt de Carcastillo ⚠️ | Carcastillo › Zona Media | 4 |
| Forêt de Cortes ⚠️ | Cortes › Ribera | 4 |
| Forêt de Atetz ⚠️ | Atetz › Comarca de Pamplona | 4 |
| Forêt de Baztan (31) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Val de Goñi / Goñerri (2) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 4 |
| Forêt de Luzaide / Valcarlos (10) ⚠️ | Luzaide / Valcarlos › Pirineo | 4 |
| Forêt de Funes (12) ⚠️ | Funes › Ribera Alta | 4 |
| Forêt de Luquin ⚠️ | Luquin › Tierra Estella | 4 |
| Forêt de Urbasa mendia (2) ⚠️ | Urbasa mendia › Sakana | 4 |
| Forêt de Bardenas Reales (21) ⚠️ | Bardenas Reales › Ribera | 4 |
| Forêt de Bardenas Reales (23) ⚠️ | Bardenas Reales › Ribera | 4 |
| Forêt de Cabredo (3) ⚠️ | Cabredo › Tierra Estella | 4 |
| Forêt de Azuelo (6) ⚠️ | Azuelo › Tierra Estella | 4 |
| Forêt de Baztan (90) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Baztan (96) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Ibargoiti (12) ⚠️ | Ibargoiti › Prepirineo | 4 |
| Forêt de Ablitas (2) ⚠️ | Ablitas › Ribera | 4 |
| Forêt de Luzaide / Valcarlos (32) ⚠️ | Luzaide / Valcarlos › Pirineo | 4 |
| Forêt de Valle de Yerri / Deierri (10) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 4 |
| Forêt de Ayegui / Aiegi (4) ⚠️ | Ayegui / Aiegi › Tierra Estella | 4 |
| Forêt de Cizur (15) ⚠️ | Cizur › Comarca de Pamplona | 4 |
| Forêt de Lesaka (2) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Forêt de Lekunberri (8) ⚠️ | Lekunberri › Larraun-Leitzaldea | 4 |
| Forêt de Valle de Elorz / Elortzibar (4) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 4 |
| Parque Mugartea ⚠️ | Aranguren › Comarca de Pamplona | 4 |
| La Chopera (2) ⚠️ | Sartaguda › Tierra Estella | 4 |
| Bois de Lesaka (8) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Forêt de Bera (9) ⚠️ | Bera › Baztan-Bidasoa | 4 |
| Forêt de Lesaka (27) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Forêt de Lesaka (55) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Bois de Baztan (12) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Etxalar (15) ⚠️ | Etxalar › Baztan-Bidasoa | 4 |
| Forêt de Arantza (3) ⚠️ | Arantza › Baztan-Bidasoa | 4 |
| Forêt de Etxalar (48) ⚠️ | Etxalar › Baztan-Bidasoa | 4 |
| Forêt de Etxalar (62) ⚠️ | Etxalar › Baztan-Bidasoa | 4 |
| Forêt de Etxalar (66) ⚠️ | Etxalar › Baztan-Bidasoa | 4 |
| Forêt de Igantzi (32) ⚠️ | Igantzi › Baztan-Bidasoa | 4 |
| Forêt de Arantza (18) ⚠️ | Arantza › Baztan-Bidasoa | 4 |
| Forêt de Arantza (43) ⚠️ | Arantza › Baztan-Bidasoa | 4 |
| Forêt de Doneztebe / Santesteban (19) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 4 |
| Forêt de Ituren (7) ⚠️ | Ituren › Baztan-Bidasoa | 4 |
| Forêt de Baztan (215) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Baztan (220) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Zugarramurdi (3) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 4 |
| Bois de Orkoien (2) ⚠️ | Orkoien › Comarca de Pamplona | 4 |
| Bois de Sangüesa / Zangoza (2) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 4 |
| Bois de Sangüesa / Zangoza (3) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 4 |
| Forêt de Ziordia (5) ⚠️ | Ziordia › Sakana | 4 |
| Forêt de Beriáin ⚠️ | Beriáin › Comarca de Pamplona | 4 |
| Forêt de Cendea de Olza / Oltza Zendea (11) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 4 |
| Forêt de Esteribar (29) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Galar (28) ⚠️ | Cizur › Comarca de Pamplona | 4 |
| Forêt de Valle de Egüés / Eguesibar (13) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 4 |
| Forêt de Bidaurreta (2) ⚠️ | Bidaurreta › Comarca de Pamplona | 4 |
| Forêt de Belascoáin (3) ⚠️ | Belascoáin › Comarca de Pamplona | 4 |
| Forêt de Valle de Egüés / Eguesibar (29) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 4 |
| Forêt de Ezcabarte (38) ⚠️ | Ezcabarte › Comarca de Pamplona | 4 |
| Forêt de Ezcabarte (44) ⚠️ | Ezcabarte › Comarca de Pamplona | 4 |
| Forêt de Javier (20) ⚠️ | Javier › Comarca de Sangüesa | 4 |
| Forêt de Sangüesa / Zangoza (57) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 4 |
| Forêt de Valle de Elorz / Elortzibar (25) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 4 |
| Forêt de Oláibar (20) ⚠️ | Oláibar › Comarca de Pamplona | 4 |
| Forêt de Tiebas-Muruarte de Reta (11) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 4 |
| Forêt de Sangüesa / Zangoza (99) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 4 |
| Forêt de Valle de Egüés / Eguesibar (59) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 4 |
| Forêt de Valle de Egüés / Eguesibar (90) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 4 |
| Forêt de Berrioplano / Berriobeiti (8) ⚠️ | Berriozar › Comarca de Pamplona | 4 |
| Forêt de Irañeta (2) ⚠️ | Irañeta › Sakana | 4 |
| Forêt de Arakil (25) ⚠️ | Arakil › Sakana | 4 |
| Forêt de Orbaizeta (20) ⚠️ | Orbaizeta › Pirineo | 4 |
| Forêt de Cendea de Olza / Oltza Zendea (16) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 4 |
| Forêt de Urdazubi / Urdax (7) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 4 |
| Forêt de Urdazubi / Urdax (10) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 4 |
| Forêt de Esteribar (80) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (83) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Iza / Itza (47) ⚠️ | Iza / Itza › Comarca de Pamplona | 4 |
| Forêt de Saldias (8) ⚠️ | Saldias › Baztan-Bidasoa | 4 |
| Forêt de Eratsun (12) ⚠️ | Eratsun › Baztan-Bidasoa | 4 |
| Forêt de Eratsun (21) ⚠️ | Eratsun › Baztan-Bidasoa | 4 |
| Forêt de Petilla de Aragón (26) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 4 |
| Forêt de Goizueta (48) ⚠️ | Goizueta › Larraun-Leitzaldea | 4 |
| Forêt de Ergoiena (8) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Ergoiena (9) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Ergoiena (21) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Goizueta (70) ⚠️ | Goizueta › Larraun-Leitzaldea | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (32) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Ergoiena (39) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Ergoiena (41) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Ergoiena (46) ⚠️ | Ergoiena › Sakana | 4 |
| Forêt de Petilla de Aragón (31) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (41) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Goizueta (100) ⚠️ | Goizueta › Larraun-Leitzaldea | 4 |
| Forêt de Goizueta (104) ⚠️ | Goizueta › Larraun-Leitzaldea | 4 |
| Forêt de Bakaiku (5) ⚠️ | Bakaiku › Sakana | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (53) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (56) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Urdiain (5) ⚠️ | Iturmendi › Sakana | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (62) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Esteribar (105) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (106) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (116) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (117) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (127) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (128) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Urdiain (16) ⚠️ | Urdiain › Sakana | 4 |
| Bois de Ultzama ⚠️ | Ultzama › Comarca de Pamplona | 4 |
| Forêt de Altsasu / Alsasua (14) ⚠️ | Altsasu / Alsasua › Sakana | 4 |
| Forêt de Juslapeña / Txulapain (29) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 4 |
| Forêt de Olite / Erriberri (2) ⚠️ | Olite / Erriberri › Zona Media | 4 |
| Forêt de Olite / Erriberri (7) ⚠️ | Olite / Erriberri › Zona Media | 4 |
| Forêt de Olite / Erriberri (10) ⚠️ | Olite / Erriberri › Zona Media | 4 |
| Bois de Sangüesa / Zangoza (9) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 4 |
| Forêt de Odieta (8) ⚠️ | Odieta › Comarca de Pamplona | 4 |
| Forêt de Monreal / Elo (16) ⚠️ | Monreal / Elo › Prepirineo | 4 |
| Forêt de Esteribar (139) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (142) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Urroz Villa / Urrotz (11) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 4 |
| Forêt de Esteribar (150) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Unciti (8) ⚠️ | Unciti › Prepirineo | 4 |
| Forêt de Petilla de Aragón (39) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 4 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (65) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 4 |
| Forêt de Esteribar (162) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Esteribar (166) ⚠️ | Esteribar › Comarca de Pamplona | 4 |
| Forêt de Romanzado / Erromantzatua (13) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 4 |
| Forêt de Izagaondoa (14) ⚠️ | Izagaondoa › Prepirineo | 4 |
| Forêt de Izagaondoa (15) ⚠️ | Izagaondoa › Prepirineo | 4 |
| Forêt de Izagaondoa (16) ⚠️ | Izagaondoa › Prepirineo | 4 |
| Forêt de Unciti (13) ⚠️ | Unciti › Prepirineo | 4 |
| Forêt de Tudela (23) ⚠️ | Tudela › Ribera | 4 |
| Forêt de Valtierra (17) ⚠️ | Valtierra › Ribera | 4 |
| Forêt de Valtierra (18) ⚠️ | Valtierra › Ribera | 4 |
| Forêt de Lumbier (21) ⚠️ | Lumbier › Comarca de Sangüesa | 4 |
| Forêt de Erro (33) ⚠️ | Erro › Pirineo | 4 |
| Forêt de Orbaizeta (23) ⚠️ | Orbaizeta › Pirineo | 4 |
| Forêt de Auritz / Burguete (7) ⚠️ | Auritz / Burguete › Pirineo | 4 |
| Bois de Miranda de Arga (7) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 4 |
| Bois de Navascués / Nabaskoze (11) ⚠️ | Navascués / Nabaskoze › Pirineo | 4 |
| Bois de Navascués / Nabaskoze (12) ⚠️ | Navascués / Nabaskoze › Pirineo | 4 |
| Bois de Navascués / Nabaskoze (14) ⚠️ | Navascués / Nabaskoze › Pirineo | 4 |
| Bois de Vidángoz / Bidankoze ⚠️ | Vidángoz / Bidankoze › Pirineo | 4 |
| Bois de Urraúl Bajo (3) ⚠️ | Urraúl Bajo › Prepirineo | 4 |
| Bois de Aoiz / Agoitz ⚠️ | Aoiz / Agoitz › Prepirineo | 4 |
| Bois de Lónguida / Longida (7) ⚠️ | Lónguida / Longida › Prepirineo | 4 |
| Forêt de Tafalla (14) ⚠️ | Tafalla › Zona Media | 4 |
| Forêt de Lerín (2) ⚠️ | Lerín › Tierra Estella | 4 |
| Bois de Unciti (3) ⚠️ | Unciti › Prepirineo | 4 |
| Bois de Izagaondoa (10) ⚠️ | Izagaondoa › Prepirineo | 4 |
| Bois de Lumbier (4) ⚠️ | Lumbier › Comarca de Sangüesa | 4 |
| Bois de Cáseda (6) ⚠️ | Cáseda › Comarca de Sangüesa | 4 |
| Bois de Cáseda (10) ⚠️ | Cáseda › Comarca de Sangüesa | 4 |
| Bois de Cáseda (17) ⚠️ | Cáseda › Comarca de Sangüesa | 4 |
| Bois de Cáseda (18) ⚠️ | Cáseda › Comarca de Sangüesa | 4 |
| Forêt de Cáseda (9) ⚠️ | Cáseda › Comarca de Sangüesa | 4 |
| Bois de Leache / Leatxe ⚠️ | Leache / Leatxe › Comarca de Sangüesa | 4 |
| Bois de San Martín de Unx (6) ⚠️ | San Martín de Unx › Zona Media | 4 |
| Bois de Ujué / Uxue (10) ⚠️ | Ujué / Uxue › Zona Media | 4 |
| Bois de Ujué / Uxue (24) ⚠️ | Ujué / Uxue › Zona Media | 4 |
| Bois de Ujué / Uxue (26) ⚠️ | Ujué / Uxue › Zona Media | 4 |
| Bois de Ujué / Uxue (40) ⚠️ | Ujué / Uxue › Zona Media | 4 |
| Bois de Murillo el Cuende (3) ⚠️ | Murillo el Cuende › Zona Media | 4 |
| Bois de Murillo el Fruto (6) ⚠️ | Murillo el Fruto › Zona Media | 4 |
| Bois de Pitillas (9) ⚠️ | Pitillas › Zona Media | 4 |
| Bois de Santacara (11) ⚠️ | Santacara › Zona Media | 4 |
| Bois de Falces (9) ⚠️ | Falces › Ribera Alta | 4 |
| Forêt de Berbinzana (12) ⚠️ | Berbinzana › Valdizarbe-Novenera | 4 |
| Forêt de Larraga (9) ⚠️ | Larraga › Valdizarbe-Novenera | 4 |
| Forêt de Larraga (18) ⚠️ | Larraga › Valdizarbe-Novenera | 4 |
| Bois de Artajona (12) ⚠️ | Artajona › Valdizarbe-Novenera | 4 |
| Bois de Añorbe (3) ⚠️ | Añorbe › Valdizarbe-Novenera | 4 |
| Bois de Unzué / Untzue ⚠️ | Unzué / Untzue › Zona Media | 4 |
| Bois de Añorbe (9) ⚠️ | Añorbe › Valdizarbe-Novenera | 4 |
| Bois de Olóriz / Oloritz (3) ⚠️ | Olóriz / Oloritz › Zona Media | 4 |
| Bois de Olóriz / Oloritz (25) ⚠️ | Olóriz / Oloritz › Zona Media | 4 |
| Bois de Biurrun-Olcoz (3) ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 4 |
| Bois de Úcar (4) ⚠️ | Úcar › Valdizarbe-Novenera | 4 |
| Bois de Adiós (5) ⚠️ | Adiós › Valdizarbe-Novenera | 4 |
| Bois de Puente la Reina / Gares (7) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 4 |
| Bois de Puente la Reina / Gares (9) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 4 |
| Bois de Mendigorria (2) ⚠️ | Mendigorria › Valdizarbe-Novenera | 4 |
| Bois de Artajona (25) ⚠️ | Artajona › Valdizarbe-Novenera | 4 |
| Bois de Artajona (30) ⚠️ | Artajona › Valdizarbe-Novenera | 4 |
| Bois de Artajona (37) ⚠️ | Artajona › Valdizarbe-Novenera | 4 |
| Bois de Carcastillo (13) ⚠️ | Carcastillo › Zona Media | 4 |
| Bois de Carcastillo (24) ⚠️ | Carcastillo › Zona Media | 4 |
| Bois de Carcastillo (34) ⚠️ | Carcastillo › Zona Media | 4 |
| Bois de Carcastillo (40) ⚠️ | Carcastillo › Zona Media | 4 |
| Bois de Carcastillo (43) ⚠️ | Santacara › Zona Media | 4 |
| Bois de Murillo el Cuende (13) ⚠️ | Murillo el Cuende › Zona Media | 4 |
| Bois de Murillo el Cuende (15) ⚠️ | Murillo el Cuende › Zona Media | 4 |
| Bois de Murillo el Cuende (22) ⚠️ | Murillo el Cuende › Zona Media | 4 |
| Bois de Val de Goñi / Goñerri (3) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 4 |
| Bois de Val de Goñi / Goñerri (13) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 4 |
| Bois de Salinas de Oro / Jaitz (2) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 4 |
| Bois de Valle de Yerri / Deierri (7) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 4 |
| Bois de Valle de Yerri / Deierri (16) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 4 |
| Bois de Valle de Yerri / Deierri (40) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 4 |
| Bois de Abárzuza / Abartzuza (4) ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 4 |
| Bois de Baztan (32) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Bois de Baztan (37) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Bois de Oiz (4) ⚠️ | Oiz › Baztan-Bidasoa | 4 |
| Bois de Beintza-Labaien (7) ⚠️ | Beintza-Labaien › Baztan-Bidasoa | 4 |
| Bois de Leitza (13) ⚠️ | Leitza › Larraun-Leitzaldea | 4 |
| Bois de Larraun (28) ⚠️ | Larraun › Larraun-Leitzaldea | 4 |
| Bois de Basaburua (5) ⚠️ | Basaburua › Larraun-Leitzaldea | 4 |
| Bois de Basaburua (12) ⚠️ | Basaburua › Larraun-Leitzaldea | 4 |
| Bois de Lantz ⚠️ | Lantz › Comarca de Pamplona | 4 |
| Forêt de Lantz (2) ⚠️ | Lantz › Comarca de Pamplona | 4 |
| Bois de Anue (3) ⚠️ | Anue › Comarca de Pamplona | 4 |
| Bois de Allín / Allin (6) ⚠️ | Allín / Allin › Tierra Estella | 4 |
| Bois de Metauten (8) ⚠️ | Metauten › Tierra Estella | 4 |
| Bois de Genevilla (2) ⚠️ | Genevilla › Tierra Estella | 4 |
| Bois de Abáigar (2) ⚠️ | Villamayor de Monjardín › Tierra Estella | 4 |
| Bois de Igúzquiza ⚠️ | Igúzquiza › Tierra Estella | 4 |
| Bois de Igúzquiza (3) ⚠️ | Igúzquiza › Tierra Estella | 4 |
| Bois de Espronceda (5) ⚠️ | Espronceda › Tierra Estella | 4 |
| Bois de Azuelo (4) ⚠️ | Azuelo › Tierra Estella | 4 |
| Bois de Sansol (2) ⚠️ | Sansol › Tierra Estella | 4 |
| Bois de Aras (5) ⚠️ | Aras › Tierra Estella | 4 |
| Bois de Bargota (9) ⚠️ | Bargota › Tierra Estella | 4 |
| Bois de Aras (12) ⚠️ | Aras › Tierra Estella | 4 |
| Bois de Viana (10) ⚠️ | Viana › Tierra Estella | 4 |
| Bois de Aras (20) ⚠️ | Aras › Tierra Estella | 4 |
| Bois de Cirauqui / Zirauki (8) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 4 |
| Bois de Villatuerta (10) ⚠️ | Villatuerta › Tierra Estella | 4 |
| Bois de Valle de Yerri / Deierri (68) ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 4 |
| Bois de Villatuerta (18) ⚠️ | Villatuerta › Tierra Estella | 4 |
| Bois de Aberin (2) ⚠️ | Aberin › Tierra Estella | 4 |
| Bois de Oteiza (20) ⚠️ | Oteiza › Tierra Estella | 4 |
| Bois de Oteiza (21) ⚠️ | Oteiza › Tierra Estella | 4 |
| Bois de Oteiza (27) ⚠️ | Oteiza › Tierra Estella | 4 |
| Bois de Oteiza (34) ⚠️ | Oteiza › Tierra Estella | 4 |
| Bois de Larraga (12) ⚠️ | Larraga › Valdizarbe-Novenera | 4 |
| Bois de Larraga (13) ⚠️ | Larraga › Valdizarbe-Novenera | 4 |
| Bois de Oteiza (56) ⚠️ | Oteiza › Tierra Estella | 4 |
| Bois de Lerín (14) ⚠️ | Lerín › Tierra Estella | 4 |
| Bois de Milagro (3) ⚠️ | Milagro › Ribera Alta | 4 |
| Forêt de Lesaka (73) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Bois de Azagra (4) ⚠️ | Azagra › Ribera Alta | 4 |
| Bois de Andosilla (3) ⚠️ | Andosilla › Tierra Estella | 4 |
| Bois de Andosilla (4) ⚠️ | Andosilla › Tierra Estella | 4 |
| Bois de Peralta / Azkoien (14) ⚠️ | Peralta / Azkoien › Ribera Alta | 4 |
| Bois de Mendavia (6) ⚠️ | Mendavia › Tierra Estella | 4 |
| Bois de Mendavia (11) ⚠️ | Mendavia › Tierra Estella | 4 |
| Bois de San Adrián (11) ⚠️ | San Adrián › Tierra Estella | 4 |
| Bois de Lodosa (4) ⚠️ | Lodosa › Tierra Estella | 4 |
| Bois de Lazagurría (7) ⚠️ | Lazagurría › Tierra Estella | 4 |
| Bois de Mendavia (27) ⚠️ | Mendavia › Tierra Estella | 4 |
| Bois de Los Arcos (6) ⚠️ | Los Arcos › Tierra Estella | 4 |
| Bois de Allo (3) ⚠️ | Allo › Tierra Estella | 4 |
| Bois de Allo (4) ⚠️ | Allo › Tierra Estella | 4 |
| Forêt de Morentin (7) ⚠️ | Morentin › Tierra Estella | 4 |
| Forêt de Morentin (17) ⚠️ | Dicastillo › Tierra Estella | 4 |
| Forêt de Dicastillo (8) ⚠️ | Dicastillo › Tierra Estella | 4 |
| Forêt de Urzainqui / Urzainki (5) ⚠️ | Urzainqui / Urzainki › Pirineo | 4 |
| Forêt de Isaba / Izaba (109) ⚠️ | Isaba / Izaba › Pirineo | 4 |
| Forêt de Isaba / Izaba (113) ⚠️ | Isaba / Izaba › Pirineo | 4 |
| Forêt de Jaurrieta (31) ⚠️ | Jaurrieta › Pirineo | 4 |
| Forêt de Jaurrieta (32) ⚠️ | Jaurrieta › Pirineo | 4 |
| Forêt de Jaurrieta (34) ⚠️ | Jaurrieta › Pirineo | 4 |
| Forêt de Jaurrieta (38) ⚠️ | Jaurrieta › Pirineo | 4 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu (2) ⚠️ | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 4 |
| Forêt de Arce / Artzi (23) ⚠️ | Arce / Artzi › Prepirineo | 4 |
| Forêt de Urraúl Alto (16) ⚠️ | Urraúl Alto › Prepirineo | 4 |
| Forêt de Marcilla (9) ⚠️ | Marcilla › Ribera Alta | 4 |
| Forêt de Fitero (41) ⚠️ | Fitero › Ribera | 4 |
| Forêt de Villafranca (20) ⚠️ | Villafranca › Ribera Alta | 4 |
| Forêt de Arguedas (37) ⚠️ | Arguedas › Ribera | 4 |
| Forêt de Arguedas (56) ⚠️ | Arguedas › Ribera | 4 |
| Forêt de Arguedas (64) ⚠️ | Arguedas › Ribera | 4 |
| Forêt de Castejón (15) ⚠️ | Castejón › Ribera | 4 |
| Forêt de Tudela (73) ⚠️ | Tudela › Ribera | 4 |
| Forêt de Tudela (115) ⚠️ | Tudela › Ribera | 4 |
| Forêt de Tudela (116) ⚠️ | Tudela › Ribera | 4 |
| Forêt de Cabanillas (11) ⚠️ | Cabanillas › Ribera | 4 |
| Forêt de Cabanillas (14) ⚠️ | Cabanillas › Ribera | 4 |
| Forêt de Cabanillas (21) ⚠️ | Cabanillas › Ribera | 4 |
| Forêt de Cabanillas (22) ⚠️ | Cabanillas › Ribera | 4 |
| Forêt de Allín / Allin (4) ⚠️ | Allín / Allin › Tierra Estella | 4 |
| Forêt de Ablitas (3) ⚠️ | Ablitas › Ribera | 4 |
| Forêt de Fitero (49) ⚠️ | Fitero › Ribera | 4 |
| Parque Irulegui ⚠️ | Aranguren › Comarca de Pamplona | 4 |
| Forêt de Lesaka (108) ⚠️ | Lesaka › Baztan-Bidasoa | 4 |
| Forêt de Bera (93) ⚠️ | Bera › Baztan-Bidasoa | 4 |
| Forêt de Etxalar (85) ⚠️ | Etxalar › Baztan-Bidasoa | 4 |
| Forêt de Igantzi (45) ⚠️ | Igantzi › Baztan-Bidasoa | 4 |
| Forêt de Baztan (475) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Forêt de Baztan (481) ⚠️ | Baztan › Baztan-Bidasoa | 4 |
| Takonera ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 4 |
| Forêt de Urdazubi / Urdax (29) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 4 |
| Forêt de Ezkurra (48) ⚠️ | Ezkurra › Baztan-Bidasoa | 4 |
| Forêt de Goizueta (135) ⚠️ | Goizueta › Larraun-Leitzaldea | 4 |
| Parc de Pamplona / Iruña (2) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Forêt de Azagra ⚠️ | Azagra › Ribera Alta | 3 |
| Forêt de Tafalla ⚠️ | Tafalla › Zona Media | 3 |
| Parque del Castillo de Gorraiz ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Orbaizeta (2) ⚠️ | Orbaizeta › Pirineo | 3 |
| Bois de Villafranca ⚠️ | Villafranca › Ribera Alta | 3 |
| Forêt de Baztan (22) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Azuelo (2) ⚠️ | Azuelo › Tierra Estella | 3 |
| Forêt de Isaba / Izaba (21) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Baztan (40) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Funes (10) ⚠️ | Funes › Ribera Alta | 3 |
| Forêt de Isaba / Izaba (34) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Baztan (60) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Mendavia (2) ⚠️ | Mendavia › Tierra Estella | 3 |
| Forêt de Puente la Reina / Gares (3) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 3 |
| Forêt de Castillonuevo / Gazteluberri (5) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 3 |
| Forêt de Isaba / Izaba (49) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Baztan (95) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Peralta / Azkoien (12) ⚠️ | Peralta / Azkoien › Ribera Alta | 3 |
| Forêt de Funes (20) ⚠️ | Funes › Ribera Alta | 3 |
| Forêt de Torralba del Río (5) ⚠️ | Torralba del Río › Tierra Estella | 3 |
| Forêt de Petilla de Aragón (12) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 3 |
| Forêt de Yesa (5) ⚠️ | Yesa › Comarca de Sangüesa | 3 |
| Forêt de Navascués / Nabaskoze (16) ⚠️ | Navascués / Nabaskoze › Pirineo | 3 |
| Forêt de Petilla de Aragón (18) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 3 |
| Forêt de Javier (15) ⚠️ | Javier › Comarca de Sangüesa | 3 |
| Forêt de Isaba / Izaba (75) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Parc de Aranguren (17) ⚠️ | Aranguren › Comarca de Pamplona | 3 |
| Parc de Pamplona / Iruña (22) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Bosque de Mendillorri ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Bois de Lesaka ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Lesaka (4) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Bois de Lesaka (3) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Lekunberri (2) ⚠️ | Lekunberri › Larraun-Leitzaldea | 3 |
| Forêt de Lekunberri (6) ⚠️ | Lekunberri › Larraun-Leitzaldea | 3 |
| Forêt de Lekunberri (7) ⚠️ | Lekunberri › Larraun-Leitzaldea | 3 |
| Forêt de Larraun (3) ⚠️ | Larraun › Larraun-Leitzaldea | 3 |
| Forêt de Larraun (11) ⚠️ | Larraun › Larraun-Leitzaldea | 3 |
| Forêt de Sartaguda (5) ⚠️ | Sartaguda › Tierra Estella | 3 |
| Forêt de Sartaguda (9) ⚠️ | Sartaguda › Tierra Estella | 3 |
| Forêt de Galar (27) ⚠️ | Galar › Comarca de Pamplona | 3 |
| Itxaropen parkea ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (5) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Bois de Huarte / Uharte ⚠️ | Huarte / Uharte › Comarca de Pamplona | 3 |
| Bois de Araitz (8) ⚠️ | Araitz › Larraun-Leitzaldea | 3 |
| Los llanos ⚠️ | Estella-Lizarra › Tierra Estella | 3 |
| Forêt de Lesaka (24) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Bera (18) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Bera (27) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Lesaka (42) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Lesaka (56) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Lumbier (10) ⚠️ | Lumbier › Comarca de Sangüesa | 3 |
| Forêt de Liédena (2) ⚠️ | Liédena › Comarca de Sangüesa | 3 |
| Forêt de Baztan (125) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (130) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Bera (45) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Bera (46) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Bera (58) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Bera (63) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Etxalar (4) ⚠️ | Etxalar › Baztan-Bidasoa | 3 |
| Forêt de Igantzi ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Lesaka (71) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Igantzi (22) ⚠️ | Igantzi › Baztan-Bidasoa | 3 |
| Forêt de Arantza (5) ⚠️ | Arantza › Baztan-Bidasoa | 3 |
| Forêt de Etxalar (59) ⚠️ | Etxalar › Baztan-Bidasoa | 3 |
| Forêt de Etxalar (65) ⚠️ | Etxalar › Baztan-Bidasoa | 3 |
| Forêt de Arantza (28) ⚠️ | Arantza › Baztan-Bidasoa | 3 |
| Forêt de Arantza (37) ⚠️ | Arantza › Baztan-Bidasoa | 3 |
| Forêt de Arantza (38) ⚠️ | Arantza › Baztan-Bidasoa | 3 |
| Forêt de Igantzi (34) ⚠️ | Igantzi › Baztan-Bidasoa | 3 |
| Forêt de Bertizarana (7) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 3 |
| Forêt de Doneztebe / Santesteban (16) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 3 |
| Forêt de Doneztebe / Santesteban (17) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 3 |
| Forêt de Ituren (28) ⚠️ | Ituren › Baztan-Bidasoa | 3 |
| Forêt de Zubieta (8) ⚠️ | Zubieta › Baztan-Bidasoa | 3 |
| Forêt de Elgorriaga (18) ⚠️ | Elgorriaga › Baztan-Bidasoa | 3 |
| Forêt de Zubieta (19) ⚠️ | Zubieta › Baztan-Bidasoa | 3 |
| Forêt de Bertizarana (23) ⚠️ | Bertizarana › Baztan-Bidasoa | 3 |
| Forêt de Baztan (179) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (188) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (210) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (217) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (224) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Etxalar (81) ⚠️ | Etxalar › Baztan-Bidasoa | 3 |
| Forêt de Baztan (252) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (263) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (285) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (313) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (366) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Parc de Pamplona / Iruña (50) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Parc de Ansoáin / Antsoain (4) ⚠️ | Ansoáin / Antsoain › Comarca de Pamplona | 3 |
| Forêt de Orkoien ⚠️ | Orkoien › Comarca de Pamplona | 3 |
| Bois de Sangüesa / Zangoza ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 3 |
| Bois de Ziordia (4) ⚠️ | Ziordia › Sakana | 3 |
| Forêt de Orkoien (3) ⚠️ | Orkoien › Comarca de Pamplona | 3 |
| Forêt de Esteribar (30) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Huarte / Uharte (4) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 3 |
| Forêt de Bidaurreta (9) ⚠️ | Bidaurreta › Comarca de Pamplona | 3 |
| Forêt de Belascoáin (5) ⚠️ | Belascoáin › Comarca de Pamplona | 3 |
| Bosque Experimental de Ilundain ⚠️ | Aranguren › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (23) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (27) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Belascoáin (9) ⚠️ | Belascoáin › Comarca de Pamplona | 3 |
| Forêt de Belascoáin (10) ⚠️ | Belascoáin › Comarca de Pamplona | 3 |
| Forêt de Ezcabarte (13) ⚠️ | Ezcabarte › Comarca de Pamplona | 3 |
| Forêt de Ezcabarte (39) ⚠️ | Ezcabarte › Comarca de Pamplona | 3 |
| Forêt de Ezcabarte (42) ⚠️ | Ezcabarte › Comarca de Pamplona | 3 |
| Forêt de Zabalza / Zabaltza (7) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 3 |
| Forêt de Oláibar (12) ⚠️ | Oláibar › Comarca de Pamplona | 3 |
| Forêt de Cáseda (7) ⚠️ | Cáseda › Comarca de Sangüesa | 3 |
| Forêt de Sangüesa / Zangoza (48) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 3 |
| Forêt de Valle de Elorz / Elortzibar (29) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 3 |
| Forêt de Valle de Elorz / Elortzibar (33) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 3 |
| Forêt de Monreal / Elo (5) ⚠️ | Monreal / Elo › Prepirineo | 3 |
| Forêt de Sangüesa / Zangoza (94) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 3 |
| Forêt de Sangüesa / Zangoza (96) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 3 |
| Forêt de Sangüesa / Zangoza (107) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 3 |
| Forêt de Esteribar (56) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (50) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (56) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Valle de Egüés / Eguesibar (67) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 3 |
| Forêt de Tiebas-Muruarte de Reta (14) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 3 |
| Forêt de Ezkurra (4) ⚠️ | Ezkurra › Baztan-Bidasoa | 3 |
| Bois de Cendea de Olza / Oltza Zendea (4) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 3 |
| Parc de Burlada / Burlata (3) ⚠️ | Burlada / Burlata › Comarca de Pamplona | 3 |
| Parc de Pamplona / Iruña (80) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Forêt de Iza / Itza (7) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Irurtzun (8) ⚠️ | Irurtzun › Sakana | 3 |
| Forêt de Irurtzun (11) ⚠️ | Irurtzun › Sakana | 3 |
| Forêt de Iza / Itza (22) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Iza / Itza (24) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Arakil (35) ⚠️ | Arakil › Sakana | 3 |
| Forêt de Berrioplano / Berriobeiti (22) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 3 |
| Forêt de Urdazubi / Urdax (17) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 3 |
| Forêt de Urdazubi / Urdax (24) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 3 |
| Forêt de Esteribar (81) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Saldias (9) ⚠️ | Saldias › Baztan-Bidasoa | 3 |
| Forêt de Eratsun (19) ⚠️ | Eratsun › Baztan-Bidasoa | 3 |
| Forêt de Cendea de Olza / Oltza Zendea (21) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 3 |
| Forêt de Arakil (49) ⚠️ | Arakil › Sakana | 3 |
| Forêt de Juslapeña / Txulapain (11) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 3 |
| Forêt de Arakil (55) ⚠️ | Arakil › Sakana | 3 |
| Forêt de Ezkurra (40) ⚠️ | Ezkurra › Baztan-Bidasoa | 3 |
| Forêt de Arruazu (4) ⚠️ | Arruazu › Sakana | 3 |
| Forêt de Petilla de Aragón (23) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 3 |
| Forêt de Petilla de Aragón (24) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 3 |
| Forêt de Liédena (11) ⚠️ | Liédena › Comarca de Sangüesa | 3 |
| Forêt de Lumbier (13) ⚠️ | Lumbier › Comarca de Sangüesa | 3 |
| Forêt de Iza / Itza (56) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Iza / Itza (61) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Goizueta (19) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Iza / Itza (72) ⚠️ | Iza / Itza › Comarca de Pamplona | 3 |
| Forêt de Yesa (25) ⚠️ | Yesa › Comarca de Sangüesa | 3 |
| Forêt de Yesa (31) ⚠️ | Yesa › Comarca de Sangüesa | 3 |
| Forêt de Esteribar (85) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (86) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (88) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (94) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (18) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Goizueta (29) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (21) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (26) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (31) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Ergoiena (6) ⚠️ | Ergoiena › Sakana | 3 |
| Forêt de Ergoiena (13) ⚠️ | Ergoiena › Sakana | 3 |
| Forêt de Ergoiena (16) ⚠️ | Ergoiena › Sakana | 3 |
| Forêt de Uharte Arakil (15) ⚠️ | Uharte Arakil › Sakana | 3 |
| Forêt de Cendea de Olza / Oltza Zendea (33) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 3 |
| Forêt de Goizueta (84) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Cendea de Olza / Oltza Zendea (35) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 3 |
| Forêt de Petilla de Aragón (33) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (40) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (42) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Etxarri Aranatz (11) ⚠️ | Etxarri Aranatz › Sakana | 3 |
| Forêt de Goizueta (106) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Goizueta (110) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Bakaiku (3) ⚠️ | Bakaiku › Sakana | 3 |
| Forêt de Bakaiku (8) ⚠️ | Bakaiku › Sakana | 3 |
| Forêt de Urdiain (3) ⚠️ | Urdiain › Sakana | 3 |
| Forêt de Monreal / Elo (9) ⚠️ | Monreal / Elo › Prepirineo | 3 |
| Forêt de Monreal / Elo (11) ⚠️ | Monreal / Elo › Prepirineo | 3 |
| Forêt de Goizueta (115) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Goizueta (116) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Goizueta (118) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (63) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Iturmendi (5) ⚠️ | Iturmendi › Sakana | 3 |
| Forêt de Juslapeña / Txulapain (23) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 3 |
| Forêt de Esteribar (102) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (125) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (126) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (129) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Urdiain (10) ⚠️ | Urdiain › Sakana | 3 |
| Forêt de Juslapeña / Txulapain (24) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 3 |
| Bois de Ultzama (3) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Forêt de Juslapeña / Txulapain (26) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 3 |
| Forêt de Altsasu / Alsasua (21) ⚠️ | Altsasu / Alsasua › Sakana | 3 |
| Forêt de Anue (5) ⚠️ | Anue › Comarca de Pamplona | 3 |
| Forêt de Ultzama (9) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Forêt de Monreal / Elo (12) ⚠️ | Monreal / Elo › Prepirineo | 3 |
| Forêt de Olite / Erriberri (5) ⚠️ | Olite / Erriberri › Zona Media | 3 |
| Forêt de Olite / Erriberri (6) ⚠️ | Olite / Erriberri › Zona Media | 3 |
| Forêt de Monreal / Elo (15) ⚠️ | Monreal / Elo › Prepirineo | 3 |
| Forêt de Güesa / Gorza (5) ⚠️ | Güesa / Gorza › Pirineo | 3 |
| Forêt de Esteribar (136) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Urroz Villa / Urrotz (10) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 3 |
| Forêt de Esteribar (149) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Unciti (9) ⚠️ | Unciti › Prepirineo | 3 |
| Forêt de Esteribar (151) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Esteribar (152) ⚠️ | Esteribar › Comarca de Pamplona | 3 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (68) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 3 |
| Forêt de Izagaondoa (9) ⚠️ | Izagaondoa › Prepirineo | 3 |
| Forêt de Anue (19) ⚠️ | Anue › Comarca de Pamplona | 3 |
| Forêt de Cintruénigo (19) ⚠️ | Cintruénigo › Ribera | 3 |
| Forêt de Odieta (15) ⚠️ | Odieta › Comarca de Pamplona | 3 |
| Forêt de Tudela (35) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Ibargoiti (51) ⚠️ | Ibargoiti › Prepirineo | 3 |
| Forêt de Erro (28) ⚠️ | Erro › Pirineo | 3 |
| Forêt de Erro (36) ⚠️ | Erro › Pirineo | 3 |
| Forêt de Imotz (9) ⚠️ | Imotz › Larraun-Leitzaldea | 3 |
| Forêt de Erro (39) ⚠️ | Erro › Pirineo | 3 |
| Forêt de Orbaizeta (22) ⚠️ | Orbaizeta › Pirineo | 3 |
| Bois de Navascués / Nabaskoze (8) ⚠️ | Navascués / Nabaskoze › Pirineo | 3 |
| Bois de Navascués / Nabaskoze (15) ⚠️ | Navascués / Nabaskoze › Pirineo | 3 |
| Bois de Navascués / Nabaskoze (16) ⚠️ | Navascués / Nabaskoze › Pirineo | 3 |
| Bois de Lumbier (3) ⚠️ | Lumbier › Comarca de Sangüesa | 3 |
| Bois de Miranda de Arga (15) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 3 |
| Bois de Falces (3) ⚠️ | Falces › Ribera Alta | 3 |
| Bois de Falces (4) ⚠️ | Falces › Ribera Alta | 3 |
| Forêt de Tafalla (12) ⚠️ | Tafalla › Zona Media | 3 |
| Forêt de Tafalla (13) ⚠️ | Tafalla › Zona Media | 3 |
| Forêt de Tafalla (16) ⚠️ | Tafalla › Zona Media | 3 |
| Forêt de Tafalla (19) ⚠️ | Tafalla › Zona Media | 3 |
| Forêt de Miranda de Arga (10) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 3 |
| Bois de Miranda de Arga (24) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 3 |
| Bois de Miranda de Arga (27) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 3 |
| Forêt de Larraga (4) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Forêt de Berbinzana (4) ⚠️ | Berbinzana › Valdizarbe-Novenera | 3 |
| Forêt de Tafalla (24) ⚠️ | Tafalla › Zona Media | 3 |
| Bois de Izagaondoa (3) ⚠️ | Izagaondoa › Prepirineo | 3 |
| Bois de Izagaondoa (7) ⚠️ | Izagaondoa › Prepirineo | 3 |
| Bois de Izagaondoa (9) ⚠️ | Izagaondoa › Prepirineo | 3 |
| Bois de Javier (3) ⚠️ | Cáseda › Comarca de Sangüesa | 3 |
| Bois de Javier (4) ⚠️ | Javier › Comarca de Sangüesa | 3 |
| Bois de Gallipienzo / Galipentzu (12) ⚠️ | Cáseda › Comarca de Sangüesa | 3 |
| Bois de Gallipienzo / Galipentzu (16) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 3 |
| Bois de Sada (3) ⚠️ | Sada › Comarca de Sangüesa | 3 |
| Bois de Ujué / Uxue (37) ⚠️ | Ujué / Uxue › Zona Media | 3 |
| Bois de San Martín de Unx (14) ⚠️ | San Martín de Unx › Zona Media | 3 |
| Bois de Pitillas (2) ⚠️ | Pitillas › Zona Media | 3 |
| Bois de Tafalla (5) ⚠️ | Tafalla › Zona Media | 3 |
| Bois de Murillo el Fruto (10) ⚠️ | Murillo el Fruto › Zona Media | 3 |
| Bois de Santacara (4) ⚠️ | Santacara › Zona Media | 3 |
| Bois de Pitillas (10) ⚠️ | Pitillas › Zona Media | 3 |
| Bois de Olite / Erriberri (2) ⚠️ | Olite / Erriberri › Zona Media | 3 |
| Bois de Tafalla (15) ⚠️ | Tafalla › Zona Media | 3 |
| Bois de Funes (5) ⚠️ | Funes › Ribera Alta | 3 |
| Bois de Tafalla (26) ⚠️ | Tafalla › Zona Media | 3 |
| Forêt de Larraga (15) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Tiebas-Muruarte de Reta ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 3 |
| Bois de Tiebas-Muruarte de Reta (2) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 3 |
| Bois de Biurrun-Olcoz ⚠️ | Biurrun-Olcoz › Valdizarbe-Novenera | 3 |
| Bois de Añorbe (5) ⚠️ | Añorbe › Valdizarbe-Novenera | 3 |
| Bois de Pueyo / Puiu (3) ⚠️ | Pueyo / Puiu › Zona Media | 3 |
| Bois de Unzué / Untzue (4) ⚠️ | Unzué / Untzue › Zona Media | 3 |
| Bois de Tafalla (33) ⚠️ | Tafalla › Zona Media | 3 |
| Bois de Tafalla (36) ⚠️ | Tafalla › Zona Media | 3 |
| Bois de Pueyo / Puiu (5) ⚠️ | Pueyo / Puiu › Zona Media | 3 |
| Forêt de Eratsun (24) ⚠️ | Eratsun › Baztan-Bidasoa | 3 |
| Bois de Orísoain (2) ⚠️ | Orísoain › Zona Media | 3 |
| Bois de Olóriz / Oloritz (21) ⚠️ | Olóriz / Oloritz › Zona Media | 3 |
| Bois de Úcar (3) ⚠️ | Úcar › Valdizarbe-Novenera | 3 |
| Bois de Úcar (5) ⚠️ | Úcar › Valdizarbe-Novenera | 3 |
| Bois de Adiós (4) ⚠️ | Adiós › Valdizarbe-Novenera | 3 |
| Bois de Obanos (2) ⚠️ | Obanos › Valdizarbe-Novenera | 3 |
| Bois de Uterga (3) ⚠️ | Uterga › Valdizarbe-Novenera | 3 |
| Bois de Uterga (4) ⚠️ | Uterga › Valdizarbe-Novenera | 3 |
| Bois de Puente la Reina / Gares (3) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 3 |
| Bois de Obanos (9) ⚠️ | Obanos › Valdizarbe-Novenera | 3 |
| Bois de Artajona (22) ⚠️ | Artajona › Valdizarbe-Novenera | 3 |
| Bois de Carcastillo (4) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Carcastillo (7) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Carcastillo (12) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Carcastillo (19) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Carcastillo (28) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Carcastillo (41) ⚠️ | Carcastillo › Zona Media | 3 |
| Bois de Murillo el Cuende (24) ⚠️ | Murillo el Cuende › Zona Media | 3 |
| Bois de Urbasa mendia (5) ⚠️ | Urbasa mendia › Sakana | 3 |
| Bois de Val de Goñi / Goñerri (5) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 3 |
| Bois de Val de Goñi / Goñerri (17) ⚠️ | Val de Goñi / Goñerri › Comarca de Pamplona | 3 |
| Bois de Salinas de Oro / Jaitz (9) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 3 |
| Bois de Guesálaz / Gesalatz (27) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 3 |
| Bois de Abárzuza / Abartzuza (2) ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (24) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (27) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (30) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (37) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Villatuerta ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (47) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (49) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Valle de Yerri / Deierri (62) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 3 |
| Bois de Urdazubi / Urdax ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 3 |
| Bois de Baztan (30) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (33) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (36) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (52) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (56) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (78) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (81) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (83) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (88) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Baztan (95) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Oiz (2) ⚠️ | Oiz › Baztan-Bidasoa | 3 |
| Bois de Ezkurra (3) ⚠️ | Ezkurra › Baztan-Bidasoa | 3 |
| Bois de Baztan (109) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Bois de Goizueta (6) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Bois de Leitza (10) ⚠️ | Leitza › Larraun-Leitzaldea | 3 |
| Bois de Leitza (22) ⚠️ | Leitza › Larraun-Leitzaldea | 3 |
| Bois de Basaburua (2) ⚠️ | Basaburua › Larraun-Leitzaldea | 3 |
| Bois de Betelu (4) ⚠️ | Betelu › Larraun-Leitzaldea | 3 |
| Bois de Larraun (11) ⚠️ | Larraun › Larraun-Leitzaldea | 3 |
| Bois de Larraun (19) ⚠️ | Larraun › Larraun-Leitzaldea | 3 |
| Bois de Lekunberri (3) ⚠️ | Lekunberri › Larraun-Leitzaldea | 3 |
| Bois de Imotz (5) ⚠️ | Imotz › Larraun-Leitzaldea | 3 |
| Bois de Ultzama (13) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Bois de Ultzama (14) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Bois de Ultzama (21) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Bois de Ultzama (26) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Bois de Ultzama (28) ⚠️ | Ultzama › Comarca de Pamplona | 3 |
| Bois de Metauten ⚠️ | Metauten › Tierra Estella | 3 |
| Bois de Cabredo ⚠️ | Cabredo › Tierra Estella | 3 |
| Bois de Mues (2) ⚠️ | Mues › Tierra Estella | 3 |
| Bois de Ancín / Antzin (4) ⚠️ | Ancín / Antzin › Tierra Estella | 3 |
| Bois de Espronceda ⚠️ | Espronceda › Tierra Estella | 3 |
| Bois de Espronceda (2) ⚠️ | Espronceda › Tierra Estella | 3 |
| Bois de Piedramillera ⚠️ | Piedramillera › Tierra Estella | 3 |
| Bois de Viana (3) ⚠️ | Viana › Tierra Estella | 3 |
| Bois de Aras (10) ⚠️ | Aras › Tierra Estella | 3 |
| Bois de Viana (9) ⚠️ | Viana › Tierra Estella | 3 |
| Bois de Mendigorria (12) ⚠️ | Mendigorria › Valdizarbe-Novenera | 3 |
| Bois de Villatuerta (4) ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Villatuerta (7) ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Oteiza ⚠️ | Oteiza › Tierra Estella | 3 |
| Bois de Villatuerta (15) ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Villatuerta (16) ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Villatuerta (20) ⚠️ | Villatuerta › Tierra Estella | 3 |
| Bois de Oteiza (40) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Larraga (15) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Oteiza (46) ⚠️ | Oteiza › Tierra Estella | 3 |
| Bois de Lerín (10) ⚠️ | Lerín › Tierra Estella | 3 |
| Bois de Larraga (17) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Oteiza (66) ⚠️ | Oteiza › Tierra Estella | 3 |
| Bois de Oteiza (67) ⚠️ | Oteiza › Tierra Estella | 3 |
| Bois de Larraga (26) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Larraga (32) ⚠️ | Larraga › Valdizarbe-Novenera | 3 |
| Bois de Lerín (12) ⚠️ | Lerín › Tierra Estella | 3 |
| Bois de Peralta / Azkoien ⚠️ | Peralta / Azkoien › Ribera Alta | 3 |
| Bois de Peralta / Azkoien (10) ⚠️ | Peralta / Azkoien › Ribera Alta | 3 |
| Bois de Lazagurría ⚠️ | Lazagurría › Tierra Estella | 3 |
| Bois de Mendavia (8) ⚠️ | Mendavia › Tierra Estella | 3 |
| Bois de Torres del Río (5) ⚠️ | Torres del Río › Tierra Estella | 3 |
| Bois de Sartaguda (5) ⚠️ | Sartaguda › Tierra Estella | 3 |
| Bois de Lodosa (9) ⚠️ | Lodosa › Tierra Estella | 3 |
| Bois de Mendavia (15) ⚠️ | Mendavia › Tierra Estella | 3 |
| Bois de Mendavia (17) ⚠️ | Mendavia › Tierra Estella | 3 |
| Bois de Lazagurría (6) ⚠️ | Lazagurría › Tierra Estella | 3 |
| Forêt de Bera (80) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Parque Magdalena parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Forêt de Luzaide / Valcarlos (33) ⚠️ | Luzaide / Valcarlos › Pirineo | 3 |
| Bois de Lodosa (13) ⚠️ | Lodosa › Tierra Estella | 3 |
| Bois de Lerín (23) ⚠️ | Lerín › Tierra Estella | 3 |
| Bois de Sesma (11) ⚠️ | Sesma › Tierra Estella | 3 |
| Bois de Dicastillo (3) ⚠️ | Dicastillo › Tierra Estella | 3 |
| Bois de Lerín (28) ⚠️ | Lerín › Tierra Estella | 3 |
| Bois de Allo (6) ⚠️ | Allo › Tierra Estella | 3 |
| Bois de Dicastillo (5) ⚠️ | Dicastillo › Tierra Estella | 3 |
| Bois de Arróniz (4) ⚠️ | Arróniz › Tierra Estella | 3 |
| Forêt de Abaurrepea / Abaurrea Baja (2) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 3 |
| Forêt de Abaurregaina / Abaurrea Alta (5) ⚠️ | Abaurregaina / Abaurrea Alta › Pirineo | 3 |
| Forêt de Morentin (25) ⚠️ | Morentin › Tierra Estella | 3 |
| Forêt de Isaba / Izaba (94) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Isaba / Izaba (99) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Isaba / Izaba (108) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Isaba / Izaba (112) ⚠️ | Isaba / Izaba › Pirineo | 3 |
| Forêt de Burgui / Burgi (20) ⚠️ | Burgui / Burgi › Pirineo | 3 |
| Forêt de Izalzu / Itzaltzu (4) ⚠️ | Izalzu / Itzaltzu › Pirineo | 3 |
| Forêt de Oronz / Orontze ⚠️ | Oronz / Orontze › Pirineo | 3 |
| Forêt de Jaurrieta (30) ⚠️ | Jaurrieta › Pirineo | 3 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu ⚠️ | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 3 |
| Forêt de Urraúl Alto (15) ⚠️ | Urraúl Alto › Prepirineo | 3 |
| Forêt de Urraúl Alto (22) ⚠️ | Urraúl Alto › Prepirineo | 3 |
| Forêt de Galar (59) ⚠️ | Cizur › Comarca de Pamplona | 3 |
| Forêt de Viana (19) ⚠️ | Viana › Tierra Estella | 3 |
| Forêt de Villafranca (27) ⚠️ | Villafranca › Ribera Alta | 3 |
| Forêt de Cadreita (3) ⚠️ | Cadreita › Ribera Alta | 3 |
| Forêt de Cadreita (6) ⚠️ | Cadreita › Ribera Alta | 3 |
| Forêt de Valtierra (46) ⚠️ | Valtierra › Ribera | 3 |
| Forêt de Arguedas (24) ⚠️ | Arguedas › Ribera | 3 |
| Forêt de Arguedas (32) ⚠️ | Arguedas › Ribera | 3 |
| Forêt de Arguedas (39) ⚠️ | Arguedas › Ribera | 3 |
| Forêt de Arguedas (57) ⚠️ | Arguedas › Ribera | 3 |
| Forêt de Tudela (60) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (68) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (82) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (95) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (96) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (97) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Tudela (100) ⚠️ | Tudela › Ribera | 3 |
| Forêt de Cabanillas (5) ⚠️ | Cabanillas › Ribera | 3 |
| Forêt de Fontellas (8) ⚠️ | Fontellas › Ribera | 3 |
| Forêt de Fontellas (9) ⚠️ | Fontellas › Ribera | 3 |
| Forêt de Cabanillas (34) ⚠️ | Cabanillas › Ribera | 3 |
| Forêt de Fontellas (18) ⚠️ | Fontellas › Ribera | 3 |
| Forêt de Corella (15) ⚠️ | Corella › Ribera | 3 |
| Forêt de Corella (16) ⚠️ | Corella › Ribera | 3 |
| Forêt de Pamplona / Iruña (59) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Forêt de Fitero (61) ⚠️ | Fitero › Ribera | 3 |
| Forêt de Lesaka (97) ⚠️ | Lesaka › Baztan-Bidasoa | 3 |
| Forêt de Bera (96) ⚠️ | Bera › Baztan-Bidasoa | 3 |
| Forêt de Igantzi (44) ⚠️ | Igantzi › Baztan-Bidasoa | 3 |
| Forêt de Baztan (472) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Baztan (477) ⚠️ | Baztan › Baztan-Bidasoa | 3 |
| Forêt de Goizueta (136) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Forêt de Goizueta (137) ⚠️ | Goizueta › Larraun-Leitzaldea | 3 |
| Parque Mendialdea ⚠️ | Berriozar › Comarca de Pamplona | 3 |
| Emakume aitzindarien parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 3 |
| Bois de Barásoain (8) ⚠️ | Barásoain › Zona Media | 3 |
| Usain gozoen parkea ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 3 |
| Yamaguchi parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Alto de Santa Lucía ⚠️ | Tafalla › Zona Media | 2 |
| Parc de Pamplona / Iruña (5) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Parc de Valle de Egüés / Eguesibar (9) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Parc de Valle de Egüés / Eguesibar (10) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Parque de los Sentidos ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 2 |
| Forêt de Peralta / Azkoien (3) ⚠️ | Peralta / Azkoien › Ribera Alta | 2 |
| Forêt de Erro (3) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Bardenas Reales (6) ⚠️ | Bardenas Reales › Ribera | 2 |
| Forêt de Baztan (18) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Orbaizeta (4) ⚠️ | Orbaizeta › Pirineo | 2 |
| Forêt de Ochagavía / Otsagabia (7) ⚠️ | Ochagavía / Otsagabia › Pirineo | 2 |
| Forêt de Baztan (29) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Valtierra (5) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Luzaide / Valcarlos (6) ⚠️ | Luzaide / Valcarlos › Pirineo | 2 |
| Forêt de Bardenas Reales (10) ⚠️ | Bardenas Reales › Ribera | 2 |
| Forêt de Baztan (43) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Murillo el Cuende (2) ⚠️ | Murillo el Cuende › Zona Media | 2 |
| Forêt de Fitero (4) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Peralta / Azkoien (6) ⚠️ | Peralta / Azkoien › Ribera Alta | 2 |
| Forêt de Isaba / Izaba (35) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Murillo el Cuende (5) ⚠️ | Murillo el Cuende › Zona Media | 2 |
| Forêt de Bardenas Reales (19) ⚠️ | Bardenas Reales › Ribera | 2 |
| Forêt de Peralta / Azkoien (8) ⚠️ | Peralta / Azkoien › Ribera Alta | 2 |
| Forêt de Nazar (3) ⚠️ | Nazar › Tierra Estella | 2 |
| Forêt de Isaba / Izaba (45) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Baztan (71) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Torralba del Río (4) ⚠️ | Torralba del Río › Tierra Estella | 2 |
| Forêt de Iza / Itza (4) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 2 |
| Forêt de Valtierra (10) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Peralta / Azkoien (10) ⚠️ | Peralta / Azkoien › Ribera Alta | 2 |
| Forêt de Isaba / Izaba (53) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Peralta / Azkoien (13) ⚠️ | Peralta / Azkoien › Ribera Alta | 2 |
| Forêt de Baztan (99) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Mendaza (10) ⚠️ | Mendaza › Tierra Estella | 2 |
| Forêt de Bardenas Reales (30) ⚠️ | Bardenas Reales › Ribera | 2 |
| Forêt de Baztan (104) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (105) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Isaba / Izaba (69) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Burgui / Burgi (12) ⚠️ | Burgui / Burgi › Pirineo | 2 |
| Forêt de Castillonuevo / Gazteluberri (12) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 2 |
| Forêt de Petilla de Aragón (21) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 2 |
| Forêt de Mendavia (9) ⚠️ | Mendavia › Tierra Estella | 2 |
| Bois de Urbasa mendia ⚠️ | Urbasa mendia › Sakana | 2 |
| Forêt de Cizur (6) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Ayegui / Aiegi (2) ⚠️ | Ayegui / Aiegi › Tierra Estella | 2 |
| Forêt de Ayegui / Aiegi (3) ⚠️ | Ayegui / Aiegi › Tierra Estella | 2 |
| Munduko Parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Parque Ibaizarra parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Sansol (2) ⚠️ | Torres del Río › Tierra Estella | 2 |
| Forêt de Viana (7) ⚠️ | Viana › Tierra Estella | 2 |
| Forêt de Viana (8) ⚠️ | Viana › Tierra Estella | 2 |
| Parque Basoa parkea ⚠️ | Berriozar › Comarca de Pamplona | 2 |
| Forêt de Pamplona / Iruña (5) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Cizur (12) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Caparroso (12) ⚠️ | Caparroso › Zona Media | 2 |
| Forêt de Cizur (16) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Cizur (18) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Bera (2) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Lesaka (3) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Parque del Orfeón Pamplonés ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Altsasu / Alsasua (3) ⚠️ | Altsasu / Alsasua › Sakana | 2 |
| Forêt de Valle de Elorz / Elortzibar ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 2 |
| Forêt de Viana (11) ⚠️ | Viana › Tierra Estella | 2 |
| Forêt de Viana (12) ⚠️ | Viana › Tierra Estella | 2 |
| Forêt de Baztan (116) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Trinitarioen parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Esteribar (22) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Galar (18) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Valle de Elorz / Elortzibar (10) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 2 |
| La Chopera ⚠️ | Sartaguda › Tierra Estella | 2 |
| Forêt de Sartaguda (6) ⚠️ | Sartaguda › Tierra Estella | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (9) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Bois de Aralar mendia ⚠️ | Aralar mendia › Larraun-Leitzaldea | 2 |
| Forêt de Huarte / Uharte (2) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 2 |
| Forêt de Caparroso (13) ⚠️ | Caparroso › Zona Media | 2 |
| Forêt de Orbaizeta (13) ⚠️ | Orbaizeta › Pirineo | 2 |
| Forêt de Orbaizeta (14) ⚠️ | Orbaizeta › Pirineo | 2 |
| Parque de la Nogalera ⚠️ | Burlada / Burlata › Comarca de Pamplona | 2 |
| Bois de Araitz (10) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Araitz (11) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Parc de Funes (4) ⚠️ | Funes › Ribera Alta | 2 |
| Forêt de Araitz (14) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Araitz (22) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Forêt de Lesaka (14) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Lesaka (15) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| La Vizcaína ⚠️ | Viana › Tierra Estella | 2 |
| Forêt de Bera (15) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Bera (29) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Lesaka (62) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Baztan (121) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (122) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (123) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (145) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (146) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Bera (32) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Bera (52) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Etxalar ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (9) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Igantzi (17) ⚠️ | Igantzi › Baztan-Bidasoa | 2 |
| Forêt de Igantzi (18) ⚠️ | Igantzi › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (43) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (64) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (69) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Igantzi (33) ⚠️ | Igantzi › Baztan-Bidasoa | 2 |
| Forêt de Arantza (19) ⚠️ | Arantza › Baztan-Bidasoa | 2 |
| Forêt de Arantza (32) ⚠️ | Arantza › Baztan-Bidasoa | 2 |
| Parque del Prado ⚠️ | Tudela › Ribera | 2 |
| Parc de Valtierra (4) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Sunbilla (21) ⚠️ | Sunbilla › Baztan-Bidasoa | 2 |
| Forêt de Sunbilla (26) ⚠️ | Sunbilla › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (71) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (73) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (75) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (78) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Sunbilla (31) ⚠️ | Sunbilla › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (2) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Sunbilla (36) ⚠️ | Sunbilla › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (5) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Bertizarana (5) ⚠️ | Bertizarana › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (10) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (14) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Elgorriaga (3) ⚠️ | Elgorriaga › Baztan-Bidasoa | 2 |
| Forêt de Ituren (6) ⚠️ | Ituren › Baztan-Bidasoa | 2 |
| Forêt de Elgorriaga (5) ⚠️ | Elgorriaga › Baztan-Bidasoa | 2 |
| Forêt de Ituren (9) ⚠️ | Ituren › Baztan-Bidasoa | 2 |
| Forêt de Elgorriaga (7) ⚠️ | Elgorriaga › Baztan-Bidasoa | 2 |
| Forêt de Ituren (15) ⚠️ | Ituren › Baztan-Bidasoa | 2 |
| Forêt de Elgorriaga (11) ⚠️ | Ituren › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (28) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Doneztebe / Santesteban (31) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 2 |
| Forêt de Baztan (162) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (258) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Zugarramurdi ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (275) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (277) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (283) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (301) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Parque Fluvial Eultza-Barañain ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 2 |
| Parc de Cintruénigo (2) ⚠️ | Cintruénigo › Ribera | 2 |
| Forêt de Baztan (328) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (340) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (346) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (350) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (355) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Esteribar (23) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Parque Iñaki Ochoa de Olza ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Barañáin / Barañain ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (16) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Barañáin / Barañain (2) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 2 |
| Bois de Cendea de Olza / Oltza Zendea (3) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (18) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Areso (13) ⚠️ | Areso › Larraun-Leitzaldea | 2 |
| Forêt de Pamplona / Iruña (35) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Parc de Beriáin (2) ⚠️ | Beriáin › Comarca de Pamplona | 2 |
| Bois de Echarri / Etxarri ⚠️ | Echarri / Etxarri › Comarca de Pamplona | 2 |
| Forêt de Ciriza / Ziritza ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 2 |
| Forêt de Ciriza / Ziritza (4) ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 2 |
| Bois de Ciriza / Ziritza (2) ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 2 |
| Bois de Olazti / Olazagutía ⚠️ | Olazti / Olazagutía › Sakana | 2 |
| Forêt de Berriozar ⚠️ | Berriozar › Comarca de Pamplona | 2 |
| Enneco parkea ⚠️ | Etxarri Aranatz › Sakana | 2 |
| Forêt de Esteribar (26) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Esteribar (27) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Cizur (23) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Esteribar (34) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Obanos (2) ⚠️ | Obanos › Valdizarbe-Novenera | 2 |
| Facero de Lakidain ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 2 |
| Maurien ⚠️ | Villatuerta › Tierra Estella | 2 |
| Forêt de Pamplona / Iruña (37) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (19) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Arratondoko pinudia ⚠️ | Urbasa mendia › Sakana | 2 |
| Forêt de Belascoáin ⚠️ | Belascoáin › Comarca de Pamplona | 2 |
| Forêt de Garde (12) ⚠️ | Garde › Pirineo | 2 |
| Forêt de Valle de Egüés / Eguesibar (21) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Aranguren (13) ⚠️ | Aranguren › Comarca de Pamplona | 2 |
| Forêt de Aranguren (14) ⚠️ | Aranguren › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (25) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Aranguren (17) ⚠️ | Aranguren › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (32) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Ezcabarte (19) ⚠️ | Ezcabarte › Comarca de Pamplona | 2 |
| Forêt de Ezcabarte (28) ⚠️ | Ezcabarte › Comarca de Pamplona | 2 |
| Forêt de Ezcabarte (33) ⚠️ | Ezcabarte › Comarca de Pamplona | 2 |
| Forêt de Ezcabarte (40) ⚠️ | Ezcabarte › Comarca de Pamplona | 2 |
| Forêt de Zabalza / Zabaltza (8) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 2 |
| Forêt de Oláibar (11) ⚠️ | Oláibar › Comarca de Pamplona | 2 |
| Forêt de Oláibar (13) ⚠️ | Oláibar › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (23) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (30) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (32) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Javier (19) ⚠️ | Javier › Comarca de Sangüesa | 2 |
| Forêt de Javier (23) ⚠️ | Javier › Comarca de Sangüesa | 2 |
| Forêt de Javier (26) ⚠️ | Javier › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (39) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (40) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (45) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (52) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Esteribar (40) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Galar (29) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Galar (31) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (55) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Oláibar (18) ⚠️ | Oláibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (36) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (38) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (58) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Oláibar (30) ⚠️ | Oláibar › Comarca de Pamplona | 2 |
| Forêt de Monreal / Elo (6) ⚠️ | Monreal / Elo › Prepirineo | 2 |
| Forêt de Sangüesa / Zangoza (70) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (76) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (87) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Tiebas-Muruarte de Reta (4) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 2 |
| Forêt de Sangüesa / Zangoza (90) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Sangüesa / Zangoza (105) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 2 |
| Forêt de Esteribar (47) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Arakil (5) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Valle de Egüés / Eguesibar (45) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (46) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (54) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (57) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (64) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (69) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (71) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (73) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (75) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Valle de Egüés / Eguesibar (93) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 2 |
| Forêt de Galar (33) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Galar (43) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Tiebas-Muruarte de Reta (13) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 2 |
| Forêt de Esteribar (68) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Esteribar (69) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Esteribar (76) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Basaburua (8) ⚠️ | Basaburua › Larraun-Leitzaldea | 2 |
| Forêt de Ezkurra (2) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Berrioplano / Berriobeiti (11) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 2 |
| Forêt de Huarte / Uharte (6) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 2 |
| Forêt de Huarte / Uharte (7) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 2 |
| Forêt de Arakil (6) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (9) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (19) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Donamaria (4) ⚠️ | Donamaria › Baztan-Bidasoa | 2 |
| Forêt de Donamaria (12) ⚠️ | Donamaria › Baztan-Bidasoa | 2 |
| Forêt de Irurtzun (3) ⚠️ | Irurtzun › Sakana | 2 |
| Forêt de Irurtzun (5) ⚠️ | Irurtzun › Sakana | 2 |
| Forêt de Arakil (26) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (29) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Valle de Ollo / Ollaran (5) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (13) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (18) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (21) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (28) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (29) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (30) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (32) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (34) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Arakil (37) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (38) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (39) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Yesa (14) ⚠️ | Javier › Comarca de Sangüesa | 2 |
| Forêt de Yesa (15) ⚠️ | Yesa › Comarca de Sangüesa | 2 |
| Forêt de Orbaizeta (16) ⚠️ | Orbaizeta › Pirineo | 2 |
| Forêt de Orbaizeta (19) ⚠️ | Orbaizeta › Pirineo | 2 |
| Forêt de Arakil (42) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Baztan (424) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (425) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Urdazubi / Urdax (4) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 2 |
| Forêt de Urdazubi / Urdax (8) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 2 |
| Forêt de Baztan (429) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 2 |
| Forêt de Zugarramurdi (14) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 2 |
| Forêt de Urdazubi / Urdax (12) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 2 |
| Forêt de Urdazubi / Urdax (16) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 2 |
| Forêt de Zugarramurdi (20) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 2 |
| Forêt de Iza / Itza (48) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (49) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Uharte Arakil (7) ⚠️ | Uharte Arakil › Sakana | 2 |
| Forêt de Uharte Arakil (8) ⚠️ | Uharte Arakil › Sakana | 2 |
| Forêt de Eratsun (6) ⚠️ | Eratsun › Baztan-Bidasoa | 2 |
| Forêt de Izalzu / Itzaltzu (2) ⚠️ | Izalzu / Itzaltzu › Pirineo | 2 |
| Forêt de Saldias (6) ⚠️ | Saldias › Baztan-Bidasoa | 2 |
| Forêt de Arruazu (2) ⚠️ | Arruazu › Sakana | 2 |
| Forêt de Arakil (45) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Yesa (18) ⚠️ | Yesa › Comarca de Sangüesa | 2 |
| Forêt de Valle de Ollo / Ollaran (12) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (18) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Ezkurra (9) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (23) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (25) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Arakil (46) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Arakil (50) ⚠️ | Arakil › Sakana | 2 |
| Forêt de Ezkurra (15) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Juslapeña / Txulapain (13) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Ezkurra (27) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Uharte Arakil (13) ⚠️ | Uharte Arakil › Sakana | 2 |
| Forêt de Ezkurra (34) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Ezkurra (38) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Ezkurra (39) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Ezkurra (42) ⚠️ | Ezkurra › Baztan-Bidasoa | 2 |
| Forêt de Liédena (8) ⚠️ | Liédena › Comarca de Sangüesa | 2 |
| Forêt de Lumbier (12) ⚠️ | Lumbier › Comarca de Sangüesa | 2 |
| Forêt de Zúñiga (22) ⚠️ | Zúñiga › Tierra Estella | 2 |
| Forêt de Iza / Itza (55) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (62) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (65) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (66) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (69) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Iza / Itza (70) ⚠️ | Iza / Itza › Comarca de Pamplona | 2 |
| Forêt de Yesa (24) ⚠️ | Yesa › Comarca de Sangüesa | 2 |
| Forêt de Yesa (27) ⚠️ | Yesa › Comarca de Sangüesa | 2 |
| Forêt de Yesa (29) ⚠️ | Yesa › Comarca de Sangüesa | 2 |
| Forêt de Esteribar (87) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Esteribar (93) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Liédena (18) ⚠️ | Liédena › Comarca de Sangüesa | 2 |
| Forêt de Goizueta (28) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Goizueta (31) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Goizueta (36) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (22) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (23) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (27) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Goizueta (44) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Goizueta (47) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Goizueta (52) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Arbizu (2) ⚠️ | Arbizu › Sakana | 2 |
| Forêt de Arbizu (9) ⚠️ | Arbizu › Sakana | 2 |
| Forêt de Cizur (27) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Goizueta (67) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Ergoiena (11) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Ergoiena (18) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Ergoiena (20) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Ergoiena (23) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Ergoiena (25) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Ergoiena (30) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Goizueta (75) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Goizueta (77) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (32) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Ergoiena (36) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (33) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Ergoiena (45) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (36) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (44) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (51) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Ergoiena (48) ⚠️ | Ergoiena › Sakana | 2 |
| Forêt de Goizueta (99) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Etxarri Aranatz (16) ⚠️ | Etxarri Aranatz › Sakana | 2 |
| Forêt de Etxarri Aranatz (17) ⚠️ | Etxarri Aranatz › Sakana | 2 |
| Forêt de Etxarri Aranatz (18) ⚠️ | Etxarri Aranatz › Sakana | 2 |
| Forêt de Goizueta (108) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Bakaiku (4) ⚠️ | Bakaiku › Sakana | 2 |
| Forêt de Bakaiku (7) ⚠️ | Bakaiku › Sakana | 2 |
| Forêt de Goizueta (117) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (55) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 2 |
| Forêt de Iturmendi (2) ⚠️ | Iturmendi › Sakana | 2 |
| Forêt de Esteribar (97) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Juslapeña / Txulapain (16) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Juslapeña / Txulapain (17) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Juslapeña / Txulapain (18) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Juslapeña / Txulapain (20) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Juslapeña / Txulapain (21) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Odieta (3) ⚠️ | Odieta › Comarca de Pamplona | 2 |
| Forêt de Odieta (5) ⚠️ | Odieta › Comarca de Pamplona | 2 |
| Forêt de Esteribar (100) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Esteribar (131) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Huarte / Uharte (10) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 2 |
| Bois de Ultzama (4) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (6) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Forêt de Romanzado / Erromantzatua (10) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 2 |
| Forêt de Juslapeña / Txulapain (27) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 2 |
| Forêt de Altsasu / Alsasua (18) ⚠️ | Altsasu / Alsasua › Sakana | 2 |
| Forêt de Anue (7) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Forêt de Altsasu / Alsasua (23) ⚠️ | Altsasu / Alsasua › Sakana | 2 |
| Forêt de Altsasu / Alsasua (25) ⚠️ | Altsasu / Alsasua › Sakana | 2 |
| Bois de Erro ⚠️ | Erro › Pirineo | 2 |
| Forêt de Olite / Erriberri (9) ⚠️ | Olite / Erriberri › Zona Media | 2 |
| Juan Ximonen Bordako Harria ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Forêt de Isaba / Izaba (85) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Parc de Castejón ⚠️ | Castejón › Ribera | 2 |
| Forêt de Urroz Villa / Urrotz (3) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 2 |
| Forêt de Urroz Villa / Urrotz (6) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 2 |
| Forêt de Fitero (9) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Unciti (12) ⚠️ | Unciti › Prepirineo | 2 |
| Forêt de Guesálaz / Gesalatz (7) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 2 |
| Forêt de Esteribar (160) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Anue (11) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Forêt de Esteribar (167) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Ibargoiti (17) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Izagaondoa (10) ⚠️ | Izagaondoa › Prepirineo | 2 |
| Forêt de Izagaondoa (17) ⚠️ | Izagaondoa › Prepirineo | 2 |
| Forêt de Izagaondoa (18) ⚠️ | Izagaondoa › Prepirineo | 2 |
| Forêt de Esteribar (168) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Forêt de Anue (13) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Forêt de Carcastillo (13) ⚠️ | Carcastillo › Zona Media | 2 |
| Forêt de Abárzuza / Abartzuza ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 2 |
| Forêt de Romanzado / Erromantzatua (17) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 2 |
| Forêt de Unciti (16) ⚠️ | Unciti › Prepirineo | 2 |
| Forêt de Anue (21) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Forêt de Anue (24) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Forêt de Cintruénigo (2) ⚠️ | Cintruénigo › Ribera | 2 |
| Forêt de Cintruénigo (15) ⚠️ | Cintruénigo › Ribera | 2 |
| Forêt de Cintruénigo (20) ⚠️ | Cintruénigo › Ribera | 2 |
| Forêt de Tudela (13) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (14) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (15) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (16) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (17) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (18) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (20) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (25) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Odieta (17) ⚠️ | Odieta › Comarca de Pamplona | 2 |
| Forêt de Atetz (3) ⚠️ | Atetz › Comarca de Pamplona | 2 |
| Forêt de Arguedas (11) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (13) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Garde (17) ⚠️ | Garde › Pirineo | 2 |
| Forêt de Ibargoiti (20) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (32) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (33) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (39) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (40) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (43) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Ibargoiti (50) ⚠️ | Ibargoiti › Prepirineo | 2 |
| Forêt de Erro (25) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Erro (30) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Erro (32) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Erro (37) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Erro (38) ⚠️ | Erro › Pirineo | 2 |
| Bois de Erro (2) ⚠️ | Erro › Pirineo | 2 |
| Forêt de Erro (40) ⚠️ | Erro › Pirineo | 2 |
| Bois de Miranda de Arga (3) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Forêt de Miranda de Arga (3) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Miranda de Arga (5) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Navascués / Nabaskoze (19) ⚠️ | Navascués / Nabaskoze › Pirineo | 2 |
| Bois de Miranda de Arga (17) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Miranda de Arga (19) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Forêt de Tafalla (20) ⚠️ | Tafalla › Zona Media | 2 |
| Forêt de Miranda de Arga (9) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Miranda de Arga (23) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Forêt de Berbinzana ⚠️ | Berbinzana › Valdizarbe-Novenera | 2 |
| Forêt de Larraga (3) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Forêt de Tafalla (25) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Miranda de Arga (30) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Urraúl Bajo (6) ⚠️ | Urraúl Bajo › Prepirineo | 2 |
| Bois de Gallipienzo / Galipentzu (13) ⚠️ | Gallipienzo / Galipentzu › Comarca de Sangüesa | 2 |
| Bois de Leache / Leatxe (2) ⚠️ | Leache / Leatxe › Comarca de Sangüesa | 2 |
| Bois de Leoz / Leotz (2) ⚠️ | Leoz / Leotz › Zona Media | 2 |
| Bois de San Martín de Unx ⚠️ | San Martín de Unx › Zona Media | 2 |
| Bois de San Martín de Unx (4) ⚠️ | San Martín de Unx › Zona Media | 2 |
| Bois de San Martín de Unx (7) ⚠️ | San Martín de Unx › Zona Media | 2 |
| Bois de San Martín de Unx (12) ⚠️ | San Martín de Unx › Zona Media | 2 |
| Bois de San Martín de Unx (13) ⚠️ | San Martín de Unx › Zona Media | 2 |
| Bois de Murillo el Fruto (3) ⚠️ | Murillo el Fruto › Zona Media | 2 |
| Bois de Murillo el Fruto (12) ⚠️ | Murillo el Fruto › Zona Media | 2 |
| Bois de Pitillas (11) ⚠️ | Santacara › Zona Media | 2 |
| Bois de Pitillas (12) ⚠️ | Pitillas › Zona Media | 2 |
| Bois de Santacara (9) ⚠️ | Santacara › Zona Media | 2 |
| Bois de Santacara (13) ⚠️ | Santacara › Zona Media | 2 |
| Bois de Tafalla (9) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (10) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (14) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (17) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (19) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (20) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Marcilla (2) ⚠️ | Marcilla › Ribera Alta | 2 |
| Bois de Miranda de Arga (32) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 2 |
| Bois de Falces (12) ⚠️ | Falces › Ribera Alta | 2 |
| Bois de Larraga (3) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Artajona (4) ⚠️ | Artajona › Valdizarbe-Novenera | 2 |
| Bois de Tafalla (27) ⚠️ | Tafalla › Zona Media | 2 |
| Forêt de Larraga (8) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Forêt de Larraga (11) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Forêt de Larraga (13) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Forêt de Larraga (16) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Unzué / Untzue (2) ⚠️ | Unzué / Untzue › Zona Media | 2 |
| Bois de Añorbe (7) ⚠️ | Añorbe › Valdizarbe-Novenera | 2 |
| Bois de Añorbe (8) ⚠️ | Añorbe › Valdizarbe-Novenera | 2 |
| Bois de Garínoain (2) ⚠️ | Garínoain › Zona Media | 2 |
| Bois de Olóriz / Oloritz (2) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Bois de Olóriz / Oloritz (5) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Bois de Olóriz / Oloritz (9) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Bois de Barásoain (7) ⚠️ | Barásoain › Zona Media | 2 |
| Bois de Tafalla (30) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (32) ⚠️ | Tafalla › Zona Media | 2 |
| Bois de Tafalla (34) ⚠️ | Tafalla › Zona Media | 2 |
| Forêt de Eratsun (23) ⚠️ | Eratsun › Baztan-Bidasoa | 2 |
| Bois de Orísoain ⚠️ | Orísoain › Zona Media | 2 |
| Bois de Olóriz / Oloritz (15) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Bois de Unzué / Untzue (8) ⚠️ | Unzué / Untzue › Zona Media | 2 |
| Bois de Úcar (6) ⚠️ | Úcar › Valdizarbe-Novenera | 2 |
| Bois de Adiós ⚠️ | Adiós › Valdizarbe-Novenera | 2 |
| Bois de Muruzábal (2) ⚠️ | Muruzábal › Valdizarbe-Novenera | 2 |
| Bois de Uterga (5) ⚠️ | Uterga › Valdizarbe-Novenera | 2 |
| Bois de Legarda ⚠️ | Legarda › Valdizarbe-Novenera | 2 |
| Bois de Puente la Reina / Gares (8) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 2 |
| Bois de Legarda (3) ⚠️ | Legarda › Valdizarbe-Novenera | 2 |
| Bois de Añorbe (10) ⚠️ | Añorbe › Valdizarbe-Novenera | 2 |
| Bois de Puente la Reina / Gares (12) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 2 |
| Bois de Obanos (4) ⚠️ | Obanos › Valdizarbe-Novenera | 2 |
| Bois de Enériz / Eneritz (6) ⚠️ | Enériz / Eneritz › Valdizarbe-Novenera | 2 |
| Bois de Añorbe (14) ⚠️ | Añorbe › Valdizarbe-Novenera | 2 |
| Bois de Obanos (8) ⚠️ | Obanos › Valdizarbe-Novenera | 2 |
| Bois de Artajona (18) ⚠️ | Artajona › Valdizarbe-Novenera | 2 |
| Bois de Larraga (10) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Artajona (38) ⚠️ | Artajona › Valdizarbe-Novenera | 2 |
| Bois de Valle de Ollo / Ollaran (3) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 2 |
| Bois de Carcastillo (5) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (10) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (16) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (18) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (25) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (30) ⚠️ | Carcastillo › Zona Media | 2 |
| Bois de Carcastillo (36) ⚠️ | Bardenas Reales › Ribera | 2 |
| Bois de Bardenas Reales (2) ⚠️ | Bardenas Reales › Ribera | 2 |
| Bois de Murillo el Cuende (9) ⚠️ | Murillo el Cuende › Zona Media | 2 |
| Bois de Murillo el Cuende (23) ⚠️ | Murillo el Cuende › Zona Media | 2 |
| Bois de Caparroso (4) ⚠️ | Caparroso › Zona Media | 2 |
| Bois de Lezaun ⚠️ | Lezaun › Tierra Estella | 2 |
| Bois de Lezaun (5) ⚠️ | Lezaun › Tierra Estella | 2 |
| Bois de Salinas de Oro / Jaitz ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 2 |
| Bois de Salinas de Oro / Jaitz (8) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 2 |
| Bois de Salinas de Oro / Jaitz (11) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 2 |
| Bois de Salinas de Oro / Jaitz (13) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 2 |
| Bois de Guesálaz / Gesalatz (19) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 2 |
| Bois de Salinas de Oro / Jaitz (16) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (6) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (11) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (12) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (42) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (59) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Valle de Yerri / Deierri (61) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 2 |
| Bois de Baztan (42) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (44) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (45) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (53) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (57) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (72) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (80) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (91) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (93) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Baztan (94) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Bois de Bertizarana ⚠️ | Bertizarana › Baztan-Bidasoa | 2 |
| Bois de Donamaria (4) ⚠️ | Donamaria › Baztan-Bidasoa | 2 |
| Bois de Ituren ⚠️ | Ituren › Baztan-Bidasoa | 2 |
| Bois de Zubieta ⚠️ | Zubieta › Baztan-Bidasoa | 2 |
| Bois de Arano (5) ⚠️ | Arano › Larraun-Leitzaldea | 2 |
| Bois de Leitza (4) ⚠️ | Leitza › Larraun-Leitzaldea | 2 |
| Bois de Areso (7) ⚠️ | Areso › Larraun-Leitzaldea | 2 |
| Bois de Araitz (32) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Araitz (34) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Araitz (35) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Betelu (5) ⚠️ | Betelu › Larraun-Leitzaldea | 2 |
| Bois de Larraun (15) ⚠️ | Larraun › Larraun-Leitzaldea | 2 |
| Bois de Imotz ⚠️ | Imotz › Larraun-Leitzaldea | 2 |
| Bois de Imotz (6) ⚠️ | Imotz › Larraun-Leitzaldea | 2 |
| Bois de Imotz (7) ⚠️ | Imotz › Larraun-Leitzaldea | 2 |
| Bois de Imotz (8) ⚠️ | Imotz › Larraun-Leitzaldea | 2 |
| Bois de Basaburua (4) ⚠️ | Basaburua › Larraun-Leitzaldea | 2 |
| Bois de Basaburua (8) ⚠️ | Basaburua › Larraun-Leitzaldea | 2 |
| Bois de Ultzama (8) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (11) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (16) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (19) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (20) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Ultzama (31) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Forêt de Ultzama (11) ⚠️ | Ultzama › Comarca de Pamplona | 2 |
| Bois de Anue (4) ⚠️ | Anue › Comarca de Pamplona | 2 |
| Bois de Metauten (5) ⚠️ | Metauten › Tierra Estella | 2 |
| Bois de Marañón ⚠️ | Marañón › Tierra Estella | 2 |
| Bois de Cabredo (2) ⚠️ | Cabredo › Tierra Estella | 2 |
| Bois de Genevilla (3) ⚠️ | Genevilla › Tierra Estella | 2 |
| Bois de Torralba del Río ⚠️ | Torralba del Río › Tierra Estella | 2 |
| Bois de Torralba del Río (2) ⚠️ | Torralba del Río › Tierra Estella | 2 |
| Bois de Mirafuentes ⚠️ | Mirafuentes › Tierra Estella | 2 |
| Bois de Mendaza (2) ⚠️ | Mendaza › Tierra Estella | 2 |
| Bois de Abáigar ⚠️ | Abáigar › Tierra Estella | 2 |
| Bois de Legaria (2) ⚠️ | Legaria › Tierra Estella | 2 |
| Bois de Abáigar (3) ⚠️ | Abáigar › Tierra Estella | 2 |
| Bois de Ancín / Antzin ⚠️ | Ancín / Antzin › Tierra Estella | 2 |
| Bois de Ancín / Antzin (5) ⚠️ | Ancín / Antzin › Tierra Estella | 2 |
| Bois de Ayegui / Aiegi ⚠️ | Ayegui / Aiegi › Tierra Estella | 2 |
| Bois de Allín / Allin (12) ⚠️ | Allín / Allin › Tierra Estella | 2 |
| Bois de Igúzquiza (6) ⚠️ | Igúzquiza › Tierra Estella | 2 |
| Bois de Igúzquiza (8) ⚠️ | Igúzquiza › Tierra Estella | 2 |
| Bois de Igúzquiza (9) ⚠️ | Igúzquiza › Tierra Estella | 2 |
| Bois de Mendaza (9) ⚠️ | Mendaza › Tierra Estella | 2 |
| Bois de Torralba del Río (4) ⚠️ | Torralba del Río › Tierra Estella | 2 |
| Bois de Desojo ⚠️ | Desojo › Tierra Estella | 2 |
| Bois de Aguilar de Codés (8) ⚠️ | Aguilar de Codés › Tierra Estella | 2 |
| Bois de Aras (8) ⚠️ | Aras › Tierra Estella | 2 |
| Bois de Aras (9) ⚠️ | Aras › Tierra Estella | 2 |
| Bois de Bargota (6) ⚠️ | Bargota › Tierra Estella | 2 |
| Bois de Bargota (10) ⚠️ | Bargota › Tierra Estella | 2 |
| Bois de Mendigorria (7) ⚠️ | Mendigorria › Valdizarbe-Novenera | 2 |
| Bois de Villatuerta (5) ⚠️ | Villatuerta › Tierra Estella | 2 |
| Bois de Oteiza (2) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (12) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (19) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (23) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (29) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (33) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (37) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (38) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (39) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Larraga (14) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Lerín (2) ⚠️ | Lerín › Tierra Estella | 2 |
| Bois de Oteiza (49) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Larraga (18) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Oteiza (53) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (57) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (61) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Oteiza (63) ⚠️ | Oteiza › Tierra Estella | 2 |
| Bois de Larraga (21) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Larraga (29) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Larraga (33) ⚠️ | Larraga › Valdizarbe-Novenera | 2 |
| Bois de Lumbier (6) ⚠️ | Lumbier › Comarca de Sangüesa | 2 |
| Bois de Lumbier (9) ⚠️ | Lumbier › Comarca de Sangüesa | 2 |
| Bois de Cárcar (3) ⚠️ | Cárcar › Tierra Estella | 2 |
| Bois de Lerín (17) ⚠️ | Lerín › Tierra Estella | 2 |
| Bois de Falces (16) ⚠️ | Falces › Ribera Alta | 2 |
| Bois de Lodosa (7) ⚠️ | Lodosa › Tierra Estella | 2 |
| Bois de Lazagurría (12) ⚠️ | Lazagurría › Tierra Estella | 2 |
| Forêt de Lesaka (76) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Bera (77) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Bois de Sesma (4) ⚠️ | Sesma › Tierra Estella | 2 |
| Bois de Sesma (9) ⚠️ | Sesma › Tierra Estella | 2 |
| Bois de Lerín (22) ⚠️ | Lerín › Tierra Estella | 2 |
| Bois de Sesma (16) ⚠️ | Sesma › Tierra Estella | 2 |
| Bois de Sesma (23) ⚠️ | Sesma › Tierra Estella | 2 |
| Bois de Dicastillo (7) ⚠️ | Dicastillo › Tierra Estella | 2 |
| Bois de Arellano ⚠️ | Arellano › Tierra Estella | 2 |
| Bois de Dicastillo (8) ⚠️ | Dicastillo › Tierra Estella | 2 |
| Forêt de Bertizarana (28) ⚠️ | Bertizarana › Baztan-Bidasoa | 2 |
| Forêt de Jaurrieta (9) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Jaurrieta (10) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Jaurrieta (13) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Abaurrepea / Abaurrea Baja (3) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 2 |
| Forêt de Abaurrepea / Abaurrea Baja (4) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 2 |
| Forêt de Abaurregaina / Abaurrea Alta (4) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 2 |
| Forêt de Dicastillo (9) ⚠️ | Dicastillo › Tierra Estella | 2 |
| Forêt de Morentin (28) ⚠️ | Morentin › Tierra Estella | 2 |
| Forêt de Luzaide / Valcarlos (35) ⚠️ | Luzaide / Valcarlos › Pirineo | 2 |
| Forêt de Luzaide / Valcarlos (41) ⚠️ | Luzaide / Valcarlos › Pirineo | 2 |
| Forêt de Uztárroz / Uztarroze (7) ⚠️ | Uztárroz / Uztarroze › Pirineo | 2 |
| Forêt de Isaba / Izaba (87) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Isaba / Izaba (89) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Isaba / Izaba (93) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Isaba / Izaba (102) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Urzainqui / Urzainki (4) ⚠️ | Urzainqui / Urzainki › Pirineo | 2 |
| Forêt de Urzainqui / Urzainki (6) ⚠️ | Urzainqui / Urzainki › Pirineo | 2 |
| Forêt de Isaba / Izaba (110) ⚠️ | Isaba / Izaba › Pirineo | 2 |
| Forêt de Garde (23) ⚠️ | Garde › Pirineo | 2 |
| Forêt de Garde (24) ⚠️ | Garde › Pirineo | 2 |
| Forêt de Burgui / Burgi (18) ⚠️ | Burgui / Burgi › Pirineo | 2 |
| Forêt de Burgui / Burgi (19) ⚠️ | Burgui / Burgi › Pirineo | 2 |
| Forêt de Castillonuevo / Gazteluberri (15) ⚠️ | Castillonuevo / Gazteluberri › Comarca de Sangüesa | 2 |
| Forêt de Uztárroz / Uztarroze (10) ⚠️ | Uztárroz / Uztarroze › Pirineo | 2 |
| Forêt de Jaurrieta (17) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Jaurrieta (27) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Jaurrieta (29) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Jaurrieta (35) ⚠️ | Jaurrieta › Pirineo | 2 |
| Forêt de Arce / Artzi (26) ⚠️ | Arce / Artzi › Prepirineo | 2 |
| Forêt de Fitero (20) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Viana (17) ⚠️ | Viana › Tierra Estella | 2 |
| Forêt de Fitero (24) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Milagro (11) ⚠️ | Milagro › Ribera Alta | 2 |
| Forêt de Milagro (12) ⚠️ | Milagro › Ribera Alta | 2 |
| Forêt de Milagro (16) ⚠️ | Milagro › Ribera Alta | 2 |
| Forêt de Fitero (27) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Fitero (33) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Fitero (36) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Villafranca (12) ⚠️ | Villafranca › Ribera Alta | 2 |
| Forêt de Villafranca (13) ⚠️ | Villafranca › Ribera Alta | 2 |
| Forêt de Villafranca (16) ⚠️ | Villafranca › Ribera Alta | 2 |
| Forêt de Villafranca (19) ⚠️ | Villafranca › Ribera Alta | 2 |
| Forêt de Villafranca (28) ⚠️ | Villafranca › Ribera Alta | 2 |
| Forêt de Cadreita (4) ⚠️ | Cadreita › Ribera Alta | 2 |
| Forêt de Cadreita (7) ⚠️ | Cadreita › Ribera Alta | 2 |
| Forêt de Milagro (18) ⚠️ | Milagro › Ribera Alta | 2 |
| Forêt de Valtierra (23) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Valtierra (28) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Valtierra (45) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Valtierra (47) ⚠️ | Valtierra › Ribera | 2 |
| Forêt de Arguedas (25) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (33) ⚠️ | Arguedas › Ribera | 2 |
| Acceso a Sendaviva ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (36) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (38) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (40) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (41) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Arguedas (45) ⚠️ | Arguedas › Ribera | 2 |
| Forêt de Puente la Reina / Gares (9) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 2 |
| Forêt de Puente la Reina / Gares (11) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 2 |
| Forêt de Castejón (8) ⚠️ | Castejón › Ribera | 2 |
| Forêt de Cendea de Olza / Oltza Zendea (41) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Orkoien (4) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 2 |
| Forêt de Tudela (44) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (51) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (61) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (83) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (85) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (90) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Fontellas ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Fontellas (11) ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Fontellas (12) ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Ribaforada ⚠️ | Ribaforada › Ribera | 2 |
| Forêt de Tudela (134) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (136) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (139) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (140) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (149) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (156) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Tudela (157) ⚠️ | Tudela › Ribera | 2 |
| Forêt de Cabanillas (16) ⚠️ | Cabanillas › Ribera | 2 |
| Forêt de Olite / Erriberri (13) ⚠️ | Olite / Erriberri › Zona Media | 2 |
| Forêt de Cabanillas (20) ⚠️ | Cabanillas › Ribera | 2 |
| Forêt de Castejón (24) ⚠️ | Corella › Ribera | 2 |
| Forêt de Valle de Elorz / Elortzibar (39) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 2 |
| Forêt de Fontellas (19) ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Fontellas (22) ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Fontellas (25) ⚠️ | Fontellas › Ribera | 2 |
| Forêt de Corella (14) ⚠️ | Corella › Ribera | 2 |
| Forêt de Corella (17) ⚠️ | Corella › Ribera | 2 |
| Forêt de Corella (22) ⚠️ | Corella › Ribera | 2 |
| Forêt de Corella (29) ⚠️ | Corella › Ribera | 2 |
| Forêt de Cintruénigo (24) ⚠️ | Fitero › Ribera | 2 |
| Forêt de Olite / Erriberri (27) ⚠️ | Olite / Erriberri › Zona Media | 2 |
| Forêt de Leoz / Leotz (16) ⚠️ | Leoz / Leotz › Zona Media | 2 |
| Forêt de Olóriz / Oloritz (6) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Forêt de Olite / Erriberri (35) ⚠️ | Olite / Erriberri › Zona Media | 2 |
| Forêt de Olóriz / Oloritz (9) ⚠️ | Olóriz / Oloritz › Zona Media | 2 |
| Parc de Galar (11) ⚠️ | Galar › Comarca de Pamplona | 2 |
| Forêt de Corella (41) ⚠️ | Corella › Ribera | 2 |
| Forêt de Pamplona / Iruña (58) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 2 |
| Forêt de Bardenas Reales (38) ⚠️ | Bardenas Reales › Ribera | 2 |
| Forêt de Petilla de Aragón (40) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 2 |
| Forêt de Ochagavía / Otsagabia (31) ⚠️ | Ochagavía / Otsagabia › Pirineo | 2 |
| Bois de Araitz (40) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Bois de Araitz (42) ⚠️ | Araitz › Larraun-Leitzaldea | 2 |
| Forêt de Cizur (30) ⚠️ | Cizur › Comarca de Pamplona | 2 |
| Forêt de Goizueta (126) ⚠️ | Goizueta › Larraun-Leitzaldea | 2 |
| Forêt de Lesaka (98) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Bera (92) ⚠️ | Bera › Baztan-Bidasoa | 2 |
| Forêt de Lesaka (99) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Lesaka (102) ⚠️ | Lesaka › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (88) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Etxalar (90) ⚠️ | Etxalar › Baztan-Bidasoa | 2 |
| Forêt de Baztan (451) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (453) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (478) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (479) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (480) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Baztan (485) ⚠️ | Baztan › Baztan-Bidasoa | 2 |
| Forêt de Esteribar (179) ⚠️ | Esteribar › Comarca de Pamplona | 2 |
| Bois de Améscoa Baja (4) ⚠️ | Améscoa Baja › Tierra Estella | 2 |
| Bois de Lerín (30) ⚠️ | Lerín › Tierra Estella | 2 |
| Forêt de Corella (43) ⚠️ | Corella › Ribera | 2 |
| Forêt de Corella (45) ⚠️ | Corella › Ribera | 2 |
| Forêt de Arce / Artzi (38) ⚠️ | Arce / Artzi › Prepirineo | 2 |
| Plaza del 11 de Marzo ⚠️ | Funes › Ribera Alta | 1 |
| Forêt de Pamplona / Iruña ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Peralta / Azkoien (3) ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Parque del Conde ⚠️ | Tafalla › Zona Media | 1 |
| La Mejana ⚠️ | Funes › Ribera Alta | 1 |
| Parque de La Vaguada de San Juan ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parque del Paseo Invierno ⚠️ | Tudela › Ribera | 1 |
| Parc de Pamplona / Iruña (3) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Valle de Egüés / Eguesibar ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Parc de Peralta / Azkoien (6) ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Parc de Valle de Egüés / Eguesibar (3) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Funes (2) ⚠️ | Funes › Ribera Alta | 1 |
| Parc de Pamplona / Iruña (7) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Aranguren ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Parc de Aranguren (3) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (9) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Paseo del Ebro ⚠️ | San Adrián › Tierra Estella | 1 |
| Forêt de Caparroso ⚠️ | Caparroso › Zona Media | 1 |
| Plaza Santa María la Real ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Valle de Egüés / Eguesibar (8) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Parc de Galar ⚠️ | Galar › Comarca de Pamplona | 1 |
| Parc de Huarte / Uharte (2) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Parc de Valle de Elorz / Elortzibar (2) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Parque Padre Baztán ⚠️ | Tudela › Ribera | 1 |
| Parque Tomás Caballero ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Bois de San Adrián (3) ⚠️ | San Adrián › Tierra Estella | 1 |
| Parc de Pamplona / Iruña (12) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Villafranca (2) ⚠️ | Villafranca › Ribera Alta | 1 |
| Parc de Aranguren (10) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Parque María Alava ⚠️ | Tudela › Ribera | 1 |
| Forêt de Arano (2) ⚠️ | Arano › Larraun-Leitzaldea | 1 |
| Forêt de Araitz (2) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Forêt de Areso ⚠️ | Areso › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Funes (3) ⚠️ | Funes › Ribera Alta | 1 |
| Forêt de Luzaide / Valcarlos (2) ⚠️ | Luzaide / Valcarlos › Pirineo | 1 |
| Forêt de San Adrián (2) ⚠️ | San Adrián › Tierra Estella | 1 |
| Forêt de Isaba / Izaba (13) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Isaba / Izaba (14) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Baztan (16) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Javier (2) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Baztan (21) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Caparroso (2) ⚠️ | Caparroso › Zona Media | 1 |
| Forêt de Bardenas Reales (7) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Isaba / Izaba (18) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Mendaza (2) ⚠️ | Mirafuentes › Tierra Estella | 1 |
| Forêt de Bardenas Reales (9) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Baztan (26) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Fitero (2) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Baztan (27) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Isaba / Izaba (20) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Funes (7) ⚠️ | Funes › Ribera Alta | 1 |
| Forêt de Baztan (30) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Ochagavía / Otsagabia (8) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Baztan (32) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Isaba / Izaba (25) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Luzaide / Valcarlos (7) ⚠️ | Luzaide / Valcarlos › Pirineo | 1 |
| Forêt de Leitza (5) ⚠️ | Leitza › Larraun-Leitzaldea | 1 |
| Forêt de Baztan (39) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Luzaide / Valcarlos (8) ⚠️ | Luzaide / Valcarlos › Pirineo | 1 |
| Forêt de Baztan (46) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (50) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (51) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Bardenas Reales (14) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Bardenas Reales (15) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Valtierra (8) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Bardenas Reales (16) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Bera ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Ochagavía / Otsagabia (13) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Baztan (64) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Falces (5) ⚠️ | Falces › Ribera Alta | 1 |
| Forêt de Goizueta (6) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Isaba / Izaba (43) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Cabredo (2) ⚠️ | Cabredo › Tierra Estella | 1 |
| Forêt de Guesálaz / Gesalatz (4) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Forêt de Ochagavía / Otsagabia (17) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Arano (7) ⚠️ | Arano › Larraun-Leitzaldea | 1 |
| Forêt de Baztan (73) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Funes (17) ⚠️ | Funes › Ribera Alta | 1 |
| Forêt de Isaba / Izaba (48) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Valtierra (9) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Esteribar (15) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Petilla de Aragón (8) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Isaba / Izaba (50) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Bardenas Reales (22) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Isaba / Izaba (51) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Isaba / Izaba (52) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Ochagavía / Otsagabia (20) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Erro (12) ⚠️ | Erro › Pirineo | 1 |
| Forêt de Esteribar (18) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Bois de San Adrián (5) ⚠️ | San Adrián › Tierra Estella | 1 |
| Forêt de Baztan (86) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Luzaide / Valcarlos (20) ⚠️ | — | 1 |
| Forêt de Mendaza (8) ⚠️ | Mendaza › Tierra Estella | 1 |
| Forêt de Izalzu / Itzaltzu ⚠️ | Izalzu / Itzaltzu › Pirineo | 1 |
| Forêt de Mendaza (9) ⚠️ | Mendaza › Tierra Estella | 1 |
| Forêt de Funes (18) ⚠️ | Funes › Ribera Alta | 1 |
| Forêt de Ochagavía / Otsagabia (24) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Ezprogui (7) ⚠️ | Ezprogui › Comarca de Sangüesa | 1 |
| Forêt de Baztan (98) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Arce / Artzi (17) ⚠️ | Arce / Artzi › Prepirineo | 1 |
| Forêt de Valtierra (12) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Baztan (101) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Peralta / Azkoien (14) ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Forêt de Falces (8) ⚠️ | Falces › Ribera Alta | 1 |
| Forêt de Mendavia (7) ⚠️ | Mendavia › Tierra Estella | 1 |
| Forêt de Bardenas Reales (32) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Torralba del Río (6) ⚠️ | Torralba del Río › Tierra Estella | 1 |
| Forêt de Mues (2) ⚠️ | Mues › Tierra Estella | 1 |
| Forêt de Ochagavía / Otsagabia (27) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Navascués / Nabaskoze (14) ⚠️ | — | 1 |
| Forêt de Petilla de Aragón (11) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (9) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Petilla de Aragón (13) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (10) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Petilla de Aragón (17) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Bardenas Reales (35) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Petilla de Aragón (19) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Isaba / Izaba (80) ⚠️ | — | 1 |
| Forêt de Garde (7) ⚠️ | Garde › Pirineo | 1 |
| Parc de Valle de Egüés / Eguesibar (15) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Aguilar de Codés (5) ⚠️ | Aguilar de Codés › Tierra Estella | 1 |
| Forêt de Fitero (8) ⚠️ | Fitero › Ribera | 1 |
| Parc de Pamplona / Iruña (17) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Sangüesa / Zangoza (14) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Tiebas-Muruarte de Reta (2) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Forêt de Cizur (4) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Forêt de Cizur (5) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Parc de Zizur Mayor / Zizur Nagusia ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Plaza de Leognan ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Forêt de Javier (16) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Parc de Pamplona / Iruña (21) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parque Uranga ⚠️ | Burlada / Burlata › Comarca de Pamplona | 1 |
| Parc de Cizur ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (26) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Cirauqui / Zirauki ⚠️ | Cirauqui / Zirauki › Valdizarbe-Novenera | 1 |
| Forêt de Baztan (115) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Cueto ⚠️ | Viana › Tierra Estella | 1 |
| Bois de Viana (2) ⚠️ | Viana › Tierra Estella | 1 |
| Parc de Pamplona / Iruña (28) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Cizur (2) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Área Recreativa Presa Ugarrandia ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (5) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (6) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Galar (6) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (7) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Cizur (13) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Parc de Ansoáin / Antsoain ⚠️ | Ansoáin / Antsoain › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (32) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Cizur (20) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Parc de Cizur (4) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (34) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (35) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (9) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (12) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Zizur Mayor / Zizur Nagusia (2) ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Parc de Zizur Mayor / Zizur Nagusia (8) ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Bois de Lesaka (2) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Parc de Lekunberri (4) ⚠️ | Lekunberri › Larraun-Leitzaldea | 1 |
| Forêt de Galar (8) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Parque Zelaia parkea ⚠️ | Ansoáin / Antsoain › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (22) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Bois de Pamplona / Iruña ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (24) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Valtierra (15) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (16) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Aranguren (5) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Galar (9) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (11) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (6) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (7) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Galar (14) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (9) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Parque de Alfredo Landa parkea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Galar (25) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Parque Ilargi-Enea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parque Pirineos ⚠️ | Auritz / Burguete › Pirineo | 1 |
| Parque de la Memoria de Sartaguda ⚠️ | Sartaguda › Tierra Estella | 1 |
| Parque de los Pinos ⚠️ | Sartaguda › Tierra Estella | 1 |
| Parc de Sartaguda (2) ⚠️ | Sartaguda › Tierra Estella | 1 |
| Forêt de Sartaguda ⚠️ | Sartaguda › Tierra Estella | 1 |
| Forêt de Sartaguda (7) ⚠️ | Sartaguda › Tierra Estella | 1 |
| Forêt de Sartaguda (8) ⚠️ | Sartaguda › Tierra Estella | 1 |
| Forêt de Sartaguda (10) ⚠️ | Sartaguda › Tierra Estella | 1 |
| Parc de Aranguren (24) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| El Medianil ⚠️ | Lodosa › Tierra Estella | 1 |
| Forêt de Valle de Egüés / Eguesibar (4) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (47) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (7) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Bois de Ezcabarte (2) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Bois de Ezcabarte (3) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Bois de Araitz (6) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (5) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Forêt de Larraun (15) ⚠️ | Larraun › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (6) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (9) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (14) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (17) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Bois de Aralar mendia (20) ⚠️ | Aralar mendia › Larraun-Leitzaldea | 1 |
| Área Recreativa Donapea ⚠️ | Villava / Atarrabia › Comarca de Pamplona | 1 |
| Forêt de Orbaizeta (11) ⚠️ | Orbaizeta › Pirineo | 1 |
| Parque de Otoño ⚠️ | Tudela › Ribera | 1 |
| Bois de Araitz (18) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Forêt de Araitz (16) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Forêt de Araitz (19) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Bois de Araitz (24) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Forêt de Araitz (22) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Forêt de Araitz (23) ⚠️ | Araitz › Larraun-Leitzaldea | 1 |
| Plaza Mayor ⚠️ | Cortes › Ribera | 1 |
| Parque publico municipal ⚠️ | Cortes › Ribera | 1 |
| Plaza el Pino ⚠️ | Cáseda › Comarca de Sangüesa | 1 |
| Parque Municipal San Juan ⚠️ | Cascante › Ribera | 1 |
| Forêt de Lesaka (21) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (22) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (23) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Bois de Lesaka (9) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (26) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (29) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (34) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| El Plantio ⚠️ | San Adrián › Tierra Estella | 1 |
| El Poligono ⚠️ | San Adrián › Tierra Estella | 1 |
| Bois de Lesaka (11) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (37) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (39) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Bera (14) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (21) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Bois de Bera ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (43) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Goizueta (14) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Lesaka (50) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (54) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (61) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (63) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Auritz / Burguete (6) ⚠️ | Auritz / Burguete › Pirineo | 1 |
| Parc de Cascante (2) ⚠️ | Cascante › Ribera | 1 |
| Forêt de Baztan (124) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (126) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (132) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (133) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (134) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (136) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (139) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (142) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (147) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (150) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (10) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (14) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (15) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (152) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Bera (33) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (37) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (38) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (41) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Bois de Bera (3) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (65) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (67) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (6) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (7) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Bera (69) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (17) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (18) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Mendavia (14) ⚠️ | Mendavia › Tierra Estella | 1 |
| Forêt de Igantzi (5) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (7) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (9) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (11) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (12) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (13) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (21) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (15) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (23) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (26) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (27) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Arantza (6) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (28) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (26) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (28) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (41) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (42) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (44) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (54) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (55) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (58) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (60) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Arantza (9) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (10) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (15) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (23) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (27) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (29) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (35) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Arantza (36) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (5) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Arantza (41) ⚠️ | Arantza › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (8) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (10) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (11) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (14) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (15) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (16) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Parque del Queiles ⚠️ | Tudela › Ribera | 1 |
| Parc de Valtierra ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Sunbilla (22) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (25) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Sunbilla (28) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (4) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (6) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (7) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (11) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (15) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Elgorriaga (2) ⚠️ | Elgorriaga › Baztan-Bidasoa | 1 |
| Forêt de Elgorriaga (4) ⚠️ | Elgorriaga › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (21) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Intzakardi ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Bertizarana (11) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (27) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Ituren (2) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (3) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (4) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Ituren (8) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Ituren (11) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Ituren (12) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Ituren (14) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Ituren (17) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Elgorriaga (14) ⚠️ | Elgorriaga › Baztan-Bidasoa | 1 |
| Forêt de Ituren (33) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Doneztebe / Santesteban (30) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (13) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Ituren (36) ⚠️ | Ituren › Baztan-Bidasoa | 1 |
| Forêt de Baztan (164) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (166) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (168) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (174) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Bertizarana (13) ⚠️ | Bertizarana › Baztan-Bidasoa | 1 |
| Forêt de Bertizarana (22) ⚠️ | Bertizarana › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (23) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (24) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Goizueta (17) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Elgorriaga (19) ⚠️ | Elgorriaga › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (31) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Baztan (181) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (183) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (187) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (189) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (194) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (196) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (203) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (17) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (22) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (216) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (222) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (23) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (24) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (225) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Etxalar (80) ⚠️ | Etxalar › Baztan-Bidasoa | 1 |
| Forêt de Baztan (233) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (236) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (241) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (243) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (247) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (260) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (261) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (262) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Zugarramurdi (4) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 1 |
| Forêt de Zugarramurdi (5) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 1 |
| Forêt de Baztan (265) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (269) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (278) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (289) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (291) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (294) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (295) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Parque de la Champiñonera ⚠️ | Tudela › Ribera | 1 |
| Forêt de Baztan (299) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (302) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (303) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (312) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (316) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Lerín ⚠️ | Lerín › Tierra Estella | 1 |
| Parque del Cesped ⚠️ | Corella › Ribera | 1 |
| Plaza de los Capuchinos ⚠️ | Cintruénigo › Ribera | 1 |
| Parc de Corella ⚠️ | Corella › Ribera | 1 |
| Forêt de Baztan (318) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (321) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (326) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (334) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (336) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (338) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (341) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (343) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (345) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (358) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (365) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (367) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (368) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (369) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (378) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (379) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Parc de Orkoien (2) ⚠️ | Orkoien › Comarca de Pamplona | 1 |
| Forêt de Baztan (388) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (395) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (403) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (404) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (406) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Baztan (415) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Parc de Barañáin / Barañain (4) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 1 |
| Parc de Barañáin / Barañain (6) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 1 |
| Parc de Barañáin / Barañain (22) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (29) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Sarriguren Zaharra ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (10) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Parc de Corella (2) ⚠️ | Corella › Ribera | 1 |
| Parc de Corella (3) ⚠️ | Corella › Ribera | 1 |
| Parc de Zizur Mayor / Zizur Nagusia (9) ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Parc de Sangüesa / Zangoza ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Zizur Mayor / Zizur Nagusia (3) ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (59) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Ansoáin / Antsoain (5) ⚠️ | Ansoáin / Antsoain › Comarca de Pamplona | 1 |
| Parc de Ansoáin / Antsoain (6) ⚠️ | Ansoáin / Antsoain › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (30) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (31) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (32) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Pozancos ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Parque de la Cruz ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (33) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Baztan (419) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Genevilla (2) ⚠️ | Genevilla › Tierra Estella | 1 |
| Forêt de Irurtzun ⚠️ | Arakil › Sakana | 1 |
| Forêt de Sangüesa / Zangoza (17) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Bois de Sangüesa / Zangoza (4) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Areso (3) ⚠️ | Areso › Larraun-Leitzaldea | 1 |
| Parc de Estella-Lizarra (2) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Bois de Beriáin ⚠️ | Beriáin › Comarca de Pamplona | 1 |
| Parc de Cizur (17) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Bois de Petilla de Aragón (7) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Bois de Ziordia ⚠️ | Ziordia › Sakana | 1 |
| Forêt de Ciriza / Ziritza (2) ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 1 |
| Forêt de Ciriza / Ziritza (3) ⚠️ | Ciriza / Ziritza › Comarca de Pamplona | 1 |
| Forêt de Mendaza (12) ⚠️ | Mendaza › Tierra Estella | 1 |
| Forêt de Olazti / Olazagutía (3) ⚠️ | Olazti / Olazagutía › Sakana | 1 |
| Forêt de Aranguren (9) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Basaburua (5) ⚠️ | Basaburua › Larraun-Leitzaldea | 1 |
| Forêt de Imotz (2) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Berriozar (2) ⚠️ | Berriozar › Comarca de Pamplona | 1 |
| Forêt de Villava / Atarrabia ⚠️ | Villava / Atarrabia › Comarca de Pamplona | 1 |
| Forêt de Huarte / Uharte (3) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Berriozar (3) ⚠️ | Berriozar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (25) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Barañáin / Barañain (3) ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 1 |
| Forêt de Esteribar (32) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (33) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (35) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Isaba / Izaba (83) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Isaba / Izaba (84) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Goizueta (18) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Pamplona / Iruña (36) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Huarte / Uharte (5) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (12) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (15) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (16) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Bidaurreta (3) ⚠️ | Bidaurreta › Comarca de Pamplona | 1 |
| Forêt de Bidaurreta (5) ⚠️ | Bidaurreta › Comarca de Pamplona | 1 |
| Forêt de Bidaurreta (6) ⚠️ | Bidaurreta › Comarca de Pamplona | 1 |
| Forêt de Garde (10) ⚠️ | Garde › Pirineo | 1 |
| Forêt de Valle de Egüés / Eguesibar (22) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Aranguren (10) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Aranguren (16) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (24) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (28) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (31) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Belascoáin (6) ⚠️ | Belascoáin › Comarca de Pamplona | 1 |
| Forêt de Zabalza / Zabaltza (2) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 1 |
| Forêt de Belascoáin (8) ⚠️ | Belascoáin › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (15) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (18) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (23) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (24) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (26) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (27) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Juslapeña / Txulapain (8) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (30) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (45) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (47) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Forêt de Zabalza / Zabaltza (6) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 1 |
| Forêt de Zabalza / Zabaltza (9) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 1 |
| Forêt de Zabalza / Zabaltza (10) ⚠️ | Zabalza / Zabaltza › Comarca de Pamplona | 1 |
| Forêt de Oláibar (5) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Oláibar (6) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Oláibar (7) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Oláibar (14) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Oláibar (15) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Sangüesa / Zangoza (20) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (21) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Zúñiga (6) ⚠️ | Zúñiga › Tierra Estella | 1 |
| Forêt de Sangüesa / Zangoza (24) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (26) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (27) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (33) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (35) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (36) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Javier (18) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Javier (22) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Javier (25) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Javier (27) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Javier (30) ⚠️ | Javier › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (46) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (49) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Esteribar (39) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (41) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (43) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (11) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (23) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Sangüesa / Zangoza (56) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Tiebas-Muruarte de Reta (3) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Forêt de Oláibar (21) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Oláibar (25) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (33) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (35) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (39) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Liédena (4) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (60) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (61) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (62) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (64) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (65) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (67) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Oláibar (33) ⚠️ | Oláibar › Comarca de Pamplona | 1 |
| Forêt de Monreal / Elo (7) ⚠️ | Monreal / Elo › Prepirineo | 1 |
| Forêt de Sangüesa / Zangoza (79) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (80) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (84) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (85) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (88) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Pamplona / Iruña (40) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (41) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (42) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (78) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Tiebas-Muruarte de Reta (5) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Forêt de Tiebas-Muruarte de Reta (7) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Forêt de Tiebas-Muruarte de Reta (8) ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Forêt de Sangüesa / Zangoza (91) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (92) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (93) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (98) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (102) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (103) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Sangüesa / Zangoza (104) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Liédena (6) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (13) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Parc de Esteribar (3) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (49) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (51) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (58) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (59) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (42) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (52) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (55) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (61) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (62) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (68) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (83) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (86) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Egüés / Eguesibar (88) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Forêt de Galar (32) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (34) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (38) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (39) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (40) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (45) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (47) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (43) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Berriozar (5) ⚠️ | Berriozar › Comarca de Pamplona | 1 |
| Forêt de Ezcabarte (50) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Parc de Berrioplano / Berriobeiti (7) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (10) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Esteribar (70) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (72) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (73) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Ezkurra (3) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Ezkurra (5) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Berrioplano / Berriobeiti (13) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (16) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (17) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Huarte / Uharte (8) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Huarte / Uharte (9) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Arakil (11) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (12) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (13) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (17) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Irañeta (5) ⚠️ | Irañeta › Sakana | 1 |
| Forêt de Donamaria ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Forêt de Donamaria (5) ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Forêt de Donamaria (6) ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Forêt de Donamaria (7) ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Forêt de Urroz ⚠️ | Urroz › Baztan-Bidasoa | 1 |
| Forêt de Donamaria (8) ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Forêt de Irurtzun (4) ⚠️ | Irurtzun › Sakana | 1 |
| Forêt de Irurtzun (9) ⚠️ | Irurtzun › Sakana | 1 |
| Forêt de Imotz (3) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Arakil (27) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (28) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (30) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Iza / Itza (14) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (16) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (17) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (27) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (35) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Arakil (34) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (40) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Yesa (12) ⚠️ | Yesa › Comarca de Sangüesa | 1 |
| Forêt de Yesa (13) ⚠️ | Yesa › Comarca de Sangüesa | 1 |
| Forêt de Orbaizeta (17) ⚠️ | Orbaizeta › Pirineo | 1 |
| Forêt de Orbaizeta (21) ⚠️ | Orbaizeta › Pirineo | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (15) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (19) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (24) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Berrioplano / Berriobeiti (25) ⚠️ | Berrioplano / Berriobeiti › Comarca de Pamplona | 1 |
| Forêt de Baztan (423) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax (3) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 1 |
| Forêt de Zugarramurdi (12) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 1 |
| Forêt de Zugarramurdi (15) ⚠️ | Zugarramurdi › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax (11) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax (13) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax (15) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 1 |
| Forêt de Baztan (432) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Urdazubi / Urdax (20) ⚠️ | Urdazubi / Urdax › Baztan-Bidasoa | 1 |
| Forêt de Baztan (435) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Esteribar (82) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Galar (52) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (55) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (56) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Galar (57) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (41) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (42) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (43) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (46) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Valle de Ollo / Ollaran (6) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (51) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (53) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Baztan (438) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (33) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Eratsun ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Eratsun (3) ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Eratsun (4) ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Eratsun (7) ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Eratsun (8) ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Ochagavía / Otsagabia (29) ⚠️ | Izalzu / Itzaltzu › Pirineo | 1 |
| Forêt de Beintza-Labaien (5) ⚠️ | Beintza-Labaien › Baztan-Bidasoa | 1 |
| Forêt de Uharte Arakil (10) ⚠️ | Uharte Arakil › Sakana | 1 |
| Forêt de Arruazu (3) ⚠️ | Arruazu › Sakana | 1 |
| Forêt de Valle de Ollo / Ollaran (8) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Saldias (10) ⚠️ | Saldias › Baztan-Bidasoa | 1 |
| Forêt de Yesa (17) ⚠️ | Yesa › Comarca de Sangüesa | 1 |
| Forêt de Yesa (19) ⚠️ | Yesa › Comarca de Sangüesa | 1 |
| Forêt de Yesa (20) ⚠️ | Yesa › Comarca de Sangüesa | 1 |
| Forêt de Valle de Ollo / Ollaran (11) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Valle de Ollo / Ollaran (13) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (20) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Ezkurra (11) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Arakil (51) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Arakil (52) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Ezkurra (14) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Ezkurra (18) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Ezkurra (20) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Juslapeña / Txulapain (9) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 1 |
| Forêt de Irañeta (7) ⚠️ | Irañeta › Sakana | 1 |
| Forêt de Arakil (56) ⚠️ | Arakil › Sakana | 1 |
| Forêt de Ezkurra (25) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Ezkurra (29) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Irañeta (9) ⚠️ | Irañeta › Sakana | 1 |
| Forêt de Ezkurra (37) ⚠️ | Ezkurra › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (35) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Zubieta (37) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Forêt de Lakuntza (6) ⚠️ | Lakuntza › Sakana | 1 |
| Forêt de Lakuntza (7) ⚠️ | Lakuntza › Sakana | 1 |
| Forêt de Lakuntza (9) ⚠️ | Lakuntza › Sakana | 1 |
| Forêt de Liédena (9) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Liédena (13) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Liédena (14) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Iza / Itza (57) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (59) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (60) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (64) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (67) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Iza / Itza (68) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Esteribar (89) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (91) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (92) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Liédena (20) ⚠️ | Liédena › Comarca de Sangüesa | 1 |
| Forêt de Goizueta (21) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (23) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (24) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (26) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (27) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (32) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (33) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (41) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (25) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (28) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (29) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (30) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Goizueta (45) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (51) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (54) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (56) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (62) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Arbizu (3) ⚠️ | Arbizu › Sakana | 1 |
| Forêt de Arbizu (8) ⚠️ | Arbizu › Sakana | 1 |
| Forêt de Ergoiena (7) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Cizur (26) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Forêt de Etxauri (6) ⚠️ | Etxauri › Comarca de Pamplona | 1 |
| Forêt de Ergoiena (12) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (15) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (19) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (24) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (26) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (27) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (28) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (29) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Goizueta (71) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (74) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (76) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (79) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (80) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (31) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Goizueta (87) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Valle de Ollo / Ollaran (16) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Valle de Ollo / Ollaran (18) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Forêt de Ergoiena (33) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (34) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (37) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (38) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Goizueta (89) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (90) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Ergoiena (40) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (43) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Ergoiena (47) ⚠️ | Ergoiena › Sakana | 1 |
| Forêt de Petilla de Aragón (32) ⚠️ | Petilla de Aragón › Comarca de Sangüesa | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (35) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (37) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (45) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (46) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (47) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (49) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (50) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Lónguida / Longida (9) ⚠️ | Lónguida / Longida › Prepirineo | 1 |
| Forêt de Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti (52) ⚠️ | Lizoain-Arriasgoiti / Lizoainibar-Arriasgoiti › Prepirineo | 1 |
| Forêt de Etxarri Aranatz (6) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Etxarri Aranatz (7) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Arbizu (14) ⚠️ | Arbizu › Sakana | 1 |
| Forêt de Etxarri Aranatz (12) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Goizueta (101) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (103) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Etxarri Aranatz (14) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Etxarri Aranatz (15) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Etxarri Aranatz (19) ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Goizueta (111) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Altsasu / Alsasua (9) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (10) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Goizueta (114) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Monreal / Elo (10) ⚠️ | Monreal / Elo › Prepirineo | 1 |
| Forêt de Goizueta (119) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (120) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (124) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Iturmendi (3) ⚠️ | Iturmendi › Sakana | 1 |
| Forêt de Urdiain (6) ⚠️ | Urdiain › Sakana | 1 |
| Forêt de Urdiain (7) ⚠️ | Urdiain › Sakana | 1 |
| Forêt de Urdiain (8) ⚠️ | Urdiain › Sakana | 1 |
| Área Recreativa Larrainzar ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Esteribar (96) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (98) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Juslapeña / Txulapain (22) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 1 |
| Forêt de Odieta (7) ⚠️ | Odieta › Comarca de Pamplona | 1 |
| Forêt de Esteribar (99) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (112) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (115) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (120) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (121) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (122) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (132) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (133) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Juslapeña / Txulapain (25) ⚠️ | Juslapeña / Txulapain › Comarca de Pamplona | 1 |
| Forêt de Urdiain (17) ⚠️ | Urdiain › Sakana | 1 |
| Bois de Ultzama (5) ⚠️ | Ultzama › Comarca de Pamplona | 1 |
| Forêt de Altsasu / Alsasua (17) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (20) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Cáseda (8) ⚠️ | Cáseda › Comarca de Sangüesa | 1 |
| Forêt de Anue (3) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Anue (4) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Anue (9) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Anue (10) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Altsasu / Alsasua (22) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Olite / Erriberri (8) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Parque Donantes de Navarra ⚠️ | Arguedas › Ribera | 1 |
| San Cristobal Ingurubideko parkea ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Memoriaren parkea ⚠️ | Zizur Mayor / Zizur Nagusia › Comarca de Pamplona | 1 |
| Bois de Sangüesa / Zangoza (10) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Arguedas (6) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (8) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Urroz Villa / Urrotz (4) ⚠️ | Urroz Villa / Urrotz › Prepirineo | 1 |
| Forêt de Esteribar (134) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (135) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (137) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (141) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (143) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (145) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (148) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Plaza Góngora ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Fitero (10) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (12) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Unciti (11) ⚠️ | Unciti › Prepirineo | 1 |
| Forêt de Guesálaz / Gesalatz (8) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Forêt de Guesálaz / Gesalatz (9) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Forêt de Esteribar (153) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (156) ⚠️ | Esteribar › Comarca de Pamplona | 1 |
| Forêt de Esteribar (157) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Valle de Ollo / Ollaran (20) ⚠️ | Valle de Ollo / Ollaran › Comarca de Pamplona | 1 |
| Parc de Olazti / Olazagutía ⚠️ | Olazti / Olazagutía › Sakana | 1 |
| Parc de Beriáin (3) ⚠️ | Beriáin › Comarca de Pamplona | 1 |
| Forêt de Romanzado / Erromantzatua (14) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 1 |
| Forêt de Izagaondoa (8) ⚠️ | Izagaondoa › Prepirineo | 1 |
| Forêt de Erro (24) ⚠️ | Erro › Pirineo | 1 |
| Forêt de Anue (12) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Anue (15) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Anue (16) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Abárzuza / Abartzuza (2) ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 1 |
| Forêt de Unciti (15) ⚠️ | Unciti › Prepirineo | 1 |
| Forêt de Unciti (17) ⚠️ | Unciti › Prepirineo | 1 |
| Forêt de Anue (20) ⚠️ | Anue › Comarca de Pamplona | 1 |
| Forêt de Cintruénigo ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Cintruénigo (3) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Cintruénigo (5) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Fitero (13) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Cintruénigo (8) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Cintruénigo (9) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Cintruénigo (10) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Cintruénigo (13) ⚠️ | Cintruénigo › Ribera | 1 |
| Forêt de Tudela (21) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (22) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (24) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Odieta (16) ⚠️ | Odieta › Comarca de Pamplona | 1 |
| Forêt de Tudela (33) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (34) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (36) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (38) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Arguedas (12) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (22) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Garde (19) ⚠️ | Garde › Pirineo | 1 |
| Forêt de Ibargoiti (22) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Ibargoiti (37) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Ibargoiti (41) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Ibargoiti (48) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Ibargoiti (56) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Ibargoiti (59) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Forêt de Erro (26) ⚠️ | Erro › Pirineo | 1 |
| Forêt de Erro (31) ⚠️ | Erro › Pirineo | 1 |
| Forêt de Imotz (7) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Imotz (10) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Imotz (12) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Imotz (13) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Forêt de Orreaga / Roncesvalles (5) ⚠️ | Orreaga / Roncesvalles › Pirineo | 1 |
| Forêt de Altsasu / Alsasua (26) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (27) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (28) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (29) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (30) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (34) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (35) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Altsasu / Alsasua (38) ⚠️ | Altsasu / Alsasua › Sakana | 1 |
| Forêt de Salinas de Oro / Jaitz ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 1 |
| Bois de Miranda de Arga ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (6) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (8) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (9) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (10) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Romanzado / Erromantzatua (2) ⚠️ | Romanzado / Erromantzatua › Comarca de Sangüesa | 1 |
| Bois de Falces (2) ⚠️ | Falces › Ribera Alta | 1 |
| Bois de Miranda de Arga (18) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Forêt de Miranda de Arga (7) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (21) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Forêt de Tafalla (10) ⚠️ | Tafalla › Zona Media | 1 |
| Forêt de Tafalla (15) ⚠️ | Tafalla › Zona Media | 1 |
| Forêt de Miranda de Arga (8) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Urraúl Alto (7) ⚠️ | Urraúl Alto › Prepirineo | 1 |
| Forêt de Falces (10) ⚠️ | Falces › Ribera Alta | 1 |
| Forêt de Larraga (5) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Forêt de Berbinzana (3) ⚠️ | Berbinzana › Valdizarbe-Novenera | 1 |
| Forêt de Lerín (3) ⚠️ | Lerín › Tierra Estella | 1 |
| Forêt de Lerín (6) ⚠️ | Lerín › Tierra Estella | 1 |
| Forêt de Lerín (9) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Miranda de Arga (28) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (29) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Forêt de Tafalla (26) ⚠️ | Tafalla › Zona Media | 1 |
| Bois de Miranda de Arga (31) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Cáseda (4) ⚠️ | Cáseda › Comarca de Sangüesa | 1 |
| Bois de Cáseda (7) ⚠️ | Cáseda › Comarca de Sangüesa | 1 |
| Parc de Miranda de Arga (2) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Forêt de Aibar / Oibar (7) ⚠️ | Aibar / Oibar › Comarca de Sangüesa | 1 |
| Bois de Sada (4) ⚠️ | Sada › Comarca de Sangüesa | 1 |
| Bois de Sada (5) ⚠️ | Sada › Comarca de Sangüesa | 1 |
| Gaztelu ⚠️ | Eslava › Comarca de Sangüesa | 1 |
| Parc de Irurtzun ⚠️ | Irurtzun › Sakana | 1 |
| Parc de Irurtzun (3) ⚠️ | Irurtzun › Sakana | 1 |
| Bois de Ujué / Uxue (9) ⚠️ | Ujué / Uxue › Zona Media | 1 |
| Bois de Ujué / Uxue (39) ⚠️ | Ujué / Uxue › Zona Media | 1 |
| Bois de Ujué / Uxue (42) ⚠️ | Ujué / Uxue › Zona Media | 1 |
| Bois de Ujué / Uxue (48) ⚠️ | Ujué / Uxue › Zona Media | 1 |
| Bois de Tafalla (3) ⚠️ | Tafalla › Zona Media | 1 |
| Bois de Santacara ⚠️ | Santacara › Zona Media | 1 |
| Bois de Santacara (6) ⚠️ | Santacara › Zona Media | 1 |
| Bois de Santacara (7) ⚠️ | Santacara › Zona Media | 1 |
| Bois de Santacara (12) ⚠️ | Santacara › Zona Media | 1 |
| Forêt de Olite / Erriberri (11) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Bois de Tafalla (7) ⚠️ | Tafalla › Zona Media | 1 |
| Bois de Miranda de Arga (34) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Larraga (4) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Bois de Tafalla (23) ⚠️ | Tafalla › Zona Media | 1 |
| Forêt de Berbinzana (7) ⚠️ | Berbinzana › Valdizarbe-Novenera | 1 |
| Forêt de Berbinzana (9) ⚠️ | Berbinzana › Valdizarbe-Novenera | 1 |
| Forêt de Larraga (12) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Forêt de Larraga (14) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Bois de Artajona (8) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Artajona (16) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Añorbe (2) ⚠️ | Añorbe › Valdizarbe-Novenera | 1 |
| Bois de Tirapu (2) ⚠️ | Tirapu › Valdizarbe-Novenera | 1 |
| Bois de Tirapu (3) ⚠️ | Tirapu › Valdizarbe-Novenera | 1 |
| Bois de Barásoain (2) ⚠️ | Barásoain › Zona Media | 1 |
| Bois de Barásoain (6) ⚠️ | Barásoain › Zona Media | 1 |
| Bois de Olóriz / Oloritz (10) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Tafalla (35) ⚠️ | Tafalla › Zona Media | 1 |
| Bois de Pueyo / Puiu (9) ⚠️ | Pueyo / Puiu › Zona Media | 1 |
| Bois de Leoz / Leotz (12) ⚠️ | Leoz / Leotz › Zona Media | 1 |
| Bois de Leoz / Leotz (13) ⚠️ | Leoz / Leotz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (16) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (17) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (19) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (20) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Leoz / Leotz (14) ⚠️ | Leoz / Leotz › Zona Media | 1 |
| Bois de Leoz / Leotz (16) ⚠️ | Leoz / Leotz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (24) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (26) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Olóriz / Oloritz (28) ⚠️ | Olóriz / Oloritz › Zona Media | 1 |
| Bois de Unzué / Untzue (7) ⚠️ | Unzué / Untzue › Zona Media | 1 |
| Bois de Adiós (2) ⚠️ | Adiós › Valdizarbe-Novenera | 1 |
| Bois de Adiós (3) ⚠️ | Adiós › Valdizarbe-Novenera | 1 |
| Bois de Uterga ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (2) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (7) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (8) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (9) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (11) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Uterga (12) ⚠️ | Uterga › Valdizarbe-Novenera | 1 |
| Bois de Puente la Reina / Gares (4) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 1 |
| Bois de Puente la Reina / Gares (6) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 1 |
| Bois de Enériz / Eneritz (2) ⚠️ | Enériz / Eneritz › Valdizarbe-Novenera | 1 |
| Bois de Añorbe (16) ⚠️ | Añorbe › Valdizarbe-Novenera | 1 |
| Bois de Obanos (6) ⚠️ | Mendigorria › Valdizarbe-Novenera | 1 |
| Bois de Obanos (7) ⚠️ | Obanos › Valdizarbe-Novenera | 1 |
| Bois de Mendigorria (4) ⚠️ | Mendigorria › Valdizarbe-Novenera | 1 |
| Bois de Artajona (24) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Artajona (26) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Artajona (27) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Artajona (29) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Artajona (34) ⚠️ | Artajona › Valdizarbe-Novenera | 1 |
| Bois de Carcastillo (11) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Carcastillo (14) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Carcastillo (15) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Carcastillo (21) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Carcastillo (22) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Carcastillo (27) ⚠️ | Carcastillo › Zona Media | 1 |
| Bois de Murillo el Fruto (13) ⚠️ | Murillo el Fruto › Zona Media | 1 |
| Bois de Murillo el Cuende (12) ⚠️ | Murillo el Cuende › Zona Media | 1 |
| Forêt de Ibargoiti (65) ⚠️ | Ibargoiti › Prepirineo | 1 |
| Bois de Guesálaz / Gesalatz (7) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Bois de Salinas de Oro / Jaitz (7) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 1 |
| Bois de Guesálaz / Gesalatz (9) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Bois de Guesálaz / Gesalatz (14) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Bois de Salinas de Oro / Jaitz (18) ⚠️ | Salinas de Oro / Jaitz › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (4) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (17) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (18) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (20) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (21) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Guesálaz / Gesalatz (30) ⚠️ | Guesálaz / Gesalatz › Tierra Estella | 1 |
| Bois de Abárzuza / Abartzuza ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 1 |
| Bois de Abárzuza / Abartzuza (3) ⚠️ | Abárzuza / Abartzuza › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (29) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (39) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (43) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (44) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (45) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (46) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (48) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (51) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Valle de Yerri / Deierri (57) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Abárzuza / Abartzuza (5) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Bois de Eulate (2) ⚠️ | Eulate › Tierra Estella | 1 |
| Bois de Larraona (2) ⚠️ | Larraona › Tierra Estella | 1 |
| Bois de Baztan (58) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (59) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (61) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (63) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (64) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (74) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (82) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (84) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Baztan (86) ⚠️ | Baztan › Baztan-Bidasoa | 1 |
| Bois de Bertizarana (2) ⚠️ | Bertizarana › Baztan-Bidasoa | 1 |
| Bois de Doneztebe / Santesteban (3) ⚠️ | Doneztebe / Santesteban › Baztan-Bidasoa | 1 |
| Bois de Donamaria (2) ⚠️ | Donamaria › Baztan-Bidasoa | 1 |
| Bois de Zubieta (2) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Bois de Zubieta (7) ⚠️ | Zubieta › Baztan-Bidasoa | 1 |
| Bois de Leitza (6) ⚠️ | Leitza › Larraun-Leitzaldea | 1 |
| Bois de Leitza (16) ⚠️ | Leitza › Larraun-Leitzaldea | 1 |
| Bois de Leitza (18) ⚠️ | Leitza › Larraun-Leitzaldea | 1 |
| Bois de Arce / Artzi (10) ⚠️ | Arce / Artzi › Prepirineo | 1 |
| Bois de Larraun (9) ⚠️ | Larraun › Larraun-Leitzaldea | 1 |
| Bois de Larraun (18) ⚠️ | Larraun › Larraun-Leitzaldea | 1 |
| Bois de Larraun (27) ⚠️ | Larraun › Larraun-Leitzaldea | 1 |
| Bois de Imotz (3) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Bois de Imotz (4) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Bois de Imotz (10) ⚠️ | Imotz › Larraun-Leitzaldea | 1 |
| Bois de Basaburua (7) ⚠️ | Basaburua › Larraun-Leitzaldea | 1 |
| Bois de Basaburua (11) ⚠️ | Basaburua › Larraun-Leitzaldea | 1 |
| Bois de Ultzama (18) ⚠️ | Ultzama › Comarca de Pamplona | 1 |
| Forêt de Lantz ⚠️ | Lantz › Comarca de Pamplona | 1 |
| Forêt de Ultzama (12) ⚠️ | Ultzama › Comarca de Pamplona | 1 |
| Bois de Allín / Allin (3) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Bois de Allín / Allin (9) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Bois de Metauten (4) ⚠️ | Metauten › Tierra Estella | 1 |
| Bois de Metauten (7) ⚠️ | Metauten › Tierra Estella | 1 |
| Bois de Allín / Allin (10) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Bois de Cabredo (3) ⚠️ | Cabredo › Tierra Estella | 1 |
| Bois de Nazar ⚠️ | Nazar › Tierra Estella | 1 |
| Bois de Nazar (2) ⚠️ | Nazar › Tierra Estella | 1 |
| Bois de Nazar (3) ⚠️ | Nazar › Tierra Estella | 1 |
| Bois de Mendaza ⚠️ | Mendaza › Tierra Estella | 1 |
| Bois de Mendaza (4) ⚠️ | Mendaza › Tierra Estella | 1 |
| Bois de Villamayor de Monjardín (2) ⚠️ | Villamayor de Monjardín › Tierra Estella | 1 |
| Bois de Legaria ⚠️ | Legaria › Tierra Estella | 1 |
| Bois de Abáigar (4) ⚠️ | Abáigar › Tierra Estella | 1 |
| Bois de Legaria (3) ⚠️ | Legaria › Tierra Estella | 1 |
| Bois de Mendaza (6) ⚠️ | Mendaza › Tierra Estella | 1 |
| Bois de Ancín / Antzin (7) ⚠️ | Ancín / Antzin › Tierra Estella | 1 |
| Bois de Ancín / Antzin (8) ⚠️ | Ancín / Antzin › Tierra Estella | 1 |
| Bois de Murieta ⚠️ | Murieta › Tierra Estella | 1 |
| Bois de Murieta (2) ⚠️ | Murieta › Tierra Estella | 1 |
| Bois de Ayegui / Aiegi (2) ⚠️ | Ayegui / Aiegi › Tierra Estella | 1 |
| Bois de Igúzquiza (5) ⚠️ | Igúzquiza › Tierra Estella | 1 |
| Bois de Igúzquiza (7) ⚠️ | Igúzquiza › Tierra Estella | 1 |
| Bois de Villamayor de Monjardín (4) ⚠️ | Villamayor de Monjardín › Tierra Estella | 1 |
| Bois de Igúzquiza (11) ⚠️ | Igúzquiza › Tierra Estella | 1 |
| Bois de Espronceda (6) ⚠️ | Espronceda › Tierra Estella | 1 |
| Bois de Aguilar de Codés (6) ⚠️ | Aguilar de Codés › Tierra Estella | 1 |
| Bois de El Busto (2) ⚠️ | El Busto › Tierra Estella | 1 |
| Bois de El Busto (3) ⚠️ | El Busto › Tierra Estella | 1 |
| Bois de Piedramillera (2) ⚠️ | Piedramillera › Tierra Estella | 1 |
| Bois de Piedramillera (3) ⚠️ | Los Arcos › Tierra Estella | 1 |
| Bois de Piedramillera (4) ⚠️ | Piedramillera › Tierra Estella | 1 |
| Bois de Sansol (4) ⚠️ | Sansol › Tierra Estella | 1 |
| Parc de Pamplona / Iruña (84) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Bois de Bargota (4) ⚠️ | Bargota › Tierra Estella | 1 |
| Bois de Bargota (5) ⚠️ | Bargota › Tierra Estella | 1 |
| Bois de Viana (12) ⚠️ | Viana › Tierra Estella | 1 |
| Bois de Aras (19) ⚠️ | Aras › Tierra Estella | 1 |
| Bois de Mendigorria (6) ⚠️ | Mendigorria › Valdizarbe-Novenera | 1 |
| Bois de Mendigorria (9) ⚠️ | Mendigorria › Valdizarbe-Novenera | 1 |
| Bois de Villatuerta (8) ⚠️ | Villatuerta › Tierra Estella | 1 |
| Bois de Oteiza (6) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (11) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (15) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (17) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (18) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (25) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (30) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Aberin (6) ⚠️ | Aberin › Tierra Estella | 1 |
| Bois de Oteiza (36) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (41) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (47) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (48) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Lerín (6) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Lerín (7) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Oteiza (55) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (58) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (59) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (68) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (70) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Larraga (23) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Bois de Larraga (25) ⚠️ | Larraga › Valdizarbe-Novenera | 1 |
| Bois de Lumbier (7) ⚠️ | Lumbier › Comarca de Sangüesa | 1 |
| Bois de Miranda de Arga (37) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Miranda de Arga (38) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Funes (11) ⚠️ | Funes › Ribera Alta | 1 |
| Bois de Andosilla ⚠️ | Andosilla › Tierra Estella | 1 |
| Bois de Peralta / Azkoien (6) ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Bois de Peralta / Azkoien (7) ⚠️ | Peralta / Azkoien › Ribera Alta | 1 |
| Bois de Lerín (18) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Lerín (19) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Lerín (20) ⚠️ | Lerín › Tierra Estella | 1 |
| Bois de Los Arcos (2) ⚠️ | Los Arcos › Tierra Estella | 1 |
| Bois de Lazagurría (2) ⚠️ | Lazagurría › Tierra Estella | 1 |
| Bois de Lazagurría (4) ⚠️ | Lazagurría › Tierra Estella | 1 |
| Bois de Torres del Río (6) ⚠️ | Torres del Río › Tierra Estella | 1 |
| Bois de Sartaguda (3) ⚠️ | Sartaguda › Tierra Estella | 1 |
| Bois de Lodosa (2) ⚠️ | Lodosa › Tierra Estella | 1 |
| Bois de Mendavia (18) ⚠️ | Mendavia › Tierra Estella | 1 |
| Bois de Lazagurría (11) ⚠️ | Lazagurría › Tierra Estella | 1 |
| Bois de Mendavia (20) ⚠️ | Mendavia › Tierra Estella | 1 |
| Bois de Mendavia (23) ⚠️ | Mendavia › Tierra Estella | 1 |
| Bois de Mendavia (25) ⚠️ | Mendavia › Tierra Estella | 1 |
| Forêt de Bera (70) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Bera (72) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (78) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Bera (79) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (81) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Navascués / Nabaskoze (18) ⚠️ | Navascués / Nabaskoze › Pirineo | 1 |
| Forêt de Larraun (18) ⚠️ | Larraun › Larraun-Leitzaldea | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (39) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Forêt de Cendea de Olza / Oltza Zendea (40) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Piscina Fluvial Otsagabia ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Bois de Miranda de Arga (41) ⚠️ | Miranda de Arga › Valdizarbe-Novenera | 1 |
| Bois de Sesma ⚠️ | Sesma › Tierra Estella | 1 |
| Bois de Sesma (6) ⚠️ | Sesma › Tierra Estella | 1 |
| Bois de Sesma (14) ⚠️ | Sesma › Tierra Estella | 1 |
| Bois de Sesma (25) ⚠️ | Sesma › Tierra Estella | 1 |
| Bois de Sesma (28) ⚠️ | Sesma › Tierra Estella | 1 |
| Bois de Dicastillo (6) ⚠️ | Dicastillo › Tierra Estella | 1 |
| Bois de Isaba / Izaba (7) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Parc de Etxauri ⚠️ | Etxauri › Comarca de Pamplona | 1 |
| Plaza San Roque ⚠️ | Muruzábal › Valdizarbe-Novenera | 1 |
| Forêt de Muruzábal (2) ⚠️ | Muruzábal › Valdizarbe-Novenera | 1 |
| Forêt de Igantzi (37) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Morentin ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (2) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (12) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (14) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (15) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Dicastillo (6) ⚠️ | Dicastillo › Tierra Estella | 1 |
| Forêt de Dicastillo (7) ⚠️ | Dicastillo › Tierra Estella | 1 |
| Forêt de Jaurrieta (5) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Jaurrieta (7) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Jaurrieta (14) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Jaurrieta (15) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Abaurrepea / Abaurrea Baja (5) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 1 |
| Forêt de Abaurregaina / Abaurrea Alta (3) ⚠️ | Abaurrepea / Abaurrea Baja › Pirineo | 1 |
| Forêt de Abaurregaina / Abaurrea Alta (7) ⚠️ | Abaurregaina / Abaurrea Alta › Pirineo | 1 |
| Forêt de Morentin (21) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (22) ⚠️ | Aberin › Tierra Estella | 1 |
| Forêt de Morentin (24) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Morentin (26) ⚠️ | Morentin › Tierra Estella | 1 |
| Forêt de Luzaide / Valcarlos (40) ⚠️ | Luzaide / Valcarlos › Pirineo | 1 |
| Forêt de Urraúl Bajo (15) ⚠️ | Urraúl Bajo › Prepirineo | 1 |
| Parc de Ancín / Antzin ⚠️ | Ancín / Antzin › Tierra Estella | 1 |
| Forêt de Isaba / Izaba (100) ⚠️ | Isaba / Izaba › Pirineo | 1 |
| Forêt de Urzainqui / Urzainki (8) ⚠️ | Urzainqui / Urzainki › Pirineo | 1 |
| Forêt de Urzainqui / Urzainki (9) ⚠️ | Urzainqui / Urzainki › Pirineo | 1 |
| Forêt de Izalzu / Itzaltzu (3) ⚠️ | Izalzu / Itzaltzu › Pirineo | 1 |
| Forêt de Ezcároz / Ezkaroze (2) ⚠️ | Ochagavía / Otsagabia › Pirineo | 1 |
| Forêt de Jaurrieta (19) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Ezcároz / Ezkaroze (7) ⚠️ | Ezcároz / Ezkaroze › Pirineo | 1 |
| Forêt de Jaurrieta (22) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Jaurrieta (23) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Jaurrieta (26) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Oronz / Orontze (2) ⚠️ | Oronz / Orontze › Pirineo | 1 |
| Forêt de Jaurrieta (36) ⚠️ | Jaurrieta › Pirineo | 1 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu (5) ⚠️ | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 1 |
| Forêt de Esparza de Salazar / Espartza Zaraitzu (6) ⚠️ | Esparza de Salazar / Espartza Zaraitzu › Pirineo | 1 |
| Forêt de Sarriés / Sartze ⚠️ | Sarriés / Sartze › Pirineo | 1 |
| Forêt de Oroz-Betelu / Orotz-Betelu (2) ⚠️ | Oroz-Betelu / Orotz-Betelu › Prepirineo | 1 |
| Forêt de Arce / Artzi (22) ⚠️ | Arce / Artzi › Prepirineo | 1 |
| Forêt de Urraúl Alto (20) ⚠️ | Urraúl Alto › Prepirineo | 1 |
| Bois de Eslava (2) ⚠️ | Eslava › Comarca de Sangüesa | 1 |
| Forêt de Fitero (19) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Mendavia (15) ⚠️ | Mendavia › Tierra Estella | 1 |
| Forêt de Fitero (25) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Milagro (17) ⚠️ | Milagro › Ribera Alta | 1 |
| Forêt de Valle de Yerri / Deierri (14) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Forêt de Valle de Yerri / Deierri (15) ⚠️ | Valle de Yerri / Deierri › Tierra Estella | 1 |
| Forêt de Fitero (28) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Marcilla (7) ⚠️ | Marcilla › Ribera Alta | 1 |
| Forêt de Marcilla (8) ⚠️ | Marcilla › Ribera Alta | 1 |
| Forêt de Fitero (30) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (31) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (34) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (40) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Funes (24) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Villafranca (14) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Villafranca (17) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Aranguren (18) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Villafranca (21) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Villafranca (24) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Villafranca (25) ⚠️ | Villafranca › Ribera Alta | 1 |
| Forêt de Cadreita ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Cadreita (5) ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Cadreita (8) ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Cadreita (9) ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Cadreita (10) ⚠️ | Cadreita › Ribera Alta | 1 |
| Parc de Estella-Lizarra (6) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Forêt de Cadreita (11) ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Valtierra (20) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Cadreita (15) ⚠️ | Cadreita › Ribera Alta | 1 |
| Forêt de Valtierra (22) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (25) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (30) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (39) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (40) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (43) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Valtierra (48) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Arguedas (28) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (29) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (35) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (42) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (47) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (48) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (49) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Huarte / Uharte (11) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Parc de Huarte / Uharte (10) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Forêt de Arguedas (51) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (52) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (53) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Arguedas (59) ⚠️ | Arguedas › Ribera | 1 |
| Parc de Pamplona / Iruña (94) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Plaza Luis Morondo ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 1 |
| Forêt de Puente la Reina / Gares (10) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 1 |
| Forêt de Puente la Reina / Gares (13) ⚠️ | Puente la Reina / Gares › Valdizarbe-Novenera | 1 |
| Forêt de Obanos (3) ⚠️ | Obanos › Valdizarbe-Novenera | 1 |
| Parque Elizapea ⚠️ | Obanos › Valdizarbe-Novenera | 1 |
| Parc de Enériz / Eneritz ⚠️ | Enériz / Eneritz › Valdizarbe-Novenera | 1 |
| Forêt de Puente la Reina / Gares (14) ⚠️ | Obanos › Valdizarbe-Novenera | 1 |
| Forêt de Úcar (6) ⚠️ | Úcar › Valdizarbe-Novenera | 1 |
| Forêt de Tudela (42) ⚠️ | Tudela › Ribera | 1 |
| Parc de Tiebas-Muruarte de Reta ⚠️ | Tiebas-Muruarte de Reta › Comarca de Pamplona | 1 |
| Parque Hoguera de San Juan ⚠️ | Tudela › Ribera | 1 |
| Forêt de Castejón (3) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Castejón (6) ⚠️ | Castejón › Ribera | 1 |
| Bois de Corella (2) ⚠️ | Corella › Ribera | 1 |
| Parc de Galar (8) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Bardenas Reales (36) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Arguedas (61) ⚠️ | Arguedas › Ribera | 1 |
| Forêt de Castejón (9) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Valtierra (50) ⚠️ | Valtierra › Ribera | 1 |
| Forêt de Castejón (11) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Castejón (13) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Castejón (14) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Castejón (17) ⚠️ | Castejón › Ribera | 1 |
| Forêt de Tudela (45) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (47) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (57) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (63) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (65) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (70) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (72) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (76) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (77) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (78) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (84) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (88) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (93) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (99) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (102) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (104) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (105) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (106) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (112) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Cabanillas (3) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (118) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (119) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (121) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Fontellas (2) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (3) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (5) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (6) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (7) ⚠️ | Fontellas › Ribera | 1 |
| Fuente del Olmo ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Tudela (124) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Fontellas (10) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (14) ⚠️ | Fontellas › Ribera | 1 |
| Parc de Valle de Egüés / Eguesibar (45) ⚠️ | Valle de Egüés / Eguesibar › Comarca de Pamplona | 1 |
| Parc de Berriozar (6) ⚠️ | Berriozar › Comarca de Pamplona | 1 |
| Forêt de Orkoien (6) ⚠️ | Orkoien › Comarca de Pamplona | 1 |
| Parc de Iza / Itza (9) ⚠️ | Iza / Itza › Comarca de Pamplona | 1 |
| Forêt de Tudela (127) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (131) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Cabanillas (7) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Tudela (133) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (135) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (137) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (138) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (142) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (143) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (144) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (146) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (147) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (148) ⚠️ | Bardenas Reales › Ribera | 1 |
| Forêt de Tudela (150) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (153) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (154) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (160) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Tudela (161) ⚠️ | Tudela › Ribera | 1 |
| Bois de Galar ⚠️ | Galar › Comarca de Pamplona | 1 |
| Forêt de Cabanillas (8) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (9) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (15) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (19) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Olite / Erriberri (12) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Cabanillas (25) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (27) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (33) ⚠️ | Cabanillas › Ribera | 1 |
| Forêt de Cabanillas (40) ⚠️ | Cabanillas › Ribera | 1 |
| Bois de Orbaizeta (2) ⚠️ | Orbaizeta › Pirineo | 1 |
| Douglass basoa ⚠️ | Urdiain › Sakana | 1 |
| Bois de Tudela (2) ⚠️ | Tudela › Ribera | 1 |
| Forêt de Corella (7) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (10) ⚠️ | Corella › Ribera | 1 |
| Bois de Estella-Lizarra (7) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Parc de Tudela (11) ⚠️ | Tudela › Ribera | 1 |
| Parc de Etxarri Aranatz ⚠️ | Etxarri Aranatz › Sakana | 1 |
| Forêt de Valle de Elorz / Elortzibar (40) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Parc de Valle de Elorz / Elortzibar (17) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Parc de Valle de Elorz / Elortzibar (21) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Valle de Elorz / Elortzibar (42) ⚠️ | Valle de Elorz / Elortzibar › Comarca de Pamplona | 1 |
| Forêt de Galar (63) ⚠️ | Galar › Comarca de Pamplona | 1 |
| Bosquecillo de Eultza ⚠️ | Barañáin / Barañain › Comarca de Pamplona | 1 |
| Parque del Urederra ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Forêt de Allín / Allin (3) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Forêt de Allín / Allin (7) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Forêt de Allín / Allin (8) ⚠️ | Allín / Allin › Tierra Estella | 1 |
| Parc de Estella-Lizarra (9) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Bois de Estella-Lizarra (8) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Bois de Estella-Lizarra (12) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Parc de Estella-Lizarra (14) ⚠️ | Estella-Lizarra › Tierra Estella | 1 |
| Forêt de Fontellas (16) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (17) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (20) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Fontellas (23) ⚠️ | Fontellas › Ribera | 1 |
| Forêt de Ablitas (4) ⚠️ | Ablitas › Ribera | 1 |
| Forêt de Corella (12) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (19) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (24) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (26) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (27) ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (28) ⚠️ | Corella › Ribera | 1 |
| Parque de la Estanquilla ⚠️ | Corella › Ribera | 1 |
| Forêt de Corella (36) ⚠️ | Corella › Ribera | 1 |
| Forêt de Aranguren (20) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Aranguren (21) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Forêt de Huarte / Uharte (13) ⚠️ | Huarte / Uharte › Comarca de Pamplona | 1 |
| Bois de Oteiza (72) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Oteiza (73) ⚠️ | Oteiza › Tierra Estella | 1 |
| Bois de Cendea de Olza / Oltza Zendea (7) ⚠️ | Cendea de Olza / Oltza Zendea › Comarca de Pamplona | 1 |
| Bois de Cizur (4) ⚠️ | Cizur › Comarca de Pamplona | 1 |
| Forêt de Pamplona / Iruña (56) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Tafalla (27) ⚠️ | Tafalla › Zona Media | 1 |
| Forêt de Tafalla (28) ⚠️ | Tafalla › Zona Media | 1 |
| Forêt de Olite / Erriberri (15) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Corella (39) ⚠️ | Corella › Ribera | 1 |
| Forêt de Olite / Erriberri (28) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Olite / Erriberri (29) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Los Arcos (3) ⚠️ | Los Arcos › Tierra Estella | 1 |
| Forêt de Los Arcos (4) ⚠️ | Los Arcos › Tierra Estella | 1 |
| Forêt de Orísoain ⚠️ | Orísoain › Zona Media | 1 |
| Forêt de Olite / Erriberri (42) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Olite / Erriberri (43) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Forêt de Olite / Erriberri (44) ⚠️ | Olite / Erriberri › Zona Media | 1 |
| Parc de Barásoain (2) ⚠️ | Barásoain › Zona Media | 1 |
| Parc de Garínoain ⚠️ | Garínoain › Zona Media | 1 |
| Forêt de Belascoáin (14) ⚠️ | Belascoáin › Comarca de Pamplona | 1 |
| Forêt de Fitero (48) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (55) ⚠️ | Fitero › Ribera | 1 |
| Forêt de Fitero (56) ⚠️ | Fitero › Ribera | 1 |
| Cantolagua ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Forêt de Pamplona / Iruña (60) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (96) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Fitero (62) ⚠️ | Fitero › Ribera | 1 |
| Parc de Sangüesa / Zangoza (17) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |
| Parc de Corella (4) ⚠️ | Corella › Ribera | 1 |
| Parque de los Enamorados ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Leitza (16) ⚠️ | Leitza › Larraun-Leitzaldea | 1 |
| Parc de Sunbilla (2) ⚠️ | Sunbilla › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (93) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Lesaka (101) ⚠️ | Lesaka › Baztan-Bidasoa | 1 |
| Forêt de Bera (99) ⚠️ | Bera › Baztan-Bidasoa | 1 |
| Forêt de Igantzi (49) ⚠️ | Igantzi › Baztan-Bidasoa | 1 |
| Forêt de Bertizarana (31) ⚠️ | Bertizarana › Baztan-Bidasoa | 1 |
| Parc de Pamplona / Iruña (97) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parque Kosterapea ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Eratsun (26) ⚠️ | Eratsun › Baztan-Bidasoa | 1 |
| Forêt de Goizueta (131) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (134) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Forêt de Goizueta (138) ⚠️ | Goizueta › Larraun-Leitzaldea | 1 |
| Bois de Améscoa Baja (5) ⚠️ | Améscoa Baja › Tierra Estella | 1 |
| Bois de Améscoa Baja (6) ⚠️ | Améscoa Baja › Tierra Estella | 1 |
| Biurdana ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Mendebaldeako hiri-basoa ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Parc de Ezcabarte (4) ⚠️ | Ezcabarte › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (100) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Aranguren (24) ⚠️ | Aranguren › Comarca de Pamplona | 1 |
| Parc de Pamplona / Iruña (102) ⚠️ | Pamplona / Iruña › Comarca de Pamplona | 1 |
| Forêt de Sangüesa / Zangoza (114) ⚠️ | Sangüesa / Zangoza › Comarca de Sangüesa | 1 |

2 796 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 6694 parc(s) hors de la fenêtre 10–125 cellules (6477 trop petit(s), 217 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 1 308 |
| airport | 100 |
| prison | 7 |
| **Total déclaré** | **1 415** |
| dont dans une zone de ce territoire | 1 409 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Bardenas Reales | 1 297 |
| Galar | 39 |
| Ablitas | 27 |
| Valle de Elorz / Elortzibar | 23 |
| Tudela | 7 |
| Pamplona / Iruña | 7 |
| Lumbier | 4 |
| Berriozar | 4 |
| Berrioplano / Berriobeiti | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
