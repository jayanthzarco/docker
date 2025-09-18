# AYON Docker Migration Guide

This document explains how to migrate AYON’s Docker setup (including Postgres, Redis, Server, and Workers) from one machine/server to another.

---

##  Migration Steps

### 1. Save Docker Images
On the **source machine**, export all images you want to migrate:

```
docker save -o ayon_server_backup_image.tar ynput/ayon-server:latest
docker save -o ayon_worker_backup_image.tar ynput/ayon-worker:latest
docker save -o ayon_postgres_backup_image.tar postgres:15
docker save -o ayon_redis_backup_image.tar redis:7
```

### 2. Save the Docker Volumes

#### list all the docker volumes

```
docker volume ls
```
### 3. backup each volume
do this for each required volumes (Postgres, Redis, Server configs, etc).
```
docker run --rm -v <VOLUME_ID>:/volume -v $(pwd):/backup alpine sh -c "cd /volume && tar -czf /backup/<VOLUME_ID>_backup.tar.gz ."
```

### 4. Load all the files into new server
copy the exported .tar and .tar.gx files to new machine

```
scp *.tar *.tar.gz user@NEW_SERVER:/home/user/ayon_backup/
```

### 5. Load Docker Images on New Server
On the **target machine** load all previously saved images

```
docker load -i <backup_image.tar>
```
### 6. Restore Volumes
```
sudo docker volume create <VOLUME_ID>
```
then restore data into it
```
sudo docker run --rm -v <VOLUME_ID>:/volume -v $(pwd):/backup alpine sh -c "cd /volume && tar -xzf /backup/<VOLUME_ID>_backup.tar.gz"
```

### 7. Verify Setup 
```
docker compose up -d
```
### 8. Check the logs
```
docker compose logs -f
```
