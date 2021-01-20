## 1. Installing Docker

Installing Docker on a Mac is easy. For this tutorial we use [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac/).

When done, open a Terminal and type ...

```bash
$ docker run --rm centos echo "Hello Cardano"
```

This should download the [centos](https://hub.docker.com/_/centos/) image and echo "Hello Cardano". When you see this, your Docker environment is working and we can run the image that we actually want to use. 

## 2. Running a Node

Now lets start the Cardano Relay node. Details about the nessusio/cardano image are [here](https://hub.docker.com/r/nessusio/cardano).

For now, lets just run the image like this ...

```
$ docker run --detach \
    --name=relay \
    -p 3001:3001 \
    -v shelley-data:/opt/cardano/data \
    nessusio/cardano run

$ docker logs -f relay
```

## 3. CLI First Steps

TBD

## 4. Generating an New Address

TBD

## 5. Sending ADA

TBD

## 6. Withdrawing Rewards

TBD

