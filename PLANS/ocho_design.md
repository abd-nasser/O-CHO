# O'CHO — Dossier de conception visuelle et fonctionnelle

> **Document de design à conserver pour l'interface.**
>
> Ce document décrit l'identité visuelle, les écrans, les interactions et les règles UX
> attendues de la maquette O'CHO. Il ne définit pas la technologie d'implémentation.
> Pour toute décision technique ou architecturale, le document
> `plan_strat_gique_et_architecture_technique_o_cho.md` est la référence prioritaire.

---

## 1. Objet de l'application

**O'CHO Resto & Fast Food** est un écosystème web destiné à un restaurant de
Ouagadougou, au Burkina Faso. Il réunit :

- une vitrine client et une PWA ;
- un catalogue avec personnalisation des plats ;
- un panier et un tunnel de commande ;
- des paiements mobiles Orange Money, Moov Money, Wave et LigdiCash ;
- le suivi de livraison en temps réel ;
- un écran cuisine KDS ;
- un ERP et CRM pour le pilotage du restaurant ;
- les notifications push promotionnelles.

La langue de l'interface est le français. Les montants sont exprimés en FCFA.

---

## 2. Identité de marque

| Élément | Valeur |
| --- | --- |
| Nom | O'CHO |
| Affichage | `O'CHO.` avec le point en couleur accent |
| Baseline | « Resto & Fast Food » |
| Signature | « Le goût qui rassemble. » |
| Ville | Ouagadougou, Burkina Faso |
| Tone | Chaleureux, gourmand, direct |
| Micro-copies | Français naturel, sans jargon technique |
| Mention légale | « © 2026 O'CHO » |

---

## 3. Design system

### 3.1. Thèmes DaisyUI

L'application doit proposer un basculement dynamique Dark / Light pilote par
Alpine.js et persiste dans `localStorage` via l'attribut `data-theme`.

**Theme sombre par defaut : `ochodark`**

- `primary` : `#D32F2F`
- `secondary` : `#F9A825`
- `base-100` : `#0A0A0A`
- `neutral` : `#1A1A1A`
- `base-content` : `#F5F5F5`

**Theme clair : `ocholight`**

- `primary` : `#C62828`
- `secondary` : `#F9A825`
- `base-100` : `#FDFDFD`
- `neutral` : `#F5F5F5`
- `base-content` : `#1E1E1E`

### 3.2. Composants

Utiliser les classes DaisyUI : `btn-primary`, `card`, `badge`, `drawer`, `modal`,
`toast`, `input`, `select`, `alert` et `skeleton`.

Les composants doivent conserver une apparence chaleureuse, lisible et gourmande,
avec des surfaces contrastées, des boutons d'action rouges et des accents dores.

### 3.3. Typographie

- Police de corps : DM Sans.
- Police d'affichage : Barlow Condensed.
- Les titres utilisent le style condensé.
- Le formatage des prix utilise une présentation française des FCFA.

---

## 4. Architecture des écrans

### 4.1. Vitrine client

- Header avec logo, recherche globale, navigation, panier et bouton de thème.
- Splash screen au chargement, affiche environ 1800 ms.
- Hero de marque avec photographie de plat et appel à l'action.
- Catalogue filtrable par catégories.
- Fiche produit avec personnalisation :
  - sauces ;
  - suppléments ;
  - quantité ;
  - prix recalculé.
- Bannière promo configurée depuis l'ERP.
- Footer avec informations légales et coordonnées.

### 4.2. Panier et paiement

- Drawer ou panneau lateral pour le panier.
- Fusion des lignes identiques.
- Affichage du sous-total, des frais de livraison et du total.
- Choix du quartier de livraison.
- Coordonnees de livraison et numero de telephone.
- Choix du fournisseur mobile.
- Boutons avec etat de chargement et protection contre les doubles soumissions.
- Le panier utilise la session/DB côté Django selon l'état d'authentification.

### 4.3. Suivi client

- Etat vide avec lien vers le menu lorsqu'aucune commande n'est suivie.
- Timeline des statuts.
- Carte Leaflet.js avec position du livreur en temps réel.
- ETA actualisee selon le statut.
- Recapitulatif de la commande.
- Bouton d'appel du livreur avec feedback utilisateur.

### 4.4. Cuisine / KDS

- Vue optimisee pour l'ecran cuisine.
- Colonnes ou cartes par statut.
- Reception en temps reel des nouvelles commandes payees.
- Alertes sonores.
- Chronometre depuis la prise en charge.
- Boutons de changement de statut en un clic.
- Bordures ou badges adaptes a chaque statut.

### 4.5. ERP / CRM

- Tableau de bord analytique.
- Indicateurs : chiffre d'affaires, commandes, panier moyen et délai moyen.
- Graphiques des ventes et des produits les plus vendus.
- Gestion des stocks et alertes de seuil.
- Gestion des fiches techniques et deduction automatique des stocks.
- Liste et segmentation des clients.
- Creation et envoi de campagnes push.
- Depenses et suivi de rentabilité.

---

## 5. Catalogue de référence

Le catalogue visuel utilisé par la maquette peut servir de données de démonstration,
mais les produits, prix et disponibilites doivent finalement venir de la base Django.

| Produit | Prix | Catégorie |
| --- | ---: | --- |
| Le Signature O'CHO | 3500 FCFA | Burgers |
| Poulet braisé | 5500 FCFA | Grillades |
| Shawarma gourmand | 2500 FCFA | Tacos & Shawarma |
| Menu Big O'CHO | 5000 FCFA | Menus |
| Double Cheese | 4500 FCFA | Burgers |
| Frites dorées | 1500 FCFA | Menus |
| Bissap maison | 1000 FCFA | Boissons |
| Tacos poulet | 3000 FCFA | Tacos & Shawarma |

Les catégories visibles sont : Tout, Burgers, Grillades, Tacos & Shawarma, Boissons et Menus.

---

## 6. Comportements métier visibles

### 6.1. Panier

- Les extras et la sauce sont inclus dans le prix unitaire personnalise.
- Deux lignes identiques sont fusionnées.
- Une quantité ramenée à zéro supprime la ligne.
- Le recalcul du panier doit être serveur-side et reflété sans rechargement via HTMX.

### 6.2. Frais de livraison

| Quartier | Frais |
| --- | ---: |
| Ouaga 2000 | 1000 FCFA |
| Zone du Bois | 750 FCFA |
| Patte d'Oie | 500 FCFA |
| Karpala | 1250 FCFA |

### 6.3. Suppléments visuels

- Double cheddar : 500 FCFA.
- Viande supplémentaire : 1000 FCFA.
- Frites : 750 FCFA.

Les valeurs doivent être modelisées en base dans les groupes d'options Django.

### 6.4. Cycle de vie des commandes

`PENDING_PAYMENT -> CONFIRMED -> PREPARING -> READY -> ON_THE_WAY -> DELIVERED`

Une commande annulée passe à `CANCELLED`.

Le KDS doit permettre les changements autorisés selon le rôle. Les notifications temps
réel doivent être envoyées aux groupes correspondant à la cuisine, au client et au livreur.

---

## 7. Interactions et feedback

### 7.1. HTMX

Toute mutation utilise HTMX et ne doit jamais recharger la page complète.

- Les boutons déclencheurs incluent `hx-indicator`.
- Les actions critiques incluent `hx-disabled-elt="this"`.
- Les vues HTMX retournent uniquement des partials.
- Les actions POST, PUT et DELETE déclenchent un `HX-Trigger`.

### 7.2. Toasts

Un composant Alpine.js central dans `base.html` écoute les événements `showToast`.
Les toasts DaisyUI sont empiles en haut à droite avec une barre de progression.

Les types standard sont : `success`, `error`, `warning` et `info`.

### 7.3. États de chargement

- Utiliser une animation Lottie existante ou un loader SVG/CSS O'CHO.
- Désactiver les boutons critiques pendant la requête.
- Conserver une page ou un composant lisible lors d'une erreur réseau.

---

## 8. Temps réel

### 8.1. WebSockets Django Channels

- `kitchen_orders` : nouvelles commandes payees et mises à jour de préparation.
- `order_<reference>` : changements de statut visibles par le client.
- `tracking_<reference>` : coordonnées GPS visibles par le client.

Les données transitent avec Redis comme couche de diffusion ASGI.

### 8.2. Suivi GPS

- La PWA du livreur utilise `navigator.geolocation.watchPosition()`.
- Les coordonnées sont envoyées toutes les 5 secondes.
- Leaflet.js déplace le marqueur livreur sur la carte.
- Le suivi reste disponible sans rechargement de page.

---

## 9. PWA

- Manifest PWA natif avec nom complet et nom court.
- Icônes 192 et 512.
- Service worker pour les actifs statiques et le cache du catalogue.
- Catalogue/prix en stratégie `Network-First` avec fallback cache.
- Notifications push via `pywebpush`.
- Les paramètres VAPID restent dans les variables d'environnement.
- Les abonnements push sont stockés en base.

---

## 10. Responsive

### Bureau large

- Grille catalogue sur quatre colonnes.
- Header avec recherche complète.
- Tableaux ERP sur plusieurs colonnes.

### Tablette

- Grille catalogue sur trois colonnes.
- Gouttière réduite.
- Certaines informations secondaires peuvent être masquées.

### Mobile

- Header sur deux lignes avec recherche pleine largeur.
- Grille catalogue sur deux colonnes.
- KDS sur une colonne.
- ERP et suivi sur une colonne.
- Carte de suivi réduite.
- Navigation et actions adaptées au pouce.
- Respect de `prefers-reduced-motion: reduce`.

---

## 11. Assets visuels

Les assets de la maquette peuvent être repris pour le développement Django :

- logo O'CHO ;
- photographie hero ;
- photos des produits ;
- favicon ;
- icônes PWA 192 et 512 ;
- animations Lottie pour le splash et les loaders ;
- fichiers SVG utilisés pour les interfaces décoratives.

Les actifs doivent être servis par Django ou son stockage statique/configuré.

---

## 12. Contraintes d'implémentation

1. Utiliser Django 5.x, Django Templates, HTMX, Alpine.js, TailwindCSS et DaisyUI.
2. Utiliser Django Channels, Redis, PostgreSQL et `pywebpush`.
3. Séparer les pages complètes des partials HTMX.
4. Exposer les mutations via des endpoints protégés par CSRF.
5. Vérifier les signatures HMAC des webhooks de paiement.
6. Protéger les espaces cuisine, livreur et ERP par des rôles.
7. Ne jamais vendre ou afficher une fausse confirmation de paiement comme authentique.
8. Conserver toute la logique métier dans les modèles et services Django.
9. Mettre à jour les stocks uniquement après confirmation réelle de la commande.
10. Garder les textes de l'application en français.

---

## 13. Critères de validation visuelle

- Les thèmes sombre et clair restent identiques sur tous les écrans.
- Les composants DaisyUI sont lisibles sur mobile et bureau.
- Les actions affichent un loader et un toast.
- Le parcours menu → panier → paiement → suivi fonctionne sans rechargement complet.
- La cuisine reçoit les commandes payées en temps réel.
- Le livreur diffuse sa position et le client voit la position sur Leaflet.
- L'ERP actualise ses indicateurs après commande.
- La mise en page reste correcte à 1280 px et 390 px de large.
