# UniRide - déploiement Docker

Ce dépôt regroupe la configuration Docker Compose et les scripts SQL utilisés pour lancer les services de UniRide.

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

Le Compose utilise des images déjà publiées pour le frontend et le backend. Il ne contient pas de section `build` : `docker compose up --build` ne construit donc pas ces images à partir des dépôts sources.

## Prérequis

- Docker Engine ;
- le plugin Docker Compose ;
- les fichiers d'environnement locaux décrits ci-dessous ;
- les certificats TLS attendus par les conteneurs.

## Préparer l'environnement

Les fichiers versionnés dans `env/` sont des exemples sans secrets. Créez les fichiers locaux utilisés par Compose :

```bash
cp env/uniride-backend.env.example env/uniride-backend.env
cp env/uniride-db.env.example env/uniride-db.env
cp env/uniride-pgadmin.env.example env/uniride-pgadmin.env
```

Renseignez ensuite les valeurs propres à votre environnement, notamment les secrets Flask/JWT, les identifiants SMTP, les paramètres PostgreSQL et le mot de passe pgAdmin. `DB_PWD` dans le fichier backend doit être identique à `POSTGRES_PASSWORD` dans le fichier PostgreSQL.

Les fichiers `*.env` locaux sont ignorés par Git ; seuls les fichiers `*.env.example` doivent être versionnés. Ne commitez jamais de mots de passe, clés API privées, secrets JWT ou autres secrets d'environnement.

Le backend lit également des paramètres numériques obligatoires (durées JWT, durée de validité des liens e-mail, taille maximale des fichiers, paramètres de trajet et de cache). Ils sont listés dans l'exemple backend : ne supprimez pas ces variables sans adapter le code Flask.

Créez les répertoires persistants et les emplacements de documents attendus :

```bash
mkdir -p certs postgres-data \
  documents/profile-pictures \
  documents/licenses \
  documents/id-cards \
  documents/school-certificates \
  documents/insurance
```

Placez les certificats dans `certs/` avec les noms référencés par `CERTIFICATE_CRT_FOLDER` et `CERTIFICATE_KEY_FOLDER`. Les clés privées doivent rester locales et ne pas être versionnées.

### Configuration du frontend

Le frontend Angular de l'image publiée embarque sa configuration dans le bundle compilé. Le fichier `env/uniride-frontend-template.env` n'était référencé ni par Compose ni par le code Angular au runtime ; il a donc été retiré pour ne pas laisser penser qu'il configure le conteneur. Modifier `BACK_URL`, `FRONT_URL` ou la clé Google Maps nécessite actuellement de reconstruire l'image frontend avec la configuration adaptée. Une injection de configuration au démarrage du conteneur demanderait une évolution séparée du frontend.

## Vérifier et démarrer

Depuis la racine du dépôt, après avoir créé les fichiers locaux et renseigné les valeurs :

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Pour suivre les journaux :

```bash
docker compose logs -f
```

Pour arrêter les conteneurs sans supprimer les données persistantes :

```bash
docker compose down
```

Les images référencées dans le Compose doivent être disponibles dans le registre configuré. Si vous modifiez les sources du frontend ou du backend, construisez et publiez les images correspondantes avant de relancer cette configuration.

## Base de données et données persistantes

Le dossier `db-script/` contient :

- `schema_uniride.sql` : création de la structure PostgreSQL ;
- `insertion_uniride.sql` : insertion des données initiales.

Ces scripts sont exécutés par l'image PostgreSQL lors de l'initialisation d'un répertoire de données vide. Ils ne réinitialisent pas automatiquement une base déjà créée.

Les répertoires locaux conservés entre les redémarrages sont :

- `postgres-data/` : données PostgreSQL ;
- `documents/` : documents téléversés ;
- `certs/` : certificats utilisés par les services.

Ils sont ignorés par Git afin d'éviter de versionner des données utilisateurs ou des éléments sensibles.

## Points à revoir avant une exposition sur Internet

Cette configuration constitue une base de lancement pour le projet ; elle ne doit pas être exposée telle quelle sur un VPS accessible depuis Internet sans revue préalable.

En particulier :

- Redis est publié sur le port hôte `6379` ; ce port ne devrait pas être ouvert publiquement ;
- pgAdmin est publié sur le port `80` ; son accès doit être restreint et protégé ;
- les certificats, les règles réseau, les sauvegardes et la restauration doivent être configurés pour l'environnement cible ;
- les valeurs de démonstration doivent être remplacées et les secrets gérés hors du dépôt ;
- les documents téléversés doivent être protégés et inclus dans toute procédure de sauvegarde ou de remise à zéro.

Pour une démonstration publique, utiliser exclusivement des comptes, trajets et documents fictifs. Une remise à zéro complète doit traiter la base PostgreSQL, les fichiers de `documents/` et les données temporaires de Redis, pas uniquement la base.

Le Dockerfile backend actuel transforme encore certaines variables de configuration en `ENV` pendant le build de l'image. Le fichier runtime local les fournit désormais aussi, mais cette duplication devra être supprimée lors d'une évolution séparée du dépôt backend pour éviter de dépendre de paramètres intégrés à l'image.

## Équipe

Projet réalisé avec Yassine Hamidi, Ayoub Bouaziz, Steven Yang et Grégoire Faure.

## Licence

Consulter le fichier `LICENSE` de ce dépôt pour les conditions de réutilisation.
