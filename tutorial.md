# Paso 1: Copiar el enlace del repositorio
https://github.com/echtelerp/IoT-Stack-tutorial

# Paso 2: Clonar el repositorio en la Raspberry Pi
Primero instala Git en la Raspberry Pi y conectate por SSH:

> ssh pi@dockerPi

Despues instala Git:

> sudo apt-get update
> sudo apt-get install -y git

Ahora clona el repositorio en el directorio actual (normalmente el home):

> git clone https://github.com/echtelerp/IoT-Stack-tutorial.git

Revisa los archivos:

> ls -la

Entra a la carpeta clonada:

> cd IoT-Stack-tutorial

Y vuelve a revisar la estructura:

> ls -la

# Paso 3: Revisar la estructura del proyecto
La idea es usar una carpeta por servicio (por ejemplo nodered, grafana, mosquitto, influx, etc.).

Dentro de cada carpeta hay un Dockerfile. En el caso mas simple, solo se define una imagen base:

> FROM ...

Las imagenes base se buscan en Docker Hub:
https://hub.docker.com

En este tutorial se usan estas referencias:

Grafana: https://hub.docker.com/r/grafana/grafana
Node-RED: https://hub.docker.com/r/nodered/node-red
MQTT Broker (Mosquitto): https://hub.docker.com/_/eclipse-mosquitto
InfluxDB: https://hub.docker.com/_/influxdb

# Paso 4: Entender docker-compose.yaml
En el archivo compose, cada contenedor esta definido como un servicio.

- networks permite que los contenedores se comuniquen entre si.
- volumes permite persistir datos aunque el contenedor se reinicie.
- ports define que puertos del host se publican hacia cada contenedor.

Como cada servicio tiene su propio Dockerfile, se usa build para construir imagenes personalizadas.

# Paso 5: Levantar y probar el stack
Inicia todos los servicios:

> docker-compose up -d

Verifica que esten corriendo:

> docker ps

Prueba en el navegador:

> http://dockerPi:1880  (Node-RED)
> http://dockerPi:3001  (Grafana)

# Paso 6: Detener y limpiar recursos
Para detener el stack:

> docker-compose down

Para limpiar recursos que ya no uses:

> docker volume prune
> docker image prune
> docker network prune

Documentacion oficial de Docker:
http://docs.docker.com

