# Slack → Gotify bridge

Many apps can send alerts to a **Slack incoming webhook** but not to [Gotify](https://gotify.net/).
This small service pretends to be that webhook: it accepts Slack-style `{"text": "..."}` posts and
forwards each one to a Gotify server as a message. The first line of the text becomes the Gotify
title, the rest the message body.

> [!NOTE]
> Slack is **not** required at all. Nothing is sent to Slack.

The typical case is **TrueNAS**, whose alert services include Slack but not Gotify - the setup for it
is below. Anything else that posts a Slack-style `text` field works the same way.

Origin: a fork of [AsierZunzu/truenas-gotify-adapter](https://github.com/AsierZunzu/truenas-gotify-adapter)
(TypeScript rewrite, tests, releases), itself based on
[ZTube/truenas-gotify-adapter](https://github.com/ZTube/truenas-gotify-adapter). This fork adds a
multi-arch image (amd64 + arm64), a request timeout and an optional message priority. Public domain
([Unlicense](LICENSE)), like both of them.

## Configuration

The container is configured through the following environment variables:

| Variable          | Description | Example |
| ----------------- | ----------- | ------- |
| `GOTIFY_URL`      | URL of your Gotify server | `https://gotify.example.com/` |
| `GOTIFY_TOKEN`    | Gotify **application** token (one app per sender keeps their messages apart) | `cGVla2Fib29v` |
| `GOTIFY_PRIORITY` | Message priority 0-10 (optional, defaults to the Gotify application's own default) | `8` |
| `LISTEN_HOST`     | Address to listen on (optional, defaults to `127.0.0.1`) | `0.0.0.0` |
| `VERIFY_CERT`     | Set to `false` to accept self-signed Gotify certificates (optional, insecure) | `false` |

The bridge listens on port `31662` and accepts `POST` on `/` and `/message`.

Responses tell the sender what happened: Gotify's own status code when it answered, `400` for a post
without a `text` field, `502` when Gotify cannot be reached and `504` when it does not answer within
10 seconds.

> [!WARNING]
> The endpoint has no authentication - anyone who can reach it can post to your Gotify application.
> Keep the default `LISTEN_HOST=127.0.0.1` when the sender runs on the same host, and only listen on a
> network address inside a network you trust.

## Image

`ghcr.io/donarkada/slack-gotify-bridge`, for `linux/amd64` and `linux/arm64` - see [Versions](#versions)
for the tags.

## Running it

### On TrueNAS (Custom App)

Use this when TrueNAS itself runs the bridge (Apps must be set up on the TrueNAS system).

1. Go to **Apps → Discover Apps → Custom App → Install via YAML** and paste, replacing the placeholders:

   ```yaml
   services:
     slack-gotify-bridge:
       container_name: slack-gotify-bridge
       image: ghcr.io/donarkada/slack-gotify-bridge:2
       restart: unless-stopped
       environment:
         - GOTIFY_URL=<your gotify url> # e.g. https://gotify.example.com/
         - GOTIFY_TOKEN=<your gotify app token> # e.g. cGVla2Fib29v
       network_mode: host
   ```

   Or use the Custom App form with the same image, tag `2`, the two variables and **Host Network** on.
2. The webhook URL for the next section is `http://localhost:31662`.

### On another host

Run the image on any Docker-compatible host the sender can reach, with `LISTEN_HOST=0.0.0.0` so it
listens on the network. Both amd64 and arm64 are published, so ARM boards (Raspberry Pi and the like),
ARM NAS boxes and routers or firewalls that can run OCI containers work as well as a regular server.
The webhook URL is then `http://<that host>:31662`.

## Configure the TrueNAS alert service

1. Go to **System → Alert Settings → Add**.
2. Fill in the form:
   - **Type**: `Slack`
   - **Webhook URL**: `http://localhost:31662` (same-host app) or `http://<bridge host>:31662`
3. Click **Send Test Alert** to verify the connection.
4. Click **Save**.

## Versions

Releases follow [semantic versioning](https://semver.org/) and are listed on the
[releases page](https://github.com/DonArkada/slack-gotify-bridge/releases). Each release publishes
several image tags:

| Tag      | Updates to                                         |
| -------- | -------------------------------------------------- |
| `2`      | the latest `2.x.y` release (recommended)           |
| `2.1`    | the latest `2.1.y` release                         |
| `2.1.0`  | nothing, pinned to that exact release              |
| `latest` | the latest release, including breaking changes     |
| `main`   | the latest commit, unreleased                      |

Container hosts do not update automatically when a new image is published for their tag. The running
version is printed in the logs on startup.

## Development

Requires Node.js 26 or later. The TypeScript sources run directly on Node, no build step needed.

```sh
npm install        # type definitions and the TypeScript compiler
npm run typecheck
npm test
GOTIFY_URL=https://gotify.example.com/ GOTIFY_TOKEN=cGVla2Fib29v npm start
```

### Releasing

Bump the version in a pull request and merge it:

```sh
npm version 1.2.3 --no-git-tag-version   # bump package.json and package-lock.json
git commit -am "Release 1.2.3"
```

On `main`, CI sees a `package.json` version without a `v1.2.3` tag, publishes the image tags above
for both architectures and then creates the GitHub release (with generated notes), which creates the
tag. Pushes that do not change the version only publish the `main` image tag. No tag is pushed by hand.
