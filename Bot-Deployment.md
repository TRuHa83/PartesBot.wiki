PartesBot can be easily deployed using Docker, allowing for quick installation and execution in a controlled and replicable environment. Below are the steps necessary to deploy the bot using Docker and Docker Compose.

## Requirements 
**Docker**: Ensure that Docker is installed on your system. You can download and install it from the [Docker Official Website](https://www.docker.com/).

**Docker Compose**: Necessary for managing container configuration. Docker Compose is typically included with Docker Desktop, but can be installed separately if needed.

## `docker-compose.yml` File

The following `docker-compose.yml` file configures the service to run PartesBot as a Docker container:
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
      - INTRA_USER=[your_user_intratime]
      - INTRA_PASS=[your_pass_intratime]
      - LATITUDE=[your_latitude]
      - LONGITUDE=[your_longitude]
    volumes:
      - ~/Config:/Config
      - ~/Documents:/Documents
    image: truha/partesbot:latest
```

### Environment Variables

* `TZ=Europe/Madrid`: Defines the timezone of the container, set to Madrid's timezone in this case.
* `TOKEN`: The token for your Telegram bot, which allows authentication and connection with the bot. Replace this with your specific token.
* `CHATID`: The Telegram chat ID where the bot will operate. This value should be adjusted to the relevant chat.
* `INTRA_USER`: Your Intratime login (username or email) used to start the session.
* `INTRA_PASS`: Your Intratime password for the session.
* `LATITUDE`: Decimal latitude of the location where the check-in/out will be made (e.g., 40.4168 for central Madrid).
* `LONGITUDE`: Decimal longitude of that location (e.g., -3.7038).

### Volumes

* `/Config`: Mounts a local volume that stores configuration files, such as `config.json`, ensuring they remain persistent and accessible outside of the container.
* `/Documents`: Local folder where the bot's generated log files are stored, ensuring that log data is retained even if the container is restarted or updated.
