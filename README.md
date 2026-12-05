# Données hors ligne de Moto Alerte

Données publiques préparées chaque mois pour l'application Android **Moto Alerte**, région par
région (`tools/offline/regions.json` : les 13 régions métropolitaines, plus « Île-de-France + Oise ») :
aucune donnée personnelle, aucun code de l'application.

| Fichier | Contenu |
|---|---|
| `roads.bin` | Tronçons roulables d'OpenStreetMap : limitations (dans chaque sens), noms, numéros, péages, panneaux des bretelles, graphe d'itinéraire, interdictions de tourner, sorties d'autoroute, index spatial |
| `search.sqlite` | Communes, voies et numéros (Base Adresse Nationale, à défaut BANO) et lieux utiles d'OpenStreetMap, index plein texte |
| `map.pmtiles` | Fond de carte vectoriel (schéma OpenMapTiles, généré avec planetiler) |

L'appli lit l'index `https://github.com/promeneur95/moto-alerte-data/releases/download/data/regions.json`
puis le manifeste de chaque région (version, adresses, tailles et empreintes SHA-256 des fichiers).
`data/manifest.json` (Île-de-France + Oise) reste publié pour les versions 0.9 de l'appli.

Préparation : `.github/workflows/build-data.yml` (le 3 de chaque mois, ou à la demande).

## Licences

- © contributeurs OpenStreetMap — données sous licence ODbL (https://www.openstreetmap.org/copyright).
  `roads.bin`, `map.pmtiles` et la partie « lieux » de `search.sqlite` sont des bases dérivées ODbL.
- Base Adresse Nationale — Licence Ouverte / Open Licence (Etalab) ; BANO — ODbL.
- Fond de carte : schéma OpenMapTiles (CC-BY 4.0), © OpenMapTiles.
