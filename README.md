# Film Festival Management System

A full-stack web application designed to support the core activities of a film festival, including film and crew management, screening schedules, venue administration, participant bookings, jury evaluations, and awards.

The project applies **Database Management System (DBMS) concepts** to organize festival information in a structured relational database and provide role-based interfaces for festival organizers, jury members, and participants.

## Features

### Admin / Organizer
- Manage the film catalogue and film crew details.
- Add and manage festival venues.
- Schedule and manage film screenings.
- View and manage participants and ticket bookings.
- Manage awards and review jury-related information.
- Assign films to jury members.

### Jury
- View films assigned for evaluation.
- Submit film scores and evaluation remarks.
- Review submitted evaluations.

### Participant
- Register and log in to the application.
- Browse available films and screenings.
- Book tickets for screenings.
- View personal bookings.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JSX, JavaScript (ES6+), CSS |
| UI and styling | Bootstrap 5, custom CSS |
| Frontend tooling | Vite |
| API communication | Axios / Fetch API |
| Navigation | React Router |
| Backend | Java, Spring Boot |
| Database access | Spring Data JPA, JDBC |
| Database | MySQL |
| Authentication and authorization | Spring Security, JWT |
| Build tool | Maven |
| Icons | Font Awesome |

## System Architecture

The application follows a client–server architecture:

```text
             PARTICIPANT / JURY / ADMIN
                         |
                         v
              +---------------------+
              |    React Frontend   |
              |  React Router, UI   |
              +----------+----------+
                         |
                  HTTP / REST API
                         |
                         v
              +---------------------+
              |    Java Backend     |
              |    Spring Boot      |
              | Controllers,        |
              | Services, Security  |
              +----------+----------+
                         |
                JPA / JDBC queries
                         |
                         v
              +---------------------+
              |    MySQL Database   |
              | Festival records,   |
              | users, films,       |
              | screenings, tickets |
              +---------------------+
```

The React frontend provides the user interface and communicates with the Java backend through HTTP API requests. The backend handles application operations, authentication, authorization, and database interactions. MySQL stores the festival data in relational tables.

## Database Design

The database is designed around the entities involved in organizing a film festival. The project report presents an **Entity–Relationship (ER) model**, maps it to relational tables, and documents the attributes and keys of each table.

### ER Model

The ER model represents the following main entities:

- **Festival** – festival ID, name, year, and location.
- **Film** – film ID, title, release year, language, genre, duration, and best film award.
- **Film Crew** – crew ID, name, and role.
- **Jury** – jury ID, name, and area of expertise.
- **Screening** – screening ID, date, and time.
- **Venue** – venue ID, venue name, location, and capacity.
- **Participant** – participant ID, name, phone number, and email.
- **Ticket** – ticket ID, price, seat number, screening ID, and participant ID.
- **Award** – award ID, award name, prize money, and category.

The model also includes relationship sets for **film–crew association** (`has_crew`) and **jury evaluation** (`evaluates`).

### ER Relationships

The report models the following festival relationships:

| Relationship | Description |
|---|---|
| Festival – Film | A festival includes films. |
| Film – Screening | A film can have scheduled screenings. |
| Screening – Venue | A screening is scheduled at a venue. |
| Participant – Ticket | A participant books tickets. |
| Screening – Ticket | A ticket is associated with a screening. |
| Film – Film Crew | Films are associated with their crew members through `has_crew`. |
| Jury – Evaluation | Jury evaluation records capture evaluation scores. |
| Film Crew – Award | Awards are represented in relation to film/crew achievements in the ER model. |

### Relational Schema and Data Dictionary

The report documents these tables and their principal attributes:

| Table | Important attributes | Purpose |
|---|---|---|
| `Festival` | `FestivalID` (PK), `Name`, `Year`, `Location` | Stores festival information. |
| `Film` | `FilmID` (PK), `Title`, `ReleaseYear`, `Language`, `Genre`, `Duration`, `BestFilmAward` | Stores film details. |
| `Jury` | `ID` (PK), `Name`, `Expertise` | Stores jury members and their expertise. |
| `Screening` | `ScreeningID` (PK), `Time`, `Date` | Stores screening schedules. |
| `Venue` | `VenueID` (PK), `VenueName`, `Location`, `Capacity` | Stores screening venue details. |
| `Participant` | `ID` (PK), `Name`, `Phone`, `Email` | Stores participant details. |
| `Ticket` | `TicketID` (PK), `Price`, `SeatNo`, `ScreeningID` (FK), `ParticipantID` (FK) | Stores ticket and booking details. |
| `Award` | `AwardID` (PK), `AwardName`, `PrizeMoney`, `Category` | Stores award information. |
| `Film_Crew` | `CrewID`, `Name`, `Role` | Stores film crew members and their roles. |
| `evaluates` | `JuryID` (FK), `CrewID` (FK), `Score` | Stores jury evaluation scores. |
| `has_crew` | `FilmID` (FK), `CrewID` (FK) | Associates films with crew members. |

*PK = Primary Key; FK = Foreign Key. Attribute names are presented in a normalized, readable form; refer to the SQL schema in the repository for the exact identifiers and definitions.*

### Normalization

The project report identifies the following tables as being in **Third Normal Form (3NF)**:

`Festival`, `Film`, `Jury`, `Screening`, `Venue`, `Participant`, `Ticket`, `Award`, `Film_Crew`, and `evaluates`.

Normalization is used in the relational design to organize attributes, reduce repeated data, and help prevent insertion, update, and deletion anomalies.

### DBMS Concepts Applied

- **Entity–Relationship modelling:** Identifies entities, attributes, and relationships in the festival domain.
- **ER-to-relational mapping:** Converts the conceptual model into relational tables.
- **Primary keys and foreign keys:** Identify records and represent relationships between tables.
- **Normalization up to 3NF:** Structures the tables to reduce redundancy.
- **Many-to-many relationship mapping:** Uses relationship tables such as `has_crew` and `evaluates`.
- **SQL data operations:** Supports creating, retrieving, updating, and deleting records.
- **Data integrity and validation:** Uses required fields, key constraints, and application-level checks to maintain valid records.
- **Relational queries:** Retrieves connected information across festival entities.

### Business Rules and Validations Documented in the Report

The report lists the following application validations:

- Username must be valid.
- Password is stored in encrypted format, as stated in the report.
- Mobile number is collected during participant registration.
- Email address must follow a valid email format.
- Film title cannot be empty during film registration.
- Screening date and time must be valid and cannot be in the past.
- A seat number must be unique for each screening.
- Ticket booking requires a screening to be selected.
- Required form fields must be completed before submission.

## Project Structure

The repository contains the frontend, Java application code, database scripts, and supporting project resources. The main application files are organized around the following components:

```text
FilmFestivalProject/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── auth/
│       │   ├── dashboards/
│       │   ├── layout/
│       │   └── ui/
│       ├── contexts/
│       ├── pages/
│       ├── styles/
│       ├── App.jsx
│       ├── api.js
│       └── main.jsx
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/filmfestival/backend/
│       │       ├── controller/
│       │       ├── model/
│       │       ├── repository/
│       │       ├── security/
│       │       └── service/
│       └── resources/
│           └── application.properties
│
├── db_migration_*.sql
├── pom.xml
└── README.md
```

*The archive also contains earlier Java source files and supporting/backup material. The structure above highlights the principal frontend and Spring Boot backend components.*

## Run Locally

### Prerequisites

- Java Development Kit (JDK) 17
- Maven
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/riya1836/FilmFestivalProject.git
cd FilmFestivalProject
```

### 2. Configure MySQL

1. Start your MySQL server.
2. Create a database for the application (the Spring Boot configuration uses `filmfestival`).
3. Configure the database URL, username, and password in the backend's `application.properties`.
4. Keep database credentials and JWT secrets outside version control. Use local configuration or environment-based secrets rather than committing sensitive values.

### 3. Start the backend

Open a terminal in the backend directory containing `pom.xml` and run:

```bash
mvn spring-boot:run
```

The backend is configured to use port `8080` by default.

### 4. Start the frontend

Open another terminal in the frontend directory containing `package.json`:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

> **Configuration note:** The frontend API client uses `http://localhost:8080/api` during development. Ensure the backend and database configuration match your local environment.

## Current Scope

The project brings together the main workflows involved in managing a film festival: maintaining film and venue information, organizing screenings, handling participant bookings, supporting jury evaluations, and managing awards. Its database design and application structure demonstrate the use of relational modelling, SQL, Java backend development, and a component-based React interface.

## Future Scope

- Complete and consolidate the application structure and remove redundant legacy files.
- Expand and standardize REST API coverage across all management modules.
- Strengthen role-based permissions and secure configuration management.
- Add richer reporting and analytics for bookings, screenings, and jury evaluations.
- Improve ticket availability and seat-allocation workflows.
- Add automated tests and deployment configuration.
- Deploy the frontend, backend, and database using suitable hosting services.

## Conclusion

The Film Festival Management System demonstrates how DBMS principles can be applied to a practical event-management application. By combining relational database design with a React interface and Java backend, it provides a structured foundation for managing film festival information and workflows.

---

**Repository:** https://github.com/riya1836/FilmFestivalProject
