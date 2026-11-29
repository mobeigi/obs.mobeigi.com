# obs.mobeigi.com
Observability hub for services hosted by Mo Beigi.

## Run with Docker

With Docker and the Docker Compose plugin installed, run from the repository root:

```sh
docker compose up -d
```

Open http://localhost:8080. nginx serves `html` from a read-only mount,
so changes to the website files do not require rebuilding an image.

To stop the site:

```sh
docker compose down
```

The links to `/grafana`, `/prometheus`, `/pushgateway`, and `/alertmanager`
require those services to be routed separately; this Compose setup only serves
the static webpage.
