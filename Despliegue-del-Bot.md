# Despliegue del Bot

PartesBot se puede desplegar fácilmente utilizando Docker, lo que permite una instalación rápida y una ejecución en un entorno controlado y replicable. A continuación, se detallan los pasos necesarios para desplegar el bot utilizando Docker y Docker Compose.

## Requisitos 
Docker: Asegúrate de tener instalado Docker en tu sistema. Puedes descargarlo e instalarlo desde [Docker Official Website](https://www.docker.com/).

Docker Compose: Es necesario para manejar la configuración del contenedor. Generalmente, Docker Compose ya viene incluido con la instalación de Docker Desktop, pero puede instalarse por separado si es necesario.

## Archivo docker-compose.yml

El siguiente archivo docker-compose.yml configura el servicio para ejecutar PartesBot como un contenedor Docker:
```yaml
version: '3'
services:
  partesbot:
    container_name: PartesBot
    restart: unless-stopped
    environment:
      - TZ=Europe/Madrid
      - TOKEN=[your_token_bot]
      - CHATID=[your_chat_id_bot]
    volumes:
      - ~/Config:/Config
      - ~/Documents:/Documents
    image: truha/partesbot:latest
```

### Variables de Entorno

* `TZ=Europe/Madrid`: Define la zona horaria del contenedor, en este caso, configurada a la zona de Madrid.
* `TOKEN`: El token de tu bot de Telegram, que permite la autenticación y conexión con el bot. Debe ser reemplazado por tu token específico.
* `CHATID`: El ID del chat de Telegram en el que el bot operará. Este valor debe ser ajustado al chat correspondiente.

### Volúmenes

* `/Config`: Monta un volumen local que almacena los archivos de configuración, como config.json, permitiendo que estos se mantengan persistentes y accesibles fuera del contenedor.
* `/Documents`: Carpeta local donde se guardan los archivos de registro generados por el bot, asegurando que los datos de registro se mantengan incluso si el contenedor se reinicia o actualiza.
