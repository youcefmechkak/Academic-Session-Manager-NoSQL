# COVID-NoSQL: Student Activity Tracking System

This project implements a NoSQL database designed to track student attendance and participation during remote learning sessions. It uses a document-oriented model to store pedagogical activities such as questions, comments, and "likes" within specific course and lab (TP) sessions.

## 1. Project Structure

The database is partitioned into three main logical entities, represented by the following JSON files:

- **user.json**: Contains profiles for both enseignant (teacher) and etudiant (student) roles, including credentials and identification numbers.

- **structure.json**: Defines the academic hierarchy, mapping specialties (like ASD) to their respective modules and lead coordinators.

- **activite_covid.json**: The core activity log. It stores every session (seance), listing the type (Cours/TP), the teacher in charge, students present, and the interactive chat history.

## 2. Data Model Decomposition

The implementation follows a nested document approach to ensure data related to a single session is easily retrievable in one read operation.

### Session Object

Each session is a standalone document. For example:

- **Metadata**: Stores date, type, and module_id.
- **Attendance**: A simple array of student IDs (etudiants_presents) for quick presence verification.
- **Activity Hub**: The activites_questions array nests the entire lifecycle of a discussion.

### Discussion Hierarchy (Nested)

- **Question**: Created by a student with a unique question_id.
- **Comments**: An array of student feedback directly attached to the question.
- **Teacher Response**: A specific object containing the teacher's formal answer.
- **Likes**: An array of student IDs used to track engagement and calculate participation scores.

## 3. Key Relationships

- **Teacher to Module**: Defined in structure.json where ens_djouadi is assigned to mod_nosql.
- **Student to Session**: Managed via etudiants_presents within activite_covid.json.
- **Session to Teacher**: Linked via enseignant_id to identify the session lead.

## 4. Implementation Example (ASCII Representation)

```
Session (Cours)
├── Metadata (ID, Date, Teacher: DJOUADI)
├── Attendance [Oussama, Youcef, Younes]
└── Questions
    └── Question 01 (Oussama)
        ├── Comments [Youcef: "Structure...", Younes: "Tables..."]
        ├── Teacher Response: "NoSQL manages..."
        └── Likes [Youcef]
```

## 5. Technical Justification

- **Document Model**: Using JSON allows for "schema-less" flexibility. For example, a teacher's response can be null if they haven't answered yet, without wasting space or requiring complex table joins.

- **High Read Performance**: By nesting questions and comments inside the session, we avoid multiple lookups. All chat data for a specific class is retrieved in a single query.
