# enso.sh

The landing page for Enso. Four static files, no build step — open `index.html`
directly, or serve the directory to exercise the root-relative asset paths:

    python3 -m http.server 8000

## The download link is evergreen

Nothing on this site changes when a release is cut.

"Download for Mac" points at `https://enso.sh/download`. That is not a file in
this repo: it is a `redir` line in the `enso.sh` block of `/etc/caddy/Caddyfile`
on the server, pointing at `Enso.dmg` on the latest stable GitHub release.
`script/release.sh` in the app repo uploads each stable DMG twice, once as
`Enso-<version>.dmg` and once under that fixed name, because GitHub's
`/releases/latest/download/<name>` needs a filename that never changes.

The version in the line under the buttons comes from GitHub's API when the page
loads (the small script at the bottom of `index.html`). If that request fails,
or JavaScript is off, the line shows no version. "Latest" skips prereleases, so
Enso Next builds never show up in either place.

## Deployment

Served by Caddy on `hetzner_takumi` from a checkout of this repo. The server has
a shallow clone at `/var/www/enso-site`, fetched over SSH with a read-only deploy
key (`~/.ssh/enso_site_deploy_key`, host alias `github.com-enso-site` in the
server's `~/.ssh/config`; registered on the repo as "hetzner_takumi enso.sh
deploy"). Anonymous HTTPS fetches from that server started getting 401s from
GitHub in Sep 2026, so the remote must stay SSH:

    git clone --depth 1 \
      git@github.com-enso-site:enso-hq/enso-site.git /var/www/enso-site

The web root is the repo root, so every file committed here is public at
`enso.sh/<path>`, this README included. The `enso.sh` block in the Caddyfile
imports `dotguard`, which 404s any path with a dot-prefixed part, and that is
what keeps `.git` from being served. Keep it.

To ship whatever is on `main`:

    ssh hetzner_takumi enso-deploy

That script fetches `main`, resets the checkout to it, and nothing else. Caddy's
`file_server` reads from disk on each request, so static changes need no reload —
only edits to `/etc/caddy/Caddyfile` do.

## Update feeds

The Enso app reads its Sparkle update feeds through this domain, so the feed
URLs baked into shipped builds do not depend on where the GitHub repo lives:

| Feed | URL in the app | Redirects to |
| --- | --- | --- |
| Stable | `https://enso.sh/appcast.xml` | `enso-appcast.xml` on the latest GitHub release |
| Next | `https://enso.sh/appcast-next.xml` | `enso-next-appcast.xml` on the rolling `next` release |

These are not files in this repo. They are two `redir` lines in the `enso.sh`
block of `/etc/caddy/Caddyfile` on the server, sent with `Cache-Control:
no-store`. Three rules:

- They must keep answering for as long as any installed build is in use. If
  they 404, those builds silently stop finding updates.
- Keep them temporary (302). Clients cache permanent redirects and would never
  see a new target.
- If the app's GitHub repo moves, change the two targets in the Caddyfile and
  reload Caddy. Do not add `appcast.xml` or `appcast-next.xml` to this repo;
  the redirects win over files, so they would never be served.

Until Dec 2026 the site lived in `website/` of
[enso-hq/enso](https://github.com/enso-hq/enso); the history here was
carried over from there.
