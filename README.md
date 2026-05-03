# TechRetail - Infraestructura Docker Swarm

Proyecto de infraestructura como código (IaC) para la modernización de TechRetail. Este despliegue utiliza Docker Swarm para garantizar alta disponibilidad, escalabilidad y seguridad.

## Arquitectura
- **Orquestador:** Docker Swarm
- **Frontend:** Nginx (3 réplicas)
- **Backend:** Node.js (2 réplicas)
- **Base de Datos:** MySQL (con volúmenes persistentes)
- **Caché:** Redis
- **Seguridad:** Docker Secrets para credenciales de base de datos.

## Despliegue
1. Inicializar el clúster:
   `docker swarm init --advertise-addr <IP_MANAGER>`
2. Crear secreto de seguridad:
   `echo "TechRetail2026!" | docker secret create db_password -`
3. Desplegar servicios:
   `docker stack deploy -c docker-compose.yml techretail`

## Escalabilidad
Para escalar el frontend durante campañas de alto tráfico:
`docker service scale techretail_frontend=5`
