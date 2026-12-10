# RestoManager — Intégration Frontend / Backend, Caisse & Livreur

> Présentation technique de mon travail sur **RestoManager**, une application de gestion de restauration avec frontend Flutter et backend Spring Boot.

## Sommaire

- [Présentation](#présentation)
- [Responsabilités principales](#responsabilités-principales)
- [Architecture technique](#architecture-technique)
- [Module Caisse](#module-caisse)
- [Module Livreur](#module-livreur)
- [Cartographie, GPS et itinéraires](#cartographie-gps-et-itinéraires)
- [Intégration API Flutter / Spring Boot](#intégration-api-flutter--spring-boot)
- [Synchronisation hors ligne](#synchronisation-hors-ligne)
- [Communication temps réel](#communication-temps-réel)
- [Sécurité](#sécurité)
- [Tests](#tests)
- [Structure des fichiers concernés](#structure-des-fichiers-concernés)
- [Captures d’écran](#captures-décran)
- [Résultats](#résultats)
- [Expérience complémentaire](#expérience-complémentaire)

## Présentation

Sur le projet **RestoManager**, j'étais responsable de l'intégration entre le frontend Flutter et le backend Spring Boot pour l'ensemble des fonctionnalités de l'application.

Le périmètre comprenait notamment les modules **Caisse** et **Livreur**, ainsi que le raccordement des endpoints utilisés par les autres modules : authentification, clients, commandes, réservations, tables et visites, cuisine et administration.

Le travail couvrait également les échanges temps réel avec WebSocket/STOMP, le suivi GPS des livreurs, le calcul d'itinéraires et la gestion de la remise des paiements en espèces à la caisse.

## Responsabilités principales

- Intégration des endpoints REST backend dans le frontend Flutter.
- Adaptation des données API aux modèles et à l'état de l'application.
- Gestion des réponses, erreurs HTTP et états métier dans l'interface.
- Développement des parcours de caisse : sessions, factures, paiements, découpes et validations.
- Développement des parcours livreur : disponibilité, missions, livraison et encaissement.
- Intégration de la carte, de la géolocalisation et du calcul d'itinéraire.
- Intégration des notifications temps réel via WebSocket/STOMP.
- Vérification des règles métier et des autorisations sur les opérations sensibles.

## Architecture technique

Le frontend Flutter communique avec le backend Spring Boot via une API REST versionnée sous `/api/v1`.

```text
Flutter / Riverpod
       |
       | Dio + JWT
       v
Spring Boot
       |
       | Controllers, Services, Repositories
       v
Database
```

### Technologies et outils

| Domaine | Technologies |
|---|---|
| Application mobile | Flutter |
| Gestion d'état | Riverpod |
| Client HTTP | Dio |
| Backend | Spring Boot |
| Authentification API | JWT |
| API | REST (`/api/v1`) |
| Temps réel | WebSocket / STOMP |
| Cartographie Flutter | `flutter_map` |
| Données cartographiques | OpenStreetMap / OpenMapTiles |
| Calcul d'itinéraire | OSRM |

## Module Caisse

### Sessions de caisse

- Ouverture d'une session avec définition du fond de caisse.
- Restauration de la session active au lancement de l'application.
- Consultation de l'historique des sessions.
- Clôture avec saisie du montant réel, calcul de l'écart et motif éventuel.
- Blocage des opérations de vente lorsqu'aucune session de caisse n'est ouverte.

**Écrans principaux :**

- `/caisse`
- `/caisse/cloture`
- `/caisse/historique`
- `/caisse/paiement`
- `/caisse/validations`

### Facturation et encaissement

- Chargement des visites ouvertes et des commandes éligibles à la facturation.
- Création ou reprise d'une facture depuis une visite ou une commande.
- Affichage des lignes de facture, montants HT, TVA, TTC et reste à payer.
- Paiement en espèces ou par carte.
- Calcul du reste à payer et de la monnaie à rendre.
- Utilisation de la facture renvoyée par le backend comme référence pour le règlement.

Les règles métier prises en compte comprennent notamment :

- montant remis supérieur au reste à payer ;
- facture déjà payée ou non encaissable ;
- paiement déjà effectué ;
- visite déjà facturée.

### Découpe des factures

- Découpe en parts égales.
- Découpe par montant.
- Découpe par articles.
- Paiement séparé de chaque couvert.
- Blocage du paiement d'un couvert déjà réglé.

### Demandes de validation

- Création de demandes de remise, d'annulation ou de remboursement.
- Approbation ou refus par un utilisateur autorisé.
- Consultation paginée des demandes.
- Badge indiquant le nombre de demandes en attente.
- Affichage des statuts : en attente, approuvée ou refusée.

### Remise des espèces du livreur

- Consultation des paiements en espèces en attente sur l'écran des livraisons.
- Vérification du montant remis par le livreur.
- Confirmation uniquement si le montant compté correspond exactement au montant attendu.
- Association de la remise confirmée à la session de caisse.
- Ajout du montant confirmé au total des espèces de la caisse.
- Conservation d'un solde en attente en cas d'écart.

**Endpoints principaux :**

```http
/api/v1/caisse/sessions
/api/v1/caisse/factures
/api/v1/caisse/parts
/api/v1/caisse/validations
/api/v1/caisse/visites-ouvertes
/api/v1/caisse/livraisons/especes/en-attente
/api/v1/caisse/livraisons/especes/{paiementId}/remise
```

## Module Livreur

### Disponibilité et missions

- Activation ou désactivation de la disponibilité du livreur.
- Chargement de son état de disponibilité au démarrage.
- Récupération des missions déjà affectées.
- Consultation et acceptation des missions attribuées.

### Cycle de vie d'une livraison

Les principaux statuts de livraison sont :

```text
A_PREPARER -> AFFECTE -> A_RECUPERER -> EN_ROUTE -> LIVREE
                                             \----> ECHEC
```

Les actions intégrées comprennent :

- acceptation d'une mission ;
- confirmation de récupération de la commande ;
- mise à jour de la position du livreur ;
- confirmation de livraison avec code client et preuve ;
- déclaration d'un échec avec motif obligatoire.

**Motifs d'échec disponibles :**

- téléphone injoignable ;
- adresse incorrecte ;
- client indisponible ;
- client refuse la commande ;
- problème d'accès.

### Encaissement à la livraison

- Affichage du montant attendu pour les commandes payables en espèces.
- Confirmation par le livreur après réception physique du paiement.
- Enregistrement du montant encaissé.
- Transmission du paiement à la caisse pour vérification.
- Interdiction d'ajouter directement le montant au tiroir-caisse avant confirmation de la remise.

## Cartographie, GPS et itinéraires

### Carte et navigation

- Affichage de la carte avec `flutter_map`.
- Affichage de la destination du client et de la position actuelle du livreur.
- Tracé de l'itinéraire avec `PolylineLayer`.
- Ajustement automatique de la caméra sur l'itinéraire.
- Attribution OpenStreetMap / OpenMapTiles visible.
- Utilisation de tuiles cartographiques auto-hébergées.
- Gestion du cas où aucune coordonnée GPS client n'est disponible.

### Gestion de la géolocalisation

- Vérification de l'activation du service de localisation.
- Demande des permissions nécessaires.
- Lecture de la position courante du livreur.
- Gestion des refus de permission et des erreurs de localisation.

### Mise à jour de la position

- Envoi initial de la position à l'ouverture de l'écran de navigation.
- Actualisation automatique toutes les 15 secondes dans le frontend actuel.
- Envoi de la position au backend :

```http
POST /api/v1/livraisons/{id}/position
```

Le backend conserve la latitude, la longitude et l'estimation restante, puis vérifie que la livraison appartient au livreur authentifié.

### Calcul d'itinéraire et estimation

Le frontend demande au backend la route et l'estimation du trajet :

```http
GET /api/v1/livraisons/{id}/route?lat={latitude}&lng={longitude}
```

Le comportement dépend de l'étape de livraison :

- **Avant la récupération :** itinéraire vers le restaurant.
- **Après la récupération :** itinéraire vers le client.

Le système calcule la distance et le temps restant. Si OSRM est indisponible, une estimation en ligne droite est utilisée comme solution de secours. Les actions principales du livreur restent utilisables même si la carte ne peut pas être chargée.

## Intégration API Flutter / Spring Boot

Plus de **100 routes API** ont été reliées entre le frontend Flutter et le backend Spring Boot, dont plus de **40 endpoints** concernant les modules Caisse et Livreur.

L'intégration couvrait notamment :

- authentification ;
- clients ;
- commandes ;
- réservations ;
- tables et visites ;
- cuisine ;
- caisse ;
- livraisons ;
- administration.

Les tâches réalisées comprenaient le raccordement des appels Flutter aux routes backend, l'adaptation des données aux modèles de l'application et la prise en charge des réponses et erreurs API dans l'interface.

### Intégration côté Caisse

- Remplacement des données de démonstration par des appels REST via les providers Riverpod.
- Exploitation des réponses backend pour les sessions, factures, paiements, parts et validations.
- Utilisation des UUID backend comme identifiants techniques.
- Transformation des erreurs HTTP `400`, `404`, `409` et `500` en messages compréhensibles dans l'interface.
- Respect des règles métier appliquées par le backend.

### Intégration côté Livreur

- Utilisation de `livreurProvider` pour charger les missions et exécuter les actions.
- Conversion des statuts backend en états d'affichage Flutter.
- Appel du backend pour récupérer l'itinéraire.
- Envoi des coordonnées GPS au backend.
- Connexion des actions accepter, récupérer, livrer et signaler un échec aux endpoints REST correspondants.

## Synchronisation hors ligne

Le backend met à disposition un endpoint de synchronisation par lots :

```http
POST /api/v1/sync/batch
```

Il prend notamment en charge les opérations de paiement de facture caisse et les transitions de livraison.

Principes de fonctionnement :

- Chaque opération possède un identifiant unique afin d'éviter son traitement en double.
- Le serveur renvoie un résultat individuel pour chaque opération.
- Les statuts de résultat comprennent `SYNCED` et `CONFLICT`.
- La réponse indique les détails du résultat et si l'opération a été rejouée.
- Les résultats sont conservés pour permettre une nouvelle tentative sûre après une perte de connexion.
- Le serveur vérifie les règles métier et l'identité authentifiée avant d'appliquer une opération.
- Les conflits sont signalés explicitement afin de pouvoir être résolus.

**Types d'opérations pris en charge :**

```text
CAISSE_PAIEMENT_FACTURE
LIVRAISON_PRETE
LIVRAISON_RECULER
LIVRAISON_AFFECTER
LIVRAISON_ACCEPTER
LIVRAISON_RECUPERER
LIVRAISON_LIVRER
LIVRAISON_ECHEC
```

> **Périmètre frontend :** le code Flutter actuellement inspecté pour la caisse et le livreur utilise principalement les endpoints REST directs. L'endpoint `/api/v1/sync/batch` est disponible côté backend, mais aucun appel à cet endpoint n'a été repéré dans le frontend inspecté.

## Communication temps réel

### Backend — WebSocket / STOMP

- Configuration d'un broker STOMP sur `/ws`.
- Authentification des connexions à l'aide du JWT transmis dans l'en-tête STOMP.
- Autorisation des abonnements selon les rôles.
- Publication des événements sur les destinations suivantes :

```text
/topic/kitchen
/topic/service
/topic/validations
/topic/courier-missions
/user/queue/realtime
```

Des événements privés sont également envoyés au client propriétaire d'une commande. Les positions de livraison sont transmises uniquement à l'utilisateur concerné.

**Types d'événements :**

```text
order_changed
orders_changed
tables_changed
delivery_changed
delivery_position
validation_changed
missions_changed
connection_restored
```

### Frontend Flutter

- Création d'un client WebSocket/STOMP.
- Transmission du JWT lors de la connexion.
- Abonnement aux topics autorisés selon le rôle connecté.
- Abonnement à la file privée `/user/queue/realtime`.
- Analyse des événements JSON.
- Actualisation des ressources concernées après réception d'un événement.
- Reconnexion automatique après interruption.
- Rechargement des données après reconnexion.

La communication REST reste la source de vérité : WebSocket signale qu'une donnée a changé, puis Flutter recharge la ressource via REST.

```text
WebSocket
   |
   | Notification : une donnée a changé
   v
Flutter
   |
   | Rechargement de la ressource
   v
REST API
```

## Sécurité

- Utilisation du JWT authentifié pour les actions sensibles.
- Vérification de l'identité du livreur pour chaque mission.
- Interdiction pour un livreur de consulter ou modifier une livraison qui ne lui appartient pas.
- Limitation de l'accès aux coordonnées privées aux destinataires autorisés.
- Vérification côté serveur des règles métier avant l'application des opérations.

## Tests

La couverture de tests comprend notamment :

- sessions de caisse ;
- ouverture et fermeture de caisse ;
- paiements en espèces et par carte ;
- découpe des factures ;
- validations caisse ;
- remise des espèces du livreur ;
- affectation et cycle de vie des livraisons ;
- positions GPS ;
- calcul d'itinéraire et fallback OSRM ;
- autorisation des abonnements WebSocket ;
- mise à jour temps réel des missions ;
- affichage de la carte Flutter.

**Emplacements de tests mentionnés dans le projet :**

```text
frontend/test/
frontend/test/features/livreur/
backend/src/test/java/com/pos/restauration/controller/caisse/
backend/src/test/java/com/pos/restauration/service/livraison/
RealtimeStompAuthInterceptorTest.java
```

## Structure des fichiers concernés

### Backend

```text
backend/src/main/java/com/pos/restauration/
├── controller/caisse/
├── service/caisse/
├── LivraisonController.java
├── LivraisonService.java
├── RealtimeWebSocketConfig.java
├── RealtimeStompAuthInterceptor.java
├── RealtimeNotificationService.java
├── LivraisonRouteService.java
└── RoutingService.java
```

### Frontend

```text
frontend/lib/
├── features/
│   ├── caisse/
│   └── livreur/
│       └── presentation/widgets/route_map.dart
└── core/network/
    ├── realtime_client.dart
    └── realtime_provider.dart
```

Autres fichiers frontend concernés :

```text
delivery_route_provider.dart
livreur_provider.dart
```

## Captures d’écran

Ajoutez les captures dans un dossier `docs/images/` à la racine du dépôt, puis adaptez les chemins ci-dessous aux noms réels des fichiers.

### Liste des missions

![Liste des missions du livreur](docs/images/liste-missions.png)

### Détail d'une mission

![Détail d'une mission](docs/images/detail-mission.png)

### Confirmation de livraison

![Confirmation de livraison](docs/images/confirmation-livraison.png)

### Carte du livreur

![Carte du livreur](docs/images/carte-livreur.png)

### Carte du client

![Carte du client](docs/images/carte-client.png)

### Navigation et itinéraire

![Carte de navigation](docs/images/carte-navigation.png)

### Estimation du temps et position GPS

![Estimation du temps et position GPS](docs/images/eta-position-gps.png)

### Mise à jour en temps réel

![Mise à jour en temps réel](docs/images/temps-reel.png)

## Résultats

Le travail a couvert le flux opérationnel Caisse / Livreur, de l'interface Flutter jusqu'à la persistance côté Spring Boot :

- ouverture et clôture de caisse ;
- facturation, paiements et découpes ;
- demandes de validation métier ;
- affectation et suivi des livraisons ;
- actions et preuves de livraison ;
- remise des paiements en espèces à la caisse ;
- suivi GPS et affichage cartographique ;
- calcul d'itinéraire et estimation du temps ;
- événements temps réel WebSocket/STOMP ;
- sécurisation des rôles et de l'identité des livreurs.

## Expérience complémentaire

En parallèle de cette expérience sur RestoManager, j'ai conçu et développé **de A à Z le backend du site web de Nextact Solutions avec PHP**, depuis l'analyse des besoins jusqu'à la mise en place des fonctionnalités.
