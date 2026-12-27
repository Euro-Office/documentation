# Installing Euro-Office via Docker

The quickest way to run Euro-Office Document Server is via the official Docker image.

## Prerequisites

- Docker Engine 20.10 or later
- 5 GB disk space for the image
- 4 GB RAM minimum

## Quick start

```bash
docker run -d \
  --name {{ brand.package_path_name }} \
  --restart=unless-stopped \
  -p 80:80 \
  -e JWT_ENABLED=true \
  -e JWT_SECRET=at-least-32-chars-long-for-hs256 \
  ghcr.io/euro-office/documentserver:latest
```

The server is ready when the health check returns `true`:

```bash
curl http://localhost/healthcheck
```

## Image tags

| Tag | Use |
|---|---|
| `latest` | Most recent release — use in production |
| `nightly` | Nightly builds from `main` — not for production |
| `latest-dev` | Development image with build tools included |

Pin to a specific version in production:

```bash
ghcr.io/euro-office/documentserver:v9.3.1
```

## Verify with the example app

To test the editor in a browser, enable the built-in example app:

```bash
docker run -d \
  --name {{ brand.package_path_name }} \
  --restart=unless-stopped \
  -p 8080:80 \
  -e JWT_ENABLED=true \
  -e JWT_SECRET=at-least-32-chars-long-for-hs256 \
  -e EXAMPLE_ENABLED=true \
  ghcr.io/euro-office/documentserver:latest
```

Then open `http://localhost:8080/example/` in your browser.

!!! warning
    Disable `EXAMPLE_ENABLED` in production. The example app has no access control.

## Persistent data

By default, the database, the document cache, and the secrets generated on first start are
lost when the container is removed. Mount volumes to persist them:

```bash
docker run -d \
  --name {{ brand.package_path_name }} \
  --restart=unless-stopped \
  -p 80:80 \
  -e JWT_ENABLED=true \
  -e JWT_SECRET=at-least-32-chars-long-for-hs256 \
  -v /path/to/data:/var/lib/{{ brand.package_path_name }}/documentserver \
  -v /path/to/private:/var/www/{{ brand.package_path_name }}/Data \
  -v /path/to/logs:/var/log/{{ brand.package_path_name }}/documentserver \
  -v {{ brand.package_path_name }}-postgresql:/var/lib/postgresql \
  ghcr.io/euro-office/documentserver:latest
```

| Container path | Contents |
|---|---|
| `/var/lib/{{ brand.package_path_name }}/documentserver` | Cache of documents that are currently open |
| `/var/www/{{ brand.package_path_name }}/Data` | Generated secrets and run time settings, see below |
| `/var/log/{{ brand.package_path_name }}/documentserver` | Logs (optional) |
| `/var/lib/postgresql` | Bundled database, holds edits not yet saved back to the storage. Not needed with an external database (`DB_HOST`) |

Use a named volume for `/var/lib/postgresql`, not a host path: the database is created when
the image is built, and Docker copies it into an empty named volume on first start, while an
empty host directory hides it and the container exits.

The documents themselves live in the integrating application, for example Nextcloud. What
is at risk without these volumes are edits that have not been saved back yet.

Do not mount `/etc/{{ brand.package_path_name }}/documentserver`. An empty mount hides the
shipped configuration and the server does not start. The container writes `local.json` from
the environment variables on every start, so configure it through those instead.

`/var/www/{{ brand.package_path_name }}/Data` holds state the container creates at run time and is easy to
overlook, because it is a separate tree from `/var/lib/{{ brand.package_path_name }}/documentserver`:

- `runtime.json` — the administration panel password and any settings changed at run time
- `font-replacements.txt` — the [fonts to use for missing ones](../configuration/fonts.md#replacing-missing-fonts)
- `.private/jwt_secret` — only created when `JWT_SECRET` is not supplied
- `.private/secure_link_secret` — only created when `SECURE_LINK_SECRET` is not supplied
- `wopi_private.key` and `wopi_public.key` — only created when `WOPI_ENABLED=true`

Without this volume all of it is discarded when the container is recreated, and the
generated values differ on the next start. Secrets you pass in as environment variables
are not affected, but a regenerated JWT secret no longer matches the one configured in the
Nextcloud connector app, and the connection stays broken until the new value is copied
over.

## Environment variables

The most common variables are listed below. For the full set, including the
`local.json` keys each one maps to, see [Server configuration](../configuration/server.md).

| Variable | Default | Description |
|---|---|---|
| `JWT_ENABLED` | `true` | Enable JWT authentication |
| `JWT_SECRET` | — | Shared secret — set this in production |
| `JWT_HEADER` | `Authorization` | HTTP header carrying the JWT |
| `EXAMPLE_ENABLED` | `false` | Enable the built-in example app |
| `WOPI_ENABLED` | `false` | Enable WOPI protocol support |
| `ALLOW_PRIVATE_IP_ADDRESS` | `false` | Allow document server to fetch from private IPs |
| `NGINX_WORKER_PROCESSES` | `1` | Number of nginx worker processes |
| `GENERATE_FONTS` | `true` | Regenerate font cache on startup |
| `DB_HOST` | `localhost` | PostgreSQL host (for external DB) |
| `DB_NAME` | `eurooffice` | PostgreSQL database name |
| `DB_USER` | `eurooffice` | PostgreSQL user |
| `REDIS_SERVER_HOST` | `localhost` | Redis host (for external Redis) |
| `AMQP_HOST` | `localhost` | RabbitMQ host (for external RabbitMQ) |

## Updating

```bash
docker pull ghcr.io/euro-office/documentserver:latest
docker exec {{ brand.package_path_name }} documentserver-prepare4shutdown.sh
docker exec {{ brand.package_path_name }} service postgresql stop
docker stop {{ brand.package_path_name }} && docker rm {{ brand.package_path_name }}
# re-run with the same docker run command
```

`docker stop` does not save open documents. `documentserver-prepare4shutdown.sh` stops
accepting new editing sessions, disconnects everyone still editing and waits for their
documents to be saved back to the storage. It always waits at least 30 seconds. With the default
settings it gives up if saving has not finished after about 30 minutes, and it prints
`Done` in either case.

The bundled PostgreSQL runs outside the container's process supervisor, so `docker stop`
kills it instead of shutting it down. The next start then runs crash recovery, and on slow
storage that can take longer than the 60 second start timeout, which leaves the container
in a restart loop ([DocumentServer#476]({{ brand.repo }}/DocumentServer/issues/476)).
Stopping it with `service postgresql stop` first avoids this. Skip that step when you use
an external database (`DB_HOST`).

## Uninstalling

```bash
docker stop {{ brand.package_path_name }}
docker rm {{ brand.package_path_name }}
docker rmi ghcr.io/euro-office/documentserver:latest
```
