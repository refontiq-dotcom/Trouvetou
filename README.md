# Trouvetou

**Trouvetou est une plateforme de découverte, de comparaison et de mise en relation multi-secteur.** Elle aide les utilisateurs à trouver des établissements, consulter leurs informations, comparer les offres et, lorsque le partenaire le permet, engager une demande de réservation.

Le produit associe un catalogue multi-secteur, la recherche de proximité, des espaces personnels et des intégrations serveur-à-serveur avec les logiciels métier de l'écosystème Refontiq.

<p align="center">
  <a href="https://trouvetou.refontiq.com/">Site officiel</a>
  ·
  <a href="https://github.com/refontiq-dotcom/Trouvetou">Dépôt GitHub</a>
  ·
  <a href="https://portfolio.refontiq.com">Portfolio Refontiq</a>
</p>

<p align="center">
  <a href="https://github.com/refontiq-dotcom/Trouvetou/actions/workflows/ci.yml"><img src="https://github.com/refontiq-dotcom/Trouvetou/actions/workflows/ci.yml/badge.svg?branch=main" alt="Trouvetou CI"></a>
  <img src="https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white" alt="Node.js 22">
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white" alt="Supabase et PostgreSQL">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
</p>

---

## Sommaire

- [Présentation](#présentation)
- [Les univers du catalogue](#les-univers-du-catalogue)
- [Fonctionnalités](#fonctionnalités)
- [Réservations et intégrations métier](#réservations-et-intégrations-métier)
- [API et architecture d'intégration](#api-et-architecture-dintégration)
- [Architecture technique](#architecture-technique)
- [Sécurité et protection des données](#sécurité-et-protection-des-données)
- [Qualité et tests](#qualité-et-tests)
- [Installation et démarrage](#installation-et-démarrage)
- [Configuration](#configuration)
- [Structure du dépôt](#structure-du-dépôt)
- [Documentation complémentaire](#documentation-complémentaire)
- [Éditeur](#éditeur)
- [Licence](#licence)

## Présentation

La vocation de Trouvetou est de simplifier la recherche de services et d'établissements en regroupant leurs annonces dans un catalogue commun. L'application propose une expérience adaptée aux écrans mobiles et aux ordinateurs, avec une navigation visuelle, des fiches détaillées et des outils de découverte.

Trouvetou ne se limite pas à afficher des données : il sert également de couche de découverte et d'orchestration entre les utilisateurs et les plateformes métier partenaires. Les données du catalogue sont synchronisées depuis les systèmes autorisés ; les opérations métier sensibles, comme la disponibilité et la création d'une demande de réservation, sont traitées par le service partenaire concerné.

### Objectifs du produit

- Centraliser la découverte de plusieurs types d'établissements.
- Faciliter la recherche par catégorie, localisation et critères pratiques.
- Aider l'utilisateur à consulter et comparer les offres.
- Permettre de conserver des favoris et de retrouver ses demandes depuis un compte.
- Connecter les logiciels métier partenaires sans exposer leurs bases de données.
- Fournir une base extensible pour de nouvelles intégrations.

## Les univers du catalogue

| Univers | Contenu présenté |
|---|---|
| Hôtels et résidences | Établissements d'hébergement, chambres, tarifs, équipements et informations de réservation |
| Écoles | Fiches d'établissements, niveaux et informations de disponibilité transmises par Schooly |
| Cliniques | Fiches et annonces d'établissements de santé |
| Restaurants | Fiches et annonces de restaurants |

Les informations affichées dépendent des données publiées par chaque établissement et des champs disponibles pour sa catégorie. La présence d'une annonce dans le catalogue ne constitue pas, à elle seule, une garantie de disponibilité.

## Fonctionnalités

### Découverte et recherche

- Catalogue d'annonces alimenté par les données publiées dans Trouvetou.
- Pages dédiées aux hôtels, écoles, cliniques et restaurants.
- Recherche textuelle depuis l'accueil et les portails.
- Détection de l'intention de recherche pour suggérer un univers plus pertinent lorsque la requête ne correspond pas à la catégorie consultée.
- Navigation par catégories et filtres.
- Affichage des informations essentielles : description, images, prix ou informations tarifaires disponibles, localisation, coordonnées et caractéristiques.
- Mise en avant d'annonces sponsorisées lorsque leur indicateur est activé.
- Chargement des annonces avec un cache serveur court pour limiter les lectures répétées.

### Localisation et proximité

- Demande de géolocalisation depuis le navigateur, avec possibilité de choisir une position.
- Conversion des coordonnées en libellé lisible via le service de géocodage inverse OpenStreetMap Nominatim.
- Calcul des distances entre coordonnées avec la formule de Haversine.
- Présentation de la proximité et formatage des distances en mètres ou kilomètres.
- Conservation locale de la position choisie pour les prochaines visites.

La géolocalisation dépend de l'autorisation accordée par l'utilisateur et de la disponibilité des coordonnées des annonces.

### Comparaison et partage

- Sélection d'annonces pour les comparer.
- Barre de comparaison accessible pendant la navigation.
- Actions de contact et de partage adaptées aux informations disponibles sur une annonce.
- Génération de liens WhatsApp lorsque l'établissement dispose d'un numéro exploitable.

### Fiches enrichies et médias

- Galerie d'images des annonces.
- Visionneuse panoramique 360° pour les annonces qui disposent de médias compatibles.
- Chargement différé de la visionneuse afin de ne pas charger son moteur graphique tant que l'utilisateur ne l'ouvre pas.
- Gestion des erreurs de chargement des panoramas et des médias indisponibles.

### Comptes et espace personnel

L'authentification repose sur Supabase Auth. Les parcours implémentés comprennent :

- Création de compte par e-mail et mot de passe.
- Connexion et déconnexion.
- Demande de réinitialisation du mot de passe.
- Définition d'un nouveau mot de passe après validation du lien.
- Conservation de la session et synchronisation de son état dans l'application.

Les favoris et l'historique des réservations sont associés au compte utilisateur et protégés par les règles d'accès de la base. Les fonctionnalités personnelles nécessitent une session active.

### Alertes e-mail

- Inscription à des alertes par adresse e-mail.
- Possibilité de cibler une catégorie et une ville.
- Envoi d'un e-mail de confirmation lorsque le transport e-mail est configuré.
- Traitement serveur des nouvelles annonces correspondant aux abonnements.
- Protection contre la répétition d'un même lot de notifications grâce à la date de dernière notification.
- Envoi transactionnel via Resend.

L'envoi effectif dépend de la configuration des secrets et du déclenchement planifié de la route interne de distribution.

### Application web progressive

- Manifeste PWA et enregistrement du service worker.
- Bannière d'installation.
- Métadonnées adaptées à l'affichage mobile.
- Navigation et mise en page adaptées aux écrans mobiles et desktop.

## Réservations et intégrations métier

Une caractéristique importante de Trouvetou est sa capacité à dialoguer avec les applications qui détiennent réellement les données et les règles métier des établissements.

**Principe d'architecture :** Trouvetou présente le catalogue et orchestre le parcours. Le logiciel partenaire reste responsable de ses données métier, de ses règles de capacité, de ses statuts et, le cas échéant, de la confirmation du paiement.

### Séjoura — hébergement

L'intégration avec [Séjoura](https://github.com/refontiq-dotcom/Sejoura) relie les annonces d'hébergement à la plateforme qui gère les établissements et leurs réservations.

Le parcours s'appuie sur des échanges serveur-à-serveur pour demander une disponibilité et transmettre une demande au système partenaire. Le catalogue public n'est pas utilisé comme source de disponibilité garantie : la vérification doit être effectuée par le système métier au moment de la demande.

### Schooly — établissements scolaires

L'intégration avec [Schooly](https://github.com/refontiq-dotcom/schooly) synchronise les informations publiques des établissements et de leurs niveaux vers le catalogue Trouvetou.

Le parcours de demande scolaire transmet la demande à Schooly. Selon les informations de capacité disponibles :
- lorsque la capacité est connue, une place peut être bloquée temporairement pendant 72 heures et une référence/QR code est renvoyé ;
- lorsque la capacité n'est pas connue, la demande reste à confirmer par l'établissement.

Ce parcours ne constitue pas une inscription scolaire définitive et ne déclenche pas de paiement en ligne. La famille termine les formalités auprès de l'établissement.

### Contrat partenaire commun

Les intégrations suivent un contrat serveur-à-serveur documenté dans [docs/partner-booking-contract.md](docs/partner-booking-contract.md).

Les principes essentiels sont :
- une clé de synchronisation distincte du secret de réservation ;
- un secret dédié à chaque partenaire ;
- une vérification de disponibilité côté système métier ;
- des demandes idempotentes afin d'éviter les doublons lors des nouvelles tentatives ;
- des statuts et erreurs normalisés ;
- aucune exposition des secrets dans le navigateur ou dans les données publiques du catalogue.

## API et architecture d'intégration

Les principales routes API présentes dans le code sont organisées par responsabilité.

| Route | Rôle |
|---|---|
| GET /api/catalog/categories | Récupération des catégories du catalogue |
| GET /api/catalog/listings | Consultation des annonces publiées avec les filtres pris en charge |
| POST /api/catalog/bookings | Traitement des opérations de réservation d'hébergement |
| POST /api/catalog/school-reservations | Transmission des demandes de réservation scolaire à Schooly |
| POST /api/v1/sync | Ingestion et synchronisation générique des annonces des partenaires |
| POST /api/v1/sync/schooly | Synchronisation dédiée des établissements et niveaux Schooly |
| POST /api/alerts | Création d'un abonnement aux alertes e-mail |
| POST /api/traffic | Enregistrement des métriques de fréquentation |

Des routes supplémentaires sont réservées aux opérations internes, notamment la distribution des alertes et les échanges avec le Control Center Refontiq. Elles ne constituent pas des endpoints publics destinés aux visiteurs.

### Synchronisation des annonces

L'API générique /api/v1/sync reçoit des lots d'annonces provenant d'un fournisseur autorisé. Les enregistrements sont rapprochés au moyen du fournisseur et de son identifiant externe, afin de mettre à jour une annonce existante plutôt que de créer systématiquement un doublon.

La synchronisation dédiée à Schooly traite les informations d'établissement et les niveaux scolaires au moyen de l'adaptateur correspondant.

### Métriques et Control Center

L'application dispose d'un compteur de fréquentation quotidien. Le serveur contrôle l'origine de la requête, applique une limitation de débit et détermine les visiteurs uniques à partir d'un cookie serveur. Lorsque le Control Center et son secret sont configurés, les métriques peuvent lui être transmises.

## Architecture technique

Trouvetou est une application web construite avec Next.js App Router, React et TypeScript. Les pages combinent des composants serveur pour récupérer les données du catalogue et des composants client pour les interactions, les filtres, la géolocalisation et les espaces personnels.

### Vue d'ensemble

    Visiteur / Utilisateur
            |
            v
    Application Trouvetou
    Next.js App Router + React
            |
            +---- Catalogue et recherche
            |
            +---- Authentification et espace personnel
            |
            +---- Routes API serveur
            |          |
            |          +---- Supabase / PostgreSQL
            |          |
            |          +---- API Séjoura
            |          |
            |          +---- API Schooly
            |          |
            |          +---- Resend (alertes e-mail)
            |          |
            |          +---- Control Center Refontiq
            |
            v
    Interface responsive / PWA

### Technologies principales

| Domaine | Technologies |
|---|---|
| Framework web | Next.js 16, App Router |
| Interface | React 19 |
| Langage | TypeScript 5 |
| Styles | Tailwind CSS 4 |
| Base de données et backend | Supabase, PostgreSQL |
| Authentification | Supabase Auth, @supabase/ssr |
| Animations | Framer Motion |
| Icônes | Lucide React |
| Carrousels | Swiper |
| Panoramas | Photo Sphere Viewer |
| E-mails | Resend |
| Tests | Vitest, Testing Library, jsdom |
| Qualité | ESLint 9, TypeScript |
| CI et déploiement | GitHub Actions, Vercel |

## Sécurité et protection des données

La sécurité est prise en compte dans les routes serveur et les échanges entre plateformes.

- **Séparation des accès Supabase :** les accès publics et les opérations serveur utilisant le client administrateur sont séparés.
- **Row Level Security :** les données personnelles telles que les favoris et les réservations sont rattachées à l'utilisateur authentifié et soumises aux politiques d'accès de la base.
- **Secrets côté serveur :** les clés de service, secrets de réservation et identifiants partenaires ne doivent jamais être exposés dans le code client ou les données du catalogue.
- **Clés partenaires :** les clés de synchronisation sont vérifiées à partir de leurs empreintes HMAC ; le pepper reste une configuration exclusivement serveur.
- **Comparaison sécurisée :** les secrets sensibles sont comparés en temps constant dans les contrôles concernés.
- **Idempotence :** les demandes de réservation réutilisent une clé stable pour limiter les créations en double lors des reprises.
- **Protection HTTP :** les routes concernées contrôlent l'origine, appliquent des limites de débit et refusent les méthodes non autorisées.
- **Opérations internes :** les routes de maintenance et de distribution sont protégées par des secrets serveur.

La sécurité effective d'un déploiement dépend également de la configuration des politiques Supabase, des secrets et des domaines autorisés dans chaque environnement.

## Qualité et tests

Le dépôt comprend des tests unitaires et de composants autour de plusieurs zones sensibles :

- validation des dates de réservation ;
- règles de protection des requêtes HTTP ;
- gestion des secrets partenaires ;
- contrats et analyse des médias panoramiques ;
- comportement des cartes d'annonces ;
- visionneuse 360°.

La GitHub Action **Trouvetou CI** s'exécute sur les Pull Requests et les mises à jour de main. Elle réalise les étapes suivantes :

1. installation reproductible des dépendances avec npm ci ;
2. analyse ESLint ;
3. vérification TypeScript sans émission de fichiers ;
4. exécution des tests Vitest ;
5. compilation de production Next.js.

## Installation et démarrage

### Prérequis

- Node.js 22 ;
- npm ;
- un projet Supabase configuré pour les fonctionnalités nécessitant la base de données et l'authentification.

### Récupérer le projet

    git clone https://github.com/refontiq-dotcom/Trouvetou.git
    cd Trouvetou
    npm ci

### Configurer l'environnement

Copier le fichier d'exemple :

    cp .env.example .env.local

Renseigner les variables correspondant à l'environnement utilisé. Les clés publiques Supabase peuvent être utilisées par le client selon leur rôle prévu ; les clés de service, secrets partenaires et secrets internes doivent rester exclusivement côté serveur.

### Lancer en développement

    npm run dev

L'application est disponible par défaut à l'adresse http://localhost:3000.

### Vérifier le projet

    npm run lint
    npx tsc --noEmit
    npm test
    npm run build

### Démarrer en production

Après une compilation réussie :

    npm start

## Configuration

Le fichier [.env.example](.env.example) fournit les principales variables de configuration utilisées par le projet, notamment :

| Variable | Utilisation |
|---|---|
| NEXT_PUBLIC_SUPABASE_URL | URL publique du projet Supabase |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Clé publique anon Supabase |
| TROUVETOU_SUPABASE_URL | URL Supabase utilisée côté serveur |
| TROUVETOU_SUPABASE_SERVICE_ROLE_KEY | Clé de service réservée au serveur |
| NEXT_PUBLIC_SITE_URL | URL publique de l'application |
| BOOKING_ALLOWED_ORIGINS | Origines additionnelles autorisées pour les opérations concernées |
| BOOKING_MANAGEMENT_SECRET | Secret serveur des opérations de gestion de réservation |
| SEJOURA_API_URL | URL de l'API Séjoura |
| TROUVETOU_BOOKING_SECRET_SCHOOLY | Secret serveur de réservation Schooly |
| TROUVETOU_BOOKING_SECRET_SEJOURA | Secret serveur de réservation Séjoura |
| TROUVETOU_BOOKING_SHARED_SECRET | Variable de compatibilité historique à migrer |
| CONTROL_CENTER_URL | URL du Control Center Refontiq |
| METRICS_PUSH_SECRET | Secret d'envoi des métriques au Control Center |

Certaines fonctions serveur nécessitent également des secrets spécifiques (par exemple pour la synchronisation des fournisseurs et l'envoi d'e-mails). Ils doivent être définis dans le gestionnaire de secrets de l'environnement de déploiement selon les routes activées. Ne jamais committer de valeur réelle dans le dépôt.

## Structure du dépôt

    .
    ├── .github/
    │   └── workflows/          # Pipeline CI GitHub Actions
    ├── docs/
    │   └── partner-booking-contract.md
    ├── public/                 # Images, icônes et ressources PWA
    ├── src/
    │   ├── app/                # Pages, layouts et routes API Next.js
    │   ├── components/         # Composants d'interface
    │   ├── contexts/           # États partagés : session, favoris, etc.
    │   └── lib/                # Services, accès aux données et utilitaires
    ├── tests/                  # Tests complémentaires
    ├── .env.example
    ├── package.json
    └── README.md

## Documentation complémentaire

- [Contrat d'intégration des réservations partenaires](docs/partner-booking-contract.md)
- [Exemple de configuration des variables d'environnement](.env.example)
- [Pipeline d'intégration continue](.github/workflows/ci.yml)

## Éditeur

**Trouvetou est un projet de l'écosystème Refontiq.**

- Site : [trouvetou.refontiq.com](https://trouvetou.refontiq.com/)
- Organisation : [github.com/refontiq-dotcom](https://github.com/refontiq-dotcom)
- Portfolio : [portfolio.refontiq.com](https://portfolio.refontiq.com)

## Licence

Copyright (c) 2026 Refontiq. Tous droits réservés.

Ce dépôt est public à des fins de présentation, de consultation et d'évaluation du travail réalisé. Toute copie, reproduction, modification, adaptation, redistribution, création d'œuvres dérivées ou exploitation commerciale de tout ou partie du code est interdite sans autorisation écrite préalable de Refontiq.

Les composants et dépendances tiers restent soumis à leurs licences respectives. Pour les conditions complètes, consulter le fichier [LICENSE](LICENSE).
