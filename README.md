# my-web

A tiny web page served by nginx in a container, built with Podman.

## Build

    podman build -t my-web .

## Run

    podman run -d --name my-web -p 8080:80 localhost/my-web
    curl http://localhost:8080

## Clean up

    podman rm -f my-web
