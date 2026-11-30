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


## Experiment 4: Connecting to MySQL with Spring Data JPA

**Goal:** Replace the in-memory list with a MySQL database so that student data is saved permanently, even after the application restarts.

### Changes made

- MySQL was installed and checked with `mysql --version`. A database named `studentdb` was created using `CREATE DATABASE studentdb;`.
- Two dependencies were added to `pom.xml`:
  - `spring-boot-starter-data-jpa` for entities, repositories and database persistence.
  - `mysql-connector-j` so Spring Boot can communicate with MySQL.
- `application.properties` was updated with the database connection settings:
  - `spring.datasource.url` pointing to `jdbc:mysql://localhost:3306/studentdb`
  - `spring.datasource.username` and `spring.datasource.password` for the MySQL login
  - `spring.jpa.hibernate.ddl-auto=update` so tables are created and updated automatically
  - `spring.jpa.show-sql=true` to print the SQL in the console
- `Student.java` was converted into a JPA entity using `@Entity`, `@Table(name = "students")` and `@Id` on the `id` field.
- A new `repository` package was created with `StudentRepository`, an interface that extends `JpaRepository<Student, Integer>`.
- `HelloController.java` was updated to use `StudentRepository` instead of the `ArrayList`:
  - `findAll()` for getting all students
  - `save()` for adding and updating
  - `findById()` for getting one student
  - `existsById()` and `deleteById()` for deleting

### Testing

- On starting the application, the console showed the MySQL connection and the `create table students` statement, which confirmed that Hibernate created the table.
- A student was added with `curl`:

```
curl -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"id\":1,\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"
```

- `http://localhost:8081/students` showed the saved student.
- After stopping and restarting the application, the student was still there, which confirmed that the data is now persistent.
- The record was also checked directly in MySQL:

```
USE studentdb;
SELECT * FROM students;
```

### Key concepts

- `@Entity` and `@Table` map a Java class to a database table.
- `@Id` marks the primary key. `@GeneratedValue` was not added yet because the API still accepts the id in the request.
- `JpaRepository` provides methods like `findAll()`, `findById()`, `save()` and `deleteById()`, so no SQL has to be written for basic CRUD operations.
- Spring Data JPA works as the link between the Java application and the database.

## Experiment 5: Derived Queries, Pagination and Sorting

**Goal:** Search student records without writing SQL, and add pagination and sorting to the student listing.

### Changes made

- `StudentRepository` was updated with three derived query methods:
  - `findByName(String name)` finds students whose name matches exactly.
  - `findByNameContaining(String keyword)` finds students whose name contains the keyword.
  - `findByEmail(String email)` finds students with a given email.
- Spring Data JPA generates the database query from the method name, so no SQL is written.
- New endpoints were added to `HelloController`:
  - `GET /students/search/name/{name}` for an exact name search.
  - `GET /students/search/name/contains/{keyword}` for a partial name search.
  - `GET /students/search/email/{email}` for an email search.
  - `GET /students/page` for paginated results, using `Pageable` and `findAll(pageable)`.
  - `GET /students/sort/name` for students sorted by name, using `Sort.by("name")`.

### Testing

Extra students (Priya, Amit, Neha and Ravi) were added with `curl` so there was enough data to test with. The following URLs were then checked in the browser:

```
http://localhost:8081/students/search/name/Rahul
http://localhost:8081/students/search/name/contains/Rah
http://localhost:8081/students/search/email/rahul@example.com
http://localhost:8081/students/page?page=0&size=2
http://localhost:8081/students/page?page=1&size=2
http://localhost:8081/students/sort/name
```

With `size=2`, each page returns two students, and each page number returns a different pair. The sorted endpoint returns the students in alphabetical order by name: Amit, Neha, Priya, Rahul, Ravi.

### Key concepts

- Derived query methods build the query from the method name. Keywords such as `findBy`, `Containing`, `StartingWith`, `And`, `Or` and `OrderBy` can be combined.
- `findByName("Rahul")` works like `SELECT * FROM students WHERE name = 'Rahul'`, and `findByNameContaining("Rah")` works like `WHERE name LIKE '%Rah%'`.
- Pagination returns data in small pages instead of all records at once, which is more efficient for large tables.
- `Pageable` reads the `page` and `size` request parameters, and `Page` holds the result.
- `Sort.by("name")` sorts the results by the given field.

## Experiment 6: One-to-Many Relationship (Student and Course)

**Goal:** Link two tables so that one student can have many courses.

### Changes made

- A new `Course` entity was created with the fields `id`, `courseName` and `credits`. The `id` is generated automatically using `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
- `Student.java` was updated with a list of courses:
  - `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` on a `List<Course> courses` field.
  - `getCourses()` and `setCourses()` methods.
  - `@GeneratedValue` on the student `id` was also used in the updated entity.
- `Course.java` was updated with `@ManyToOne` on a `Student student` field, plus a getter and setter. The foreign key (`student_id`) is stored in the course table.
- To stop the JSON from looping forever (Student, courses, Student, courses and so on), `@JsonManagedReference` was added on `Student.courses` and `@JsonBackReference` on `Course.student`.
- A new `CourseRepository` interface was created, extending `JpaRepository<Course, Integer>`.
- `HelloController` was updated:
  - `CourseRepository` was added through the constructor.
  - `GET /courses` returns all courses.
  - `POST /students/{studentId}/courses` creates a course and assigns it to the given student. It returns 404 if the student does not exist.

### Testing

After restarting the application, Hibernate created the course table. Courses were then added to Student 1 with `curl`:

```
curl -X POST http://localhost:8081/students/1/courses -H "Content-Type: application/json" -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"

curl -X POST http://localhost:8081/students/1/courses -H "Content-Type: application/json" -d "{\"courseName\":\"Database Management Systems\",\"credits\":3}"
```

Opening `http://localhost:8081/students/1` showed Rahul with both courses in his `courses` list, and the data was still there after a restart. This confirmed that one student can have many courses.

### Key concepts

- `@OneToMany` is placed on the Student side and describes the relationship.
- `@ManyToOne` is placed on the Course side. This is the owning side, and it holds the foreign key `student_id`.
- `mappedBy = "student"` tells JPA that the Course entity manages the relationship.
- `cascade = CascadeType.ALL` and `orphanRemoval = true` make courses follow the student when it is saved or deleted.
- `course.setStudent(student)` is what actually links a course to a student.
- `@JsonManagedReference` and `@JsonBackReference` prevent infinite recursion when converting the two-way relationship to JSON.
