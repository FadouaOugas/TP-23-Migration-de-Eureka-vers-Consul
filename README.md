# Architecture Microservices avec Consul

Projet refactorisé et personnalisé - Configuration Docker pour une architecture microservices avec découverte de services via Consul.

## Description

Ce projet implémente une architecture microservices utilisant Consul comme registre de services. Il comprend plusieurs services interconnectés pour la gestion de clients et de véhicules.

## Stack Technique

- **Spring Cloud Gateway** - Passerelle API
- **Spring Cloud Consul** - Découverte de services
- **MySQL** - Base de données relationnelle
- **Docker** - Conteneurisation et orchestration
- **Docker Compose** - Orchestration multi-conteneurs

## Services

- **Consul** - Registre de services et découverte
- **MySQL** - Base de données
- **Service Client** - API de gestion des clients
- **Service Voiture** - API de gestion des véhicules
- **Gateway** - Passerelle API centralisée

## Installation

### Prérequis

- Docker
- Docker Compose

### Démarrage

```bash
docker-compose up -d
```

## Ports

| Service | Port |
|---------|------|
| Consul UI | 8500 |
| MySQL | 3309 |
| Service Client | 8088 |
| Service Voiture | 8082 |
| Gateway | 8888 |

## Utilisation

Une fois les services démarrés, vous pouvez :

- Accéder à l'interface Consul UI : http://localhost:8500
- Accéder aux services via la Gateway : http://localhost:8888
- Les routes disponibles :
  - `/clients/**` - Routé vers le Service Client
  - `/voitures/**` - Routé vers le Service Voiture

## Arrêt

```bash
docker-compose down
```

## Auteur

Fadoua Ougas
