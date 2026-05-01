## Prerequisites
* **GitHub Account:** Required for Codespaces or for cloning the repository.
* **For Local Execution:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) must be installed on your machine.
* **Internet Connection:** Required for the initial dotnet restore to download the `Spectre.Console` library.

## Installation Steps
**1. Clone the Repository - To download locally, go into your machine's CLI and enter the following:**

`git clone https://github.com/[YourUsername]/cs690-project-jakefitness.git`

`cd cs690-project-jakefitness/FitnessTracker`

> **OR**

**2. Download the v3.0.0 Source Code zip file.**

**3. Restore Dependencies:**

`dotnet restore`

**4. Run the Application:**

`dotnet run`

## Release `v1.0.0`

**Description**

This release marks the completion of Iteration 1 for the Fitness Tracker project. This version meets main high-priority functional requirements and addresses core functionality and UI.

**Key Deliverables:**

* **F1 (Exercise Management):** Full support for adding and batch-deleting exercises.

* **F2 (Library Display):** Tabular view of all exercise data.

* **F3 (Scheduling):** Ability to assign library items to specific days of the week.

* **F5 (Daily Routine):** Dynamic display of the current day's workout.

* **NFR1 (Data Persistance):** Storing all data in JSON file, maintaining entries after program has ended.

* **UX Improvements:** Integrated Spectre.Console for intuitive arrow-key navigation and color-coding.

## Release `v2.0.0`

**Description**

This release marks the completion of Iteration 2 for the Fitness Tracker project. This version has been refactored to into a three-tier modular architecture, ensuring high maintainability and separation of concerns. This version introduces advanced logic for progress tracking and randomized workout generation.

**Key Deliverables:**

* **Modular Refactoring (Core Upgrade):** Refactored the codebase into distinct modules: `Exercise` (Model), `WorkoutManager` (Logic), and `PersistenceManager` (Data I/O).

* **FR6 (Progress Tracking):** Added the ability to mark specific exercises as "Complete," with statuses persisting across sessions.

* **FR7 & FR8 (Workout Randomization):** Implemented a "Surprise Workout" generator that creates a 3-exercise routine, including support for category-specific filters (e.g., Strength or Cardio).

* **FR4 (Routine Management):** Updated the scheduling system to allow users to add or delete exercises from specific daily routines without affecting the main library.

* **Automated Testing:** Integrated an xUnit test suite to validate the core logic of the `WorkoutManager`.

* **UX Improvements:** Optimized the Spectre.Console interface with nested tables and panels for better visibility of "Today's Routine" and library status.

## Release `v3.0.0`

**Description**

This is the final release of Jake's Fitness Tracker. All 8 functional requirements are implemented, the project is fully modularized into three distinct tiers, and a comprehensive test suite ensures stability. The UI is powered by Spectre.Console for a beautiful CLI experience.
