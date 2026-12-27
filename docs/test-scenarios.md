# Test Scenarios

| Test Case ID | Endpoint | Method | Scenario | Expected Result | Priority |
| --- | --- | --- | --- | --- | --- |
| TS-001 | /posts | GET | Retrieve the list of posts | Return 200 and a non-empty JSON array with post contract fields | High |
| TS-002 | /posts/{id} | GET | Retrieve a specific post | Return 200 and a JSON object with id, userId, title, and body | High |
| TS-003 | /posts | POST | Create a post with valid payload | Return 201, validate response fields, and capture createdPostId | High |
| TS-004 | /posts/{id} | PUT | Replace a post | Return 200 and a JSON object with the complete updated payload | High |
| TS-005 | /posts/{id} | PATCH | Partially update a post | Return 200 and a JSON object with the patched field | High |
| TS-006 | /posts/{id} | DELETE | Delete a post | Return 200 and an empty JSON object | High |
| TS-007 | /users | GET | Retrieve the list of users | Return 200 and user contract fields | High |
| TS-008 | /users/{id} | GET | Retrieve a specific user | Return 200 with nested address and company objects | High |
| TS-009 | /comments?postId={id} | GET | Filter comments by postId | Return 200 and only comments belonging to the selected postId | High |
| TS-010 | /todos?completed=true | GET | Filter todos by completed=true | Return 200 and only completed todos | High |
| TS-011 | /users/{id}/todos | GET | Retrieve todos for a user | Return 200 and todos where userId matches the selected user | Medium |
| TS-012 | /posts/9999 | GET | Read a non-existing post | Return 404 with an empty JSON object | Medium |
| TS-013 | /users/9999 | GET | Read a non-existing user | Return 404 with an empty JSON object | Medium |
| TS-014 | /todos?completed=invalid | GET | Send an invalid completed filter | Return 200 with an empty array in this fake API | Medium |
| TS-015 | /posts | POST | Submit incomplete payload | Return 201 in JSONPlaceholder, documenting missing validation | Medium |
| TS-016 | /posts | POST | Submit incorrect data types | Return 201 in JSONPlaceholder, documenting missing validation | Medium |
| TS-017 | /posts/9999 | PUT | Replace a non-existing post | Return 500 in this fake API edge case | Medium |
| TS-018 | /posts/9999 | PATCH | Patch a non-existing post | Return 200 in this fake API, without proving persistence | Medium |
| TS-019 | /posts/9999 | DELETE | Delete a non-existing post | Return 200 and an empty object in this fake API | Medium |
| TS-020 | Contract endpoints | GET | Validate schema for posts, users, comments, and todos | Required fields and data types match expected contracts | High |
