# Stockage
* SGBD la mojotité (majorité ?) du temps
  * PostgreSQL en cible.
    Démarrage sur PG9.6 ou PG10 ?
    * 1 version majeure /an. Chaque version majeure est  supportée 5 ans.
    * 9.6:
      * avantages: version stable, sortie en Septembre 2016, supportée jusqu'en Septembre 2021
      * inconvénients:
        * ne sera pas la dernière version sortie au démarrage du POC
        * peut-on réellement parler de version stable ? Une version qui a 1 an peut-elle être qualifiée ainsi ?
    * 10:
      * avantages:
        * sortie envisagée en Septembre 2017, supportée alors jusqu'en Septembre 2022
        * ce sera la dernière version disponible au démarrage du POC (sortie prévue au 3ème trimestre 2017 => Septembre 2017 au plus tard)
        * inclue des nouveautés intéressantes. Parmi celles qui nous intéresse : requêtes parallèles, multiclustering (amélioration de la scalabilité et de la haute disponibilité), amélioration du partitionning
        * une migration en moins ! En effet la migration sera quoiqu'il arrive effectuée dans les mois qui vont suivre
      * inconvénients :
        * risque de sortie retardée de PG10 entrainant un retard du POC ?
        * manque de maturité de la 10 ? en cas de problèmes avérés et sans solution de contournement, un retour arrière sur le noyau 9.6 (et sur les versions majeures) est impossible en production ... mais nous ne sommes pas en production. De plus, 3 patchs mineurs sont diffusés tous les ans.

* NoSQL sur besoins spécifiques
  * Ex. : Une base orienté graphe pour l'offre de formation
* SGBD pour des micro-services
  * scalabilité ?
    * Doc postgreSQL : [Replication, Clustering, and Connection Pooling](https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling)
  * compartimentation des données ?
    * Chaque service à son stockage de données (Une base dédiée ou un schéma dans une base de données contenant n
schémas de n services).
      _Remarque Yves : si nous sommes en microservices et que l'on veut scaler un service plus qu'un autre car beaucoup plus de demande sur ce service (le fondement même des micro-services), si on met tous les schémas dans la même instance, on perd l'intérêt des microservices car on est obligés de scaler/dupliquer la base entière (ça c'est un postulat que je prends, peut-être je me trompe, peut-être peut-on scaler "juste" un schéma, il faut que je creuse sur le sujet. Piste: le sharding https://en.wikipedia.org/wiki/Shard_(database_architecture) avec l'outil citus...). => Il faudrait autant de bases que de services. Dans cette hypothèse "autant de bases que de services", comment communique-t-on entre les bases ? Comment établi-t-on des contraintes relationnelles de type clé-étrangères entre les bases correspondant à chaque service ? là aussi, je pense qu'il n'y a pas de solution si ce n'est d'abandonner les contraintes de clés étrangères (c'est mal !!!) et de les gérer uniquement au niveau applicatif (c'est mal !!!)_
* Mise à jour de la base de données
  * Idéalement il faudrait pouvoir mettre à jour la base de données sans interrompre l'application :
    * Base de données N+1 restant compatible avec application N (toulouse, bof, bof si modification de structure et utilité)
  * Mise à jour de la base de données au start de l'application ? (toulouse, que faire si pb de mise à jour ? Est-ce que postgresql rollback les modif de structures ?)
    * Via [flywaydb](https://flywaydb.org/) ?
  * (toulouse) Si une BDD par service alors plus de contraintes référentielles entre services. A voir si découpage par user/schema permet de les activer optionnellement ?