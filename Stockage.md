# Stockage
* SGBD la mojotité du temps
  * PostgreSQL en cible
* NoSQL sur besoins spécifiques
  * Ex. : Une base orienté graphe pour l'offre de formation
## Questions
* SGBD pour des micro-services
  * scalabilité ?
    * Doc postgreSQL : [Replication, Clustering, and Connection Pooling](https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling)
  * compartimentation des données ?
    * Chaque service à son stockage de données (Une base dédiée ou un schéma dans une base de données contenant n schémas de n services)
    