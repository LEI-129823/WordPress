# WordPress

Engenharia de Software — Ficha laboratorial nº 6 (LEI 2026/2027)
Pedro Victor — 129823 — [LEI-129823](https://github.com/LEI-129823)

Site WordPress com o meu CV, executado numa aplicação multi-contentor Docker
(WordPress + MySQL + phpMyAdmin) configurada com Docker Compose.

## Acesso

| Serviço | URL | Utilizador | Password |
|---|---|---|---|
| Site | http://localhost (porta **80**) | — | — |
| wp-admin | http://localhost/wp-admin/ | `pedro` | `Password123` |
| phpMyAdmin | http://localhost:8081 | `root` | valor de `MYSQL_ROOT_PASSWORD` no `.env` |

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- 3 contentores (wordpress, db, phpmyadmin) e a rede wpnet
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Executar

```powershell
Copy-Item .env.example .env      # definir as passwords
docker compose up -d
```

## Repor o site a partir deste repositório

```powershell
docker compose up -d
# base de dados
Get-Content db\backup.sql -Raw | docker exec -i -e MYSQL_PWD=<MYSQL_ROOT_PASSWORD> wp-mysql mysql -uroot wordpress
# temas, plugins e uploads
docker cp .\wp-content\. wp-wordpress:/var/www/html/wp-content
docker exec wp-wordpress chown -R www-data:www-data /var/www/html/wp-content
```

## Como foram gerados o backup e o wp-content

```powershell
docker exec <ID_contentor_MySQL> mysqldump -uroot -p<MYSQL_ROOT_PASSWORD> --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
docker cp <ID_contentor_wordpress>:/var/www/html/wp-content ./wp-content
```

