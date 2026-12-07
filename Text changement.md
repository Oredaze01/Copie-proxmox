J19-H2- Mettre en place une redondance suite a surcharge serveur.
Contexte :

Dans le cadre du J19 du projet, un problème de résolution du DSN a été étudié dans le domaine lab.local (ticket numéro 14).

L'accès aux ressources via le nom DNS n'est pas fonctionnel tout le temps. L'équipe tech a signalé une surcharge du serveur SRV-AD qui héberge le service DNS et reduire la dependance d'un seul serveur.

Changement proposé et objectif:

Ajouter un serveur afin de permettre une redondance du serveur AD/DNS, et l'intégrer au domaine lab.local afin qu'il prenne le relais lors de futures surcharges de requêtes du serveur principal.

Risques  :

- Interruption de Service pendant la mise en place du second serveur.

- Mauvaise configuration du serveur redondant (IP par exemple).

- Echec de la replication AD/DS.

Impacts : 

-Budget de l'entreprise car c'est un cout un deuxième serveur + prix de l'énergie.

- Place dans les racks.

-Reconfiguration du serveur principal.

-Interruption du service pour les utilisateurs durant un temps (mise en production).

- Rajout de l'IP secondaire du serveur secondaire sur les machines hôtes de l'entreprise.

Plan de validation :

- Garantir la continuité de service.

- A long terme, avoir un backup/sauvegarde du serveur AD/DNS.

Plan de mise en œuvre :

- Création et configuration de la VM.

- Vérifier que le serveur secondaire est bien un contrôleur de domaine également.

- Vérifier la bonne authentification des comptes utilisateurs avec adresse IP DNS secondaire.

- Versifier la résolution de nom.

- Réaliser dans un environnement test puis l'applique en prod.

Plan de retour en arrière : 

- Faire une sauvegarde complète du serveur principal avant la mise en prod du serveur secondaire.

- Si échec de la mise en place du serveur redondant : rétablir config IP DNS primaire en supprimant l'adresse DNS secondaire sur chaque machine.

- Suppression de la machine virtuelle.

Test de validation : 

- Verifier la résolution de nom.

Date, fenêtre et validation :

Le 08 Decembre 2026, prevu en début de soirée(aucun utilisateur connecté).
Validation par le DSI, comptabilité et direction.
