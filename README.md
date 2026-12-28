# immich-quadlet

Podman Quadlet units for running [Immich](https://immich.app), adapted from Immich's official
[`docker-compose.yml`](https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml).
Immich doesn't provide official Quadlet units.

## Reference

- [jbtrystram/immich-podman-systemd](https://github.com/jbtrystram/immich-podman-systemd): a community-maintained
  Quadlet setup with a similar design. Useful for comparing changes, and for rootless and GPU machine learning examples.
- [Immich releases](https://github.com/immich-app/immich/releases)

## Upgrading from v3 to v4

Based on the [Immich v4 migration guide](https://immich.app/blog/v4-migration) and the
[Postgres image README](https://github.com/immich-app/base-images/tree/main/postgres).
These steps also upgrade Postgres 14 to 19. They assume a rootful install in `/etc/containers/systemd`,
and `postgres` as the database user.

The database upgrade makes a full copy, so check that there is enough free space next to `/opt/immich/postgres`.
Update mobile apps to v3 or later first.

1. Back up the database while v3 is still running, and check that the file isn't empty:

   ```bash
   sudo podman exec immich_postgres pg_dumpall --clean --if-exists --username=postgres | gzip > immich-v3.sql.gz
   ```

2. Pull the images first, so that a slow download can't hit the systemd start timeout:

   ```bash
   sudo podman pull ghcr.io/immich-app/immich-server:v4 ghcr.io/immich-app/immich-machine-learning:v4 ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade ghcr.io/immich-app/postgres:19-vectorchord1.5.0
   ```

3. Stop Immich:

   ```bash
   sudo systemctl stop immich-pod.service
   ```

4. Install the units from this repo:

   ```bash
   sudo cp *.container *.pod /etc/containers/systemd/
   ```

5. In the installed copy only, switch the database to the one-time `-upgrade` image:

   ```bash
   sudo sed -i '/^Image=/s/$/-upgrade/' /etc/containers/systemd/immich-database.container
   ```

6. Start Immich:

   ```bash
   sudo systemctl daemon-reload && sudo systemctl start immich-pod.service
   ```

7. Watch for `Major upgrade 14 -> 19 complete`, then `database system is ready to accept connections`:

   ```bash
   sudo journalctl -f -u immich-database.service
   ```

   The server may log connection errors until then. If it gave up, run
   `sudo systemctl reset-failed immich-immich-server.service`, then
   `sudo systemctl start immich-immich-server.service`.

8. Check that photos load and smart search returns results. Then go back to the regular database image:

   ```bash
   sudo cp immich-database.container /etc/containers/systemd/ && sudo systemctl daemon-reload && sudo systemctl restart immich-pod.service
   ```

9. The old database is kept in `/opt/immich/postgres/14.bak`. Delete it once you're happy with v4.

### Rolling back

Changes made in Immich after the upgrade are lost from the database.

1. Stop `immich-pod.service`.
2. Move `/opt/immich/postgres/19` out of that folder, then move the contents of `14.bak` back into `/opt/immich/postgres`.
3. Install the v3 units from this repo's history, run `systemctl daemon-reload` and start `immich-pod.service`.
