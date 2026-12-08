# UniRide - déploiement Docker

Ce dépôt regroupe les fichiers Docker Compose et les scripts SQL utilisés pour lancer les différents services de UniRide.

UniRide est une application de covoiturage destinée aux étudiants. Le frontend, le backend et l'infrastructure de déploiement sont répartis dans trois dépôts :

- [UniRide-SApp](https://github.com/nayren23/UniRide-SApp) - interface Angular ;
- [UniRide-SME](https://github.com/nayren23/UniRide-SME) - API Flask ;
- `UniRide-DEPLOYMENT` - orchestration des services et initialisation de PostgreSQL.

## Services

Le fichier `docker-compose.yml` déclare les services suivants :

| Service | Rôle | Port publié dans la configuration actuelle |
|---|---|---:|
| `uniride_frontend` | Interface web Angular | `4200` |
| `uniride_backend` | API Flask | `5050` |
| `uniride_redis` | Cache et file de tâches | `6379` |
| `uniride_db` | Base PostgreSQL | Pas de port hôte déclaré |
| `uniride_pgadmin` | Interface d'administration PostgreSQL | `80` |

Le Compose actuel utilise des images déjà publiées pour le frontend et le backend. Il ne contient pas de section `build` : `docker compose up --build` ne construit donc pas ces deux images à partir des dépôts sources.

## Prérequis

- Docker Engine
- Le plugin Docker Compose
- Les fichiers de configuration d'environnement attendus par `docker-compose.yml`
- Les certificats TLS requis par les conteneurs

## Préparer l'environnement

Le fichier Compose référence actuellement des fichiers sous `env/`, notamment :

- `env/uniride-backend-template.env`
- `env/uniride-db-template.env`
- `env/uniride-pgadmin-template.env`

Ils contiennent les paramètres nécessaires au backend, à PostgreSQL et à pgAdmin. Remplacez les valeurs d'exemple par celles de votre environnement avant le lancement. Utilisez des secrets dédiés à cet environnement et ne commitez jamais de véritables mots de passe, clés API, secrets JWT ou clés privées dans un dépôt public.

Le dossier `certs/` doit contenir les certificats attendus par les conteneurs. Les clés privées doivent rester locales et ne pas être versionnées.

## Lancer les services

Depuis la racine du dépôt :

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Pour suivre les journaux :

```bash
docker compose logs -f
```

Pour arrêter les conteneurs :

```bash
docker compose down
```

Les images référencées dans le Compose doivent être disponibles dans le registre configuré. Si vous modifiez les sources du frontend ou du backend, construisez et publiez les images correspondantes avant de relancer cette configuration.

## Base de données et fichiers persistants

Le dossier `db-script/` contient :

- `schema_uniride.sql` : création de la structure PostgreSQL ;
- `insertion_uniride.sql` : insertion des données initiales.

Ces scripts sont montés dans le répertoire d'initialisation de l'image PostgreSQL. Ils sont exécutés lors de l'initialisation d'un répertoire de données PostgreSQL vide ; ils ne réinitialisent pas automatiquement une base déjà créée.

Les volumes montés par la configuration actuelle conservent notamment :

- `postgres-data/` : données PostgreSQL ;
- `documents/` : documents téléversés par les utilisateurs ;
- `certs/` : certificats utilisés par les services.

## Points à revoir avant une exposition sur Internet

Cette configuration est une base de lancement pour le projet ; elle ne doit pas être publiée telle quelle sur un VPS accessible depuis Internet sans revue préalable.

En particulier :

- Redis est publié sur le port hôte `6379` dans le Compose actuel ; ce port ne devrait pas être ouvert publiquement.
- pgAdmin est publié sur le port `80` ; son accès doit être restreint et protégé.
- les valeurs d'environnement doivent être externalisées et remplacées par des secrets propres au serveur ;
- les certificats, les règles réseau, les sauvegardes et la restauration des données doivent être configurés pour l'environnement cible ;
- les documents téléversés doivent être pris en compte dans toute procédure de remise à zéro, pas seulement la base PostgreSQL.

Pour une démonstration publique, utiliser exclusivement des comptes, trajets et documents fictifs. Une remise à zéro complète doit traiter la base, les documents stockés et les données temporaires dans Redis.

## Équipe

Projet réalisé avec Yassine Hamidi, Ayoub Bouaziz, Steven Yang et Grégoire Faure.

## Licence

Consulter le fichier `LICENSE` de ce dépôt pour les conditions de réutilisation.
