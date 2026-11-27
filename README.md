# Student Management: Project Flow 

This README documents how the Student Management project was built step by step, from Experiment 3 to Experiment 9. The project is a Spring Boot REST API built in IntelliJ IDEA, and each experiment adds a new feature to the previous one.

## How this README is organized

Each experiment has its own section, in order, so the project can be followed from the first version to the final one. Every section follows the same format:

- **Goal:** what the experiment sets out to achieve.
- **Changes made:** the files, classes and endpoints that were added or updated.
- **Testing:** the commands or requests used to check that the feature works.
- **Key concepts:** the main Spring Boot ideas introduced in that experiment.

Code from earlier experiments is often replaced or extended in later ones, so a section describes the project as it was at that stage, not necessarily as it is in the final version.

---
Experiments 1 and 2 cover the basic concepts, project setup, and installation of the required software. They are not described in detail here, so the flow starts from Experiment 3.

## Experiment 3: CRUD with an In-Memory List

**Goal:** Add Create, Read, Update and Delete (CRUD) operations for students. Data is stored in a list in memory, so there is no database yet.

### Changes made

- `Student.java` was updated with a default constructor, a parameterized constructor, and getters and setters. This lets Spring Boot convert incoming JSON into a `Student` object.
- `HelloController.java` got an `ArrayList` holding three starting students: Rahul, Priya and Amit.
- New endpoints were added:
  - `GET /students` returns all students.
  - `POST /students` adds a student.
  - `GET /students/{id}` returns one student.
  - `PUT /students/{id}` updates a student's name and email.
  - `DELETE /students/{id}` deletes a student.
- If the id does not exist, the endpoints return **404 Not Found**.

### Testing

The endpoints were tested using `curl` on port 8081.

```
curl -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"id\":4,\"name\":\"Neha\",\"email\":\"neha@example.com\"}"

curl -X PUT http://localhost:8081/students/2 -H "Content-Type: application/json" -d "{\"id\":2,\"name\":\"Priya Sharma\",\"email\":\"priya.sharma@example.com\"}"

curl -X DELETE http://localhost:8081/students/3

curl -i http://localhost:8081/students/3
```

The last command returns `404 Not Found` because student 3 was already deleted.

### Key concepts

- `@PostMapping`, `@PutMapping` and `@DeleteMapping` handle POST, PUT and DELETE requests.
- `@RequestBody` converts JSON into a Java object.
- `@PathVariable` reads the id from the URL.
- `ResponseEntity` sets the HTTP status code.
- Data in the list is lost when the application restarts.
