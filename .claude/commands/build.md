Build the Products CRUD API using Maven. Run the following steps in order and report the result of each.

## Steps

### 1. Check prerequisites

Verify the project structure exists:

```bash
ls pom.xml src/main/java/com/example/products/ProductsApplication.java 2>&1
```

If `pom.xml` is missing, stop and tell the user: "No project found. Run `/scaffold` first to generate the application."

### 2. Run the Maven build

```bash
mvn clean install -DskipTests 2>&1
```

### 3. Parse and report the result

**If BUILD SUCCESS:**
```
BUILD RESULT
============
Status:  SUCCESS
JAR:     target/products-api-0.0.1-SNAPSHOT.jar

Ready to run. Use /run to start the app or /test to run the test suite.
```

**If BUILD FAILURE:**
Extract the compilation errors from the output (look for `[ERROR]` lines) and show them clearly:
```
BUILD RESULT
============
Status:  FAILED

Compilation errors:
  ProductController.java:42: error: cannot find symbol
    symbol:   variable productService
    
Fix the errors above, then run /build again.
```

Show only actionable error lines — do not dump the full Maven output unless there are fewer than 10 error lines total.
