---
name: deploy-app
description: Deploy an app in any language to a server the user already has, with Kamal, and finish on an Upstate deployment receipt. Use when asked to deploy, ship or host this app on their own server or VPS.
---

# Deploy an app

You run `git`, `upstate` and `kamal` on the user's computer. Some of these commands change their server, so stop where a step says to ask. `upstate COMMAND --help` is the reference for flags.

Ask the user for what the repository does not tell you: the server (`user@host` or an SSH alias), the domain and whether its DNS points at the server, the container registry and username (or Kamal's local registry, `registry.server: localhost:5555`, which needs no account), and their Upstate account. Do not guess any of them. The computer needs a git repository, Docker, Kamal 2.13 or later (`kamal version`) and Upstate CLI 0.2.87 or later (`upstate version`). If `bin/kamal` exists, use it wherever this says `kamal`.

## Which app and environment

Settle the Kamal config file and destination first, and use the same ones in every step. For `config/deploy.yml` without a destination, add nothing. Otherwise:

| Command | Config file | Destination |
| --- | --- | --- |
| `kamal ...` | `-c PATH` | `-d NAME` |
| `upstate connect`, `upstate audit --local` | `--config PATH` | `--destination NAME` |
| `upstate backups add-postgres` | `--config PATH` | `-d NAME` |
| `upstate preflight`, `receipt`, `backups init` | from the connection | `-d NAME` |

Kamal reads secrets from `.kamal/secrets`, or with a destination from `.kamal/secrets.NAME` and `.kamal/secrets-common` only. `secrets_path` in the config changes these names. This skill calls the right one the secrets file.

`-d` does not tell apart two services that this repository deploys to the same destination: `preflight` and `receipt` then read the service that was connected first. In that case use the Upstate MCP tools `get_preflight` and `list_deployment_receipts` with this app's IDs, or ask the user to read them on the project page.

## Steps

1. Read the app: language, the port it listens on, its health route, how it starts and stops, the environment variables and data stores it needs, and any `Dockerfile` and `config/deploy*.yml`. Keep existing Kamal config and change only what is needed. If it already deploys somewhere, ask before changing its hosts, and use `kamal deploy` in step 6. If `upstate doctor` shows it is already connected, skip `upstate connect` there.

2. Write what is missing.
   - `Dockerfile`: multi-stage, a non-root `USER`, an exec-form `CMD` so the app receives SIGTERM, and an app that listens on `0.0.0.0`. `.dockerignore`: leave out `.env*`, `.kamal`, dependencies and build output.
   - Health: kamal-proxy requests `proxy.healthcheck.path` (default `/up`) over plain HTTP on `proxy.app_port` (default 80) and needs a 200. Set both values to match the app. Give the app its own health route if it has none: a catch-all that already answers the path returns 200 even when the app is broken.
   - `config/deploy.yml`: `service`, `image`, `servers`, `registry`, `proxy`, `builder.arch` (from step 3), and `env` with secret names under `env.secret`. `proxy.ssl: true` with `proxy.host` needs the domain's DNS on the server and ports 80 and 443 open, including in any firewall at the provider. Without a domain, leave out `ssl` and `host`. If the app needs Postgres and has none, run `upstate backups add-postgres --json`, show the user the diff, and apply it with `--approve PLAN_ID` after they agree. Follow the notes it prints; `kamal setup` also starts the database. Offer `upstate backups init` once the app is deployed. Any other database is an accessory with persistent storage and no published port, or one with a bind address such as `127.0.0.1:6379:6379`. Changing the port of a running accessory needs `kamal accessory reboot`, so ask first.
   - Go: build with the Go version in `go.mod`, `CGO_ENABLED=0`, and copy every package. https://upstate.cloud/docs/deploy-go has a worked example.
   - Node: `npm ci` (or the lockfile's tool), production dependencies only in the last stage, `USER node`, and start `node` directly. Without a lockfile, run `npm install` once and commit `package-lock.json`. Node ignores SIGTERM as the container's first process unless the app handles it.
   - Phoenix: `mix phx.gen.release --docker` writes both Docker files. Add `.env*` and `.kamal` to the `.dockerignore`, which lacks them. Set `app_port: 4000`, `PHX_HOST`, and the `SECRET_KEY_BASE` and `DATABASE_URL` secrets. If `force_ssl` is on, exclude `/up` in `config/prod.exs` with `exclude: [paths: ["/up"]]` (Plug 1.19 or later), next to any hosts already excluded. Without a domain, remove `force_ssl`: it redirects every request to HTTPS, which is not served. Ask how migrations should run.
   - Rust: build with `cargo build --release --locked`, and copy the binary into a slim image with the same Debian release as the build image.

3. Prepare the server.

   ```sh
   upstate server prepare USER@HOST --plan PLAN_FILE --json
   ```

   This changes nothing. Put `PLAN_FILE` outside the repository. Show the user every step's description and command, and every note. Set `builder.arch` to the plan's `facts.arch`. With `memory_low`, go on and say so: the image is built on this computer, and the server needs memory for the app, kamal-proxy and the observer. Ask first if a database or another service will run there too. When `status` is `planned`, ask, and only after they agree run:

   ```sh
   upstate server prepare --from PLAN_FILE --approve PLAN_ID --json
   ```

   `ready`, from either command, means the server is done: take `servers`, `ssh` and `builder` from `kamal.yaml`. On `stopped` or `failed`, report each entry in `stops` with its `code` and `message`, and see https://upstate.cloud/docs/provision-servers#when-it-stops. For a host key stop, the user compares the fingerprint with their provider's and accepts it themselves. Never weaken SSH checking, stop what holds a port or replace Docker to get past a stop. After a fix, make a new plan and ask again.

4. Run `docker build --platform linux/ARCH .` with the `builder.arch` value, and fix what fails before anything touches the server. Commit the files: Kamal builds what is committed. Then run `upstate audit --local --json`, which reads the Kamal config and needs no login. Fix what it flags and report its `unknown` checks, leaving out those whose coverage is `not_applicable`. Without `--json` the list of unknowns is cut short.

5. Secrets. The secrets file holds references such as `KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD` or a password manager command. Write names and references only, and tell the user which values to provide and where. The shell that runs `kamal` must be able to resolve them; if yours cannot, the user runs the Kamal command in their own terminal. Never print, read back, invent or commit a value: do not `cat` an existing secrets file, run `kamal secrets print` or echo the environment. To list names, use `grep -oE '^[A-Z][A-Z0-9_]*=' SECRETS_FILE`. If the file may hold literal values, tell the user before you commit it.

6. Connect and deploy. Both change production. Run `upstate auth whoami`; if it is not signed in, the user runs `upstate auth login`. Then show what connecting will do. `HEALTH_URL` is the public address of the app's own health route, the path set in `proxy.healthcheck.path`: `https://DOMAIN/PATH` with `proxy.ssl: true`, `http://DOMAIN/PATH` without it, or `http://SERVER_IP/PATH` without a domain. It must already resolve to a public address, or connect refuses it, so check DNS first. If the server has no public address or the domain is not ready, replace `--url HEALTH_URL` with `--no-url` in both commands, leave out `--http-await-first-success`, and say that no HTTP check is set up.

   ```sh
   upstate connect --dry-run --observer=systemd --url HEALTH_URL
   ```

   For each server the plan lists as `unresolved`, add `--new-host ADDRESS` to the next command, or `--host ADDRESS=host_…` if Upstate already has that server. If they have more than one account, ask which and add `--account NAME` to both connect commands. Show the user the account, the files the dry run says connect writes, and its observer settings with what each one sends (a new server starts with the package inventory on). Say that connect installs the Upstate observer on the server and that `kamal setup` then deploys the commit. Ask. After they agree:

   ```sh
   upstate connect --observer=systemd --new-host ADDRESS --url HEALTH_URL --http-await-first-success --yes
   ```

   Before the first deploy it ends with "Nothing is deployed yet" and the Kamal command to run. If it ends with an error, report it and stop. Commit what connect wrote. Run `upstate preflight`. It needs the sign-in and the connection. Report its findings. Before the first deploy it reports that the app is not deployed or has reported no deploy yet: that is expected. If it shows a problem with what you are about to deploy, ask before going on. Before you deploy, note the commit (`git rev-parse HEAD`) and the `public_id` of this environment's latest receipt from `upstate receipt --json`, if there is one. Then run the Kamal command that connect printed, exactly as printed, with any `-c` and `-d`.

7. Find this deployment's receipt. Read `upstate receipt --json`, for the same environment. It is yours only if its `public_id` differs from the one you noted and its `version` is the commit you deployed. If no such receipt appears within two minutes, say that the deployment was not reported, which is not success, and suggest `upstate doctor`. Never report another receipt in its place. Then wait for that one with `upstate receipt --id PUBLIC_ID --watch --json`. A healthy deploy takes a few minutes, a failing one can take 30, and the command prints only at the end. If your shell cannot wait that long, run `upstate receipt --id PUBLIC_ID --json` every 30 seconds until `status` is not `verifying`. Attention items on a `verifying` receipt are what has not arrived yet. The exit status does not give the verdict: read `status`, and report it with the receipt's `public_id`, `version`, explanation and attention items.
   - `verified` is the only success. It confirms the deployment and the observed runtime, not that the app's features work.
   - `needs_attention`, `incomplete`, `verifying` and `superseded` are not success. Report the status as it is and suggest one read-only next step, such as `upstate investigate RECEIPT_ID`, `upstate observer status` or `kamal app logs`.

If `kamal setup` or a command in step 7 fails, report the error and stop. Never roll back, redeploy, release a Kamal lock or retry without asking.
