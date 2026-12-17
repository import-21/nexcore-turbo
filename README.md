<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/nexcore-logo-dark.svg">
    <img src="docs/assets/nexcore-logo-light.svg" alt="NEXCORE" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> | <a href="README.ja.md">日本語</a></p>

# nexcore-turbo

**Open-source high-density hosting: fit more than 10 times as many WordPress or Django sites on the same 2-core, 2 GB server.**

| Sites that fit on 2 cores / 2 GB | Conventional setup | nexcore-turbo |
|---|---|---|
| **WordPress**, heavy load (about 40,000 PV per site per day) | 14 sites | **150 sites** (about 10.7x) |
| **WordPress**, typical load (about 4,300 PV per site per day) | 14 sites (memory-bound) | **400 sites** (about 28x) |
| **Django**, heavy load (about 40,000 PV per site per day) | 26 sites | **600 sites** (about 23x) |
| **Django**, typical load (about 4,300 PV per site per day) | 26 sites (memory-bound) | **1,000+ sites** (about 38x or more; measurement stopped at 1,000) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-wordpress-heavy-en-dark.svg">
    <img src="docs/assets/bench-wordpress-heavy-en-light.svg" alt="WordPress under heavy load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-django-heavy-en-dark.svg">
    <img src="docs/assets/bench-django-heavy-en-light.svg" alt="Django under heavy load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>

The conventional setup is "one site = one official WordPress container" for WordPress, and "one site = one container with 2 gunicorn workers" for Django.
nexcore-turbo is `docker/multisite` for WordPress and `docker/python-multisite` for Django.

The pass criteria are the same for both: "zero errors, 95th percentile response time within 0.5 seconds, and total memory of all containers within 2 GB".
See [Density benchmark](#density-benchmark) for the conditions and raw data.

This table is from the 2026-10-25 version, measured with the demo sites and with a method that, unlike a browser, does not request gzip.
Later versions store the cache pre-compressed, so actual speed from a browser has if anything improved,
but this table has not yet been re-measured on the current version. Results with a heavier Django app (a blog) are in [Measurements with a heavier Django app](#measurements-with-a-heavier-django-app).

In the conventional setup, each site runs its own full Apache and PHP (Python and gunicorn for Django) and loads the same WordPress core or
Django separately, so a site uses about 130 MB (about 75 MB for Django) even with no traffic. nexcore-turbo uses the following combination
to "keep identical things only once, not run what is not in use, and not rebuild identical results".

| Technique | Effect |
|---|---|
| nginx page cache | For most requests, neither PHP nor the DB runs |
| Rebuild only on update (`wordpress/nexcore-turbo-refresh.php`) | Changes to posts, comments and menus show up immediately. Otherwise the cache can be kept for a long time |
| One WordPress core shared by all sites (read-only) | OPcache compilation happens once for all sites |
| PHP-FPM with a per-site ondemand pool | A site with no traffic has zero PHP processes |
| One nginx, one PHP-FPM and one MariaDB for all sites | Adding a site adds only files and DB tables |
| Cache pages in compressed form | No re-compressing with gzip on every response from the cache. On a heavy blog app, under the same conditions as a browser: **4,309 req/s → 29,365 req/s** |
| Strip ad and social tracking parameters (`utm_*`, `fbclid`, etc.) | Visitors arriving from social media or ads are also served from the cache. The parameters do not reach the app either |
| Django: stop sites with no traffic (`nexcore_turbo.multisite`) | Starts in about 0.05 seconds on the first request and exits after 60 seconds unused. An idle site uses 0 memory |
| Django: start each site from a single process that has Django loaded | Memory for Django itself (and Markdown, Pillow and Pygments, if present) is shared by all sites |
| Django: pick the number of concurrently running sites from memory automatically (`TURBO_MAX_ACTIVE=auto`) | Decides how many fit in the budget from the actual usage of running sites. At the limit, the least recently used site is stopped to free a slot |
| Django: per-site limits on memory, process count and CPU (cgroup v2, optional) | One runaway site (memory exhaustion, fork bomb) does not take down the others |

**Isolation between sites**: with Django, each site runs as a separate Linux user and cannot touch other sites' settings, data, code or sockets (verified by tests).
In the WordPress multi-site setup, PHP also runs as a separate Linux user per site (UIDs in the 30000 range). It cannot read other sites' files (including the
DB password in `wp-config.php`) and cannot connect to other sites' PHP sockets. The same holds even if `open_basedir` is bypassed.
Temporary files and sessions live in a site-private folder, and OPcache is only usable by sites that have permission to read the file (verified by tests).
Multi-site setups created before 2026-10-28 can move their existing sites to this layout with `sh isolate-sites.sh` (idempotent).

This does not invent anything new. It **combines well-known techniques with safe defaults and verifies with
automated tests that nothing breaks**. It also includes single-site speedups and components for Django / Flask.

| Component | Contents | Measured on 2 cores / 2 GB |
|---|---|---|
| `docker/multisite/` | Runs many WordPress sites on one set of nginx, PHP-FPM and MariaDB | Table above |
| `docker/python-multisite/` | Runs many Django / Flask (WSGI) sites on one nginx and one site server | Table above |
| `nginx/` | Page cache for visitors who are not logged in (does not cache logged-in users, carts, POST, admin pages, APIs, URLs with a query string, or pages that set a Cookie) | On one site, **34 req/s → about 23,500 req/s** (requesting gzip, like a browser) |
| `php/` | OPcache for PHP 7.2 and later (file edits take effect within 2 seconds), JIT (optional), PHP-FPM pool settings | WordPress container memory **534 MB → 130 MB** |
| `python/` | gunicorn config: preload, render pages once before forking workers, close DB connections, freeze the GC | **59-81% less** memory per worker |

## Usage

### Run many sites on one server (for hosting)

```sh
cd docker/multisite
cp .env.example .env              # set DB_ROOT_PASSWORD
docker compose up -d --build      # http://<site-name>.<domain>:8080
sh add-site.sh shop1 --domain example.com    # → http://shop1.example.com
sh purge-site.sh shop1                       # clear all of that site's cache right now
sh remove-site.sh shop1
```

- Accessing `<site-name>.<any-domain>` shows that site (point the DNS at this server).
- Adding and removing sites takes effect without a restart.
- Each site has only its own `wp-config.php` and `wp-content` (plugins, themes, uploads).
  To update WordPress core for all sites, just rebuild the image with `docker compose up -d --build`.
- Slow requests (5 seconds or more) appear in `docker compose logs php` with a PHP backtrace.

### Run many Django / Flask sites on one server

```sh
cd docker/python-multisite
docker compose up -d --build                     # http://<site-name>.<domain>:8080
sh add-site.sh blog1 --domain example.com        # demo blog → http://blog1.example.com
sh add-site.sh shop --domain example.com --from ./myproject --wsgi myproject.wsgi:application
sh purge-site.sh shop                            # clear all of that site's cache right now
sh remove-site.sh shop
```

- For a `--from` project, `migrate` and `collectstatic` run automatically if there is a `manage.py`, and `requirements.txt`, if present, is installed for that site only.
- Each site has a `/srv/sites/<site-name>/turbo.env`, which passes `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, the DB location and so on as environment variables (`TURBO_WSGI` is required).
- Each site runs as a separate Linux user, cannot read other sites' code, data or settings, and cannot connect to other sites' sockets.
- Run `manage.py` commands as that site's user with `docker compose exec app python -m nexcore_turbo.multisite run <site-name> python manage.py <command>`.
- The Django version is shared by all sites (set with `DJANGO` in the image). Put sites that need a different version in a separate stack.
- To enable per-site limits on memory, process count and CPU (cgroup v2), create `turbo.slice` once on the host first
  (the steps are in the comments in `compose.yml`). Even without enabling them, the process count limit (`RLIMIT_NPROC`) and
  the site-private temporary folder are always in effect.

| Environment variable | Default | Description |
|---|---|---|
| `TURBO_PROFILE` | `responsive` | A pair of defaults for the two settings below. `responsive` (stop after 60 seconds, 2 workers) or `dense` (15 seconds, 1 worker; fits many rarely visited sites into less memory). Individually set values take precedence |
| `TURBO_IDLE` | Depends on profile (`60`) | Stop a site after this many seconds without traffic |
| `TURBO_MAX_ACTIVE` | `auto` | Number of sites running at once. `auto` decides how many fit in `TURBO_MEMORY_BUDGET` from the actual usage of running sites. Can also be fixed to a number |
| `TURBO_MEMORY_BUDGET` | Container memory limit (90% of memory if there is none) | Memory that the sites and the site server may use (e.g. `1700M`; leave room for nginx) |
| `TURBO_SITE_WORKERS` | Depends on profile (`2`) | gunicorn workers per site (capped by `TURBO_SITE_MAX_WORKERS`=4), so that uncacheable pages (forms etc.) don't keep later visitors waiting |
| `TURBO_SITE_THREADS` | `1` | Threads per worker (2 or more uses gthread. The default is 1 because accepted requests would otherwise wait for a free thread) |
| `TURBO_SITE_TIMEOUT` | `30` | Time limit for one request. A site that is handling a request is not stopped, but in-flight counts older than this + 15 seconds are treated as leftovers |
| `TURBO_PRELOAD` | `django,gunicorn,markdown,PIL,pygments` | Packages loaded once at startup and shared by all sites (ones that are not installed are skipped) |
| `TURBO_CACHE_TTL` | `24h` | How long pages are kept. It can be long because pages are rebuilt on update |
| `TURBO_STRIP_TRACKING` | `1` | Set to `0` to keep tracking parameters (for sites that read `utm_*` server-side. Requests with a query string will no longer be cached) |
| `TURBO_CGROUP`, `TURBO_SITE_MEMORY`, `TURBO_SITE_PIDS`, `TURBO_SITE_CPUS` | disabled, `512M`, `128`, `1` | Per-site limits (enable with the cgroup v2 steps above) |
| `TURBO_REQUIRE_LIMITS` | `1` if `TURBO_CGROUP` is set | When `1`, the site server does not start if per-site memory and process count limits cannot be set (503 if setup fails for one site only) |
| `TURBO_SPAWN_RATE` | `20` | Sites that can be started per second, across all sites. Excess starts are made to wait (not rejected) |
| `TURBO_RATE_DYNAMIC` | `50` | Per-site, per-second limit on requests that bypass the cache (429 beyond it. Responses served from the cache are not counted) |
| `TURBO_CACHE_SIZE` | `600m` | Size of the tmpfs for the page cache. The nginx cache limit is 85% of it (headroom for writes) |

To rebuild the cache right after a post is saved, call `nexcore_turbo.refresh.refresh(["/", obj.get_absolute_url()])` from `post_save` or similar (the demo blog has an example).

### Run a single WordPress site with Docker

```sh
cd docker/wordpress
cp .env.example .env        # set DB_PASSWORD and TURBO_REFRESH_SECRET
docker compose up -d        # http://localhost:8080
# To use JIT: docker compose -f compose.yml -f compose.jit.yml up -d
```

Run `curl -I http://localhost:8080/` twice and `X-Turbo-Cache` goes from `MISS` to `HIT`.

### Install on an existing server (distribution nginx + PHP-FPM)

```sh
sudo sh native/install.sh --dry-run   # check what would be written (changes nothing)
sudo sh native/install.sh             # rolls back automatically if nginx -t fails
```

Then add the following two lines to your site's `server {}` and reload nginx.

```nginx
set $turbo_php_upstream unix:/run/php/php8.3-fpm.sock;   # PHP-FPM socket
include /etc/nginx/turbo/turbo-wordpress.conf;
```

If you write your own `location` for PHP, you can also include just the cache part inside it.
`include /etc/nginx/turbo/turbo-php-cache.conf;`

To revert, run `sudo sh native/install.sh --uninstall`.

| Option | Description |
|---|---|
| `--dry-run` | Only show the files that would be written |
| `--ttl 60s` | Cache expiry |
| `--jit` | Also enable the PHP JIT |
| `--no-php` | Install only the nginx configuration |
| `--reload` | Reload nginx and PHP-FPM after installing |
| `--uninstall` | Remove all installed files |

### Django / Flask (gunicorn)

```sh
pip install ./python
TURBO_WARMUP_PATHS="/,/about/,/blog/" TURBO_WARMUP_HOST=example.com \
  gunicorn -c python:nexcore_turbo.gunicorn_conf myproject.wsgi
```

The specified pages are rendered once at startup before forking into workers, so templates and
loaded modules are shared by all workers.

| Environment variable | Default | Description |
|---|---|---|
| `TURBO_BIND` | `0.0.0.0:8000` | Listen address |
| `TURBO_WORKERS` | Number of CPUs available to the container | Respects `--cpus` and cpuset limits |
| `TURBO_WARMUP_PATHS` / `TURBO_WARMUP_FILE` | None | Pages to render before forking workers (GET only) |
| `TURBO_WARMUP_HOST` | `localhost` | Set to a hostname included in `ALLOWED_HOSTS` |
| `TURBO_AFTER_WARMUP` | None | Function that closes your own connections (`module:function`) |
| `TURBO_DISABLE` | | `1` reverts to the behavior of plain gunicorn |

Django's DB connections and caches are closed automatically after warmup (so that connections
are not shared between workers). If you create your own connections (SQLAlchemy, Redis, etc.) at
import time, close them with `TURBO_AFTER_WARMUP`.

## What is and is not cached

**Cached**: responses to `GET`/`HEAD` requests with no query string (or only tracking parameters), for visitors who have no Cookies
(or only Cookies that don't change page content, such as analytics or consent records). 200 is kept for `TURBO_CACHE_TTL` (24 hours in the Docker setups, 60 seconds for existing servers),
301/302 for 60 seconds, and 404 for 10 seconds. However, responses that set a Cookie and responses that return `private`, `no-store` or `no-cache` are not stored.

**Tracking parameters**: if the query consists only of `utm_*`, `fbclid`, `gclid`, `gbraid`, `wbraid`, `dclid`, `msclkid`, `yclid`, `twclid`, `ttclid`,
`igshid`, `li_fat_id`, `mc_cid`, `mc_eid` and `_gl`, it is removed from both the cache key and the request to the app,
and the same cache entry as the page without parameters is returned (analytics is unaffected because it reads the URL in the browser).
If even one other parameter is mixed in, or the query is separated by `;`, or a name is encoded, nothing is stripped and the request is not cached, as before.

**Compression**: cacheable pages are gzipped once by the app (the site server for Python, `php/turbo-compress.php` for PHP)
and stored compressed. For visitors that don't accept gzip, nginx decompresses the response. Pages that set a Cookie,
`private` pages and non-200 responses are not compressed (compressing pages that may contain secrets would expose them to the BREACH attack).

**Not cached**:
- Requests other than GET/HEAD, such as `POST`
- `wp-admin`, `wp-login.php`, `wp-json`, `xmlrpc.php`, `wp-cron.php`
- Cart, checkout and my account, feeds, sitemaps
- Requests with an `Authorization` header
- Visitors with even one Cookie other than those listed below (so that whatever Cookie name an app uses to vary content, whether for login, cart, session, language, A/B testing and so on, it is never served to another visitor). The only Cookies that keep the cache usable are `_ga`, `_gid`, `_gat*`, `_gcl_*`, `_fbp`, `_fbc`, `_clck`, `_clsk`, `_hj*`, `_uetsid`, `_uetvid`, `cookieconsent_status`, `cookie_consent`, `CookieConsent` and `wordpress_test_cookie`
- URLs starting with `/admin/`, `/accounts/` or `/api/`

**Good to know**:
- When you change a post, page, comment, menu, site name or theme, `wordpress/nexcore-turbo-refresh.php` (built into the Docker setups) immediately rebuilds that page, the front page and the categories. Without the plugin, or for other changes, it can take up to the TTL (right after expiry, the first visitor may get the old page while it is being refreshed in the background).
- A rebuild is requested from nginx with an `X-Turbo-Refresh` header carrying a secret value. Someone who doesn't know the value and sends this header is treated as an ordinary visitor. In the multi-site setups the secret is different per site, and one site's secret cannot rebuild another site.
- The cache key includes the scheme, method, hostname and full URL, so sites don't get mixed up. The key and the URL passed to the app are always the same (so the cache cannot be poisoned with a value that is left out of the key only).
- If you took down content that must not be public, `sh purge-site.sh <site-name>` clears all of that site's cache right now (deleting a site clears it automatically).
- Pages that vary per visitor without using Cookies (e.g. by IP address or `User-Agent`) should return `Cache-Control: private`.
- PHP in the uploads folder is not executed. Dotfiles (`.env`, `.git`, etc.) are not served.

## Tested environments

Every change is checked with the five test suites in `tests/`.

- `tests/python-multisite/`: on the Django multi-site setup, verifies isolation between sites (settings, data, code, sockets, processes), not running as root, caching, stopping and restarting idle sites, the concurrent-site limit and eviction, rebuild on update (not possible with another site's secret; reflected immediately for browsers requesting gzip too), the pre-compressed cache, tracking parameter stripping and attempts to slip past it (`;` separators, encoded names, mixing with other parameters), that visitors cannot spoof the compression instruction header, per-site cache purge, adding a Flask site, handling of a site that fails to start, adding and removing without a restart, clean shutdown, not stopping a site that is handling a request (both idle stop and eviction), not caching with unknown Cookies, that a forged forwarded scheme cannot poison the cache, that a flood of cache-bypassing requests gets 429 without affecting other sites, access log sampling, and refusing to start if per-site limits are unavailable (86 checks)
- `tests/multisite/`: on the multi-site setup, verifies running as a per-site user, that other sites' users cannot touch files, `wp-config.php`, the PHP socket or the health-check socket (even without `open_basedir`), that temporary files are site-private, that nginx can serve files uploaded by PHP, that files cannot be read across sites, that the shared core cannot be modified, that the core is compiled once for all sites, that caches don't mix, rebuild on update, that idle sites drop to zero PHP processes, and adding and removing without a restart (44 checks)
- `tests/wp/`: installs a real WordPress with wp-cli into the Docker setup and verifies cache HIT/MISS/BYPASS, the pre-compressed cache, tracking parameters, login, comments, rebuild on update (reflected immediately for browsers requesting gzip too), plugin installation, OPcache reloading, uploads and the PHP execution restriction, and restarts (66 checks)
- `tests/native/`: runs `native/install.sh` on each distribution's stock packages and verifies dry-run, automatic rollback on a broken nginx config, and uninstall
- `tests/python/`: with real gunicorn, verifies warmup, per-worker DB connections (PostgreSQL), 480 concurrent requests, reload on SIGHUP, CPU limit detection, and a memory comparison against plain gunicorn

The runs on all environments in the tables below are from 2026-10-25 (with the number of checks at the time). After the changes of 2026-10-27 to 28 (pre-compressed cache, tracking parameters, auto-tuning, not stopping sites that are handling requests, Cookie handling, per-site users for WordPress, etc.),
all checks have been confirmed to pass on the following combinations (2026-10-28): `tests/python-multisite` (Python 3.12, Django 5.2, gunicorn 23, 86 checks),
`tests/wp` (php8.3-fpm-alpine, nginx 1.26-alpine, MariaDB 11.4, 66 checks), `tests/multisite` (44 checks), `tests/native` (Debian 12, 31 checks).

**Docker setup (`tests/wp`, 62 checks each)**

| WordPress image | nginx | Database | Notes |
|---|---|---|---|
| php7.4-fpm-alpine (WP 6.1) | 1.24-alpine | MariaDB 10.6 | |
| php8.1-fpm-alpine | 1.24-alpine | MariaDB 10.11 | |
| 6.4-php8.1-fpm-alpine | 1.25-alpine | MySQL 8.0 | Old WordPress |
| php8.2-fpm (Debian) | 1.26 | MySQL 8.0 | |
| php8.3-fpm-alpine | 1.26-alpine | MariaDB 11.4 | |
| php8.3-fpm (Debian) | 1.27 | MariaDB 11.4 | |
| php8.3-fpm-alpine | mainline-alpine | MariaDB LTS | JIT |
| php8.4-fpm-alpine | 1.27-alpine | MySQL 8.4 | |
| php8.4-fpm-alpine | 1.26-alpine | MariaDB 11.4 | JIT |
| php8.3-fpm-alpine (**arm64**, QEMU) | 1.26-alpine | MariaDB 11.4 (x86_64) | nginx and PHP run on arm64 |

**Django multi-site setup (`tests/python-multisite`, 51 checks each)**

| Python | Django | gunicorn |
|---|---|---|
| 3.8 | 4.2 | 20.1 |
| 3.10 | 4.2 | 21.2 |
| 3.11 | 5.2 | 22.0 |
| 3.12 | 5.2 | 23.0 |
| 3.12 Alpine (musl) | 6.1 | 26.2 |
| 3.13 | 6.1 | 26.2 |
| 3.14 | 6.1 | 26.2 |
| 3.12 (**arm64**, QEMU) | 6.1 | 26.2 |

**Existing servers (`tests/native`, 31 checks each)**: stock packages only

| Distribution | nginx | PHP |
|---|---|---|
| Ubuntu 22.04 | 1.18.0 | 8.1 |
| Ubuntu 24.04 | 1.24.0 | 8.3 |
| Debian 12 | 1.22.1 | 8.2 |
| Debian 13 | 1.26.3 | 8.4 |
| Rocky Linux 8 | 1.14.1 | 7.2 |
| Rocky Linux 9 | 1.20.1 | 8.0 |
| AlmaLinux 10 | 1.26.3 | 8.3 |
| Fedora 42 | 1.30.1 | 8.4 |
| Amazon Linux 2023 | 1.30.5 | 8.5 |
| Alpine 3.20 | 1.26.3 | 8.3 |
| Alpine 3.22 | 1.28.3 | 8.4 |
| Debian 12 (**arm64**, QEMU) | 1.22.1 | 8.2 |

**Python (`tests/python`, 13-15 checks each)**

| Python | Framework | gunicorn | Database | Worker memory |
|---|---|---|---|---|
| 3.8 | Django 4.2 | 20.1 | SQLite | 66% less |
| 3.9 | Django 4.2 | 21.2 | PostgreSQL 16 | 66% less |
| 3.10 | Django 5.2 | 22.0 | PostgreSQL 16 | 59% less |
| 3.11 (`--cpus 1.5`) | Django 5.2 | 23.0 | SQLite | 69% less |
| 3.12 Alpine (musl) | Django 6.1 | 26.2 | PostgreSQL 16 | 67% less |
| 3.13 | Django 6.1 | 26.2 | PostgreSQL 16 | 66% less |
| 3.14 | Django 6.1 | 26.2 | SQLite | 66-78% less |
| 3.8 | Flask 2.2 | 20.1 | – | 62% less |
| 3.12 Alpine (musl) | Flask 3 | 26.2 | – | 71% less |
| 3.14 (`--cpus 0.5`) | Flask 3 | 26.2 | – | 68% less |
| 3.12 (**arm64**, QEMU) | Django 6.1 | 26.2 | SQLite | 66% less |

Tested hosts: Linux (cgroup v2) + Docker (official and distribution builds).
arm64 was checked under QEMU emulation and
has not been tried on real ARM hardware.

Environments not yet tried: cgroup v1 hosts, Podman, Docker Desktop on macOS/Windows,
setups with Apache in front of PHP, LiteSpeed.

## Density benchmark

### WordPress

`bench/density.sh` pins all containers to the same 2 cores and measures the following while increasing the number of sites in steps.

- **Conventional setup**: one official `wordpress:php8.3-apache` container per site. One database shared by all sites (a condition that favors the conventional side)
- **nexcore-turbo**: `docker/multisite`
- **Load**: requests spread evenly over all sites, 10% of them uncacheable searches (`/?s=...`). Every page of every site is rendered once, then a 60-second warmup run at the same load, then a 60-second measurement
- **Pass**: zero errors, 95th percentile response time within 0.5 seconds, total memory of all containers (web, PHP, DB) within 2 GB

Run on 2026-10-25. Pinned to 2 cores on a many-core x86_64 server, with the load generator running on separate cores.

**Heavy load (0.5 req/s per site = about 40,000 PV per day)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-wordpress-heavy-en-dark.svg">
    <img src="docs/assets/bench-wordpress-heavy-en-light.svg" alt="WordPress under heavy load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>

<details>
<summary>Show the numbers</summary>

| | Sites | p95 response time | p95 search | Errors | Total memory | CPU | Result |
|---|---|---|---|---|---|---|---|
| Conventional | 12 | 160ms | 150ms | 0 | 1,721MB | 88% | Pass |
| Conventional | 14 | 160ms | 147ms | 0 | 1,982MB | 89% | Pass |
| Conventional | 15 | 157ms | 147ms | 0 | 2,108MB | 93% | Fail (memory) |
| nexcore-turbo | 75 | 134ms | 200ms | 0 | 438MB | 19% | Pass |
| nexcore-turbo | 100 | 133ms | 210ms | 0 | 507MB | 46% | Pass |
| nexcore-turbo | 150 | 140ms | 314ms | 0 | 735MB | 113% | Pass |
| nexcore-turbo | 200 | 165ms | 424ms | 3 (out of about 6,000) | 893MB | 154% | Fail (errors) |

</details>

(CPU maxes out at 200% on 2 cores. The conventional setup has no cache, so the initial rendering of all pages was skipped and only the warmup run was done. Raw data: [conventional](docs/density-2026-10-25-baseline.txt), [nexcore-turbo](docs/density-2026-10-25-turbo-heavy.txt))

**Typical load (0.05 req/s per site = about 4,300 PV per day)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-wordpress-typical-en-dark.svg">
    <img src="docs/assets/bench-wordpress-typical-en-light.svg" alt="WordPress under typical load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>

<details>
<summary>Show the numbers</summary>

| | Sites | p95 response time | p95 search | Errors | Total memory | CPU | Result |
|---|---|---|---|---|---|---|---|
| Conventional | 14 | — | — | — | about 1,900MB (idle) | — | Limit (memory) |
| nexcore-turbo | 200 | 151ms | 191ms | 0 | 734MB | 14% | Pass |
| nexcore-turbo | 400 | 190ms | 221ms | 0 | 1,058MB | 135% | Pass |
| nexcore-turbo | 600 | timeout | timeout | 951 | 2,185MB | 200% | Fail |

</details>

(The conventional setup had CPU to spare and stopped on memory even under heavy load, so it was judged to top out at 14 sites based on idle memory. Raw data: [nexcore-turbo](docs/density-2026-10-25-turbo-typical.txt))

The conventional setup uses about 130 MB per site even with no traffic, so memory sets the limit regardless of load.
nexcore-turbo has memory to spare, and CPU (work such as uncacheable searches) sets the limit. At 600 sites the CPU was pinned at 200% (both cores), waiting PHP processes piled up, and memory was exceeded as well.

### Django

Measured with `bench/density-django.sh` under the same conditions (2 cores, 2 GB, same request mix, same pass criteria).
In both cases the sites are the demo blog (10 posts, SQLite), and there is no DB container.

- **Conventional setup**: one container per site running `gunicorn -w 2` (2 workers)
- **nexcore-turbo**: `docker/python-multisite` (with the defaults of the time: `TURBO_IDLE=10`, `TURBO_MAX_ACTIVE=60`)

**Heavy load (0.5 req/s per site)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-django-heavy-en-dark.svg">
    <img src="docs/assets/bench-django-heavy-en-light.svg" alt="Django under heavy load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>

<details>
<summary>Show the numbers</summary>

| | Sites | p95 response time | p95 search | Errors | Total memory | CPU | Sites running | Result |
|---|---|---|---|---|---|---|---|---|
| Conventional | 24 | 6ms | 6ms | 0 | 1,799MB | 5% | 24 | Pass |
| Conventional | 26 | 6ms | 6ms | 0 | 1,950MB | 8% | 26 | Pass |
| Conventional | 28 | 9ms | 6ms | 0 | 2,103MB | 8% | 28 | Fail (memory) |
| nexcore-turbo | 100 | 55ms | 82ms | 0 | 1,161MB | 19% | 42 | Pass |
| nexcore-turbo | 200 | 160ms | 177ms | 0 | 1,505MB | 50% | 60 | Pass |
| nexcore-turbo | 400 | 162ms | 220ms | 0 | 1,566MB | 131% | 60 | Pass |
| nexcore-turbo | 500 | 163ms | 277ms | 0 | 1,641MB | 109% | 60 | Pass |
| nexcore-turbo | 600 | 201ms | 513ms | 0 | 1,687MB | 194% | 59 | Pass |
| nexcore-turbo | 700 | 741ms | 5,512ms | 57 | 1,425MB | 201% | 58 | Fail (CPU) |

</details>

(Runs up to 400 sites and runs from 500 sites were measured on separate, freshly created environments)

**Typical load (0.05 req/s per site)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-django-typical-en-dark.svg">
    <img src="docs/assets/bench-django-typical-en-light.svg" alt="Django under typical load: total memory and p95 response time by number of sites" width="860">
  </picture>
</p>

<details>
<summary>Show the numbers</summary>

| | Sites | p95 response time | p95 search | Errors | Total memory | CPU | Sites running | Result |
|---|---|---|---|---|---|---|---|---|
| Conventional | 26 | – | – | – | about 1,940MB (idle) | – | 26 | Limit (memory) |
| nexcore-turbo | 200 | 73ms | 87ms | 0 | 322MB | 8% | 8 | Pass |
| nexcore-turbo | 400 | 75ms | 85ms | 0 | 762MB | 21% | 21 | Pass |
| nexcore-turbo | 600 | 74ms | 89ms | 0 | 1,122MB | 35% | 26 | Pass |
| nexcore-turbo | 800 | 63ms | 82ms | 0 | 1,355MB | 32% | 47 | Pass |
| nexcore-turbo | 1,000 | 160ms | 187ms | 0 | 1,700MB | 59% | 58 | Pass |

</details>

(Raw data: [conventional](docs/density-2026-10-25-django-baseline.txt), [heavy load](docs/density-2026-10-25-django-heavy.txt), [typical load](docs/density-2026-10-25-django-typical.txt))

The conventional setup stops on memory even with CPU to spare. nexcore-turbo keeps memory within 2 GB with a limit (60) on the number of
sites running at once and, when the limit is reached, evicts unused sites first, so memory levels off at around 1.7 GB
and in the end CPU (200% at 700 sites under heavy load) sets the limit.

**Is the result the same on an old PC? (re-measured on another machine)**

The numbers above were measured on 2 cores carved out of a large server. To see whether an ordinary old PC gives the same result,
we re-measured on an old PC (16 GB) with a 4-core CPU released in 2013, under the same 2-core, 2 GB, heavy-load conditions
(warmup shortened to 30 seconds; other services on the machine were stopped during the measurement).

| | Sites | p95 response time | p95 search | Errors | Total memory | CPU | Result |
|---|---|---|---|---|---|---|---|
| Conventional | 26 | 8ms | 5ms | 0 | 1,944MB | – | Pass |
| Conventional | 30 | 7ms | 6ms | 0 | 2,245MB | – | Fail (memory) |
| nexcore-turbo | 200 | 158ms | 182ms | 0 | 1,514MB | 22% | Pass |
| nexcore-turbo | 400 | 162ms | 254ms | 0 | 1,609MB | 100% | Pass |
| nexcore-turbo | 600 | 231ms | 576ms | 0 | 1,623MB | 170% | Pass |

At 600 sites against 26 conventional sites, the result of about 23x held on the old PC too. At 600 sites the CPU reached 170% and
the p95 for search is over 500ms, so this is about the limit on this machine (nothing above 600 sites was measured).
CPU for the conventional setup is omitted because the measurement timing was off ([raw data](docs/density-2026-10-25-django-oldpc.txt)).

### Measurements with a heavier Django app

A Django blog app heavier than the demo (5 apps, using Markdown, Pillow and Pygments, 16 kinds of pages) was
measured on 2026-10-27 on the same 2 cores and 2 GB. Each site is heavier than the demo and uses about 31-49 MB while running.

| | Typical load | Heavy load |
|---|---|---|
| Conventional (one container per site, `gunicorn -w 2`) | 15 sites (memory exceeded at 20) | 15 sites |
| nexcore-turbo (concurrently running sites fixed at 32) | **400 sites** (p95 495ms; memory exceeded at 600) | Failed at 100 sites (p95 994ms) |

Under heavy load every site receives traffic all the time, so sites beyond the number that can run at once (fixed by hand at 32 at the time) were continuously stopped and woken up,
and responses slowed down. After this measurement, we added a mechanism that decides the number of concurrently running sites automatically from usage (about 44-48 for this blog) and
the pre-compressed cache. The "memory exceeded" at 600 sites also included cache that the kernel releases on demand, such as file data,
so `bench/density-django.sh` was changed to judge by memory that cannot be released (`hard-mem`). Neither has been re-measured on the current version yet.

The same blog, with 50 people viewing cached pages at once (requesting gzip, like a browser):

| | Requests per second | Response time (p95) |
|---|---|---|
| Conventional (`gunicorn -w 2`) | 134 | 445ms |
| nexcore-turbo (before the pre-compressed cache) | 4,309 | 13.9ms |
| nexcore-turbo (current version) | **29,365** | **2.6ms** |

When pages with a form are mixed in (they set a CSRF Cookie and so cannot be stored), handling those pages sets the limit
(about 1,265 req/s on this blog with 1 of the 16 pages being one).

## Operational notes

- **Updates and restarts**: while the site server (`app`) or nginx is being updated or restarted, all sites are down for a few seconds.
- **Backups**: not included. Back up the Docker volumes (`sites`, and the DB as well for WordPress) separately.
- **Access logs**: only ordinary page views (not logged in, no Cookies (or only harmless ones), GET/HEAD, 200, served from the cache) are
  logged at 1 in 10 (sampled per request, so no particular visitor is always left out). Everything else (cache-bypassing requests, POST,
  admin pages, errors, stale pages served, etc.) is logged in full. For static files, only errors (4xx/5xx) are logged.
- **Monitoring**: the `X-Turbo-Cache` response header (`HIT`/`MISS`/`BYPASS`) shows how the cache is performing. Site server logs are in
  `docker compose logs app`. If you want per-site logs, put `TURBO_LOG_FILE=<path>` in that site's `turbo.env`
  (includes startup errors; rotated at `TURBO_LOG_MAX` = 5 MB).
- **How long things stay in the cache**: the default is 24 hours. Post updates trigger an immediate rebuild, but content unpublished any other way
  should be cleared with `purge-site.sh`.

## Single-site speed benchmark

`bench/run.sh` confines the official `wordpress:php8.3-apache` image and nexcore-turbo to the same
2 cores and 2 GB, creates the same posts with the default theme, and applies 50 concurrent users with k6.
k6 sends `Accept-Encoding: gzip`, like a browser.

Run on 2026-10-27 (30 seconds x 3 runs). Pinned to 2 cores on a many-core x86_64 server, with the load generator
running on separate cores ([raw output](docs/bench-2026-10-27-gzip.txt)).

| | Official image | nexcore-turbo |
|---|---|---|
| Requests per second (3 runs) | 33.1-34.2 | 23,441-23,648 |
| Response time (p95) | 1.59-1.64 s | 5.1-5.3 ms |
| Memory (WordPress / nginx / DB) | 559MB / – / 113MB | 74MB / 12MB / 92MB |
| Errors | 0 | 0 |

Least favorable combination (nexcore-turbo's lowest value ÷ the official image's highest value): **23,441 ÷ 34.20 = about 685x**

The "828x" previously published in this README (2026-10-24, [raw output](docs/bench-2026-10-24.txt)) was a number measured with k6 not
requesting gzip. Browsers always request gzip, so it has been replaced with this number.
(In the version at that time, nginx re-compressed on every response from the cache, so actual speed from a browser was lower.)

These numbers are for visitors who are not logged in viewing cached pages.
They do not apply to logged-in activity, form submissions or carts. Actual speed varies with site content and
network conditions.

## License

MIT
