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

In a minute, we are going to run `cardano-cli` and to save us a lot of headache, complexities and confusion we define a simple alias for that. At this point of our journey, we don't actually need to understand the intricate details of how all this works - we can revisit this later if we want to.

### Define the cardano-cli alias

```
$ alias cardano-cli="docker run -it --rm \
  -v ~/cardano:/var/cardano/local \
  -v shelley-data:/opt/cardano/data \
  nessusio/cardano cardano-cli"
```

### Getting the current Slot Number

```
$ cardano-cli query tip --mainnet

{
    "blockNo": 5235384,
    "headerHash": "99c4b81754b0e7dbdc1af1e4381ffbe47472846f892b4751a6112f452e652d32",
    "slotNo": 19607933
}
```

Ok, the CLI is working. Lets now use it to generate a new address.

## 4. Generating a New Payment Address

First, we need to create a few output directories.

### Create a few output directories 

```
$ mkdir -p ~/cardano/keys/xmas
$ mkdir -p ~/cardano/scratch
```

### Generate a Payment Key Pair

```
$ cardano-cli address key-gen \
    --verification-key-file /var/cardano/local/keys/xmas/payment.vkey \
    --signing-key-file /var/cardano/local/keys/xmas/payment.skey
```

### Generate a Payment Address

```    
$ cardano-cli address build \
    --mainnet \
    --payment-verification-key-file /var/cardano/local/keys/xmas/payment.vkey \
    --out-file /var/cardano/local/keys/xmas/payment.addr
```

### Securely store these Payment Keys

This payment address and associated keys could be used in two ways

1. We use it only once as an intermediary address 
2. We reuse this address when we want to withdraw again

For this tutorial we choose the latter option so we can demonstrate how to securely store these generated keys.

```
# Change the owner of the generated files 
$ sudo chown -R $USER.$USER ~/cardano/keys/xmas

$ zip -re cardano-xmas-keys.zip ~/cardano/keys/xmas

Enter password: ***
Verify password: ***
  adding: home/pi/cardano/keys/xmas/ (stored 0%)
  adding: home/pi/cardano/keys/xmas/payment.skey (deflated 22%)
  adding: home/pi/cardano/keys/xmas/payment.vkey (deflated 26%)
  adding: home/pi/cardano/keys/xmas/payment.addr (stored 0%)
```

Make sure you enter a strong password, which [Keeper](https://keepersecurity.com) can generate for you. Then, store the `cardano-xmas-keys.zip` file together with the password in a Keeper record. Should this payment address ever contain a significant amount of ADA, you would not want to loose this archive nor forget its associated password.

### Send a little ADA to this Payment Address

Before we can proceed, we need a little ADA to pay for transaction fees. 

```
$ PAYMENT_ADDR=`cat cardano/keys/xmas/payment.addr`
$ echo "${PAYMENT_ADDR}"
```

Send as little as 2 ADA from your Daedalus Wallet to that payment address.

You can now repeatedly check this address until your ADA arrives.

```
$ cardano-cli query utxo \
    --address ${PAYMENT_ADDR} \
    --allegra-era \
    --mainnet  
```

Note, that this will only work when your Relay Node is fully synced.

When your ADA has arrived, we can continue with withdrawing rewards.

## 5. Withdrawing Rewards

WIP - Don't do this just yet.

Lets assume we have our keys securely stored in an encrypted archive called `cardano-owner-keys.zip`. 
From that archive we extract the `stake.*` keys like this ...

```
$ unzip cardano-owner-keys.zip **/stake.*

 extracting: cardano/keys/owner/stake.addr
  inflating: cardano/keys/owner/stake.skey
  inflating: cardano/keys/owner/stake.vkey
```

### Get the reward account balance

```
$ STAKE_ADDR=`cat cardano/keys/owner/stake.addr`
$ PAYMENT_ADDR=`cat cardano/keys/owner/payment.addr`
$ echo "${STAKE_ADDR} => ${PAYMENT_ADDR}"

$ cardano-cli query stake-address-info \
    --mainnet \
    --allegra-era \
    --address ${STAKE_ADDR}

    {
        "address": "stake1u99kutg86swlzyvzvqquqmmu5v6gs22jdfngh6pld5d75yssvx8gv",
        "delegation": "pool1n6qqnvjfzskcq9zdld5pnp8q3ktd28pqsh5tkmvarqcayr76puv",
        "rewardAccountBalance": 562766989
    }
```
## 6. Sending ADA

TBD


