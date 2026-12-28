# Rapport de calage

Archive : 60 jours (2026-10-28 → 2026-12-27). Mis à jour chaque semaine.

## Houle face aux bouées

Écart médian de la hauteur significative avec la mesure (+10 % : le modèle annonce 10 % de trop), et correction appliquée au modèle côtier (bornée entre ×0,7 et ×1,3, à partir de 100 mesures). Contrôle : erreur médiane sur la seconde moitié de l’archive, avant → après une correction calée sur la première.

| Bouée | Mesures | Modèle côtier Shom | Open-Meteo (MFWAM) | Correction | Erreur avant → après |
|---|---|---|---|---|---|
| Gascogne (large) | 0 | — | +2 % | aucune (trop peu de mesures) | — → — |
| Bilbao-Vizcaya | 1 | -4 % | -9 % | aucune (trop peu de mesures) | 4 % → 4 % |
| Cap Ferret | 469 | +10 % | +14 % | aucune (sans effet) | 12 % → 13 % |
| Anglet | 365 | +1 % | +7 % | aucune (sans effet) | 13 % → 14 % |
| Île d’Yeu Nord | 447 | +13 % | +40 % | ×0,88 | 13 % → 8 % |
| Les Pierres Noires | 462 | +17 % | +17 % | ×0,86 | 17 % → 12 % |
| Belle-Île | 455 | +11 % | +12 % | aucune (sans effet) | 11 % → 12 % |
| SEM-REV (Le Croisic) | 317 | +26 % | +40 % | ×0,80 | 28 % → 10 % |
| Saint-Jean-de-Luz | 444 | +8 % | +8 % | aucune (sans effet) | 12 % → 13 % |
| Noirmoutier | 412 | +26 % | +21 % | ×0,80 | 20 % → 12 % |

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
| Hossegor Sud | 480 | 0,72 / 1,16 | 52 % | 0,55 m |
| La Gravière | 480 | 0,89 / 1,22 | 62 % | 0,81 m |
| La Piste | 480 | 0,71 / 1,21 | 61 % | 0,71 m |
| Les Bourdaines | 480 | 1,12 / 1,32 | 60 % | 0,95 m |
| Le Penon | 480 | 1,12 / 1,33 | 60 % | 0,92 m |
| Vieux-Boucau | 480 | 1,03 / 1,33 | 55 % | 1,00 m |
| Moliets | 480 | 1,07 / 1,31 | 58 % | 0,98 m |
| Les Cavaliers | 480 | 0,99 / 1,28 | 62 % | 0,87 m |
| Côte des Basques | 480 | 1,21 / 1,28 | 56 % | 0,97 m |
| Hendaye | 480 | 0,24 / 1,32 | 64 % | 0,30 m |
| Lacanau Centrale | 480 | 0,99 / 1,27 | 58 % | 0,57 m |
| Carcans-Plage | 480 | 0,98 / 1,27 | 58 % | 0,58 m |
| Montalivet | 480 | 1,03 / 1,28 | 57 % | 1,00 m |
| Vert Bois | 480 | 0,86 / 1,28 | 65 % | 0,50 m |
| La Côte Sauvage | 480 | 0,94 / 1,24 | 59 % | 0,97 m |
| La Sauzaie | 480 | 0,87 / 1,24 | 71 % | 0,52 m |
| Les Dunes | 480 | 0,93 / 1,26 | 70 % | 0,56 m |
| Les Conches | 480 | 0,83 / 1,30 | 65 % | 0,48 m |
| La Terrière | 480 | 0,76 / 1,24 | 72 % | 0,41 m |
| Sion-sur-l’Océan | 480 | 0,75 / 1,24 | 67 % | 0,39 m |
| Grande Plage | 480 | 0,63 / 1,28 | 63 % | 0,41 m |
| La Govelle | 480 | 1,05 / 1,24 | 69 % | 0,34 m |
| Penthièvre | 480 | 0,94 / 1,30 | 63 % | 0,41 m |
| Port Blanc | 480 | 0,84 / 1,29 | 66 % | 0,38 m |
| La Torche | 480 | 0,92 / 1,29 | 57 % | 0,64 m |
| Pors Carn | 480 | 0,78 / 1,28 | 54 % | 0,63 m |
