# TP25 - Microservices Docker + Consul

<div align="center">

```
   🐳 + 🏛️ = 🚀
Docker  Consul  Production
```

### Déploiement Containerisé avec Service Discovery

</div>

---

## 🎯 Objectif

Déployer une architecture **microservices complète** avec:
- 🐳 **Docker Compose** pour l'orchestration
- 🏛️ **Consul** pour la découverte
- ⚖️ **Load Balancing** automatique

## 🏗️ Services Déployés

| Container | Image | Port | Rôle |
|-----------|-------|------|------|
| consul | consul:latest | 8500 | Discovery |
| gateway | custom | 8888 | Entry Point |
| service-client | custom | 8088 | Business Logic |
| service-voiture | custom | 8089 | Business Logic |
| mysql | mysql:8 | 3306 | Database |

## 📜 docker-compose.yml

```yaml
version: '3.8'
services:
  consul:
    image: consul:latest
    ports:
      - "8500:8500"
    command: agent -server -ui -bootstrap-expect=1 -client=0.0.0.0

  service-client:
    build: ./service-client
    depends_on:
      - consul
      - mysql
    environment:
      - SPRING_CLOUD_CONSUL_HOST=consul

  gateway:
    build: ./gateway
    ports:
      - "8888:8888"
    depends_on:
      - consul
```

## 🚀 Démarrage

```bash
# Construction et lancement
docker-compose up --build -d

# Vérifier tous les services
docker-compose ps

# Voir les logs
docker-compose logs -f gateway
```

## 🌐 Accès

| Service | URL |
|---------|-----|
| Consul UI | http://localhost:8500 |
| Gateway | http://localhost:8888 |
| Clients via GW | http://localhost:8888/clients |

## 🐛 Troubleshooting

| Problème | Solution |
|----------|----------|
| Service non enregistré | Vérifier `CONSUL_HOST` |
| Container crash | `docker-compose logs <service>` |
| Port occupé | Changer dans docker-compose.yml |

## 📸 Démonstration

![Consul Dashboard](img.png)
![Docker Containers](img_1.png)
![Services Health](img_2.png)

---
*TP25 - Production-Ready Microservices*
