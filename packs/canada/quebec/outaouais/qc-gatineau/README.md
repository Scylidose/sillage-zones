# Gatineau (Outaouais)

Pack `qc-gatineau` · version 1.1.0 · grille 200 m · Canada › Québec › Outaouais

> Généré par `scripts/build_pack_readme.py`. Ne pas éditer à la main : les nombres sont recalculés depuis les frontières du pack.

## Résumé

| | |
|---|---:|
| Cellules du territoire | 17 491 |
| dont restreintes (aéroport, militaire, prison) | 53 |
| dont sans chemin (aucune voie à moins de 60 m) | 2 604 |
| dont en forêt, sans chemin non plus | 2 873 |
| dont traversées par un cours d'eau, sans chemin non plus | 564 |
| Cellules retirées par le masque d'eau | 2 012 |
| Villes | 1 |
| Arrondissements et quartiers | 5 |
| Îles | 0 |
| Parcs | 334 |
| Repères pratiques | 1 371 |
| Lignes de transport en commun | 26 |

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
| Gatineau | 19 503 | 2 012 | 17 491 | 53 | **17 438** | 2 604 (15 %) | 334 |

## Arrondissements et quartiers (5)

| Zone | Ville | Brut | Eau | Sans eau | Restr. | Comptées | Sans chemin | Parcs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Gatineau | gatineau | 8 086 | 578 | 7 508 | 49 | **7 459** | 1 135 (15 %) | 133 |
| Aylmer | gatineau | 5 144 | 656 | 4 488 | 0 | **4 488** | 592 (13 %) | 87 |
| Masson-Angers | gatineau | 3 375 | 522 | 2 853 | 0 | **2 853** | 821 (29 %) | 18 |
| Hull | gatineau | 2 082 | 206 | 1 876 | 4 | **1 872** | 2 (0 %) | 71 |
| Buckingham | gatineau | 816 | 50 | 766 | 0 | **766** | 54 (7 %) | 25 |

## Parcs (334)

Cellules réellement offertes : dans le parc, hors eau et hors zone restreinte — ce que l'app énumère pour un défi. Le pack livre tous les parcs, la zone les affiche tous ; seuls ceux de 10 à 125 cellules peuvent servir de cible à un défi « parc ».

« Zone » est celle qui contient le plus de cellules du parc : un parc à cheval sur deux villes n'est rattaché qu'à une seule.

| Parc | Zone | Cellules |
|---|---|---:|
| Parc de la Gatineau ⚠️ | Gatineau › Hull | 710 |
| Parc de la Baie Mc-Laurin ⚠️ | Gatineau › Gatineau | 165 |
| Parc du Lac-Beauchamp ⚠️ | Gatineau › Gatineau | 130 |
| Réserve naturelle du Marais-Trépanier | Gatineau › Masson-Angers | 123 |
| Réserve naturelle de l'Île-Kettle | Gatineau › Gatineau | 86 |
| Parc de la Forêt-Boucher | Gatineau › Aylmer | 64 |
| Parc de la Baie | Gatineau › Gatineau | 49 |
| Parc du Lac-Leamy | Gatineau › Hull | 24 |
| Parc Riverain | Gatineau › Aylmer | 16 |
| Parc Jacques-Cartier | Gatineau › Hull | 12 |
| La ferme Moore ⚠️ | Gatineau › Hull | 9 |
| Parc des Cèdres ⚠️ | Gatineau › Aylmer | 8 |
| Parc Sanscartier ⚠️ | Gatineau › Gatineau | 5 |
| Parc Allen ⚠️ | Gatineau › Aylmer | 5 |
| Parc des Trembles ⚠️ | Gatineau › Hull | 5 |
| Parc de Cote-Ville ⚠️ | Gatineau › Gatineau | 5 |
| Domaine Fairview ⚠️ | Gatineau › Hull | 4 |
| Parc Ernest-Gaboury ⚠️ | Gatineau › Gatineau | 4 |
| Parc des Chars-de-Combat ⚠️ | Gatineau › Hull | 4 |
| Parc de Gatineau (15) ⚠️ | Gatineau › Gatineau | 4 |
| Parc La Vérendrye ⚠️ | Gatineau › Gatineau | 3 |
| Parc des Hautes-Plaines ⚠️ | Gatineau › Hull | 3 |
| Parc de l'Oiseau-Bleu ⚠️ | Gatineau › Gatineau | 3 |
| Parc Henri-Dunant ⚠️ | Gatineau › Gatineau | 3 |
| Parc Saint-Exupéry ⚠️ | Gatineau › Gatineau | 3 |
| Parc Aydelu ⚠️ | Gatineau › Aylmer | 3 |
| Parc Queen ⚠️ | Gatineau › Aylmer | 3 |
| Parc Gilbert-Garneau ⚠️ | Gatineau › Gatineau | 3 |
| Parc Laflèche ⚠️ | Gatineau › Gatineau | 2 |
| Parc Joseph-H.-Maloney ⚠️ | Gatineau › Gatineau | 2 |
| Parc de Lucerne-Nord ⚠️ | Gatineau › Aylmer | 2 |
| Parc Desjardins ⚠️ | Gatineau › Hull | 2 |
| Parc de la Reine-Élisabeth ⚠️ | Gatineau › Gatineau | 2 |
| Parc Jack-Eyamie ⚠️ | Gatineau › Masson-Angers | 2 |
| Parc Émile-Zola ⚠️ | Gatineau › Aylmer | 2 |
| Parc Robitaille ⚠️ | Gatineau › Buckingham | 2 |
| Parc des Jardins-Lavigne ⚠️ | Gatineau › Aylmer | 2 |
| Parc de Gatineau (7) ⚠️ | Gatineau › Aylmer | 2 |
| Parc Kenneth-Lloyd ⚠️ | Gatineau › Aylmer | 2 |
| Parc Moussette ⚠️ | Gatineau › Hull | 2 |
| Parc George-Étienne-Cartier ⚠️ | Gatineau › Gatineau | 2 |
| Parc Polyvalente Le Carrefour ⚠️ | Gatineau › Gatineau | 2 |
| Parc Tecumseh ⚠️ | Gatineau › Gatineau | 2 |
| Parc Jean-Gardy-Bienvenu ⚠️ | Gatineau › Gatineau | 2 |
| Parc Gilles-Maisonneuve ⚠️ | Gatineau › Masson-Angers | 2 |
| Moorside ⚠️ | Gatineau › Aylmer | 2 |
| Parc Louis-Roy ⚠️ | Gatineau › Aylmer | 2 |
| Parc du Renard ⚠️ | Gatineau › Aylmer | 2 |
| Parc Polyvalente de l'Érablière ⚠️ | Gatineau › Gatineau | 2 |
| Parc des Portageurs ⚠️ | Gatineau › Hull | 2 |
| Parc de la Ferme-Dalton ⚠️ | Gatineau › Gatineau | 2 |
| Parc Dupuis ⚠️ | Gatineau › Hull | 2 |
| Parc Eugène-Sauvageau ⚠️ | Gatineau › Hull | 1 |
| Parc de la Riviera ⚠️ | Gatineau › Gatineau | 1 |
| Parc des Draveurs ⚠️ | Gatineau › Gatineau | 1 |
| Parc Lemoyne ⚠️ | Gatineau › Gatineau | 1 |
| Parc Racicot ⚠️ | Gatineau › Gatineau | 1 |
| Parc Larocque ⚠️ | Gatineau › Hull | 1 |
| Parc de Saint-Malo ⚠️ | Gatineau › Aylmer | 1 |
| Parc du Côteau ⚠️ | Gatineau › Gatineau | 1 |
| Parc Pierre-Lafontaine ⚠️ | Gatineau › Gatineau | 1 |
| Parc Saint-René ⚠️ | Gatineau › Gatineau | 1 |
| Parc Louis-Philion ⚠️ | Gatineau › Gatineau | 1 |
| Parc de la Sablonnière ⚠️ | Gatineau › Gatineau | 1 |
| Parc des Spiritains ⚠️ | Gatineau › Gatineau | 1 |
| Parc Valpin ⚠️ | Gatineau › Masson-Angers | 1 |
| Parc Gérard-Marchand ⚠️ | Gatineau › Masson-Angers | 1 |
| Parc du Ruisseau ⚠️ | Gatineau › Masson-Angers | 1 |
| Parc du Champagne ⚠️ | Gatineau › Aylmer | 1 |
| Parc Belmont ⚠️ | Gatineau › Aylmer | 1 |
| Parc Front ⚠️ | Gatineau › Aylmer | 1 |
| Parc Claude-Rioux ⚠️ | Gatineau › Aylmer | 1 |
| Parc Bourgeau ⚠️ | Gatineau › Aylmer | 1 |
| Parc Alain-Labonté ⚠️ | Gatineau › Aylmer | 1 |
| Parc Broad ⚠️ | Gatineau › Aylmer | 1 |
| Parc des Petits-Seigneurs ⚠️ | Gatineau › Aylmer | 1 |
| Parc Lakeview ⚠️ | Gatineau › Aylmer | 1 |
| Parc du Sentier de l'Île ⚠️ | Gatineau › Hull | 1 |
| Parc des Deux-Ruisseaux ⚠️ | Gatineau › Aylmer | 1 |
| Parc Sainte-Bernadette ⚠️ | Gatineau › Hull | 1 |
| Parc Louise-Boudrias ⚠️ | Gatineau › Hull | 1 |
| Parc Bisson ⚠️ | Gatineau › Hull | 1 |
| Parc Chénier ⚠️ | Gatineau › Aylmer | 1 |
| Parc de la Francophonie ⚠️ | Gatineau › Hull | 1 |
| Parc Woods ⚠️ | Gatineau › Aylmer | 1 |
| Parc des Ormes ⚠️ | Gatineau › Hull | 1 |
| Parc Brébeuf ⚠️ | Gatineau › Hull | 1 |
| Parc des Jonquilles ⚠️ | Gatineau › Hull | 1 |
| Parc Melbourne ⚠️ | Gatineau › Gatineau | 1 |
| Parc de la Cité ⚠️ | Gatineau › Gatineau | 1 |
| Parc Nobert ⚠️ | Gatineau › Gatineau | 1 |
| Parc Pierre-Laporte ⚠️ | Gatineau › Gatineau | 1 |
| Parc Marcel-Gladu ⚠️ | Gatineau › Gatineau | 1 |
| Parc Thérèse-Morency ⚠️ | Gatineau › Gatineau | 1 |
| Parc du Saint-Cœur-de-Marie ⚠️ | Gatineau › Gatineau | 1 |
| Parc Hétu ⚠️ | Gatineau › Gatineau | 1 |
| Parc de Neuville ⚠️ | Gatineau › Masson-Angers | 1 |
| Parc Marengère ⚠️ | Gatineau › Gatineau | 1 |
| Parc Jean-De La Fontaine ⚠️ | Gatineau › Aylmer | 1 |
| Parc de Beauchampville ⚠️ | Gatineau › Buckingham | 1 |
| Parc Lanthier ⚠️ | Gatineau › Buckingham | 1 |
| Parc de Sainte-Maxime ⚠️ | Gatineau › Gatineau | 1 |
| Parc de Tellier ⚠️ | Gatineau › Gatineau | 1 |
| Parc du Languedoc ⚠️ | Gatineau › Aylmer | 1 |
| Parc Claude-Rioux (2) ⚠️ | Gatineau › Aylmer | 1 |
| Parc d'Andromède ⚠️ | Gatineau › Aylmer | 1 |
| Parc Gendron ⚠️ | Gatineau › Buckingham | 1 |
| Parc Jean-Louis-Morin ⚠️ | Gatineau › Aylmer | 1 |
| Parc du Marigot ⚠️ | Gatineau › Aylmer | 1 |
| Parc des Anciens-Combattants ⚠️ | Gatineau › Buckingham | 1 |
| Parc Sainte-Thérèse ⚠️ | Gatineau › Hull | 1 |
| Parc des Vieux-Moulins ⚠️ | Gatineau › Aylmer | 1 |
| Parc Irène ⚠️ | Gatineau › Gatineau | 1 |
| Parc d'Orsay ⚠️ | Gatineau › Aylmer | 1 |
| Parc de Brignoles ⚠️ | Gatineau › Gatineau | 1 |
| Parc Berthiaume ⚠️ | Gatineau › Gatineau | 1 |
| Parc Edgar-Degas ⚠️ | Gatineau › Gatineau | 1 |
| Parc Williams ⚠️ | Gatineau › Gatineau | 1 |
| Parc Robert-Stewart ⚠️ | Gatineau › Aylmer | 1 |
| Parc Paul-Pelletier ⚠️ | Gatineau › Aylmer | 1 |
| Parc de Ganymède ⚠️ | Gatineau › Aylmer | 1 |
| Parc Joseph ⚠️ | Gatineau › Buckingham | 1 |
| Parc D'Arcy-McGee–Symmes ⚠️ | Gatineau › Aylmer | 1 |
| Parc Marc-Gosselin ⚠️ | Gatineau › Masson-Angers | 1 |
| Parc Laurent-Groulx ⚠️ | Gatineau › Hull | 1 |
| Parc de l'Île ⚠️ | Gatineau › Hull | 1 |
| Parc R.-H.-Lalonde ⚠️ | Gatineau › Gatineau | 1 |
| Parc Achbar ⚠️ | Gatineau › Gatineau | 1 |
| Parc Schingh ⚠️ | Gatineau › Gatineau | 1 |
| Parc McAndrew ⚠️ | Gatineau › Buckingham | 1 |
| Parc de la Fabrique ⚠️ | Gatineau › Aylmer | 1 |
| Parc Maclaren ⚠️ | Gatineau › Buckingham | 1 |
| Parc Acres ⚠️ | Gatineau › Buckingham | 1 |
| Parc Périard ⚠️ | Gatineau › Buckingham | 1 |
| Parc Saint-Bernardin ⚠️ | Gatineau › Hull | 1 |
| Parc Prospérine ⚠️ | Gatineau › Aylmer | 1 |
| Parc de la Petite-Nation ⚠️ | Gatineau › Aylmer | 1 |
| Parc du Plateau ⚠️ | Gatineau › Hull | 1 |
| Parc des Vignobles ⚠️ | Gatineau › Gatineau | 1 |
| Parc de l'Oasis ⚠️ | Gatineau › Gatineau | 1 |
| Parc Raymond-Madore ⚠️ | Gatineau › Gatineau | 1 |
| Parc René-Lévesque ⚠️ | Gatineau › Gatineau | 1 |
| Parc Central ⚠️ | Gatineau › Aylmer | 1 |
| Parc Tesasini ⚠️ | Gatineau › Hull | 1 |
| Parc Fontaine ⚠️ | Gatineau › Hull | 1 |

189 parc(s) plus petits qu'une cellule ne sont pas listés : la carte les dessine, mais ils n'offrent aucune cellule.

⚠️ 327 parc(s) hors de la fenêtre 10–125 cellules (324 trop petit(s), 3 trop grand(s)) : affichés sur la carte, mais ils ne peuvent pas servir de cible à un défi.

## Zones restreintes

Cellules soustraites du dénominateur de leur zone : on ne peut pas demander à quelqu'un de marcher sur une piste d'atterrissage.

| Catégorie | Cellules déclarées |
|---|---:|
| airport | 49 |
| military | 4 |
| prison | 0 |
| **Total déclaré** | **53** |
| dont dans une zone de ce territoire | 53 |


### Zones concernées

| Zone | Cellules exclues |
|---|---:|
| Gatineau | 53 |
| Gatineau | 49 |
| Hull | 4 |

---

Données dérivées d'OpenStreetMap et de données ouvertes publiques, sous licence **ODbL**.
