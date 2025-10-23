# Docker Exam

## Exo1 - Docker Compose avec Nginx et Apache

### Description
Création d'un environnement multi-services avec Docker Compose :
- **2 instances nginx** (nginx1 et nginx2)
- **1 instance Apache** (apache)

Tous les services affichent la même page HTML avec le message "Bienvenue sur mon service".

### Utilisation

```bash
cd Exo1
docker-compose up -d
```

### Accès aux services
- **nginx1** : http://localhost:30080
- **nginx2** : http://localhost:30081
- **apache** : http://localhost:30082

### Commandes utiles
```bash
# Vérifier le statut
docker-compose ps

# Arrêter les services
docker-compose down

# Voir les logs
docker-compose logs
```

## Exo2 - Dockerfile

### Utilisation

```bash
cd Exo2

# Construire l'image
docker build -t mon-image .

# Lancer le conteneur
docker run -it mon-image

# Vérifier le fichier de configuration
docker run --rm mon-image bash -c "cat /root/env"
```

### Contenu du fichier env
Le fichier `/root/env` contient :
```
KEY=12345
```
