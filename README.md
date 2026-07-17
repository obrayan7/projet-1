AFROVIBE — Plateforme de réservation d'événements africains

> Une expérience premium, mobile-first, pour découvrir et réserver les meilleurs événements africains : concerts, festivals, conférences, fashion week, sport et formations.

---
Sommaire
Présentation
Stack technique
Pages et fonctionnalités
Architecture du projet
Démarrage rapide
Design system
Données
Accessibilité & SEO
Crédits
---
Structure :
└── public/                 
    ├── index.html      
    ├── assets/
    ├    ├──app.js         
    ├    ├── style.css           
    ├── css/styles.css 
    ├── images/.....    
    ├── js/api.js              
    └── pages/                  
        ├── reservation.html
        ├── register.html
        ├── profile.html
        ├── my-tickets.html
        ├── login.html
        ├── explorer.html
        ├── details.html
        ├── dashboard-organizer.html
        ├── dashboard-admin.htm
        └── contact.html
---
Présentation
AFROVIBE est une plateforme de réservation d'événements africains conçue avec une approche mobile-first et une expérience
utilisateur premium. Elle s'inspire des standards d'Airbnb, Apple et Eventbrite, avec une identité visuelle ancrée dans la culture africaine contemporaine.
Le site propose une navigation fluide, des micro-interactions soignées, un système de favoris, un moteur de recherche/filtrage, et un
parcours de réservation en plusieurs étapes — le tout en HTML, CSS et JavaScript vanilla.
---
Stack technique
Couche	Technologie
Structure	HTML5 sémantique
Styles	CSS3 natif, variables CSS, flexbox/grid, media queries
Interactivité	JavaScript vanilla (ES6+)
Hébergement / routage	TanStack Start (wrapper de déploiement, redirection vers `/site/index.html`)
Assets	Images générées et optimisées pour le web
> **Note** : Le site applicatif lui-même est entièrement statique et ne dépend d'aucun framework frontend. TanStack Start est uniquement 
 utilisé pour servir et rediriger la racine vers la page d'accueil.
---
Pages et fonctionnalités
Pages disponibles
Page	Fichier	Description
Accueil	`public/index.html`	Hero immersif, événements en vedette, galerie, newsletter, compteurs animés
Explorer	`public/pages/explorer.html`	Moteur de recherche et filtres (ville, catégorie, prix, date)
Détails	`public/pages/details.html`	Fiche événement complète avec galerie, programme, avis, FAQ
Réservation	`public/pages/reservation.html`	Parcours multi-étapes : catégorie de billet, coordonnées, paiement démo, confirmation
Profil	`public/pages/profil.html`	Tableau de bord utilisateur : réservations, favoris, historique
Contact	`public/pages/contact.html`	Formulaire de contact validé avec carte stylisée
Fonctionnalités implémentées
Navigation responsive avec menu mobile et barre de navigation adaptative au scroll
Thème sombre/clair persistant via `localStorage`
Système de favoris stocké en local
Moteur de recherche & filtres dynamiques sur la page Explorer
Validation de formulaires personnalisée (newsletter, contact, réservation)
Notifications toast pour le feedback utilisateur
Animations au scroll (counters, reveals, parallax, ripple sur les boutons)
FAQ accordéon et tabs interactifs
Modales accessibles (ouverture/fermeture via clavier et clic externe)
Authentification : inscription, connexion, déconnexion, mot de passe oublié, modification du profil
Trois rôles : Administrateur, Organisateur, Participant
Gestion complète des événements : CRUD, publication/dépublication, approbation admin
Billets : numéro unique + QR Code généré à la volée + téléchargement
Dashboards : Organisateur (revenus, ventes) et Admin (statistiques globales)
Export CSV de la liste des participants par événement
Sécurité : mots de passe hashés (bcrypt), JWT, autorisation par rôles, validation des entrées
Design responsive Mobile-First — Palette : Mocha Mousse, Bleu Éthéré, Gris Clair de Lune — Typographies : Montserrat + Roboto
---
Architecture du projet
```
public/
  
  assets/
   app.js          # Moteur d'interactions (vanilla JS)
   style.css       # Design system et styles responsive
  index.html        # Page d'accueil
  explorer.html     # Page d'exploration / filtres
  details.html      # Fiche détail d'un événement
  reservation.html  # Parcours de réservation
  profil.html       # Profil utilisateur
  contact.html      # Page de contact
  images/             # Images des événements, hero, galerie, carte

---

## Démarrage rapide/Comment lancer ?

### Prérequis

- Un navigateur moderne (Chrome, Firefox, Safari, Edge)
- Un serveur local pour éviter les restrictions CORS (optionnel mais recommandé)


## Design system

### Direction visuelle : *Midnight Festival Mood*

- Fond sombre profond (`#0B0D10`)
- Accents chauds : orange, corail, sable doré
- Typographie display : **Bebas Neue**
- Typographie body : **Syne**
- Composants premium : cards avec effets de survol, boutons avec ripple, pills de recherche, timeline animée

### Tokens principaux (CSS variables)

```css
:root {
  --color-bg: #0B0D10;
  --color-surface: #14161B;
  --color-surface-elevated: #1C1F26;
  --color-primary: #FF6B35;
  --color-accent: #F7C948;
  --color-text: #F4F4F5;
  --color-text-muted: #A1A1AA;
}
```
---
Données
Les événements sont définis dans `public/assets/app.js` via le tableau `window.AFROVIBE_EVENTS`.
Chaque événement contient :
`id` : identifiant unique
`title` : titre de l'événement
`city` / `country` : localisation
`category` : catégorie (Concerts, Festivals, Conférences, Fashion Week, Sport, Formations)
`date` / `dateISO` : date affichée et date normalisée
`price` : prix numérique
`priceLabel` : libellé du prix
`image` : chemin vers l'image
Cette approche permet de simuler une API sans backend, tout en facilitant la migration vers une vraie source de données.
---
Accessibilité & SEO
HTML5 sémantique (`header`, `main`, `section`, `article`, `footer`, `nav`)
Attributs ARIA sur les boutons, formulaires et modales
Navigation clavier fonctionnelle (fermeture modale avec `Escape`, focus visibles)
Contraste et hiérarchie typographique optimisés
Méta-tags title/description par page
Images avec attributs `alt` descriptifs
Lazy loading sur les images non critiques
---
Crédits
Design & développement : AFROVIBE Team
Typographies : Google Fonts (Bebas Neue, Syne)
Images : générées pour le projet
---
Évolutions possibles
Intégration d'une API REST pour les événements en temps réel
Système d'authentification utilisateur
Paiement en ligne sécurisé
Gestion des billets numériques (QR code)
Application mobile PWA
---
© 2026 AFROVIBE. Tous droits réservés.
