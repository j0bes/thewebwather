# Roadmap apprentissage (T2W)

> Débuté le 08/12/2026

**Sommaire**

* [WSL 2](./perso.md#wsl)
* [Docker](./perso.md#docker)
    * [Composants](./roadmap.md#les-composants-de-docker)
    * [Network](./roadmap.md#docker-network)
    * [Compose](./roadmap.md#docker-compose)

## WSL 2

WSL est un fonctionnalité Windows qui permet d'exécuter un environnement Linux au sein de Windows, sans vm ni dual boot.

Les fichiers sont stocké en dehors des disques principaux de Windows (`C:\`). Mais sont complètement accèssible depuis windows. Et au contraire, depuis WSL les fichiers Windows ne sont pas accessibles.

Dans mon projet **The Web Watcher** (*T2W*), j'utiliserai WSL afin de construire le projet dans un environnement **Linux**, ainsi que [Docker](./perso.md#docker) pour faciliter la portabilité et la compatibilité de celui-ci.

## Docker

Docker est une plateforme de conteneurisation qui permet d'empaqueter des applications et toutes leurs dépendances dans des conteneurs légers et portables.

Comme j'utilise **Docker Desktop**, il est obligatoire de le lancer sur Windows pour pouvoir y avoir accès dans **WSL**.

```bash
docker ps     # affiche les conteneurs en cours d'exécution
docker ps -a  # affiche tous les conteneurs
```

### Les composants de Docker

| Composant | Fonction | 
| --- | --- |
| Image | On peut comparer une image à une template, une configuration d'application déjà prête à l'emploi (*versions, paramètres, etc*). |
| Conteneur | C'est l'instance créé grâce à l'image.  | 
| Volume | Une sorte de stockage qui n'est pas rataché à un conteneur. C'est-à-dire, on peut très bien supprimé un conteneur, garder le volume et le remettre sur un nouveau conteneur. Le volume sera intacte.| 

> **Remarque** :<br>
> Un contenur possède une couche d'écriture, qui stock les données sur le disque du conteneur. **Indépendante du volume**.

### Conteneurs

*A préciser...*

```bash
docker run
```

**Options**

| Paramètre | Fonction |
| --- | --- |
| `-d` | *detached mode* : Exécution en arrière-plan |
| `-i` (stdin_open) | Maintien de l'entrée standard ouverte |
| `-t` (tty) | Allocation d'un pseudo-terminal | 

### Docker Network

**Docker** possède son propre système de réseau personnalisé. Avec les 3 types réseaux suivants :
* **BRIDGE** : *Réseau virtuel dans lequel chaque conteneur possède sa propre adresse IP. L'accès à Internet passe généralement par du NAT.*
* **HOST** : *Le conteneur partage la pile réseau de l'hôte. Ce n'est pas un réseau Host-only.*
* **NONE** :  Le conteneur ne dispose d'aucune connectivité réseau, hormis sa boucle locale.

> Le `scope local` signifie que le réseau est géré localement par le moteur Docker.

```bash
docker network ls                        # affiche les réseaux
docker network create watcher-network    # crée le réseau de test

# Crée un conteneur dans le nouveau réseau
docker run --name ma1 --network watcher-network alpine sh
```

Lorsque l'on crée un réseau personnalisé sur **Docker**, cela implique explicitement la création d'un **DNS Docker**. Ce qui va donc permettre aux machines au sein de ce réseau de communiquer entre elles sans même avoir besoin de connaître leurs ip. 

Il est donc possible de ping une autre machine comme ceci :
```bash
ping -c 4 machine2
```

### Docker Compose

**Docker Compose** permet de faciliter la configuration et la création de service, de réseau et de volume.

Au lieu de devoir tout taper en commande dans le terminal : `docker volume create ...`, `docker network create ...` ou encore `docker run ...`. On peut maintenant centraliser tout ça dans un fichier `compose.yaml`.

**Exemple de fichier `compose.yaml`**

```bash
services:
    machine1:
       image: alpine
       stdin_open: true
       tty: true
       volumes:
           - test-data:/data
       networks:
           - test-network
    machine2:
        image: alpine
        stdin_open: true
        tty: true
        networks:
            - test-network

volumes:
    test-data:

networks:
    test-network:
        driver: bridge
```

Pour vérifier qu'une config est valide, dans le dossier du fichier `compose.yaml`, on tape la commande :

```bash
docker compose config
# renvoie soit des erreurs, soit le fichier si valide
```

Ensuite chaque conteneur qui seront créés suiveront la convention de nommage suivante :

`<projet>-<service>-<numéro>`

Par exemple : `docker-learning-machine1-1`

> Le suffixe `-1` correspond au numéro d'instance du service. Docker Compose permet effectivement de créer plusieurs instances d'un même service.

**Commandes relatives à Compose**

| Commande | Fonction | 
| --- | --- |
`docker compose up -d` | Créer et démarrer les services : *avec l'option `-d` pour l'exec en arrière plan* 
`docker compose stop` | Arrêter les services
`docker compose start` | Redémarrer les services existants
`docker compose down` | Supprimer les conteneurs et les réseaux du projet
`docker compose down -v` | Supprimer également les volumes gérés par Compose
`docker compose logs` | Consulter les journaux
`docker compose exec` | Exécuter une commande dans un service actif
`docker compose ps`	| Consulter l'état des services

### Conclusion Docker Compose

Voici donc quelques commandes de **Docker Compose** qui me seront surement utile en production :

| Situation | Commande adaptée |
| --- | --- |
Arrêter temporairement l'application | `docker compose stop`
Relancer les conteneurs arrêtés | `docker compose start`
Supprimer les conteneurs en conservant les données	| `docker compose down`
Appliquer une modification de configuration	| `docker compose up -d`
Réinitialiser entièrement un environnement de test | `docker compose down -v`