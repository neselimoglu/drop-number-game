# Drop Number Game (Linked-List Grid Engine)

A **Java (Swing)** puzzle game inspired by 2048/Drop-the-Number mechanics, engineered on top of a **custom Linked List data structure** rather than standard 2D arrays or built-in `java.util` collections.

## Overview

This project models a multi-column game board using dynamic linked lists (`NailErenSelimogluLinkedList`, `NailErenSelimogluNode`) to handle tile insertion, vertical stacking, adjacent value matching, and cascading merges. Built as a Data Structures coursework application, it pairs low-level pointer/reference manipulation with an interactive desktop GUI.

---

## Key Features

* **Custom Linked-List Board Representation:** Manages column stacks and tile transitions dynamically using custom node pointers (`NailErenSelimogluNode`) and list operations (`NailErenSelimogluLinkedList`) without relying on `java.util.LinkedList` or `ArrayList`.
* **Cascading Merge Mechanics:** Detects matching numerical tiles upon drop, merges values, updates scores, and triggers chain-reaction collapses across affected columns.
* **Interactive Java Swing GUI:** Renders the game grid (`NailErenSelimogluMainScreen`), score counters, upcoming tile previews, and column-drop controls with custom grid graphics (`NailErenSelimogluGridPNG.png`).

---

## Project Structure

```text
src/
└── NailErenSelimogluDataStructures/
    ├── NailErenSelimogluMainScreen.java   # Main Java Swing game window, event listeners & rendering
    ├── NailErenSelimogluMainScreen.form   # NetBeans GUI builder layout metadata
    ├── NailErenSelimogluLinkedList.java   # Custom linked list handling column stacks & merge logic
    ├── NailErenSelimogluNode.java         # Custom node class storing tile values & links
    └── NailErenSelimogluGridPNG.png       # Visual grid asset for the game board
```

---

## Build & Run

This project is structured as an **Apache NetBeans** / **Ant** Java application (compatible with JDK 17+).

### Option 1: Using Apache NetBeans
1. Open NetBeans and select **File → Open Project**.
2. Select the cloned repository directory and open it.
3. Click **Run Project** (`F6`) to launch `NailErenSelimogluMainScreen`.

### Option 2: Using Terminal (`javac` / `java`)
```bash
cd src
javac NailErenSelimogluDataStructures/*.java
java NailErenSelimogluDataStructures.NailErenSelimogluMainScreen
```
