# Hospital Management System (HMS)

A desktop Hospital Management System built in **Java (Swing)** as a B.Tech 5th-semester team project.
It manages patients, staff and doctors, rooms and facilities, medicines and prescriptions, and billing,
with a separate interface for each type of user.

> **Status:** early development. See [Project Status](#project-status) for what works today.

---

## Table of Contents

1. [Features](#features)
2. [Project Status](#project-status)
3. [Tech Stack](#tech-stack)
4. [Architecture](#architecture)
5. [Project Structure](#project-structure)
6. [Getting Started](#getting-started)
7. [Design Patterns and Collections](#design-patterns-and-collections)
8. [Team Workflow](#team-workflow)
9. [Coding Standards](#coding-standards)
10. [Roadmap](#roadmap)
11. [Team](#team)

---

## Features

Planned functionality, grouped by module and user type:

| Module | Functionality | Used by |
|---|---|---|
| **Auth** | Register, login, logout | All users |
| **Patients** | Register patient, update and search records, view treatment history | Staff, Admin, Patient |
| | Enter diagnosis | Doctor |
| | Assign patient to doctor | Admin / Receptionist |
| **Medicine** | Write prescription | Doctor |
| | Check stock, issue medicine | Staff / Pharmacist |
| **Facility** | Check room availability, view beds per room | Staff, Patient |
| | Assign room / bed, discharge | Staff |
| **Billing** | Generate bill, view bills, make payment | Staff, Patient, Admin |
| **Staff** | Manage staff and doctor profiles | Admin |
| **Admin** | Manage users, view reports | Admin |
| *Extended scope (undecided)* | Consultation appointments, test slots, test reports | Patient, Doctor, Lab |

The extended-scope items are not in the Level 1 DFD yet. Update the DFD and class diagram before building them.

---

## Project Status

| Package | Status |
|---|---|
| `common` | `User`, `UserProvider`, `PasswordUtil` written |
| `auth` | Written: `SessionManager`, `LoginView`, `SwingLoginView`, `AuthController` |
| `staff` | Written: `Staff`, `Doctor`, `StaffRepository`, `StaffView`, `SwingStaffView`, `StaffController` |
| `patients` | Written: `Patient` ,`PatientPortalModel`, `PatientRepository`,`PatientController`,`PatientPortalView` |
|  `facility`, `billing`, `admin` | Not started |
| `HospitalApp` (entry point) | Written |

---

## Tech Stack

| Item | Choice |
|---|---|
| Language | Java 17 or newer (the code uses `record`; tested with Java 21) |
| UI | Swing (`javax.swing`) |
| Storage | In-memory `HashMap` repositories for now; database planned |
| Build | Maven (planned). Plain `javac` works until then |
| Testing | JUnit 5 (planned) |
| Version control | Git and GitHub |

---

## Architecture

The project is organised **by feature**, and each feature follows **MVC**:

```
View  ──►  Controller  ──►  Model / Repository
```

| Layer | Responsibility | Rule |
|---|---|---|
| **Model** | Data (POJOs) and storage (repositories) | No UI code, no business rules in POJOs |
| **View** | An **interface** stating all screen methods, plus a Swing implementation | Displays and collects input only. No validation or storage |
| **Controller** | Validates input, applies rules, calls the repository, tells the view what to show | Talks to the view only through its interface |

Key rules:

- `Doctor`, `Patient` and `Staff` are plain old Java objects (POJOs).
- Each type of user gets its own view interface.
- Features must **not import each other's models**. Reference other entities by ID (for example `patientId`), not by object.
- `common` holds only code needed by two or more features, and it never depends on a feature package.
- Only `HospitalApp` wires all features together.

```
auth ───┐
staff ──┤
patients┼──► common         (features depend on common, never the reverse)
medicine┤
...     ┘
```

### DFD mapping

| Package | DFD element |
|---|---|
| `patients` | 1.0 Manage Patient, D1 Patient Database |
| `medicine` | 2.0 Assign Medicine, D2 Medicine Database |
| `facility` | 3.0 Assign Room / Facility, D3 Room / Facility Database |
| `staff` | 4.0 Manage Staff / Doctor, D4 Staff Database |
| `billing` | 5.0 Manage Billing (added after DFD review) |

---

## Project Structure

```
hospital-management-system/
├── README.md
├── pom.xml                       (to be added)
├── .gitignore
├── docs/
│   ├── dfd/                      Level 0 and Level 1 DFD
│   └── uml/                      class diagram, MVC diagram, use cases
└── src/
    ├── main/java/org/hosp1/
    │   ├── HospitalApp.java      entry point (to be written)
    │   ├── common/
    │   │   ├── model/            User (abstract parent)
    │   │   ├── repository/       UserProvider
    │   │   └── util/             PasswordUtil
    │   ├── auth/
    │   │   ├── model/            SessionManager
    │   │   ├── view/             LoginView, SwingLoginView
    │   │   └── controller/       AuthController
    │   ├── staff/
    │   │   ├── model/            Staff, Doctor, StaffRepository
    │   │   ├── view/             StaffView, StaffFormData, SwingStaffView
    │   │   └── controller/       StaffController
    │   ├── patients/
    │   │   └── model/            Patient
    │   └── ...                   medicine, facility, billing, admin (planned)
    └── test/java/org/hosp1/      mirrors main
```

---

## Getting Started

### Prerequisites

- JDK 17 or newer
- Git
- An IDE such as IntelliJ IDEA, Eclipse or VS Code (optional)

### Clone

```bash
git clone <repository-url>
cd hospital-management-system
```

### Compile (until Maven is added)

Linux / macOS:

```bash
mkdir -p out
javac -d out $(find src/main/java -name "*.java")
```

Windows (PowerShell):

```powershell
mkdir out -Force
javac -d out (Get-ChildItem -Recurse src/main/java -Filter *.java).FullName
```

### Run
```bash
java -cp out org.hosp1.HospitalApp
```

`HospitalApp` must start Swing on the event thread:

```java
SwingUtilities.invokeLater(() -> { /* create views, controllers, show login */ });
```

### First login

Repositories start empty, so nobody can log in until an account exists.
Seed one admin account in `HospitalApp` for development, using
`PasswordUtil.hash("your-dev-password".toCharArray())`. Never commit real passwords.

---



**Java Collections used**

| Collection | Purpose |
|---|---|
| `HashMap<Integer, T>` | Repositories: O(1) lookup by ID |
| `ArrayList` | Ordered results, search results |
| `List<UserProvider>` | All sources of login accounts |
| `Optional<T>` | Safe "might be missing" results |

Planned: `HashSet` (unique items), `TreeMap` (sorted medicine names), `Queue` and `PriorityQueue` (waiting lists, emergencies).

---


### Ownership

Assign one owner per package so reviews and conflicts are clear:

| Member | Packages |
|---|---|
| _Samiran Chatterjee_ | `staff`, `admin` |
| _Samprapta Moitra_ | `patients`, `auth` |
| _Devdutta Roy_ |  `facility` |
| _Debmalya Chowdhury & Debjani Pal_ | `billing`, `common`, `HospitalApp`, tests and docs |

`common` and `HospitalApp` are touched by everyone, so a change there needs its owner's approval.

---

## Coding Standards

- Packages in lowercase, classes in `PascalCase`, methods and fields in `camelCase`.
- POJOs contain fields, constructors, getters and setters, `equals`, `hashCode` and `toString` only.
- Never store or log plain-text passwords. Use `PasswordUtil`. Do not print password hashes.
- Validate input in controllers, never in views or POJOs.
- Create Swing components only on the event dispatch thread.
- Each controller method should have at least one unit test.
- Keep `target/`, `out/`, `.idea/`, `.vscode/` and `*.class` out of Git.

---

## Roadmap

1. **Sprint 1:** finish `common`, `staff`, `patients` and a seeded login.
2. **Sprint 2:** `medicine` and `facility`.
3. **Sprint 3:** `billing`, `admin` and registration flows.
4. **Sprint 4:** integrate in `HospitalApp`, testing, bug fixing, documentation.



---



**Course:** B.Tech, 3rd year, 5th semester
**Guide / Faculty:** _Dr. Kamalesh Karmakar_
