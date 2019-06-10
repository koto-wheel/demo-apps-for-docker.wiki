# Créer un certificat autosigné pour un docker registry
```
openssl req -newkey rsa:4096 -nodes -sha256 -keyout /certs/domain.key -x509 -days 10000 -out /certs/domain.crt
```
* Mettre (par exemple) CN à: **registry.example.localnet**

# Démarrage du registry avec les fichiers créés par la commande ci-dessus
```
mkdir -p /certs
docker run -d --restart=always --name registry -v /certs:/certs -e REGISTRY_HTTP_ADDR=0.0.0.0:443 -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key -p 443:443 registry:2
```

# Configuration de dnsmasq pour que registry.example.localnet pointe vers la bonne adresse IP
* Dans **/etc/dnsmasq.d**, créer par exemple le fichier **localnet.conf** avec le contenu suivant:

```
address=/registry.example.localnet/1.2.3.4
```

* Redémarrer dnsmasq

```
systemctl stop dnsmasq 
systemctl start dnsmasq 
```

# Configurer les docker node pour qu'ils interrogent le serveur dnsmasq pour les requêtes DNS
* Dans le fichier **/etc/netplan/50-cloud-init.yaml** mettre le contenu suivant:

```
network:
    ethernets:
        eth0:
            addresses:
            - <node-ip-address>/24
            gateway4: <gateway-ip-address>
            nameservers:
                addresses:
                - <dnsmasq-ip-address>
    version: 2
```
* Prise en compte de la nouvelle configuration
```
netplan apply
```

# Paramétrage du daemon docker pour accepter de travailler avec un registry distant non sécurisé (obsolète)
* Dans le fichier **/etc/docker/daemon.json** mettre le contenu suivant:
```
{
    "insecure-registries" : ["registry.example.localnet:5000"]
}

```

# Sécurisation du registry
* Sur chaque noeud docker, il faut créer le répertoire **/etc/docker/certs.d/registry.example.localnet** puis copier dedans le fichier **domain.crt** (créé plus haut) en le renommant en **ca.crt**
* Redémarrer le service docker

# Démarrage d'un service
* Sur un manager du swarm, il faut lancer la commande suivante:
```
docker stack deploy -c docker-compose.yml gethostname
```

# Démarrage d'un daemon dockerd avec des labels
* Dans le fichier **/etc/docker/daemon.json, ajouter une entrée comme suit:
```
{
        "labels": [
                "localnet.registry=yes"
        ]
}
```

# Pour démarrer un service qui ne devrait tourner que sur le noeud docker ayant le label ci-dessus positionné à yes
* Dans le fichier **docker-compose.yml** avoir quelque chose comme ci-dessous:
```
services:
  registry:
    image: registry:2
    deploy:
      replicas: 1
      placement:
        constraints:
          - engine.labels.localnet.registry == yes
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:443
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
    volumes:
      - "/certs:/certs"
      - "/registry:/var/lib/registry"
    ports:
      - "443:443"
```


