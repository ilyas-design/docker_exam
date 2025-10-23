# Exo1 - Docker Compose avec Nginx et Apache

## Structure

```
Exo1/
├── docker-compose.yml
├── index.html
└── README.md
```

## Description

Ce projet utilise Docker Compose pour créer 3 services web :
- **2 instances nginx** (nginx1 et nginx2)
- **1 instance Apache** (apache)

Tous les services affichent la même page HTML avec le message "Bienvenue sur mon service".

## Utilisation

### Démarrer les services

```bash
docker-compose up -d
```

### Arrêter les services

```bash
docker-compose down
```

### Vérifier le statut des conteneurs

```bash
docker-compose ps
```

## Accès aux services

Les services sont accessibles sur les ports suivants :

- **nginx1** : http://localhost:30080
- **nginx2** : http://localhost:30081
- **apache** : http://localhost:30082

## Configuration

### Ports utilisés
- nginx1 : 30080 → 80
- nginx2 : 30081 → 80
- apache : 30082 → 80

### Volumes
Le fichier `index.html` est monté dans chaque conteneur :
- **nginx** : `/usr/share/nginx/html/index.html`
- **apache** : `/usr/local/apache2/htdocs/index.html`

## Commandes utiles

- **Voir les logs** : `docker-compose logs`
- **Redémarrer un service** : `docker-compose restart nginx1`
- **Voir les images utilisées** : `docker images`
- **Nettoyer les conteneurs** : `docker-compose down --volumes --remove-orphans`

## Test des services

### Avec curl
```bash
curl http://localhost:30080
curl http://localhost:30081
curl http://localhost:30082
```

### Avec PowerShell (Windows)
```powershell
Invoke-WebRequest -Uri http://localhost:30080
Invoke-WebRequest -Uri http://localhost:30081
Invoke-WebRequest -Uri http://localhost:30082
```

## Contenu de la page

La page `index.html` contient :
- Un message de bienvenue stylisé
- Un design simple et responsive
- Le texte "Bienvenue sur mon service"
