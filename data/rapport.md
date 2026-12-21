# Rapport de calage

Archive : 60 jours (2026-10-21 → 2026-12-20). Mis à jour chaque semaine.

## Houle face aux bouées

Écart médian de la hauteur significative avec la mesure (+10 % : le modèle annonce 10 % de trop), et correction appliquée au modèle côtier (bornée entre ×0,7 et ×1,3, à partir de 100 mesures). Contrôle : erreur médiane sur la seconde moitié de l’archive, avant → après une correction calée sur la première.

| Bouée | Mesures | Modèle côtier Shom | Open-Meteo (MFWAM) | Correction | Erreur avant → après |
|---|---|---|---|---|---|
| Gascogne (large) | 0 | — | +2 % | aucune (trop peu de mesures) | — → — |
| Bilbao-Vizcaya | 1 | -4 % | -8 % | aucune (trop peu de mesures) | 4 % → 4 % |
| Cap Ferret | 434 | +10 % | +14 % | aucune (sans effet) | 10 % → 12 % |
| Anglet | 330 | +1 % | +7 % | aucune (sans effet) | 12 % → 14 % |
| Île d’Yeu Nord | 412 | +14 % | +40 % | ×0,88 | 14 % → 8 % |
| Les Pierres Noires | 425 | +17 % | +17 % | ×0,85 | 18 % → 10 % |
| Belle-Île | 420 | +12 % | +12 % | aucune (sans effet) | 11 % → 11 % |
| SEM-REV (Le Croisic) | 281 | +26 % | +40 % | ×0,79 | 26 % → 8 % |
| Saint-Jean-de-Luz | 409 | +9 % | +8 % | aucune (sans effet) | 13 % → 12 % |
| Noirmoutier | 377 | +27 % | +21 % | ×0,79 | 23 % → 11 % |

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
| La Govelle | SEM-REV (Le Croisic) | ×0,80 |
| Penthièvre | Belle-Île | ×1,00 |
| Port Blanc | Belle-Île | ×1,00 |
| La Torche | Les Pierres Noires | ×0,85 |
| Pors Carn | Les Pierres Noires | ×0,85 |

## Calage d’Open-Meteo, plage par plage

Coefficients hauteur / période. Contrôle sur la seconde moitié de l’archive, jamais utilisée pour caler : part des heures où la taille au bord est à ±0,2 m du modèle côtier, et écart type.

| Plage | Pas de 3 h | Coefficients | À ±0,2 m | Écart type |
|---|---|---|---|---|
| Hossegor Sud | 480 | 0,72 / 1,17 | 60 % | 0,55 m |
| La Gravière | 480 | 0,89 / 1,22 | 61 % | 0,84 m |
| La Piste | 480 | 0,71 / 1,22 | 65 % | 0,67 m |
| Les Bourdaines | 480 | 1,11 / 1,33 | 60 % | 0,98 m |
| Le Penon | 480 | 1,10 / 1,34 | 62 % | 0,93 m |
| Vieux-Boucau | 480 | 1,02 / 1,33 | 56 % | 0,99 m |
| Moliets | 480 | 1,06 / 1,32 | 58 % | 0,98 m |
| Les Cavaliers | 480 | 0,99 / 1,29 | 66 % | 0,85 m |
| Côte des Basques | 480 | 1,20 / 1,28 | 61 % | 0,88 m |
| Hendaye | 480 | 0,23 / 1,32 | 64 % | 0,31 m |
| Lacanau Centrale | 480 | 0,98 / 1,27 | 63 % | 0,58 m |
| Carcans-Plage | 480 | 0,98 / 1,27 | 64 % | 0,60 m |
| Montalivet | 480 | 1,02 / 1,27 | 63 % | 1,07 m |
| Vert Bois | 480 | 0,85 / 1,27 | 68 % | 0,61 m |
| La Côte Sauvage | 480 | 0,94 / 1,24 | 61 % | 1,01 m |
| La Sauzaie | 480 | 0,87 / 1,23 | 70 % | 0,61 m |
| Les Dunes | 480 | 0,93 / 1,25 | 69 % | 0,67 m |
| Les Conches | 480 | 0,83 / 1,29 | 63 % | 0,54 m |
| La Terrière | 480 | 0,76 / 1,24 | 70 % | 0,50 m |
| Sion-sur-l’Océan | 480 | 0,75 / 1,23 | 71 % | 0,40 m |
| Grande Plage | 480 | 0,63 / 1,27 | 69 % | 0,39 m |
| La Govelle | 480 | 1,05 / 1,23 | 67 % | 0,40 m |
| Penthièvre | 480 | 0,94 / 1,28 | 63 % | 0,48 m |
| Port Blanc | 480 | 0,83 / 1,27 | 68 % | 0,44 m |
| La Torche | 480 | 0,91 / 1,28 | 57 % | 0,74 m |
| Pors Carn | 480 | 0,78 / 1,28 | 53 % | 0,70 m |
