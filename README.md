# Musee Apple 3D VR

Projet A-Frame realise pour le cours VR / AR.

## Objectif

Construire un musee Apple interactif avec:

- un guide central en 3D
- 4 appareils exposes
- une progression de visite `0 / 4`
- des panneaux simples et lisibles
- une ambiance sombre avec lumiere dirigee

## Point d'entree

- `index.html`

## Lancer le projet en local

1. Ouvrir un terminal dans ce dossier.
2. Demarrer un serveur local.

```powershell
py -m http.server 8000
```

3. Ouvrir ensuite:

```text
http://localhost:8000/index.html
```

## Controles

- cliquer sur chaque borne une seule fois
- observer la progression
- regarder le modele central Apple qui tourne

## Structure du projet

- `assets/models/` : modeles 3D utilises dans la scene finale
- `docs/` : references, notes de recherche et documents de travail, ignores par Git
- `scripts/` : scripts de travail et etat des telechargements, ignores par Git
- `archive/` : captures, essais et anciens fichiers de travail, ignores par Git
- `.env` : variables locales, jamais versionnees

## Notes techniques

- A-Frame `1.5.0`
- lumiere ajoutee manuellement
- modele Apple 3D rotatif au-dessus du titre
- assets gardes en local pour eviter les dependances externes cote navigateur

## Regles de proprete

- ne pas versionner `.env`
- ne pas versionner `archive/`
- garder le depot leger et lisible
- ne conserver que les assets utiles a la version finale
