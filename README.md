# Chlayda Premium Barbershop — site web

Site statique (HTML / CSS / JS), sans dépendance ni outil de build.
Ouvrir `index.html` dans un navigateur, ou déposer le dossier sur n'importe quel hébergement (Netlify, GitHub Pages, OVH…).

## Structure
```
index.html      Accueil
service.html    Services & tarifs
galerie.html    Galerie + lightbox
contact.html    Coordonnées & horaires
css/style.css   Feuille de style unique
js/main.js      Menu mobile, animations, lightbox
assets/img/     Images optimisées
```

## À personnaliser
- **Numéro WhatsApp / message de réservation** : liens `wa.me` dans les pages (tous les boutons « Réserver » ouvrent WhatsApp directement).
- **Liens Instagram / Facebook** : actuellement la page d'accueil de chaque réseau. Remplacer par vos vrais profils.
- **Prix et services** : cartes dans `service.html`.
- **Couleurs** : variables en haut de `css/style.css` (`--gold`, `--bg`…).
