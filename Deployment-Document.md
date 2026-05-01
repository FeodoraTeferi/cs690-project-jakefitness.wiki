## Prerequisites
* **GitHub Account:** Required for Codespaces or for cloning the repository.
* **For Local Execution:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) must be installed on your machine.
* **Internet Connection:** Required for the initial dotnet restore to download the `Spectre.Console` library.

## Installation Steps
**1. Clone the Repository - To download locally, go into your machine's CLI and enter the following:**

`git clone https://github.com/[YourUsername]/cs690-project-jakefitness.git`

`cd cs690-project-jakefitness/FitnessTracker`

**2. Restore Dependencies:**

`dotnet restore`

**3. Run the Application:**

`dotnet run`

## Release `v1.0.0`

**Description**

This release marks the completion of Iteration 1 for the Fitness Tracker project. This version meets main high-priority functional requirements and addresses core functionality and UI.

**Key Deliverables:**

* **F1 (Exercise Management):** Full support for adding and batch-deleting exercises.

* **F2 (Library Display):** Tabular view of all exercise data.

* **F3 (Scheduling):** Ability to assign library items to specific days of the week.

* **F4 (Daily Routine):** Dynamic display of the current day's workout.

* **NFR1 (Data Persistance):** Storing all data in JSON file, maintaining entries after program has ended.

* **UX Improvements:** Integrated Spectre.Console for intuitive arrow-key navigation and color-coding.