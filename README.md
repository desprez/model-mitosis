# Model Mitosis

## References

### Model Mitosis

Model Mitosis: Stop making the wrong choice between microservices and monolith (English): https://youtu.be/VO6BSb52K5g?feature=shared

Model Mitosis: ne plus se tromper entre les microservices et le monolithe (French): https://youtu.be/HNQJW5iMZgQ?feature=shared

### The Hive Pattern

The Hive: a modularization strategy for your modular monolith or microservices (English): https://youtu.be/JZBsy6PsCRY?feature=shared

The Hive Repository: https://gitlab.com/beyondxscratch/hive-pattern

## Prerequisites

`maven 3.8.3`, `Java JDK17`, `Node 14+` and `npm 6+` are required.

## Backend

Build:
```bash
cd backend
mvn clean install
```

Launch:
```bash
cd backend/mandalore-express-infra
mvn spring-boot:run
```
or directly run the `MandaloreExpressApplication.kt` from IntelliJ

## Frontend

Build:
```bash
cd frontend
npm install
```

Launch:
```bash
cd frontend
npm start
```

then visit http://localhost:15281
