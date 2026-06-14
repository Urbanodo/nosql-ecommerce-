# NoSQL E-Commerce Database Design 🛒

Conception d'une base de données NoSQL MongoDB pour une application de commerce électronique.

## Structure du projet

```
nosql-ecommerce/
├── schema-initial/          ← Conception initiale
│   ├── users.json           ← Collection utilisateurs
│   ├── products.json        ← Catalogue produits
│   └── orders.json          ← Commandes clients
├── schema-refactored/       ← Schéma remanié
│   ├── users.json           ← Avec sharding + stats agrégées
│   ├── products.json        ← Avec analytics pré-agrégés
│   ├── orders.json          ← Avec sharding + champs analytiques
│   └── analytics.json       ← Collection dédiée aux agrégats
└── rapport_reflexion.pdf    ← Rapport de réflexion
```

## Partie 1 — Schéma Initial

Modèle document MongoDB pour 3 entités principales :

| Collection | Rôle | Index clés |
|---|---|---|
| users | Profils utilisateurs | email (unique), phone |
| products | Catalogue avec recherche full-text | text (name+description), category, price |
| orders | Commandes avec historique statut | userId, orderNumber (unique), delivery.status |

## Partie 2 — Schéma Remanié

Adaptations pour haute disponibilité et requêtes analytiques :

| Stratégie | Application |
|---|---|
| Sharding | users (_id hashé), products (category), orders (userId hashé) |
| Réplication | Replica Set 3 nœuds sur toutes les collections |
| Dénormalisation | Sous-document analytics dans products et orders |
| Collection dédiée | analytics_daily pour les agrégats journaliers |

## Choix technologique

**MongoDB** a été choisi pour :
- Modèle document flexible adapté aux attributs variables des produits
- Support natif du sharding horizontal
- Index texte intégral pour la recherche de produits
- Replica Sets pour la haute disponibilité