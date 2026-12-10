# Mes responsabilités - Caisse, Livreur 

## Présentation

Ce document présente mes responsabilités sur le projet RestoManager, notamment le branchement global des endpoints backend avec le frontend Flutter, ainsi que les modules caisse et livreur.

- J'ai également conçu et développé **de A à Z le backend du site web de Nextact Solutions avec PHP**, de l'analyse des besoins à la mise en place des fonctionnalités.
- Pour **RestoManager**, j'étais responsable du **branchement de l'ensemble des endpoints backend avec le frontend**.


Il couvre également :

- les interactions en temps réel avec WebSocket/STOMP ;
- la carte du livreur, le GPS, l'itinéraire et l'estimation de temps ;
- la remise d'espèces au comptant du livreur à la caisse ;
- les écrans qui peuvent être accompagnés de captures d'écran.

---

## 1. Module Caisse

### Session de caisse

- Gestion de l'ouverture d'une session de caisse avec le fond d'ouverture.
- Restauration de la session ouverte lors du lancement de l'application.
- Consultation de l'historique des sessions.
- Clôture de session avec montant réel, écart et motif d'écart.
- Blocage des parcours de vente tant qu'aucune caisse n'est ouverte.

Écrans principaux :

- `/caisse`
- `/caisse/cloture`
- `/caisse/historique`
- `/caisse/paiement`
- `/caisse/validations`

### Facturation

- Chargement des visites ouvertes et des commandes clients éligibles.
- Émission ou reprise d'une facture depuis une visite ou une commande.
- Affichage des lignes, montants HT, TVA, TTC et reste à payer.
- Utilisation de la facture backend comme source de vérité pour le règlement.

### Encaissement

- Paiement en espèces et par carte.
- Calcul du reste à payer.
- Calcul de la monnaie rendue pour un paiement en espèces.
- Application des gardes métier côté backend :
  - montant remis supérieur au reste ;
  - facture déjà payée ou non encaissable ;
  - paiement déjà effectué ;
  - visite déjà facturée.

### Découpe d'une facture

- Découpe en parts égales.
- Découpe par montant.
- Découpe par articles.
- Paiement séparé de chaque couvert.
- Blocage du paiement d'un couvert déjà réglé.

### Validations

- Création de demandes de remise, annulation ou remboursement.
- Approbation ou refus par un décideur autorisé.
- Liste paginée des demandes.
- Badge indiquant le nombre de demandes en attente.
- Affichage des statuts en attente, approuvée ou refusée.

### Remise des espèces du livreur

- Consultation des paiements en espèces en attente sur l'écran caisse livraisons.
- Vérification du montant à remettre.
- Confirmation uniquement lorsque le montant compté correspond exactement au montant attendu.
- Association de la remise confirmée à la session de caisse.
- Ajout du montant confirmé au total espèces de la caisse.
- Maintien d'un solde en attente lorsque le montant ne correspond pas.

Endpoints principaux :

```text
/api/v1/caisse/sessions
/api/v1/caisse/factures
/api/v1/caisse/parts
/api/v1/caisse/validations
/api/v1/caisse/visites-ouvertes
/api/v1/caisse/livraisons/especes/en-attente
/api/v1/caisse/livraisons/especes/{paiementId}/remise
```

---

## 2. Module Livreur

### Disponibilité

- Mise à disposition ou retrait de disponibilité du livreur.
- Chargement de l'état de disponibilité au démarrage.
- Récupération des missions déjà affectées au livreur.

### Cycle de vie d'une livraison

- Consultation de la liste des missions.
- Acceptation d'une mission affectée.
- Passage de la mission à l'état récupérée.
- Mise à jour de la position du livreur.
- Confirmation de livraison avec code client et preuve.
- Signalement d'un échec avec motif obligatoire.

Statuts principaux :

```text
A_PREPARER -> AFFECTE -> A_RECUPERER -> EN_ROUTE -> LIVREE
                                      \-> ECHEC
```

Motifs d'échec disponibles :

- téléphone injoignable ;
- adresse incorrecte ;
- client indisponible ;
- client refuse la commande ;
- problème d'accès.

### Encaissement à la livraison

- Affichage du montant attendu pour les commandes payables en espèces.
- Demande de confirmation du livreur après encaissement physique.
- Enregistrement du montant encaissé par le livreur.
- Transmission du paiement à la caisse pour vérification ultérieure.
- Blocage de l'ajout direct de cet argent dans le tiroir caisse tant que la remise n'est pas confirmée.

### Capture - Liste des missions



![alt text](image.png)

### Capture - Détail de mission


![alt text](image-1.png)

### Capture - Confirmation de livraison



![alt text](image-3.png)

---

## 3. Carte, GPS, itinéraire et position

### Carte du livreur
![alt text](image-4.png)

## Carte du client
![alt text](image-9.png)

- Affichage de la carte avec `flutter_map`.
- Affichage du point de destination du client.
- Affichage du point courant du livreur.
- Tracé de la ligne d'itinéraire avec `PolylineLayer`.
- Ajustement automatique de la caméra sur l'itinéraire.
- Attribution OpenStreetMap/OpenMapTiles visible.
- Utilisation de cartes de tuiles auto-hébergées.
- Gestion du cas où aucun point GPS client n'est disponible.

### Gestion GPS

- Vérification que la localisation est activée.
- Demande de permission de localisation.
- Lecture de la position courante du livreur.
- Gestion des refus de permission et des erreurs de position.

### Mise à jour de position

- Envoi initial de la position lors de l'ouverture de l'écran de navigation.
- Rafraîchissement automatique toutes les 15 secondes dans le frontend actuel.
- Envoi vers :

```text
POST /api/v1/livraisons/{id}/position
```

- Persistance de la latitude, longitude et estimation restante côté backend.
- Vérification que la livraison appartient au livreur authentifié.

### Calcul d'itinéraire

- Appel backend pour obtenir la route et l'estimation :

```text
GET /api/v1/livraisons/{id}/route?lat={latitude}&lng={longitude}
```

- Avant récupération : destination vers le restaurant.
- Après récupération : destination vers le client.
- Calcul de la distance et du temps restant.
- Fallback par estimation en ligne droite lorsque OSRM est indisponible.
- Conservation du fonctionnement des actions livreur si la carte est indisponible.

### Capture - Carte de navigation

![alt text](image-6.png)

### Capture - ETA et position GPS

![alt text](image-7.png)

---

## 4. Liens entre le backend et le frontend

### Architecture

Plus de 100 routes d’API reliées entre le frontend Flutter et le backend Spring Boot, dont plus de 40 pour les modules Caisse et Livreur.

Le frontend Flutter communique avec le backend Spring Boot à travers une API REST versionnée sous `/api/v1`.

J'étais responsable de l'intégration frontend–backend de l'ensemble des endpoints API utilisés par l'application, et pas uniquement ceux de la caisse et du livreur. Cela comprend notamment l'authentification, les clients, les commandes, les réservations, les tables et visites, la cuisine, la caisse, les livraisons, ainsi que les fonctions d'administration. J'ai relié les appels Flutter aux routes backend, adapté les données échangées aux modèles de l'application et pris en charge les réponses et erreurs API dans l'interface.

```text
Flutter / Riverpod
    |
    | Dio + JWT
    v
Spring Boot
    |
    | Services, contrôleurs, repositories
    v
Base de données
```

### Caisse

- Les providers Riverpod remplacent les données démonstratives par les appels REST.
- Les réponses backend sont utilisées pour construire les sessions, factures, paiements, parts et validations.
- Les UUID backend sont utilisés pour les identifiants techniques.
- Les erreurs HTTP 400, 404, 409 et 500 sont transformées en messages visibles dans l'interface.
- Les transitions sont protégées par les gardes métier du backend.

### Livreur

- Les écrans utilisent `livreurProvider` pour charger les missions et exécuter les actions.
- Les statuts backend sont convertis en états d'affichage Flutter.
- La carte appelle le backend pour obtenir l'itinéraire.
- La position GPS est envoyée au backend.
- Les actions accepter, récupérer, livrer et échouer utilisent les endpoints REST correspondants.

### Sécurisation

- Les actions sensibles utilisent le JWT authentifié.
- L'identité du livreur est vérifiée pour chaque mission.
- Un livreur ne peut pas modifier ou consulter une livraison qui ne lui appartient pas.
- Les coordonnées privées sont limitées aux destinataires autorisés.

### Synchronisation des opérations hors ligne

- Mise en place côté backend d'un endpoint de synchronisation par lots :

```text
POST /api/v1/sync/batch
```

- Traitement des opérations de paiement de facture caisse et des transitions de livraison.
- Identification de chaque opération par un identifiant unique afin d'éviter de rejouer deux fois une opération déjà traitée.
- Retour d'un résultat pour chaque opération, avec son statut (`SYNCED` ou `CONFLICT`), les détails du résultat et l'indication si la réponse a été rejouée.
- Conservation des résultats pour permettre une nouvelle tentative sûre après une perte de connexion.
- Vérification côté serveur des règles métier et de l'identité authentifiée avant d'appliquer les opérations.
- Signalement explicite des opérations en conflit pour qu'elles puissent être résolues plutôt que considérées comme réussies.

Types d'opérations pris en charge :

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

**Périmètre frontend :** le code Flutter actuellement présent pour la caisse et le livreur utilise principalement les endpoints REST directs. L'endpoint `/api/v1/sync/batch` est disponible côté backend, mais aucun appel à cet endpoint n'a été repéré dans le frontend inspecté.

---

## 5. WebSockets et mises à jour en temps réel

### Backend

- Mise en place d'un broker STOMP sur `/ws`.
- Authentification des connexions avec le JWT dans l'en-tête STOMP.
- Autorisation des abonnements selon les rôles.
- Publication des événements sur les destinations suivantes :

```text
/topic/kitchen
/topic/service
/topic/validations
/topic/courier-missions
/user/queue/realtime
```

- Envoi d'événements privés au client propriétaire d'une commande.
- Envoi des positions de livraison uniquement à l'utilisateur concerné.

Types d'événements utilisés :

- `order_changed`
- `orders_changed`
- `tables_changed`
- `delivery_changed`
- `delivery_position`
- `validation_changed`
- `missions_changed`
- `connection_restored`

### Frontend

- Création d'un client WebSocket/STOMP dans Flutter.
- Envoi du JWT lors de la connexion.
- Abonnement aux topics autorisés selon le rôle connecté.
- Abonnement privé à `/user/queue/realtime`.
- Parsing des événements JSON.
- Rechargement des ressources concernées après réception.
- Reconnexion automatique après une interruption.
- Rechargement des données après reconnexion.

La REST reste la source de vérité :

```text
WebSocket -> annonce qu'une donnée a changé -> Flutter recharge via REST
```

### Capture - Mise à jour temps réel

![alt text](image-8.png)

---

## 6. Fichiers principalement concernés

### Backend

- Contrôleurs caisse : `backend/src/main/java/com/pos/restauration/controller/caisse/`
- Contrôleur livraison : `LivraisonController.java`
- Services caisse : `backend/src/main/java/com/pos/restauration/service/caisse/`
- Service livraison : `LivraisonService.java`
- Configuration STOMP : `RealtimeWebSocketConfig.java`
- Intercepteur STOMP : `RealtimeStompAuthInterceptor.java`
- Publication des événements : `RealtimeNotificationService.java`
- Itinéraire OSRM : `LivraisonRouteService.java` et `RoutingService.java`

### Frontend

- Caisse : `frontend/lib/features/caisse/`
- Livreur : `frontend/lib/features/livreur/`
- Carte livreur : `frontend/lib/features/livreur/presentation/widgets/route_map.dart`
- Position et itinéraire : `delivery_route_provider.dart`
- Missions : `livreur_provider.dart`
- WebSocket : `frontend/lib/core/network/realtime_client.dart`
- Provider temps réel : `frontend/lib/core/network/realtime_provider.dart`

---

## 7. Tests réalisés

La couverture inclut notamment :

- session de caisse ;
- ouverture et fermeture de caisse ;
- paiement en espèces et par carte ;
- découpe des factures ;
- validations caisse ;
- remise d'espèces du livreur ;
- affectation et cycle de vie des livraisons ;
- positions GPS ;
- calcul d'itinéraire ;
- fallback OSRM ;
- autorisation des subscriptions WebSocket ;
- mise à jour temps réel des missions ;
- affichage de la carte Flutter.

Exemples de fichiers de tests :

- tests caisse dans `frontend/test/`
- tests livreur dans `frontend/test/features/livreur/`
- tests backend dans `backend/src/test/java/com/pos/restauration/controller/caisse/`
- tests backend livraison dans `backend/src/test/java/com/pos/restauration/service/livraison/`
- tests backend temps réel dans `RealtimeStompAuthInterceptorTest.java`

---

## 8. Résultat final

J'ai travaillé sur l'ensemble du flux caisse/livreur, depuis l'interface Flutter jusqu'à la persistance Spring Boot :

- ouverture et fermeture de caisse ;
- factures, paiements et découpes ;
- validations métier ;
- affectation et suivi des livraisons ;
- actions du livreur ;
- preuve et code de livraison ;
- remise d'espèces à la caisse ;
- position GPS ;
- carte auto-hébergée ;
- itinéraire OSRM ;
- temps estimé ;
- événements WebSocket/STOMP ;
- sécurisation des rôles et de l'identité des livreurs.



