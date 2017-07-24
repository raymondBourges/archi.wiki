# Back
## Vue générale
![archiBack](https://github.com/PC-Scol/archi/blob/master/img/archiBack.png)
## Descriptions
* (toulouse) Franglais ?
* controller
  * JAX-RS (plus standard que spring MVC)
  * Généré depuis une description Open API
* application
  * Pas de logique métier
  * Juste orchestration des actions (toulouse, à expliciter)
* domain (toulouse, un domain = une fonctionnalité ?)
  * Objets métiers (annotés JPA)
  * Services pour la logique métier si celle-ci n'est pas portée directement par les objets métiers
* domain.support
  * Code de support comme les repositories

## Notes
* Le objets métiers ne remontent pas dans le contrôleur. Il y a découplage entre l'objet métier et ce qui transite en REST :
  * Un <Objet>Representation est envoyé au client REST
  * Une <Verbe>Command est envoyé depuis le client
  * Utilisation d'un outil de mapping ([mapstruct](http://mapstruct.org/) ?) pour faciliter le mapping des objets métiers en représentation
* Utilisation de [lombok](https://projectlombok.org/) pour faciliter le codage, la lisibilité du code, favoriser l'immutabilité, etc.
* Utilisation de Sping data pour simplifier le codage des repositories
* Service stateless. Les informations sur l'utilisateur sont lues à chaque requête dans le JWT.
* Privilégier une approche par évènement pour éviter de trop coupler le code (ex: [Annotation-based Event Listeners](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#context-functionality-events-annotation))
* Tests :
  * Que teste-t-on ? uniquement la couche domain ?
  * Avec quel taux de couverture minimum bloquant au build ?
  * On part sur [spock](http://spockframework.org/) ?
