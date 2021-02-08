## Pull from Docker Hub

```shell
$ docker pull sineverba/cfhookbash:latest
```

## Make a first run, it will auto-register and will create the correct directories and files:

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated --name cfhookbash sineverba/cfhookbash:latest
```
## Edit necessary files

+ `data/config`
+ `data/config.sh`
+ `data/domains.txt`

## Rerun it:

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated --name cfhookbash sineverba/cfhookbash:latest
```

## How to force renew

Pass the `ENV VAR` `FORCE_RENEW=TRUE` (caps lock for TRUE)

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated -e FORCE_RENEW=TRUE --name cfhookbash sineverba/cfhookbash:latest
```
## Migrating from stage version of Let's Encrypt to live version

If you launch docker with stage url, removing it LE blocks you, requesting to re-register. Simply delete the `data/accounts` folder and relaunch (2 times) the docker.

## Crontab usage

Every monday, at 4AM

```shell
0 4 * * 1 docker run --rm -v /home/<USER>/cfhookbash/data:/app/dehydrated sineverba/cfhookbash:latest >> /home/<USER>/cfhookbash/log-cron-`date +\%Y-\%m-\%d-\%H-\%M-\%S`.log 2>&1
```
