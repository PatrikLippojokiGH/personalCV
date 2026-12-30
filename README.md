# CV website

A personal CV website built as plain static files (HTML, CSS and images), so it can be self-hosted without a database or backend.

To preview it, open `site/index.html` in a browser.

## Self-hosting phases

### Phase 1: Prepare the repository

The repository holds:

- `site/`: the website (HTML and CSS; add photos in `site/images/`)
- `docker-compose.yml`
- `Caddyfile`: config for [Caddy](https://caddyserver.com/), a web server with simple HTTPS

### Phase 2: Run it on the homeserver

Requirements: Git and Docker with Docker Compose.

```bash
git clone <your-repo-url> cv-site
cd cv-site
docker compose up -d
```

Test it on your home network first, at `http://<server-local-address>:8080`.

### Phase 3: Make it reachable from the internet

Get a domain name, then choose one option.

| Option | How it works | Trade-offs |
|---|---|---|
| **Cloudflare Tunnel** (recommended) | A connector on the server dials out to Cloudflare | No open router ports and the home IP stays hidden, but traffic goes through Cloudflare |
| **Port forwarding** | The router sends ports 80 and 443 to the server | No middleman, but the home IP is visible, and it does not work behind CGNAT |

With Cloudflare Tunnel, point the tunnel at `http://localhost:8080` (if the connector runs directly on the server).

With port forwarding, replace `:80` in `Caddyfile` with your domain name, change the ports in `docker-compose.yml` to `"80:80"` and `"443:443"`, and add a volume for `/data` so certificates survive restarts.

### Phase 4: Secure it before going public

- [ ] Keep the server and Docker images updated.
- [ ] Do not expose SSH or admin panels to the internet.
- [ ] Check the repository and its history for private information. If the repository is public, anyone can read it.
- [ ] Leave out phone numbers, and anything internal to an employer.

### Phase 5: Update the site

Edit, push to GitHub, then on the server:

```bash
cd cv-site
git pull
```

If the web server config changed, also run `docker compose restart`. Automating this can come later.
