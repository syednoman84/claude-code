Generate comprehensive documentation for the Products CRUD API using the doc-agent.

Invoke the doc-agent now. Pass it the following context:

- Project: Products CRUD API
- Source root: src/main/java/com/example/products/
- The agent should perform ALL steps in its system prompt: add Javadoc to entity/DTOs, add Javadoc to service methods, verify/add OpenAPI annotations on the controller, write docs/API.md, and update the README endpoint table.

After the doc-agent completes:
1. Run `mvn compile 2>&1` to verify that added Javadoc did not introduce any syntax errors.
2. Report what was written.
3. Tell the user: "API docs are also available live at http://localhost:8080/swagger-ui.html once the app is running."

Present the doc-agent's full report to the user.
