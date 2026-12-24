# Jakarta

Pack `id-jakarta` · version 1.1.0 · grille 200 m · Indonésie › Java

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 16 158 |
| dont restreintes (aéroport, militaire, prison) | 532 |
| dont sans chemin (aucune voie à moins de 60 m) | 101 |
| dont en forêt, sans chemin non plus | 1 |
| dont traversées par un cours d'eau, sans chemin non plus | 4 |
| Cellules retirées par le masque d'eau | 375 |
| Villes | 268 |
| Arrondissements et quartiers | 0 |
| Îles | 6 |
| Parcs | 1 548 |
| Repères pratiques | 6 185 |
| Lignes de transport en commun | 455 |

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
| Jakarta Barat | 3 164 | somme de 56 villes |
| Jakarta Pusat | 1 198 | somme de 44 villes |
| Jakarta Selatan | 3 643 | somme de 65 villes |
| Jakarta Timur | 4 604 | somme de 66 villes |
| Jakarta Utara | 3 428 | somme de 31 villes |
| Kepulauan Seribu | 126 | somme de 6 villes |

Une île *composite* n'a pas de cellules à elle : sa progression est la somme de ses villes, et ses cellules ne lui sont jamais rattachées directement — elles compteraient deux fois.

## Villes (268)

| Zone | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Halim Perdana Kusuma | 323 | 13 | 310 | 274 | **36** |  | 9 |
| Rorotan | 260 | 6 | 254 | 5 | **249** | 27 (11 %) | 1 |
| Kamal Muara | 285 | 34 | 251 | 0 | **251** | 6 (2 %) | 2 |
| Cakung Timur | 216 | 6 | 210 | 0 | **210** |  | 5 |
| Kapuk Muara | 215 | 14 | 201 | 0 | **201** |  | 26 |
| Ancol | 208 | 8 | 200 | 0 | **200** |  | 42 |
| Pegadungan | 188 | 2 | 186 | 0 | **186** | 1 (1 %) | 21 |
| Kelapa Gading Barat | 188 | 5 | 183 | 33 | **150** |  | 14 |
| Cilincing | 193 | 11 | 182 | 1 | **181** | 8 (4 %) | 3 |
| Marunda | 200 | 18 | 182 | 10 | **172** | 11 (6 %) |  |
| Pondok Pinang | 179 | 3 | 176 | 0 | **176** |  | 22 |
| Pluit | 195 | 26 | 169 | 0 | **169** | 1 (1 %) | 36 |
| Sukapura | 167 | 1 | 166 | 0 | **166** |  | 5 |
| Pulo Gebang | 169 | 4 | 165 | 5 | **160** |  | 16 |
| Jatinegara | 157 | 1 | 156 | 0 | **156** |  | 2 |
| Cilandak Barat | 151 | 0 | 151 | 0 | **151** |  | 6 |
| Pondok Kelapa | 150 | 2 | 148 | 0 | **148** |  | 8 |
| Cilangkap | 152 | 7 | 145 | 69 | **76** |  | 9 |
| Kalideres | 144 | 1 | 143 | 0 | **143** |  | 3 |
| Kamal | 142 | 0 | 142 | 0 | **142** |  | 4 |
| Cakung Barat | 141 | 2 | 139 | 12 | **127** |  | 2 |
| Semanan | 139 | 0 | 139 | 0 | **139** |  | 4 |
| Tegal Alur | 142 | 3 | 139 | 0 | **139** |  | 2 |
| Pegangsaan Dua | 138 | 1 | 137 | 0 | **137** |  | 9 |
| Sunter Agung | 138 | 4 | 134 | 0 | **134** |  | 7 |
| Duri Kosambi | 138 | 5 | 133 | 0 | **133** |  | 3 |
| Jagakarsa | 133 | 1 | 132 | 0 | **132** |  | 8 |
| Pondok Ranggon | 131 | 0 | 131 | 0 | **131** |  | 14 |
| Srengseng Sawah | 141 | 10 | 131 | 0 | **131** |  | 36 |
| Kapuk | 131 | 1 | 130 | 0 | **130** |  | 1 |
| Sunter Jaya | 132 | 8 | 124 | 0 | **124** |  | 10 |
| Cibubur | 124 | 2 | 122 | 0 | **122** |  | 14 |
| Srengseng | 118 | 0 | 118 | 0 | **118** |  | 8 |
| Duren Sawit | 119 | 2 | 117 | 0 | **117** |  | 7 |
| Ragunan | 120 | 3 | 117 | 0 | **117** |  | 10 |
| Joglo | 116 | 0 | 116 | 0 | **116** |  | 9 |
| Penggilingan | 117 | 1 | 116 | 0 | **116** |  | 4 |
| Kembangan Selatan | 115 | 0 | 115 | 0 | **115** |  | 2 |
| Rawa Terate | 115 | 0 | 115 | 0 | **115** |  | 4 |
| Semper Timur | 117 | 2 | 115 | 3 | **112** |  | 5 |
| Bintaro | 114 | 1 | 113 | 0 | **113** |  | 8 |
| Cengkareng Timur | 110 | 2 | 108 | 0 | **108** |  | 8 |
| Penjaringan | 110 | 3 | 107 | 0 | **107** |  | 15 |
| Cengkareng Barat | 105 | 0 | 105 | 0 | **105** |  | 5 |
| Lebak Bulus | 105 | 0 | 105 | 0 | **105** |  | 11 |
| Ujung Menteng | 112 | 7 | 105 | 0 | **105** |  | 4 |
| Cipedak | 104 | 2 | 102 | 0 | **102** | 4 (4 %) | 21 |
| Kembangan Utara | 108 | 6 | 102 | 0 | **102** |  | 8 |
| Tanjung Priok | 102 | 0 | 102 | 1 | **101** |  |  |
| Meruya Utara | 101 | 0 | 101 | 0 | **101** |  | 14 |
| Cilandak Timur | 98 | 0 | 98 | 19 | **79** |  | 12 |
| Kebon Jeruk | 97 | 0 | 97 | 0 | **97** |  | 5 |
| Ciracas | 97 | 1 | 96 | 0 | **96** |  | 2 |
| Lubang Buaya | 95 | 0 | 95 | 0 | **95** |  | 5 |
| Ciganjur | 94 | 0 | 94 | 0 | **94** |  | 39 |
| Pondok Bambu | 103 | 9 | 94 | 0 | **94** |  | 8 |
| Duri Kepa | 92 | 1 | 91 | 0 | **91** |  | 12 |
| Kayu Putih | 94 | 4 | 90 | 0 | **90** |  | 3 |
| Pondok Labu | 90 | 1 | 89 | 0 | **89** | 1 (1 %) | 9 |
| Tanjung Barat | 89 | 0 | 89 | 0 | **89** |  | 10 |
| Rawa Buaya | 94 | 7 | 87 | 0 | **87** |  | 9 |
| Kelapa Dua Wetan | 87 | 1 | 86 | 0 | **86** |  | 6 |
| Grogol Utara | 86 | 1 | 85 | 0 | **85** |  | 6 |
| Pejagalan | 96 | 12 | 84 | 0 | **84** |  | 2 |
| Bangka | 83 | 0 | 83 | 0 | **83** |  |  |
| Bambu Apus | 82 | 0 | 82 | 0 | **82** |  | 4 |
| Gelora | 82 | 1 | 81 | 0 | **81** |  | 32 |
| Kelapa Gading Timur | 81 | 0 | 81 | 0 | **81** |  | 8 |
| Lenteng Agung | 82 | 1 | 81 | 0 | **81** |  | 5 |
| Semper Barat | 82 | 1 | 81 | 3 | **78** |  | 3 |
| Pademangan Timur | 86 | 6 | 80 | 0 | **80** |  | 15 |
| Pekayon | 79 | 0 | 79 | 8 | **71** |  | 1 |
| Meruya Selatan | 78 | 0 | 78 | 0 | **78** |  |  |
| Kedaung Kali Angke | 79 | 2 | 77 | 0 | **77** |  | 2 |
| Kedoya Utara | 78 | 1 | 77 | 0 | **77** |  | 13 |
| Klender | 76 | 0 | 76 | 0 | **76** |  | 4 |
| Pejaten Barat | 76 | 0 | 76 | 0 | **76** |  | 2 |
| Pejaten Timur | 75 | 2 | 73 | 7 | **66** |  | 27 |
| Cipinang Muara | 71 | 0 | 71 | 0 | **71** |  | 5 |
| Grogol Selatan | 70 | 0 | 70 | 0 | **70** |  | 2 |
| Koja | 70 | 0 | 70 | 0 | **70** |  |  |
| Kebagusan | 69 | 0 | 69 | 0 | **69** |  | 4 |
| Petukangan Utara | 68 | 0 | 68 | 0 | **68** |  | 18 |
| Rawamangun | 69 | 1 | 68 | 0 | **68** |  | 3 |
| Papanggo | 76 | 9 | 67 | 0 | **67** |  | 6 |
| Sungai Bambu | 66 | 0 | 66 | 0 | **66** |  | 1 |
| Cijantung | 65 | 0 | 65 | 11 | **54** |  | 1 |
| Gedong | 66 | 1 | 65 | 6 | **59** |  | 6 |
| Kalibaru | 65 | 0 | 65 | 0 | **65** |  | 1 |
| Kalisari | 65 | 0 | 65 | 11 | **54** |  |  |
| Batu Ampar | 64 | 0 | 64 | 0 | **64** |  | 12 |
| Cipayung | 64 | 0 | 64 | 0 | **64** |  | 6 |
| Setu | 67 | 3 | 64 | 0 | **64** |  | 1 |
| Cipete Selatan | 62 | 0 | 62 | 0 | **62** |  | 3 |
| Cipinang Melayu | 64 | 2 | 62 | 0 | **62** |  |  |
| Tugu Utara | 62 | 0 | 62 | 0 | **62** |  | 1 |
| Gambir | 62 | 1 | 61 | 0 | **61** |  | 53 |
| Kedoya Selatan | 60 | 0 | 60 | 0 | **60** |  | 12 |
| Menteng | 62 | 2 | 60 | 0 | **60** |  | 23 |
| Menteng Dalam | 60 | 0 | 60 | 0 | **60** |  | 3 |
| Cempaka Putih Timur | 59 | 0 | 59 | 0 | **59** |  | 1 |
| Jati Padang | 59 | 0 | 59 | 0 | **59** |  | 2 |
| Kebon Pala | 59 | 0 | 59 | 0 | **59** |  |  |
| Rambutan | 59 | 1 | 58 | 0 | **58** |  | 3 |
| Kebayoran Lama Utara | 56 | 0 | 56 | 0 | **56** |  | 8 |
| Jati | 56 | 1 | 55 | 0 | **55** |  | 20 |
| Kalibata | 57 | 2 | 55 | 0 | **55** |  | 2 |
| Palmerah | 55 | 0 | 55 | 0 | **55** |  | 4 |
| Pondok Kopi | 56 | 1 | 55 | 0 | **55** |  | 3 |
| Wijaya Kusuma | 56 | 1 | 55 | 0 | **55** |  | 4 |
| Kemanggisan | 54 | 0 | 54 | 0 | **54** |  | 4 |
| Kuningan Timur | 54 | 0 | 54 | 0 | **54** |  | 4 |
| Petukangan Selatan | 55 | 1 | 54 | 0 | **54** |  | 92 |
| Pinang Ranti | 54 | 0 | 54 | 5 | **49** |  | 1 |
| Kebayoran Lama Selatan | 53 | 0 | 53 | 0 | **53** |  | 2 |
| Pasar Minggu | 53 | 0 | 53 | 0 | **53** |  | 10 |
| Pesanggrahan | 53 | 0 | 53 | 5 | **48** |  | 7 |
| Tengah | 53 | 0 | 53 | 0 | **53** |  | 1 |
| Duren Tiga | 52 | 0 | 52 | 0 | **52** |  |  |
| Susukan | 52 | 0 | 52 | 0 | **52** |  |  |
| Pela Mampang | 52 | 1 | 51 | 0 | **51** |  | 1 |
| Tugu Selatan | 50 | 0 | 50 | 0 | **50** |  |  |
| Ulujami | 51 | 2 | 49 | 0 | **49** |  |  |
| Baru | 48 | 0 | 48 | 23 | **25** |  |  |
| Munjul | 47 | 1 | 46 | 0 | **46** |  | 3 |
| Sukabumi Selatan | 46 | 0 | 46 | 0 | **46** |  | 2 |
| Ceger | 45 | 0 | 45 | 0 | **45** |  | 2 |
| Cipulir | 45 | 0 | 45 | 4 | **41** |  |  |
| Pasar Baru | 47 | 2 | 45 | 0 | **45** |  | 28 |
| Pisangan Timur | 45 | 0 | 45 | 0 | **45** |  | 2 |
| Taman Mini Indonesia Indah (TMII) | 48 | 3 | 45 | 0 | **45** |  | 11 |
| Tomang | 45 | 0 | 45 | 0 | **45** |  | 4 |
| Cililitan | 44 | 0 | 44 | 0 | **44** |  | 8 |
| Dukuh | 46 | 2 | 44 | 0 | **44** |  | 2 |
| Gunung Sahari Selatan | 44 | 0 | 44 | 0 | **44** |  | 4 |
| Karet Kuningan | 44 | 0 | 44 | 0 | **44** |  | 8 |
| Cawang | 45 | 2 | 43 | 4 | **39** |  | 8 |
| Cipete Utara | 43 | 0 | 43 | 0 | **43** |  | 1 |
| Pulo Gadung | 44 | 1 | 43 | 0 | **43** |  |  |
| Tebet Barat | 43 | 0 | 43 | 0 | **43** |  | 5 |
| Bendungan Hilir | 42 | 1 | 41 | 0 | **41** |  | 7 |
| Cipinang Cempedak | 41 | 0 | 41 | 0 | **41** |  | 3 |
| Gondangdia | 41 | 0 | 41 | 0 | **41** |  | 5 |
| Cipinang Besar Selatan | 43 | 3 | 40 | 0 | **40** |  | 1 |
| Kebon Bawang | 40 | 0 | 40 | 0 | **40** |  | 5 |
| Lagoa | 40 | 0 | 40 | 0 | **40** |  | 6 |
| Pulau Pari | 40 | 0 | 40 | 0 | **40** | 20 (50 %) |  |
| Rawa Badak Selatan | 42 | 2 | 40 | 0 | **40** |  |  |
| Gandaria Utara | 39 | 0 | 39 | 0 | **39** |  | 2 |
| Jelambar | 40 | 1 | 39 | 0 | **39** |  | 13 |
| Pademangan Barat | 39 | 0 | 39 | 0 | **39** |  | 3 |
| Pancoran | 39 | 0 | 39 | 0 | **39** |  | 3 |
| Rawajati | 39 | 0 | 39 | 0 | **39** |  | 12 |
| Bale Kambang | 39 | 1 | 38 | 0 | **38** |  | 29 |
| Cipinang | 38 | 0 | 38 | 0 | **38** |  | 1 |
| Gunung | 38 | 0 | 38 | 0 | **38** |  | 16 |
| Jelambar Baru | 37 | 0 | 37 | 0 | **37** |  | 5 |
| Karet Tengsin | 38 | 1 | 37 | 0 | **37** |  | 4 |
| Kramat Jati | 37 | 0 | 37 | 3 | **34** |  |  |
| Makasar | 37 | 0 | 37 | 0 | **37** |  | 1 |
| Senayan | 37 | 0 | 37 | 0 | **37** |  | 8 |
| Sukabumi Utara | 37 | 0 | 37 | 0 | **37** |  |  |
| Selong | 36 | 0 | 36 | 0 | **36** |  | 20 |
| Kelapa Dua | 35 | 0 | 35 | 0 | **35** |  | 1 |
| Mangga Dua Selatan | 36 | 1 | 35 | 0 | **35** |  | 7 |
| Tanjung Duren Selatan | 34 | 1 | 33 | 0 | **33** |  | 3 |
| Tanjung Duren Utara | 35 | 2 | 33 | 0 | **33** |  | 4 |
| Gandaria Selatan | 32 | 0 | 32 | 0 | **32** |  | 2 |
| Johar Baru | 32 | 0 | 32 | 0 | **32** |  | 3 |
| Kebon Baru | 34 | 2 | 32 | 0 | **32** |  | 4 |
| Melawai | 32 | 0 | 32 | 0 | **32** |  | 13 |
| Tebet Timur | 32 | 0 | 32 | 0 | **32** |  | 5 |
| Kebon Melati | 31 | 0 | 31 | 0 | **31** |  | 4 |
| Kramat Pela | 32 | 1 | 31 | 0 | **31** |  | 12 |
| Pulau Untung Jawa | 31 | 0 | 31 | 0 | **31** | 16 (52 %) | 2 |
| Cideng | 32 | 2 | 30 | 0 | **30** |  | 2 |
| Gunung Sahari Utara | 30 | 0 | 30 | 0 | **30** |  | 1 |
| Jatinegara Kaum | 32 | 2 | 30 | 0 | **30** |  | 1 |
| Rawasari | 30 | 0 | 30 | 0 | **30** |  | 2 |
| Sumur Batu | 30 | 0 | 30 | 0 | **30** |  | 4 |
| Bidara Cina | 32 | 3 | 29 | 0 | **29** |  | 1 |
| Cempaka Putih Barat | 29 | 0 | 29 | 0 | **29** |  | 1 |
| Malaka Sari | 30 | 1 | 29 | 0 | **29** |  | 6 |
| Manggarai | 30 | 1 | 29 | 0 | **29** |  | 4 |
| Petojo Selatan | 29 | 0 | 29 | 0 | **29** |  | 2 |
| Pulau Tidung | 33 | 4 | 29 | 0 | **29** | 4 (14 %) |  |
| Rawa Badak Utara | 30 | 1 | 29 | 0 | **29** |  | 1 |
| Utan Kayu Selatan | 29 | 0 | 29 | 0 | **29** |  |  |
| Cipinang Besar Utara | 28 | 0 | 28 | 3 | **25** |  | 4 |
| Malaka Jaya | 29 | 1 | 28 | 0 | **28** |  | 3 |
| Pulo | 28 | 0 | 28 | 0 | **28** |  | 8 |
| Menteng Atas | 28 | 1 | 27 | 0 | **27** |  | 3 |
| Utan Kayu Utara | 27 | 0 | 27 | 0 | **27** |  | 3 |
| Warakas | 27 | 0 | 27 | 0 | **27** |  | 1 |
| Grogol | 28 | 2 | 26 | 0 | **26** |  | 3 |
| Pinangsia | 27 | 1 | 26 | 0 | **26** |  | 2 |
| Tegal Parang | 26 | 0 | 26 | 0 | **26** |  | 1 |
| Bukit Duri | 26 | 1 | 25 | 0 | **25** |  | 1 |
| Cempaka Baru | 25 | 0 | 25 | 0 | **25** |  |  |
| Karet | 25 | 0 | 25 | 0 | **25** |  | 5 |
| Pegangsaan | 26 | 1 | 25 | 0 | **25** |  | 3 |
| Petojo Utara | 25 | 0 | 25 | 0 | **25** |  | 1 |
| Kuningan Barat | 24 | 0 | 24 | 0 | **24** |  | 3 |
| Slipi | 24 | 0 | 24 | 0 | **24** |  | 4 |
| Karet Semanggi | 23 | 0 | 23 | 0 | **23** |  | 4 |
| Pengadegan | 23 | 0 | 23 | 0 | **23** |  | 2 |
| Petamburan | 23 | 0 | 23 | 0 | **23** |  |  |
| Kebon Kelapa | 22 | 0 | 22 | 0 | **22** |  | 3 |
| Kebon Kosong | 22 | 0 | 22 | 0 | **22** |  | 3 |
| Kenari | 23 | 1 | 22 | 0 | **22** |  | 1 |
| Kramat | 21 | 0 | 21 | 0 | **21** |  |  |
| Rawa Bunga | 21 | 0 | 21 | 0 | **21** |  | 1 |
| Jati Pulo | 21 | 1 | 20 | 0 | **20** |  | 3 |
| Paseban | 20 | 0 | 20 | 0 | **20** |  | 3 |
| Petogogan | 20 | 0 | 20 | 0 | **20** |  | 8 |
| Kebon Kacang | 20 | 1 | 19 | 0 | **19** |  | 1 |
| Kebon Manggis | 19 | 0 | 19 | 7 | **12** |  | 2 |
| Mampang Prapatan | 19 | 0 | 19 | 0 | **19** |  |  |
| Pasar Manggis | 19 | 0 | 19 | 0 | **19** |  |  |
| Pekojan | 19 | 0 | 19 | 0 | **19** |  | 2 |
| Pisangan Baru | 19 | 0 | 19 | 0 | **19** |  |  |
| Senen | 19 | 0 | 19 | 0 | **19** |  | 6 |
| Taman Sari | 19 | 0 | 19 | 0 | **19** |  |  |
| Angke | 19 | 1 | 18 | 0 | **18** |  | 1 |
| Bali Mester | 18 | 0 | 18 | 0 | **18** |  | 4 |
| Cikini | 18 | 0 | 18 | 0 | **18** |  | 2 |
| Duri Pulo | 20 | 2 | 18 | 0 | **18** |  |  |
| Kampung Bali | 20 | 2 | 18 | 0 | **18** |  | 1 |
| Bungur | 17 | 0 | 17 | 0 | **17** |  | 1 |
| Guntur | 18 | 1 | 17 | 0 | **17** |  | 2 |
| Kebon Sirih | 17 | 0 | 17 | 0 | **17** |  | 4 |
| Kota Bambu Utara | 17 | 0 | 17 | 0 | **17** |  |  |
| Setiabudi | 17 | 0 | 17 | 0 | **17** |  | 1 |
| Tanah Sereal | 17 | 0 | 17 | 0 | **17** |  |  |
| Cikoko | 16 | 0 | 16 | 0 | **16** |  | 1 |
| Kemayoran | 16 | 0 | 16 | 0 | **16** |  |  |
| Maphar | 16 | 0 | 16 | 0 | **16** |  | 1 |
| Palmeriam | 16 | 0 | 16 | 0 | **16** |  |  |
| Rawa Barat | 16 | 0 | 16 | 0 | **16** |  | 7 |
| Serdang | 19 | 3 | 16 | 0 | **16** |  |  |
| Kartini | 14 | 0 | 14 | 0 | **14** |  | 1 |
| Kayu Manis | 14 | 0 | 14 | 0 | **14** |  |  |
| Kota Bambu Selatan | 14 | 0 | 14 | 0 | **14** |  |  |
| Krukut | 14 | 0 | 14 | 0 | **14** |  | 2 |
| Mangga Besar | 14 | 0 | 14 | 0 | **14** |  |  |
| Manggarai Selatan | 14 | 0 | 14 | 0 | **14** |  |  |
| Harapan Mulya | 13 | 0 | 13 | 0 | **13** |  | 1 |
| Jembatan Besi | 13 | 0 | 13 | 0 | **13** |  | 2 |
| Roa Malaka | 14 | 1 | 13 | 0 | **13** |  |  |
| Utan Panjang | 13 | 0 | 13 | 0 | **13** |  |  |
| Jembatan Lima | 12 | 0 | 12 | 0 | **12** |  |  |
| Kampung Melayu | 12 | 0 | 12 | 0 | **12** |  | 3 |
| Kwitang | 12 | 0 | 12 | 0 | **12** |  | 2 |
| Pulau Panggang | 14 | 2 | 12 | 0 | **12** | 1 (8 %) | 4 |
| Tanah Tinggi | 12 | 0 | 12 | 0 | **12** |  | 4 |
| Karang Anyar | 11 | 0 | 11 | 0 | **11** |  |  |
| Pulau Kelapa | 11 | 0 | 11 | 0 | **11** | 1 (9 %) | 1 |
| Duri Selatan | 10 | 0 | 10 | 0 | **10** |  |  |
| Krendang | 10 | 0 | 10 | 0 | **10** |  | 1 |
| Duri Utara | 9 | 0 | 9 | 0 | **9** |  |  |
| Glodok | 9 | 0 | 9 | 0 | **9** |  | 2 |
| Tangki | 9 | 0 | 9 | 0 | **9** |  |  |
| Galur | 9 | 1 | 8 | 0 | **8** |  | 3 |
| Keagungan | 8 | 0 | 8 | 0 | **8** |  |  |
| Tambora | 8 | 0 | 8 | 0 | **8** |  |  |
| Kampung Rawa | 8 | 1 | 7 | 0 | **7** |  |  |
| Kalianyar | 7 | 1 | 6 | 0 | **6** |  |  |
| Pulau Harapan | 4 | 1 | 3 | 0 | **3** |  |  |

## Parcs (1548)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Bumi Perkemahan Wiladatika | Pondok Ranggon › Jakarta Timur | 45 |
| Bois de Baru | Lenteng Agung › Jakarta Selatan | 20 |
| Taman Monas | Gambir › Jakarta Pusat | 17 |
| UI Park | Srengseng Sawah › Jakarta Selatan | 13 |
| Forêt de Srengseng Sawah (2) ⚠️ | Srengseng Sawah › Jakarta Selatan | 9 |
| Arboretum Pramuka ⚠️ | Pondok Ranggon › Jakarta Timur | 6 |
| Monas Selatan ⚠️ | Gambir › Jakarta Pusat | 4 |
| Lapangan Banteng ⚠️ | Pasar Baru › Jakarta Pusat | 3 |
| Agrowisata Cilangkap ⚠️ | Cilangkap › Jakarta Timur | 3 |
| RLS Pondok Ranggon ⚠️ | Cilangkap › Jakarta Timur | 3 |
| Monas Barat ⚠️ | Gambir › Jakarta Pusat | 2 |
| Monas Utara ⚠️ | Gambir › Jakarta Pusat | 2 |
| Parc de Jatinegara ⚠️ | Jatinegara › Jakarta Timur | 2 |
| Hutan Kota Srengseng ⚠️ | Srengseng › Jakarta Barat | 2 |
| Parc de Kapuk Muara (13) ⚠️ | Kapuk Muara › Jakarta Utara | 2 |
| Forêt de Pondok Kelapa ⚠️ | Pondok Kelapa › Jakarta Timur | 2 |
| Bois de Pademangan Timur ⚠️ | Pademangan Timur › Jakarta Utara | 2 |
| Forêt de Bale Kambang (6) ⚠️ | Bale Kambang › Jakarta Timur | 2 |
| Forêt de Bale Kambang (10) ⚠️ | Bale Kambang › Jakarta Timur | 2 |
| Taman Kota Gelora Bung Karno ⚠️ | Gelora › Jakarta Pusat | 2 |
| Bois de Gelora (10) ⚠️ | Gelora › Jakarta Pusat | 2 |
| Bois de Duri Kosambi ⚠️ | Duri Kosambi › Jakarta Barat | 2 |
| Bois de Lebak Bulus ⚠️ | Lebak Bulus › Jakarta Selatan | 2 |
| Bois de Jagakarsa (2) ⚠️ | Jagakarsa › Jakarta Selatan | 2 |
| Bois de Ciganjur (37) ⚠️ | Ciganjur › Jakarta Selatan | 2 |
| Bois de Pulau Untung Jawa (2) ⚠️ | Pulau Untung Jawa › Kepulauan Seribu | 2 |
| Forêt de Gambir (3) ⚠️ | Gambir › Jakarta Pusat | 2 |
| Parc de Duren Sawit (4) ⚠️ | Duren Sawit › Jakarta Timur | 2 |
| Bois de Setu (2) ⚠️ | Bambu Apus › Jakarta Timur | 2 |
| Bois de Ancol (22) ⚠️ | Ancol › Jakarta Utara | 2 |
| Hutan Kota Gelora Bung Karno ⚠️ | Gelora › Jakarta Pusat | 1 |
| Taman Suropati ⚠️ | Menteng › Jakarta Pusat | 1 |
| Taman Balitung ⚠️ | Selong › Jakarta Selatan | 1 |
| Taman Patra Kuningan ⚠️ | Kuningan Timur › Jakarta Selatan | 1 |
| Taman Proklamasi ⚠️ | Pegangsaan › Jakarta Pusat | 1 |
| Parc de Menteng ⚠️ | Menteng › Jakarta Pusat | 1 |
| Taman Sumenep ⚠️ | Menteng › Jakarta Pusat | 1 |
| Parc de Tomang (2) ⚠️ | Tomang › Jakarta Barat | 1 |
| Parc de Cideng ⚠️ | Cideng › Jakarta Pusat | 1 |
| Parc de Gunung (6) ⚠️ | Gunung › Jakarta Selatan | 1 |
| Parc de Grogol Selatan ⚠️ | Grogol Selatan › Jakarta Selatan | 1 |
| Parc de Grogol Utara ⚠️ | Grogol Utara › Jakarta Selatan | 1 |
| Parc de Pluit (5) ⚠️ | Pluit › Jakarta Utara | 1 |
| Parc de Cipinang ⚠️ | Cipinang › Jakarta Timur | 1 |
| Parc de Pulo Gebang ⚠️ | Pulo Gebang › Jakarta Timur | 1 |
| Parc de Pulo Gebang (2) ⚠️ | Pulo Gebang › Jakarta Timur | 1 |
| Parc de Penggilingan ⚠️ | Penggilingan › Jakarta Timur | 1 |
| Parc de Kebon Jeruk ⚠️ | Kebon Jeruk › Jakarta Barat | 1 |
| Parc de Kedoya Selatan (7) ⚠️ | Kedoya Selatan › Jakarta Barat | 1 |
| Parc de Srengseng ⚠️ | Srengseng › Jakarta Barat | 1 |
| Parc de Pancoran ⚠️ | Pancoran › Jakarta Selatan | 1 |
| Parc de Pancoran (2) ⚠️ | Pancoran › Jakarta Selatan | 1 |
| Taman Waduk Pluit ⚠️ | Pluit › Jakarta Utara | 1 |
| Parc de Sunter Agung (2) ⚠️ | Sunter Agung › Jakarta Utara | 1 |
| Parc de Kelapa Gading Timur (2) ⚠️ | Kelapa Gading Timur › Jakarta Utara | 1 |
| Taman Jogging 1 ⚠️ | Kelapa Gading Timur › Jakarta Utara | 1 |
| Taman BMW ⚠️ | Sunter Agung › Jakarta Utara | 1 |
| Jalur Hijau ⚠️ | Pasar Baru › Jakarta Pusat | 1 |
| Bois de Kebon Kacang ⚠️ | Kebon Kacang › Jakarta Pusat | 1 |
| Taman Cornelius Simanjuntak ⚠️ | Cipinang Cempedak › Jakarta Timur | 1 |
| Taman Interaktif ⚠️ | Cakung Barat › Jakarta Timur | 1 |
| Ruang Terbuka Hijau (2) ⚠️ | Pluit › Jakarta Utara | 1 |
| Taman Cattleya ⚠️ | Kemanggisan › Jakarta Barat | 1 |
| HUTAN KOTA KEMBANGAN ⚠️ | Kembangan Utara › Jakarta Barat | 1 |
| Taman Sampoerna Strategic Square ⚠️ | Karet Semanggi › Jakarta Selatan | 1 |
| Taman dan Hutan Kota Sangga Buana ⚠️ | Lebak Bulus › Jakarta Selatan | 1 |
| Taman Pemakaman (2) ⚠️ | Pejaten Barat › Jakarta Selatan | 1 |
| Taman Tanjung ⚠️ | Pasar Minggu › Jakarta Selatan | 1 |
| Taman Tabebuya ⚠️ | Ciganjur › Jakarta Selatan | 1 |
| Parc de Lubang Buaya ⚠️ | Lubang Buaya › Jakarta Timur | 1 |
| Bois de Ancol ⚠️ | Ancol › Jakarta Utara | 1 |
| Forêt de Bale Kambang ⚠️ | Bale Kambang › Jakarta Timur | 1 |
| Forêt de Pejaten Timur (5) ⚠️ | Pejaten Timur › Jakarta Selatan | 1 |
| Forêt de Pejaten Timur (10) ⚠️ | Pejaten Timur › Jakarta Selatan | 1 |
| Forêt de Pejaten Timur (18) ⚠️ | Pejaten Timur › Jakarta Selatan | 1 |
| Forêt de Bale Kambang (11) ⚠️ | Bale Kambang › Jakarta Timur | 1 |
| Forêt de Pejaten Timur (28) ⚠️ | Pejaten Timur › Jakarta Selatan | 1 |
| Forêt de Cililitan ⚠️ | Cililitan › Jakarta Timur | 1 |
| Forêt de Cililitan (4) ⚠️ | Cililitan › Jakarta Timur | 1 |
| Forêt de Cililitan (8) ⚠️ | Cililitan › Jakarta Timur | 1 |
| Taman NKRI ⚠️ | Pegangsaan Dua › Jakarta Utara | 1 |
| Parc de Pesanggrahan (2) ⚠️ | Pesanggrahan › Jakarta Selatan | 1 |
| Parc de Gambir (3) ⚠️ | Gambir › Jakarta Pusat | 1 |
| Parc de Kebayoran Lama Utara (2) ⚠️ | Kebayoran Lama Utara › Jakarta Selatan | 1 |
| Taman Puma ⚠️ | Kebayoran Lama Utara › Jakarta Selatan | 1 |
| Bois de Ancol (12) ⚠️ | Ancol › Jakarta Utara | 1 |
| Forêt de Bale Kambang (16) ⚠️ | Bale Kambang › Jakarta Timur | 1 |
| Forêt de Pejaten Timur (30) ⚠️ | Pejaten Timur › Jakarta Selatan | 1 |
| Forêt de Bale Kambang (19) ⚠️ | Bale Kambang › Jakarta Timur | 1 |
| Bois de Gelora (3) ⚠️ | Gelora › Jakarta Pusat | 1 |
| Bois de Gelora (4) ⚠️ | Gelora › Jakarta Pusat | 1 |
| Bois de Srengseng Sawah (5) ⚠️ | Srengseng Sawah › Jakarta Selatan | 1 |
| Bois de Srengseng Sawah (6) ⚠️ | Srengseng Sawah › Jakarta Selatan | 1 |
| Bois de Srengseng Sawah (8) ⚠️ | Srengseng Sawah › Jakarta Selatan | 1 |
| Bois de Gelora (9) ⚠️ | Gelora › Jakarta Pusat | 1 |
| Bois de Gelora (15) ⚠️ | Gelora › Jakarta Pusat | 1 |
| Bois de Gelora (16) ⚠️ | Gelora › Jakarta Pusat | 1 |
| RTH/RPTRA Kalijodo ⚠️ | Pejagalan › Jakarta Utara | 1 |
| Club House Jakarta Garden City ⚠️ | Cakung Timur › Jakarta Timur | 1 |
| Bois de Slipi ⚠️ | Slipi › Jakarta Barat | 1 |
| Parc de Taman Mini Indonesia Indah (TMII) (2) ⚠️ | Taman Mini Indonesia Indah (TMII) › Jakarta Timur | 1 |
| Taman Hutan Kota Penjaringan ⚠️ | Pejagalan › Jakarta Utara | 1 |
| Bois de Pesanggrahan ⚠️ | Pesanggrahan › Jakarta Selatan | 1 |
| Bois de Semanan ⚠️ | Semanan › Jakarta Barat | 1 |
| Bois de Semanan (2) ⚠️ | Semanan › Jakarta Barat | 1 |
| Forêt de Semanan ⚠️ | Semanan › Jakarta Barat | 1 |
| Taman Jayakarta ⚠️ | Jembatan Besi › Jakarta Barat | 1 |
| Klub Eksekutif Persada ⚠️ | Halim Perdana Kusuma › Jakarta Timur | 1 |
| Parc de Pluit (32) ⚠️ | Pluit › Jakarta Utara | 1 |
| Bois de Pondok Ranggon (2) ⚠️ | Pondok Ranggon › Jakarta Timur | 1 |
| Bois de Pondok Ranggon (3) ⚠️ | Pondok Ranggon › Jakarta Timur | 1 |
| Bois de Ciganjur (10) ⚠️ | Ciganjur › Jakarta Selatan | 1 |
| Bois de Ciganjur (23) ⚠️ | Ciganjur › Jakarta Selatan | 1 |
| Bois de Pesanggrahan (2) ⚠️ | Pesanggrahan › Jakarta Selatan | 1 |
| Bois de Lenteng Agung ⚠️ | Lenteng Agung › Jakarta Selatan | 1 |
| Bois de Ragunan ⚠️ | Ragunan › Jakarta Selatan | 1 |
| Bois de Kebagusan (3) ⚠️ | Kebagusan › Jakarta Selatan | 1 |
| Hutan Kota Pondok Labu ⚠️ | Pondok Labu › Jakarta Selatan | 1 |
| Parc de Lebak Bulus (4) ⚠️ | Lebak Bulus › Jakarta Selatan | 1 |
| WibisanaPark ⚠️ | Rawa Buaya › Jakarta Barat | 1 |
| Bois de Srengseng Sawah (32) ⚠️ | Srengseng Sawah › Jakarta Selatan | 1 |
| Parc de Lagoa (3) ⚠️ | Lagoa › Jakarta Utara | 1 |
| Taman Layang-Layang ⚠️ | Ciracas › Jakarta Timur | 1 |
| Bois de Ancol (13) ⚠️ | Ancol › Jakarta Utara | 1 |
| Taman Kiara Payung ⚠️ | Ciganjur › Jakarta Selatan | 1 |
| Bois de Jagakarsa (3) ⚠️ | Jagakarsa › Jakarta Selatan | 1 |
| Parc de Papanggo (2) ⚠️ | Papanggo › Jakarta Utara | 1 |
| Parc de Papanggo (3) ⚠️ | Papanggo › Jakarta Utara | 1 |
| Bois de Cipedak (12) ⚠️ | Cipedak › Jakarta Selatan | 1 |
| Bois de Jagakarsa (5) ⚠️ | Jagakarsa › Jakarta Selatan | 1 |
| Bois de Pesanggrahan (3) ⚠️ | Pesanggrahan › Jakarta Selatan | 1 |
| Bois de Pesanggrahan (5) ⚠️ | Pesanggrahan › Jakarta Selatan | 1 |
| Taman Malaka Selatan ⚠️ | Malaka Sari › Jakarta Timur | 1 |
| Intercon Park ⚠️ | Srengseng › Jakarta Barat | 1 |
| Taman Sungai Kendal ⚠️ | Rorotan › Jakarta Utara | 1 |
| PTIK Park ⚠️ | Melawai › Jakarta Selatan | 1 |
| Delman Elok Park ⚠️ | Kebayoran Lama Utara › Jakarta Selatan | 1 |
| Bois de Pondok Ranggon (4) ⚠️ | Pondok Ranggon › Jakarta Timur | 1 |
| Taman Casuarina ⚠️ | Cipedak › Jakarta Selatan | 1 |
| Parc de Pademangan Barat ⚠️ | Pademangan Barat › Jakarta Utara | 1 |
| Bois de Gelora (21) ⚠️ | Gelora › Jakarta Pusat | 1 |
| Bois de Meruya Utara ⚠️ | Meruya Utara › Jakarta Barat | 1 |
| Perkampungan Budaya Betawi ⚠️ | Srengseng Sawah › Jakarta Selatan | 1 |
| Wibisana Park ⚠️ | Rawa Buaya › Jakarta Barat | 1 |
| Parc de Pondok Ranggon ⚠️ | Pondok Ranggon › Jakarta Timur | 1 |
| Kawasan Jakarta ⚠️ | Ancol › Jakarta Utara | 1 |
| Dunia Kartun ⚠️ | Ancol › Jakarta Utara | 1 |
| Kawasan Yunani ⚠️ | Ancol › Jakarta Utara | 1 |
| Kawasan Asia ⚠️ | Ancol › Jakarta Utara | 1 |
| Kawasan Indonesia ⚠️ | Ancol › Jakarta Utara | 1 |
| Kawasan Amerika ⚠️ | Ancol › Jakarta Utara | 1 |
| Parc de Cilangkap ⚠️ | Cilangkap › Jakarta Timur | 1 |
| Parc de Pegangsaan Dua ⚠️ | Pegangsaan Dua › Jakarta Utara | 1 |
| Bois de Kelapa Gading Barat ⚠️ | Kelapa Gading Barat › Jakarta Utara | 1 |
| Bois de Pancoran ⚠️ | Pancoran › Jakarta Selatan | 1 |
| Forêt de Gambir (6) ⚠️ | Gambir › Jakarta Pusat | 1 |
| Forêt de Gambir (7) ⚠️ | Gambir › Jakarta Pusat | 1 |
| Forêt de Gambir (13) ⚠️ | Gambir › Jakarta Pusat | 1 |
| Bois de Kelapa Gading Barat (2) ⚠️ | Kelapa Gading Barat › Jakarta Utara | 1 |
| Bois de Kelapa Gading Barat (3) ⚠️ | Kelapa Gading Barat › Jakarta Utara | 1 |
| Bois de Ancol (15) ⚠️ | Ancol › Jakarta Utara | 1 |
| Lapangan Basket ⚠️ | Cawang › Jakarta Timur | 1 |
| RLS Brigif ⚠️ | Cipedak › Jakarta Selatan | 1 |
| Parc de Grogol Utara (5) ⚠️ | Grogol Utara › Jakarta Selatan | 1 |
| Parc de Cilandak Barat (3) ⚠️ | Cilandak Barat › Jakarta Selatan | 1 |
| Parc de Rambutan ⚠️ | Rambutan › Jakarta Timur | 1 |
| Lapangan Voli Pemadam Brigief ⚠️ | Cipedak › Jakarta Selatan | 1 |
| Parc de Pondok Kopi (2) ⚠️ | Pondok Kopi › Jakarta Timur | 1 |
| Taman Bambu ⚠️ | Lubang Buaya › Jakarta Timur | 1 |
| Bois de Setu ⚠️ | Setu › Jakarta Timur | 1 |
| Forêt de Taman Mini Indonesia Indah (TMII) (2) ⚠️ | Taman Mini Indonesia Indah (TMII) › Jakarta Timur | 1 |
| Bois de Pademangan Timur (3) ⚠️ | Pademangan Timur › Jakarta Utara | 1 |
| Bois de Pademangan Timur (10) ⚠️ | Pademangan Timur › Jakarta Utara | 1 |
| Bois de Ancol (20) ⚠️ | Ancol › Jakarta Utara | 1 |
| Taman Ancol ⚠️ | Ancol › Jakarta Utara | 1 |
| Forest Park ⚠️ | Kedaung Kali Angke › Jakarta Barat | 1 |
| Parc de Cawang ⚠️ | Cawang › Jakarta Timur | 1 |
| Parc de Bambu Apus (2) ⚠️ | Bambu Apus › Jakarta Timur | 1 |
| Bois de Bambu Apus ⚠️ | Bambu Apus › Jakarta Timur | 1 |
| Taman Viaduk Jatinegara ⚠️ | Cipinang Besar Utara › Jakarta Timur | 1 |
| Lapangan Besar AUP kampus Jakarta ⚠️ | Pasar Minggu › Jakarta Selatan | 1 |
| Forêt de Pasar Baru (10) ⚠️ | Pasar Baru › Jakarta Pusat | 1 |
| Forêt de Pasar Baru (13) ⚠️ | Pasar Baru › Jakarta Pusat | 1 |
| Hutan Kota (Situ Rawa Donggal) ⚠️ | Cibubur › Jakarta Timur | 1 |
| Hutan Kota Kemayoran ⚠️ | Pademangan Timur › Jakarta Utara | 1 |
| Taman Kota Pondok Ranggon ⚠️ | Pondok Ranggon › Jakarta Timur | 1 |
| Bois de Guntur ⚠️ | Guntur › Jakarta Selatan | 1 |
| Bois de Karet ⚠️ | Karet › Jakarta Selatan | 1 |
| Bois de Karet (2) ⚠️ | Karet Kuningan › Jakarta Selatan | 1 |
| Bois de Menteng Atas ⚠️ | Menteng Atas › Jakarta Selatan | 1 |
| Bois de Ancol (23) ⚠️ | Ancol › Jakarta Utara | 1 |
| Parc de Pasar Baru (11) ⚠️ | Pasar Baru › Jakarta Pusat | 1 |

1 356 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 1544 parc(s) hors de la fenêtre 10–125 cellules (1544 trop petit(s), 0 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 828 |
| military | 346 |
| prison | 3 |
| **Total déclaré** | **1 177** |
| dont dans une zone de ce territoire | 532 |

Le jeu de données couvre plus large que le territoire — il est produit à une échelle supérieure. Seules les cellules tombant dans une zone d'ici pèsent sur un pourcentage.

### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Halim Perdana Kusuma | 274 |
| Cilangkap | 69 |
| Kelapa Gading Barat | 33 |
| Baru | 23 |
| Cilandak Timur | 19 |
| Cakung Barat | 12 |
| Kalisari | 11 |
| Cijantung | 11 |
| Marunda | 10 |
| Pekayon | 8 |
| Pejaten Timur | 7 |
| Kebon Manggis | 7 |
| Gedong | 6 |
| Pinang Ranti | 5 |
| Pesanggrahan | 5 |
| Pulo Gebang | 5 |
| Rorotan | 5 |
| Cawang | 4 |
| Cipulir | 4 |
| Kramat Jati | 3 |
| Cipinang Besar Utara | 3 |
| Semper Barat | 3 |
| Semper Timur | 3 |
| Cilincing | 1 |
| Tanjung Priok | 1 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
