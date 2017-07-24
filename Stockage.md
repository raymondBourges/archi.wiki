# Stockage
* SGBD la mojotité du temps
  * PostgreSQL en cible
* NoSQL sur besoins spécifiques
  * Ex. : Une base orienté graphe pour l'offre de formation
* SGBD pour des micro-services
  * scalabilité ?
    * Doc postgreSQL : [Replication, Clustering, and Connection Pooling](https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling)
  * compartimentation des données ?
    * Chaque service à son stockage de données (Une base dédiée ou un schéma dans une base de données contenant n schémas de n services)
* Mise à jour de la base de données
  * Idéalement il faudrait pouvoir mettre à jour la base de données sans interrompre l'application :
    * Base de données N+1 restant compatible avec application N (toulouse, bof, bof si modification de structure et utilité)
  * Mise à jour de la base de données au start de l'application ? (toulouse, que faire si pb de mise à jour ? Est-ce que postgresql rollback les modif de structures ?)
    * Via [flywaydb](https://flywaydb.org/) ?
  * (toulouse) Si une BDD par service alors plus de contraintes référentielles entre services. A voir si découpage par user/schema permet de les activer optionnellement ?