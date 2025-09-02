# Local Hive Metastore + Postgres Setup with Docker

This project provides a **local Hive Metastore setup backed by Postgres**, designed for integration with Trino, Spark, or other query engines. The setup uses Docker and Docker Compose to orchestrate the environment.  

It includes:

- Hive Metastore configured to use Postgres instead of Derby.
- Postgres container with preconfigured user and database.
- Dockerfiles for both services.
- `docker-compose.yml` to bring everything up easily.

---

## 📂 Project Structure
```
.
├── docker-compose.yml
├── postgres/
│   ├── Dockerfile
│   └── initdb/
│       └── 01-create-db.sql
└── hive-metastore/
    ├── Dockerfile
    └── postgresql-42.7.7.jar
```


### Folder Explanation

- `postgres/`  
  Dockerfile and initialization scripts for Postgres.  
  - `initdb/01-create-db.sql` creates the database and user for Hive Metastore.  

- `hive-metastore/`  
  Dockerfile for Hive Metastore including the Postgres JDBC driver.  

- `postgresql-42.7.7.jar`  
  Required JDBC driver for Hive Metastore to connect to Postgres.  

- `docker-compose.yml`  
  Orchestrates both containers together.  

---

## ⚙️ Step 1 — Download Postgres JDBC driver

Hive Metastore requires the Postgres JDBC driver. Place it in `hive-metastore/`:

```bash
curl -L -o hive-metastore/postgresql-42.7.7.jar \
https://repo1.maven.org/maven2/org/postgresql/postgresql/42.7.7/postgresql-47.7.7.jar
```

### Build and Start Containers

```docker-compose build```

### Start containers in detached mode       
```docker-compose up -d ```