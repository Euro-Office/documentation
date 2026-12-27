# Developer setup

The full {{ brand.name }} stack runs locally via the docker-compose-based
environment in
[`DocumentServer/develop/`]({{ brand.repo }}/DocumentServer/tree/main/develop).
It starts a prebuilt development image with your source tree mounted, so you
rebuild only the component you change. A paired Nextcloud instance is included
for end-to-end testing.

## Prerequisites

- Docker 24+ with Compose.
- 16 GB RAM recommended, building native core needs the most.
- Git and `make`.
- A Linux or macOS host, x86_64 or arm64.

## Clone and start

```bash
git clone --recurse-submodules {{ brand.repo }}/DocumentServer.git
cd DocumentServer/develop
docker compose pull eo
docker compose up -d eo
```

The server is ready when `curl http://localhost:8080/healthcheck` returns
`true`. Open <http://localhost:8080/example/> to create and edit a document.

## Build a change

Run the build targets inside the container. Each one builds from your source
tree, deploys the result and restarts what is needed:

```bash
docker compose exec -T eo make web-apps            # editor UI
docker compose exec -T eo make sdkjs               # editor engine
docker compose exec -T eo make server/docservice   # backend
docker compose exec -T eo make core/x2t            # document converter
```

To work on the editors without a build, serve them from source and reload the
browser after an edit:

```bash
docker compose exec -T eo make web-apps     # needed once
docker compose exec -T eo make front-dev
docker compose exec -T eo make front-prod   # back to the built editors
```

## Test with Nextcloud

The Nextcloud integration app is mounted from a clone next to `DocumentServer`.
Follow the first steps in
[`develop/README.md`]({{ brand.repo }}/DocumentServer/blob/main/develop/README.md)
to set it up, then run `make` in `DocumentServer/develop`.

| Service | Address |
|---|---|
| Document server | <http://localhost:8080/> |
| Nextcloud (admin/admin) | <http://localhost:8081/> |

PostgreSQL, Redis, RabbitMQ and nginx run inside the document server container.
The environment uses plain HTTP and is meant for development only.

## Mobile / non-localhost testing

Use `make mobile` instead of `make` to test from a phone or a separate machine.
It detects your LAN IP and prints the address to open. Run `make refresh-urls`
after your IP changed.

## More

[`develop/README.md`]({{ brand.repo }}/DocumentServer/blob/main/develop/README.md)
has the full reference: all build targets, parallel test servers, Nextcloud
versions and Redis topologies.
