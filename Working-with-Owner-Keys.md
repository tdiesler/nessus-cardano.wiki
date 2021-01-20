## 1. Installing Docker

Installing Docker on a Mac is easy. For this tutorial we use [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac/).

When done, open a Terminal and type ...

```bash
$ docker run --rm centos echo "Hello Cardano"
```

This should download the [centos](https://hub.docker.com/_/centos/) image and echo "Hello Cardano". 

When you see that message, your Docker environment is working and we can continue with running a node. 

## 2. Running a Node

Now, lets start a Cardano Relay Node like this ...

```
$ docker run --detach \
    --name=relay \
    -p 3001:3001 \
    -e CARDANO_UPDATE_TOPOLOGY=true \
    -v shelley-data:/opt/cardano/data \
    nessusio/cardano run

$ docker logs -f relay
```

The `docker logs` command follows the console output of a running container. You should see block data coming in and the tip counting up to > 19.000.000 - this will take a while. You can get out of that log process with `Ctrl+C`. You can also close the Terminal window and come back to it later.

For a quick check whether your container is still running, do ...

```
$ docker ps

CONTAINER ID   IMAGE                          COMMAND                  CREATED       STATUS       PORTS                    NAMES
461a62f60236   nessusio/cardano:1.24.2-rev7   "/opt/cardano/entryp…"   2 hours ago   Up 2 hours   0.0.0.0:3001->3001/tcp   relay
```

Details about the [nessusio/cardano](https://github.com/tdiesler/nessus-cardano) image are [here](https://hub.docker.com/r/nessusio/cardano).

## 3. CLI First Steps

TBD

## 4. Generating an New Address

TBD

## 5. Withdrawing Rewards

TBD

## 6. Sending ADA

TBD


