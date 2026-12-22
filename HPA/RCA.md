# Root Cause Analysis: PostgreSQL Database, Data Visibility, and HTTP 500

**Application:** DevBoard
**Namespace:** `test`
**Database:** PostgreSQL 16
**Deployment:** `my-app`
**Pod reviewed:** `my-app-76556d9869-nbj88`
**PVC:** `pgdata-pvc`
**Date:** 2026-12-22
**Final verified state:** Pod `3/3 Running`, PVC `Bound`, database has 2 projects and 20 tasks

## 1. Executive summary

The database incident had two separate root-cause areas:

1. **Database setup and Kubernetes storage configuration did not initially work correctly.**
   The PostgreSQL container, initialization scripts, Secret values, volume mounts, PVC, and volume names required correction before PostgreSQL could initialize and retain data reliably.

2. **The HTTP 500 was a service-routing/application-connectivity problem, not evidence that PostgreSQL was empty or unavailable.**
   The frontend/backend expected a Kubernetes Service named `backend`, but no matching Service existed. A `backend` Service was later created and targets the backend container on port `8080`.

The final live verification confirms that the database initialized successfully, the PVC is bound, PostgreSQL is ready, and the backend can read both projects and tasks.

## 2. Reported symptoms

The user reported:

- PostgreSQL/container deployment issues.
- Difficulty confirming whether volumes and volume mounts were in the correct location.
- A pod that was expected to start but initially had database/container problems.
- The application later showed HTTP 500 responses.
- The database appeared empty even though the pod status showed `Running`.
- A need to access and inspect PostgreSQL data.

The pod status of `Running` was not sufficient to prove that the application was healthy. Kubernetes running status only indicated that the containers had not exited; it did not prove that:

- PostgreSQL initialization completed.
- The data directory contained the expected database.
- The backend could reach PostgreSQL.
- The frontend could reach the backend.
- Seed data or application data existed.

## 3. Database architecture and intended data flow

The workload uses this structure:

```text
Browser
  -> NodePort Service (mya-app-service, port 30080)
  -> frontend container, port 4173
  -> backend Service (backend, port 8080)
  -> backend container, port 8080
  -> PostgreSQL container, port 5432
  -> pgdata-pvc, mounted at /var/lib/postgresql/data
```

PostgreSQL initialization SQL is intended to be mounted at:

```text
/docker-entrypoint-initdb.d
```

The SQL ConfigMap is named `postgres-init`. Persistent PostgreSQL data is mounted at:

```text
/var/lib/postgresql/data
```

The deployed resources are:

- [deployment.yml](deployment.yml)
- [pvc.yml](pvc.yml)
- [config.yml](config.yml)
- [secrets.yml](secrets.yml)
- [service.yml](service.yml)
- [01_schema.sql](init/postgres/01_schema.sql)
- [02_seed.sql](init/postgres/02_seed.sql)

## 4. Step-by-step root-cause investigation

### Step 1: Review the Deployment structure

The initial review identified that the database volume declarations were not in the pod specification or that the PostgreSQL container did not have correct `volumeMounts`.

The required Kubernetes locations are:

- `volumeMounts`: under an individual container.
- `volumes`: under `Deployment.spec.template.spec`.
- PVC and ConfigMap names: referenced consistently by both mount declarations and volume declarations.

PostgreSQL storage can be mounted as two volumes:

1. A PVC at `/var/lib/postgresql/data` for durable database storage.
2. A ConfigMap at `/docker-entrypoint-initdb.d` for initialization SQL.

### Step 2: Review the manifest indentation

The initial `deployment.yml` placement was incorrect because pod-level `volumes` was not aligned under `spec.template.spec`.

The database container requires entries similar to:

```yaml
volumeMounts:
- name: pgdata
  mountPath: /var/lib/postgresql/data
- name: postgres-init
  mountPath: /docker-entrypoint-initdb.d
  readOnly: true
```

The pod then requires matching volume declarations:

```yaml
volumes:
- name: pgdata
  persistentVolumeClaim:
    claimName: pgdata-pvc
- name: postgres-init
  configMap:
    name: postgres-init
```

Correcting the indentation and the volume/mount relationship allowed Kubernetes to validate and attach the volumes correctly.

### Step 3: Correct PostgreSQL mount names and paths

The investigation found inconsistent or incorrect names and paths:

- One mount used `init-postgres`, while the corresponding pod volume used `postgres-init`.
- `config.yml` originally contained `/postgres/docker-entrypoint-initdb.d`, but the PostgreSQL image expects `/docker-entrypoint-initdb.d`.
- A mount path had been represented as a list or `valueFrom` expression, but Kubernetes `mountPath` must be a string.
- The ConfigMap needed to contain SQL files, not a mount-path value.

The final names and paths are consistent:

| Purpose | Name | Mount path |
|---|---|---|
| Persistent data | `pgdata` | `/var/lib/postgresql/data` |
| Initialization SQL | `postgres-init` | `/docker-entrypoint-initdb.d` |

Using `postgres:16` instead of an unpinned `postgres:latest` also removed image-version variability from troubleshooting.

### Step 4: Verify Secret encoding

The database credentials are sourced from `app-secrets`:

- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`

The initial Secret values contained newline/formatting problems. Kubernetes Secret `data` values must be base64-encoded without embedded newline characters. The values are correctly encoded in [secrets.yml](secrets.yml) and decode to:

- User: `devboard`
- Password: `devboard`
- Database: `devboard`

This information is for local development and should not be repeated as plaintext credentials for production workloads.

### Step 5: Create and bind the data PVC

[pvc.yml](pvc.yml) defines:

- Name: `pgdata-pvc`
- Namespace: `test`
- Access mode: `ReadWriteOnce`
- Requested capacity: `1Gi`

Live verification showed:

```text
pgdata-pvc   Bound
VOLUME: pvc-6f757d5c-32a4-4b55-b122-1c585447cefb
CAPACITY: 1Gi
ACCESS MODE: RWO
```

The PVC prevents PostgreSQL data from being lost when the container restarts.

### Step 6: Create the SQL initialization ConfigMap

The SQL files in [init/postgres](init/postgres) are provided to PostgreSQL with:

```powershell
kubectl create configmap postgres-init --from-file=init/postgres -n test
```

The live ConfigMap contains:

- `01_schema.sql`
- `02_seed.sql`

The ConfigMap is mounted read-only at `/docker-entrypoint-initdb.d`, as required for the PostgreSQL image's initialization behavior.

### Step 7: Explain PostgreSQL initialization behavior

The PostgreSQL official entrypoint executes scripts from `/docker-entrypoint-initdb.d` only when initializing an empty data directory.

This is important: on a later restart, the entrypoint logs:

```text
PostgreSQL Database directory appears to contain a database; Skipping initialization
```

That is normal and does not indicate failure. The data directory already contains an initialized database, so the entrypoint correctly avoids rerunning initialization.

The live PostgreSQL log showed:

```text
starting PostgreSQL 16.16
listening on port 5432
database system was shut down
database system is ready to accept connections
```

This confirms that PostgreSQL completed startup successfully.

### Step 8: Investigate why data appeared empty

Two causes of the apparent emptiness were considered:

1. The SQL scripts might not have been mounted or loaded.
2. The application might be unable to reach the backend/database and therefore render no data or an error.

Direct SQL verification against PostgreSQL showed:

```text
projects | tasks
---------+-------
2        | 20
```

Therefore, the database was not empty.

The project table contained 2 seeded projects. The task table contained 20 rows, which is not the 10 seed rows intended by [02_seed.sql](init/postgres/02_seed.sql). The extra 10 rows indicate duplicate seed execution or a seed rerun.

The task insert statements do not include an `ON CONFLICT` or stable unique key, so rerunning the task seed can insert duplicates. Projects are protected by:

```sql
ON CONFLICT (id) DO NOTHING
```

Tasks have no equivalent protection. Any rerun or manual reseed can produce duplicate task rows.

### Step 9: Investigate the HTTP 500

The frontend was unable to reach a matching backend Kubernetes Service. The original cluster did not have a Service named `backend`; therefore, frontend/backend DNS could not resolve a backend target named `backend`.

This was separate from PostgreSQL initialization. It explains the application-level 500 despite the pod's `3/3 Running` status:

- The pod status confirmed that all three containers were running.
- It did not prove that the containers could communicate by DNS.
- It did not prove that the application routes were complete.
- It did not prove that HTTP requests were reaching a valid backend endpoint.

[service.yml](service.yml) now includes:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080
```

The backend container also listens on port `8080`.

Live verification showed the backend log:

```text
connected to postgres
Listening and serving HTTP on :8080
GET /projects 200
GET /tasks?project_id=1 200
GET /tasks?project_id=2 200
```

Those 200 responses confirm that:

- The backend started.
- PostgreSQL was reachable.
- SQL queries returned successfully.
- Project and task APIs were functioning.

## 5. Contributing conditions

The following contributed to the combined incident:

1. Incorrect or incomplete pod volume indentation.
2. Inconsistent volume and mount names.
3. PostgreSQL mount path was configured incorrectly.
4. SQL files were not initially mounted through the correct ConfigMap.
5. Secret formatting/base64 data required correction.
6. PostgreSQL image pinning was inconsistent.
7. The PVC was initially missing or not bound.
8. The `backend` Kubernetes Service was missing.
9. Pod readiness was treated as application readiness.
10. The task seed script was not idempotent.

## 6. Root causes

### Primary database/storage root cause

The PostgreSQL container did not initially have a complete, internally consistent Kubernetes storage and initialization configuration:

- PVC and init-volume declarations were misplaced or incomplete.
- PostgreSQL data and initialization mount names/paths did not match.
- The `postgres-init` ConfigMap was not consistently associated with `/docker-entrypoint-initdb.d`.
- The PVC was not created and bound.
- Secret data required correction.

### Primary application 500 root cause

The frontend could not resolve or route to a Kubernetes Service named `backend` on port `8080`.

### Database emptiness false conclusion

The database appeared empty to the application because the frontend/backend request path was failing, while the direct database state had already been seeded. Kubernetes `Running` status did not indicate successful database/API readiness.

### Data duplication root cause

The task seed inserts are not protected by conflict handling. Rerunning the seed SQL can insert duplicate task rows. Project seed rows are idempotent because their insert uses `ON CONFLICT (id) DO NOTHING`.

## 7. Confirmed fixes

The following fixes resolved the incident:

1. Removed newline formatting problems from Secret values.
2. Corrected volume indentation in [deployment.yml](deployment.yml).
3. Added consistent `pgdata` and `postgres-init` volume names.
4. Mounted PostgreSQL data at `/var/lib/postgresql/data`.
5. Mounted initialization SQL at `/docker-entrypoint-initdb.d`.
6. Pinned the database image to `postgres:16`.
7. Created and bound [pvc.yml](pvc.yml).
8. Created the `postgres-init` ConfigMap from `init/postgres`.
9. Added the `backend` ClusterIP Service on port `8080`.
10. Verified PostgreSQL and backend connectivity.

## 8. Final evidence

### Kubernetes state

```text
pod/my-app-76556d9869-nbj88   3/3   Running
pgdata-pvc                    Bound
service/backend               ClusterIP  10.96.36.101  8080/TCP
service/mya-app-service       NodePort  10.96.125.58  8080:30080
```

### PostgreSQL state

```text
database system is ready to accept connections
```

### Data verification

```text
 projects | tasks
----------+-------
        2 |    20
```

### Backend state

```text
connected to postgres
Listening and serving HTTP on :8080
/projects 200
/tasks?project_id=1 200
/tasks?project_id=2 200
```

## 9. Recommended preventative actions

### Make the task seed idempotent

Add stable task IDs or a conflict key, or add cleanup before reseeding:

```sql
TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;
```

Use that only for an intentional development environment reset.

For automatic non-destructive seeding, tasks should have stable keys or use `NOT EXISTS` checks:

```sql
INSERT INTO tasks (...)
SELECT ...
WHERE NOT EXISTS (
    SELECT 1
    FROM tasks
    WHERE title = 'Design the task schema'
      AND project_id = 1
);
```

### Add Kubernetes readiness and startup checks

Add PostgreSQL and backend probes, for example:

```yaml
readinessProbe:
  tcpSocket:
    port: 5432
  initialDelaySeconds: 5
  periodSeconds: 5
```

And for the backend:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

### Keep data and configuration separate

- Development: PostgreSQL credentials may remain in local development Secrets.
- Production: use an external Secret manager or sealed Secrets.
- Add resource requests and limits.
- Consider database backup and restore procedures.
- Back up the PVC or create volume snapshots.

### Improve troubleshooting discipline

For database incidents, verify in this order:

1. Pod/container status.
2. PVC binding.
3. PostgreSQL logs.
4. PostgreSQL port and process readiness.
5. Database and table existence.
6. Data row counts.
7. Backend database connection logs.
8. Backend API HTTP status.
9. Backend Kubernetes Service DNS and endpoints.
10. Frontend proxy/routes and browser network requests.

## 10. Resolution conclusion

The database and application are now operational:

- PostgreSQL is running and accepting connections.
- The persistent data PVC is bound.
- The SQL schema and seed data exist.
- PostgreSQL contains 2 projects and 20 task rows.
- The backend Service exists and routes to the backend container.
- Backend project and task requests return HTTP 200.

The `Running` pod status alone was misleading: the HTTP 500 was caused by missing backend Service routing, and the apparent empty database was caused by application connectivity rather than a lack of database data. The duplicate 20-task state is a separate seed-idempotency issue and should be corrected with stable seed keys or a controlled reset.
