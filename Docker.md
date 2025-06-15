Execute-Sync is [available as a Docker image](https://github.com/afenav/execute-sync/pkgs/container/execute-sync) which is the preferred mechanism for running it, if available.

Assuming you've defined the necessary variables in a local `.env` file, you can easily start Execute Sync in sync mode where it will periodically, and efficiently, push changes from Execute into the target database.

**NOTE that the sync high-water mark is stored in `/var/run/execute-sync`, and it's usually a good idea to mount a volume to that location to preserve state across runs.**

Running Execute-Sync can be as easy as...

```
docker run --rm -it --env-file .env ghcr.io/afenav/execute-sync 
```

Better yet, mount `/var/run/execute-sync` to a local folder so that state is preserved across runs.

```
mkdir -p state && chown 6001:6001
docker run --rm -it --env-file .env -v ./state:/var/run/execute-sync ghcr.io/afenav/execute-sync 
```

Similarly, you could do the same with Docker Compose.

```docker
services:
  sync:
    image: ghcr.io/afenav/execute-sync:${TAG:-latest}
    environment:
      - EXECUTESYNC_DATABASE_TYPE="Snowflake"
      - EXECUTESYNC_DATABASE_DSN="...."
      - EXECUTESYNC_EXECUTE_URL="https://...."
      - EXECUTESYNC_EXECUTE_APIKEY_ID="123"
      - EXECUTESYNC_EXECUTE_APIKEY_SECRET="456"
      - EXECUTESYNC_WAIT=600
    volumes:
      - syncstate:/var/run/execute-sync
    restart: unless-stopped

volumes:
  syncstate:
```

Or you can rely on the .env file.

```docker
services:
  sync:
    image: ghcr.io/afenav/execute-sync:${TAG:-latest}
    env_file:
      - .env
    volumes:
      - syncstate:/var/run/execute-sync
    restart: unless-stopped

volumes:
  syncstate:
```

To run a different command than the default `sync`, you can specify it like so

```
docker run --rm -it --env-file .env ghcr.io/afenav/execute-sync push -f

or

docker run --rm -it --env-file .env ghcr.io/afenav/execute-sync create_views
```