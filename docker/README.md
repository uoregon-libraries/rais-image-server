# Docker

This directory contains everything necessary to run RAIS under Docker,
including a test image for the compose-based demo.

## Building docker images

From the project root, run `make docker` to build the local `rais:dev` and
`rais:dev-alpine` images. The demo uses the published image by default.
To try a local build, copy [`compose.override-example.yml`](../compose.override-example.yml)
to `compose.override.yml` and uncomment the `image:` line for the build you want.

## Running the demo

From the project root:

```bash
# Set up your local server's URL if "localhost" won't suffice for any reason
export URL=http://192.168.0.5

# Copy images into images/
cp /some/jp2/sources/*.jp2 ./docker/images/

# Run nginx and RAIS
docker compose up
```

Note: the demo page is generated when the `web` container starts. If you change
what's in `docker/images/` while the demo is running, restart the web
service[^1] to get your changes to show.

[^1]: `docker compose restart web`
