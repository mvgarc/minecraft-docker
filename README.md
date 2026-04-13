# Minecraft Server con Docker

Este proyecto levanta un servidor de Minecraft usando Docker.

## Ejecutar

```bash
docker-compose up -d
```

# Conectarse

Abre Minecraft:

- Multiplayer
- Add Server
- Introduce:
```bash
     IP: localhost:25565 
```
y si gustas conectarse con otra persona que esta en tu misma red, le facilitas tu ip y le añades el puerto... así ambos pueden jugar (Ejemplo: 192.168.X.XXX:25565). Si quieres jugar con personas que están lejos... Utilizar ngrok:

- Instalar ngrok
```bash
https://ngrok.com/
```
- Ejecutar túnel
```bash
ngrok tcp 25565
```

Te dará algo así:

```bash 
tcp://0.tcp.ngrok.io:12345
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

<img width="1920" height="991" alt="image" src="https://github.com/user-attachments/assets/3033b15b-67e4-4d81-98f5-86658878dbec" />

<img width="1920" height="991" alt="image" src="https://github.com/user-attachments/assets/e9071690-312c-487d-903d-6f3f58eed7e2" />

