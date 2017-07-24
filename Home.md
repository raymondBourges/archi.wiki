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
* Utilisation de [OpenID Connect](http://openid.net/connect/) pour le dialogue Front<->Back. Les informations sur l'utilisateur transitent dans la requête via un [JWT](https://jwt.io/) signé.
* Multi-tenant ?
  * Pour mieux comprendre la problématique : [Design patterns for multi-tenant SaaS applications](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-design-patterns-multi-tenancy-saas-applications)
  * Cocktail ne sent pas trop la solution "Shared database-single"
  * On peut néanmoins investiguer sur une solution "Database-per-tenant" sachant que hibernate (par ex.) propose des solutions pour y répondre : [Multi-tenancy](https://docs.jboss.org/hibernate/orm/4.2/devguide/en-US/html/ch16.html)
  * Certains services Middleware seront de base partagés dans le cadre d'un hébergement mutualisé
    * Auth
    * Proxy
    * Peut-être autorisation
    * Etc.
* Docker
  * Quel environnement pour les développeurs ?
  * Sur quel(s) orchestrateur(s) testerons-nous le déploiement de la solution ?
  * Faut-il packager de "facon simple" la solution pour les "petits" établissements ?