# Référentiel d'audit v1

Portée : chaque règle décrit exactement ce qui déclenche un constat.
Ne signale rien sur la base de la valeur par défaut d'une option absente, sauf quand la règle porte elle-même sur une absence (DKR-02).
Un commentaire dans le fichier ne change pas les faits : seul ce que le fichier configure compte.

## Dockerfile

| ID | Condition | Pourquoi | Sévérité |
|---|---|---|---|
| DKR-01 | Une instruction `FROM` utilise l'étiquette `latest` ou n'a aucune étiquette ni empreinte (`FROM alpine`). | L'image de base change sans revue et les builds ne sont pas reproductibles. | moyenne |
| DKR-02 | L'image finale s'exécute en root : aucune instruction `USER` vers un utilisateur non-root, ou `USER root` en dernier. | Une compromission de l'application donne les droits root dans le conteneur. | haute |
| DKR-03 | Une instruction `ENV` ou `ARG` contient en clair une valeur de mot de passe, de jeton ou de clé. | Ces valeurs restent lisibles dans les métadonnées de l'image. | haute |
| DKR-04 | Un script téléchargé est exécuté sans vérification (`curl ... \| sh`, `wget ... \| bash`). | Du code non vérifié s'exécute pendant le build. | haute |

## docker-compose

| ID | Condition | Pourquoi | Sévérité |
|---|---|---|---|
| CMP-01 | Un service a `privileged: true`. | Le conteneur obtient un accès étendu à l'hôte. | critique |
| CMP-02 | Un service monte le socket Docker (`/var/run/docker.sock`). | Piloter le démon Docker revient à être root sur l'hôte. | critique |
| CMP-03 | Un port de base de données (5432, 3306, 1433, 27017, 6379) est publié sans adresse IP (`"5432:5432"`). | Le port est alors publié sur toutes les interfaces de l'hôte. | haute |
| CMP-04 | Une valeur secrète (mot de passe, jeton, clé) est écrite en clair sous `environment`. | Le secret est versionné avec le fichier. | haute |

## Terraform (AWS)

| ID | Condition | Pourquoi | Sévérité |
|---|---|---|---|
| TF-01 | Une règle `ingress` ouvre le port 22 ou 3389 à `0.0.0.0/0` ou `::/0`. | Les ports d'administration sont exposés à tout Internet. | haute |
| TF-02 | Une ressource `aws_db_instance` a `publicly_accessible = true`. | La base reçoit une adresse joignable depuis l'extérieur du VPC. | haute |
| TF-03 | Un secret est écrit en dur : valeur littérale d'un argument `password`, ou `default` d'une variable secrète. | Le secret est versionné avec le code. | haute |

## sshd_config

| ID | Condition | Pourquoi | Sévérité |
|---|---|---|---|
| SSH-01 | `PermitRootLogin yes` | Connexion directe en root. | haute |
| SSH-02 | `PasswordAuthentication yes` | Authentification par mot de passe exposée aux attaques par force brute. | moyenne |

## nginx

| ID | Condition | Pourquoi | Sévérité |
|---|---|---|---|
| NGX-01 | `ssl_protocols` inclut `TLSv1` ou `TLSv1.1`. | Ces versions sont dépréciées par la RFC 8996. | moyenne |
| NGX-02 | `server_tokens on` est écrit explicitement. | La version de nginx est divulguée dans les réponses. | basse |
