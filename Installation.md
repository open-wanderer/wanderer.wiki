# Installation

wanderer consists of three components: 
1. the frontend written in [SvelteKit](https://github.com/sveltejs/kit)
2. the backend, a custom [PocketBase](https://github.com/pocketbase/pocketbase) fork
3. the index, a standard [meilisearch](https://github.com/meilisearch/meilisearch) application

You can install these components in two ways.

## Docker
`
This is the easiest and most convenient way to install wanderer. In the root directory, you will find a [docker-compose.yml](https://github.com/Flomp/wanderer/blob/main/docker-compose.yml) file that will install all necessary components. 

```docker-compose
version: '3'

x-common-env: &cenv
  MEILI_URL: http://search:7700
  MEILI_MASTER_KEY: CHANGE_ME!

services:
  search:
    container_name: wanderer-search
    image: getmeili/meilisearch:v1.6.2
    environment:
      <<: *cenv
      MEILI_NO_ANALYTICS: true
      MEILI_HTTP_PAYLOAD_SIZE_LIMIT: 150 Mb
    ports:
      - 7700:7700
    networks:
      - wanderer
    volumes:
      - ./data/data.ms:/meili_data/data.ms

    restart: unless-stopped
  db:
    container_name: wanderer-db
    build: ./db
    depends_on:
      search:
        condition: service_started
    environment:
      <<: *cenv
    ports:
      - "8090:8090"
    networks:
      - wanderer
    restart: unless-stopped
    volumes:
      - ./data/pb_data:/pb_data
  web:
    container_name: wanderer-web
    build: ./web
    depends_on:
      db:
        condition: service_started
    environment:
      <<: *cenv
      ORIGIN: http://<URL where wanderer is reachable>
      PUBLIC_POCKETBASE_URL: http://db:8090
    ports:
      - "3000:3000"
    networks:
      - wanderer
    restart: unless-stopped

networks:
  wanderer:
    driver: bridge
```
### Networking
All three components must be on the same network for wanderer to function properly. This is the case in the default configuration shown above. However, if you run wanderer behind a proxy like traefik, please ensure all three components can communicate.
Notice that you must set the `ORIGIN` environment variable for the web service to the public IP or hostname including the port that wanderer is reachable at. Otherwise, you will see wanderer's frontend throw an `Cross-site POST form submissions are forbidden` error.

### Volumes
By default, wanderer uses two volumes. One for meilisearch indices and one for all pocketbase data. In the default configuration, the data is stored in volumes. However, if you prefer to use bind mounts you can simply adapt the configuration accordingly.

### Environment
The default configuration contains all necessary environment variables. However, there are more options that allow you to modify how the backend and index operate. For more details, you can take a look at the respective section of the documentation.