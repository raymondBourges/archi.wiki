# Back
## Vue générale
![archiBack](https://github.com/PC-Scol/archi/blob/master/img/archiBack.png)
## Descriptions
* controller
  * JAX-RS (plus standard que spring MVC)
  * Généré depuis une description Open API
* application
* domain
* domain.support
## Notes
* Le objets métiers ne remontent pas dans le contrôleur. Il y a découplage entre l'objet métier et ce qui transite en REST :
  * Un <Objet>Representation est envoyé au client REST
  * Une <Verbe>Command est envoyé depuis le client
  * Utilisation d'un outil de mapping ([mapstruct](http://mapstruct.org/) ?) pour faciliter le mapping des objets métiers en représentation
* Utilisation de [lombok](https://projectlombok.org/) pour faciliter le codage, la lisibilité du code, favoriser l'immutabilité, etc.
