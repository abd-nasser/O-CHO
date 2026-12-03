# Plan Stratégique & Architecture Technique — O'CHO Resto & Fast Food

> **Document de Référence pour Agents IA & Développement**
>
> **Contexte :** Application Web, PWA, Vitrine E-commerce, Tracking Livreur Temps Réel, ERP & CRM (Ouagadougou, Burkina Faso).
>
> **Stack Imposée :** Django 5.x, HTMX, Alpine.js, TailwindCSS, DaisyUI, Django Channels, Redis, PostgreSQL, `pywebpush`.

## 1. Vision & Objectifs Produit

**O'CHO Resto & Fast Food** est un écosystème unifié composé de quatre interfaces interconnectées au sein d'un monolithe modulaire Django :

1. **Vitrine Client & PWA :** Catalogue ultra-rapide, personnalisation des plats, panier hybride (Alpine.js + session/DB), paiement mobile (Orange Money, Moov Money, Wave, LigdiCash) et notifications push promotionnelles.
2. **Suivi de Livraison Temps Réel :** Carte interactive (Leaflet.js) affichant le déplacement GPS du livreur en direct via WebSockets (Django Channels).
3. **Écran Cuisine (KDS - Kitchen Display System) :** Réception instantanée des commandes payées avec alertes sonores et changement de statut en un clic.
4. **ERP & CRM Patron :** Tableau de bord analytique, gestion automatique des stocks par recettes, suivi de rentabilité, segmentation client et campagnes push ciblées.

## 2. Identité Visuelle & Design System (DaisyUI)

L'application supporte un basculement dynamique **Dark / Light** piloté par Alpine.js et `localStorage` via l'attribut `data-theme`.

### Palettes de Couleurs

* **Thème Sombre (`ochodark` — Défaut) :**
  * `primary`: `#D32F2F` (Rouge velours doux, boutons d'action, prix)
  * `secondary`: `#F9A825` (Jaune doré du logo, étoiles, badges)
  * `base-100`: `#0A0A0A` (Fond principal noir profond)
  * `neutral`: `#1A1A1A` (Surfaces, cartes produits, modales)
  * `base-content`: `#F5F5F5` (Texte principal blanc cassé)

* **Thème Clair (`ocholight`) :**
  * `primary`: `#C62828` (Rouge intense adapté au contraste jour)
  * `secondary`: `#F9A825` (Jaune doré)
  * `base-100`: `#FDFDFD` (Fond blanc crème)
  * `neutral`: `#F5F5F5` (Cartes gris doux)
  * `base-content`: `#1E1E1E` (Texte anthracite)

## 3. Règles d'Or Frontend & Interactions HTMX (STRICT)

**Toute génération de code par les agents IA DOIT impérativement respecter ces conventions UX/UI :**

### 3.1. Zéro rechargement & Feedback Visuel (`hx-indicator`)

* **Interdiction absolue** d'utiliser des soumissions de formulaires HTML classiques ou de laisser un bouton sans état de chargement.
* Chaque requête `hx-get`, `hx-post`, `hx-put` ou `hx-delete` **DOIT** inclure un attribut `hx-indicator` pointant vers un composant visuel (animation **Lottie** `.json` ou loader CSS/SVG personnalisé O'CHO).
* Pour les actions critiques (validation panier, paiement, changement statut cuisine), désactiver temporairement le bouton déclencheur via `hx-disabled-elt="this"` pour éviter les doubles soumissions.

### 3.2. Architecture des Partials (`partials/result.html`)

* Aucune vue déclenchée par HTMX ne doit renvoyer une page complète (`base.html`).
* Chaque vue HTMX retourne un fragment HTML ciblé situé dans `templates/<app>/partials/` (ex: `templates/orders/partials/cart_summary.html` ou un partial générique de retour d'état `templates/core/partials/result.html`).
* **Interdiction d'utiliser `django.contrib.messages` avec rechargement de page.**

### 3.3. Système de Toasts Dynamiques & En-têtes `HX-Trigger`

* **À chaque `hx-post` (ou mutation de données)**, la vue Django **DOIT** attacher un en-tête HTTP `HX-Trigger` dans la réponse `HttpResponse` pour orchestrer les réactions en chaîne côté client (Alpine.js + HTMX).
* **Standardisation du payload `HX-Trigger` :**

```python
import json
from django.http import HttpResponse
from django.shortcuts import render

def trigger_htmx_response(request, template_name, context=None, toast=None, events=None):
    """
    Helper obligatoire pour toutes les vues HTMX de mutation (POST/PUT/DELETE).
    - toast: dict {"type": "success"|"error"|"warning"|"info", "title": "...", "message": "..."}
    - events: dict d'événements personnalisés (ex: {"cartUpdated": True, "closeModal": True})
    """
    response = render(request, template_name, context or {})
    triggers = events.copy() if events else {}
    
    if toast:
        triggers["showToast"] = toast
        
    if triggers:
        response["HX-Trigger"] = json.dumps(triggers)
        
    return response
```

* **Réception côté Frontend (`base.html` avec Alpine.js) :**
  Un composant global Alpine.js écoute `window.addEventListener('showToast', ...)` pour empiler des notifications Toast animées (DaisyUI `toast toast-top toast-end`) avec barre de progression et icône adaptée, tandis que d'autres composants écoutent `cartUpdated`, `orderStatusChanged`, `closeModal`, etc.

## 4. Architecture Modulaire du Projet Django

```text
ocho_project/
├── docs/
│   ├── logs/                   # Journaux horodatés des agents : agissement_[nom_agent]_[YYYY-MM-DD_HH-MM].md
│   └── parcours.md             # Résumé global et chronologique de l'état d'avancement du projet
├── config/                     # settings (base, dev, prod), asgi.py (Channels), urls.py, celery.py
├── apps/
│   ├── core/                   # Splash screen, toggle dark/light, helpers HX-Trigger, partials/result.html
│   ├── accounts/               # Authentification sans friction (Téléphone + OTP), rôles (Client, Cuisinier, Livreur, Admin)
│   ├── menu/                   # Catégories, Produits, Options/Suppléments, Disponibilité temps réel
│   ├── orders/                 # Panier, Tunnel de commande, Statuts, Webhooks Paiement Mobile
│   ├── delivery/               # Zones de livraison (Ouaga), Livreurs, Tracking GPS temps réel
│   ├── kitchen/                # Interface KDS (Kitchen Display System) temps réel
│   ├── erp/                    # Ingrédients, Fiches techniques (Recettes), Déduction auto des stocks, Dépenses, KPIs
│   └── crm_marketing/          # Profils clients, Fidélité, Segmentation, Campagnes Push (pywebpush)
├── static/
│   ├── animations/             # Fichiers Lottie (.json) pour Splash Screen & hx-indicator
│   ├── js/
│   │   └── sw.js               # Service Worker PWA + gestionnaire Push Notifications
│   └── manifest.json           # Configuration PWA native
└── templates/
    ├── base.html               # Squelette global, Splash Screen, Conteneur Toasts Alpine.js
    └── core/partials/
        └── result.html         # Partial standardisé pour retours d'actions HTMX
```

## 5. Modélisation des Données (Schéma Directeur)

### 5.1. `menu` & `erp` (Liaison Vente $\leftrightarrow$ Stock)

* **`Category`** : `name`, `slug`, `icon`, `order`, `is_active`.
* **`Product`** : `category`, `name`, `description`, `price` (Decimal en FCFA), `image`, `prep_time_minutes`, `is_available`, `is_featured`.
* **`OptionGroup` & `Option`** : Ex: *Sauce* (Ketchup, Algérienne, Piment maison), *Supplément* (Fromage +500 FCFA, Double steak +1500 FCFA).
* **`Ingredient` (ERP)** : `name`, `unit` (`kg`, `g`, `L`, `unité`), `current_stock`, `alert_threshold`, `cost_per_unit`.
* **`RecipeItem` (ERP)** : `product` (FK), `ingredient` (FK), `quantity_required`. *Règle métier : Dès qu'une commande passe au statut `CONFIRMED`, un signal/service déduit automatiquement `quantity_required * item.quantity` du stock de chaque ingrédient.*

### 5.2. `orders` & `delivery`

* **`DeliveryZone`** : `name` (ex: *Ouaga 2000*, *Patte d'Oie*, *Zogona*, *Karpala*), `delivery_fee` (FCFA), `estimated_minutes`.
* **`Order`** : `reference` (ex: `OCHO-2026-0042`), `customer` (FK), `courier` (FK nullable), `zone` (FK), `delivery_address_details`, `gps_lat`, `gps_lng`, `status` (`PENDING_PAYMENT`, `CONFIRMED`, `PREPARING`, `READY`, `ON_THE_WAY`, `DELIVERED`, `CANCELLED`), `subtotal`, `delivery_fee`, `discount_amount`, `total_amount`, `created_at`.
* **`PaymentTransaction`** : `order` (OneToOne), `provider` (`ORANGE_MONEY`, `MOOV_MONEY`, `WAVE`, `LIGDICASH`), `transaction_ref`, `status` (`INITIATED`, `SUCCESS`, `FAILED`), `raw_webhook_payload`.

### 5.3. `crm_marketing`

* **`CustomerProfile`** : `user`, `phone_number`, `total_orders`, `total_spent`, `loyalty_points`, `last_order_at`, `segment` (propriété calculée : `NEW`, `VIP`, `REGULAR`, `AT_RISK`).
* **`PushSubscription`** : `user` (FK nullable pour visiteurs anonymes), `endpoint` (TextField unique), `p256dh`, `auth`, `user_agent`, `is_active`, `created_at`.
* **`PromoCampaign`** : `title`, `body`, `promo_code`, `target_segment`, `sent_count`, `sent_at`.

## 6. Flux Temps Réel (Django Channels) & PWA

### 6.1. Architecture WebSockets (ASGI + Redis)

Trois groupes Channels distincts :

1. **`kitchen_orders`** : Diffusé à l'écran cuisine dès qu'un webhook de paiement valide une commande. Déclenche un rafraîchissement HTMX (`hx-trigger="sse/ws"`) et un signal sonore.
2. **`order_<reference>`** : Écouté par le client sur sa page de suivi. Reçoit chaque changement de statut (`PREPARING` $\rightarrow$ `READY` $\rightarrow$ `ON_THE_WAY`) et met à jour l'interface sans rechargement.
3. **`tracking_<reference>`** : Canal haute fréquence. L'interface PWA du livreur envoie sa position GPS via `navigator.geolocation.watchPosition()` toutes les 5 secondes. Le consumer diffuse `(lat, lng, heading)` au client qui déplace le marqueur sur la carte **Leaflet.js**.

### 6.2. PWA & Notifications Push (`pywebpush`)

* **Stratégie Service Worker (`sw.js`) :**
  * *Assets statiques & Lottie :* `Cache-First` pour un démarrage instantané.
  * *Catalogue Menu & Prix :* `Network-First` avec fallback cache pour garantir des prix et disponibilités à jour.
  * *Événement `push` :* Affiche la notification native Android/iOS/Desktop avec le logo O'CHO, le titre de la promo et ouvre directement l'URL ciblée au clic (`notificationclick`).
* **Envoi asynchrone :** Les campagnes créées dans l'ERP déclenchent une tâche **Celery** qui parcourt les `PushSubscription` actives et envoie les payloads chiffrés via `pywebpush` (clés VAPID stockées dans `.env`).

## 7. Directives d'Exécution pour les Agents IA

Lorsqu'un agent IA est sollicité pour développer une fonctionnalité sur ce projet, il doit suivre cet ordre :

1. **Modèles & Logique Métier :** Créer les modèles propres, typés, avec méthodes de calcul encapsulées (ex: `order.calculate_totals()`, `erp.deduct_stock_for_order(order)`).
2. **Vues & Contrôleurs HTMX :** Séparer strictement les vues de pages complètes et les vues de partials HTMX. Utiliser systématiquement `trigger_htmx_response()` sur les `POST` avec `HX-Trigger`.
3. **Templates & Composants :** Utiliser les classes **DaisyUI** (`btn-primary`, `card`, `badge`, `drawer`, `modal`), intégrer les indicateurs Lottie/SVG (`hx-indicator`) et gérer les états locaux légers avec **Alpine.js**.
4. **Tests & Sécurité :** Protéger tous les formulaires avec `{% csrf_token %}` (ou header `X-CSRFToken` configuré globalement sur `<body>` pour HTMX), sécuriser les endpoints webhooks par vérification de signature HMAC, et vérifier les permissions par rôle sur `/kitchen/` et `/erp/`.

## 8. Gouvernance, Traçabilité & Rapports des Agents (OBLIGATOIRE)

À la fin de chaque session de travail ou avancée significative, **tout agent IA** intervenant sur le dépôt doit impérativement exécuter ces deux actions avant de clôturer sa tâche :

### 8.1. Journal d'Agissement Individuel (`docs/logs/agissement_[nom_agent]_[horodatage].md`)

Créer un fichier Markdown dédié dans `docs/logs/` respectant le format de nommage exact : `agissement_<nom_agent>_<YYYY-MM-DD_HH-MM>.md` (ex: `agissement_claude_2026-12-03_09-45.md`).
Ce rapport doit contenir :
* **Identité & Horodatage :** Nom de l'agent, date et heure exactes de début et de fin.
* **Objectif de la session :** Résumé de la tâche demandée.
* **Fichiers créés / modifiés / supprimés :** Liste exhaustive des chemins impactés.
* **Détails techniques & Décisions :** Explication des choix (modèles ajoutés, événements `HX-Trigger` créés, loaders Lottie/CSS intégrés, migrations générées).
* **Tests & Vérifications :** Commandes exécutées (`manage.py check`, `pytest`, etc.) et état de validation.
* **Points d'attention / Prochaines étapes :** Ce qu'il reste à faire ou les dépendances pour l'agent suivant.

### 8.2. Mise à Jour du Flux Global (`docs/parcours.md`)

Mettre à jour le fichier central `docs/parcours.md` (le créer s'il n'existe pas encore) afin de maintenir une vue synthétique et à jour de l'état global du projet :
* **État d'avancement par module :** Statut clair (`[ ] À faire`, `[~] En cours`, `[x] Terminé`) pour `core`, `accounts`, `menu`, `orders`, `delivery`, `kitchen`, `erp`, `crm_marketing`, `pwa`.
* **Journal chronologique des jalons :** Ajout d'une entrée concise datée pointant vers le fichier `agissement_...md` correspondant.
* **Carte des événements `HX-Trigger` & WebSockets actifs :** Liste à jour des événements HTMX et groupes Channels déjà câblés pour éviter les doublons ou conflits entre agents.