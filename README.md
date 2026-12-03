# NoteHarbor

NoteHarbor (formerly NoteSpace) is a note-taking application available as a public web deployment on Render and for local deployment using Docker. This guide covers setup, daily usage, application updates, and persistent data storage on Windows.

## Live application

**Public demo:** [https://noteharbor.onrender.com/](https://noteharbor.onrender.com/)

**Local Docker deployment:** [http://localhost:3000](http://localhost:3000) (requires a running local container).

The public deployment and local Docker installation are separate environments. Do not assume their notes or databases are synchronized. Use non-sensitive sample notes in the public demo unless authentication and access controls have been verified.

## 1. Prerequisites

- Docker Desktop installed and running.
- Windows PowerShell.
- The complete NoteHarbor source code, including the Dockerfile.

## 2. Project directory

If you have already renamed the inner project folder to `NoteHarbor`, run:

```powershell
cd "C:\Users\HP\Downloads\Telegram Desktop\NoteSpace\NoteHarbor"
```

If you have not renamed the folder, use the original path instead:

```powershell
cd "C:\Users\HP\Downloads\Telegram Desktop\NoteSpace\NoteSpace"
```

Run the build commands from the directory containing the Dockerfile, not from the `backend` subdirectory.

```powershell
Test-Path .\Dockerfile
```

The result should be `True`.

## 3. Migrate an existing NoteSpace installation

Skip this section if the existing Docker resources have already been renamed or if this is a fresh installation.

Check the current container and its volume mount:

```powershell
docker ps -a
docker inspect notespace --format '{{json .Mounts}}'
```

Confirm the existing data is backed up and that `notespace-data` is mounted at `/app/backend/data`.

Rename the existing container and add the new image tag:

```powershell
docker rename notespace noteharbor
docker tag notespace:latest noteharbor:latest
```

These commands do not recreate the container or rename the data volume. The new image tag does not modify the application branding inside the image.

## 4. First-time Docker installation

For a fresh installation only, build the image from the project root:

```powershell
docker build -t noteharbor:latest .
```

After the build succeeds, create and start the container:

```powershell
docker run -d --name noteharbor `
  -p 127.0.0.1:3000:3000 `
  -v notespace-data:/app/backend/data `
  noteharbor:latest
```

Open [http://localhost:3000](http://localhost:3000).

Docker creates the named volume automatically if it does not exist. No host data folder needs to be created manually. The port is bound to localhost for local use.

## 5. Daily usage

```powershell
# Start an existing stopped container
docker start noteharbor

# Stop the container
docker stop noteharbor

# Restart the container
docker restart noteharbor
```

No rebuild is required for ordinary daily usage.

## 6. Deploy application updates

From the project root, build the updated image:

```powershell
docker build -t noteharbor:latest .
```

Confirm the build succeeded, back up important data, and verify the existing container's volume mount before removing it. Then run:

```powershell
docker stop noteharbor
docker rm noteharbor

docker run -d --name noteharbor `
  -p 127.0.0.1:3000:3000 `
  -v notespace-data:/app/backend/data `
  noteharbor:latest
```

If the container does not exist yet, skip the stop and remove commands. Open the application and verify that existing notes remain accessible.

## 7. Persistent data storage

| Configuration | Value |
| --- | --- |
| Application | NoteHarbor |
| Docker image | `noteharbor:latest` |
| Docker container | `noteharbor` |
| Host port | `3000` (localhost) |
| Docker volume | `notespace-data` |
| Container data directory | `/app/backend/data` |

The existing `notespace-data` volume name is intentionally retained to avoid disconnecting the application from existing notes. Files written to the mounted directory persist when the container is stopped, restarted or replaced using the same volume.

**Important:** Do not delete the existing volume unless you intend to delete its contents. A volume is not a backup. The intended backend storage path must be verified against the application source; files written outside the volume may be lost when the container is removed.

## 8. Troubleshooting and verification

```powershell
# Check container status
docker ps -a --filter name=noteharbor

# View recent application logs
docker logs --tail 100 noteharbor

# List volumes
docker volume ls

# Inspect persistent storage
docker volume inspect notespace-data

# Verify the container mount
docker inspect noteharbor --format '{{json .Mounts}}'

# Check HTTP availability
Invoke-WebRequest -Uri http://localhost:3000
```

To verify data persistence, create a disposable test note, restart the application, and confirm the note remains accessible. After backing up important data, repeat the check following a container replacement with the same volume.

## 9. References

- [Docker documentation](https://docs.docker.com/)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
