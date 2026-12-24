# Taipei

Pack `tw-taipei-ville` · version 1.1.0 · grille 200 m · Taïwan › Grand Taipei

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 7 998 |
| dont restreintes (aéroport, militaire, prison) | 176 |
| dont sans chemin (aucune voie à moins de 60 m) | 43 |
| dont en forêt, sans chemin non plus | 178 |
| dont traversées par un cours d'eau, sans chemin non plus | 15 |
| Cellules retirées par le masque d'eau | 264 |
| Villes | 1 |
| Arrondissements et quartiers | 12 |
| Îles | 0 |
| Parcs | 1 790 |
| Repères pratiques | 22 263 |
| Lignes de transport en commun | 1 057 |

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

## Villes (1)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Taipei | 8 262 | 264 | 7 998 | 176 | **7 822** | 43 (1 %) | 1773 |

## Arrondissements et quartiers (12)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Shilin District | taipei-tw | 1 909 | 114 | 1 795 | 5 | **1 790** | 1 (0 %) | 187 |
| Beitou | taipei-tw | 1 769 | 26 | 1 743 | 13 | **1 730** | 32 (2 %) | 360 |
| Neihu District | taipei-tw | 978 | 17 | 961 | 9 | **952** |  | 154 |
| Wenshan District | taipei-tw | 956 | 18 | 938 | 2 | **936** |  | 191 |
| Nangang District | taipei-tw | 668 | 11 | 657 | 55 | **602** |  | 99 |
| Zhongshan District | taipei-tw | 426 | 20 | 406 | 18 | **388** |  | 122 |
| Da'an District | taipei-tw | 343 | 2 | 341 | 4 | **337** |  | 231 |
| Xinyi District | taipei-tw | 341 | 1 | 340 | 0 | **340** |  | 107 |
| Songshan District | taipei-tw | 268 | 10 | 258 | 67 | **191** |  | 62 |
| Zhongzheng District | taipei-tw | 227 | 3 | 224 | 3 | **221** |  | 182 |
| Wanhua District | taipei-tw | 229 | 25 | 204 | 0 | **204** | 10 (5 %) | 47 |
| Datong District | taipei-tw | 148 | 17 | 131 | 0 | **131** |  | 31 |

## Parcs (1790)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bois de Nouveau Taipei (1546) ⚠️ | Taipei › Wenshan District | 31 014 |
| Bois de Nouveau Taipei (1454) ⚠️ | Taipei › Nangang District | 2 673 |
| Bois de Nouveau Taipei (1453) ⚠️ | Taipei › Beitou | 1 224 |
| Bois de Nouveau Taipei (1452) ⚠️ | Taipei › Shilin District | 1 001 |
| Bois de Taipei (369) ⚠️ | Taipei › Beitou | 472 |
| Bois de Taipei (395) ⚠️ | Taipei › Shilin District | 283 |
| Bois de Taipei (364) ⚠️ | Taipei › Shilin District | 280 |
| Bois de Nouveau Taipei (1439) ⚠️ | Taipei › Shilin District | 272 |
| Bois de Nouveau Taipei (1456) ⚠️ | Taipei › Wenshan District | 151 |
| Bois de Taipei (365) ⚠️ | Taipei › Beitou | 138 |
| Bois de Taipei (396) ⚠️ | Taipei › Beitou | 132 |
| Bois de Nouveau Taipei (1440) ⚠️ | Taipei › Neihu District | 127 |
| Bois de Taipei (363) | Taipei › Shilin District | 67 |
| Bois de Taipei (356) | Taipei › Neihu District | 66 |
| Bois de Taipei (397) | Taipei › Shilin District | 66 |
| Bois de Nouveau Taipei (1550) | Taipei › Beitou | 63 |
| Bois de Nouveau Taipei (1441) | — | 59 |
| Bois de Taipei (361) | Taipei › Shilin District | 48 |
| Forêt de Taipei (281) | Taipei › Beitou | 47 |
| Forêt de Taipei (277) | Taipei › Shilin District | 43 |
| Bois de Taipei (379) | Taipei › Shilin District | 43 |
| Bois de Taipei (357) | Taipei › Neihu District | 41 |
| Bois de Taipei (390) | Taipei › Shilin District | 41 |
| Bois de Taipei (378) | Taipei › Shilin District | 40 |
| Bois de Taipei (24) | Taipei › Neihu District | 36 |
| Bois de Taipei (359) | Taipei › Neihu District | 30 |
| Forêt de Taipei (267) | Taipei › Da'an District | 28 |
| Bois de Taipei (383) | Taipei › Shilin District | 28 |
| Forêt de Taipei (271) | Taipei › Wenshan District | 26 |
| Bois de Taipei (391) | Taipei › Shilin District | 26 |
| Forêt de Taipei (279) | Taipei › Beitou | 25 |
| Bois de Taipei (387) | Taipei › Beitou | 25 |
| Forêt de Taipei (29) | Taipei › Wenshan District | 22 |
| Huazhong Riverside Park | Taipei › Wanhua District | 21 |
| Bois de Taipei (375) | Taipei › Xinyi District | 21 |
| Forêt de Nouveau Taipei (164) | Taipei › Beitou | 20 |
| Bois de Taipei (385) | Taipei › Beitou | 20 |
| Bois de Taipei (362) | Taipei › Wenshan District | 19 |
| Bois de Taipei | Taipei › Wenshan District | 18 |
| Bois de Taipei (392) | Taipei › Beitou | 17 |
| Bois de Nouveau Taipei (6) | Taipei › Wenshan District | 16 |
| Yingfeng Riverside Park | Taipei › Songshan District | 15 |
| Bois de Taipei (366) | Taipei › Wenshan District | 14 |
| Forêt de Taipei (5) | Taipei › Wenshan District | 12 |
| Forêt de Taipei (12) | Taipei › Wenshan District | 12 |
| Fudekeng Eco-park | Taipei › Wenshan District | 12 |
| Bois de Nouveau Taipei (101) | — | 12 |
| Bois de Taipei (252) | Taipei › Beitou | 12 |
| Meiti Riverside Park | Taipei › Zhongshan District | 11 |
| Bois de Taipei (382) | Taipei › Beitou | 11 |
| Forêt de Taipei (10) | Taipei › Wenshan District | 10 |
| Guandu Nature Park | Taipei › Beitou | 10 |
| Bois de Taipei (358) | Taipei › Neihu District | 10 |
| Dajia Park | Taipei › Zhongshan District | 10 |
| Forêt de Nouveau Taipei (162) | Taipei › Beitou | 10 |
| Forêt de Taipei (278) | Taipei › Beitou | 10 |
| Yanping Riverside Park ⚠️ | Taipei › Datong District | 9 |
| 南湖右岸河濱公園 ⚠️ | Taipei › Neihu District | 8 |
| Forêt de Taipei (16) ⚠️ | Taipei › Wenshan District | 8 |
| 山水綠生態公園 ⚠️ | Taipei › Nangang District | 8 |
| Daonan Riverside Park Right side ⚠️ | Taipei › Wenshan District | 8 |
| 百齡右岸河濱公園 ⚠️ | Taipei › Shilin District | 8 |
| Bois de Taipei (259) ⚠️ | Taipei › Beitou | 8 |
| Bois de Taipei (360) ⚠️ | Taipei › Neihu District | 8 |
| Forêt de Taipei (285) ⚠️ | Taipei › Shilin District | 8 |
| Youth Park ⚠️ | Taipei › Wanhua District | 7 |
| Rainbow Riverside Park ⚠️ | Taipei › Neihu District | 7 |
| Zhongzheng Memorial Park ⚠️ | Taipei › Zhongzheng District | 7 |
| Fujhoushan Park ⚠️ | Taipei › Da'an District | 7 |
| Bois de Taipei (380) ⚠️ | Taipei › Wenshan District | 7 |
| Bois de Taipei (389) ⚠️ | Taipei › Shilin District | 7 |
| Forêt de Taipei (3) ⚠️ | Taipei › Wenshan District | 6 |
| Forêt de Taipei (14) ⚠️ | Taipei › Wenshan District | 6 |
| Forêt de Taipei (20) ⚠️ | Taipei › Wenshan District | 6 |
| Bois de Taipei (19) ⚠️ | Taipei › Neihu District | 6 |
| Bois de Taipei (34) ⚠️ | Taipei › Wenshan District | 6 |
| Bois de Taipei (393) ⚠️ | Taipei › Shilin District | 6 |
| Bois de Taipei (401) ⚠️ | Taipei › Beitou | 6 |
| Forêt de Taipei (2) ⚠️ | Taipei › Wenshan District | 5 |
| Forêt de Taipei (21) ⚠️ | Taipei › Nangang District | 5 |
| 古亭河濱公園 ⚠️ | Taipei › Zhongzheng District | 5 |
| Bois de Taipei (80) ⚠️ | Taipei › Beitou | 5 |
| Bois de Taipei (344) ⚠️ | Taipei › Wenshan District | 5 |
| Bois de Taipei (368) ⚠️ | Taipei › Wenshan District | 5 |
| Xinsheng Park ⚠️ | Taipei › Zhongshan District | 5 |
| Bois de Taipei (373) ⚠️ | Taipei › Nangang District | 5 |
| Wenshan Forest Park ⚠️ | Taipei › Wenshan District | 5 |
| Forêt de Taipei (280) ⚠️ | Taipei › Beitou | 5 |
| Bois de Taipei (384) ⚠️ | Taipei › Shilin District | 5 |
| Bois de Taipei (404) ⚠️ | Taipei › Shilin District | 5 |
| Forêt de Taipei (6) ⚠️ | Taipei › Wenshan District | 4 |
| Bois de Taipei (32) ⚠️ | Taipei › Wenshan District | 4 |
| Bois de Taipei (39) ⚠️ | Taipei › Wenshan District | 4 |
| Guanshan Riverside Park ⚠️ | Taipei › Songshan District | 4 |
| 百齡左岸河濱公園 ⚠️ | Taipei › Shilin District | 4 |
| Chengmei Riverside Park North ⚠️ | Taipei › Neihu District | 4 |
| Chengmei Riverside Park South ⚠️ | Taipei › Songshan District | 4 |
| 圓山河濱公園 ⚠️ | Taipei › Zhongshan District | 4 |
| Zhishan Park (2) ⚠️ | Taipei › Shilin District | 4 |
| Forêt de Taipei (51) ⚠️ | Taipei › Nangang District | 4 |
| Da-an Forest Park ⚠️ | Taipei › Da'an District | 4 |
| Bois de Taipei (340) ⚠️ | Taipei › Wenshan District | 4 |
| Zhongshan Park (3) ⚠️ | Taipei › Xinyi District | 4 |
| Houshanpe Park ⚠️ | Taipei › Nangang District | 4 |
| Shilin Presidential Residence Park ⚠️ | Taipei › Shilin District | 4 |
| Shuangxi Riverside Park ⚠️ | Taipei › Shilin District | 4 |
| Bois de Taipei (374) ⚠️ | Taipei › Wenshan District | 4 |
| Bois de Taipei (377) ⚠️ | Taipei › Shilin District | 4 |
| Bois de Taipei (388) ⚠️ | Taipei › Beitou | 4 |
| Bois de Taipei (400) ⚠️ | Taipei › Shilin District | 4 |
| Bois de Taipei (408) ⚠️ | Taipei › Nangang District | 4 |
| Xiangshan Park ⚠️ | Taipei › Xinyi District | 3 |
| Forêt de Taipei ⚠️ | Taipei › Wenshan District | 3 |
| Guandu Riverside Park ⚠️ | Taipei › Beitou | 3 |
| Yuanshan Natural Landscape Park ⚠️ | Taipei › Zhongshan District | 3 |
| Forêt de Taipei (31) ⚠️ | Taipei › Neihu District | 3 |
| Tienmu Sports Park ⚠️ | Taipei › Shilin District | 3 |
| Taipei Music Center (South Site) ⚠️ | Taipei › Nangang District | 3 |
| Bois de Taipei (25) ⚠️ | Taipei › Neihu District | 3 |
| 中正河濱公園 ⚠️ | Taipei › Zhongzheng District | 3 |
| 雙園河濱公園 ⚠️ | Taipei › Wanhua District | 3 |
| Machangding Memorial Park ⚠️ | Taipei › Wanhua District | 3 |
| Daonan Riverside Park Left side ⚠️ | Taipei › Wenshan District | 3 |
| Bois de Taipei (90) ⚠️ | Taipei › Shilin District | 3 |
| Forêt de Taipei (50) ⚠️ | Taipei › Nangang District | 3 |
| Bois de Taipei (242) ⚠️ | Taipei › Beitou | 3 |
| Bois de Taipei (346) ⚠️ | Taipei › Wenshan District | 3 |
| Forêt de Taipei (268) ⚠️ | Taipei › Shilin District | 3 |
| Forêt de Taipei (272) ⚠️ | Taipei › Zhongzheng District | 3 |
| Forêt de Taipei (275) ⚠️ | Taipei › Wenshan District | 3 |
| Shitan Park ⚠️ | Taipei › Neihu District | 3 |
| Forêt de Taipei (276) ⚠️ | Taipei › Neihu District | 3 |
| Bois de Taipei (402) ⚠️ | Taipei › Shilin District | 3 |
| Bois de Taipei (406) ⚠️ | Taipei › Shilin District | 3 |
| Bois de Taipei (410) ⚠️ | Taipei › Beitou | 3 |
| 140 Hill Park ⚠️ | Taipei › Wenshan District | 2 |
| Yuanshan Park ⚠️ | Taipei › Zhongshan District | 2 |
| Forêt de Taipei (9) ⚠️ | Taipei › Wenshan District | 2 |
| Forêt de Taipei (17) ⚠️ | Taipei › Wenshan District | 2 |
| Forêt de Taipei (18) ⚠️ | Taipei › Wenshan District | 2 |
| Bois de Taipei (3) ⚠️ | Taipei › Wenshan District | 2 |
| Central Art Park ⚠️ | Taipei › Zhongzheng District | 2 |
| Rongxing Park ⚠️ | Taipei › Zhongshan District | 2 |
| Forêt de Taipei (25) ⚠️ | Taipei › Neihu District | 2 |
| Neihu Sports Park ⚠️ | Taipei › Neihu District | 2 |
| 關渡公園 ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (15) ⚠️ | Taipei › Xinyi District | 2 |
| Bois de Taipei (16) ⚠️ | Taipei › Xinyi District | 2 |
| Minquan Park ⚠️ | Taipei › Songshan District | 2 |
| Beitou 22nd Park (under construction) ⚠️ | Taipei › Beitou | 2 |
| Xizhou Riverside Park ⚠️ | Taipei › Wenshan District | 2 |
| 成功公園綠地 ⚠️ | Taipei › Neihu District | 2 |
| Bois de Taipei (26) ⚠️ | Taipei › Neihu District | 2 |
| Bois de Taipei (29) ⚠️ | Taipei › Wenshan District | 2 |
| Bihu Park ⚠️ | Taipei › Neihu District | 2 |
| 華江雁鴨自然公園 ⚠️ | Taipei › Wanhua District | 2 |
| Parc de Taipei (59) ⚠️ | Taipei › Beitou | 2 |
| 前山公園 ⚠️ | Taipei › Beitou | 2 |
| Nei Shuang Xi Nature Park ⚠️ | Taipei › Shilin District | 2 |
| 劍南蝶園 ⚠️ | Taipei › Zhongshan District | 2 |
| 南湖左岸河濱公園 ⚠️ | Taipei › Nangang District | 2 |
| 內湖復育園區 ⚠️ | Taipei › Neihu District | 2 |
| Guizikeng Soil and Water Conservation Education Park ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (81) ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (82) ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (86) ⚠️ | Taipei › Shilin District | 2 |
| Parc de Taipei (185) ⚠️ | Taipei › Zhongshan District | 2 |
| Bois de Taipei (129) ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (136) ⚠️ | Taipei › Beitou | 2 |
| Bois de Taipei (219) ⚠️ | Taipei › Zhongzheng District | 2 |
| Bois de Taipei (220) ⚠️ | Taipei › Zhongzheng District | 2 |
| Bois de Taipei (263) ⚠️ | Taipei › Shilin District | 2 |
| Bois de Taipei (280) ⚠️ | Taipei › Shilin District | 2 |
| Bois de Taipei (304) ⚠️ | Taipei › Shilin District | 2 |
| Bois de Taipei (324) ⚠️ | Taipei › Xinyi District | 2 |
| 帕米爾公園 ⚠️ | Taipei › Shilin District | 2 |
| Bois de Taipei (347) ⚠️ | Taipei › Wenshan District | 2 |
| 228 Peace Park ⚠️ | Taipei › Zhongzheng District | 2 |
| Nangang Park ⚠️ | Taipei › Nangang District | 2 |
| Bois de Taipei (367) ⚠️ | Taipei › Wenshan District | 2 |
| Beitou Park ⚠️ | Taipei › Beitou | 2 |
| Floriculture Experiment Center ⚠️ | Taipei › Shilin District | 2 |
| Hushih Park ⚠️ | Taipei › Nangang District | 2 |
| 玉泉公園 ⚠️ | Taipei › Datong District | 1 |
| Forêt de Taipei (15) ⚠️ | Taipei › Wenshan District | 1 |
| Forêt de Taipei (19) ⚠️ | Taipei › Wenshan District | 1 |
| Bois de Taipei (2) ⚠️ | Taipei › Wenshan District | 1 |
| 四分河濱公園 ⚠️ | Taipei › Nangang District | 1 |
| Academia Park ⚠️ | Taipei › Nangang District | 1 |
| Linsen Park ⚠️ | Taipei › Zhongshan District | 1 |
| Yucheng Park ⚠️ | Taipei › Nangang District | 1 |
| Neishuangxi Medicinal Plant Garden ⚠️ | Taipei › Shilin District | 1 |
| Qingcheng Park ⚠️ | Taipei › Songshan District | 1 |
| Meilun Park ⚠️ | Taipei › Shilin District | 1 |
| Liufu Park ⚠️ | Taipei › Nangang District | 1 |
| Peiying Park ⚠️ | Taipei › Zhongshan District | 1 |
| Dahu Park ⚠️ | Taipei › Neihu District | 1 |
| Sen-yat-sen Hall Square ⚠️ | Taipei › Zhongzheng District | 1 |
| Dihua Park ⚠️ | Taipei › Datong District | 1 |
| Kangle Park ⚠️ | Taipei › Zhongshan District | 1 |
| Zhongquan Park ⚠️ | Taipei › Xinyi District | 1 |
| Forêt de Taipei (26) ⚠️ | Taipei › Neihu District | 1 |
| Forêt de Taipei (27) ⚠️ | Taipei › Neihu District | 1 |
| 仙樹公園綠地 ⚠️ | Taipei › Neihu District | 1 |
| Chunguang Park ⚠️ | Taipei › Xinyi District | 1 |
| Forêt de Taipei (30) ⚠️ | Taipei › Wenshan District | 1 |
| Fuzhi Park ⚠️ | Taipei › Shilin District | 1 |
| 七星公園 ⚠️ | Taipei › Beitou | 1 |
| 丹鳳公園 ⚠️ | Taipei › Beitou | 1 |
| Nishi Hongahji Square ⚠️ | Taipei › Wanhua District | 1 |
| 景勤一號公園 ⚠️ | Taipei › Xinyi District | 1 |
| Dexing Park ⚠️ | Taipei › Shilin District | 1 |
| 時光的斷章 ⚠️ | Taipei › Nangang District | 1 |
| 鷺鷥草原 ⚠️ | Taipei › Beitou | 1 |
| Fusing Park ⚠️ | Taipei › Beitou | 1 |
| Tianhe Park ⚠️ | Taipei › Shilin District | 1 |
| Fulin Park ⚠️ | Taipei › Shilin District | 1 |
| Qiangang Park ⚠️ | Taipei › Shilin District | 1 |
| Forêt de Taipei (35) ⚠️ | Taipei › Nangang District | 1 |
| 芝山文化生態綠園 ⚠️ | Taipei › Shilin District | 1 |
| Xinyi Square ⚠️ | Taipei › Xinyi District | 1 |
| Bois de Taipei (17) ⚠️ | Taipei › Xinyi District | 1 |
| Forêt de Taipei (39) ⚠️ | Taipei › Beitou | 1 |
| Wangcheng Park ⚠️ | Taipei › Wenshan District | 1 |
| Taipei Movie Park ⚠️ | Taipei › Wanhua District | 1 |
| Zhongxin Plaza ⚠️ | Taipei › Xinyi District | 1 |
| Shezheng Park ⚠️ | Taipei › Shilin District | 1 |
| Jingmei Riverside Park ⚠️ | Taipei › Wenshan District | 1 |
| 公館水岸廣場 ⚠️ | Taipei › Zhongzheng District | 1 |
| Yongfu Riverside Park ⚠️ | Taipei › Zhongzheng District | 1 |
| Bois de Taipei (20) ⚠️ | Taipei › Neihu District | 1 |
| Bois de Taipei (22) ⚠️ | Taipei › Neihu District | 1 |
| Longfenggu Park ⚠️ | Taipei › Beitou | 1 |
| Taipei Civic Square ⚠️ | Taipei › Xinyi District | 1 |
| Bois de Taipei (28) ⚠️ | Taipei › Wenshan District | 1 |
| Forêt de Taipei (40) ⚠️ | Taipei › Wenshan District | 1 |
| Bois de Taipei (30) ⚠️ | Taipei › Wenshan District | 1 |
| Bois de Taipei (33) ⚠️ | Taipei › Wenshan District | 1 |
| Bois de Taipei (35) ⚠️ | Taipei › Zhongshan District | 1 |
| 維也納藝術廣場 ⚠️ | Taipei › Xinyi District | 1 |
| Changshou Park ⚠️ | Taipei › Songshan District | 1 |
| 木柵河濱公園 ⚠️ | Taipei › Wenshan District | 1 |
| Minrong Park (2) ⚠️ | Taipei › Da'an District | 1 |
| Cheng Hsin Park ⚠️ | Taipei › Beitou | 1 |
| Qiyan No.2 Park ⚠️ | Taipei › Beitou | 1 |
| Yongji Park ⚠️ | Taipei › Xinyi District | 1 |
| Parc de Taipei (44) ⚠️ | Taipei › Beitou | 1 |
| Parc de Taipei (51) ⚠️ | Taipei › Beitou | 1 |
| 島頭公園 ⚠️ | Taipei › Shilin District | 1 |
| Parc de Taipei (66) ⚠️ | Taipei › Beitou | 1 |
| 大溝溪生態治水園區 ⚠️ | Taipei › Neihu District | 1 |
| 樟腳里公園 ⚠️ | Taipei › Wenshan District | 1 |
| Zhishan Park ⚠️ | Taipei › Shilin District | 1 |
| 至德園 ⚠️ | Taipei › Shilin District | 1 |
| 安東公園 ⚠️ | Taipei › Da'an District | 1 |
| Parc de Taipei (95) ⚠️ | Taipei › Zhongzheng District | 1 |
| Donghua Park ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (55) ⚠️ | Taipei › Nangang District | 1 |
| Xinxing park ⚠️ | Taipei › Zhongshan District | 1 |
| 管材藝術區 ⚠️ | Taipei › Zhongzheng District | 1 |
| 四育公園 ⚠️ | Taipei › Xinyi District | 1 |
| Dagangqian Park ⚠️ | Taipei › Neihu District | 1 |
| Parc de Taipei (115) ⚠️ | Taipei › Wenshan District | 1 |
| Parc de Taipei (117) ⚠️ | Taipei › Shilin District | 1 |
| 至聖公園 ⚠️ | Taipei › Datong District | 1 |
| 內湖金瑞治水園區 ⚠️ | Taipei › Neihu District | 1 |
| Zhongshun Rhine Park ⚠️ | Taipei › Wenshan District | 1 |
| Hsin Hsin Park ⚠️ | Taipei › Nangang District | 1 |
| 七虎公園 ⚠️ | Taipei › Beitou | 1 |
| 萬芳四號公園 ⚠️ | Taipei › Wenshan District | 1 |
| Choumei Sports Park ⚠️ | Taipei › Beitou | 1 |
| 福安河濱公園 ⚠️ | Taipei › Shilin District | 1 |
| Parc de Taipei (170) ⚠️ | Taipei › Wenshan District | 1 |
| Longfeng Park (2) ⚠️ | Taipei › Da'an District | 1 |
| Bois de Taipei (77) ⚠️ | Taipei › Zhongshan District | 1 |
| Bois de Taipei (79) ⚠️ | Taipei › Zhongshan District | 1 |
| Parc de Taipei (175) ⚠️ | Taipei › Zhongshan District | 1 |
| Yangde Park No. 1 ⚠️ | Taipei › Shilin District | 1 |
| Parc de Taipei (179) ⚠️ | Taipei › Neihu District | 1 |
| Jiantan Park ⚠️ | Taipei › Zhongshan District | 1 |
| Bois de Taipei (83) ⚠️ | Taipei › Shilin District | 1 |
| Taipei Music Center (North Site) ⚠️ | Taipei › Nangang District | 1 |
| Yangming Park ⚠️ | Taipei › Beitou | 1 |
| 中正區運動中心 ⚠️ | Taipei › Zhongzheng District | 1 |
| Bois de Taipei (101) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (103) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (104) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (105) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (108) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (116) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (124) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (134) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (141) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (145) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (150) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (163) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (165) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (182) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (187) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (190) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (198) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (205) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (212) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (217) ⚠️ | Taipei › Shilin District | 1 |
| Parc de Taipei (198) ⚠️ | Taipei › Shilin District | 1 |
| Fuxing Park (4) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (224) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (229) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (232) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (233) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (234) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (235) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (236) ⚠️ | Taipei › Shilin District | 1 |
| Forêt de Taipei (111) ⚠️ | Taipei › Da'an District | 1 |
| Forêt de Taipei (116) ⚠️ | Taipei › Da'an District | 1 |
| Forêt de Taipei (138) ⚠️ | Taipei › Da'an District | 1 |
| Forêt de Taipei (166) ⚠️ | Taipei › Da'an District | 1 |
| Bois de Taipei (243) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (244) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (246) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (248) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (251) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (254) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (255) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (256) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (260) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (264) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (265) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (275) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (276) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (284) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (285) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (288) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (299) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (305) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (311) ⚠️ | Taipei › Beitou | 1 |
| 新陽綠地 ⚠️ | Taipei › Nangang District | 1 |
| Bois de Taipei (332) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (336) ⚠️ | Taipei › Wenshan District | 1 |
| Bois de Taipei (343) ⚠️ | Taipei › Xinyi District | 1 |
| Bois de Taipei (345) ⚠️ | Taipei › Wenshan District | 1 |
| Forêt de Taipei (270) ⚠️ | Taipei › Neihu District | 1 |
| Fu's Garden ⚠️ | Taipei › Da'an District | 1 |
| Taipei Botanical Garden ⚠️ | Taipei › Zhongzheng District | 1 |
| ZiQiang Park ⚠️ | Taipei › Zhongshan District | 1 |
| MingShui Park ⚠️ | Taipei › Zhongshan District | 1 |
| Fuyang Eco Park ⚠️ | Taipei › Da'an District | 1 |
| Xinyi Ankang Park ⚠️ | Taipei › Xinyi District | 1 |
| Parc de Taipei (220) ⚠️ | Taipei › Beitou | 1 |
| Forêt de Taipei (274) ⚠️ | Taipei › Wenshan District | 1 |
| Taipei City Hakka Cultural Park ⚠️ | Taipei › Zhongzheng District | 1 |
| Yongchunpi Wetland Park ⚠️ | Taipei › Xinyi District | 1 |
| Bois de Taipei (370) ⚠️ | Taipei › Wenshan District | 1 |
| Wanyu No. 1 Park ⚠️ | Taipei › Wenshan District | 1 |
| Jia Ho New Village ⚠️ | Taipei › Zhongzheng District | 1 |
| Fusheng Park (2) ⚠️ | Taipei › Xinyi District | 1 |
| Bois de Taipei (371) ⚠️ | Taipei › Neihu District | 1 |
| Zhoumei Xian Zai Gang Park ⚠️ | Taipei › Beitou | 1 |
| 立農公園 ⚠️ | Taipei › Beitou | 1 |
| Yudong Park ⚠️ | Taipei › Nangang District | 1 |
| Forêt de Taipei (282) ⚠️ | Taipei › Zhongzheng District | 1 |
| 文德三號公園 ⚠️ | Taipei › Neihu District | 1 |
| 量水室古蹟廣場 ⚠️ | Taipei › Zhongzheng District | 1 |
| Bois de Taipei (394) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (398) ⚠️ | Taipei › Beitou | 1 |
| Bois de Taipei (403) ⚠️ | Taipei › Shilin District | 1 |
| Bois de Taipei (405) ⚠️ | Taipei › Wenshan District | 1 |
| Zhongnan Park ⚠️ | Taipei › Nangang District | 1 |
| Sanmin Park (3) ⚠️ | Taipei › Songshan District | 1 |
| Bois de Taipei (409) ⚠️ | Taipei › Beitou | 1 |
| Lohas Park ⚠️ | Taipei › Neihu District | 1 |

1 419 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1746 parc(s) hors de la fenêtre 10–125 cellules (1734 trop petit(s), 12 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| military | 108 |
| airport | 68 |
| prison | 0 |
| **Total déclaré** | **176** |
| dont dans une zone de ce territoire | 176 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Taipei | 176 |
| Songshan District | 67 |
| Nangang District | 55 |
| Zhongshan District | 18 |
| Beitou | 13 |
| Neihu District | 9 |
| Shilin District | 5 |
| Da'an District | 4 |
| Zhongzheng District | 3 |
| Wenshan District | 2 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
