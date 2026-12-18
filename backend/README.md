# MealLoop backend

Spring Boot modular monolith with PostgreSQL ([`../docs/backend/BACKEND_PROPOSAL.md`](../docs/backend/BACKEND_PROPOSAL.md)). The working agreement for the team is [`../docs/backend/TEAM_BUILD_RULES.md`](../docs/backend/TEAM_BUILD_RULES.md); the contract is [`../docs/backend/openapi.yaml`](../docs/backend/openapi.yaml). **This is the foundation only**: the server starts, reaches PostgreSQL and answers a health check. There is no sign-in and no feature yet, and every other request returns `401`.

## Run it on your machine

You need Java 25 (or newer) and PostgreSQL 16. Maven is optional: `./mvnw` downloads it.

1. Start PostgreSQL. With Homebrew, if it will not start, set a valid locale:
   ```bash
   LC_ALL="en_US.UTF-8" /opt/homebrew/opt/postgresql@16/bin/pg_ctl -D /opt/homebrew/var/postgresql@16 -l postgres.log start
   ```
2. Create the database once:
   ```bash
   createdb mealloop
   ```
3. Start the server from this folder:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Check it:
   ```bash
   curl localhost:8080/actuator/health
   ```
   Expected: `{"groups":["liveness","readiness"],"status":"UP"}`.

By default the server connects to `localhost:5432`, database `mealloop`, as your operating system user. To use other settings, set `DB_URL`, `DB_USER` and `DB_PASSWORD`. Never put a real password in a file.

## Tests

```bash
./mvnw verify
```

The tests need PostgreSQL running (step 1 and 2). There is no GitHub check for the backend yet, so say in your pull request that the tests were run on your own machine.

## Database changes

Tables are created only by numbered Flyway scripts in `src/main/resources/db/migration` (for example `V301__create_headcount_table.sql`). Never edit a script after it has merged; add a new one. Use your lane's number range from the team build rules.
