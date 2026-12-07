# Rapport de calage

Archive : 60 jours (2026-10-07 → 2026-12-06). Mis à jour chaque semaine.

## Houle face aux bouées

Écart médian de la hauteur significative avec la mesure (+10 % : le modèle annonce 10 % de trop), et correction appliquée au modèle côtier (bornée entre ×0,7 et ×1,3, à partir de 100 mesures). Contrôle : erreur médiane sur la seconde moitié de l’archive, avant → après une correction calée sur la première.

| Bouée | Mesures | Modèle côtier Shom | Open-Meteo (MFWAM) | Correction | Erreur avant → après |
|---|---|---|---|---|---|
| Gascogne (large) | 0 | — | +1 % | aucune (trop peu de mesures) | — → — |
| Bilbao-Vizcaya | 1 | -4 % | -7 % | aucune (trop peu de mesures) | 4 % → 4 % |
| Cap Ferret | 435 | +9 % | +12 % | aucune (sans effet) | 10 % → 10 % |
| Anglet | 272 | +0 % | +6 % | aucune (sans effet) | 14 % → 14 % |
| Île d’Yeu Nord | 409 | +14 % | +40 % | ×0,87 | 14 % → 8 % |
| Les Pierres Noires | 421 | +16 % | +17 % | ×0,86 | 17 % → 10 % |
| Belle-Île | 421 | +12 % | +13 % | ×0,90 | 12 % → 8 % |
| SEM-REV (Le Croisic) | 285 | +24 % | +40 % | ×0,81 | 25 % → 8 % |
| Saint-Jean-de-Luz | 410 | +4 % | +5 % | aucune (sans effet) | 14 % → 16 % |
| Noirmoutier | 408 | +29 % | +23 % | ×0,78 | 26 % → 9 % |

| Plage | Bouée de référence | Correction |
|---|---|---|
| Hossegor Sud | Anglet | ×1,00 |
| La Gravière | Anglet | ×1,00 |
| La Piste | Anglet | ×1,00 |
| Les Bourdaines | Anglet | ×1,00 |
| Le Penon | Anglet | ×1,00 |
| Vieux-Boucau | Anglet | ×1,00 |
| Moliets | Anglet | ×1,00 |
| Les Cavaliers | Saint-Jean-de-Luz | ×1,00 |
| Côte des Basques | Saint-Jean-de-Luz | ×1,00 |
| Hendaye | Saint-Jean-de-Luz | ×1,00 |
| Lacanau Centrale | Cap Ferret | ×1,00 |
| Carcans-Plage | Cap Ferret | ×1,00 |
| Montalivet | Cap Ferret | ×1,00 |
| Vert Bois | Cap Ferret | ×1,00 |
| La Côte Sauvage | Cap Ferret | ×1,00 |
| La Sauzaie | Île d’Yeu Nord | ×0,88 |
| Les Dunes | Île d’Yeu Nord | ×0,88 |
| Les Conches | Île d’Yeu Nord | ×0,88 |
| La Terrière | Île d’Yeu Nord | ×0,88 |
| Sion-sur-l’Océan | Île d’Yeu Nord | ×0,88 |
| Grande Plage | Île d’Yeu Nord | ×0,88 |
| La Govelle | SEM-REV (Le Croisic) | ×0,81 |
| Penthièvre | Belle-Île | ×0,90 |
| Port Blanc | Belle-Île | ×0,90 |
| La Torche | Les Pierres Noires | ×0,86 |
| Pors Carn | Les Pierres Noires | ×0,86 |

## Calage d’Open-Meteo, plage par plage

Coefficients hauteur / période. Contrôle sur la seconde moitié de l’archive, jamais utilisée pour caler : part des heures où la taille au bord est à ±0,2 m du modèle côtier, et écart type.

| Plage | Pas de 3 h | Coefficients | À ±0,2 m | Écart type |
|---|---|---|---|---|
| Hossegor Sud | 480 | 0,73 / 1,16 | 65 % | 0,32 m |
| La Gravière | 480 | 0,91 / 1,22 | 67 % | 0,53 m |
| La Piste | 480 | 0,72 / 1,21 | 70 % | 0,33 m |
| Les Bourdaines | 480 | 1,11 / 1,33 | 66 % | 0,63 m |
| Le Penon | 480 | 1,09 / 1,34 | 63 % | 0,58 m |
| Vieux-Boucau | 480 | 1,02 / 1,32 | 62 % | 0,68 m |
| Moliets | 480 | 1,05 / 1,30 | 67 % | 0,64 m |
| Les Cavaliers | 480 | 0,99 / 1,28 | 71 % | 0,47 m |
| Côte des Basques | 480 | 1,20 / 1,27 | 67 % | 0,44 m |
| Hendaye | 480 | 0,22 / 1,32 | 81 % | 0,20 m |
| Lacanau Centrale | 480 | 0,98 / 1,27 | 69 % | 0,51 m |
| Carcans-Plage | 480 | 0,98 / 1,27 | 74 % | 0,53 m |
| Montalivet | 480 | 1,03 / 1,27 | 71 % | 0,89 m |
| Vert Bois | 480 | 0,85 / 1,28 | 72 % | 0,78 m |
| La Côte Sauvage | 480 | 0,95 / 1,24 | 62 % | 0,80 m |
| La Sauzaie | 480 | 0,87 / 1,24 | 71 % | 0,69 m |
| Les Dunes | 480 | 0,93 / 1,25 | 70 % | 0,74 m |
| Les Conches | 480 | 0,84 / 1,28 | 62 % | 0,62 m |
| La Terrière | 480 | 0,78 / 1,24 | 66 % | 0,64 m |
| Sion-sur-l’Océan | 480 | 0,74 / 1,23 | 72 % | 0,36 m |
| Grande Plage | 480 | 0,63 / 1,27 | 71 % | 0,31 m |
| La Govelle | 480 | 1,05 / 1,24 | 69 % | 0,51 m |
| Penthièvre | 480 | 0,93 / 1,29 | 66 % | 0,56 m |
| Port Blanc | 480 | 0,82 / 1,27 | 65 % | 0,51 m |
| La Torche | 480 | 0,93 / 1,29 | 54 % | 0,98 m |
| Pors Carn | 480 | 0,79 / 1,29 | 51 % | 0,90 m |
