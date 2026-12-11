# Hospital Patient Management System (Java)

Desktop application for managing patients in a hospital, built in Java to apply core **data structures and algorithms** without relying on Java's built-in collections.

**Tech:** Java 8 · OOP · Swing (JOptionPane) · NetBeans/Ant · TXT file persistence

## Features

| Module | What it does | Data structure |
|---|---|---|
| Patient management | Register, search (by ID or name), update, delete and list patients | **Binary search tree** keyed by national ID, with in-order traversal |
| Medical shifts | Waiting list ordered by priority (High / Medium / Low, emergency or consultation), serve the next patient, history of patients served | **Priority queue** implemented on a native array with ordered insertion |
| Hospital areas & routes | Register areas, connect them and find the shortest route between two areas | **Graph** (adjacency matrix) + **Breadth-First Search (BFS)** |
| Persistence | Patients, waiting list and served patients are saved and reloaded between runs | Plain text files |

Every input goes through validation (numeric fields, duplicated IDs, empty values) before it reaches the data structures.

## Project structure

```
src/proyectofinal/
  SistemaHospital.java    -> entry point and main menu
  Paciente.java           -> patient model
  NodoPaciente.java       -> BST node
  ArbolPacientes.java     -> binary search tree + file load/save
  GestionPacientes.java   -> patient module (UI + validation)
  Turnos.java             -> priority queue of medical shifts
  AreaHospital.java       -> graph vertex
  GrafoHospital.java      -> adjacency matrix + BFS route search
sample-data/pacientes.txt -> fictional sample patients
```

## How to run

**NetBeans:** open the folder as a project and press Run (main class: `proyectofinal.SistemaHospital`).

**Command line:**
```bash
javac -encoding UTF-8 -d out src/proyectofinal/*.java
cp sample-data/pacientes.txt .     # optional: preload fictional patients
java -cp out proyectofinal.SistemaHospital
```

---
Academic project, Data Structures and Algorithms course, Universidad Internacional de las Américas (UIA), Costa Rica.
