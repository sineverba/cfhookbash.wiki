+ Pull from Docker Hub: `docker pull sineverba/cfhookbash:latest`

+ Make a first run, it will auto-register and will create the correct directories and files:

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated --name cfhookbash sineverba/cfhookbash:latest
```
+ Edit `data/config`, `data/config.sh` and `data/domains.txt`

+ Rerun it:

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated --name cfhookbash sineverba/cfhookbash:latest
```

+ To force renew, pass the `ENV VAR` `FORCE_RENEW=TRUE` (caps lock for TRUE)

```shell
$ docker run -it --rm -v $(pwd)/data:/app/dehydrated -e FORCE_RENEW=TRUE --name cfhookbash sineverba/cfhookbash:latest
```

+ If you launch docker with stage url, removing it LE blocks you, requesting to re-register. Simply delete the `data/accounts` folder and relaunch (2 times) the docker.
