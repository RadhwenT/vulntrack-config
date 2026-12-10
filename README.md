# vulntrack-config

Dépôt de configuration centralisée du projet [VulnTrack](https://github.com/RadhwenT/vulntrack), lu par le **Config Server** (Spring Cloud Config, backend Git).

- `application.properties` : configuration commune à tous les micro-services (adresse d'Eureka)
- `ActifService.properties` / `VulnerabiliteService.properties` : connexion MySQL / MongoDB
- `DiscoveryService.properties` : configuration d'Eureka
- `ProxyService.properties` : port et routage automatique de l'API Gateway

Ce dépôt est intégré au projet principal comme sous-module : `git clone --recurse-submodules https://github.com/RadhwenT/vulntrack.git`.
