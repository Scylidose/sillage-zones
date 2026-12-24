# Osaka

Pack `jp-osaka` · version 1.1.0 · grille 200 m · Japon › Kansai

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 7 642 |
| dont restreintes (aéroport, militaire, prison) | 0 |
| dont sans chemin (aucune voie à moins de 60 m) | 92 |
| dont en forêt, sans chemin non plus | 1 |
| dont traversées par un cours d'eau, sans chemin non plus | 1 |
| Cellules retirées par le masque d'eau | 3 061 |
| Villes | 24 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 2 181 |
| Repères pratiques | 17 180 |
| Lignes de transport en commun | 274 |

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

## Villes (24)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Suminoe Ward | 1 333 | 631 | 702 | 0 | **702** | 23 (3 %) | 83 |
| Konohana Ward | 2 349 | 1 752 | 597 | 0 | **597** | 62 (10 %) | 156 |
| Hirano Ward | 551 | 6 | 545 | 0 | **545** |  | 68 |
| Higashiyodogawa Ward | 491 | 54 | 437 | 0 | **437** |  | 110 |
| Yodogawa Ward | 475 | 38 | 437 | 0 | **437** |  | 105 |
| Nishiyodogawa Ward | 629 | 217 | 412 | 0 | **412** |  | 105 |
| Higashisumiyoshi Ward | 366 | 3 | 363 | 0 | **363** |  | 128 |
| Kita Ward | 382 | 44 | 338 | 0 | **338** |  | 196 |
| Sumiyoshi Ward | 348 | 11 | 337 | 0 | **337** |  | 83 |
| Ikuno Ward | 312 | 1 | 311 | 0 | **311** |  | 78 |
| Joto Ward | 312 | 4 | 308 | 0 | **308** |  | 70 |
| Chūō Ward | 324 | 19 | 305 | 0 | **305** |  | 223 |
| Tsurumi Ward | 302 | 8 | 294 | 0 | **294** |  | 83 |
| Taisho Ward | 388 | 103 | 285 | 0 | **285** | 4 (1 %) | 34 |
| Nishinari Ward | 279 | 11 | 268 | 0 | **268** | 1 (0 %) | 78 |
| Minato Ward | 330 | 90 | 240 | 0 | **240** | 2 (1 %) | 49 |
| Abeno Ward | 217 | 0 | 217 | 0 | **217** |  | 48 |
| Asahi Ward | 235 | 19 | 216 | 0 | **216** |  | 54 |
| Miyakojima Ward | 217 | 17 | 200 | 0 | **200** |  | 73 |
| Nishi Ward | 195 | 11 | 184 | 0 | **184** |  | 108 |
| Tennōji Ward | 170 | 0 | 170 | 0 | **170** |  | 107 |
| Higashinari Ward | 170 | 4 | 166 | 0 | **166** |  | 28 |
| Fukushima Ward | 172 | 16 | 156 | 0 | **156** |  | 36 |
| Naniwa Ward | 156 | 2 | 154 | 0 | **154** |  | 55 |

## Parcs (2181)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Osaka Castle Park | Chūō Ward | 30 |
| Nagai Park | Higashisumiyoshi Ward | 25 |
| 花博記念公園 鶴見緑地 (2) | Tsurumi Ward | 15 |
| Sakuranomiya Park | Miyakojima Ward | 11 |
| Nanko Central Park ⚠️ | Suminoe Ward | 9 |
| Suminoe Park ⚠️ | Suminoe Ward | 8 |
| Tennoji Park ⚠️ | Tennōji Ward | 8 |
| 万博記念公園 鶴見緑地 ⚠️ | Tsurumi Ward | 7 |
| 淀川河川公園 毛馬地区 ⚠️ | Miyakojima Ward | 5 |
| 淀川河川公園 太子橋地区 ⚠️ | Asahi Ward | 5 |
| Osaka Nankou Bird Sanctuary ⚠️ | Suminoe Ward | 5 |
| Yahataya Park ⚠️ | Minato Ward | 4 |
| 淀川河川公園 西中島地区 ⚠️ | Yodogawa Ward | 4 |
| 花博記念公園 鶴見緑地 ⚠️ | Tsurumi Ward | 4 |
| 中島公園 ⚠️ | Nishiyodogawa Ward | 4 |
| Naniwa Palace Site ⚠️ | Chūō Ward | 3 |
| 浅香中央公園 ⚠️ | Sumiyoshi Ward | 3 |
| Shirokita Park ⚠️ | Asahi Ward | 3 |
| 淀川河川公園 赤川地区 ⚠️ | Asahi Ward | 3 |
| 淀川河川公園 十三野草地区 ⚠️ | Yodogawa Ward | 3 |
| 淀川河川公園 海老江地区 ⚠️ | Fukushima Ward | 3 |
| シーサイドコスモ ⚠️ | Suminoe Ward | 3 |
| Forêt de Suminoe Ward (10) ⚠️ | Suminoe Ward | 3 |
| Forêt de Suminoe Ward (11) ⚠️ | Suminoe Ward | 3 |
| Forêt de Suminoe Ward (12) ⚠️ | Suminoe Ward | 3 |
| 淀川河川公園 豊里地区 ⚠️ | Higashiyodogawa Ward | 3 |
| Kema Park ⚠️ | Kita Ward | 3 |
| Utsubo Park ⚠️ | Nishi Ward | 3 |
| Chishima Park ⚠️ | Taisho Ward | 2 |
| Ōgimachi Park ⚠️ | Kita Ward | 2 |
| Sanadayama Park ⚠️ | Tennōji Ward | 2 |
| Minami-Temma Park ⚠️ | Kita Ward | 2 |
| 西淀川中央コミュニティ広場 ⚠️ | Nishiyodogawa Ward | 2 |
| Yodogawa Riverside Park - Nagara District ⚠️ | Higashiyodogawa Ward | 2 |
| Nishinari Park ⚠️ | Nishinari Ward | 2 |
| Forêt de Tennōji Ward (12) ⚠️ | Tennōji Ward | 2 |
| Parc de Nishiyodogawa Ward (2) ⚠️ | Nishiyodogawa Ward | 2 |
| 浪速公園 ⚠️ | Naniwa Ward | 2 |
| Nanko Park ⚠️ | Suminoe Ward | 2 |
| 柴谷公園 ⚠️ | Suminoe Ward | 2 |
| Forêt de Nishiyodogawa Ward (28) ⚠️ | Nishiyodogawa Ward | 2 |
| 旭公園 ⚠️ | Asahi Ward | 2 |
| 正蓮寺川公園 ⚠️ | Konohana Ward | 2 |
| Bois de Suminoe Ward (3) ⚠️ | Suminoe Ward | 2 |
| Shimo-fukushima Park ⚠️ | Fukushima Ward | 1 |
| Kitaoe Park ⚠️ | Chūō Ward | 1 |
| Nakanoshima Park ⚠️ | Kita Ward | 1 |
| 波除公園 ⚠️ | Minato Ward | 1 |
| 抱月小公園 ⚠️ | Minato Ward | 1 |
| 三先公園 ⚠️ | Minato Ward | 1 |
| 磯路中央公園 ⚠️ | Minato Ward | 1 |
| 土佐公園 ⚠️ | Nishi Ward | 1 |
| 日吉公園 ⚠️ | Nishi Ward | 1 |
| Toyosato Chuo park ⚠️ | Higashiyodogawa Ward | 1 |
| 東淡路南公園 ⚠️ | Higashiyodogawa Ward | 1 |
| Tenpozan Park ⚠️ | Minato Ward | 1 |
| 東中浜公園 ⚠️ | Joto Ward | 1 |
| 三軒家公園 ⚠️ | Taisho Ward | 1 |
| 永田公園 ⚠️ | Joto Ward | 1 |
| 南中本公園 ⚠️ | Higashinari Ward | 1 |
| Parc de Higashinari Ward (5) ⚠️ | Higashinari Ward | 1 |
| 玉津公園 ⚠️ | Higashinari Ward | 1 |
| 桜ノ宮東公園 ⚠️ | Miyakojima Ward | 1 |
| 鯰江公園 ⚠️ | Joto Ward | 1 |
| Utajima park ⚠️ | Nishiyodogawa Ward | 1 |
| Yagura Park ⚠️ | Nishiyodogawa Ward | 1 |
| Nishiyodo Park ⚠️ | Nishiyodogawa Ward | 1 |
| 安田公園 ⚠️ | Tsurumi Ward | 1 |
| 今林公園 ⚠️ | Higashisumiyoshi Ward | 1 |
| 成育公園 ⚠️ | Joto Ward | 1 |
| 育和公園(東) ⚠️ | Higashisumiyoshi Ward | 1 |
| 巽東緑地 ⚠️ | Ikuno Ward | 1 |
| 平野白鷺公園 ⚠️ | Higashisumiyoshi Ward | 1 |
| Imagawa Park ⚠️ | Higashisumiyoshi Ward | 1 |
| 加美北公園 ⚠️ | Hirano Ward | 1 |
| 川辺大和川公園 ⚠️ | Hirano Ward | 1 |
| 本庄公園 ⚠️ | Kita Ward | 1 |
| 大淀中公園 ⚠️ | Kita Ward | 1 |
| 大淀北公園 ⚠️ | Kita Ward | 1 |
| Kashima Central Park ⚠️ | Yodogawa Ward | 1 |
| Kobayashi Park ⚠️ | Taisho Ward | 1 |
| Tsurumachi-Minami Park ⚠️ | Taisho Ward | 1 |
| 泉尾公園 ⚠️ | Taisho Ward | 1 |
| 上汐町公園 ⚠️ | Tennōji Ward | 1 |
| Forêt de Tsurumi Ward ⚠️ | Tsurumi Ward | 1 |
| Forêt de Tsurumi Ward (4) ⚠️ | Tsurumi Ward | 1 |
| Forêt de Tsurumi Ward (5) ⚠️ | Tsurumi Ward | 1 |
| Parc de Kita Ward (4) ⚠️ | Kita Ward | 1 |
| Forêt de Miyakojima Ward (5) ⚠️ | Miyakojima Ward | 1 |
| Forêt de Tennōji Ward (3) ⚠️ | Tennōji Ward | 1 |
| Juso Park ⚠️ | Yodogawa Ward | 1 |
| Parc de Yodogawa Ward ⚠️ | Yodogawa Ward | 1 |
| Forêt de Kita Ward (73) ⚠️ | Kita Ward | 1 |
| 中加賀屋公園 ⚠️ | Suminoe Ward | 1 |
| Nonakaminami Park ⚠️ | Yodogawa Ward | 1 |
| Forêt de Tennōji Ward (11) ⚠️ | Tennōji Ward | 1 |
| Forêt de Chūō Ward (21) ⚠️ | Chūō Ward | 1 |
| 中野南公園 ⚠️ | Miyakojima Ward | 1 |
| Parc de Miyakojima Ward (2) ⚠️ | Miyakojima Ward | 1 |
| 三国本町公園 ⚠️ | Yodogawa Ward | 1 |
| 毛馬北公園 ⚠️ | Miyakojima Ward | 1 |
| Forêt de Naniwa Ward (9) ⚠️ | Naniwa Ward | 1 |
| Forêt de Tennōji Ward (37) ⚠️ | Tennōji Ward | 1 |
| 西町公園 ⚠️ | Yodogawa Ward | 1 |
| 山口本町公園 ⚠️ | Higashiyodogawa Ward | 1 |
| 淡路3公園 ⚠️ | Higashiyodogawa Ward | 1 |
| 瑞光寺公園 ⚠️ | Higashiyodogawa Ward | 1 |
| Haginochaya South Park ⚠️ | Nishinari Ward | 1 |
| Tengachaya Park ⚠️ | Nishinari Ward | 1 |
| 千舟公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 野田緑地公園 ⚠️ | Fukushima Ward | 1 |
| 金塚ふれあい西公園 ⚠️ | Abeno Ward | 1 |
| においの森 ⚠️ | Chūō Ward | 1 |
| 市民の森 ⚠️ | Chūō Ward | 1 |
| 新家公園 ⚠️ | Fukushima Ward | 1 |
| Parc de Yodogawa Ward (6) ⚠️ | Yodogawa Ward | 1 |
| Parc de Yodogawa Ward (10) ⚠️ | Yodogawa Ward | 1 |
| Parc de Yodogawa Ward (11) ⚠️ | Yodogawa Ward | 1 |
| Forêt de Yodogawa Ward (5) ⚠️ | Yodogawa Ward | 1 |
| Parc de Yodogawa Ward (14) ⚠️ | Yodogawa Ward | 1 |
| Kitakagaya Park ⚠️ | Suminoe Ward | 1 |
| 北鶴橋第2公園 ⚠️ | Ikuno Ward | 1 |
| 新佃公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 播磨大領公園 ⚠️ | Abeno Ward | 1 |
| Parc de Ikuno Ward (6) ⚠️ | Ikuno Ward | 1 |
| 新淀川公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 巽西みのり公園 ⚠️ | Ikuno Ward | 1 |
| Parc de Ikuno Ward (8) ⚠️ | Ikuno Ward | 1 |
| Bois de Minato Ward (2) ⚠️ | Minato Ward | 1 |
| Forêt de Abeno Ward ⚠️ | Abeno Ward | 1 |
| 大和田北公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 朝日橋公園 ⚠️ | Konohana Ward | 1 |
| 北港運河公園 ⚠️ | Konohana Ward | 1 |
| 常吉西臨港緑地 ⚠️ | Konohana Ward | 1 |
| 桃が池公園 ⚠️ | Abeno Ward | 1 |
| 高見新家公園 ⚠️ | Konohana Ward | 1 |
| 焼野南さくら公園 ⚠️ | Tsurumi Ward | 1 |
| 松山公園 ⚠️ | Higashiyodogawa Ward | 1 |
| 北江口中央公園 ⚠️ | Higashiyodogawa Ward | 1 |
| 井高野公園 ⚠️ | Higashiyodogawa Ward | 1 |
| Forêt de Tsurumi Ward (6) ⚠️ | Tsurumi Ward | 1 |
| 茨田大宮中央公園 ⚠️ | Tsurumi Ward | 1 |
| 大和田中央公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 福町西公園 ⚠️ | Nishiyodogawa Ward | 1 |
| 田川公園 ⚠️ | Yodogawa Ward | 1 |
| Momodani Park ⚠️ | Ikuno Ward | 1 |
| 大和川南公園 ⚠️ | Higashisumiyoshi Ward | 1 |
| Parc de Joto Ward (10) ⚠️ | Joto Ward | 1 |
| 空堀桃谷公園 ⚠️ | Chūō Ward | 1 |
| 寺山公園 ⚠️ | Chūō Ward | 1 |
| 鶴町北公園 ⚠️ | Taisho Ward | 1 |
| 平尾亥開公園 (2) ⚠️ | Taisho Ward | 1 |
| 南恩加島公園 ⚠️ | Taisho Ward | 1 |
| 宰相山公園 ⚠️ | Tennōji Ward | 1 |
| Parc de Naniwa Ward (3) ⚠️ | Naniwa Ward | 1 |
| Forêt de Konohana Ward ⚠️ | Konohana Ward | 1 |
| Forêt de Konohana Ward (28) ⚠️ | Konohana Ward | 1 |
| Forêt de Chūō Ward (94) ⚠️ | Chūō Ward | 1 |
| Forêt de Chūō Ward (97) ⚠️ | Chūō Ward | 1 |
| 長吉東部南公園 ⚠️ | Hirano Ward | 1 |
| 川辺東公園 ⚠️ | Hirano Ward | 1 |
| Ten-Shiba ⚠️ | Tennōji Ward | 1 |
| Osaka Nanko fishing gardens ⚠️ | Suminoe Ward | 1 |
| Forêt de Chūō Ward (143) ⚠️ | Chūō Ward | 1 |
| Forêt de Nishi Ward (30) ⚠️ | Nishi Ward | 1 |
| 港大橋臨海緑地 ⚠️ | Suminoe Ward | 1 |
| Parc de Nishiyodogawa Ward (11) ⚠️ | Nishiyodogawa Ward | 1 |
| 加島西公園 ⚠️ | Yodogawa Ward | 1 |
| 南姫島公園 ⚠️ | Nishiyodogawa Ward | 1 |
| Parc de Nishinari Ward (23) ⚠️ | Nishinari Ward | 1 |
| 記念樹の森 ⚠️ | Chūō Ward | 1 |
| Forêt de Chūō Ward (153) ⚠️ | Chūō Ward | 1 |
| 佃公園 ⚠️ | Nishiyodogawa Ward | 1 |
| Naniwa Palące Site Park ⚠️ | Chūō Ward | 1 |
| 三宝寺東児童遊園 ⚠️ | Higashiyodogawa Ward | 1 |
| うめきた公園 サウスパーク ⚠️ | Kita Ward | 1 |
| 敷津浦東公園 ⚠️ | Suminoe Ward | 1 |
| ツバキ園 ⚠️ | Higashisumiyoshi Ward | 1 |
| Forêt de Higashisumiyoshi Ward (45) ⚠️ | Higashisumiyoshi Ward | 1 |
| Forêt de Higashisumiyoshi Ward (46) ⚠️ | Higashisumiyoshi Ward | 1 |
| 盆栽庭園 ⚠️ | Higashisumiyoshi Ward | 1 |
| 阪南公園 ⚠️ | Abeno Ward | 1 |
| Forêt de Higashisumiyoshi Ward (70) ⚠️ | Higashisumiyoshi Ward | 1 |
| Fujita Residence Site Park ⚠️ | Miyakojima Ward | 1 |
| Parc de Hirano Ward (5) ⚠️ | Hirano Ward | 1 |
| Forêt de Chūō Ward (167) ⚠️ | Chūō Ward | 1 |
| Forêt de Chūō Ward (181) ⚠️ | Chūō Ward | 1 |
| Forêt de Nishiyodogawa Ward (11) ⚠️ | Nishiyodogawa Ward | 1 |
| Forêt de Suminoe Ward (23) ⚠️ | Suminoe Ward | 1 |
| Parc de Ikuno Ward (12) ⚠️ | Ikuno Ward | 1 |
| Parc de Nishinari Ward (42) ⚠️ | Nishinari Ward | 1 |
| Parc de Sumiyoshi Ward (41) ⚠️ | Sumiyoshi Ward | 1 |
| Parc de Sumiyoshi Ward (42) ⚠️ | Sumiyoshi Ward | 1 |
| Forêt de Tsurumi Ward (11) ⚠️ | Tsurumi Ward | 1 |
| Matsushima Park ⚠️ | Nishi Ward | 1 |
| 十八条中央公園 ⚠️ | Yodogawa Ward | 1 |
| 中之島西公園 ⚠️ | Kita Ward | 1 |
| 生野東公園 ⚠️ | Ikuno Ward | 1 |
| Sumiyoshi Park ⚠️ | Suminoe Ward | 1 |

1 982 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 2177 parc(s) hors de la fenêtre 10–125 cellules (2177 trop petit(s), 0 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 148 |
| prison | 6 |
| military | 0 |
| **Total déclaré** | **154** |
| dont dans une zone de ce territoire | 0 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
