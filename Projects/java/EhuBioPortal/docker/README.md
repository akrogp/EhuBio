# EhuBio Portal with Docker Compose (WildFly 26)

    cd docker
    cp .env.example .env    # optional, only to change the defaults
    docker compose up -d --build

The application is served at <http://localhost:8080/>.

## Data

`projects.json` and `papers.json` are read from `PORTAL_DATA` (read only,
`/media/data/EhuBio` by default). They must be readable by `APP_UID`. Changes to
`projects.json` are visible on the next page load. `papers.json` is only the
initial list of publications: it is then refreshed in memory from ORCID, so the
container needs outgoing HTTPS access to `pub.orcid.org`.

## User

The application runs inside the container as `APP_UID` (1000 by default). It is
applied when the image is built, so after changing it in `.env` rebuild:

    docker compose up -d --build

## Reverse proxy

The port is only published on `127.0.0.1`. HTTPS is handled by a reverse proxy
running on the host, for example with nginx:

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
