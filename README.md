# Code Clash – DOMjudge

Plateforme de concours de programmation basée sur [DOMjudge](https://www.domjudge.org/), déployée avec Docker Compose et utilisable sur un réseau local.

## Architecture

| Service | Image | Rôle |
|---|---|---|
| `mariadb` | `mariadb` | Base de données |
| `domserver` | `domjudge/domserver` | Interface web + API (port `8080`) |
| `judgehost` | `domjudge/judgehost` | Compile et exécute les soumissions |

## Prérequis

- Docker et Docker Compose **>= 2.15** (nécessaire pour la clé `cgroup: host`)
- Linux avec cgroup v2 (testé sur openSUSE)
- Port `8080` disponible

## Installation

### 1. Cloner le projet

```bash
git clone (https://github.com/acm-eniso-coders/Domjudge.git)
cd code-clash-domjudge
```

### 2. Configurer les secrets

Crée un fichier `.env` (à ne **jamais** versionner, ajoute-le au `.gitignore`) :

```env
MYSQL_ROOT_PASSWORD=change-me-root
MYSQL_PASSWORD=change-me-db
JUDGEDAEMON_PASSWORD=change-me-judgehost
```

### 3. Fichier `docker-compose.yml`

```yaml
services:
  mariadb:
    image: mariadb
    container_name: domjudge-mariadb
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_USER=domjudge
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=domjudge
    command: --max-connections=1000 --max-allowed-packet=512M --innodb_snapshot_isolation=OFF
    volumes:
      - mariadb_data:/var/lib/mysql

  domserver:
    image: domjudge/domserver:latest
    container_name: domjudge-domserver
    restart: always
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    environment:
      - MYSQL_HOST=mariadb
      - MYSQL_USER=domjudge
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=domjudge
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}

  judgehost:
    image: domjudge/judgehost:latest
    container_name: domjudge-judgehost
    restart: always
    privileged: true
    cgroup: host
    hostname: judgehost-0
    depends_on:
      - domserver
    environment:
      - DOMSERVER_BASEURL=http://domserver/
      - JUDGEDAEMON_USERNAME=judgehost
      - JUDGEDAEMON_PASSWORD=${JUDGEDAEMON_PASSWORD}
      - DAEMON_ID=0
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw

volumes:
  mariadb_data:
```

Points importants :

- `cgroup: host` est obligatoire pour le judgehost avec cgroup v2.
- `--innodb_snapshot_isolation=OFF` évite les erreurs avec MariaDB 11+ (voir [issue #2848](https://github.com/DOMjudge/domjudge/issues/2848)).

### 4. Démarrer

```bash
docker compose up -d
docker ps
```

Les trois conteneurs doivent être `Up` (le domserver passe à `healthy` après un moment).

## Premier démarrage

### Mot de passe admin

```bash
docker exec domjudge-domserver cat /opt/domjudge/domserver/etc/initial_admin_password.secret
```

Pour le réinitialiser :

```bash
docker exec domjudge-domserver /opt/domjudge/domserver/webapp/bin/console domjudge:reset-user-password admin
```

Connexion : <http://localhost:8080/login> avec l'utilisateur `admin`.

### Mot de passe du judgehost

Le judgehost doit utiliser le mot de passe attendu par le domserver :

```bash
docker exec domjudge-domserver cat /opt/domjudge/domserver/etc/restapi.secret
```

Le mot de passe est le dernier champ de la ligne. Reporte-le dans `JUDGEDAEMON_PASSWORD` puis :

```bash
docker compose up -d --force-recreate judgehost
docker logs -f domjudge-judgehost
```

Tu dois voir `Registering judgehost ...` puis `No submissions in queue, waiting...`.

## Utilisation

### Créer une équipe et un utilisateur

1. `Jury > Teams` : créer l'équipe (ou utiliser **Import teams** pour un lot).
2. `Jury > Users` : créer un utilisateur avec le rôle **Team member** lié à l'équipe.

> Un compte `admin` ou `judge` sans équipe ne peut pas soumettre. Il faut un compte lié à une équipe.

### Soumettre une solution

1. Se connecter avec un compte équipe.
2. Cliquer sur **Submit**, choisir le fichier, le problème et le langage.
3. Suivre le verdict dans la liste des soumissions.

Exemple pour le problème de démo « Hello World » :

```cpp
#include <iostream>
int main() {
    std::cout << "Hello world!" << std::endl;
    return 0;
}
```

### Gérer le contest

`Jury > Contests` > **Edit** : définir le début, la fin, le gel du scoreboard. Le contest de démo dure 5 heures ; une fois terminé, les soumissions sont refusées, il suffit de modifier **End time**.

## Déploiement sur réseau local

1. Trouver l'IP de la machine :
   ```bash
   ip -4 addr show | grep inet
   ```
2. Ouvrir le port (firewalld) :
   ```bash
   sudo firewall-cmd --permanent --add-port=8080/tcp
   sudo firewall-cmd --reload
   ```
3. Accéder depuis un autre appareil : `http://<IP-du-serveur>:8080`
4. Fixer l'IP (réservation DHCP sur le routeur ou IP statique).

Si la page ne s'ouvre pas, vérifier que le Wi-Fi n'a pas l'isolation des clients activée (fréquent sur les réseaux d'école).

### Ajouter des judgehosts

Chaque judgehost juge une soumission à la fois. Sur une autre machine, lancer le conteneur judgehost avec :

```yaml
environment:
  - DOMSERVER_BASEURL=http://<IP-du-serveur>:8080/
  - JUDGEDAEMON_USERNAME=judgehost
  - JUDGEDAEMON_PASSWORD=<mot-de-passe>
  - DAEMON_ID=1   # unique pour chaque judgehost
```

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Judgehost en `Restarting`, erreur « Cgroups not configured properly » | cgroup v2 | Ajouter `cgroup: host` au service judgehost |
| `services.judgehost.cgroupns ... schema` | Mauvais nom de clé | Utiliser `cgroup: host` (pas `cgroupns`) |
| Judgehost : erreur `401` | Mauvais mot de passe | Utiliser le contenu de `restapi.secret` |
| Avertissement « InnoDB snapshot isolation is enabled » | MariaDB 11+ | Ajouter `--innodb_snapshot_isolation=OFF` |
| `403 Forbidden` sur `/jury/` | Compte sans `ROLE_JURY` | Se connecter en `admin` |
| Pas de bouton **Submit** | Compte sans équipe | Utiliser un compte lié à une équipe |
| Soumissions refusées | Contest terminé | Modifier **End time** du contest |
| `wrong-answer` | Sortie différente de l'attendu | `Jury > Submissions` > soumission > comparer **Program output** et **Jury answer** |

## Commandes utiles

```bash
docker compose up -d                       # démarrer
docker compose down                        # arrêter (données conservées)
docker compose logs -f judgehost           # logs du judgehost
docker compose restart domserver judgehost # redémarrer
docker compose down -v                     # ATTENTION : supprime aussi la base
```

## Sécurité

- Ne jamais commiter le `.env` ni de mots de passe en clair.
- Changer les mots de passe par défaut (`admin`, `judge`, `demo`) avant d'ouvrir la plateforme aux participants.
- Ne pas exposer MariaDB (aucun port publié dans ce compose).
- Le judgehost tourne en mode `privileged` : à réserver à un réseau de confiance.

## Ressources

- [Documentation DOMjudge](https://www.domjudge.org/docs)
- [Format des problèmes (ICPC package)](https://www.domjudge.org/docs/manual/problem-format.html)
