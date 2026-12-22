# Static website with Docker and Nginx

A small static website packaged in a custom Nginx image and run with Docker Compose. The Compose service publishes the site on the local loopback interface and checks whether Nginx can serve the page over HTTP.

## Prerequisites

Install [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) using the Apple Silicon download, then open the app. On Linux, use Docker Engine with the Docker Compose plugin. Git is required to clone the repository.

In your terminal, confirm that Docker reports both **Client** and **Server**, and that Compose and Git are available.

```bash
docker version
docker compose version
git --version
```

Clone the repository using the URL from its **Code** menu, or download and extract it. Run the remaining commands from the folder that contains `compose.yaml`.

## Project files

| File | Purpose |
| --- | --- |
| `Dockerfile` | Uses the official Nginx Alpine image and copies the page into the document root. |
| `index.html` | Contains the static page served by Nginx. |
| `compose.yaml` | Defines the web service, its port mapping, and its HTTP health check. |
| `.dockerignore` | Keeps the build context limited to the Dockerfile and HTML file. |

## Build and run

```bash
docker compose config --quiet
docker compose up --build --wait --wait-timeout 60
```

The build starts from the [official Nginx Alpine image](https://hub.docker.com/_/nginx) and copies `index.html` into the Nginx document root. Docker selects the image for the engine's architecture, including ARM64 on Apple Silicon. The first build needs Internet access to fetch the base image.

Compose builds the image, starts the `web` service, and waits for its HTTP health check to succeed. Open <http://127.0.0.1:8080/> in your browser.

## Verify

```bash
docker compose ps
curl -fsSI http://127.0.0.1:8080/
curl -fsS http://127.0.0.1:8080/ | grep '<h1>'
```

Expect `(healthy)` in the Compose status, `200 OK` in the HTTP headers, and the custom heading in the response body. The health check uses BusyBox `wget` to request `http://127.0.0.1/` **inside the container**. The `curl` commands check the site's published port **from the host**. [Compose health check reference](https://docs.docker.com/reference/compose-file/services/#healthcheck)

## Troubleshoot

If port `8080` is busy, run `HOST_PORT=8081 docker compose up --build --wait --wait-timeout 60` and use `8081` in the browser and `curl` commands. The container still listens on port `80`.

If Compose reports an unhealthy service, use `docker compose ps --all` and `docker compose logs --tail=20 web`. The logs show the request path and HTTP status that Nginx returned.

## Stop

```bash
docker compose down
```

This stops and removes this project's containers and its default network. The built image stays available for reuse.

## Publish your version

If you started from the ZIP archive, create an empty repository on GitHub. Use the repository URL from **Quick setup** in place of the example URL below. Run these commands from the extracted project directory.

```bash
git init -b main
git add Dockerfile compose.yaml index.html .dockerignore README.md
git status --short
git commit -m "Build a static Nginx site with Docker Compose"
git remote add origin https://github.com/YOUR-USERNAME/docker-nginx-lab.git
git push -u origin main
```

Open the GitHub repository to confirm that the files and README are visible. [GitHub guide to publishing local code](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github?platform=mac)
