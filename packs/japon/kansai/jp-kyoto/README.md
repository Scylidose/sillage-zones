# Kyoto

Pack `jp-kyoto` · version 1.1.0 · grille 200 m · Japon › Kansai

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 30 783 |
| dont restreintes (aéroport, militaire, prison) | 16 |
| dont sans chemin (aucune voie à moins de 60 m) | 278 |
| dont en forêt, sans chemin non plus | 8 872 |
| dont traversées par un cours d'eau, sans chemin non plus | 31 |
| Cellules retirées par le masque d'eau | 198 |
| Villes | 11 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 3 067 |
| Repères pratiques | 13 938 |
| Lignes de transport en commun | 458 |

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

## Villes (11)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ukyō Ward | 10 946 | 45 | 10 901 | 0 | **10 901** | 79 (1 %) | 259 |
| Sakyō Ward | 9 251 | 15 | 9 236 | 0 | **9 236** |  | 490 |
| Kita Ward | 3 554 | 10 | 3 544 | 0 | **3 544** | 198 (6 %) | 164 |
| Fushimi Ward | 2 297 | 66 | 2 231 | 0 | **2 231** | 1 (0 %) | 758 |
| Nishikyo Ward | 2 211 | 25 | 2 186 | 7 | **2 179** |  | 305 |
| Yamashina Ward | 1 066 | 3 | 1 063 | 3 | **1 060** |  | 233 |
| Minami Ward | 587 | 26 | 561 | 6 | **555** |  | 114 |
| Higashiyama Ward | 278 | 3 | 275 | 0 | **275** |  | 402 |
| Nakagyo Ward | 275 | 1 | 274 | 0 | **274** |  | 69 |
| Kamigyō Ward | 265 | 1 | 264 | 0 | **264** |  | 146 |
| Shimogyo Ward | 251 | 3 | 248 | 0 | **248** |  | 90 |

## Parcs (3067)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Forêt de Sakyō Ward (293) ⚠️ | Sakyō Ward | 3 344 |
| Bois de Ukyō Ward (75) ⚠️ | Ukyō Ward | 3 111 |
| Bois de Ukyō Ward (76) ⚠️ | Ukyō Ward | 1 467 |
| Bois de Sakyō Ward (80) ⚠️ | Sakyō Ward | 1 365 |
| Bois de Ukyō Ward (74) ⚠️ | Ukyō Ward | 1 249 |
| Bois de Kita Ward (31) ⚠️ | Kita Ward | 1 109 |
| Forêt de Ukyō Ward (130) ⚠️ | Ukyō Ward | 1 078 |
| Forêt de Sakyō Ward (292) ⚠️ | Sakyō Ward | 918 |
| Bois de Ukyō Ward (71) ⚠️ | Ukyō Ward | 642 |
| Bois de Nishikyo Ward (72) ⚠️ | Nishikyo Ward | 553 |
| Bois de Ukyō Ward (73) ⚠️ | Ukyō Ward | 493 |
| Bois de Nishikyo Ward (79) ⚠️ | Nishikyo Ward | 487 |
| Bois de Sakyō Ward (79) ⚠️ | Sakyō Ward | 476 |
| Forêt de Sakyō Ward (296) ⚠️ | Sakyō Ward | 429 |
| Bois de Fushimi Ward (78) ⚠️ | Fushimi Ward | 416 |
| Bois de Ukyō Ward ⚠️ | Ukyō Ward | 400 |
| Bois de Ukyō Ward (77) ⚠️ | Ukyō Ward | 395 |
| Bois de Ukyō Ward (70) ⚠️ | Ukyō Ward | 306 |
| Bois de Ukyō Ward (2) ⚠️ | Ukyō Ward | 296 |
| Bois de Ukyō Ward (72) ⚠️ | Ukyō Ward | 230 |
| Bois de Ukyō Ward (38) ⚠️ | Ukyō Ward | 225 |
| Bois de Nishikyo Ward (73) ⚠️ | Nishikyo Ward | 214 |
| Forêt de Fushimi Ward (479) ⚠️ | Fushimi Ward | 178 |
| Bois de Sakyō Ward (25) ⚠️ | Sakyō Ward | 174 |
| Bois de Sakyō Ward (81) ⚠️ | Sakyō Ward | 173 |
| Forêt de Yamashina Ward (148) ⚠️ | Yamashina Ward | 171 |
| Bois de Sakyō Ward (78) ⚠️ | Sakyō Ward | 138 |
| Bois de Ukyō Ward (69) ⚠️ | Ukyō Ward | 132 |
| Bois de Sakyō Ward | Sakyō Ward | 86 |
| Forêt de Ukyō Ward (132) | Ukyō Ward | 75 |
| Forêt de Kita Ward (7) | Kita Ward | 69 |
| Forêt de Yamashina Ward | Yamashina Ward | 68 |
| Forêt de Fushimi Ward (480) | Fushimi Ward | 67 |
| Forêt de Yamashina Ward (147) | Yamashina Ward | 64 |
| Bois de Sakyō Ward (85) | Sakyō Ward | 60 |
| Bois de Sakyō Ward (86) | Sakyō Ward | 60 |
| Bois de Sakyō Ward (2) | Sakyō Ward | 57 |
| Forêt de Sakyō Ward (295) | Sakyō Ward | 51 |
| Forêt de Kita Ward (65) | Kita Ward | 45 |
| Forêt de Sakyō Ward (130) | Sakyō Ward | 41 |
| Forêt de Yamashina Ward (149) | Yamashina Ward | 41 |
| Kyoto Imperial Palace Park | Kamigyō Ward | 40 |
| Bois de Ukyō Ward (3) | Ukyō Ward | 39 |
| Forêt de Ukyō Ward (84) | Ukyō Ward | 39 |
| Forêt de Ukyō Ward (75) | Ukyō Ward | 37 |
| Forêt de Higashiyama Ward | Higashiyama Ward | 30 |
| Bois de Ukyō Ward (39) | Ukyō Ward | 28 |
| Bois de Nishikyo Ward (59) | Nishikyo Ward | 23 |
| Bois de Sakyō Ward (77) | Sakyō Ward | 22 |
| Forêt de Ukyō Ward (73) | Ukyō Ward | 21 |
| Forêt de Ukyō Ward (79) | Ukyō Ward | 21 |
| Forêt de Sakyō Ward (48) | Sakyō Ward | 18 |
| Forêt de Ukyō Ward (83) | Ukyō Ward | 18 |
| Forêt de Fushimi Ward (482) | Fushimi Ward | 17 |
| Bois de Ukyō Ward (36) | Ukyō Ward | 16 |
| Forêt de Yamashina Ward (26) | Yamashina Ward | 15 |
| Forêt de Higashiyama Ward (7) | Higashiyama Ward | 14 |
| Forêt de Sakyō Ward (289) | Sakyō Ward | 13 |
| Bois de Nishikyo Ward (76) | Nishikyo Ward | 13 |
| Forêt de Nishikyo Ward (4) | Nishikyo Ward | 12 |
| Forêt de Fushimi Ward (223) | Fushimi Ward | 12 |
| Forêt de Sakyō Ward ⚠️ | Sakyō Ward | 9 |
| Forêt de Sakyō Ward (13) ⚠️ | Sakyō Ward | 9 |
| Forêt de Ukyō Ward (81) ⚠️ | Ukyō Ward | 9 |
| Bois de Nishikyo Ward ⚠️ | Nishikyo Ward | 8 |
| Forêt de Ukyō Ward (80) ⚠️ | Ukyō Ward | 8 |
| Nishikyogoku Athletic Park ⚠️ | Ukyō Ward | 7 |
| Forêt de Yamashina Ward (48) ⚠️ | Yamashina Ward | 7 |
| Forêt de Sakyō Ward (286) ⚠️ | Sakyō Ward | 7 |
| Bois de Sakyō Ward (83) ⚠️ | Sakyō Ward | 7 |
| Forêt de Kita Ward ⚠️ | Kita Ward | 6 |
| 雙ヶ岡 ⚠️ | Ukyō Ward | 6 |
| Forêt de Kita Ward (5) ⚠️ | Kita Ward | 6 |
| Bois de Kita Ward ⚠️ | Kita Ward | 6 |
| Forêt de Ukyō Ward (74) ⚠️ | Ukyō Ward | 6 |
| Forêt de Ukyō Ward (82) ⚠️ | Ukyō Ward | 6 |
| 横大路運動公園 ⚠️ | Fushimi Ward | 6 |
| Bois de Nishikyo Ward (57) ⚠️ | Nishikyo Ward | 6 |
| Forêt de Yamashina Ward (46) ⚠️ | Yamashina Ward | 6 |
| Parc de Fushimi Ward (73) ⚠️ | Fushimi Ward | 6 |
| Forêt de Yamashina Ward (14) ⚠️ | Yamashina Ward | 5 |
| Forêt de Ukyō Ward (131) ⚠️ | Ukyō Ward | 5 |
| Forêt de Nishikyo Ward (162) ⚠️ | Nishikyo Ward | 5 |
| Bois de Kamigyō Ward (20) ⚠️ | Kamigyō Ward | 4 |
| 宝ヶ池運動公園 ⚠️ | Sakyō Ward | 4 |
| Umekōji Park ⚠️ | Shimogyo Ward | 4 |
| Bois de Nishikyo Ward (11) ⚠️ | Nishikyo Ward | 4 |
| Forêt de Fushimi Ward (29) ⚠️ | Fushimi Ward | 4 |
| Forêt de Fushimi Ward (30) ⚠️ | Fushimi Ward | 4 |
| Forêt de Fushimi Ward (37) ⚠️ | Fushimi Ward | 4 |
| Forêt de Fushimi Ward (59) ⚠️ | Fushimi Ward | 4 |
| Forêt de Fushimi Ward (92) ⚠️ | Fushimi Ward | 4 |
| Bois de Sakyō Ward (26) ⚠️ | Sakyō Ward | 4 |
| Forêt de Fushimi Ward (258) ⚠️ | Fushimi Ward | 4 |
| Forêt de Nishikyo Ward (141) ⚠️ | Nishikyo Ward | 4 |
| 桂川緑地久我橋東詰公園 ⚠️ | Minami Ward | 4 |
| Bois de Yamashina Ward ⚠️ | Yamashina Ward | 3 |
| Forêt de Kita Ward (6) ⚠️ | Kita Ward | 3 |
| Forêt de Yamashina Ward (3) ⚠️ | Yamashina Ward | 3 |
| Forêt de Sakyō Ward (16) ⚠️ | Sakyō Ward | 3 |
| Forêt de Fushimi Ward (9) ⚠️ | Fushimi Ward | 3 |
| Forêt de Fushimi Ward (93) ⚠️ | Fushimi Ward | 3 |
| Forêt de Ukyō Ward (46) ⚠️ | Ukyō Ward | 3 |
| Bois de Sakyō Ward (46) ⚠️ | Sakyō Ward | 3 |
| Bois de Ukyō Ward (37) ⚠️ | Ukyō Ward | 3 |
| Forêt de Fushimi Ward (244) ⚠️ | Fushimi Ward | 3 |
| Bois de Nishikyo Ward (64) ⚠️ | Nishikyo Ward | 3 |
| Forêt de Sakyō Ward (287) ⚠️ | Sakyō Ward | 3 |
| Tadasu no Mori ⚠️ | Sakyō Ward | 3 |
| Bois de Kamigyō Ward (33) ⚠️ | Kamigyō Ward | 3 |
| 洛西浄化センター公園 ⚠️ | Fushimi Ward | 3 |
| Bois de Nishikyo Ward (80) ⚠️ | Nishikyo Ward | 3 |
| Arashiyama Bamboo Grove ⚠️ | Ukyō Ward | 3 |
| Forêt de Yamashina Ward (150) ⚠️ | Yamashina Ward | 3 |
| Forêt de Kita Ward (2) ⚠️ | Kita Ward | 2 |
| Forêt de Sakyō Ward (2) ⚠️ | Sakyō Ward | 2 |
| Forêt de Nishikyo Ward ⚠️ | Nishikyo Ward | 2 |
| Maruyama Park ⚠️ | Higashiyama Ward | 2 |
| Forêt de Ukyō Ward (3) ⚠️ | Ukyō Ward | 2 |
| Bois de Kamigyō Ward (5) ⚠️ | Kamigyō Ward | 2 |
| Bois de Kamigyō Ward (16) ⚠️ | Kamigyō Ward | 2 |
| Bois de Sakyō Ward (8) ⚠️ | Sakyō Ward | 2 |
| Bois de Nishikyo Ward (12) ⚠️ | Nishikyo Ward | 2 |
| Bois de Kita Ward (5) ⚠️ | Kita Ward | 2 |
| 岩倉東公園 ⚠️ | Sakyō Ward | 2 |
| Forêt de Fushimi Ward (19) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (35) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (36) ⚠️ | Fushimi Ward | 2 |
| 嵐山東公園 ⚠️ | Nishikyo Ward | 2 |
| Forêt de Ukyō Ward (16) ⚠️ | Ukyō Ward | 2 |
| Arashiyama Park ⚠️ | Ukyō Ward | 2 |
| Forêt de Fushimi Ward (135) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (147) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (148) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (160) ⚠️ | Fushimi Ward | 2 |
| Forêt de Kita Ward (45) ⚠️ | Kita Ward | 2 |
| 鴨川公園 (8) ⚠️ | Sakyō Ward | 2 |
| 伏見北堀公園 ⚠️ | Fushimi Ward | 2 |
| Forêt de Higashiyama Ward (257) ⚠️ | Higashiyama Ward | 2 |
| Forêt de Higashiyama Ward (265) ⚠️ | Higashiyama Ward | 2 |
| 東山自然緑地 ⚠️ | Yamashina Ward | 2 |
| Forêt de Fushimi Ward (206) ⚠️ | Fushimi Ward | 2 |
| 宝ヶ池　北公園 ⚠️ | Sakyō Ward | 2 |
| Forêt de Yamashina Ward (43) ⚠️ | Yamashina Ward | 2 |
| Forêt de Fushimi Ward (233) ⚠️ | Fushimi Ward | 2 |
| Forêt de Fushimi Ward (236) ⚠️ | Fushimi Ward | 2 |
| Bois de Kita Ward (20) ⚠️ | Kita Ward | 2 |
| Forêt de Yamashina Ward (145) ⚠️ | Yamashina Ward | 2 |
| Bois de Kamigyō Ward (34) ⚠️ | Kamigyō Ward | 2 |
| 児童広場 ⚠️ | Kamigyō Ward | 2 |
| Forêt de Kita Ward (62) ⚠️ | Kita Ward | 2 |
| Funaokayama Park ⚠️ | Kita Ward | 2 |
| Bois de Kamigyō Ward (37) ⚠️ | Kamigyō Ward | 2 |
| Forêt de Fushimi Ward ⚠️ | Fushimi Ward | 1 |
| Forêt de Sakyō Ward (4) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (7) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (8) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (9) ⚠️ | Sakyō Ward | 1 |
| Forêt de Nishikyo Ward (2) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Sakyō Ward (12) ⚠️ | Sakyō Ward | 1 |
| Forêt de Ukyō Ward (2) ⚠️ | Ukyō Ward | 1 |
| Forêt de Fushimi Ward (2) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (4) ⚠️ | Fushimi Ward | 1 |
| Bois de Shimogyo Ward ⚠️ | Shimogyo Ward | 1 |
| Forêt de Shimogyo Ward ⚠️ | Shimogyo Ward | 1 |
| Bois de Ukyō Ward (28) ⚠️ | Ukyō Ward | 1 |
| Bois de Kamigyō Ward (7) ⚠️ | Kamigyō Ward | 1 |
| Bois de Kamigyō Ward (8) ⚠️ | Kamigyō Ward | 1 |
| Bois de Kamigyō Ward (10) ⚠️ | Kamigyō Ward | 1 |
| Bois de Kamigyō Ward (13) ⚠️ | Kamigyō Ward | 1 |
| Bois de Kamigyō Ward (19) ⚠️ | Kamigyō Ward | 1 |
| Kotoku Park ⚠️ | Nakagyo Ward | 1 |
| 柊野運動公園 ⚠️ | Kita Ward | 1 |
| 上堀川公園 ⚠️ | Kita Ward | 1 |
| 大宮交通公園 ⚠️ | Kita Ward | 1 |
| 松田公園 ⚠️ | Kita Ward | 1 |
| 紫明せせらぎ第二公園 ⚠️ | Kita Ward | 1 |
| 松賀茂児童公園 ⚠️ | Sakyō Ward | 1 |
| Bois de Nishikyo Ward (4) ⚠️ | Nishikyo Ward | 1 |
| Bois de Nishikyo Ward (8) ⚠️ | Nishikyo Ward | 1 |
| Bois de Nishikyo Ward (14) ⚠️ | Nishikyo Ward | 1 |
| Bois de Nishikyo Ward (19) ⚠️ | Nishikyo Ward | 1 |
| Parc de Ukyō Ward (3) ⚠️ | Ukyō Ward | 1 |
| 鷺公園 ⚠️ | Sakyō Ward | 1 |
| Parc de Ukyō Ward (4) ⚠️ | Ukyō Ward | 1 |
| 宮の森公園 ⚠️ | Minami Ward | 1 |
| Parc de Minami Ward (5) ⚠️ | Minami Ward | 1 |
| 火打形公園 ⚠️ | Minami Ward | 1 |
| 原谷中央公園 ⚠️ | Kita Ward | 1 |
| 上鳥羽公園 ⚠️ | Minami Ward | 1 |
| Forêt de Nishikyo Ward (9) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Ukyō Ward (9) ⚠️ | Ukyō Ward | 1 |
| Forêt de Kita Ward (16) ⚠️ | Kita Ward | 1 |
| Bois de Sakyō Ward (16) ⚠️ | Sakyō Ward | 1 |
| 西陣児童公園 ⚠️ | Kamigyō Ward | 1 |
| Forêt de Kamigyō Ward (5) ⚠️ | Kamigyō Ward | 1 |
| Forêt de Kamigyō Ward (9) ⚠️ | Kamigyō Ward | 1 |
| Forêt de Yamashina Ward (4) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (15) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (16) ⚠️ | Fushimi Ward | 1 |
| Forêt de Yamashina Ward (8) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (17) ⚠️ | Fushimi Ward | 1 |
| Forêt de Yamashina Ward (9) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (18) ⚠️ | Fushimi Ward | 1 |
| Forêt de Yamashina Ward (11) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (33) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (34) ⚠️ | Fushimi Ward | 1 |
| Parc de Fushimi Ward (11) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (47) ⚠️ | Fushimi Ward | 1 |
| 柴山西児童公園 ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (50) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (72) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (94) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (103) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (2) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (108) ⚠️ | Fushimi Ward | 1 |
| Forêt de Yamashina Ward (19) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (20) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (21) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (22) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (110) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (115) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (118) ⚠️ | Fushimi Ward | 1 |
| Forêt de Higashiyama Ward (3) ⚠️ | Fushimi Ward | 1 |
| Forêt de Higashiyama Ward (5) ⚠️ | Higashiyama Ward | 1 |
| 京都アクアリーナ ⚠️ | Ukyō Ward | 1 |
| Forêt de Ukyō Ward (14) ⚠️ | Ukyō Ward | 1 |
| Parc de Fushimi Ward (25) ⚠️ | Fushimi Ward | 1 |
| Katsurasaka Park ⚠️ | Nishikyo Ward | 1 |
| Parc de Nishikyo Ward (2) ⚠️ | Nishikyo Ward | 1 |
| Parc de Ukyō Ward (6) ⚠️ | Ukyō Ward | 1 |
| 三栖公園 ⚠️ | Fushimi Ward | 1 |
| Kamogawa Park ⚠️ | Kita Ward | 1 |
| Forêt de Sakyō Ward (41) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Nishikyo Ward (16) ⚠️ | Nishikyo Ward | 1 |
| 鳥羽離宮跡公園 ⚠️ | Fushimi Ward | 1 |
| Bois de Sakyō Ward (23) ⚠️ | Sakyō Ward | 1 |
| Bois de Sakyō Ward (24) ⚠️ | Sakyō Ward | 1 |
| Bois de Sakyō Ward (33) ⚠️ | Sakyō Ward | 1 |
| Forêt de Ukyō Ward (18) ⚠️ | Ukyō Ward | 1 |
| Forêt de Kita Ward (28) ⚠️ | Kita Ward | 1 |
| Forêt de Shimogyo Ward (2) ⚠️ | Shimogyo Ward | 1 |
| Forêt de Ukyō Ward (19) ⚠️ | Ukyō Ward | 1 |
| Forêt de Ukyō Ward (34) ⚠️ | Ukyō Ward | 1 |
| 境谷公園 ⚠️ | Nishikyo Ward | 1 |
| 小畑川中央公園 (2) ⚠️ | Nishikyo Ward | 1 |
| 大蛇ケ池公園 ⚠️ | Nishikyo Ward | 1 |
| 小畑川中央公園 (3) ⚠️ | Nishikyo Ward | 1 |
| 小畑川中央公園 (4) ⚠️ | Nishikyo Ward | 1 |
| 小畑川中央公園 (7) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Ukyō Ward (36) ⚠️ | Ukyō Ward | 1 |
| Forêt de Nishikyo Ward (20) ⚠️ | Nishikyo Ward | 1 |
| 中久南児童公園 ⚠️ | Minami Ward | 1 |
| Parc de Nishikyo Ward (3) ⚠️ | Nishikyo Ward | 1 |
| 東野公園 ⚠️ | Yamashina Ward | 1 |
| Forêt de Sakyō Ward (59) ⚠️ | Sakyō Ward | 1 |
| 平安神宮神苑 ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (76) ⚠️ | Sakyō Ward | 1 |
| Okazaki Park ⚠️ | Sakyō Ward | 1 |
| Bois de Sakyō Ward (41) ⚠️ | Sakyō Ward | 1 |
| Forêt de Higashiyama Ward (42) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Higashiyama Ward (43) ⚠️ | Higashiyama Ward | 1 |
| 山科中央公園 ⚠️ | Yamashina Ward | 1 |
| Forêt de Sakyō Ward (93) ⚠️ | Sakyō Ward | 1 |
| Forêt de Ukyō Ward (78) ⚠️ | Ukyō Ward | 1 |
| Forêt de Minami Ward (21) ⚠️ | Minami Ward | 1 |
| Forêt de Minami Ward (30) ⚠️ | Minami Ward | 1 |
| 勧修寺公園 ⚠️ | Yamashina Ward | 1 |
| Forêt de Sakyō Ward (96) ⚠️ | Sakyō Ward | 1 |
| Forêt de Higashiyama Ward (63) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Higashiyama Ward (75) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Fushimi Ward (150) ⚠️ | Fushimi Ward | 1 |
| Forêt de Higashiyama Ward (120) ⚠️ | Higashiyama Ward | 1 |
| 鉾立公園 ⚠️ | Minami Ward | 1 |
| 竹田公園 (2) ⚠️ | Fushimi Ward | 1 |
| 田村の森の公園 ⚠️ | Yamashina Ward | 1 |
| 山科植物資料館 ⚠️ | Yamashina Ward | 1 |
| Forêt de Sakyō Ward (98) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (99) ⚠️ | Sakyō Ward | 1 |
| Forêt de Kita Ward (41) ⚠️ | Kita Ward | 1 |
| Forêt de Kita Ward (42) ⚠️ | Kita Ward | 1 |
| Forêt de Kita Ward (43) ⚠️ | Kita Ward | 1 |
| 牛ヶ瀬公園 ⚠️ | Nishikyo Ward | 1 |
| Forêt de Sakyō Ward (120) ⚠️ | Sakyō Ward | 1 |
| Forêt de Kita Ward (50) ⚠️ | Kita Ward | 1 |
| Parc de Kita Ward (11) ⚠️ | Kita Ward | 1 |
| Forêt de Higashiyama Ward (248) ⚠️ | Higashiyama Ward | 1 |
| Parc de Sakyō Ward (10) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (122) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (125) ⚠️ | Sakyō Ward | 1 |
| Bois de Nishikyo Ward (53) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Kamigyō Ward (59) ⚠️ | Kamigyō Ward | 1 |
| Bois de Fushimi Ward (14) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (205) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (207) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (208) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (210) ⚠️ | Fushimi Ward | 1 |
| Forêt de Nishikyo Ward (100) ⚠️ | Nishikyo Ward | 1 |
| 憩の森 ⚠️ | Sakyō Ward | 1 |
| Parc de Fushimi Ward (40) ⚠️ | Fushimi Ward | 1 |
| Parc de Nakagyo Ward (7) ⚠️ | Nakagyo Ward | 1 |
| Forêt de Ukyō Ward (109) ⚠️ | Ukyō Ward | 1 |
| Bois de Nishikyo Ward (58) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Yamashina Ward (41) ⚠️ | Yamashina Ward | 1 |
| Forêt de Sakyō Ward (155) ⚠️ | Sakyō Ward | 1 |
| Forêt de Higashiyama Ward (342) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Higashiyama Ward (344) ⚠️ | Higashiyama Ward | 1 |
| Forêt de Fushimi Ward (224) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (243) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (246) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (252) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (257) ⚠️ | Fushimi Ward | 1 |
| Forêt de Sakyō Ward (177) ⚠️ | Sakyō Ward | 1 |
| Forêt de Sakyō Ward (205) ⚠️ | Sakyō Ward | 1 |
| Forêt de Higashiyama Ward (372) ⚠️ | Higashiyama Ward | 1 |
| 京都府立伏見港公園 ⚠️ | Fushimi Ward | 1 |
| Forêt de Ukyō Ward (112) ⚠️ | Ukyō Ward | 1 |
| Forêt de Ukyō Ward (119) ⚠️ | Ukyō Ward | 1 |
| Parc de Fushimi Ward (48) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (24) ⚠️ | Fushimi Ward | 1 |
| 富小路広場 ⚠️ | Kamigyō Ward | 1 |
| 松尾公園 ⚠️ | Nishikyo Ward | 1 |
| Bois de Yamashina Ward (4) ⚠️ | Yamashina Ward | 1 |
| 山村都市交流の森 ⚠️ | Sakyō Ward | 1 |
| 向島市営住宅 第8街区広場 ⚠️ | Fushimi Ward | 1 |
| Bois de Ukyō Ward (58) ⚠️ | Ukyō Ward | 1 |
| Bois de Ukyō Ward (61) ⚠️ | Ukyō Ward | 1 |
| Bois de Fushimi Ward (30) ⚠️ | Fushimi Ward | 1 |
| Bois de Sakyō Ward (74) ⚠️ | Sakyō Ward | 1 |
| Forêt de Fushimi Ward (308) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (313) ⚠️ | Fushimi Ward | 1 |
| ロームの森 (2) ⚠️ | Ukyō Ward | 1 |
| Forêt de Fushimi Ward (318) ⚠️ | Fushimi Ward | 1 |
| Forêt de Fushimi Ward (405) ⚠️ | Fushimi Ward | 1 |
| Forêt de Yamashina Ward (57) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (103) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (107) ⚠️ | Yamashina Ward | 1 |
| Forêt de Yamashina Ward (143) ⚠️ | Yamashina Ward | 1 |
| Ume Blossom Garden ⚠️ | Kamigyō Ward | 1 |
| Forêt de Kita Ward (60) ⚠️ | Kita Ward | 1 |
| Forêt de Kamigyō Ward (80) ⚠️ | Kamigyō Ward | 1 |
| Morinomiya-Nishi Park ⚠️ | Fushimi Ward | 1 |
| Forêt de Kita Ward (61) ⚠️ | Kita Ward | 1 |
| Forêt de Nishikyo Ward (145) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (146) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (147) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (149) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (153) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (154) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Nishikyo Ward (157) ⚠️ | Nishikyo Ward | 1 |
| Forêt de Sakyō Ward (283) ⚠️ | Sakyō Ward | 1 |
| Bois de Ukyō Ward (67) ⚠️ | Ukyō Ward | 1 |
| Bois de Yamashina Ward (11) ⚠️ | Yamashina Ward | 1 |
| 有料拝観エリア ⚠️ | Minami Ward | 1 |
| 南岩本公園 ⚠️ | Minami Ward | 1 |
| Forêt de Sakyō Ward (288) ⚠️ | Sakyō Ward | 1 |
| Bois de Fushimi Ward (41) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (44) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (47) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (55) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (57) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (60) ⚠️ | Fushimi Ward | 1 |
| Bois de Fushimi Ward (72) ⚠️ | Fushimi Ward | 1 |
| Bois de Kamigyō Ward (31) ⚠️ | Kamigyō Ward | 1 |
| Bois de Kamigyō Ward (32) ⚠️ | Kamigyō Ward | 1 |
| Forêt de Nishikyo Ward (160) ⚠️ | Nishikyo Ward | 1 |
| Bois de Kamigyō Ward (35) ⚠️ | Kamigyō Ward | 1 |
| Forêt de Ukyō Ward (129) ⚠️ | Ukyō Ward | 1 |
| Forêt de Kita Ward (64) ⚠️ | Kita Ward | 1 |
| Bois de Nishikyo Ward (78) ⚠️ | Nishikyo Ward | 1 |
| Bois de Kita Ward (32) ⚠️ | Kita Ward | 1 |
| Bois de Sakyō Ward (84) ⚠️ | Sakyō Ward | 1 |
| 河川広場 ⚠️ | Nishikyo Ward | 1 |
| Bois de Kamigyō Ward (39) ⚠️ | Kamigyō Ward | 1 |
| Bois de Yamashina Ward (15) ⚠️ | Yamashina Ward | 1 |
| Forêt de Fushimi Ward (483) ⚠️ | Fushimi Ward | 1 |

2 691 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 3034 parc(s) hors de la fenêtre 10–125 cellules (3006 trop petit(s), 28 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 52 |
| prison | 3 |
| airport | 0 |
| **Total déclaré** | **55** |
| dont dans une zone de ce territoire | 16 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Nishikyo Ward | 7 |
| Minami Ward | 6 |
| Yamashina Ward | 3 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
