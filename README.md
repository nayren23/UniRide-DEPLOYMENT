# UniRide — Déploiement Docker

Ce dépôt contient la configuration Docker Compose et les scripts SQL nécessaires au déploiement de l'application **UniRide**, une plateforme de covoiturage destinée aux étudiants.

Le projet est organisé en trois dépôts :

- [UniRide-SApp](https://github.com/nayren23/UniRide-SApp) : interface utilisateur Angular.
- [UniRide-SME](https://github.com/nayren23/UniRide-SME) : API backend Flask.
- **UniRide-DEPLOYMENT** : orchestration des services, configuration de l'environnement et initialisation de PostgreSQL.

## Architecture

La stack repose sur quatre services orchestrés avec Docker Compose.

| Service | Rôle | Publication sur l'hôte |
|---|---|---|
| `uniride_frontend` | Interface Angular | `127.0.0.1:4200` |
| `uniride_backend` | API Flask | `127.0.0.1:5050` |
| `uniride_redis` | Cache et file de tâches | Aucune |
| `uniride_db` | Base de données PostgreSQL | Aucune |

### Réseau Docker

Deux réseaux isolent les communications entre les services :

- `frontend` : réseau bridge reliant le frontend et le backend.
- `backend` : réseau bridge interne reliant le backend, PostgreSQL et Redis.

Le backend est connecté aux deux réseaux afin de communiquer avec les services de données tout en conservant son accès sortant aux services externes (SMTP, Google Maps, etc.).

PostgreSQL et Redis ne publient aucun port sur l'hôte. Ils sont uniquement accessibles depuis les conteneurs autorisés sur le réseau interne.

Les ports du frontend et du backend sont liés à `127.0.0.1`, plutôt qu'à toutes les interfaces réseau, afin de limiter leur exposition directe.

Pour un déploiement public, un reverse proxy devra gérer les accès externes, les noms de domaine et le TLS.

## Images Docker

Les images d'infrastructure utilisent des versions explicites :

- PostgreSQL : `postgres:16.16-alpine3.25`.
- Redis : `redis:7.4.11-bookworm`.

Les images applicatives utilisent actuellement les tags :

- `uniride1/uniride_front:latest`.
- `uniride1/uniride_back:latest`.

Ces tags sont conservés car les workflows CI/CD des dépôts applicatifs ne publient actuellement que cette référence. Une évolution de ces workflows devra permettre de publier des tags immuables ou versionnés avant de les épingler dans Compose.

## Prérequis

- Docker Engine.
- Docker Compose v2.
- OpenSSL pour générer les certificats de développement.
- Les fichiers d'environnement locaux.
- Les répertoires nécessaires aux données persistantes et aux documents.

## Préparation de l'environnement

### 1. Créer les fichiers de configuration locaux

Les fichiers versionnés dans `env/` sont des modèles sans secrets.

Copier les exemples :

```bash
cp env/uniride-backend.env.example env/uniride-backend.env
cp env/uniride-db.env.example env/uniride-db.env
```

Renseigner les valeurs adaptées à l'environnement de déploiement.

Les principales configurations concernent :

- les secrets Flask et JWT ;
- les paramètres SMTP ;
- la clé API Google Maps ;
- les paramètres PostgreSQL ;
- les paramètres Redis ;
- les paramètres de fichiers téléversés et de calcul des trajets.

**Important :** `DB_PWD` dans le fichier backend doit correspondre exactement à `POSTGRES_PASSWORD` dans le fichier PostgreSQL.

Pour l'image backend actuellement utilisée, renseigner `FLASK_DEBUG=False` dans `env/uniride-backend.env`. Une valeur vide peut empêcher le démarrage du serveur.

Les fichiers locaux `*.env` sont ignorés par Git. Seuls les fichiers `*.env.example` doivent être versionnés.

Ne jamais committer de mots de passe, clés API, clés privées ou secrets JWT.

### 2. Générer les certificats de développement

Le frontend Angular et le backend Flask utilisent HTTPS dans leur configuration actuelle.

Pour un environnement local de test, générer un certificat autosigné :

```bash
mkdir -p certs
umask 077

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/flask-selfsigned.key \
  -out certs/flask-selfsigned.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

chmod 600 certs/flask-selfsigned.key
chmod 644 certs/flask-selfsigned.crt
```

Les fichiers attendus sont :

```text
certs/
├── flask-selfsigned.crt
└── flask-selfsigned.key
```

Les certificats sont montés en lecture seule dans les conteneurs :

- backend : `/usr/src/app/uniride_sme/certs/` ;
- frontend : `/app/src/app/certs/`.

Le backend utilise les chemins définis par `CERTIFICATE_CRT_FOLDER` et `CERTIFICATE_KEY_FOLDER` dans son fichier d'environnement.

Ces certificats autosignés sont réservés au développement et aux tests. Ils doivent être remplacés par des certificats adaptés avant une exposition publique.

### 3. Préparer les répertoires persistants

Créer les répertoires nécessaires :

```bash
mkdir -p postgres-data \
  documents/profile-pictures \
  documents/licenses \
  documents/id-cards \
  documents/school-certificates \
  documents/insurance
```

La configuration PostgreSQL utilise le sous-répertoire suivant comme répertoire de données :

```text
/var/lib/postgresql/data/pgdata
```

Le dossier local `postgres-data/` est monté dans `/var/lib/postgresql/data`. PostgreSQL initialise ainsi son cluster dans le sous-répertoire `pgdata`, sans être gêné par les fichiers présents à la racine du point de montage.

Les volumes et répertoires locaux ne doivent pas être supprimés lors d'un simple redémarrage de la stack.

## Démarrage de la stack

Après avoir préparé les fichiers d'environnement, les certificats et les répertoires :

### 1. Valider la configuration Compose

```bash
docker compose config --quiet
```

### 2. Récupérer les images

```bash
docker compose pull
```

### 3. Démarrer les services

```bash
docker compose up -d
```

### 4. Vérifier leur état

```bash
docker compose ps
```

Les quatre services principaux disposent de healthchecks.

- PostgreSQL utilise `pg_isready`.
- Redis utilise `redis-cli ping`.
- Le backend vérifie que son port TCP est accessible.
- Le frontend vérifie que son serveur HTTPS répond.

Les dépendances Compose attendent que les services nécessaires soient déclarés `healthy` avant de démarrer les services dépendants.

Ces healthchecks vérifient la disponibilité technique des processus et services. Ils ne constituent pas une validation complète du fonctionnement métier de l'application.

### 5. Consulter les journaux

```bash
docker compose logs -f
```

Pour un service particulier :

```bash
docker compose logs -f uniride_backend
```

## Vérifications fonctionnelles

Après le démarrage, quelques vérifications HTTP permettent de contrôler la disponibilité des applications.

Frontend :

```bash
curl -k -I https://127.0.0.1:4200/
```

Backend :

```bash
curl -k https://127.0.0.1:5050/about/conditions
```

```bash
curl -k https://127.0.0.1:5050/about/privacy
```

Le point d'entrée `/` du backend ne constitue pas une route de santé applicative. Un `404` sur cette URL ne signifie donc pas nécessairement que l'API est indisponible.

## Initialisation et persistance PostgreSQL

Le dossier `db-script/` contient les scripts SQL utilisés lors de l'initialisation de la base :

- `schema_uniride.sql` : création du schéma et des objets PostgreSQL.
- `insertion_uniride.sql` : insertion des données initiales.

Ils sont montés dans `/docker-entrypoint-initdb.d/` et exécutés lors de l'initialisation d'un répertoire de données PostgreSQL vide.

Ces scripts ne sont pas rejoués automatiquement lorsque le cluster existe déjà.

Les données sont conservées dans les répertoires suivants :

| Répertoire | Contenu |
|---|---|
| `postgres-data/` | Cluster PostgreSQL |
| `documents/` | Documents téléversés |
| `certs/` | Certificats utilisés par les applications |

Redis ne dispose pas actuellement de volume de persistance dédié. Ses données de cache et de file de tâches sont donc considérées comme temporaires.

Les données persistantes et les éléments sensibles sont ignorés par Git afin d'éviter leur publication accidentelle.

## Arrêt de la stack

Arrêter les services sans supprimer les données persistantes :

```bash
docker compose down
```

**Attention :** ne pas utiliser `docker compose down -v` lorsque les données doivent être conservées.

Une remise à zéro complète d'un environnement de démonstration doit traiter séparément les données PostgreSQL, les documents téléversés et les données temporaires de Redis.

## Limites avant une mise en production

La configuration actuelle permet de démarrer et de tester les services dans un environnement Docker. Elle ne constitue pas encore une architecture prête pour une exposition publique en production.

Les évolutions suivantes restent nécessaires :

- Mettre en place un reverse proxy avec des certificats TLS adaptés.
- Remplacer les certificats autosignés et les URL locales.
- Adapter la configuration Angular et les règles CORS du backend aux véritables domaines de déploiement.
- Remplacer le serveur de développement Angular (`ng serve`) et le serveur intégré Flask par des serveurs adaptés à la production.
- Faire évoluer les workflows CI/CD pour publier des images applicatives versionnées et immuables.
- Mettre en place une stratégie de sauvegarde et de restauration PostgreSQL.
- Prévoir la supervision, la gestion des journaux et le suivi de disponibilité.
- Utiliser des comptes, trajets et documents fictifs pour les démonstrations publiques.

L'exposition réseau doit rester maîtrisée : PostgreSQL et Redis ne doivent pas être publiés directement sur Internet.

## Équipe

Projet réalisé avec Yassine Hamidi, Ayoub Bouaziz, Steven Yang et Grégoire Faure.

## Licence

Consulter le fichier `LICENSE` de ce dépôt pour connaître les conditions de réutilisation.