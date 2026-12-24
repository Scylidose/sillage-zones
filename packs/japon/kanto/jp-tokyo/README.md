# Tokyo (23 arrondissements)

Pack `jp-tokyo` · version 1.1.0 · grille 200 m · Japon › Kantō

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 22 814 |
| dont restreintes (aéroport, militaire, prison) | 533 |
| dont sans chemin (aucune voie à moins de 60 m) | 19 |
| dont en forêt, sans chemin non plus | 1 |
| dont traversées par un cours d'eau, sans chemin non plus | 0 |
| Cellules retirées par le masque d'eau | 4 681 |
| Villes | 23 |
| Arrondissements et quartiers | 0 |
| Îles | 0 |
| Parcs | 8 577 |
| Repères pratiques | 45 982 |
| Lignes de transport en commun | 1 629 |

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

## Villes (23)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ōta | 3 812 | 1 550 | 2 262 | 493 | **1 769** | 2 (0 %) | 508 |
| Setagaya | 2 213 | 12 | 2 201 | 4 | **2 197** |  | 510 |
| Adachi | 2 029 | 108 | 1 921 | 0 | **1 921** |  | 681 |
| Nerima | 1 834 | 4 | 1 830 | 10 | **1 820** |  | 1126 |
| Edogawa | 3 127 | 1 408 | 1 719 | 0 | **1 719** | 5 (0 %) | 673 |
| Kōtō | 2 480 | 927 | 1 553 | 0 | **1 553** | 5 (0 %) | 423 |
| Suginami | 1 281 | 8 | 1 273 | 0 | **1 273** |  | 480 |
| Katsushika | 1 322 | 114 | 1 208 | 6 | **1 202** |  | 406 |
| Itabashi | 1 226 | 27 | 1 199 | 0 | **1 199** | 3 (0 %) | 534 |
| Shinagawa | 988 | 138 | 850 | 0 | **850** | 2 (0 %) | 318 |
| Minato | 907 | 133 | 774 | 0 | **774** | 2 (0 %) | 415 |
| Kita | 780 | 43 | 737 | 5 | **732** |  | 320 |
| Shinjuku | 697 | 4 | 693 | 8 | **685** |  | 265 |
| Nakano | 588 | 2 | 586 | 0 | **586** |  | 209 |
| Shibuya | 573 | 0 | 573 | 1 | **572** |  | 186 |
| Meguro | 562 | 1 | 561 | 6 | **555** |  | 169 |
| Toshima | 493 | 0 | 493 | 0 | **493** |  | 159 |
| Sumida | 525 | 40 | 485 | 0 | **485** |  | 165 |
| Bunkyō | 431 | 2 | 429 | 0 | **429** |  | 263 |
| Chiyoda | 428 | 27 | 401 | 0 | **401** |  | 227 |
| Arakawa | 386 | 16 | 370 | 0 | **370** |  | 189 |
| Taitō | 385 | 16 | 369 | 0 | **369** |  | 196 |
| Chūō | 428 | 101 | 327 | 0 | **327** |  | 117 |

## Parcs (8577)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Shibamata Park | Edogawa | 42 |
| Mizumoto Park | Katsushika | 41 |
| Wakasu Seaside Park | Kōtō | 29 |
| Kasai Rinkai Park | Edogawa | 28 |
| Toneri Park | Adachi | 24 |
| Shinjuku Gyoen National Garden | Shinjuku | 23 |
| Hikarigaoka Park | Nerima | 22 |
| Umi no Mori Park | Kōtō | 22 |
| Ueno Zoological Gardens | Taitō | 22 |
| Yoyogi Park | Shibuya | 18 |
| Kinuta Park | Setagaya | 17 |
| Komazawa Olympic Park | Setagaya | 15 |
| Kokyo Gaien National Garden (2) | Chiyoda | 15 |
| Kokyo Gaien National Garden | Chiyoda | 14 |
| 多摩川ガス橋緑地 | Ōta | 13 |
| Yumenoshima Park | Kōtō | 12 |
| 多摩川緑地 | Ōta | 12 |
| 荒川四ツ木橋緑地 | Sumida | 12 |
| The East Gardens of the Imperial Palace | Chiyoda | 11 |
| Kiba Park (4) | Kōtō | 11 |
| Bois de Setagaya (7) | Setagaya | 10 |
| Forêt de Shibuya (4) | Shibuya | 10 |
| Forêt de Chiyoda (160) | Chiyoda | 10 |
| Johoku-Chuo Park | Nerima | 10 |
| Parc de Kōtō (12) ⚠️ | Kōtō | 9 |
| Oi Central Seaside Park Sports Forest ⚠️ | Shinagawa | 9 |
| Wadabori Park ⚠️ | Suginami | 9 |
| Forêt de Shibuya (2) ⚠️ | Shibuya | 8 |
| Shinozaki Park ⚠️ | Edogawa | 8 |
| Toyosu-Gururi Park ⚠️ | Kōtō | 8 |
| Bois de Minato (37) ⚠️ | Minato | 8 |
| Sumida Park ⚠️ | Taitō | 8 |
| Shiokaze Park ⚠️ | Shinagawa | 8 |
| 多摩川玉川公園 ⚠️ | Setagaya | 7 |
| 日の出町緑地 ⚠️ | Adachi | 7 |
| Tokyo Port Wildbird Park ⚠️ | Ōta | 7 |
| Forêt de Nerima (526) ⚠️ | Nerima | 7 |
| Symbol Promenade Park ⚠️ | Kōtō | 7 |
| Hama-rikyu Gardens ⚠️ | Chūō | 6 |
| Baji koen ⚠️ | Setagaya | 6 |
| Family Park ⚠️ | Setagaya | 6 |
| 足立区立新田わくわく水辺広場公園 ⚠️ | Adachi | 6 |
| Tokyo Water Wide Area Disaster Reduction Park ⚠️ | Kōtō | 6 |
| Ariake Tennis Park ⚠️ | Kōtō | 6 |
| Kitanomaru Park ⚠️ | Chiyoda | 6 |
| Yumenoshima Greenway ⚠️ | Kōtō | 6 |
| Shakujii Park ⚠️ | Nerima | 6 |
| Kasai Marin Park ⚠️ | Edogawa | 6 |
| Hibiya Park ⚠️ | Chiyoda | 5 |
| Arakawa Sports Ground ⚠️ | Edogawa | 5 |
| Kiba Park ⚠️ | Kōtō | 5 |
| Tatsumi Seaside Park ⚠️ | Kōtō | 5 |
| Ariake Seaside Park ⚠️ | Kōtō | 5 |
| Kameido Central Park ⚠️ | Kōtō | 5 |
| Jonanjima Seaside Park ⚠️ | Ōta | 5 |
| Higashi-Ayase Park ⚠️ | Adachi | 5 |
| Higashi-Shirahige Park ⚠️ | Sumida | 4 |
| Roka Koshun-en ⚠️ | Setagaya | 4 |
| Oizumi Chuo Park ⚠️ | Nerima | 4 |
| Akatsuka Park ⚠️ | Itabashi | 4 |
| Setagaya Park ⚠️ | Setagaya | 4 |
| 大島小松川公園 自由の広場 ⚠️ | Edogawa | 4 |
| Wakasu Park ⚠️ | Kōtō | 4 |
| Rinshi No Mori Park ⚠️ | Shinagawa | 4 |
| Toyama Park (2) ⚠️ | Shinjuku | 4 |
| 本門寺公園 ⚠️ | Ōta | 4 |
| Forêt de Bunkyō (96) ⚠️ | Bunkyō | 4 |
| 林試の森公園 ⚠️ | Shinagawa | 4 |
| Kiba Park (2) ⚠️ | Kōtō | 4 |
| 竪川河川敷公園 ⚠️ | Kōtō | 4 |
| 葛飾あらかわ水辺公園 ⚠️ | Katsushika | 4 |
| 多摩川大師橋緑地 ⚠️ | Ōta | 4 |
| Forêt de Katsushika (31) ⚠️ | Katsushika | 4 |
| Forêt de Minato (237) ⚠️ | Minato | 4 |
| Bois de Shinagawa (20) ⚠️ | Shinagawa | 4 |
| 高井戸公園 ⚠️ | Suginami | 4 |
| Shinjuku Central Park ⚠️ | Shinjuku | 4 |
| Koishikawa Kōrakuen Gardens ⚠️ | Bunkyō | 3 |
| Metropolitan Shioiri Park ⚠️ | Arakawa | 3 |
| Okura Athletic Park ⚠️ | Setagaya | 3 |
| Forêt de Chiyoda (5) ⚠️ | Chiyoda | 3 |
| 赤塚公園城址地区 ⚠️ | Itabashi | 3 |
| 中川公園 ⚠️ | Adachi | 3 |
| Ukima Park ⚠️ | Itabashi | 3 |
| Nagisa Park ⚠️ | Edogawa | 3 |
| Showajima ground ⚠️ | Ōta | 3 |
| Shinagawa community park ⚠️ | Shinagawa | 3 |
| Kitami Community Square ⚠️ | Setagaya | 3 |
| Arakawa Nature Park ⚠️ | Arakawa | 3 |
| Akabane Nature Observation Park ⚠️ | Kita | 3 |
| Tamagawadai Park ⚠️ | Ōta | 3 |
| Minato-ga-oka Port Park ⚠️ | Shinagawa | 3 |
| Forêt de Bunkyō (91) ⚠️ | Bunkyō | 3 |
| 都立宇喜田公園 ⚠️ | Edogawa | 3 |
| 東品川海上公園 ⚠️ | Shinagawa | 3 |
| Forêt de Edogawa (24) ⚠️ | Edogawa | 3 |
| Keihin Canalside Greenway ⚠️ | Shinagawa | 3 |
| Oi Central Seaside Park - Nagisa no Mori ⚠️ | Shinagawa | 3 |
| Heiwa no Mori Park ⚠️ | Ōta | 3 |
| Qs-GARDEN ⚠️ | Setagaya | 3 |
| Forêt de Kōtō (22) ⚠️ | Kōtō | 3 |
| Tatsumi Seaside Park (2) ⚠️ | Kōtō | 3 |
| Mejirodai Sporks Park ⚠️ | Bunkyō | 3 |
| 大井ふ頭中央海浜公園なぎさの森 ⚠️ | Shinagawa | 3 |
| 荒川千住新橋緑地（千住新橋グラウンド） ⚠️ | Adachi | 3 |
| 荒川生物生態園 ⚠️ | Itabashi | 3 |
| Forêt de Setagaya (58) ⚠️ | Setagaya | 3 |
| Bois de Kōtō (13) ⚠️ | Kōtō | 3 |
| Bois de Kōtō (17) ⚠️ | Kōtō | 3 |
| Forêt de Shinjuku (97) ⚠️ | Shinjuku | 3 |
| 新河岸東公園 ⚠️ | Kita | 3 |
| Haru no Kaze Park ⚠️ | Nerima | 3 |
| Metropolitan Shioiri Park (2) ⚠️ | Arakawa | 3 |
| Bois de Shinagawa (21) ⚠️ | Shinagawa | 3 |
| Odaiba Marine Park ⚠️ | Minato | 3 |
| 隅田川緑道公園 ⚠️ | Sumida | 3 |
| Omori Furusato no Hamabe Park ⚠️ | Ōta | 3 |
| Forêt de Nerima (527) ⚠️ | Nerima | 3 |
| Mizu no Hiroba Park ⚠️ | Kōtō | 3 |
| Komaba Park ⚠️ | Meguro | 2 |
| Asukayama Park ⚠️ | Kita | 2 |
| Seibiyama lawn field ⚠️ | Suginami | 2 |
| Forêt de Chiyoda (8) ⚠️ | Chiyoda | 2 |
| Kasinomiya park ⚠️ | Suginami | 2 |
| Central Park ⚠️ | Kita | 2 |
| Shinkoiwa Park ⚠️ | Katsushika | 2 |
| Forêt de Nerima (9) ⚠️ | Nerima | 2 |
| Egoda no Mori Park ⚠️ | Nakano | 2 |
| Ojima Komatsugawa Park ⚠️ | Edogawa | 2 |
| Prince Arisugawa Memorial Park ⚠️ | Minato | 2 |
| 都立 和田堀公園 ⚠️ | Suginami | 2 |
| Komabano Park ⚠️ | Meguro | 2 |
| Igusamori Park ⚠️ | Suginami | 2 |
| Aoyama Park South ⚠️ | Minato | 2 |
| Forêt de Shibuya ⚠️ | Shibuya | 2 |
| Forêt de Shibuya (14) ⚠️ | Shibuya | 2 |
| Minamisuna-sanchome Park ⚠️ | Kōtō | 2 |
| Forêt de Minato (14) ⚠️ | Minato | 2 |
| Forêt de Minato (16) ⚠️ | Minato | 2 |
| Forêt de Chiyoda (52) ⚠️ | Chiyoda | 2 |
| Forêt de Chiyoda (53) ⚠️ | Chiyoda | 2 |
| Sport Square Garden, Ojima Komatsugawa Park ⚠️ | Kōtō | 2 |
| 都立篠崎公園B地区 ⚠️ | Edogawa | 2 |
| 総合レクリエーション公園（富士公園） ⚠️ | Edogawa | 2 |
| Hamacho Park ⚠️ | Chūō | 2 |
| Haginaka Park ⚠️ | Ōta | 2 |
| 東調布公園 ⚠️ | Ōta | 2 |
| Takinogawa Park ⚠️ | Kita | 2 |
| Bois de Bunkyō (3) ⚠️ | Bunkyō | 2 |
| Forêt de Toshima (3) ⚠️ | Toshima | 2 |
| Parc de Nerima (17) ⚠️ | Nerima | 2 |
| Kosuge Higashi Sports Park ⚠️ | Katsushika | 2 |
| Futako Tamagawa Park ⚠️ | Setagaya | 2 |
| 新左近川親水公園 ⚠️ | Edogawa | 2 |
| Sogo rekurieshon Park ⚠️ | Edogawa | 2 |
| Matsunokaze Culture Park ⚠️ | Nerima | 2 |
| Forêt de Suginami (9) ⚠️ | Suginami | 2 |
| Edogawa Park ⚠️ | Bunkyō | 2 |
| Chinzan-sō Garden ⚠️ | Bunkyō | 2 |
| にいじゅくみらい公園 ⚠️ | Katsushika | 2 |
| 荒川・砂町水辺公園 ⚠️ | Kōtō | 2 |
| Forêt de Nerima (86) ⚠️ | Nerima | 2 |
| Heiwajima Park ⚠️ | Ōta | 2 |
| Parc de Suginami (36) ⚠️ | Suginami | 2 |
| 横十間川親水公園 (2) ⚠️ | Kōtō | 2 |
| Kiba Park (3) ⚠️ | Kōtō | 2 |
| Tatsumi Greenway ⚠️ | Kōtō | 2 |
| Tatsumi Greenway (3) ⚠️ | Kōtō | 2 |
| Harumi greenway ⚠️ | Chūō | 2 |
| Parc de Sumida (45) ⚠️ | Sumida | 2 |
| 隅田川テラス ⚠️ | Taitō | 2 |
| 荒川千住新橋緑地 ⚠️ | Adachi | 2 |
| Hyogo Island Park ⚠️ | Setagaya | 2 |
| Forêt de Setagaya (60) ⚠️ | Setagaya | 2 |
| Adachi City Urban Agricultural Park ⚠️ | Adachi | 2 |
| Bois de Kōtō (20) ⚠️ | Kōtō | 2 |
| Parc de Edogawa (159) ⚠️ | Edogawa | 2 |
| 東京都立 祖師谷公園 ⚠️ | Setagaya | 2 |
| Forêt de Minato (240) ⚠️ | Minato | 2 |
| Forêt de Chūō (15) ⚠️ | Chūō | 2 |
| Tennozu Park ⚠️ | Shinagawa | 2 |
| Sarueonshi park ⚠️ | Kōtō | 2 |
| Sarueonshi park (2) ⚠️ | Kōtō | 2 |
| Mizumoto Sports Center ⚠️ | Katsushika | 2 |
| Sendaibori River Park ⚠️ | Kōtō | 2 |
| Aomi Minami Port Park ⚠️ | Kōtō | 2 |
| Shinozaki Park (2) ⚠️ | Edogawa | 2 |
| Hanegi Park ⚠️ | Setagaya | 2 |
| Zenpukuji River Green Park ⚠️ | Suginami | 2 |
| Zenpukuji Park ⚠️ | Suginami | 2 |
| 高島平緑地 ⚠️ | Itabashi | 2 |
| Bois de Itabashi (29) ⚠️ | Itabashi | 2 |
| Zenpukuji-gawa park (2) ⚠️ | Suginami | 2 |
| Forêt de Kōtō (124) ⚠️ | Kōtō | 2 |
| Bois de Kōtō (36) ⚠️ | Kōtō | 2 |
| Kyu Shiba Rikyu Garden ⚠️ | Minato | 1 |
| District Toyosu Park ⚠️ | Kōtō | 1 |
| Momiji tani ⚠️ | Minato | 1 |
| Midtown Garden ⚠️ | Minato | 1 |
| simokubo ikoino mori park ⚠️ | Nerima | 1 |
| Parc de Adachi (2) ⚠️ | Adachi | 1 |
| Parc de Minato ⚠️ | Minato | 1 |
| Forêt de Chiyoda (3) ⚠️ | Chiyoda | 1 |
| Suginami Children's Traffic Park ⚠️ | Suginami | 1 |
| 塚山公園 ⚠️ | Suginami | 1 |
| 三井の森公園 ⚠️ | Suginami | 1 |
| Parc de Suginami (2) ⚠️ | Suginami | 1 |
| 玉川上水第三公園 (2) ⚠️ | Suginami | 1 |
| 廻沢南公園 ⚠️ | Setagaya | 1 |
| Parc de Nerima ⚠️ | Nerima | 1 |
| たけしたの森緑地 ⚠️ | Nerima | 1 |
| Disaster Prevention Park ⚠️ | Taitō | 1 |
| East Itabashi Park ⚠️ | Itabashi | 1 |
| Forêt de Chiyoda (13) ⚠️ | Chiyoda | 1 |
| 玉川上水第二公園 (2) ⚠️ | Suginami | 1 |
| 墨田五丁目運動広場 ⚠️ | Sumida | 1 |
| 下高井戸おおぞら公園 ⚠️ | Suginami | 1 |
| Bird Sanctuary ⚠️ | Setagaya | 1 |
| Bois de Setagaya (5) ⚠️ | Setagaya | 1 |
| Parc de Setagaya (9) ⚠️ | Setagaya | 1 |
| 昭栄公園 ⚠️ | Suginami | 1 |
| 八丁堀児童公園 ⚠️ | Nerima | 1 |
| 文化センター公園 ⚠️ | Edogawa | 1 |
| 中央森林公園 ⚠️ | Edogawa | 1 |
| Parc de Setagaya (11) ⚠️ | Setagaya | 1 |
| shikinokaori park ⚠️ | Nerima | 1 |
| Parc de Nerima (4) ⚠️ | Nerima | 1 |
| Forêt de Nerima ⚠️ | Nerima | 1 |
| Forêt de Nerima (4) ⚠️ | Nerima | 1 |
| Forêt de Nerima (5) ⚠️ | Nerima | 1 |
| Forêt de Nerima (6) ⚠️ | Nerima | 1 |
| 東墨田公園 ⚠️ | Sumida | 1 |
| Shibue Park ⚠️ | Katsushika | 1 |
| 東立石緑地公園 ⚠️ | Katsushika | 1 |
| Forêt de Nerima (11) ⚠️ | Nerima | 1 |
| Forêt de Nerima (13) ⚠️ | Nerima | 1 |
| Oizumi Traffic Park ⚠️ | Nerima | 1 |
| 曳舟川親水公園 (6) ⚠️ | Katsushika | 1 |
| Sobunuma Park ⚠️ | Adachi | 1 |
| Showajima 2-chome Park ⚠️ | Ōta | 1 |
| 下赤塚公園 ⚠️ | Itabashi | 1 |
| Parc de Sumida (2) ⚠️ | Sumida | 1 |
| Sazanami Park ⚠️ | Edogawa | 1 |
| Parc de Shibuya (3) ⚠️ | Shibuya | 1 |
| Parc de Edogawa (26) ⚠️ | Edogawa | 1 |
| Parc de Nerima (6) ⚠️ | Nerima | 1 |
| Heiwa Park ⚠️ | Itabashi | 1 |
| 馬橋公園 ⚠️ | Suginami | 1 |
| 北砂公園 ⚠️ | Kōtō | 1 |
| 田向公園 ⚠️ | Meguro | 1 |
| Komazawaryokusen Park ⚠️ | Setagaya | 1 |
| Tamagawa Noge Park ⚠️ | Setagaya | 1 |
| ひらさん広場 ⚠️ | Shinagawa | 1 |
| 夏の雲公園 ⚠️ | Nerima | 1 |
| 桃井原っぱ公園 ⚠️ | Suginami | 1 |
| Seibi Park ⚠️ | Suginami | 1 |
| Kansen-en Park ⚠️ | Shinjuku | 1 |
| あかねぐも公園 ⚠️ | Nerima | 1 |
| Toyama Park ⚠️ | Shinjuku | 1 |
| Sanshinomori park ⚠️ | Suginami | 1 |
| Parc de Suginami (12) ⚠️ | Suginami | 1 |
| 関町ひがし公園 ⚠️ | Nerima | 1 |
| 高井戸西公園 ⚠️ | Suginami | 1 |
| Parc de Suginami (13) ⚠️ | Suginami | 1 |
| Akatsuka Park (2) ⚠️ | Itabashi | 1 |
| Akatsuka Park (3) ⚠️ | Itabashi | 1 |
| Higashiyama Park ⚠️ | Meguro | 1 |
| Nanushi-no-Taki Park ⚠️ | Kita | 1 |
| 花保中央公園 ⚠️ | Adachi | 1 |
| 鮫洲運動公園 ⚠️ | Shinagawa | 1 |
| Bois de Setagaya (9) ⚠️ | Setagaya | 1 |
| Bois de Setagaya (10) ⚠️ | Setagaya | 1 |
| 砂原第二公園 ⚠️ | Katsushika | 1 |
| Parc de Adachi (9) ⚠️ | Adachi | 1 |
| Parc de Adachi (10) ⚠️ | Adachi | 1 |
| しながわ中央公園 ⚠️ | Shinagawa | 1 |
| Forêt de Shibuya (3) ⚠️ | Shibuya | 1 |
| Forêt de Shibuya (6) ⚠️ | Shibuya | 1 |
| Forêt de Shibuya (10) ⚠️ | Shibuya | 1 |
| Forêt de Chiyoda (21) ⚠️ | Chiyoda | 1 |
| Forêt de Chiyoda (22) ⚠️ | Chiyoda | 1 |
| Forêt de Minato (2) ⚠️ | Minato | 1 |
| Forêt de Minato (15) ⚠️ | Minato | 1 |
| Forêt de Chiyoda (43) ⚠️ | Chiyoda | 1 |
| Tetsugakudo Park ⚠️ | Nakano | 1 |
| 港区立円通寺坂公園 ⚠️ | Minato | 1 |
| Forêt de Minato (28) ⚠️ | Minato | 1 |
| 世田谷区立 葭根公園 ⚠️ | Setagaya | 1 |
| 桑田記念児童遊園 ⚠️ | Minato | 1 |
| Kinshibori Park ⚠️ | Sumida | 1 |
| Forêt de Minato (29) ⚠️ | Minato | 1 |
| Seseragi no sato Park ⚠️ | Shinjuku | 1 |
| 二反割公園 ⚠️ | Edogawa | 1 |
| 総合レクリエーション公園（ファミリースポーツ広場） ⚠️ | Edogawa | 1 |
| 総合レクリエーション公園（南葛西少年野球広場） ⚠️ | Edogawa | 1 |
| Parc de Adachi (11) ⚠️ | Adachi | 1 |
| 平井橋第一公園 ⚠️ | Sumida | 1 |
| Parc de Sumida (5) ⚠️ | Sumida | 1 |
| 亀戸七丁目南公園 ⚠️ | Kōtō | 1 |
| 板橋区立　天神下公園 ⚠️ | Itabashi | 1 |
| Yokoamicho Park ⚠️ | Sumida | 1 |
| Akabane Park ⚠️ | Kita | 1 |
| カネボウ公園 ⚠️ | Sumida | 1 |
| ふれあい公園 ⚠️ | Shinjuku | 1 |
| Konan district park ⚠️ | Minato | 1 |
| Shiki no Mori Park ⚠️ | Nakano | 1 |
| Higashikōjiya emergency meeting park ⚠️ | Ōta | 1 |
| 北前掘緑地 ⚠️ | Ōta | 1 |
| 下丸子公園 ⚠️ | Ōta | 1 |
| 西霧ヶ谷公園 ⚠️ | Shinagawa | 1 |
| Parc de Meguro (2) ⚠️ | Meguro | 1 |
| Parc de Kōtō (11) ⚠️ | Kōtō | 1 |
| 城北公園 ⚠️ | Itabashi | 1 |
| 葛西防災公園 ⚠️ | Edogawa | 1 |
| 夢の島東少年野球場 ⚠️ | Kōtō | 1 |
| 宇奈根龍王公園 (2) ⚠️ | Setagaya | 1 |
| 新長島川親水公園 ⚠️ | Edogawa | 1 |
| Shinagawa-ku Bunko no Mori ⚠️ | Shinagawa | 1 |
| Otsuka Park ⚠️ | Bunkyō | 1 |
| Todoroki Valley Park ⚠️ | Setagaya | 1 |
| 富久さくら公園 ⚠️ | Shinjuku | 1 |
| Shiomi Sazanami Park ⚠️ | Kōtō | 1 |
| Shiomi Sports Park ⚠️ | Kōtō | 1 |
| 葛飾にいじゅくみらい公園運動場多目的広場 ⚠️ | Katsushika | 1 |
| Bunkyomiya-shita Park ⚠️ | Bunkyō | 1 |
| 大島小松川公園 ⚠️ | Kōtō | 1 |
| 砂町公園 ⚠️ | Kōtō | 1 |
| Parc de Kita (5) ⚠️ | Kita | 1 |
| 世田谷区立若林公園 ⚠️ | Setagaya | 1 |
| 東山貝塚公園 ⚠️ | Meguro | 1 |
| 江南公園 ⚠️ | Adachi | 1 |
| 元渕江公園 ⚠️ | Adachi | 1 |
| 池袋本町公園 ⚠️ | Toshima | 1 |
| Parc de Adachi (12) ⚠️ | Adachi | 1 |
| 都立 尾久の原公園 ⚠️ | Arakawa | 1 |
| Parc de Adachi (14) ⚠️ | Adachi | 1 |
| Parc de Adachi (17) ⚠️ | Adachi | 1 |
| 千住スポーツ公園 ⚠️ | Adachi | 1 |
| Nakameguro Park ⚠️ | Meguro | 1 |
| 大谷田公園 ⚠️ | Adachi | 1 |
| Kita Shikahama Park ⚠️ | Adachi | 1 |
| Parc de Adachi (18) ⚠️ | Adachi | 1 |
| Parc de Adachi (19) ⚠️ | Adachi | 1 |
| Parc de Adachi (20) ⚠️ | Adachi | 1 |
| 堀之内公園 ⚠️ | Adachi | 1 |
| 谷在家公園 ⚠️ | Adachi | 1 |
| 入谷中郷北公園 ⚠️ | Adachi | 1 |
| 入谷7号公園 ⚠️ | Adachi | 1 |
| 舎人一号公園 ⚠️ | Adachi | 1 |
| Toneri ikīki Park ⚠️ | Adachi | 1 |
| Parc de Adachi (22) ⚠️ | Adachi | 1 |
| 谷中公園 ⚠️ | Adachi | 1 |
| 前沼公園 ⚠️ | Adachi | 1 |
| Sakamotocho Park ⚠️ | Chūō | 1 |
| 高島平七丁目第二公園 ⚠️ | Itabashi | 1 |
| 蓮根二丁目公園 ⚠️ | Itabashi | 1 |
| Parc de Shibuya (5) ⚠️ | Shibuya | 1 |
| Arakawa Park ⚠️ | Arakawa | 1 |
| Himonya Park ⚠️ | Meguro | 1 |
| Parc de Meguro (4) ⚠️ | Meguro | 1 |
| Higashi-Shinagawa Park ⚠️ | Shinagawa | 1 |
| 小泉公園 ⚠️ | Setagaya | 1 |
| Hongo contact park ⚠️ | Nakano | 1 |
| 板橋区立赤塚新町公園 ⚠️ | Itabashi | 1 |
| 新宿交通公園 ⚠️ | Katsushika | 1 |
| Forêt de Minato (56) ⚠️ | Minato | 1 |
| Forêt de Shinagawa (4) ⚠️ | Shinagawa | 1 |
| 鳥の島 ⚠️ | Minato | 1 |
| 鳥の島 (2) ⚠️ | Minato | 1 |
| 荏原南公園 ⚠️ | Shinagawa | 1 |
| 妙正寺川公園 ⚠️ | Shinjuku | 1 |
| 中野上高田公園 ⚠️ | Nakano | 1 |
| Ochiai Park ⚠️ | Shinjuku | 1 |
| Forêt de Minato (66) ⚠️ | Shinjuku | 1 |
| Forêt de Toshima ⚠️ | Toshima | 1 |
| Kamitakada Nichome Park ⚠️ | Nakano | 1 |
| Forêt de Shibuya (27) ⚠️ | Shibuya | 1 |
| 西戸山公園 ⚠️ | Shinjuku | 1 |
| 石神井公園 野鳥風致地区 ⚠️ | Nerima | 1 |
| 蒲田一丁目公園 ⚠️ | Ōta | 1 |
| Forêt de Minato (69) ⚠️ | Shinagawa | 1 |
| Forêt de Minato (70) ⚠️ | Minato | 1 |
| Forêt de Minato (72) ⚠️ | Minato | 1 |
| 千鳥いこい公園 ⚠️ | Ōta | 1 |
| 浜川公園 ⚠️ | Shinagawa | 1 |
| 総合レクリエーション公園（新田の森公園） ⚠️ | Edogawa | 1 |
| Forêt de Bunkyō (11) ⚠️ | Bunkyō | 1 |
| Nakamura Kashiwa Park ⚠️ | Nerima | 1 |
| Forêt de Minato (79) ⚠️ | Minato | 1 |
| Forêt de Meguro ⚠️ | Meguro | 1 |
| 高円寺東公園 ⚠️ | Suginami | 1 |
| Forêt de Taitō ⚠️ | Taitō | 1 |
| Forêt de Bunkyō (21) ⚠️ | Bunkyō | 1 |
| Forêt de Bunkyō (47) ⚠️ | Bunkyō | 1 |
| 中根公園 ⚠️ | Meguro | 1 |
| Kiyosumi Park ⚠️ | Kōtō | 1 |
| 貴船堀緑地 (4) ⚠️ | Ōta | 1 |
| 高輪森の公園 ⚠️ | Minato | 1 |
| Gyosen Park ⚠️ | Edogawa | 1 |
| 千鳥いこい公園 (2) ⚠️ | Ōta | 1 |
| Tenno Park ⚠️ | Arakawa | 1 |
| Oizumi Sakura Sports Park ⚠️ | Nerima | 1 |
| 日暮里南公園 ⚠️ | Arakawa | 1 |
| Kyobashi Park ⚠️ | Chūō | 1 |
| Akabane Sports-no-Mori Park ⚠️ | Kita | 1 |
| Forêt de Minato (92) ⚠️ | Minato | 1 |
| Parc de Kōtō (23) ⚠️ | Kōtō | 1 |
| Kita Athletic Park ⚠️ | Kita | 1 |
| Forêt de Bunkyō (83) ⚠️ | Bunkyō | 1 |
| 赤塚公園 ⚠️ | Itabashi | 1 |
| Kobai Park ⚠️ | Itabashi | 1 |
| Den-en-Chofu Seseragi Park ⚠️ | Ōta | 1 |
| 成城みつ池 ⚠️ | Setagaya | 1 |
| Akatsuka Park (4) ⚠️ | Itabashi | 1 |
| Forêt de Setagaya (20) ⚠️ | Setagaya | 1 |
| Wakakusa Park ⚠️ | Edogawa | 1 |
| 東小松川公園 ⚠️ | Edogawa | 1 |
| 小松川境川親水公園 ⚠️ | Edogawa | 1 |
| 八ツ口公園 ⚠️ | Adachi | 1 |
| Parc de Ōta (23) ⚠️ | Ōta | 1 |
| Forêt de Suginami (2) ⚠️ | Suginami | 1 |
| びくに公園 ⚠️ | Nerima | 1 |
| Forêt de Setagaya (29) ⚠️ | Setagaya | 1 |
| Toyosu 6-chome Park ⚠️ | Kōtō | 1 |
| Forêt de Minato (93) ⚠️ | Minato | 1 |
| 保存樹林 (2) ⚠️ | Nakano | 1 |
| 里山の樹林 ⚠️ | Nakano | 1 |
| Hokima Park ⚠️ | Adachi | 1 |
| 上千葉砂原公園 ⚠️ | Katsushika | 1 |
| Nishi-Koiwa Park ⚠️ | Edogawa | 1 |
| Parc de Kōtō (29) ⚠️ | Kōtō | 1 |
| Bois de Suginami (9) ⚠️ | Suginami | 1 |
| Bois de Suginami (22) ⚠️ | Suginami | 1 |
| Bois de Suginami (31) ⚠️ | Suginami | 1 |
| Bois de Suginami (38) ⚠️ | Suginami | 1 |
| Forêt de Setagaya (37) ⚠️ | Setagaya | 1 |
| Bois de Setagaya (12) ⚠️ | Setagaya | 1 |
| Tokiwabashi Park ⚠️ | Chiyoda | 1 |
| Azusawa Park ⚠️ | Itabashi | 1 |
| Bois de Chiyoda (9) ⚠️ | Chiyoda | 1 |
| Bois de Chiyoda (11) ⚠️ | Chiyoda | 1 |
| Forêt de Minato (102) ⚠️ | Minato | 1 |
| Aomi Central Port Park ⚠️ | Kōtō | 1 |
| Bois de Kōtō (7) ⚠️ | Kōtō | 1 |
| はやいち公園 ⚠️ | Nerima | 1 |
| 清水山憩いの森 ⚠️ | Nerima | 1 |
| Harumi Port Park ⚠️ | Chūō | 1 |
| ふくし公園 ⚠️ | Ōta | 1 |
| Harumi Seaside Park ⚠️ | Chūō | 1 |
| Forêt de Minato (104) ⚠️ | Minato | 1 |
| Botancho Park ⚠️ | Kōtō | 1 |
| Etchujima Park ⚠️ | Kōtō | 1 |
| Shimizuzaka Park ⚠️ | Kita | 1 |
| 港南三丁目遊び場 ⚠️ | Minato | 1 |
| Forêt de Kita (3) ⚠️ | Kita | 1 |
| 西戸山公園 (2) ⚠️ | Shinjuku | 1 |
| 西ヶ原みんなの公園 ⚠️ | Kita | 1 |
| 阿佐谷南公園 ⚠️ | Suginami | 1 |
| Forêt de Chūō (2) ⚠️ | Chūō | 1 |
| Forêt de Chūō (3) ⚠️ | Chūō | 1 |
| Forêt de Chūō (4) ⚠️ | Chūō | 1 |
| Bois de Suginami (49) ⚠️ | Suginami | 1 |
| Traffic Garden ⚠️ | Arakawa | 1 |
| 長島一号公園 ⚠️ | Edogawa | 1 |
| Forêt de Suginami (11) ⚠️ | Suginami | 1 |
| Forêt de Bunkyō (113) ⚠️ | Bunkyō | 1 |
| Arakawa Yuen Sports Ground ⚠️ | Arakawa | 1 |
| 高稲荷公園 ⚠️ | Nerima | 1 |
| Parc de Kita (21) ⚠️ | Kita | 1 |
| ryokufuu park ⚠️ | Nerima | 1 |
| Toshima Park ⚠️ | Kita | 1 |
| 東水元公園 ⚠️ | Katsushika | 1 |
| Kakikarachō Park ⚠️ | Chūō | 1 |
| Parc de Kita (35) ⚠️ | Kita | 1 |
| Nishi Gotanda Park ⚠️ | Shinagawa | 1 |
| Parc de Chūō (13) ⚠️ | Chūō | 1 |
| Tatsunuma Park ⚠️ | Adachi | 1 |
| 品川セントラルガーデン ⚠️ | Minato | 1 |
| Forêt de Kita (25) ⚠️ | Kita | 1 |
| 大場川児童公園 ⚠️ | Katsushika | 1 |
| Shinkiba Park ⚠️ | Kōtō | 1 |
| 大泉公園 (2) ⚠️ | Nerima | 1 |
| 練馬区立やまなみ公園 ⚠️ | Nerima | 1 |
| Parc de Arakawa (7) ⚠️ | Arakawa | 1 |
| 板谷公園 ⚠️ | Itabashi | 1 |
| 長崎六丁目児童遊 ⚠️ | Toshima | 1 |
| 町屋 第四児童遊園 ⚠️ | Arakawa | 1 |
| 千住龍田町 防災ひろば ⚠️ | Adachi | 1 |
| Parc de Minato (26) ⚠️ | Minato | 1 |
| Parc de Adachi (79) ⚠️ | Adachi | 1 |
| 竹の塚第六公園 ⚠️ | Adachi | 1 |
| Parc de Adachi (90) ⚠️ | Adachi | 1 |
| Parc de Adachi (94) ⚠️ | Adachi | 1 |
| 船堀スポーツ公園 ⚠️ | Edogawa | 1 |
| 横十間川親水公園 ⚠️ | Kōtō | 1 |
| Forêt de Chiyoda (73) ⚠️ | Chiyoda | 1 |
| Forêt de Shinjuku (47) ⚠️ | Shinjuku | 1 |
| Forêt de Nerima (26) ⚠️ | Itabashi | 1 |
| Forêt de Nerima (27) ⚠️ | Nerima | 1 |
| 浮間つり堀公園 ⚠️ | Kita | 1 |
| 碑文谷公園 ⚠️ | Meguro | 1 |
| 池袋本町電車の見える公園 ⚠️ | Toshima | 1 |
| Tousei Park ⚠️ | Taitō | 1 |
| Tsutsumi Children's Park ⚠️ | Taitō | 1 |
| Nihonzutsumi Park ⚠️ | Taitō | 1 |
| 白ゆり公園 ⚠️ | Katsushika | 1 |
| 権現山公園 ⚠️ | Shinagawa | 1 |
| 八広中央公園 ⚠️ | Sumida | 1 |
| 新川公園 ⚠️ | Chūō | 1 |
| 五丁田公園 ⚠️ | Adachi | 1 |
| 石神井公園 山桜園 ⚠️ | Nerima | 1 |
| 森ヶ崎海岸公園 ⚠️ | Ōta | 1 |
| Rokusobashi Park ⚠️ | Ōta | 1 |
| Morigasaki Park ⚠️ | Ōta | 1 |
| 諏訪公園 ⚠️ | Shinjuku | 1 |
| Ishikawajima Park ⚠️ | Chūō | 1 |
| Bois de Kita (24) ⚠️ | Kita | 1 |
| 加平第一公園 ⚠️ | Adachi | 1 |
| Parc de Adachi (130) ⚠️ | Adachi | 1 |
| Parc de Adachi (132) ⚠️ | Adachi | 1 |
| Parc de Katsushika (35) ⚠️ | Katsushika | 1 |
| 八か村落しファミリー公園 ⚠️ | Adachi | 1 |
| 松島二丁目広場 ⚠️ | Edogawa | 1 |
| Parc de Edogawa (99) ⚠️ | Edogawa | 1 |
| 江北平成公園 ⚠️ | Adachi | 1 |
| 見晴らし橋公園 ⚠️ | Ōta | 1 |
| Bois de Itabashi (3) ⚠️ | Itabashi | 1 |
| 多摩川大橋緑地 ⚠️ | Ōta | 1 |
| 足立区立江北公園 ⚠️ | Adachi | 1 |
| Shinonome Park ⚠️ | Kōtō | 1 |
| 練馬区立こどもの森 ⚠️ | Nerima | 1 |
| Keihinjima Port Park ⚠️ | Ōta | 1 |
| 西徳第一公園 ⚠️ | Itabashi | 1 |
| Parc de Itabashi (49) ⚠️ | Itabashi | 1 |
| 柳島児童公園 ⚠️ | Sumida | 1 |
| Forêt de Edogawa (11) ⚠️ | Edogawa | 1 |
| Forêt de Edogawa (59) ⚠️ | Edogawa | 1 |
| Parc de Kōtō (42) ⚠️ | Kōtō | 1 |
| Forêt de Edogawa (87) ⚠️ | Edogawa | 1 |
| Forêt de Edogawa (90) ⚠️ | Edogawa | 1 |
| Forêt de Edogawa (92) ⚠️ | Edogawa | 1 |
| 北砂第二公園 ⚠️ | Kōtō | 1 |
| 州崎川緑道公園 ⚠️ | Kōtō | 1 |
| 塩浜こどもの広場 ⚠️ | Kōtō | 1 |
| 塩浜公園 ⚠️ | Kōtō | 1 |
| Maruyama Shinmachi Park ⚠️ | Bunkyō | 1 |
| Parc de Chūō (27) ⚠️ | Chūō | 1 |
| Motoshiba Park ⚠️ | Shinagawa | 1 |
| ゆりの木通り南公園 ⚠️ | Nerima | 1 |
| East-Ikebukuro Park ⚠️ | Toshima | 1 |
| Meguro Central Civic Park ⚠️ | Meguro | 1 |
| 田道広場公園 ⚠️ | Meguro | 1 |
| Bois de Ōta (88) ⚠️ | Ōta | 1 |
| 衾町公園 ⚠️ | Meguro | 1 |
| Bois de Nerima (3) ⚠️ | Nerima | 1 |
| Hinokicho Park ⚠️ | Minato | 1 |
| Bois de Minato (30) ⚠️ | Minato | 1 |
| Parc de Setagaya (81) ⚠️ | Setagaya | 1 |
| トリニティ芝浦緑地 ⚠️ | Minato | 1 |
| Forêt de Kōtō (9) ⚠️ | Kōtō | 1 |
| Forêt de Kōtō (11) ⚠️ | Kōtō | 1 |
| Forêt de Nerima (107) ⚠️ | Nerima | 1 |
| Yashio Park ⚠️ | Shinagawa | 1 |
| Parc de Nakano (18) ⚠️ | Nakano | 1 |
| Parc de Itabashi (54) ⚠️ | Itabashi | 1 |
| Parc de Itabashi (70) ⚠️ | Itabashi | 1 |
| Bois de Kita (38) ⚠️ | Kita | 1 |
| Fukutomigawa Park ⚠️ | Kōtō | 1 |
| 東山公園 (2) ⚠️ | Itabashi | 1 |
| Parc de Itabashi (114) ⚠️ | Itabashi | 1 |
| Parc de Itabashi (116) ⚠️ | Itabashi | 1 |
| Bois de Nerima (10) ⚠️ | Nerima | 1 |
| Parc de Nerima (103) ⚠️ | Nerima | 1 |
| Parc de Nerima (122) ⚠️ | Nerima | 1 |
| Parc de Nerima (125) ⚠️ | Nerima | 1 |
| 練馬区立 西大泉こさくっぱら緑地 ⚠️ | Nerima | 1 |
| Hatoba ⚠️ | Chūō | 1 |
| 荒川小菅緑地公園 ⚠️ | Katsushika | 1 |
| 滝下橋緑道 ⚠️ | Setagaya | 1 |
| Forêt de Nerima (118) ⚠️ | Nerima | 1 |
| Sports ground, Kohoku Park ⚠️ | Adachi | 1 |
| Parc de Adachi (164) ⚠️ | Adachi | 1 |
| 安養院境内 ⚠️ | Itabashi | 1 |
| Parc de Adachi (195) ⚠️ | Adachi | 1 |
| Harumibashi park ⚠️ | Kōtō | 1 |
| Parc de Adachi (220) ⚠️ | Adachi | 1 |
| Parc de Adachi (228) ⚠️ | Adachi | 1 |
| Parc de Adachi (233) ⚠️ | Adachi | 1 |
| 大井ふ頭中央海浜公園みどりヶ浜 ⚠️ | Ōta | 1 |
| Parc de Adachi (242) ⚠️ | Adachi | 1 |
| Parc de Adachi (255) ⚠️ | Adachi | 1 |
| 六月町アパート第一公園 ⚠️ | Adachi | 1 |
| Parc de Adachi (266) ⚠️ | Adachi | 1 |
| Parc de Adachi (271) ⚠️ | Adachi | 1 |
| Parc de Adachi (277) ⚠️ | Adachi | 1 |
| 足立区立保塚公園 ⚠️ | Adachi | 1 |
| Parc de Adachi (297) ⚠️ | Adachi | 1 |
| Forêt de Ōta (30) ⚠️ | Ōta | 1 |
| Tokai Port Park ⚠️ | Ōta | 1 |
| Ougi Central Park ⚠️ | Adachi | 1 |
| Parc de Adachi (320) ⚠️ | Adachi | 1 |
| Parc de Adachi (322) ⚠️ | Adachi | 1 |
| Parc de Adachi (328) ⚠️ | Adachi | 1 |
| 佐野いこいの森緑地 ⚠️ | Adachi | 1 |
| Parc de Adachi (337) ⚠️ | Adachi | 1 |
| Parc de Setagaya (88) ⚠️ | Setagaya | 1 |
| 上野毛自然公園 ⚠️ | Setagaya | 1 |
| 芝浦運河緑地 ⚠️ | Minato | 1 |
| 芝浦一丁目公開空地 ⚠️ | Minato | 1 |
| 白髭児童遊園 ⚠️ | Edogawa | 1 |
| 大杉公園 ⚠️ | Edogawa | 1 |
| Parc de Edogawa (114) ⚠️ | Edogawa | 1 |
| ソラムナード羽田緑地 ⚠️ | Ōta | 1 |
| Parc de Katsushika (66) ⚠️ | Katsushika | 1 |
| Parc de Edogawa (116) ⚠️ | Edogawa | 1 |
| 玉堤グランド ⚠️ | Setagaya | 1 |
| Nakasu Park ⚠️ | Chūō | 1 |
| 大泉学園町希望が丘公園 ⚠️ | Nerima | 1 |
| 北沼公園 ⚠️ | Katsushika | 1 |
| Parc de Edogawa (137) ⚠️ | Edogawa | 1 |
| Shiba Park (2) ⚠️ | Minato | 1 |
| Parc de Minato (31) ⚠️ | Minato | 1 |
| Forêt de Chiyoda (131) ⚠️ | Chiyoda | 1 |
| 芝浦中央公園(C面) ⚠️ | Minato | 1 |
| Parc de Suginami (23) ⚠️ | Suginami | 1 |
| Parc de Katsushika (202) ⚠️ | Katsushika | 1 |
| Forêt de Kōtō (21) ⚠️ | Kōtō | 1 |
| Forêt de Edogawa (130) ⚠️ | Edogawa | 1 |
| 西綾瀬そよかぜ公園 ⚠️ | Adachi | 1 |
| Forêt de Kōtō (26) ⚠️ | Kōtō | 1 |
| Parc de Suginami (32) ⚠️ | Suginami | 1 |
| Forêt de Nakano (27) ⚠️ | Nakano | 1 |
| 烏山地下自転車場 ⚠️ | Setagaya | 1 |
| 豊住公園 ⚠️ | Kōtō | 1 |
| 仙台堀川公園 ⚠️ | Kōtō | 1 |
| Parc de Arakawa (26) ⚠️ | Arakawa | 1 |
| 毛長公園 ⚠️ | Adachi | 1 |
| 勝どき隅田川テラス公園 ⚠️ | Chūō | 1 |
| Forêt de Shinjuku (96) ⚠️ | Shinjuku | 1 |
| Forêt de Nerima (412) ⚠️ | Nerima | 1 |
| Forêt de Ōta (56) ⚠️ | Ōta | 1 |
| Forêt de Edogawa (149) ⚠️ | Edogawa | 1 |
| Bois de Edogawa (17) ⚠️ | Edogawa | 1 |
| Parc de Suginami (38) ⚠️ | Suginami | 1 |
| Forêt de Nerima (456) ⚠️ | Nerima | 1 |
| Forêt de Nerima (459) ⚠️ | Nerima | 1 |
| 新芝運河沿緑地 ⚠️ | Minato | 1 |
| Forêt de Nerima (467) ⚠️ | Nerima | 1 |
| Forêt de Nerima (475) ⚠️ | Nerima | 1 |
| Sanyabori Park ⚠️ | Taitō | 1 |
| 銅像堀公園 ⚠️ | Sumida | 1 |
| Parc de Adachi (362) ⚠️ | Adachi | 1 |
| Parc de Adachi (363) ⚠️ | Adachi | 1 |
| 堀切水辺公園 ⚠️ | Katsushika | 1 |
| 練馬城址公園 ⚠️ | Nerima | 1 |
| 旧中川水辺公園 ⚠️ | Sumida | 1 |
| 小菅西公園 ⚠️ | Katsushika | 1 |
| 東葛西四丁目公園 ⚠️ | Edogawa | 1 |
| Bois de Taitō (74) ⚠️ | Taitō | 1 |
| 代沢せせらぎ公園 ⚠️ | Setagaya | 1 |
| しまちびっ子遊園地 ⚠️ | Nerima | 1 |
| Higashiyashio Greenway ⚠️ | Shinagawa | 1 |
| Forêt de Kōtō (78) ⚠️ | Kōtō | 1 |
| Forêt de Shinagawa (91) ⚠️ | Shinagawa | 1 |
| Forêt de Kōtō (92) ⚠️ | Kōtō | 1 |
| Forêt de Ōta (68) ⚠️ | Ōta | 1 |
| Forêt de Kōtō (93) ⚠️ | Kōtō | 1 |
| 練馬区立わかば児童公園 ⚠️ | Nerima | 1 |
| 下石神井緑地 ⚠️ | Nerima | 1 |
| Forêt de Setagaya (50) ⚠️ | Setagaya | 1 |
| Forêt de Setagaya (53) ⚠️ | Setagaya | 1 |
| Forêt de Setagaya (55) ⚠️ | Setagaya | 1 |
| Forêt de Setagaya (56) ⚠️ | Setagaya | 1 |
| Forêt de Ōta (95) ⚠️ | Ōta | 1 |
| 市谷の杜 ⚠️ | Shinjuku | 1 |
| Bois de Kōtō (11) ⚠️ | Kōtō | 1 |
| Bois de Kōtō (12) ⚠️ | Kōtō | 1 |
| Toyosu Market Roof Garden ⚠️ | Kōtō | 1 |
| Bois de Ōta (143) ⚠️ | Ōta | 1 |
| Forêt de Setagaya (61) ⚠️ | Setagaya | 1 |
| Bois de Meguro (19) ⚠️ | Meguro | 1 |
| Bois de Ōta (144) ⚠️ | Ōta | 1 |
| Parc de Chūō (31) ⚠️ | Chūō | 1 |
| Bois de Adachi (32) ⚠️ | Adachi | 1 |
| Forêt de Nerima (494) ⚠️ | Nerima | 1 |
| Forêt de Shinjuku (98) ⚠️ | Shinjuku | 1 |
| Bois de Meguro (21) ⚠️ | Meguro | 1 |
| 馬事公苑 ⚠️ | Setagaya | 1 |
| Forêt de Setagaya (65) ⚠️ | Setagaya | 1 |
| Bois de Itabashi (18) ⚠️ | Itabashi | 1 |
| Bois de Itabashi (20) ⚠️ | Itabashi | 1 |
| Bois de Itabashi (21) ⚠️ | Itabashi | 1 |
| Bois de Meguro (25) ⚠️ | Meguro | 1 |
| Bois de Nakano (10) ⚠️ | Nakano | 1 |
| Happo Gardens ⚠️ | Minato | 1 |
| Bois de Kōtō (18) ⚠️ | Kōtō | 1 |
| Bois de Kōtō (22) ⚠️ | Kōtō | 1 |
| Bois de Kōtō (25) ⚠️ | Kōtō | 1 |
| Bois de Setagaya (49) ⚠️ | Setagaya | 1 |
| Forêt de Minato (169) ⚠️ | Minato | 1 |
| Forêt de Minato (170) ⚠️ | Minato | 1 |
| Forêt de Edogawa (183) ⚠️ | Edogawa | 1 |
| Bois de Meguro (26) ⚠️ | Meguro | 1 |
| Forêt de Edogawa (194) ⚠️ | Edogawa | 1 |
| Forêt de Katsushika (6) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (7) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (12) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (14) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (28) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (30) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (32) ⚠️ | Katsushika | 1 |
| Forêt de Katsushika (36) ⚠️ | Katsushika | 1 |
| Forêt de Setagaya (79) ⚠️ | Setagaya | 1 |
| Parc de Suginami (43) ⚠️ | Suginami | 1 |
| Forêt de Kōtō (113) ⚠️ | Kōtō | 1 |
| Bois de Itabashi (25) ⚠️ | Itabashi | 1 |
| Bois de Sumida (11) ⚠️ | Sumida | 1 |
| Forêt de Suginami (42) ⚠️ | Suginami | 1 |
| Forêt de Kōtō (116) ⚠️ | Kōtō | 1 |
| Forêt de Setagaya (82) ⚠️ | Setagaya | 1 |
| Bois de Meguro (41) ⚠️ | Meguro | 1 |
| Forêt de Setagaya (83) ⚠️ | Setagaya | 1 |
| Forêt de Kōtō (118) ⚠️ | Kōtō | 1 |
| Parc de Kōtō (60) ⚠️ | Kōtō | 1 |
| Bois de Adachi (53) ⚠️ | Adachi | 1 |
| Bois de Adachi (57) ⚠️ | Adachi | 1 |
| Bois de Bunkyō (32) ⚠️ | Bunkyō | 1 |
| Bois de Setagaya (64) ⚠️ | Setagaya | 1 |
| Parc de Kōtō (64) ⚠️ | Kōtō | 1 |
| 大島小松川公園(風の広場) ⚠️ | Edogawa | 1 |
| Parc de Kōtō (65) ⚠️ | Kōtō | 1 |
| Otomeyama Park ⚠️ | Shinjuku | 1 |
| Forêt de Chiyoda (162) ⚠️ | Chiyoda | 1 |
| Bois de Shinjuku (21) ⚠️ | Shinjuku | 1 |
| 喜多見公園 ⚠️ | Setagaya | 1 |
| Forêt de Meguro (28) ⚠️ | Meguro | 1 |
| Shibaura Chuo Park ⚠️ | Minato | 1 |
| Heiwa no Mori Park (2) ⚠️ | Nakano | 1 |
| Daiba Park ⚠️ | Minato | 1 |
| Forêt de Setagaya (92) ⚠️ | Setagaya | 1 |
| Bois de Ōta (161) ⚠️ | Ōta | 1 |
| ベルモント公園 ⚠️ | Adachi | 1 |
| 呑川親水公園 ⚠️ | Setagaya | 1 |
| Forêt de Meguro (29) ⚠️ | Meguro | 1 |
| 次大夫堀公園 ⚠️ | Setagaya | 1 |
| 宮前公園 (3) ⚠️ | Arakawa | 1 |
| 本羽田公園 ⚠️ | Ōta | 1 |
| Sumida Kinshi Park ⚠️ | Sumida | 1 |
| Sotobori Park ⚠️ | Shinjuku | 1 |
| Forêt de Minato (242) ⚠️ | Minato | 1 |
| Akatsuki Port Park ⚠️ | Kōtō | 1 |
| Bois de Suginami (80) ⚠️ | Suginami | 1 |
| Bois de Adachi (61) ⚠️ | Adachi | 1 |
| Forêt de Nerima (525) ⚠️ | Nerima | 1 |
| Forêt de Suginami (48) ⚠️ | Suginami | 1 |
| Forêt de Suginami (50) ⚠️ | Suginami | 1 |
| Bois de Meguro (43) ⚠️ | Meguro | 1 |
| Forêt de Kōtō (125) ⚠️ | Kōtō | 1 |

7 819 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 8553 parc(s) hors de la fenêtre 10–125 cellules (8553 trop petit(s), 0 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 498 |
| military | 99 |
| prison | 6 |
| **Total déclaré** | **603** |
| dont dans une zone de ce territoire | 533 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Ōta | 493 |
| Nerima | 10 |
| Shinjuku | 8 |
| Meguro | 6 |
| Katsushika | 6 |
| Kita | 5 |
| Setagaya | 4 |
| Shibuya | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
