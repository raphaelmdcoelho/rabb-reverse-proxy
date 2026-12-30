# rabb-reverse-proxy

The one Caddy on the VPS. It owns ports 80 and 443, gets the HTTPS certificates, and sends each hostname to an app. The apps (EShelf, Garmr, Physcal) run their own containers, publish no ports and join the shared Docker network `edge`.

```
internet -> Caddy (80, 443) -> edge network -> eshelf-web:80   (eshelf.rabb.com.br)
                                            -> garmr:3000      (auth.rabb.com.br; rabb.com.br redirects here)
                                            -> novidades-web:80 (rabb.com.br/novidades)
                                            -> physcal:3000    (physcal.rabb.com.br)
                                            -> pull-binder:3000 (pullbinder.rabb.com.br)
                                            -> frozen-web:80   (port 8080, plain HTTP)
```

## Files

- `docker-compose.yml`: Caddy, the `edge` network, and a volume for certificates.
- `Caddyfile`: only imports `sites/*.caddy`.
- `sites/<app>.caddy`: one file per app. The hostnames come from `.env`.
- `sites/root.caddy`: the bare domain.
- `.env`: `ESHELF_DOMAIN`, `GARMR_DOMAIN`, `ROOT_DOMAIN`, `PHYSCAL_DOMAIN`, `PULLBINDER_DOMAIN`. Copy `.env.example`. Not committed.

## Add an app

1. In the app's compose file, drop any Caddy and published ports, and join `edge` with a unique alias:

   ```yaml
   services:
     web:
       networks:
         default:
         edge:
           aliases: [myapp-web]
   networks:
     edge:
       external: true
   ```

2. Add `sites/myapp.caddy`:

   ```
   {$MYAPP_DOMAIN} {
   	reverse_proxy myapp-web:80
   }
   ```

3. Add `MYAPP_DOMAIN` to `.env` and `.env.example`, and a DNS record for it pointing at the VPS.
4. On the VPS, add `MYAPP_DOMAIN` to `/opt/rabb-reverse-proxy/.env` **and recreate the container**: `cd /opt/rabb-reverse-proxy && docker compose up -d --force-recreate caddy`. Caddy reads `.env` only when its container is created, so a reload alone (and the deploy's `docker compose up -d`) leaves the new variable empty and fails with `server block without any key`. The old config keeps running meanwhile. Recreating restarts the proxy for a few seconds; certificates live in the `caddy-data` volume and are not asked for again.
5. Merge the change, or reload (below).

## Deploy on the VPS

Every push to `main` deploys through GitHub Actions (`.github/workflows/deploy.yml`): it copies `Caddyfile`, `docker-compose.yml` and `sites/` to `/opt/rabb-reverse-proxy`, runs `docker compose up -d`, then reloads Caddy. The reload validates first, so an invalid config fails the job and the old one keeps running. The workflow can also be run by hand from the Actions tab.

First time, on the VPS (the repo is not cloned there; the workflow delivers the files):

```sh
docker network create edge          # skip if it exists (EShelf's CI creates it too)
mkdir -p /opt/rabb-reverse-proxy && cd /opt/rabb-reverse-proxy
printf 'ESHELF_DOMAIN=...\nGARMR_DOMAIN=...\nROOT_DOMAIN=...\nPHYSCAL_DOMAIN=...\n' > .env   # same keys as .env.example; never overwritten by the deploy
```

In this repo's GitHub settings add the secrets `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `VPS_USER`, `VPS_HOST` and `VPS_PORT` (the same ones EShelf uses).

A change to `.env` is made by hand on the VPS, then `docker compose up -d` there.

## Moving EShelf and Garmr onto it (once)

Until now EShelf's own Caddy holds ports 80 and 443, so this proxy cannot start while it does. Expect a minute or two of downtime for EShelf.

1. Prepare: create `/opt/rabb-reverse-proxy/.env` and add the repo's secrets (above), make sure `docker network create edge` has been done. Add the DNS record for `GARMR_DOMAIN`.
2. Merge the EShelf change (its CI redeploys; the new `web` container no longer publishes 80/443). EShelf is down from here.
3. Run the Deploy workflow of this repo (Actions tab, or push to `main`). Caddy asks Let's Encrypt for new certificates (the old ones lived in EShelf's `caddy` volume), which takes a few seconds.
4. Check `https://<ESHELF_DOMAIN>`, and port 8080 for the frozen snapshot.
5. Start Garmr from its repo (`docker compose up -d`) and check `https://<GARMR_DOMAIN>/health`.
6. Once everything works, remove EShelf's old volume: `docker volume rm eshelf_caddy`.

## Things to know

- Every container on `edge` can reach every other one. Garmr trusts one proxy hop for the client IP (`X-Forwarded-For`), so a container on `edge` that calls `garmr:3000` directly could fake an IP. Only put apps you control on `edge`.
- Port 8080 serves the frozen snapshot over plain HTTP, as it did before.
- The files in `sites/` are the whole routing config, so back this repo up with the apps.
