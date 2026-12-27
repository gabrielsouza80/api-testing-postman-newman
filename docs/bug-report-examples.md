# Bug Report Examples

These examples are written as portfolio artifacts. For JSONPlaceholder, several items are expected fake-API limitations rather than defects in a real product.

## BUG-001 - POST /posts accepts incomplete payload without validation

**Environment**: Postman/Newman execution against https://jsonplaceholder.typicode.com/

**Severity**: Medium

**Priority**: Medium

**Steps to Reproduce**:

1. Send POST /posts with a payload containing only a title field.
2. Inspect the response.

**Expected Result**: A production API should reject the request with a validation error because required fields are missing.

**Actual Result**: JSONPlaceholder returns HTTP 201 and generates an id.

**Evidence**: Postman response or Newman HTML report showing HTTP 201 with a JSON body.

**Notes**: This is useful for discussing input validation expectations, but it is a known limitation of the fake API.

## BUG-002 - DELETE /posts/{id} does not persist deletion

**Environment**: Postman/Newman execution against https://jsonplaceholder.typicode.com/

**Severity**: Low

**Priority**: Low

**Steps to Reproduce**:

1. Send DELETE /posts/1.
2. Send GET /posts/1.

**Expected Result**: A production API should no longer return the deleted resource.

**Actual Result**: JSONPlaceholder returns a successful delete response, but data is not actually removed from a persistent backend.

**Evidence**: Sequential request evidence in Postman or the Newman report.

**Notes**: Expected behavior for JSONPlaceholder because CRUD operations are simulated.

## BUG-003 - Invalid completed filter returns no validation message

**Environment**: Postman/Newman execution against https://jsonplaceholder.typicode.com/

**Severity**: Low

**Priority**: Medium

**Steps to Reproduce**:

1. Send GET /todos?completed=invalid.
2. Inspect the status code and response body.

**Expected Result**: A production API should reject the invalid boolean filter or return a clear validation message.

**Actual Result**: JSONPlaceholder returns HTTP 200 with an empty array.

**Evidence**: Response body and status code captured in Postman or Newman.

**Notes**: This example demonstrates critical analysis of query parameter validation.

## BUG-004 - PUT /posts/9999 returns a generic server error

**Environment**: Postman/Newman execution against https://jsonplaceholder.typicode.com/

**Severity**: Medium

**Priority**: Medium

**Steps to Reproduce**:

1. Send PUT /posts/9999 with a valid JSON body.
2. Inspect the response.

**Expected Result**: A production API should return a controlled 404 or validation-style error contract.

**Actual Result**: JSONPlaceholder returned HTTP 500 with a text error response.

**Status**: Fixed by the service. It returned 404 when checked in December 2026, and the collection now expects 404.

**Evidence**: Newman report entry for PUT /posts/9999.

**Notes**: Kept as an example of a defect report followed until its resolution.
