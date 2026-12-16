# rabb-reverse-proxy

The one Caddy on the VPS. It owns ports 80 and 443, gets the HTTPS certificates, and sends each hostname to an app. The apps (EShelf, Garmr) run their own containers, publish no ports and join the shared Docker network `edge`.

```
internet -> Caddy (80, 443) -> edge network -> eshelf-web:80   (rabb.com.br)
                                            -> garmr:3000      (auth.rabb.com.br)
                                            -> frozen-web:80   (port 8080, plain HTTP)
```

## Files

- `docker-compose.yml`: Caddy, the `edge` network, and a volume for certificates.
- `Caddyfile`: only imports `sites/*.caddy`.
- `sites/<app>.caddy`: one file per app. The hostnames come from `.env`.
- `.env`: `ESHELF_DOMAIN`, `GARMR_DOMAIN`. Copy `.env.example`. Not committed.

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
4. Reload (below).

## Deploy on the VPS

First time:

```sh
docker network create edge          # skip if it exists (EShelf's CI creates it too)
git clone <this repo> /opt/rabb-reverse-proxy && cd /opt/rabb-reverse-proxy
cp .env.example .env && $EDITOR .env
docker compose up -d
```

After a change to `sites/` or the `Caddyfile`, check it, then reload without dropping connections:

```sh
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

A change to `.env` or `docker-compose.yml` needs `docker compose up -d`.

## Moving EShelf and Garmr onto it (once)

Until now EShelf's own Caddy holds ports 80 and 443, so this proxy cannot start while it does. Expect a minute or two of downtime for EShelf.

1. Prepare: clone this repo to the VPS, create `.env`, make sure `docker network create edge` has been done. Add the DNS record for `GARMR_DOMAIN`.
2. Merge the EShelf change (its CI redeploys; the new `web` container no longer publishes 80/443). EShelf is down from here.
3. `docker compose up -d` in this repo. Caddy asks Let's Encrypt for new certificates (the old ones lived in EShelf's `caddy` volume), which takes a few seconds.
4. Check `https://<ESHELF_DOMAIN>`, and port 8080 for the frozen snapshot.
5. Start Garmr from its repo (`docker compose up -d`) and check `https://<GARMR_DOMAIN>/health`.
6. Once everything works, remove EShelf's old volume: `docker volume rm eshelf_caddy`.

## Things to know

- Every container on `edge` can reach every other one. Garmr trusts one proxy hop for the client IP (`X-Forwarded-For`), so a container on `edge` that calls `garmr:3000` directly could fake an IP. Only put apps you control on `edge`.
- Port 8080 serves the frozen snapshot over plain HTTP, as it did before.
- The files in `sites/` are the whole routing config, so back this repo up with the apps.
