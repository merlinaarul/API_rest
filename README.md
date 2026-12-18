# Ticket Management REST API

An academic group project developed at **Sup Galilée** as part of the DDAW course (RESTful web application development). The backend models a ticket and project tracking system, with Java controllers exposing operations for managing work items and their relationships.

**Status:** academic backend prototype; not deployed to production. The original course brief also envisaged Docker and Docker Compose, but deployment files are not included in this repository.

## Features implemented in the source

- CRUD endpoints for users, profiles, projects, tickets, comments and tags.
- Ticket status updates, user assignment, and tag association.
- Retrieval of project tickets, user-owned projects, created and assigned tickets, and ticket comments.
- Relational data modeled with Jakarta Persistence entities, including one-to-one, one-to-many and many-to-many relationships.
- Persistence via Spring Data JPA repositories and Hibernate.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Java 17 | Backend programming language |
| Spring Boot 4.0.0 / Spring MVC | Application and REST controllers |
| Spring Data JPA / Hibernate | Object-relational mapping and persistence |
| MySQL Connector/J | Configured database driver |
| Maven Wrapper | Dependency management and build |
| JUnit / Spring Boot Test | Application context test skeleton |

## Architecture

```text
HTTP client
    |
    v
REST controllers (Controller/)
    |
    v
Spring Data repositories (Repository/)
    |
    v
JPA entities (Entities/) and relational database
```

```text
API_rest/
├── README.md
├── JIRA.sql                         # Original schema draft
├── docs/
│   └── original-project-brief.md    # Original course objectives (French)
└── jira/
    ├── pom.xml
    ├── mvnw / mvnw.cmd
    └── src/
        ├── main/
        │   ├── java/com/api/jira/
        │   │   ├── Controller/
        │   │   ├── Entities/
        │   │   ├── Repository/
        │   │   └── JiraApplication.java
        │   └── resources/
        │       ├── application.properties
        │       └── JIRA.sql
        └── test/
```

## API overview

The following routes are declared in the controllers. They are listed as implemented interfaces; successful execution against a live database has not been verified for this import.

All six resources expose `GET` and `POST` on their collection paths, as well as `GET`, `PUT` and `DELETE` on `/{id}`.

| Resource | Collection path |
| --- | --- |
| User | `/utilisateurs` |
| Profile | `/profil` |
| Project | `/projet` |
| Ticket | `/tickets` |
| Comment | `/commentaire` |
| Tag | `/tag` |

Additional routes:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/utilisateurs/{id}/projets` | Owned projects |
| GET | `/utilisateurs/{id}/tickets` | Created tickets |
| GET | `/utilisateurs/{id}/assigneticket` | Assigned tickets |
| GET | `/projet/{id}/tickets` | Project tickets |
| PATCH | `/projet/{id}/status?status=...` | Update project status |
| PATCH | `/tickets/{id}/status?status=...` | Update ticket status |
| PATCH | `/tickets/{id}/assign?userId=...` | Assign ticket |
| GET | `/tickets/{id}/commentaire` | List comments |
| POST | `/tickets/{id}/commentaire` | Add comment |
| POST | `/tickets/{id}/tags/{tagId}` | Associate tag |
| DELETE | `/tickets/{id}/tags/{tagId}` | Remove tag association |

## Local setup

1. Install Java 17 and configure a local MySQL server. The existing datasource URL uses `localhost:3306/jira_db`.
2. Provision a database schema compatible with the JPA entities. **Important:** both supplied SQL drafts contain Oracle-style syntax and are not directly executable against MySQL. The resource SQL also needs syntax review. Schema conversion is outside the scope of this import; automatic Hibernate DDL creation is disabled.
3. Set the environment variables `DB_USERNAME` and `DB_PASSWORD` for your local database. No credentials are committed.
4. From the `jira/` directory, use the Maven wrapper:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows, use `mvnw.cmd spring-boot:run`.

5. Once the service starts with a compatible database, requests can be made against the default local Spring Boot address, `http://localhost:8080` (for example, `GET /tickets`).

The repository contains a context-loading test. The build, database integration and runtime have not been independently executed or validated for this portfolio import.

## Limitations and future work

- Align the SQL scripts with the configured MySQL schema and validate the API using integration tests.
- Introduce request/response DTOs, input validation, authentication and authorization; avoid exposing or storing passwords in plaintext. The current academic code is not suitable for real user data.
- Add consistent HTTP error handling and API documentation.
- Implement the containerization objective and deployment workflow from the course brief.

## Academic context

This work was completed as a group project during engineering studies at Sup Galilée. The repository presents the original implementation, with documentation and a safer database credential configuration added for portfolio review. It is an educational example, not an official Atlassian Jira product or a production service.
