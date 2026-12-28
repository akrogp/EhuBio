# DUBase with Docker Compose (WildFly 26 + MySQL 8.4)

    cd docker
    cp .env.example .env    # if there is no .env yet; set the passwords
    docker compose up -d --build

The application is served at <http://localhost:8080/dubase/>.

## User

The application runs inside the container as `APP_UID` (1000 by default). It is
applied when the image is built, so after changing it in `.env` rebuild:

    docker compose up -d --build

Also fix the owner or permissions of any existing volumes or folders that the
application uses.

## Reverse proxy

The port is only published on `127.0.0.1`. HTTPS is handled by a reverse proxy
running on the host, for example with nginx:

    location /dubase/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

## Database

The first start loads `../db/dubase.sql.gz` (not tracked in git) into the
`db-data` volume. To load another gzipped dump, set `DUBASE_DUMP` in `.env` and
recreate the volume. **This deletes the current database:**

    docker compose down -v
    docker compose up -d

The dump must be readable by the MySQL user inside the container (uid 999):

    setfacl -m u:999:r ../db/<dump>.sql.gz

If loading fails, the volume is left empty and is not loaded again: fix the
problem and run `docker compose down -v` before retrying.

Backup:

    docker compose exec -T db sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" --no-tablespaces Dubase' | gzip > backup.sql.gz

The passwords in `.env` are only applied when the volume is created.

## Notes

- Experiment files are read from `DUBASE_DATA` (read only). It must be readable
  by `APP_UID`.
- Submissions are emailed through `smtp.ehu.es:25`, which must be reachable from
  the container.
