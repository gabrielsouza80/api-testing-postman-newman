# API Test Strategy

## Objective

This strategy explains how the JSONPlaceholder API is validated in a portfolio-ready QA project. The focus is on clear coverage, repeatable execution, critical analysis, and evidence that can be discussed in interviews.

## Scope

The collection covers posts, users, comments, and todos. It includes smoke checks, CRUD examples, functional validations, negative scenarios, and basic contract checks.

## Test Types

### Smoke Tests

Smoke tests validate a small set of critical endpoints:

- GET /posts
- GET /users
- GET /todos?completed=true

### CRUD API Testing

The CRUD Flow - Posts folder demonstrates the expected REST operations for /posts:

- Create: POST /posts
- Read: GET /posts and GET /posts/{id}
- Update: PUT /posts/{id} and PATCH /posts/{id}
- Delete: DELETE /posts/{id}

Because JSONPlaceholder is a fake API, create, update, and delete responses are simulated. The tests validate response behavior and contract shape, not real persistence.

### Functional Tests

Functional checks validate status codes, status text where useful, response headers, JSON bodies, required fields, data types, arrays, and query parameter behavior.

### Negative and Edge Cases

Negative scenarios use invalid ids, invalid query parameters, incomplete payloads, and incorrect data types. Some of these requests intentionally expose JSONPlaceholder limitations instead of real validation failures.

### Contract Checks

Basic contract validation is performed with JSON Schema assertions for posts, users, comments, and todos. The goal is to catch response shape or type changes without overengineering a full contract-testing framework.

## Response Time Decision

The suite uses a response time threshold below 1500ms. This is intentionally less aggressive than values such as 150ms because the tests run against a public API and should not fail because of normal network variation.

## Success Criteria

The suite is considered healthy when:

- Smoke tests pass.
- CRUD flow requests return the expected simulated responses.
- Negative scenarios are reviewed and documented.
- Contract assertions pass.
- HTML and JUnit reports are generated.
- GitHub Actions completes successfully.
