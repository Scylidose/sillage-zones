# Alava

Pack `es-alava` · version 1.1.0 · grille 200 m · Espagne › Pays basque

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 140 012 |
| dont restreintes (aéroport, militaire, prison) | 747 |
| dont sans chemin (aucune voie à moins de 60 m) | 11 438 |
| dont en forêt, sans chemin non plus | 17 664 |
| dont traversées par un cours d'eau, sans chemin non plus | 1 626 |
| Cellules retirées par le masque d'eau | 1 362 |
| Villes | 56 |
| Arrondissements et quartiers | 0 |
| Îles | 7 |
| Parcs | 10 284 |
| Repères pratiques | 3 237 |
| Lignes de transport en commun | 220 |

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
| Cuadrilla de Ayala | 15 575 | somme de 5 villes |
| Cuadrilla de Añana | 32 387 | somme de 10 villes |
| Cuadrilla de Vitoria | 13 741 | somme de 2 villes |
| Estribaciones del Gorbea | 20 863 | somme de 6 villes |
| Llanada Alavesa | 18 194 | somme de 8 villes |
| Montaña Alavesa | 24 786 | somme de 10 villes |
| Rioja Alavesa | 14 469 | somme de 15 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (56)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Vitoria-Gasteiz | 12 852 | 46 | 12 806 | 461 | **12 345** | 643 (5 %) | 2104 |
| Valdegovía / Gaubea | 11 105 | 13 | 11 092 | 0 | **11 092** | 831 (7 %) | 127 |
| Ayala / Aiara | 6 615 | 13 | 6 602 | 0 | **6 602** | 690 (10 %) | 59 |
| Bernedo | 6 071 | 5 | 6 066 | 260 | **5 806** | 398 (7 %) | 218 |
| Zuia | 5 727 | 2 | 5 725 | 0 | **5 725** | 279 (5 %) | 562 |
| Arraia-Maeztu | 5 701 | 11 | 5 690 | 0 | **5 690** | 268 (5 %) | 402 |
| Erriberagoitia / Ribera Alta | 5 592 | 2 | 5 590 | 0 | **5 590** | 639 (11 %) | 170 |
| Zigoitia | 4 782 | 8 | 4 774 | 0 | **4 774** | 312 (7 %) | 1416 |
| Amurrio | 4 514 | 1 | 4 513 | 0 | **4 513** | 274 (6 %) | 67 |
| Barrundia | 4 545 | 91 | 4 454 | 0 | **4 454** | 376 (8 %) | 379 |
| Campezo / Kanpezu | 3 965 | 1 | 3 964 | 0 | **3 964** | 217 (5 %) | 247 |
| San Millán / Donemiliaga | 3 953 | 3 | 3 950 | 0 | **3 950** | 333 (8 %) | 245 |
| Kuartango | 3 919 | 2 | 3 917 | 0 | **3 917** | 400 (10 %) | 58 |
| Laguardia | 3 759 | 54 | 3 705 | 0 | **3 705** | 826 (22 %) | 204 |
| Aramaio | 3 433 | 23 | 3 410 | 0 | **3 410** | 73 (2 %) | 129 |
| Lantarón | 3 145 | 44 | 3 101 | 0 | **3 101** | 575 (19 %) | 78 |
| Asparrena | 3 031 | 0 | 3 031 | 0 | **3 031** | 169 (6 %) | 173 |
| Peñacerrada-Urizaharra | 2 863 | 3 | 2 860 | 0 | **2 860** | 151 (5 %) | 88 |
| Urkabustaiz | 2 841 | 1 | 2 840 | 0 | **2 840** | 189 (7 %) | 91 |
| Iruña Oka / Iruña de Oca | 2 456 | 17 | 2 439 | 26 | **2 413** | 106 (4 %) | 240 |
| Arratzua-Ubarrundia | 2 678 | 395 | 2 283 | 0 | **2 283** | 168 (7 %) | 618 |
| Iruraiz-Gauna | 2 226 | 12 | 2 214 | 0 | **2 214** | 121 (5 %) | 121 |
| Lagrán | 2 093 | 3 | 2 090 | 0 | **2 090** | 76 (4 %) | 28 |
| Oyón-Oion | 2 075 | 0 | 2 075 | 0 | **2 075** | 414 (20 %) | 41 |
| Legutio | 2 154 | 323 | 1 831 | 0 | **1 831** | 96 (5 %) | 320 |
| Zambrana | 1 832 | 9 | 1 823 | 0 | **1 823** | 116 (6 %) | 188 |
| Harana / Valle de Arana | 1 814 | 2 | 1 812 | 0 | **1 812** | 73 (4 %) | 65 |
| Agurain / Salvatierra | 1 759 | 1 | 1 758 | 0 | **1 758** | 165 (9 %) | 95 |
| Laudio / Llodio | 1 758 | 3 | 1 755 | 0 | **1 755** | 92 (5 %) | 60 |
| Labastida / Bastida | 1 770 | 20 | 1 750 | 0 | **1 750** | 132 (8 %) | 106 |
| Berantevilla | 1 665 | 5 | 1 660 | 0 | **1 660** | 243 (15 %) | 317 |
| Entziako partzuergoa | 1 527 | 1 | 1 526 | 0 | **1 526** | 48 (3 %) | 59 |
| Okondo | 1 427 | 0 | 1 427 | 0 | **1 427** | 50 (4 %) | 33 |
| Elburgo / Burgelu | 1 480 | 179 | 1 301 | 0 | **1 301** | 105 (8 %) | 168 |
| Artziniega | 1 278 | 0 | 1 278 | 0 | **1 278** | 80 (6 %) | 44 |
| Ribera Baja / Erriberabeitia | 1 172 | 3 | 1 169 | 0 | **1 169** | 136 (12 %) | 280 |
| Lanciego / Lantziego | 1 125 | 6 | 1 119 | 0 | **1 119** | 242 (22 %) | 1 |
| Añana | 1 005 | 6 | 999 | 0 | **999** | 68 (7 %) | 32 |
| Comunidad de la Sierra Brava de Badaya / Badaiako Mendilerroko Erkidegoa | 936 | 1 | 935 | 0 | **935** |  |  |
| Alegría-Dulantzi | 925 | 2 | 923 | 0 | **923** | 63 (7 %) | 83 |
| Yécora / Iekora | 863 | 2 | 861 | 0 | **861** | 191 (22 %) | 2 |
| Elvillar / Bilar | 803 | 0 | 803 | 0 | **803** | 172 (21 %) | 27 |
| Elciego | 755 | 14 | 741 | 0 | **741** | 123 (17 %) | 6 |
| Armiñón | 605 | 8 | 597 | 0 | **597** | 63 (11 %) | 164 |
| Kripan | 572 | 0 | 572 | 0 | **572** | 50 (9 %) | 5 |
| Zalduondo | 563 | 0 | 563 | 0 | **563** | 43 (8 %) | 24 |
| Samaniego | 499 | 0 | 499 | 0 | **499** | 49 (10 %) | 11 |
| Iturrietako partzuergoa | 494 | 0 | 494 | 0 | **494** | 32 (6 %) | 73 |
| Leza | 444 | 0 | 444 | 0 | **444** | 66 (15 %) | 62 |
| Baños de Ebro / Mañueta | 437 | 18 | 419 | 0 | **419** | 94 (22 %) | 1 |
| Navaridas | 417 | 0 | 417 | 0 | **417** | 50 (12 %) | 10 |
| Moreda de Álava / Moreda Araba | 403 | 0 | 403 | 0 | **403** | 94 (23 %) | 33 |
| Villabuena de Álava / Eskuernaga | 394 | 0 | 394 | 0 | **394** | 51 (13 %) | 11 |
| Lapuebla de Labarca | 276 | 9 | 267 | 0 | **267** | 35 (13 %) | 5 |
| Gipuzkoarro-Nazazarrako partzuergoa | 165 | 0 | 165 | 0 | **165** | 48 (29 %) | 32 |
| Atxuriko partzuergoa | 119 | 0 | 119 | 0 | **119** | 41 (34 %) | 63 |

## Parcs (10284)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Bernedo (208) ⚠️ | Bernedo › Montaña Alavesa | 5 756 |
| Forêt de Ayala / Aiara (33) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 4 195 |
| Forêt de Entziako partzuergoa (57) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 3 403 |
| Forêt de Peñacerrada-Urizaharra (84) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 3 362 |
| Forêt de Iruña Oka / Iruña de Oca (231) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Vitoria | 2 866 |
| Forêt de Zuia (557) ⚠️ | Zuia › Estribaciones del Gorbea | 2 705 |
| Forêt de Vitoria-Gasteiz (1856) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 383 |
| Forêt de San Millán / Donemiliaga (237) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 955 |
| Forêt de Asparrena (166) ⚠️ | Asparrena › Llanada Alavesa | 1 695 |
| Forêt de Campezo / Kanpezu (243) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 579 |
| Forêt de Valdegovía / Gaubea (57) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 375 |
| Bois de Ayala / Aiara (9) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 241 |
| Forêt de Valdegovía / Gaubea (56) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 209 |
| Forêt de Erriberagoitia / Ribera Alta (3) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 949 |
| Forêt de Vitoria-Gasteiz (1855) ⚠️ | Vitoria-Gasteiz › Estribaciones del Gorbea | 904 |
| Forêt de Campezo / Kanpezu (244) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 840 |
| Forêt de Aramaio (110) ⚠️ | Aramaio › Estribaciones del Gorbea | 801 |
| Forêt de Aramaio (125) ⚠️ | Aramaio › Estribaciones del Gorbea | 721 |
| Forêt de Zuia (552) ⚠️ | Zuia › Estribaciones del Gorbea | 678 |
| Forêt de Barrundia (373) ⚠️ | Barrundia › Llanada Alavesa | 673 |
| Forêt de Zuia (545) ⚠️ | Zuia › Estribaciones del Gorbea | 611 |
| Forêt de Zambrana (130) ⚠️ | Zambrana › Cuadrilla de Añana | 564 |
| Forêt de Zigoitia (1370) ⚠️ | Zigoitia › Estribaciones del Gorbea | 545 |
| Forêt de Aramaio (126) ⚠️ | Aramaio › Estribaciones del Gorbea | 489 |
| Forêt de Erriberagoitia / Ribera Alta (148) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 475 |
| Forêt de Barrundia (379) ⚠️ | Barrundia › Llanada Alavesa | 396 |
| Forêt de Aramaio (108) ⚠️ | Aramaio › Estribaciones del Gorbea | 390 |
| Forêt de Lantarón (2) ⚠️ | Lantarón › Cuadrilla de Añana | 358 |
| Forêt de Zigoitia (1378) ⚠️ | Zigoitia › Estribaciones del Gorbea | 318 |
| Forêt de Valdegovía / Gaubea (73) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 308 |
| Forêt de Valdegovía / Gaubea (55) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 296 |
| Forêt de Valdegovía / Gaubea (6) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 284 |
| Forêt de Amurrio (44) ⚠️ | Amurrio › Cuadrilla de Ayala | 281 |
| Forêt de Valdegovía / Gaubea (7) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 272 |
| Forêt de Valdegovía / Gaubea (59) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 256 |
| Forêt de Erriberagoitia / Ribera Alta (4) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 249 |
| Forêt de Añana (2) ⚠️ | Añana › Cuadrilla de Añana | 248 |
| Forêt de Zuia (553) ⚠️ | Zuia › Estribaciones del Gorbea | 236 |
| Forêt de Ayala / Aiara (5) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 225 |
| Bois de Amurrio ⚠️ | Amurrio › Cuadrilla de Ayala | 223 |
| Forêt de Ayala / Aiara (6) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 211 |
| Bois de Valdegovía / Gaubea (16) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 211 |
| Forêt de Kuartango (11) ⚠️ | Kuartango › Cuadrilla de Añana | 209 |
| Forêt de Zuia (556) ⚠️ | Zuia › Estribaciones del Gorbea | 209 |
| Forêt de Peñacerrada-Urizaharra (87) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 204 |
| Forêt de Zigoitia (1391) ⚠️ | Zigoitia › Estribaciones del Gorbea | 189 |
| Forêt de Valdegovía / Gaubea (16) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 184 |
| Forêt de Valdegovía / Gaubea (54) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 184 |
| Forêt de Valdegovía / Gaubea (71) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 181 |
| Forêt de Barrundia (380) ⚠️ | Barrundia › Llanada Alavesa | 175 |
| Forêt de Legutio (313) ⚠️ | Legutio › Estribaciones del Gorbea | 175 |
| Forêt de Zuia (554) ⚠️ | Zuia › Estribaciones del Gorbea | 175 |
| Forêt de Valdegovía / Gaubea (65) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 171 |
| Forêt de Legutio ⚠️ | Legutio › Estribaciones del Gorbea | 170 |
| Forêt de Kuartango (10) ⚠️ | Kuartango › Cuadrilla de Añana | 170 |
| Forêt de Valdegovía / Gaubea (61) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 169 |
| Forêt de Zuia (540) ⚠️ | Zuia › Estribaciones del Gorbea | 160 |
| Forêt de Peñacerrada-Urizaharra (14) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 159 |
| Forêt de Arraia-Maeztu (396) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 157 |
| Forêt de Valdegovía / Gaubea (74) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 156 |
| Forêt de Kuartango (9) ⚠️ | Kuartango › Cuadrilla de Añana | 154 |
| Forêt de Kuartango (12) ⚠️ | Kuartango › Cuadrilla de Añana | 146 |
| Forêt de Erriberagoitia / Ribera Alta (149) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 144 |
| Forêt de Erriberagoitia / Ribera Alta (10) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 143 |
| Forêt de Zigoitia (1388) ⚠️ | Zigoitia › Estribaciones del Gorbea | 143 |
| Forêt de Laudio / Llodio (42) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 139 |
| Forêt de Zuia (362) ⚠️ | Zuia › Estribaciones del Gorbea | 135 |
| Forêt de Zigoitia (1385) ⚠️ | Zigoitia › Estribaciones del Gorbea | 134 |
| Forêt de Barrundia (327) ⚠️ | Barrundia › Llanada Alavesa | 133 |
| Forêt de Vitoria-Gasteiz (1892) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 133 |
| Forêt de Erriberagoitia / Ribera Alta (7) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 131 |
| Forêt de Artziniega (25) ⚠️ | Artziniega › Cuadrilla de Ayala | 130 |
| Forêt de Amurrio (47) ⚠️ | Amurrio › Cuadrilla de Ayala | 129 |
| Forêt de Arratzua-Ubarrundia (588) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 128 |
| Forêt de Valdegovía / Gaubea (75) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 126 |
| Forêt de Okondo (21) | Okondo › Cuadrilla de Ayala | 122 |
| Forêt de Arratzua-Ubarrundia (591) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 121 |
| Forêt de Erriberagoitia / Ribera Alta (2) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 116 |
| Forêt de Laudio / Llodio | Laudio / Llodio › Cuadrilla de Ayala | 110 |
| Forêt de Arratzua-Ubarrundia (594) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 108 |
| Forêt de Okondo (20) | Okondo › Cuadrilla de Ayala | 108 |
| Forêt de Vitoria-Gasteiz (1873) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 108 |
| Forêt de Amurrio (46) | Amurrio › Cuadrilla de Ayala | 107 |
| Forêt de Arraia-Maeztu (395) | Arraia-Maeztu › Montaña Alavesa | 103 |
| Forêt de Zigoitia (1386) | Zigoitia › Estribaciones del Gorbea | 102 |
| Forêt de Erriberagoitia / Ribera Alta (145) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 100 |
| Bois de Peñacerrada-Urizaharra | Peñacerrada-Urizaharra › Montaña Alavesa | 99 |
| Forêt de Aramaio (111) | Aramaio › Estribaciones del Gorbea | 99 |
| Forêt de Kuartango (16) | Kuartango › Cuadrilla de Añana | 98 |
| Forêt de Barrundia (370) | Barrundia › Llanada Alavesa | 97 |
| Forêt de Kuartango (13) | Kuartango › Cuadrilla de Añana | 96 |
| Forêt de Zigoitia (1389) | Zigoitia › Estribaciones del Gorbea | 93 |
| Forêt de Valdegovía / Gaubea (84) | Valdegovía / Gaubea › Cuadrilla de Añana | 93 |
| Forêt de Valdegovía / Gaubea (20) | Valdegovía / Gaubea › Cuadrilla de Añana | 90 |
| Salburuko parkea | Vitoria-Gasteiz › Cuadrilla de Vitoria | 89 |
| Forêt de Valdegovía / Gaubea (5) | Valdegovía / Gaubea › Cuadrilla de Añana | 86 |
| Forêt de Artziniega (24) | Artziniega › Cuadrilla de Ayala | 86 |
| Forêt de Zuia (560) | Zuia › Estribaciones del Gorbea | 86 |
| Forêt de Berantevilla (312) | Berantevilla › Cuadrilla de Añana | 84 |
| Forêt de Valdegovía / Gaubea (8) | Valdegovía / Gaubea › Cuadrilla de Añana | 81 |
| Forêt de Asparrena (104) | Asparrena › Llanada Alavesa | 81 |
| Forêt de Elburgo / Burgelu (166) | Elburgo / Burgelu › Llanada Alavesa | 80 |
| Forêt de Zigoitia (1394) | Zigoitia › Estribaciones del Gorbea | 80 |
| Forêt de Barrundia (383) | Barrundia › Llanada Alavesa | 79 |
| Forêt de Amurrio (3) | Amurrio › Cuadrilla de Ayala | 77 |
| Forêt de San Millán / Donemiliaga (5) | San Millán / Donemiliaga › Llanada Alavesa | 77 |
| Forêt de Valdegovía / Gaubea (62) | Valdegovía / Gaubea › Cuadrilla de Añana | 76 |
| Forêt de Ribera Baja / Erriberabeitia (271) | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 76 |
| Forêt de Asparrena (161) | Asparrena › Llanada Alavesa | 73 |
| Forêt de Arratzua-Ubarrundia (604) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 72 |
| Forêt de Valdegovía / Gaubea (64) | Valdegovía / Gaubea › Cuadrilla de Añana | 71 |
| Forêt de Arraia-Maeztu (397) | Arraia-Maeztu › Montaña Alavesa | 69 |
| Forêt de Amurrio (42) | Amurrio › Cuadrilla de Ayala | 69 |
| Forêt de Valdegovía / Gaubea (69) | Valdegovía / Gaubea › Cuadrilla de Añana | 69 |
| Forêt de Kuartango (5) | Kuartango › Cuadrilla de Añana | 67 |
| Forêt de Legutio (314) | Legutio › Estribaciones del Gorbea | 67 |
| Forêt de Arraia-Maeztu | Arraia-Maeztu › Montaña Alavesa | 66 |
| Forêt de Elburgo / Burgelu (163) | Elburgo / Burgelu › Llanada Alavesa | 66 |
| Forêt de Valdegovía / Gaubea (78) | Valdegovía / Gaubea › Cuadrilla de Añana | 64 |
| Garaioko parkea | Barrundia › Llanada Alavesa | 62 |
| Forêt de Zigoitia (1371) | Zigoitia › Estribaciones del Gorbea | 62 |
| Forêt de Arratzua-Ubarrundia (595) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 59 |
| Forêt de Okondo (23) | Okondo › Cuadrilla de Ayala | 57 |
| Bois de Kuartango (35) | Kuartango › Cuadrilla de Añana | 57 |
| Forêt de Legutio (308) | Legutio › Estribaciones del Gorbea | 56 |
| Forêt de Artziniega (22) | Artziniega › Cuadrilla de Ayala | 56 |
| Forêt de Alegría-Dulantzi (2) | Alegría-Dulantzi › Llanada Alavesa | 55 |
| Armentiako basoa | Vitoria-Gasteiz › Cuadrilla de Vitoria | 55 |
| Forêt de San Millán / Donemiliaga (236) | San Millán / Donemiliaga › Llanada Alavesa | 54 |
| Forêt de Erriberagoitia / Ribera Alta (146) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 54 |
| Forêt de Aramaio (120) | Aramaio › Estribaciones del Gorbea | 54 |
| Forêt de Iruña Oka / Iruña de Oca (234) | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 53 |
| Forêt de Zigoitia (1380) | Zigoitia › Estribaciones del Gorbea | 51 |
| Forêt de San Millán / Donemiliaga (4) | San Millán / Donemiliaga › Llanada Alavesa | 50 |
| Forêt de Erriberagoitia / Ribera Alta (9) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 50 |
| Forêt de Bernedo (3) | Bernedo › Montaña Alavesa | 49 |
| Forêt de Erriberagoitia / Ribera Alta (150) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 49 |
| Bois de Ayala / Aiara (15) | Ayala / Aiara › Cuadrilla de Ayala | 49 |
| Forêt de Ayala / Aiara | Ayala / Aiara › Cuadrilla de Ayala | 48 |
| Forêt de Kuartango (7) | Kuartango › Cuadrilla de Añana | 48 |
| Forêt de Barrundia (4) | Barrundia › Llanada Alavesa | 48 |
| Bois de Añana (2) | Añana › Cuadrilla de Añana | 48 |
| Forêt de Aramaio (113) | Aramaio › Estribaciones del Gorbea | 48 |
| Forêt de Okondo (27) | Okondo › Cuadrilla de Ayala | 48 |
| Forêt de Valdegovía / Gaubea (76) | Valdegovía / Gaubea › Cuadrilla de Añana | 48 |
| Forêt de Valdegovía / Gaubea (15) | Valdegovía / Gaubea › Cuadrilla de Añana | 47 |
| Forêt de Zuia (541) | Zuia › Estribaciones del Gorbea | 47 |
| Forêt de Kuartango (8) | Kuartango › Cuadrilla de Añana | 45 |
| Forêt de Peñacerrada-Urizaharra (10) | Peñacerrada-Urizaharra › Montaña Alavesa | 45 |
| Forêt de Zambrana (131) | Zambrana › Cuadrilla de Añana | 45 |
| Forêt de Lagrán (2) | Lagrán › Montaña Alavesa | 44 |
| Forêt de Valdegovía / Gaubea (12) | Valdegovía / Gaubea › Cuadrilla de Añana | 44 |
| Forêt de Campezo / Kanpezu | Campezo / Kanpezu › Montaña Alavesa | 44 |
| Bois de Harana / Valle de Arana | Harana / Valle de Arana › Montaña Alavesa | 43 |
| Forêt de Asparrena (160) | Asparrena › Llanada Alavesa | 43 |
| Forêt de Ayala / Aiara (38) | Ayala / Aiara › Cuadrilla de Ayala | 43 |
| Forêt de Zuia (550) | Zuia › Estribaciones del Gorbea | 42 |
| Forêt de Aramaio (122) | Aramaio › Estribaciones del Gorbea | 42 |
| Forêt de Zigoitia (1390) | Zigoitia › Estribaciones del Gorbea | 42 |
| Forêt de Legutio (316) | Legutio › Estribaciones del Gorbea | 42 |
| Forêt de Urkabustaiz | Urkabustaiz › Estribaciones del Gorbea | 40 |
| Forêt de Erriberagoitia / Ribera Alta (151) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 40 |
| Forêt de Ayala / Aiara (35) | Ayala / Aiara › Cuadrilla de Ayala | 40 |
| Forêt de Okondo (22) | Okondo › Cuadrilla de Ayala | 39 |
| Forêt de Amurrio (45) | Amurrio › Cuadrilla de Ayala | 38 |
| Forêt de Barrundia (6) | Barrundia › Llanada Alavesa | 37 |
| Forêt de Agurain / Salvatierra | Arraia-Maeztu › Montaña Alavesa | 37 |
| Forêt de Entziako partzuergoa (59) | Entziako partzuergoa › Montaña Alavesa | 37 |
| Forêt de Aramaio (123) | Aramaio › Estribaciones del Gorbea | 37 |
| Forêt de Iruña Oka / Iruña de Oca (235) | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 37 |
| Forêt de Arratzua-Ubarrundia (590) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 36 |
| Forêt de San Millán / Donemiliaga (241) | San Millán / Donemiliaga › Llanada Alavesa | 36 |
| Forêt de Añana (27) | Añana › Cuadrilla de Añana | 36 |
| Forêt de Amurrio | Amurrio › Cuadrilla de Ayala | 35 |
| Forêt de Peñacerrada-Urizaharra (8) | Peñacerrada-Urizaharra › Montaña Alavesa | 35 |
| Forêt de Zigoitia (216) | Zigoitia › Estribaciones del Gorbea | 35 |
| Forêt de Urkabustaiz (68) | Urkabustaiz › Estribaciones del Gorbea | 35 |
| Forêt de Okondo (19) | Okondo › Cuadrilla de Ayala | 35 |
| Forêt de Lantarón (62) | Lantarón › Cuadrilla de Añana | 35 |
| Forêt de Zigoitia (1379) | Zigoitia › Estribaciones del Gorbea | 35 |
| Forêt de Zigoitia (1401) | Zigoitia › Estribaciones del Gorbea | 35 |
| Forêt de Barrundia (377) | Barrundia › Llanada Alavesa | 34 |
| pinar | Bernedo › Montaña Alavesa | 32 |
| Forêt de Bernedo (211) | Bernedo › Montaña Alavesa | 32 |
| Forêt de Valdegovía / Gaubea (63) | Valdegovía / Gaubea › Cuadrilla de Añana | 32 |
| Forêt de Zuia (4) | Zuia › Estribaciones del Gorbea | 31 |
| Forêt de Urkabustaiz (2) | Urkabustaiz › Estribaciones del Gorbea | 31 |
| Forêt de Kuartango (14) | Kuartango › Cuadrilla de Añana | 31 |
| Forêt de Lagrán (6) | Lagrán › Montaña Alavesa | 31 |
| Forêt de Zuia (551) | Zuia › Estribaciones del Gorbea | 31 |
| Forêt de Zigoitia (2) | Zigoitia › Estribaciones del Gorbea | 30 |
| Dueñaseko pinudia | Oyón-Oion › Rioja Alavesa | 30 |
| Forêt de Vitoria-Gasteiz (1864) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 30 |
| Forêt de Zuia (555) | Zuia › Estribaciones del Gorbea | 30 |
| Forêt de Barrundia (3) | Barrundia › Llanada Alavesa | 29 |
| Forêt de Amurrio (8) | Amurrio › Cuadrilla de Ayala | 29 |
| Forêt de San Millán / Donemiliaga (238) | San Millán / Donemiliaga › Llanada Alavesa | 29 |
| Forêt de Zalduondo (24) | Zalduondo › Llanada Alavesa | 29 |
| Forêt de San Millán / Donemiliaga (2) | San Millán / Donemiliaga › Llanada Alavesa | 28 |
| Zabalganeko parkea | Vitoria-Gasteiz › Cuadrilla de Vitoria | 28 |
| Forêt de Zuia (539) | Zuia › Estribaciones del Gorbea | 28 |
| Forêt de Entziako partzuergoa (58) | Entziako partzuergoa › Montaña Alavesa | 28 |
| Forêt de Barrundia (2) | Barrundia › Llanada Alavesa | 27 |
| Forêt de Zuia | Zuia › Estribaciones del Gorbea | 27 |
| Forêt de Aramaio (112) | Aramaio › Estribaciones del Gorbea | 27 |
| Forêt de Barrundia (5) | Barrundia › Llanada Alavesa | 26 |
| Forêt de Zalduondo | Zalduondo › Llanada Alavesa | 26 |
| Forêt de Zigoitia (3) | Zigoitia › Estribaciones del Gorbea | 26 |
| Forêt de Legutio (215) | Legutio › Estribaciones del Gorbea | 25 |
| Forêt de Barrundia (378) | Barrundia › Llanada Alavesa | 25 |
| Forêt de Aramaio (114) | Aramaio › Estribaciones del Gorbea | 25 |
| Forêt de Amurrio (4) | Amurrio › Cuadrilla de Ayala | 24 |
| Forêt de San Millán / Donemiliaga (3) | San Millán / Donemiliaga › Llanada Alavesa | 24 |
| Forêt de Zuia (2) | Zuia › Estribaciones del Gorbea | 24 |
| Forêt de Vitoria-Gasteiz (1869) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 24 |
| Forêt de Zigoitia (1392) | Zigoitia › Estribaciones del Gorbea | 24 |
| Olarizuko lorategi botanikoa | Vitoria-Gasteiz › Cuadrilla de Vitoria | 23 |
| Forêt de Elburgo / Burgelu (162) | Elburgo / Burgelu › Llanada Alavesa | 23 |
| Forêt de Peñacerrada-Urizaharra (5) | Peñacerrada-Urizaharra › Montaña Alavesa | 22 |
| Forêt de Erriberagoitia / Ribera Alta (8) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 22 |
| Forêt de Peñacerrada-Urizaharra (13) | Peñacerrada-Urizaharra › Montaña Alavesa | 22 |
| Forêt de Arratzua-Ubarrundia (593) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 22 |
| Forêt de Elburgo / Burgelu (167) | Elburgo / Burgelu › Llanada Alavesa | 22 |
| Forêt de Valdegovía / Gaubea (11) | Valdegovía / Gaubea › Cuadrilla de Añana | 21 |
| Forêt de Elburgo / Burgelu (164) | Elburgo / Burgelu › Llanada Alavesa | 21 |
| Forêt de Okondo (28) | Okondo › Cuadrilla de Ayala | 21 |
| Forêt de Erriberagoitia / Ribera Alta | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 20 |
| Forêt de Añana | Añana › Cuadrilla de Añana | 20 |
| Forêt de Bernedo (4) | Bernedo › Montaña Alavesa | 20 |
| Forêt de Barrundia (8) | Barrundia › Llanada Alavesa | 20 |
| Forêt de Laudio / Llodio (2) | Laudio / Llodio › Cuadrilla de Ayala | 20 |
| Forêt de Vitoria-Gasteiz (10) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 20 |
| Forêt de Asparrena (105) | Asparrena › Llanada Alavesa | 20 |
| Forêt de Alegría-Dulantzi (68) | Alegría-Dulantzi › Llanada Alavesa | 20 |
| Forêt de Legutio (309) | Legutio › Estribaciones del Gorbea | 20 |
| Forêt de Valdegovía / Gaubea (77) | Valdegovía / Gaubea › Cuadrilla de Añana | 20 |
| Forêt de Barrundia (10) | Barrundia › Llanada Alavesa | 19 |
| Forêt de Barrundia (326) | Barrundia › Llanada Alavesa | 19 |
| Forêt de Okondo (29) | Okondo › Cuadrilla de Ayala | 19 |
| Forêt de Vitoria-Gasteiz (1878) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 19 |
| Forêt de Ayala / Aiara (34) | Ayala / Aiara › Cuadrilla de Ayala | 19 |
| Forêt de Valdegovía / Gaubea (81) | Valdegovía / Gaubea › Cuadrilla de Añana | 19 |
| Forêt de Bernedo | Bernedo › Montaña Alavesa | 18 |
| Forêt de Zuia (6) | Zuia › Estribaciones del Gorbea | 18 |
| Forêt de Ribera Baja / Erriberabeitia | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 18 |
| Forêt de Valdegovía / Gaubea (17) | Valdegovía / Gaubea › Cuadrilla de Añana | 18 |
| Forêt de Lantarón (5) | Lantarón › Cuadrilla de Añana | 18 |
| Forêt de Campezo / Kanpezu (245) | Campezo / Kanpezu › Montaña Alavesa | 18 |
| Bois de Kuartango (33) | Kuartango › Cuadrilla de Añana | 18 |
| Bois de Lantarón (13) | Lantarón › Cuadrilla de Añana | 18 |
| Forêt de Kuartango (3) | Kuartango › Cuadrilla de Añana | 17 |
| Forêt de Kuartango (4) | Kuartango › Cuadrilla de Añana | 17 |
| Forêt de Lantarón (4) | Lantarón › Cuadrilla de Añana | 17 |
| Forêt de Peñacerrada-Urizaharra (12) | Peñacerrada-Urizaharra › Montaña Alavesa | 17 |
| Forêt de Entziako partzuergoa (19) | Entziako partzuergoa › Montaña Alavesa | 17 |
| Forêt de Vitoria-Gasteiz (151) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 17 |
| Forêt de Amurrio (20) | Amurrio › Cuadrilla de Ayala | 17 |
| Forêt de Arratzua-Ubarrundia (597) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 17 |
| Forêt de Valdegovía / Gaubea (79) | Valdegovía / Gaubea › Cuadrilla de Añana | 17 |
| Forêt de Vitoria-Gasteiz (3) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 16 |
| Forêt de Asparrena | Asparrena › Llanada Alavesa | 16 |
| Forêt de Peñacerrada-Urizaharra (9) | Peñacerrada-Urizaharra › Montaña Alavesa | 16 |
| Forêt de Vitoria-Gasteiz (13) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 16 |
| Forêt de Entziako partzuergoa | Entziako partzuergoa › Montaña Alavesa | 16 |
| Forêt de Zuia (547) | Zuia › Estribaciones del Gorbea | 16 |
| Forêt de Okondo (24) | Okondo › Cuadrilla de Ayala | 16 |
| Forêt de Vitoria-Gasteiz (1889) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 16 |
| Forêt de Ayala / Aiara (3) | Ayala / Aiara › Cuadrilla de Ayala | 15 |
| Forêt de Legutio (2) | Legutio › Estribaciones del Gorbea | 15 |
| Forêt de Arratzua-Ubarrundia (44) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 15 |
| Forêt de Barrundia (372) | Barrundia › Llanada Alavesa | 15 |
| Forêt de Aramaio (115) | Aramaio › Estribaciones del Gorbea | 15 |
| Forêt de Zuia (559) | Zuia › Estribaciones del Gorbea | 15 |
| Forêt de Arratzua-Ubarrundia (606) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 15 |
| Forêt de Valdegovía / Gaubea (66) | Valdegovía / Gaubea › Cuadrilla de Añana | 15 |
| Forêt de Vitoria-Gasteiz (6) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 14 |
| Forêt de Lantarón (3) | Lantarón › Cuadrilla de Añana | 14 |
| Forêt de Barrundia (7) | Barrundia › Llanada Alavesa | 14 |
| Forêt de Entziako partzuergoa (16) | Entziako partzuergoa › Montaña Alavesa | 14 |
| Forêt de Zuia (364) | Zuia › Estribaciones del Gorbea | 14 |
| Forêt de Arraia-Maeztu (385) | Arraia-Maeztu › Montaña Alavesa | 14 |
| Forêt de Aramaio (130) | Aramaio › Estribaciones del Gorbea | 14 |
| Bois de Ayala / Aiara (10) | Ayala / Aiara › Cuadrilla de Ayala | 14 |
| Forêt de Valdegovía / Gaubea (80) | Valdegovía / Gaubea › Cuadrilla de Añana | 14 |
| Zadorrako parkea | Vitoria-Gasteiz › Cuadrilla de Vitoria | 13 |
| Forêt de Aramaio | Aramaio › Estribaciones del Gorbea | 13 |
| Forêt de Valdegovía / Gaubea (14) | Valdegovía / Gaubea › Cuadrilla de Añana | 13 |
| Forêt de Vitoria-Gasteiz (32) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 13 |
| Forêt de Añana (3) | Añana › Cuadrilla de Añana | 13 |
| Forêt de Vitoria-Gasteiz (1861) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 13 |
| Forêt de Arraia-Maeztu (391) | Arraia-Maeztu › Montaña Alavesa | 13 |
| Forêt de Legutio (306) | Legutio › Estribaciones del Gorbea | 13 |
| Forêt de Arraia-Maeztu (398) | Arraia-Maeztu › Montaña Alavesa | 13 |
| Forêt de Valdegovía / Gaubea (72) | Valdegovía / Gaubea › Cuadrilla de Añana | 13 |
| Forêt de Ayala / Aiara (2) | Ayala / Aiara › Cuadrilla de Ayala | 12 |
| Forêt de Erriberagoitia / Ribera Alta (6) | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 12 |
| Forêt de Amurrio (5) | Amurrio › Cuadrilla de Ayala | 12 |
| Parc de Vitoria-Gasteiz (60) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 12 |
| Forêt de Barrundia (146) | Barrundia › Llanada Alavesa | 12 |
| Forêt de Vitoria-Gasteiz (1859) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 12 |
| Forêt de Zuia (549) | Zuia › Estribaciones del Gorbea | 12 |
| Forêt de Arratzua-Ubarrundia (601) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 12 |
| Forêt de Amurrio (7) | Amurrio › Cuadrilla de Ayala | 11 |
| Forêt de Zuia (5) | Zuia › Estribaciones del Gorbea | 11 |
| Forêt de Bernedo (5) | Bernedo › Montaña Alavesa | 11 |
| Forêt de Arratzua-Ubarrundia (23) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 11 |
| Forêt de San Millán / Donemiliaga (19) | San Millán / Donemiliaga › Llanada Alavesa | 11 |
| Forêt de Alegría-Dulantzi (67) | Alegría-Dulantzi › Llanada Alavesa | 11 |
| Forêt de Vitoria-Gasteiz (1868) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 11 |
| Forêt de Aramaio (129) | Aramaio › Estribaciones del Gorbea | 11 |
| Forêt de Iruraiz-Gauna (2) | Iruraiz-Gauna › Llanada Alavesa | 10 |
| Forêt de Barrundia (11) | Barrundia › Llanada Alavesa | 10 |
| Forêt de Lantarón (7) | Lantarón › Cuadrilla de Añana | 10 |
| Forêt de Barrundia (272) | Barrundia › Llanada Alavesa | 10 |
| Forêt de Alegría-Dulantzi (4) | Alegría-Dulantzi › Llanada Alavesa | 10 |
| Forêt de Urkabustaiz (7) | Urkabustaiz › Estribaciones del Gorbea | 10 |
| Bois de Erriberagoitia / Ribera Alta | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 10 |
| Forêt de Ayala / Aiara (31) | Ayala / Aiara › Cuadrilla de Ayala | 10 |
| Forêt de Barrundia (374) | Barrundia › Llanada Alavesa | 10 |
| Forêt de Elburgo / Burgelu (165) | Elburgo / Burgelu › Llanada Alavesa | 10 |
| Forêt de Vitoria-Gasteiz (1863) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 10 |
| Forêt de Arratzua-Ubarrundia (596) | Arratzua-Ubarrundia › Estribaciones del Gorbea | 10 |
| Forêt de Zuia (542) | Zuia › Estribaciones del Gorbea | 10 |
| Forêt de Zuia (558) | Zuia › Estribaciones del Gorbea | 10 |
| Forêt de Vitoria-Gasteiz (1875) | Vitoria-Gasteiz › Cuadrilla de Vitoria | 10 |
| Bois de Valdegovía / Gaubea (27) | Valdegovía / Gaubea › Cuadrilla de Añana | 10 |
| Arriagako parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 9 |
| Forêt de Valdegovía / Gaubea ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 9 |
| Forêt de Kuartango (15) ⚠️ | Kuartango › Cuadrilla de Añana | 9 |
| Forêt de Ayala / Aiara (8) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 9 |
| Forêt de Amurrio (15) ⚠️ | Amurrio › Cuadrilla de Ayala | 9 |
| Forêt de Elburgo / Burgelu (4) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 9 |
| Forêt de Iruraiz-Gauna (12) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 9 |
| Forêt de Asparrena (51) ⚠️ | Asparrena › Llanada Alavesa | 9 |
| Forêt de Lantarón (13) ⚠️ | Lantarón › Cuadrilla de Añana | 9 |
| Forêt de Bernedo (32) ⚠️ | Bernedo › Montaña Alavesa | 9 |
| Landako parkea ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 9 |
| Forêt de Campezo / Kanpezu (238) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 9 |
| Forêt de Asparrena (163) ⚠️ | Asparrena › Llanada Alavesa | 9 |
| Forêt de Arraia-Maeztu (389) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 9 |
| Forêt de Zigoitia (1377) ⚠️ | Zigoitia › Estribaciones del Gorbea | 9 |
| Forêt de Zigoitia (1402) ⚠️ | Zigoitia › Estribaciones del Gorbea | 9 |
| Forêt de Valdegovía / Gaubea (2) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 8 |
| Forêt de Zuia (3) ⚠️ | Zuia › Estribaciones del Gorbea | 8 |
| Forêt de Aramaio (2) ⚠️ | Aramaio › Estribaciones del Gorbea | 8 |
| Forêt de Ayala / Aiara (11) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 8 |
| Forêt de Amurrio (14) ⚠️ | Amurrio › Cuadrilla de Ayala | 8 |
| Forêt de Vitoria-Gasteiz (45) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 8 |
| Forêt de Barrundia (104) ⚠️ | Barrundia › Llanada Alavesa | 8 |
| Forêt de Elburgo / Burgelu (20) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 8 |
| Forêt de Arraia-Maeztu (13) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 8 |
| Forêt de Alegría-Dulantzi (7) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 8 |
| Forêt de Asparrena (79) ⚠️ | Asparrena › Llanada Alavesa | 8 |
| Forêt de Labastida / Bastida (10) ⚠️ | Labastida / Bastida › Rioja Alavesa | 8 |
| Forêt de Zambrana (15) ⚠️ | Zambrana › Cuadrilla de Añana | 8 |
| Forêt de Bernedo (210) ⚠️ | Bernedo › Montaña Alavesa | 8 |
| Forêt de Artziniega (21) ⚠️ | Artziniega › Cuadrilla de Ayala | 8 |
| Forêt de Entziako partzuergoa (60) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 8 |
| Forêt de Berantevilla (314) ⚠️ | Berantevilla › Cuadrilla de Añana | 8 |
| Bois de Labastida / Bastida (59) ⚠️ | Labastida / Bastida › Rioja Alavesa | 8 |
| Forêt de Ayala / Aiara (37) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 8 |
| Forêt de Kuartango (19) ⚠️ | Kuartango › Cuadrilla de Añana | 8 |
| Parc de Vitoria-Gasteiz (4) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 7 |
| Forêt de Vitoria-Gasteiz (2) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 7 |
| Forêt de Labastida / Bastida ⚠️ | Labastida / Bastida › Rioja Alavesa | 7 |
| Forêt de Valdegovía / Gaubea (10) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 7 |
| Dulantzi ibaiko parkea ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 7 |
| Forêt de San Millán / Donemiliaga (74) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 7 |
| Forêt de Lantarón (11) ⚠️ | Lantarón › Cuadrilla de Añana | 7 |
| Forêt de Vitoria-Gasteiz (517) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 7 |
| Forêt de Zuia (194) ⚠️ | Zuia › Estribaciones del Gorbea | 7 |
| Forêt de Zuia (356) ⚠️ | Zuia › Estribaciones del Gorbea | 7 |
| Bois de Ayala / Aiara (4) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 7 |
| Bois de Navaridas ⚠️ | Navaridas › Rioja Alavesa | 7 |
| Forêt de Barrundia (376) ⚠️ | Barrundia › Llanada Alavesa | 7 |
| Forêt de Arraia-Maeztu (392) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 7 |
| Forêt de Aramaio (117) ⚠️ | Aramaio › Estribaciones del Gorbea | 7 |
| José Miguel Fernández de Pinedo parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 7 |
| Forêt de Zigoitia (1376) ⚠️ | Zigoitia › Estribaciones del Gorbea | 7 |
| Forêt de Aramaio (124) ⚠️ | Aramaio › Estribaciones del Gorbea | 7 |
| Forêt de Laudio / Llodio (43) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 7 |
| Forêt de Zigoitia (1395) ⚠️ | Zigoitia › Estribaciones del Gorbea | 7 |
| Forêt de Arratzua-Ubarrundia (602) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 7 |
| Forêt de Zigoitia (1400) ⚠️ | Zigoitia › Estribaciones del Gorbea | 7 |
| Forêt de Valdegovía / Gaubea (67) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 7 |
| Forêt de Valdegovía / Gaubea (68) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 7 |
| Forêt de Bernedo (2) ⚠️ | Bernedo › Montaña Alavesa | 6 |
| Forêt de Kripan ⚠️ | Kripan › Rioja Alavesa | 6 |
| Parc de Vitoria-Gasteiz (32) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 6 |
| Forêt de Amurrio (12) ⚠️ | Amurrio › Cuadrilla de Ayala | 6 |
| Forêt de Iruña Oka / Iruña de Oca (2) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 6 |
| Forêt de Barrundia (30) ⚠️ | Barrundia › Llanada Alavesa | 6 |
| Forêt de San Millán / Donemiliaga (12) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 6 |
| Forêt de Arratzua-Ubarrundia (11) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 6 |
| Forêt de Arratzua-Ubarrundia (51) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 6 |
| Forêt de Elburgo / Burgelu (52) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 6 |
| Forêt de San Millán / Donemiliaga (225) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 6 |
| Forêt de Alegría-Dulantzi (53) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 6 |
| Forêt de Asparrena (62) ⚠️ | Asparrena › Llanada Alavesa | 6 |
| Forêt de Legutio (104) ⚠️ | Legutio › Estribaciones del Gorbea | 6 |
| Forêt de Zigoitia (320) ⚠️ | Zigoitia › Estribaciones del Gorbea | 6 |
| Forêt de Zuia (534) ⚠️ | Zuia › Estribaciones del Gorbea | 6 |
| Forêt de Vitoria-Gasteiz (1474) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 6 |
| Bois de Artziniega (7) ⚠️ | Artziniega › Cuadrilla de Ayala | 6 |
| Forêt de Barrundia (382) ⚠️ | Barrundia › Llanada Alavesa | 6 |
| Forêt de Legutio (302) ⚠️ | Legutio › Estribaciones del Gorbea | 6 |
| Forêt de San Millán / Donemiliaga (239) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 6 |
| Forêt de Vitoria-Gasteiz (1866) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 6 |
| Forêt de Zigoitia (1374) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 6 |
| Forêt de Legutio (315) ⚠️ | Legutio › Estribaciones del Gorbea | 6 |
| Forêt de Armiñón (158) ⚠️ | Armiñón › Cuadrilla de Añana | 6 |
| Forêt de Zigoitia (1416) ⚠️ | Zigoitia › Estribaciones del Gorbea | 6 |
| Forêt de Ribera Baja / Erriberabeitia (270) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 6 |
| Forêt de Ribera Baja / Erriberabeitia (272) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 6 |
| Forêt de Ayala / Aiara (39) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 6 |
| Bois de Valdegovía / Gaubea (17) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 6 |
| Bois de Valdegovía / Gaubea (33) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 6 |
| Bois de Valdegovía / Gaubea (35) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 6 |
| Parc de Vitoria-Gasteiz (3) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Vitoria-Gasteiz (5) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Vitoria-Gasteiz (7) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Peñacerrada-Urizaharra (4) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 5 |
| Forêt de Lagrán (4) ⚠️ | Lagrán › Montaña Alavesa | 5 |
| Forêt de Vitoria-Gasteiz (33) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Vitoria-Gasteiz (39) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Leza ⚠️ | Leza › Rioja Alavesa | 5 |
| Forêt de Elburgo / Burgelu (11) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 5 |
| Forêt de Arraia-Maeztu (15) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 5 |
| Forêt de Arraia-Maeztu (16) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 5 |
| Forêt de Arratzua-Ubarrundia (43) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 5 |
| Forêt de Vitoria-Gasteiz (199) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Aramaio (7) ⚠️ | Aramaio › Estribaciones del Gorbea | 5 |
| Forêt de Laguardia (8) ⚠️ | Laguardia › Rioja Alavesa | 5 |
| Parc de Vitoria-Gasteiz (110) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Zuia (30) ⚠️ | Zuia › Estribaciones del Gorbea | 5 |
| Forêt de Zuia (84) ⚠️ | Zuia › Estribaciones del Gorbea | 5 |
| Forêt de Arraia-Maeztu (193) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 5 |
| Forêt de Legutio (144) ⚠️ | Legutio › Estribaciones del Gorbea | 5 |
| Forêt de Leza (8) ⚠️ | Leza › Rioja Alavesa | 5 |
| Forêt de Aramaio (57) ⚠️ | Aramaio › Estribaciones del Gorbea | 5 |
| Forêt de Aramaio (59) ⚠️ | Aramaio › Estribaciones del Gorbea | 5 |
| Forêt de Arratzua-Ubarrundia (174) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 5 |
| Forêt de Berantevilla (229) ⚠️ | Berantevilla › Cuadrilla de Añana | 5 |
| Bois de Kuartango (10) ⚠️ | Kuartango › Cuadrilla de Añana | 5 |
| Bois de Lantarón (4) ⚠️ | Lantarón › Cuadrilla de Añana | 5 |
| Bois de Añana (3) ⚠️ | Añana › Cuadrilla de Añana | 5 |
| Bois de Labastida / Bastida (26) ⚠️ | Labastida / Bastida › Rioja Alavesa | 5 |
| Bois de Arratzua-Ubarrundia ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 5 |
| Forêt de Arratzua-Ubarrundia (592) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 5 |
| Forêt de Urkabustaiz (90) ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 5 |
| Forêt de Laudio / Llodio (44) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 5 |
| Forêt de Vitoria-Gasteiz (1882) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 5 |
| Forêt de Zigoitia (1410) ⚠️ | Zigoitia › Estribaciones del Gorbea | 5 |
| Forêt de Zigoitia (1414) ⚠️ | Zigoitia › Estribaciones del Gorbea | 5 |
| Forêt de Berantevilla (315) ⚠️ | Berantevilla › Cuadrilla de Añana | 5 |
| Bois de Kuartango (36) ⚠️ | Kuartango › Cuadrilla de Añana | 5 |
| Forêt de Valdegovía / Gaubea (70) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 5 |
| Bois de Artziniega (13) ⚠️ | Artziniega › Cuadrilla de Ayala | 5 |
| Forêt de Vitoria-Gasteiz (4) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 4 |
| Forêt de Elburgo / Burgelu ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 4 |
| Forêt de Peñacerrada-Urizaharra (11) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 4 |
| Forêt de Aramaio (3) ⚠️ | Aramaio › Estribaciones del Gorbea | 4 |
| Forêt de Armiñón (2) ⚠️ | Armiñón › Cuadrilla de Añana | 4 |
| Forêt de Entziako partzuergoa (3) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 4 |
| Forêt de Arratzua-Ubarrundia (8) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 4 |
| Forêt de Arratzua-Ubarrundia (9) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 4 |
| Forêt de Arratzua-Ubarrundia (67) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 4 |
| Forêt de Barrundia (292) ⚠️ | Barrundia › Llanada Alavesa | 4 |
| Forêt de Alegría-Dulantzi (6) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 4 |
| Forêt de Barrundia (314) ⚠️ | Barrundia › Llanada Alavesa | 4 |
| Forêt de San Millán / Donemiliaga (63) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 4 |
| San Martin parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 4 |
| Forêt de Legutio (34) ⚠️ | Legutio › Estribaciones del Gorbea | 4 |
| Forêt de San Millán / Donemiliaga (192) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 4 |
| Forêt de Zigoitia (4) ⚠️ | Zigoitia › Estribaciones del Gorbea | 4 |
| Parc de Vitoria-Gasteiz (143) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 4 |
| Forondako zelaiak ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 4 |
| Larraño parkea ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 4 |
| Forêt de Campezo / Kanpezu (25) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 4 |
| Forêt de Erriberagoitia / Ribera Alta (20) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 4 |
| Forêt de Armiñón (8) ⚠️ | Armiñón › Cuadrilla de Añana | 4 |
| Forêt de Armiñón (10) ⚠️ | Armiñón › Cuadrilla de Añana | 4 |
| Forêt de Zigoitia (717) ⚠️ | Zigoitia › Estribaciones del Gorbea | 4 |
| Forêt de Ayala / Aiara (24) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 4 |
| Forêt de Peñacerrada-Urizaharra (50) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 4 |
| Forêt de Berantevilla (9) ⚠️ | Berantevilla › Cuadrilla de Añana | 4 |
| Forêt de Berantevilla (151) ⚠️ | Berantevilla › Cuadrilla de Añana | 4 |
| Bois de Añana ⚠️ | Añana › Cuadrilla de Añana | 4 |
| Bois de Labastida / Bastida ⚠️ | Labastida / Bastida › Rioja Alavesa | 4 |
| Bois de Labastida / Bastida (2) ⚠️ | Labastida / Bastida › Rioja Alavesa | 4 |
| Forêt de Elciego (2) ⚠️ | Elciego › Rioja Alavesa | 4 |
| Bois de Ayala / Aiara (7) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 4 |
| Forêt de Artziniega (20) ⚠️ | Artziniega › Cuadrilla de Ayala | 4 |
| Forêt de Barrundia (381) ⚠️ | Barrundia › Llanada Alavesa | 4 |
| Forêt de Aramaio (109) ⚠️ | Aramaio › Estribaciones del Gorbea | 4 |
| Forêt de Legutio (304) ⚠️ | Legutio › Estribaciones del Gorbea | 4 |
| Forêt de Erriberagoitia / Ribera Alta (147) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 4 |
| Lamuza parkea (2) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 4 |
| Forêt de Aramaio (118) ⚠️ | Aramaio › Estribaciones del Gorbea | 4 |
| Forêt de Legutio (307) ⚠️ | Legutio › Estribaciones del Gorbea | 4 |
| Forêt de Aramaio (127) ⚠️ | Aramaio › Estribaciones del Gorbea | 4 |
| Forêt de Zigoitia (1393) ⚠️ | Zigoitia › Estribaciones del Gorbea | 4 |
| Forêt de Zigoitia (1404) ⚠️ | Zigoitia › Estribaciones del Gorbea | 4 |
| Forêt de Zigoitia (1405) ⚠️ | Zigoitia › Estribaciones del Gorbea | 4 |
| Forêt de Vitoria-Gasteiz (1880) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 4 |
| Forêt de Arratzua-Ubarrundia (608) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 4 |
| Forêt de Arratzua-Ubarrundia (609) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 4 |
| Forêt de Berantevilla (317) ⚠️ | Berantevilla › Cuadrilla de Añana | 4 |
| Forêt de Erriberagoitia / Ribera Alta (152) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 4 |
| Bois de Labastida / Bastida (58) ⚠️ | Labastida / Bastida › Rioja Alavesa | 4 |
| Forêt de Ribera Baja / Erriberabeitia (275) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 4 |
| Bois de Valdegovía / Gaubea (34) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 4 |
| Bois de Valdegovía / Gaubea (42) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 4 |
| Forêt de Lagrán (3) ⚠️ | Lagrán › Montaña Alavesa | 3 |
| Forêt de Valdegovía / Gaubea (18) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 3 |
| Forêt de Vitoria-Gasteiz (43) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Vitoria-Gasteiz (74) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Barrundia (65) ⚠️ | Barrundia › Llanada Alavesa | 3 |
| Forêt de Barrundia (70) ⚠️ | Barrundia › Llanada Alavesa | 3 |
| Forêt de Barrundia (128) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Zuia (7) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Entziako partzuergoa (2) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 3 |
| Forêt de Arratzua-Ubarrundia (33) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 3 |
| Forêt de Arratzua-Ubarrundia (45) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 3 |
| Forêt de Arratzua-Ubarrundia (70) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 3 |
| Forêt de Barrundia (174) ⚠️ | Barrundia › Llanada Alavesa | 3 |
| Forêt de Elburgo / Burgelu (43) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 3 |
| Forêt de Iruraiz-Gauna (9) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 3 |
| Forêt de Vitoria-Gasteiz (179) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Amurrio (16) ⚠️ | Amurrio › Cuadrilla de Ayala | 3 |
| Forêt de Iruraiz-Gauna (38) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 3 |
| Forêt de San Millán / Donemiliaga (89) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 3 |
| Forêt de Lanciego / Lantziego ⚠️ | Lanciego / Lantziego › Rioja Alavesa | 3 |
| Forêt de Asparrena (159) ⚠️ | Asparrena › Llanada Alavesa | 3 |
| Parc de Vitoria-Gasteiz (111) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Vitoria-Gasteiz (421) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Zuia (31) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Zuia (54) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Zuia (56) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Legutio (107) ⚠️ | Legutio › Estribaciones del Gorbea | 3 |
| Forêt de Zigoitia (263) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Arraia-Maeztu (350) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 3 |
| Forêt de Aramaio (83) ⚠️ | Aramaio › Estribaciones del Gorbea | 3 |
| Forêt de Zuia (350) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Valdegovía / Gaubea (25) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 3 |
| Forêt de Arratzua-Ubarrundia (145) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 3 |
| Forêt de Iruña Oka / Iruña de Oca (191) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 3 |
| Forêt de Zigoitia (822) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Ayala / Aiara (15) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 3 |
| Forêt de Legutio (253) ⚠️ | Legutio › Estribaciones del Gorbea | 3 |
| Forêt de Okondo (16) ⚠️ | Okondo › Cuadrilla de Ayala | 3 |
| Forêt de Okondo (18) ⚠️ | Okondo › Cuadrilla de Ayala | 3 |
| Forêt de Zambrana (31) ⚠️ | Zambrana › Cuadrilla de Añana | 3 |
| Forêt de Zambrana (100) ⚠️ | Zambrana › Cuadrilla de Añana | 3 |
| Forêt de Ayala / Aiara (30) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 3 |
| Bois de Oyón-Oion (2) ⚠️ | Oyón-Oion › Rioja Alavesa | 3 |
| Bois de Kuartango (3) ⚠️ | Kuartango › Cuadrilla de Añana | 3 |
| Bois de Lantarón (10) ⚠️ | Lantarón › Cuadrilla de Añana | 3 |
| Forêt de Bernedo (182) ⚠️ | Bernedo › Montaña Alavesa | 3 |
| Bois de Labastida / Bastida (3) ⚠️ | Labastida / Bastida › Rioja Alavesa | 3 |
| Forêt de Ribera Baja / Erriberabeitia (251) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 3 |
| Forêt de Barrundia (371) ⚠️ | Barrundia › Llanada Alavesa | 3 |
| Forêt de Vitoria-Gasteiz (1862) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 3 |
| Forêt de Legutio (303) ⚠️ | Legutio › Estribaciones del Gorbea | 3 |
| Forêt de Iruña Oka / Iruña de Oca (232) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 3 |
| Forêt de Zigoitia (1372) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Aramaio (116) ⚠️ | Aramaio › Estribaciones del Gorbea | 3 |
| Forêt de Zuia (546) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Zigoitia (1381) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Zigoitia (1382) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Zuia (548) ⚠️ | Zuia › Estribaciones del Gorbea | 3 |
| Forêt de Okondo (25) ⚠️ | Okondo › Cuadrilla de Ayala | 3 |
| Forêt de Okondo (26) ⚠️ | Okondo › Cuadrilla de Ayala | 3 |
| Forêt de Iruña Oka / Iruña de Oca (233) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 3 |
| Forêt de Zigoitia (1403) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Zigoitia (1406) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Forêt de Atxuriko partzuergoa (64) ⚠️ | Atxuriko partzuergoa › Montaña Alavesa | 3 |
| Forêt de Armiñón (160) ⚠️ | Armiñón › Cuadrilla de Añana | 3 |
| Forêt de Zigoitia (1418) ⚠️ | Zigoitia › Estribaciones del Gorbea | 3 |
| Bois de Valdegovía / Gaubea (12) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 3 |
| Forêt de Ribera Baja / Erriberabeitia (273) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 3 |
| Bois de Ayala / Aiara (11) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 3 |
| Forêt de Ayala / Aiara (36) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 3 |
| Bois de Kuartango (34) ⚠️ | Kuartango › Cuadrilla de Añana | 3 |
| Forêt de Kuartango (18) ⚠️ | Kuartango › Cuadrilla de Añana | 3 |
| Forêt de Kuartango (20) ⚠️ | Kuartango › Cuadrilla de Añana | 3 |
| Bois de Valdegovía / Gaubea (28) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 3 |
| Basilia Tarrios parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Molinuevo parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Ariznabarrako parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Montehermosoko markesaren lorategiak ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Teresa Sánchez de Bilbao parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Alegría-Dulantzi (3) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Parc de Vitoria-Gasteiz (12) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Parque Urrutia ⚠️ | Amurrio › Cuadrilla de Ayala | 2 |
| Parc de Vitoria-Gasteiz (22) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Peñacerrada-Urizaharra (6) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 2 |
| Forêt de Peñacerrada-Urizaharra (7) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 2 |
| Forêt de Valdegovía / Gaubea (13) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Forêt de Amurrio (6) ⚠️ | Amurrio › Cuadrilla de Ayala | 2 |
| Forêt de Ayala / Aiara (9) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 2 |
| Forêt de Ayala / Aiara (10) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 2 |
| Forêt de Armiñón ⚠️ | Armiñón › Cuadrilla de Añana | 2 |
| Forêt de Vitoria-Gasteiz (14) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Borinbizkarreko parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Laguardia (2) ⚠️ | Laguardia › Rioja Alavesa | 2 |
| Forêt de Lantarón (6) ⚠️ | Lantarón › Cuadrilla de Añana | 2 |
| Bekolarra ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Parc de Vitoria-Gasteiz (54) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Parc de Vitoria-Gasteiz (65) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Amurrio (13) ⚠️ | Amurrio › Cuadrilla de Ayala | 2 |
| Forêt de Vitoria-Gasteiz (44) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Parc de Vitoria-Gasteiz (71) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Barrundia (38) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (44) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (75) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Zalduondo (2) ⚠️ | Zalduondo › Llanada Alavesa | 2 |
| Forêt de Barrundia (67) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (73) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (82) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (103) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (105) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (149) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Atxuriko partzuergoa (10) ⚠️ | Atxuriko partzuergoa › Montaña Alavesa | 2 |
| Forêt de Arratzua-Ubarrundia (2) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (12) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Legutio (4) ⚠️ | Legutio › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (18) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (25) ⚠️ | Legutio › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (31) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Barrundia (238) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (269) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (283) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (285) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Barrundia (287) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Elburgo / Burgelu (41) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 2 |
| Forêt de Elburgo / Burgelu (45) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 2 |
| Forêt de Alegría-Dulantzi (5) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 2 |
| Forêt de Alegría-Dulantzi (8) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 2 |
| Forêt de Barrundia (304) ⚠️ | Barrundia › Llanada Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (153) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Agurain / Salvatierra (44) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 2 |
| Forêt de Agurain / Salvatierra (50) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 2 |
| Forêt de Agurain / Salvatierra (55) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 2 |
| Forêt de Agurain / Salvatierra (74) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 2 |
| Forêt de Agurain / Salvatierra (75) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (84) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de Iruraiz-Gauna (57) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (87) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de Asparrena (20) ⚠️ | Asparrena › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (97) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (129) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (152) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de Iruraiz-Gauna (69) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 2 |
| Forêt de Asparrena (49) ⚠️ | Asparrena › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (191) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de Elburgo / Burgelu (48) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 2 |
| Forêt de Iruraiz-Gauna (71) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 2 |
| Forêt de Harana / Valle de Arana (10) ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 2 |
| Forêt de Harana / Valle de Arana (20) ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 2 |
| Forêt de Iruña Oka / Iruña de Oca (13) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 2 |
| Forêt de Iruña Oka / Iruña de Oca (25) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 2 |
| Forêt de Alegría-Dulantzi (25) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 2 |
| Forêt de Alegría-Dulantzi (30) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 2 |
| Forêt de Alegría-Dulantzi (36) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 2 |
| Forêt de Laguardia (9) ⚠️ | Laguardia › Rioja Alavesa | 2 |
| Forêt de Arraia-Maeztu (66) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Asparrena (61) ⚠️ | Asparrena › Llanada Alavesa | 2 |
| Forêt de Elburgo / Burgelu (74) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 2 |
| Forêt de Asparrena (98) ⚠️ | Asparrena › Llanada Alavesa | 2 |
| Forêt de Valdegovía / Gaubea (23) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Forêt de Vitoria-Gasteiz (354) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Bernedo (18) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Arraia-Maeztu (102) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Parc de Vitoria-Gasteiz (142) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Bernedo (21) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Arraia-Maeztu (164) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Laguardia (30) ⚠️ | Laguardia › Rioja Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (419) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (457) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Sarbikoetxea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (526) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Zuia (34) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Vitoria-Gasteiz (552) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Arraia-Maeztu (244) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Arraia-Maeztu (247) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Armiñón (5) ⚠️ | Armiñón › Cuadrilla de Añana | 2 |
| Forêt de Zuia (151) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Zuia (153) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (120) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zuia (192) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Legutio (94) ⚠️ | Legutio › Estribaciones del Gorbea | 2 |
| Forêt de Legutio (113) ⚠️ | Legutio › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (206) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (207) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Legutio (185) ⚠️ | Legutio › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (286) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (302) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (329) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Arraia-Maeztu (316) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Arraia-Maeztu (326) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Bernedo (33) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Bernedo (42) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Bernedo (53) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Arraia-Maeztu (339) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (609) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Laguardia (42) ⚠️ | Laguardia › Rioja Alavesa | 2 |
| Forêt de Laguardia (45) ⚠️ | Leza › Rioja Alavesa | 2 |
| Forêt de Leza (7) ⚠️ | Leza › Rioja Alavesa | 2 |
| Forêt de Zuia (256) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Zuia (270) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Zuia (320) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Bernedo (91) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Aramaio (65) ⚠️ | Aramaio › Estribaciones del Gorbea | 2 |
| Forêt de Aramaio (82) ⚠️ | Aramaio › Estribaciones del Gorbea | 2 |
| Forêt de Bernedo (146) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Zuia (351) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (467) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zuia (376) ⚠️ | Zuia › Estribaciones del Gorbea | 2 |
| Forêt de Laudio / Llodio (35) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 2 |
| Forêt de Zigoitia (559) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Vitoria-Gasteiz (753) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (793) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (826) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (898) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (968) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Iruña Oka / Iruña de Oca (181) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 2 |
| Forêt de Iruña Oka / Iruña de Oca (182) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 2 |
| Forêt de Iruña Oka / Iruña de Oca (187) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 2 |
| Forêt de Zigoitia (710) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (788) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (929) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Ayala / Aiara (18) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 2 |
| Parc de Ayala / Aiara (2) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 2 |
| Forêt de Armiñón (22) ⚠️ | Armiñón › Cuadrilla de Añana | 2 |
| Forêt de Ribera Baja / Erriberabeitia (23) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 2 |
| Forêt de Vitoria-Gasteiz (1253) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Zigoitia (1145) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (1205) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (1261) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Labastida / Bastida (20) ⚠️ | Labastida / Bastida › Rioja Alavesa | 2 |
| Forêt de Berantevilla (63) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Forêt de Berantevilla (70) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Forêt de Berantevilla (264) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Forêt de Berantevilla (271) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Daría Imbert parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Bois de Leza (2) ⚠️ | Leza › Rioja Alavesa | 2 |
| Bois de Kuartango (30) ⚠️ | Kuartango › Cuadrilla de Añana | 2 |
| Bois de Kuartango (31) ⚠️ | Kuartango › Cuadrilla de Añana | 2 |
| Bois de Lantarón ⚠️ | Lantarón › Cuadrilla de Añana | 2 |
| Bois de Lantarón (7) ⚠️ | Lantarón › Cuadrilla de Añana | 2 |
| Forêt de Bernedo (180) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Bois de Labastida / Bastida (13) ⚠️ | Labastida / Bastida › Rioja Alavesa | 2 |
| Bois de Bernedo (2) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Forêt de Ribera Baja / Erriberabeitia (252) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 2 |
| Bois de Laudio / Llodio ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 2 |
| Bois de Valdegovía / Gaubea (7) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Bois de Artziniega (6) ⚠️ | Artziniega › Cuadrilla de Ayala | 2 |
| Bois de Labastida / Bastida (31) ⚠️ | Labastida / Bastida › Rioja Alavesa | 2 |
| Forêt de Berantevilla (311) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Bois de Zambrana (28) ⚠️ | Zambrana › Cuadrilla de Añana | 2 |
| Forêt de Valdegovía / Gaubea (53) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Forêt de Asparrena (162) ⚠️ | Asparrena › Llanada Alavesa | 2 |
| Forêt de Elburgo / Burgelu (161) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 2 |
| Forêt de San Millán / Donemiliaga (242) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 2 |
| Forêt de Arraia-Maeztu (390) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Aramaio (119) ⚠️ | Aramaio › Estribaciones del Gorbea | 2 |
| Forêt de Aramaio (121) ⚠️ | Aramaio › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (598) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Arraia-Maeztu (400) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Aramaio (128) ⚠️ | Aramaio › Estribaciones del Gorbea | 2 |
| Forêt de Arraia-Maeztu (401) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (1872) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Laudio / Llodio (45) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 2 |
| Forêt de Vitoria-Gasteiz (1874) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Zigoitia (1408) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Zigoitia (1409) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Vitoria-Gasteiz (1879) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Atxuriko partzuergoa (63) ⚠️ | Atxuriko partzuergoa › Montaña Alavesa | 2 |
| Forêt de Vitoria-Gasteiz (1883) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Zigoitia (1412) ⚠️ | Zigoitia › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (605) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Berantevilla (316) ⚠️ | Berantevilla › Cuadrilla de Añana | 2 |
| Forêt de Berantevilla (320) ⚠️ | Zambrana › Cuadrilla de Añana | 2 |
| Forêt de Zambrana (133) ⚠️ | Zambrana › Cuadrilla de Añana | 2 |
| Forêt de Vitoria-Gasteiz (1884) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (1887) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Vitoria-Gasteiz (1890) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Bernedo (214) ⚠️ | Bernedo › Montaña Alavesa | 2 |
| Bois de Valdegovía / Gaubea (14) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Forêt de Vitoria-Gasteiz (1893) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 2 |
| Forêt de Arratzua-Ubarrundia (611) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Forêt de Arratzua-Ubarrundia (613) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 2 |
| Bois de Valdegovía / Gaubea (24) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Bois de Valdegovía / Gaubea (25) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Bois de Valdegovía / Gaubea (32) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Bois de Valdegovía / Gaubea (39) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Bois de Valdegovía / Gaubea (45) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 2 |
| Florida parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Gazalbideko parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Angel Saenz de Ugarte margolariaren parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Abendaño ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (2) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Armentiako zelaiak ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Aresketamendi ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Kaltzadazarreko hariztia ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (6) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (9) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Iruraiz-Gauna ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Zigoitia ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Parque San Ginés ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Parc de Vitoria-Gasteiz (13) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (15) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (17) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Amurrio (3) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Parc de Vitoria-Gasteiz (21) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (23) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Maurice Ravel lorategia ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Maria Maeztu parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (9) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Peñacerrada-Urizaharra ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Valdegovía / Gaubea (4) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Peñacerrada-Urizaharra (2) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Oyón-Oion ⚠️ | Oyón-Oion › Rioja Alavesa | 1 |
| Forêt de Oyón-Oion (2) ⚠️ | Oyón-Oion › Rioja Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (3) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Lagrán (5) ⚠️ | Lagrán › Montaña Alavesa | 1 |
| Forêt de Lagrán (7) ⚠️ | Lagrán › Montaña Alavesa | 1 |
| Forêt de Laguardia ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Amurrio (10) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Amurrio (11) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Parc de Vitoria-Gasteiz (27) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (11) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (12) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (15) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (18) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (31) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (19) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (35) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (36) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (40) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (41) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (42) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Asparrena (3) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Parc de Vitoria-Gasteiz (44) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (47) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (52) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de San Millán / Donemiliaga (6) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Valdegovía / Gaubea (19) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Biñasperi parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (64) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (25) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (31) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Iruña Oka / Iruña de Oca ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (36) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (38) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (40) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (46) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (54) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (58) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parque Río Grande ⚠️ | Oyón-Oion › Rioja Alavesa | 1 |
| Forêt de Barrundia (14) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (24) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (32) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (35) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (39) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Arratzua-Ubarrundia ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Parc de Vitoria-Gasteiz (83) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (85) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Laudio / Llodio (3) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Barrundia (71) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (72) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (90) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (94) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (9) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (80) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (103) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (120) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (121) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Elburgo / Burgelu (15) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Barrundia (124) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (137) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (139) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arraia-Maeztu (2) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (3) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Parc de Vitoria-Gasteiz (86) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Elburgo / Burgelu (21) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Barrundia (140) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Bois de Urkabustaiz ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 1 |
| Forêt de Urkabustaiz (6) ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 1 |
| Bois de Ayala / Aiara (2) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Parc de Vitoria-Gasteiz (92) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arraia-Maeztu (8) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Atxuriko partzuergoa (5) ⚠️ | Atxuriko partzuergoa › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (11) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Iturrietako partzuergoa (12) ⚠️ | Iturrietako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (12) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Iturrietako partzuergoa (18) ⚠️ | Iturrietako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Gipuzkoarro-Nazazarrako partzuergoa (5) ⚠️ | Gipuzkoarro-Nazazarrako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (19) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (5) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (7) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (13) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (3) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Arratzua-Ubarrundia (13) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (14) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (15) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (20) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (21) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (26) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (27) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (29) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (34) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (36) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (42) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Elburgo / Burgelu (27) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Arratzua-Ubarrundia (52) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (55) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Elburgo / Burgelu (35) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Arratzua-Ubarrundia (65) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (71) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Barrundia (162) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (171) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (212) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (215) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (218) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (222) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (224) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (228) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (241) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (244) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (245) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (256) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (271) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (277) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (3) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (5) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (289) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (299) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (38) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (42) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (10) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Barrundia (302) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (303) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (305) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (20) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (18) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (7) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (25) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Barrundia (310) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Barrundia (316) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (28) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (30) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (43) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (44) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (46) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (48) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (49) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (51) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (52) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (155) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (166) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (169) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (174) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (175) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (176) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (180) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (182) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Agurain / Salvatierra (14) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (62) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (29) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (18) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (19) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (27) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (28) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (68) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (69) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (71) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (37) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (39) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Arratzua-Ubarrundia (76) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (204) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Agurain / Salvatierra (49) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (56) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (61) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (63) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (64) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (79) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (79) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Aramaio (4) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Laguardia (3) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Agurain / Salvatierra (85) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (86) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (213) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Legutio (7) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (10) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (20) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (23) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (24) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (27) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Zalduondo (5) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (88) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Zalduondo (6) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Zalduondo (7) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (90) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Zalduondo (9) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Zalduondo (11) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Zalduondo (12) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Zalduondo (16) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (96) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (96) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de Agurain / Salvatierra (98) ⚠️ | Agurain / Salvatierra › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (105) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (107) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (112) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (23) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (145) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (30) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (155) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (32) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (37) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Legutio (36) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (37) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (39) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (43) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (47) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (51) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Iruraiz-Gauna (66) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Asparrena (40) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (43) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (46) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (174) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (175) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (183) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (184) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (186) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (189) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (198) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (199) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (203) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (213) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (214) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (217) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (222) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (227) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Elburgo / Burgelu (51) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (55) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (20) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (80) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (82) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Harana / Valle de Arana ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 1 |
| Forêt de Harana / Valle de Arana (4) ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 1 |
| Forêt de Harana / Valle de Arana (14) ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 1 |
| Forêt de Iruña Oka / Iruña de Oca (12) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (21) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (23) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (24) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (26) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (29) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (30) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Arraia-Maeztu (23) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (34) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (230) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (237) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (240) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Iruraiz-Gauna (85) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Parc de Vitoria-Gasteiz (105) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (79) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (80) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (47) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (49) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (50) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (51) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Alegría-Dulantzi (24) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (60) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (244) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (57) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Laguardia (10) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Lantarón (9) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Forêt de Erriberagoitia / Ribera Alta (11) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Erriberagoitia / Ribera Alta (12) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Iruraiz-Gauna (90) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (47) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (50) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (95) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (56) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (96) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (99) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (67) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (69) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (104) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (107) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (75) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Iruraiz-Gauna (113) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Alegría-Dulantzi (63) ⚠️ | Alegría-Dulantzi › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (233) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (70) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (73) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de San Millán / Donemiliaga (234) ⚠️ | San Millán / Donemiliaga › Llanada Alavesa | 1 |
| Forêt de Asparrena (78) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Zalduondo (20) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Arraia-Maeztu (89) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Asparrena (110) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Valdegovía / Gaubea (22) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Asparrena (113) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (119) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Asparrena (125) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Jose Maria Egiluz parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Asparrena (156) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (277) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (296) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (315) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (345) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (362) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (379) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (382) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Añana (5) ⚠️ | Añana › Cuadrilla de Añana | 1 |
| Forêt de Añana (17) ⚠️ | Añana › Cuadrilla de Añana | 1 |
| Forêt de Añana (20) ⚠️ | Añana › Cuadrilla de Añana | 1 |
| Forêt de Añana (24) ⚠️ | Añana › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (408) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arraia-Maeztu (91) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (92) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (100) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (106) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Aramaio (13) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (118) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (119) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (126) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (127) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (136) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Parc de Vitoria-Gasteiz (130) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (138) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Parc de Vitoria-Gasteiz (139) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Bernedo (24) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Bernedo (25) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Bernedo (26) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (148) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (149) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (152) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (153) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (166) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (169) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Laguardia (12) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Laguardia (18) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Laguardia (37) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (423) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (427) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zigoitia (5) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (18) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (19) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (21) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (22) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (24) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (484) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Buradon Gatzaga parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| san justo ⚠️ | Oyón-Oion › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (512) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zuia (10) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (12) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (180) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Zuia (37) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (41) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (42) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Ramon Fernandez de Pierola Apeizpikuaren lorategiak ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Zona entrenamiento LarpNorte ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Aramaio (29) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (30) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (545) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zigoitia (32) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (33) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (37) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (41) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (44) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (50) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (73) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (550) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (551) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Laudio / Llodio (5) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Zuia (60) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (63) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (82) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (92) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (231) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (239) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (250) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Legutio (64) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (65) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (70) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Moreda de Álava / Moreda Araba (6) ⚠️ | Moreda de Álava / Moreda Araba › Rioja Alavesa | 1 |
| Forêt de Moreda de Álava / Moreda Araba (13) ⚠️ | Moreda de Álava / Moreda Araba › Rioja Alavesa | 1 |
| Forêt de Zuia (104) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (120) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (125) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (281) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Urkabustaiz (15) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (138) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Urkabustaiz (26) ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (142) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (152) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (155) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (166) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (174) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (177) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (83) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (180) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Txistulari Parkea ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Zigoitia (87) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (124) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (132) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (142) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (157) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (184) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (191) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (208) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (565) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (568) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (578) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (82) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (83) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (89) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (93) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (97) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (139) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (141) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (142) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (201) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (211) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Parc de Amurrio (8) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Parc de Amurrio (9) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Legutio (158) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (164) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (169) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (175) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (183) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (245) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (247) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (255) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (267) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (282) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (289) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (299) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (303) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (316) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (327) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (343) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (345) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (346) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (353) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Arraia-Maeztu (303) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (351) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (594) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Bernedo (61) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Zigoitia (365) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (371) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (373) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (378) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (44) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (48) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (91) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (607) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Leza (3) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Laguardia (47) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Leza (10) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Lapuebla de Labarca (2) ⚠️ | Lapuebla de Labarca › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (618) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Urkabustaiz (45) ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (217) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (627) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (93) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (94) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (405) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (417) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (427) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (439) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (444) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (455) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (225) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (239) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (243) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (251) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (258) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (263) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (267) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (285) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (288) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (670) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Iruña Oka / Iruña de Oca (53) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Zuia (326) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (336) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (341) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Laguardia (64) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Leza (34) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Bernedo (67) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Bernedo (84) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Laguardia (142) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Leza (46) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (17) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (26) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (34) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (7) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Bernedo (106) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Aramaio (54) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (64) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (73) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (76) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Elburgo / Burgelu (83) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (699) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arraia-Maeztu (360) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (361) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (372) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (375) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Arraia-Maeztu (379) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Bernedo (138) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Elvillar / Bilar (9) ⚠️ | Elvillar / Bilar › Rioja Alavesa | 1 |
| Forêt de Elvillar / Bilar (17) ⚠️ | Elvillar / Bilar › Rioja Alavesa | 1 |
| Forêt de Laguardia (150) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Laguardia (168) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Laguardia (181) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Aramaio (89) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Aramaio (92) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (360) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (361) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Amurrio (28) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Amurrio (29) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Zigoitia (466) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (369) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (468) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (469) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (385) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (401) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (422) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (481) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (482) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (487) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (499) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (504) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (508) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (101) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (210) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (211) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (212) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (703) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (706) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (710) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (720) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Okondo (5) ⚠️ | Okondo › Cuadrilla de Ayala | 1 |
| Forêt de Okondo (6) ⚠️ | Okondo › Cuadrilla de Ayala | 1 |
| Forêt de Laudio / Llodio (11) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Laudio / Llodio (15) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Laudio / Llodio (20) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Laudio / Llodio (22) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Laudio / Llodio (25) ⚠️ | Laudio / Llodio › Cuadrilla de Ayala | 1 |
| Forêt de Zigoitia (537) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (561) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (571) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (572) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (595) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (596) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (729) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Legutio (218) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (606) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (607) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (611) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (619) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Erriberagoitia / Ribera Alta (18) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (734) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (735) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Bernedo (173) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Zuia (440) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (441) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (448) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (474) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (484) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (486) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (491) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Urkabustaiz (84) ⚠️ | Urkabustaiz › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (737) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (740) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (741) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (134) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (219) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (664) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (666) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (667) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (682) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Lantarón (23) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (762) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (797) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Iruña Oka / Iruña de Oca (102) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (115) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Zuia (499) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Amurrio (34) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Valdegovía / Gaubea (26) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Valdegovía / Gaubea (32) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Valdegovía / Gaubea (40) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Valdegovía / Gaubea (46) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (807) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (809) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Elburgo / Burgelu (95) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (100) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (824) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (139) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Elvillar / Bilar (25) ⚠️ | Elvillar / Bilar › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (836) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (840) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (844) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Campezo / Kanpezu (73) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (104) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (133) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (146) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (151) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Villabuena de Álava / Eskuernaga (10) ⚠️ | Villabuena de Álava / Eskuernaga › Rioja Alavesa | 1 |
| Forêt de Campezo / Kanpezu (190) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (192) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Harana / Valle de Arana (62) ⚠️ | Harana / Valle de Arana › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (872) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (915) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (928) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (940) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (948) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (959) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (960) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (967) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (971) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (972) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Bernedo (177) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Erriberagoitia / Ribera Alta (31) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (121) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (17) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (18) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Campezo / Kanpezu (215) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Campezo / Kanpezu (231) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Forêt de Iruña Oka / Iruña de Oca (151) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (162) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Iruña Oka / Iruña de Oca (163) ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Erriberagoitia / Ribera Alta (54) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Zigoitia (703) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (733) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (743) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (776) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (806) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (807) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (825) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (847) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (856) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (861) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (882) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (895) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (900) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (916) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (987) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (162) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (172) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (925) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (932) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (935) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (939) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (988) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1001) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1013) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1028) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1032) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1040) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1045) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1047) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1048) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1062) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1067) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1103) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1108) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1111) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1123) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1130) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (1011) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1031) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1034) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1060) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1072) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1086) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1132) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1145) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Aramaio (94) ⚠️ | Aramaio › Estribaciones del Gorbea | 1 |
| Forêt de Erriberagoitia / Ribera Alta (85) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Erriberagoitia / Ribera Alta (99) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Ayala / Aiara (14) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Ayala / Aiara (17) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Ayala / Aiara (20) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Ayala / Aiara (21) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Ayala / Aiara (25) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Iturrietako partzuergoa (21) ⚠️ | Iturrietako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Iturrietako partzuergoa (23) ⚠️ | Iturrietako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Iturrietako partzuergoa (69) ⚠️ | Iturrietako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (20) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (23) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (36) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Entziako partzuergoa (54) ⚠️ | Entziako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Gipuzkoarro-Nazazarrako partzuergoa (24) ⚠️ | Gipuzkoarro-Nazazarrako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Gipuzkoarro-Nazazarrako partzuergoa (28) ⚠️ | Gipuzkoarro-Nazazarrako partzuergoa › Montaña Alavesa | 1 |
| Forêt de Atxuriko partzuergoa (56) ⚠️ | Atxuriko partzuergoa › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (44) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (47) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (57) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (68) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (72) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (77) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Peñacerrada-Urizaharra (78) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1155) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zuia (520) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Parc de Ayala / Aiara (3) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Labastida / Bastida (11) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1182) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1183) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Armiñón (24) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (31) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (16) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (22) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (34) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (35) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Armiñón (36) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Arantzabal parkea ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Erriberagoitia / Ribera Alta (108) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Erriberagoitia / Ribera Alta (109) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (1242) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1256) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1258) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (204) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1159) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1160) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (216) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (225) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (232) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (247) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (269) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (270) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (231) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (238) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (242) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (243) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (262) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (274) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (346) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (360) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1191) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Ayala / Aiara (26) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Vitoria-Gasteiz (1270) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zigoitia (1203) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1237) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1248) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1264) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1266) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1268) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1308) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1329) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1346) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Parc de Artziniega (2) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Forêt de Berantevilla (14) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Zambrana (36) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Zambrana (40) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Zambrana (42) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (61) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (65) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (66) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (68) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (84) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (95) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (129) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Arratzua-Ubarrundia (373) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Parc de Arratzua-Ubarrundia ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (399) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (400) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (1283) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (415) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (422) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (427) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (434) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (473) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Berantevilla (156) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (55) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (197) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (199) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (235) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Zambrana (83) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (266) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Barrundia (352) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1303) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1307) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zambrana (126) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Leza (58) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Leza (59) ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Labastida / Bastida (34) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Forêt de Labastida / Bastida (36) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1362) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Elciego ⚠️ | Elciego › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1377) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1394) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1409) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1417) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1427) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1430) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1454) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Bois de Artziniega ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Leza ⚠️ | Leza › Rioja Alavesa | 1 |
| Forêt de Ayala / Aiara (32) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Artziniega (17) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Forêt de Artziniega (18) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Forêt de Artziniega (19) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Erriberagoitia / Ribera Alta (5) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Bois de Kuartango (7) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Kuartango (16) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Kuartango (19) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Kuartango (20) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Kuartango (22) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Kuartango (26) ⚠️ | Kuartango › Cuadrilla de Añana | 1 |
| Bois de Lantarón (8) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Bois de Lantarón (11) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Parc de Yécora / Iekora ⚠️ | Yécora / Iekora › Rioja Alavesa | 1 |
| Forêt de Berantevilla (277) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (95) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (106) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (107) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Parc de Vitoria-Gasteiz (163) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1543) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1579) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1622) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1651) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1670) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Berantevilla (286) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (1673) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1676) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1679) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Ribera Baja / Erriberabeitia (111) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Bois de Bernedo ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Bernedo (179) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1726) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1767) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1769) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Laguardia (203) ⚠️ | Laguardia › Rioja Alavesa | 1 |
| Forêt de Bernedo (183) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Bernedo (205) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Bois de Labastida / Bastida (4) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Labastida / Bastida (12) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Labastida / Bastida (17) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Labastida / Bastida (21) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Labastida / Bastida (24) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Labastida / Bastida (28) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1777) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Berantevilla (310) ⚠️ | Berantevilla › Cuadrilla de Añana | 1 |
| Forêt de Arratzua-Ubarrundia (531) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (534) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (576) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Arratzua-Ubarrundia (577) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (1785) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Ribera Baja / Erriberabeitia (146) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (175) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (177) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (178) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (180) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (190) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (212) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (232) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (246) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Ribera Baja / Erriberabeitia (259) ⚠️ | Ribera Baja / Erriberabeitia › Cuadrilla de Añana | 1 |
| Forêt de Elburgo / Burgelu (147) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Forêt de Barrundia (367) ⚠️ | Barrundia › Llanada Alavesa | 1 |
| Forêt de Elburgo / Burgelu (159) ⚠️ | Elburgo / Burgelu › Llanada Alavesa | 1 |
| Bois de Erriberagoitia / Ribera Alta (15) ⚠️ | Erriberagoitia / Ribera Alta › Cuadrilla de Añana | 1 |
| Jardines del Agua ⚠️ | Iruña Oka / Iruña de Oca › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (1809) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1837) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Piñoda ⚠️ | Navaridas › Rioja Alavesa | 1 |
| Bois de Ayala / Aiara (6) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Bois de Valdegovía / Gaubea (11) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Valdegovía / Gaubea (51) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Bois de Artziniega (3) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Artziniega (4) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Artziniega (5) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Artziniega (8) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Artziniega (11) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Forêt de Legutio (301) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (1853) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Bois de Labastida / Bastida (35) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Zambrana (23) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Bois de Labastida / Bastida (50) ⚠️ | Labastida / Bastida › Rioja Alavesa | 1 |
| Bois de Zambrana (27) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (1858) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Arratzua-Ubarrundia (589) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zalduondo (23) ⚠️ | Zalduondo › Llanada Alavesa | 1 |
| Forêt de Legutio (305) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Iruraiz-Gauna (124) ⚠️ | Iruraiz-Gauna › Llanada Alavesa | 1 |
| Forêt de Asparrena (164) ⚠️ | Asparrena › Llanada Alavesa | 1 |
| Forêt de Arraia-Maeztu (394) ⚠️ | Arraia-Maeztu › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1867) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1375) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zuia (543) ⚠️ | Zuia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (310) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (312) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Bernedo (209) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Vitoria-Gasteiz (1870) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zigoitia (1384) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Peñacerrada-Urizaharra (86) ⚠️ | Peñacerrada-Urizaharra › Montaña Alavesa | 1 |
| Forêt de Bernedo (212) ⚠️ | Bernedo › Montaña Alavesa | 1 |
| Forêt de Amurrio (43) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Forêt de Arratzua-Ubarrundia (599) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1399) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Legutio (317) ⚠️ | Legutio › Estribaciones del Gorbea | 1 |
| Forêt de Vitoria-Gasteiz (1876) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1877) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1881) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Zigoitia (1413) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Zigoitia (1417) ⚠️ | Zigoitia › Estribaciones del Gorbea | 1 |
| Forêt de Armiñón (159) ⚠️ | Armiñón › Cuadrilla de Añana | 1 |
| Forêt de Arratzua-Ubarrundia (607) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Lantarón (63) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Forêt de Lantarón (64) ⚠️ | Lantarón › Cuadrilla de Añana | 1 |
| Forêt de Berantevilla (319) ⚠️ | Zambrana › Cuadrilla de Añana | 1 |
| Forêt de Vitoria-Gasteiz (1885) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1886) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Forêt de Vitoria-Gasteiz (1888) ⚠️ | Vitoria-Gasteiz › Cuadrilla de Vitoria | 1 |
| Bois de Artziniega (12) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Valdegovía / Gaubea (15) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Arratzua-Ubarrundia (612) ⚠️ | Arratzua-Ubarrundia › Estribaciones del Gorbea | 1 |
| Forêt de Campezo / Kanpezu (246) ⚠️ | Campezo / Kanpezu › Montaña Alavesa | 1 |
| Bois de Amurrio (2) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Bois de Ayala / Aiara (12) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Bois de Ayala / Aiara (13) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Bois de Ayala / Aiara (14) ⚠️ | Ayala / Aiara › Cuadrilla de Ayala | 1 |
| Forêt de Amurrio (48) ⚠️ | Amurrio › Cuadrilla de Ayala | 1 |
| Bois de Valdegovía / Gaubea (26) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Bois de Valdegovía / Gaubea (36) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Valdegovía / Gaubea (82) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Bois de Valdegovía / Gaubea (41) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Bois de Valdegovía / Gaubea (43) ⚠️ | Valdegovía / Gaubea › Cuadrilla de Añana | 1 |
| Forêt de Artziniega (26) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |
| Bois de Artziniega (15) ⚠️ | Artziniega › Cuadrilla de Ayala | 1 |

8 548 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 10033 parc(s) hors de la fenêtre 10–125 cellules (9958 trop petit(s), 75 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 579 |
| airport | 142 |
| prison | 26 |
| **Total déclaré** | **747** |
| dont dans une zone de ce territoire | 747 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Vitoria-Gasteiz | 461 |
| Bernedo | 260 |
| Iruña Oka / Iruña de Oca | 26 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
