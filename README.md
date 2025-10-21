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

## Galeries en Carrousel

Les galeries utilisent un carrousel infini avec un défilement fluide. Voici comment les personnaliser :

### Structure HTML d'une Galerie
```html
<div class="gallery-container">
    <!-- Bouton gauche -->
    <button class="gallery-nav gallery-nav-left" onclick="scrollGallery('nom-galerie', -1)">
        <svg>...</svg>
    </button>
    
    <!-- Wrapper de la galerie -->
    <div class="gallery-wrapper" id="nom-galerie-gallery">
        <div class="gallery-track">
            <div class="gallery-item" data-index="1"></div>
            <div class="gallery-item" data-index="2"></div>
            <div class="gallery-item" data-index="3"></div>
            <div class="gallery-item" data-index="4"></div>
            <div class="gallery-item" data-index="5"></div>
            <div class="gallery-item" data-index="6"></div>
        </div>
    </div>
    
    <!-- Bouton droit -->
    <button class="gallery-nav gallery-nav-right" onclick="scrollGallery('nom-galerie', 1)">
        <svg>...</svg>
    </button>
</div>
```

### Ajouter des Images
Pour chaque `.gallery-item`, ajoutez l'image en CSS :
```css
.gallery-item {
    background-image: url('chemin/vers/image.jpg');
    background-size: cover;
    background-position: center;
}
```

### Fonctionnalités
- Affichage de 4 images à la fois
- Défilement image par image
- Navigation fluide et infinie
- Support du swipe sur mobile
- Retour automatique au début après la dernière image

### Personnalisation
Dans `style.css` :
- Modifier l'espacement : ajustez `gap` dans `.gallery-track`
- Changer la vitesse : modifiez `transition` dans `.gallery-track`
- Ajuster la taille des images : modifiez les dimensions dans `.gallery-item`

