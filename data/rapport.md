# Rapport de calage

Archive : 60 jours (2026-10-14 → 2026-12-13). Mis à jour chaque semaine.

## Houle face aux bouées

Écart médian de la hauteur significative avec la mesure (+10 % : le modèle annonce 10 % de trop), et correction appliquée au modèle côtier (bornée entre ×0,7 et ×1,3, à partir de 100 mesures). Contrôle : erreur médiane sur la seconde moitié de l’archive, avant → après une correction calée sur la première.

| Bouée | Mesures | Modèle côtier Shom | Open-Meteo (MFWAM) | Correction | Erreur avant → après |
|---|---|---|---|---|---|
| Gascogne (large) | 0 | — | +1 % | aucune (trop peu de mesures) | — → — |
| Bilbao-Vizcaya | 1 | -4 % | -8 % | aucune (trop peu de mesures) | 4 % → 4 % |
| Cap Ferret | 435 | +9 % | +14 % | aucune (sans effet) | 9 % → 10 % |
| Anglet | 328 | +2 % | +7 % | aucune (sans effet) | 13 % → 15 % |
| Île d’Yeu Nord | 409 | +14 % | +40 % | ×0,87 | 15 % → 9 % |
| Les Pierres Noires | 426 | +16 % | +17 % | ×0,86 | 17 % → 10 % |
| Belle-Île | 421 | +12 % | +13 % | ×0,89 | 12 % → 10 % |
| SEM-REV (Le Croisic) | 274 | +25 % | +42 % | ×0,80 | 25 % → 8 % |
| Saint-Jean-de-Luz | 410 | +6 % | +7 % | ×0,94 | 12 % → 11 % |
| Noirmoutier | 392 | +28 % | +22 % | ×0,78 | 25 % → 10 % |

| Plage | Bouée de référence | Correction |
|---|---|---|
| Hossegor Sud | Anglet | ×1,00 |
| La Gravière | Anglet | ×1,00 |
| La Piste | Anglet | ×1,00 |
| Les Bourdaines | Anglet | ×1,00 |
| Le Penon | Anglet | ×1,00 |
| Vieux-Boucau | Anglet | ×1,00 |
| Moliets | Anglet | ×1,00 |
| Les Cavaliers | Saint-Jean-de-Luz | ×0,94 |
| Côte des Basques | Saint-Jean-de-Luz | ×0,94 |
| Hendaye | Saint-Jean-de-Luz | ×0,94 |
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
| Penthièvre | Belle-Île | ×0,89 |
| Port Blanc | Belle-Île | ×0,89 |
| La Torche | Les Pierres Noires | ×0,86 |
| Pors Carn | Les Pierres Noires | ×0,86 |

## Calage d’Open-Meteo, plage par plage

Coefficients hauteur / période. Contrôle sur la seconde moitié de l’archive, jamais utilisée pour caler : part des heures où la taille au bord est à ±0,2 m du modèle côtier, et écart type.

| Plage | Pas de 3 h | Coefficients | À ±0,2 m | Écart type |
|---|---|---|---|---|
| Hossegor Sud | 480 | 0,73 / 1,16 | 62 % | 0,32 m |
| La Gravière | 480 | 0,91 / 1,21 | 63 % | 0,55 m |
| La Piste | 480 | 0,72 / 1,21 | 68 % | 0,34 m |
| Les Bourdaines | 480 | 1,12 / 1,32 | 60 % | 0,66 m |
| Le Penon | 480 | 1,11 / 1,33 | 61 % | 0,63 m |
| Vieux-Boucau | 480 | 1,04 / 1,32 | 59 % | 0,74 m |
| Moliets | 480 | 1,07 / 1,30 | 62 % | 0,68 m |
| Les Cavaliers | 480 | 1,01 / 1,27 | 64 % | 0,50 m |
| Côte des Basques | 480 | 1,22 / 1,27 | 59 % | 0,47 m |
| Hendaye | 480 | 0,26 / 1,32 | 61 % | 0,30 m |
| Lacanau Centrale | 480 | 1,00 / 1,27 | 64 % | 0,53 m |
| Carcans-Plage | 480 | 0,99 / 1,26 | 67 % | 0,55 m |
| Montalivet | 480 | 1,04 / 1,26 | 62 % | 0,92 m |
| Vert Bois | 480 | 0,86 / 1,27 | 67 % | 0,79 m |
| La Côte Sauvage | 480 | 0,96 / 1,24 | 60 % | 0,81 m |
| La Sauzaie | 480 | 0,88 / 1,23 | 68 % | 0,71 m |
| Les Dunes | 480 | 0,94 / 1,24 | 66 % | 0,78 m |
| Les Conches | 480 | 0,85 / 1,28 | 59 % | 0,64 m |
| La Terrière | 480 | 0,79 / 1,24 | 69 % | 0,61 m |
| Sion-sur-l’Océan | 480 | 0,75 / 1,23 | 70 % | 0,39 m |
| Grande Plage | 480 | 0,64 / 1,27 | 71 % | 0,33 m |
| La Govelle | 480 | 1,05 / 1,24 | 66 % | 0,51 m |
| Penthièvre | 480 | 0,94 / 1,29 | 60 % | 0,60 m |
| Port Blanc | 480 | 0,84 / 1,27 | 67 % | 0,54 m |
| La Torche | 480 | 0,94 / 1,28 | 56 % | 0,97 m |
| Pors Carn | 480 | 0,79 / 1,28 | 64 % | 0,86 m |
