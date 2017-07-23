# Synoptique
![synoptique](https://github.com/PC-Scol/archi/blob/master/img/synoptique.png)
# Aspects transverses
* SaaS ou pas SaaS ?
* Approche "API first"
  * Basé sur le standard [Open API Initiative (OAI)](https://www.openapis.org/)
  * On utilise un outil du type [swagger-editor](https://swagger.io/swagger-editor/) pour décrire l'API
  * On produit le code Angular (cf. "generate client > typescript-angular2" dans swagger-editor) et Java (cf. "generate server > jaxrs" dans swagger-editor) correspondant
    * Trouver une solution pour automatiser cette génération de le process de build de l'application