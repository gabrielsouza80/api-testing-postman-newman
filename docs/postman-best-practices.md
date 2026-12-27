# Postman Best Practices

This project uses Postman in a practical way. The goal is to keep the collection readable, reusable, and easy to explain.

## Organization

The recommended structure is Workspace > Collection > Folder > Request. That hierarchy keeps the portfolio clear and helps reviewers understand the purpose of each group of tests quickly.

## Environment Variables

Environment variables keep the collection reusable. In this project, variables such as baseUrl, validPostId, validUserId, and createdPostId help avoid hardcoding values in every request.

## Dynamic Variables

Dynamic variables are useful when one request needs data created or returned by another request. Here, POST /posts captures the returned id and stores it in createdPostId. That demonstrates Postman state handling even though JSONPlaceholder does not truly persist the change.

## Tests Tab Scripts

The Tests tab is used to validate response behavior with pm.test, pm.expect, pm.response.to.have.status, pm.response.to.have.header, and pm.response.json(). This keeps assertions close to the request they belong to.

## Status Code Validation

Status codes are checked first because they provide the fastest signal about whether a request behaved as expected.

## Header Validation

The Content-Type header is validated to confirm that the response is delivered as JSON.

## Response Time Validation

This project uses a realistic threshold below 1500ms. That decision is intentional: a stable threshold is more appropriate for public APIs and avoids brittle tests that fail because of temporary network noise.

## Body Validation

The response body is checked for arrays, objects, required fields, and expected values such as title, body, email, and completed.

## Schema Validation

Basic JSON Schema validation helps confirm that the response structure matches expectations. The project uses lightweight schema checks for posts, users, comments, and todos.

## Collection Runner

The Collection Runner is a simple way to run the suite locally in Postman, either folder by folder or as a full run.

## Newman Execution

Newman is used for command-line automation and CI/CD. It makes the same collection executable outside the Postman UI.

## Postman Monitors

Postman Monitors are a useful concept for scheduled execution and visibility, but they are not required for this portfolio. The idea is documented here as a professional extension of the current solution.
