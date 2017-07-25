# Synoptique
![synoptique](https://github.com/PC-Scol/archi/blob/master/img/synoptique.png)
# Aspects transverses
* SaaS ou pas SaaS ?
* (toulouse) : Séparation du back et du front dans des services différents (plusieurs fronts pour un même back - Notes étudiants). Durée de vie du front plus courte que le back.
* Approche "API first"
  * Basé sur le standard [Open API Initiative (OAI)](https://www.openapis.org/)
  * On utilise un outil du type [swagger-editor](https://swagger.io/swagger-editor/) pour décrire l'API
  * On produit le code Angular (cf. "generate client > typescript-angular2" dans swagger-editor) et Java (cf. "generate server > jaxrs" dans swagger-editor) correspondant
    * Trouver une solution pour automatiser cette génération de le process de build de l'application
    * (toulouse) Trouver une solution pour ne pas présenter une seule description swagger à la fois. Site présentant l'ensemble des API
    * (toulouse) Un service doit-il vérifier la version mini des autres services qu'il utilise (comme BDD) ?
* Utilisation de [OpenID Connect](http://openid.net/connect/) pour le dialogue Front<->Back. Les informations sur l'utilisateur transitent dans la requête via un [JWT](https://jwt.io/) signé.
* Multi-tenant ?
  * Pour mieux comprendre la problématique : [Design patterns for multi-tenant SaaS applications](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-design-patterns-multi-tenancy-saas-applications)
  * Cocktail ne sent pas trop la solution "Shared database-single"
  * On peut néanmoins investiguer sur une solution "Database-per-tenant" sachant que hibernate (par ex.) propose des solutions pour y répondre : [Multi-tenancy](https://docs.jboss.org/hibernate/orm/4.2/devguide/en-US/html/ch16.html)
    * Un tuto de mise en oeuvre : [Separate Database Multi-tenancy using Spring Boot](http://jannatconsulting.com/blog/?p=41)
  * Certains services Middleware seront de base partagés dans le cadre d'un hébergement mutualisé
    * Auth
    * Proxy
    * Peut-être autorisation
    * Etc.
  * (toulouse) Utilité du multi-tenant ? (nombre d'établissements concernés)
    * Désavantage : Ajout complexité dans l'appli (dev et test)
    * Désavantage : Sécurité
    * Désavantage : Arrêt d'un service/BDD (pour maintenance, monté de version) => arrêt chez plusieurs établissements
    * Désavantage : Monté de version BDD. Établissement doivent être syncho.
    * Avantage : Si séparation de données au sein d'un même établissement (Univ + DUT)
    * Avantage : Si licence payante => moindre coût
    * Avantage : Mutualisation des ressources
    * Avantage : super-super-utilisateur peut avoir accès à tout
* Docker (toulouse, forcément docker ?)
  * Quel environnement pour les développeurs ? (toulouse, est-ce ça veut dire docker pour dév ?)
  * Sur quel(s) orchestrateur(s) testerons-nous le déploiement de la solution ? (pascal, c'est quoi un orchestrateur ici ?)
  * Faut-il packager de "façon simple" la solution pour les "petits" établissements ?

Note général :
  * (toulouse) Ne pas trop multiplier les outils (un pour swagger, un pour js, un pour java, ...)
  * (toulouse) Outils d'analyse de code dans l'outils de dév. (chekstyle, formatter, pmd, findbug, ....)