# Atlas Pacifica

**La météo, le climat et les cyclones du Pacifique sur une seule carte, centrée sur la Polynésie française.**

Site en ligne : [atlaspacifica.app](https://atlaspacifica.app)

> **In English:** Atlas Pacifica is an installable web app that maps weather, climate and cyclone data across the Pacific, centred on French Polynesia. It combines open data from ECMWF, NASA, NOAA and GDACS, and runs on Cloudflare Workers, D1 and R2 with a Python pipeline on GitHub Actions.

![Globe 3D : anomalies de température de surface de la mer](carousel/04-globe-anomalie-sst.jpg)

> Atlas Pacifica n'est ni une prévision officielle, ni un système d'alerte. Pour les vigilances en Polynésie française, consultez [meteo.pf](https://meteo.pf).

## Ce que l'application permet

- Suivre l'image satellite du Pacifique et les cyclones en cours.
- Explorer l'état d'El Niño et de La Niña (ENSO) et l'oscillation de Madden-Julian (MJO).
- Afficher les produits du modèle ECMWF : cisaillement, humidité, vorticité, pression, eau précipitable et vent.
- Analyser un point de la carte : pluie, température et vent.
- Passer de la carte au globe 3D, et installer l'application sur un téléphone.

## Architecture

| Partie | Rôle | Technologies |
|---|---|---|
| `site/` | Application installable, utilisable hors ligne | Leaflet, MapLibre, Chart.js |
| `worker.js` | API, limitation de débit et tâches planifiées | Cloudflare Workers |
| `migrations/` | Catalogue et traçabilité des données | Cloudflare D1 (SQL) |
| `pipeline/` | Récupération des données ECMWF toutes les 6 heures | Python, GitHub Actions |
| `auto-hebergement/` | Même application hors de Cloudflare | Node 22, Docker |
| `tests/` | Tests automatiques et contrôle quotidien du site | Node |

Les produits de modèles sont stockés dans Cloudflare R2, après vérification de leur empreinte SHA-256.

## Choix de conception

- **Traçable :** chaque valeur renvoie à sa source. Une donnée absente affiche un message, jamais une carte vide.
- **Frugal :** l'application s'appuie sur des offres gratuites et des données ouvertes.
- **Portable :** le même code tourne sur Cloudflare ou sur un serveur classique.

## Lancer les tests

```bash
node --test tests/*.test.mjs
```

Pour installer l'application sur votre propre serveur, suivez [le guide d'auto-hébergement](auto-hebergement/LISEZMOI.md).

## Sources des données

ECMWF Open Data (CC BY 4.0), NASA, NOAA, GDACS, Open-Meteo et Natural Earth. Chaque source garde sa propre licence.

## Autrice et licence

Conçu par **Heianui « Heya » Tapare**, AI Solutions Architect et fondatrice de [Hinova Digital](https://hinovadigitalcorp.com). Portfolio : [heyatapare.com](https://heyatapare.com).

Code sous licence [MIT](LICENSE).
