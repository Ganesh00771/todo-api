# To-Do REST API (Spring Boot)

Java 17+, Spring Web, Spring Data JPA, H2 (in memory), Validation.

## Run
    ./mvnw spring-boot:run      # Windows: mvnw.cmd spring-boot:run
    ./mvnw test

The API runs at http://localhost:8080. Data is cleared on restart.

## Endpoints
| Method | URL | Action | Success | Errors |
|---|---|---|---|---|
| GET | /api/tasks | List tasks | 200 | |
| GET | /api/tasks?status=DONE | Filter by status | 200 | 400 |
| GET | /api/tasks/{id} | Get one task | 200 | 404 |
| POST | /api/tasks | Create | 201 | 400 |
| PUT | /api/tasks/{id} | Replace | 200 | 400, 404 |
| DELETE | /api/tasks/{id} | Delete | 204 | 404 |

## Example requests
    curl -X POST http://localhost:8080/api/tasks -H "Content-Type: application/json" -d '{"title":"Study Java","description":"Collections","status":"TODO","dueDate":"2027-01-10"}'
    curl http://localhost:8080/api/tasks
    curl http://localhost:8080/api/tasks/1
    curl -X PUT http://localhost:8080/api/tasks/1 -H "Content-Type: application/json" -d '{"title":"Study Java","status":"DONE"}'
    curl "http://localhost:8080/api/tasks?status=DONE"
    curl -X DELETE http://localhost:8080/api/tasks/1
