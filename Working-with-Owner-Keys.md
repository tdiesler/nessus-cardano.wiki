## 1. Installing Docker

Installing Docker on a Mac is easy. Simply follow the install instructions for [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac/).

When done, start a Terminal and type ...

```bash
$ docker run --rm centos echo "Hello Cardano"
Hello Cardano
```

## 2. Running a Node

Now lets start the Cardano relay node.

```
$ docker run --detach \
    --name=relay \
    -p 3001:3001 \
    -v shelley-data:/opt/cardano/data \
    nessusio/cardano run

$ docker logs -f relay
```

## CLI First Steps

TBD

## Generating an New Address

TBD

## Sending ADA

TBD

