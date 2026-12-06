# Student Management API (EEI6369 Lab)

Containerized Java 17 / Spring Boot REST API backed by PostgreSQL (Amazon RDS in AWS, a local container for development), delivered through a GitHub Actions DevSecOps pipeline.

## Stack
- Spring Boot 4, Spring Data JPA, Actuator, Bean Validation
- PostgreSQL 16 (local container or Amazon RDS)
- Multi-stage Docker build, runs as non-root user (uid 10001)
- CI/CD: GitHub Actions, SonarCloud, Trivy, Amazon ECR

## Run locally
```bash
docker compose up -d --build     # app + PostgreSQL
docker compose down              # stop (add -v to wipe the DB volume)
```
If port 8080 is busy: `APP_PORT=8081 docker compose up -d`.

Run the unit tests without Docker or a database: `./mvnw test`

## Run on EC2 against RDS
1. Copy `.env.example` to `.env` and fill in the values (`.env` is gitignored).
2. Log in to ECR and start the app:
```bash
aws ecr get-login-password --region ap-southeast-2 \
  | docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-southeast-2.amazonaws.com
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml logs -f app
```
`IMAGE_TAG` in `.env` is the Git commit SHA of the image in ECR.

## Configuration
The app reads these environment variables (defaults are for local development):

| Variable | Default | Notes |
|---|---|---|
| `DB_HOST` | `localhost` | RDS endpoint in AWS |
| `DB_PORT` | `5432` | |
| `DB_NAME` | `studentdb` | |
| `DB_USERNAME` | `postgres` | |
| `DB_PASSWORD` | `postgres` | |
| `DB_SSLMODE` | `disable` | `require` against RDS |

## API
Set the base URL first: `http://localhost:8080` locally, or `http://<EC2-PUBLIC-IP>:8080` on EC2.
```bash
BASE=http://localhost:8080
```

| Method | Path | Description | Success |
|---|---|---|---|
| GET | `/actuator/health` | Health probe, includes DB connectivity | 200 |
| GET | `/actuator/info` | App info | 200 |
| GET | `/api/students` | List all students | 200 |
| GET | `/api/students/{id}` | Get one student | 200 |
| POST | `/api/students` | Create a student | 201 |
| PUT | `/api/students/{id}` | Replace a student (send all fields) | 200 |
| DELETE | `/api/students/{id}` | Delete a student | 204 |

Student fields: `firstName`, `lastName` (both required), `email` (required, valid, unique), `course`.

### Health
```bash
curl $BASE/actuator/health
curl $BASE/actuator/info
```

### Create
```bash
curl -X POST $BASE/api/students \
  -H 'Content-Type: application/json' \
  -d '{"firstName":"Ada","lastName":"Lovelace","email":"ada@example.com","course":"Mathematics"}'

curl -X POST $BASE/api/students \
  -H 'Content-Type: application/json' \
  -d '{"firstName":"Alan","lastName":"Turing","email":"alan@example.com","course":"Computer Science"}'
```

### Read
```bash
curl $BASE/api/students          # list all
curl $BASE/api/students/1        # one student
```

### Update
```bash
curl -X PUT $BASE/api/students/1 \
  -H 'Content-Type: application/json' \
  -d '{"firstName":"Ada","lastName":"Byron","email":"ada@example.com","course":"Computer Science"}'
```

### Delete
```bash
curl -i -X DELETE $BASE/api/students/2     # 204 No Content
curl -i $BASE/api/students/2               # now 404
```

### Error cases
```bash
# 409 Conflict: duplicate email (run the first POST twice)
curl -i -X POST $BASE/api/students -H 'Content-Type: application/json' \
  -d '{"firstName":"Ada","lastName":"Lovelace","email":"ada@example.com","course":"Maths"}'

# 400 Bad Request: validation fails
curl -i -X POST $BASE/api/students -H 'Content-Type: application/json' \
  -d '{"firstName":"","email":"nope"}'

# 404 Not Found
curl -i $BASE/api/students/9999
```
Add `-i` to see status codes and headers, or pipe output to `| python3 -m json.tool` to pretty-print JSON.

## CI/CD pipeline
`.github/workflows/devsecops.yml` runs on every push to `main`:
1. Build and unit test (Java 17, Maven)
2. SonarCloud SAST, fails if the Quality Gate fails
3. Docker image build, tagged with the Git commit SHA
4. Trivy scan, fails on CRITICAL vulnerabilities
5. Push to Amazon ECR

Required GitHub settings (Settings, Secrets and variables, Actions):
- Secrets: `SONAR_TOKEN`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
- Variables: `AWS_REGION`, `ECR_REPOSITORY`
