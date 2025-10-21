# Portfolio Graphiste

Ce projet est une page de portfolio simple pour un·e graphiste/photographe.
Il sert de base esthétique et facile à personnaliser, avec des commentaires
pour aider les débutant·es.

## Contenu du dépôt
- `index.html` : structure HTML (navigation, hero, portfolio, contact, footer).
- `style.css` : styles visuels et règles responsive.
- `script.js` : interactions et animations JavaScript.

## Ouvrir le projet en local
1. Ouvrez un terminal dans le dossier du projet.
2. Lancez un serveur local (recommandé) :

```bash
python3 -m http.server 8000
```

3. Ouvrez votre navigateur à l'adresse : `http://localhost:8000`

Pourquoi utiliser un serveur local ? Certains navigateurs appliquent des
restrictions (CORS) sur les fichiers locaux (`file://`). Le serveur local
reproduit un environnement web réel.

## Personnalisation rapide
- Pour remplacer un placeholder par une image :

```html
<img src="photos/monimage.jpg" alt="Description" class="hero-image-box">
```

- Assurez-vous que le fichier `photos/monimage.jpg` existe et que le chemin est correct.
- Pour modifier les couleurs, éditez `style.css` (recherchez les codes hex comme `#d4a574`).


