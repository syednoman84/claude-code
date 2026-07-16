Run the full test suite for the Products CRUD API, generate a JaCoCo coverage report, and summarise the results.

## Steps

### 1. Ensure the database is available for integration tests

Testcontainers will spin its own PostgreSQL container automatically — no need for the local Docker Compose DB to be running. Just confirm Docker is available:

```bash
docker info 2>&1 | grep "Server Version" | head -1
```

If Docker is not running, stop and tell the user: "Docker Desktop must be running for Testcontainers integration tests. Start it and re-run `/test`."

### 2. Run tests with JaCoCo

```bash
mvn clean test 2>&1
```

### 3. Generate the coverage report

```bash
mvn jacoco:report 2>&1
```

### 4. Read and parse results

**Test results** — read from `target/surefire-reports/*.txt` or parse the Maven output for:
- Tests run total
- Failures
- Errors
- Skipped
- Any failure messages (show test name + first 10 lines of stack trace)

**Coverage results** — read from `target/site/jacoco/jacoco.xml` and extract:
- `<counter type="LINE">` — compute covered / (covered + missed) * 100
- `<counter type="BRANCH">` — same calculation
- Per-class breakdown for any class where line coverage < 80%

### 5. Enforce the coverage gate

If overall line coverage is below 80%, tell the user:

```
COVERAGE GATE: FAILED (XX% < 80%)
Run /test again after adding more tests, or run the test-agent to get suggestions:
  Type: use the test-agent to identify and write missing tests
```

### 6. Report

```
TEST RESULTS
============
Tests run: 14  |  Passed: 14  |  Failed: 0  |  Errors: 0  |  Skipped: 0

COVERAGE
========
Line coverage:    87%  (target: ≥80%)  PASS
Branch coverage:  81%

Classes below 80%:
  None

Coverage report: target/site/jacoco/index.html

All tests pass and coverage target is met. Run /build for the full install, or /security-check to audit.
```

If any tests fail, show the failure details and suggest running the test-agent:
```
FAILURES (2)
============
1. ProductControllerIT.createProduct_invalidPrice_returns400
   Expected: 400  Actual: 500
   Cause: GlobalExceptionHandler missing MethodArgumentNotValidException handler

Invoke the test-agent to diagnose: type "use the test-agent to investigate these failures"
```
