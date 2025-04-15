Special thanks to [@Baldurrr](https://github.com/Baldurrr) (issue [#185](https://github.com/PhlexPlexico/G5V/issues/185)) for taking a look into this. The docker compose setup should allow you to replace the Caddy reverse proxy with a Traefik proxy if preferred. The following is needed.

## docker-compose.yml 
```yaml
services:
  traefik:
    image: "docker.io/traefik:v3.3.4"
    container_name: "traefik"
    hostname: traefik
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "/etc/localtime:/etc/localtime:ro"
      - type: bind
        source: ./traefik/conf/traefik.yml
        target: /traefik.yml
      - type: bind
        source: ./traefik/conf/dynamic.yml
        target: /dynamic.yml
      - type: bind
        source: ./traefik/conf/acme.json
        target: /acme.json
    environment:
      - TZ=Europe/Paris
    networks:
      - get5

networks:
  get5:
    external: true
```
You may remove the associated `caddy` tags and images in the old `docker-compose.yml` file.

## traefik.yml
```yaml
global:
  checkNewVersion: false
  sendAnonymousUsage: false

providers:
  file:
    filename: /dynamic.yml
    watch: true

api:
  dashboard: false

log:
  level: DEBUG

serversTransport:
  insecureSkipVerify: true

entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"
```

## dynamic.yml
```yaml
http:
  routers:
    get5api:
      entrypoints:
        - web
      rule: "Host(`panel.test.lan`) && PathPrefix(`/api`)"
      service: g5api-container
      middlewares:
        - strip-api
      #priority: 10

    get5view:
      entrypoints:
        - web
      rule: "Host(`panel.test.lan`) && !PathPrefix(`/api`)"
      service: g5v-container

  middlewares:
    strip-api:
      stripPrefix:
        prefixes:
          - "/api"

  services:
    g5api-container:
      loadBalancer:
        servers:
          - url: "http://g5api:3301"

    g5v-container:
      loadBalancer:
        servers:
          - url: "http://g5v:80"
```