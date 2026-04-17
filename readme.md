# IoT Stack Tutorial

Este proyecto contiene un stack con Docker para probar servicios de IoT como Node-RED, Grafana, InfluxDB, Mosquitto, PostgreSQL y pgAdmin.

Video de referencia:
https://youtu.be/mzYdsPUI1TA

## Requisitos

- Docker instalado
- Docker Compose instalado
- Acceso a la Raspberry Pi o al equipo donde se ejecutara el stack

## Estructura

- `nodered/`: Dockerfile para Node-RED
- `grafana/`: Dockerfile para Grafana
- `influx/`: Dockerfile para InfluxDB
- `mosquitto/`: Dockerfile para Mosquitto
- `postgres/`: Dockerfile para PostgreSQL
- `pgadmin/`: Dockerfile para pgAdmin

## Iniciar el stack

Desde la carpeta `iot-stack` ejecuta:

```bash
docker-compose up -d
```

## Verificar servicios

Comprueba que los contenedores esten activos:

```bash
docker ps
```

## Acceso a los servicios

- Node-RED: http://localhost:1880
- Grafana: http://localhost:3001
- pgAdmin: http://localhost:5050

## Detener el stack

```bash
docker-compose down
```

## Limpiar recursos no usados

```bash
docker volume prune
docker image prune
docker network prune
```

## Notas

- Grafana usa el puerto 3001 en el host para evitar conflictos con otros servicios que ya ocupan 3000.
- Si PostgreSQL reinicia, revisa que la imagen y los datos persistidos sean compatibles.
