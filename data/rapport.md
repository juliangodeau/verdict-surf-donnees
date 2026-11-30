# Rapport de calage

Archive : 60 jours (2026-10-01 → 2026-11-29). Mis à jour chaque semaine.

## Houle face aux bouées

Écart médian de la hauteur significative avec la mesure (+10 % : le modèle annonce 10 % de trop), et correction appliquée au modèle côtier (bornée entre ×0,7 et ×1,3, à partir de 100 mesures). Contrôle : erreur médiane sur la seconde moitié de l’archive, avant → après une correction calée sur la première.

| Bouée | Mesures | Modèle côtier Shom | Open-Meteo (MFWAM) | Correction | Erreur avant → après |
|---|---|---|---|---|---|
| Gascogne (large) | 0 | — | +1 % | aucune (trop peu de mesures) | — → — |
| Bilbao-Vizcaya | 1 | -4 % | -5 % | aucune (trop peu de mesures) | 4 % → 4 % |
| Cap Ferret | 441 | +10 % | +14 % | ×0,91 | 12 % → 10 % |
| Anglet | 230 | +4 % | +7 % | aucune (sans effet) | 14 % → 15 % |
| Île d’Yeu Nord | 415 | +16 % | +40 % | ×0,86 | 14 % → 8 % |
| Les Pierres Noires | 427 | +15 % | +18 % | ×0,87 | 20 % → 12 % |
| Belle-Île | 432 | +13 % | +15 % | ×0,89 | 14 % → 9 % |
| SEM-REV (Le Croisic) | 306 | +24 % | +42 % | ×0,81 | 24 % → 8 % |
| Saint-Jean-de-Luz | 419 | +3 % | +3 % | aucune (sans effet) | 15 % → 17 % |
| Noirmoutier | 415 | +32 % | +26 % | ×0,76 | 29 % → 8 % |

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
| Lacanau Centrale | Cap Ferret | ×0,91 |
| Carcans-Plage | Cap Ferret | ×0,91 |
| Montalivet | Cap Ferret | ×0,91 |
| Vert Bois | Cap Ferret | ×0,91 |
| La Côte Sauvage | Cap Ferret | ×0,91 |
| La Sauzaie | Île d’Yeu Nord | ×0,86 |
| Les Dunes | Île d’Yeu Nord | ×0,86 |
| Les Conches | Île d’Yeu Nord | ×0,86 |
| La Terrière | Île d’Yeu Nord | ×0,86 |
| Sion-sur-l’Océan | Île d’Yeu Nord | ×0,86 |
| Grande Plage | Île d’Yeu Nord | ×0,86 |
| La Govelle | SEM-REV (Le Croisic) | ×0,81 |
| Penthièvre | Belle-Île | ×0,89 |
| Port Blanc | Belle-Île | ×0,89 |
| La Torche | Les Pierres Noires | ×0,87 |
| Pors Carn | Les Pierres Noires | ×0,87 |

## Calage d’Open-Meteo, plage par plage

Coefficients hauteur / période. Contrôle sur la seconde moitié de l’archive, jamais utilisée pour caler : part des heures où la taille au bord est à ±0,2 m du modèle côtier, et écart type.

| Plage | Pas de 3 h | Coefficients | À ±0,2 m | Écart type |
|---|---|---|---|---|
| Hossegor Sud | 480 | 0,75 / 1,16 | 70 % | 0,32 m |
| La Gravière | 480 | 0,92 / 1,23 | 69 % | 0,53 m |
| La Piste | 480 | 0,72 / 1,21 | 73 % | 0,33 m |
| Les Bourdaines | 480 | 1,10 / 1,33 | 64 % | 0,61 m |
| Le Penon | 480 | 1,08 / 1,34 | 65 % | 0,57 m |
| Vieux-Boucau | 480 | 1,01 / 1,32 | 59 % | 0,63 m |
| Moliets | 480 | 1,05 / 1,30 | 67 % | 0,62 m |
| Les Cavaliers | 480 | 0,99 / 1,29 | 71 % | 0,46 m |
| Côte des Basques | 480 | 1,19 / 1,28 | 59 % | 0,43 m |
| Hendaye | 480 | 0,22 / 1,32 | 80 % | 0,19 m |
| Lacanau Centrale | 480 | 0,98 / 1,27 | 66 % | 0,50 m |
| Carcans-Plage | 480 | 0,98 / 1,27 | 72 % | 0,52 m |
| Montalivet | 480 | 1,03 / 1,27 | 73 % | 0,87 m |
| Vert Bois | 480 | 0,85 / 1,28 | 74 % | 0,76 m |
| La Côte Sauvage | 480 | 0,96 / 1,24 | 64 % | 0,79 m |
| La Sauzaie | 480 | 0,87 / 1,24 | 72 % | 0,67 m |
| Les Dunes | 480 | 0,93 / 1,26 | 74 % | 0,72 m |
| Les Conches | 480 | 0,84 / 1,29 | 69 % | 0,59 m |
| La Terrière | 480 | 0,79 / 1,25 | 70 % | 0,62 m |
| Sion-sur-l’Océan | 480 | 0,73 / 1,24 | 71 % | 0,35 m |
| Grande Plage | 480 | 0,62 / 1,26 | 74 % | 0,30 m |
| La Govelle | 480 | 1,03 / 1,25 | 73 % | 0,49 m |
| Penthièvre | 480 | 0,90 / 1,29 | 64 % | 0,52 m |
| Port Blanc | 480 | 0,80 / 1,28 | 70 % | 0,49 m |
| La Torche | 480 | 0,91 / 1,29 | 57 % | 0,94 m |
| Pors Carn | 480 | 0,79 / 1,29 | 52 % | 0,89 m |
