# Minecraft Server con Docker

Este proyecto levanta un servidor de Minecraft usando Docker.

## Ejecutar

```bash
docker-compose up -d
```

# Conectarse

```bash
     IP: localhost:25565 
```

# Configuración
```bash
    Tipo: Vainilla
    RAM: 1GB
```
# Requisitos
- Docker
- Docker Compose

# Script: Backup automático

`scripts/backup.sh`

```bash
    #!/bin/bash
    DATE=$(date +"%Y-%m-%d_%H-%M")
    tar -czvf backup_$DATE.tar.gz ./data
    echo "Backup creado: backup_$DATE.tar.gz"
```