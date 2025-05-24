## Command 

```
docker network create mac-network

docker run --name mac-postgres -p 5432:5432 -e POSTGRES_PASSWORD=password --network mac-network -d postgres 

docker run --name mac-pgadmin -p 5050:80 -e 'PGADMIN_DEFAULT_EMAIL=admin@admin.com' -e 'PGADMIN_DEFAULT_PASSWORD=password' --network mac-network -d dpage/pgadmin4

```

## Reference 
* https://dev.to/yogesnsamy/how-to-run-postgresql-and-pgadmin-on-docker-2glg