Run a security audit on the Products CRUD API using the security-agent.

Invoke the security-agent now. Pass it the following context:

- Project: Products CRUD API
- Language: Java 21 / Spring Boot 3.3
- Source root: src/main/java/com/example/products/
- Config files: src/main/resources/application.yml, pom.xml
- The agent should perform ALL checks in its system prompt: OWASP dependency scan, SQL injection review, input validation check, hardcoded credentials scan, CSRF/CORS review, and information disclosure check.

After the agent completes its report:
1. If there are CRITICAL or HIGH findings, ask the user: "There are high-severity findings. Should I apply the fixes now?"
2. If the user confirms, apply each fix by editing the relevant file.
3. Re-run the affected check to verify the fix.
4. If there are only MEDIUM/LOW findings, present them and note they are acceptable for local development.

The security-agent will produce the full structured report. Present it to the user as-is without summarising.
