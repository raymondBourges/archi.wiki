# Middleware
## Services externes
### Configuration
* La configuration métier devrait être dans la base de données du service (toulouse, comment surcharger la config pour une instance ?)
* La configuration technique devrait restée minimale (ex. : Infos de connexion à la base de données)
* Doit-on utiliser un service centralisant les configurations techniques ?
  * Si oui, un produit comme [Spring Cloud Config Server](http://cloud.spring.io/spring-cloud-static/Dalston.SR1/#_spring_cloud_config_server) ? (toulouse, cas de l'année universitaire en cours, cas des paramètres de connexion)
### Proxy
* Le Proxy doit répartir la charge entre les instances d'un même service
* Il doit aussi détecter le non disponibilité d'une instance afin de ne plus diriger des requêtes vers un service indisponible
* Il doit lui même être hautement disponible
* Idéalement il doit se configurer automatiquement en découvrant lui-même les services (via l'annuaire de services ou un mécanisme interne)
* Exemple de produits :
  * [HAProxy](http://www.haproxy.org/)
    * Quid de fonctionnalité de configuration automatique ?
  * [Fabio](https://github.com/fabiolb/fabio)
    * Lié à l'annuaire de services Consul
  * [Træfik](https://traefik.io/)
* (pascal) Routage des services REST par DNS (https://www.infoq.com/articles/rest-discovery-dns/)
### Annuaire de services
* L'annuaire enregistre les services
* Il détecte l'apparition et la disparition d'instances d'un service
* Exemple de produits :
  * [Consul](https://www.consul.io/)
  * [Eureka](https://github.com/Netflix/eureka)
* Ces deux produits sont bien intégrés dans spring (Respectivement : [Service Discovery with Consul](http://cloud.spring.io/spring-cloud-static/Dalston.SR1/#spring-cloud-consul-discovery) et [Service Discovery: Eureka Clients](http://cloud.spring.io/spring-cloud-static/Dalston.SR1/#_service_discovery_eureka_clients))
### Serveur Auth OIDC
* A priori CAS dans sa version 5.1 ([OpenID Connect Authentication](https://apereo.github.io/cas/5.1.x/installation/OIDC-Authentication.html))
  * Pour pouvoir bénéficier de l'expertise d'ESUP-Portail
  * Recommendation CATI
  * Sert de passerelle (entre service -OIDC pour la dialogue front/back- et l'utilisateur -Shibboleth, FranceConnect, etc.-)
* Questionnements 
  * POC un CAS tolérent aux pannes
  * Quel flow OIDC utiliser ?
    * Implicit Flow est a priori celui à utiliser avec un client dans le navigateur. De plus la seule lib typeScript officielle pour OIDC ne supporte que ce flow
    * Authorization Code Flow. 
      * Adapté si le client est un service back utilisant un autre service
      * Certaines lecture laissent à penser qu'il faudrait aussi l'utiliser pour un front pour des questions de sécurité !  
### Serveur d‘autorisation
* Malheureusement pas standardisé
* Permettrait de décharger le code de chaque service des problématique de gestion des autorisations
* (pascal) stockage de l'autorisation dans le jwt pour décharger le service d'autorisation
* Exemple de produit : 
  * [Keycloak](http://www.keycloak.org/)
    * Open source
    * Multi-tenant
    * Gestion des droits riches (profils, etc.)
    * IHM pour les gestionnaires des droits
    * Possibilité d'utiliser l'API pour enregistrer les utilisateurs (à la première utilisation du service ?) avec un profil par défaut pour amorcer la pompe 
### Serveur de MQ
* Pour la communication entre les services (toulouse, plutôt non, A utiliser pour levée des événements (compte créé, compte modifié, diplôme créé, ...))
* Questions :
  * Quel(s) moteur(s)
  * Quel(s) protocole(s)
  * Ceci suivant les usages, la charge :
    * Métier
    * Technique (log par ex.)  
## Services rendus par le Back
### Log
* Quelle librairie de log ?
* Quel mécanisme de centralisation des logs ?
### Monitoring
* [Hystrix](https://github.com/Netflix/Hystrix) ?
* [Metrics](http://metrics.dropwizard.io/) ?
* [Zipkin](http://zipkin.io/) ?
* [Zabbix](https://www.zabbix.com/) ?
* Autres ?