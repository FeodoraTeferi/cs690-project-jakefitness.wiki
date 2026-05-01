## Technical Stack
* ****Language:**** C#
* ****Framework:**** .NET 8.0 Console Application
* ****Storage:**** File-Based Storage (JSON)
* ****Libraries:****
  
  * `Spectre.Console`: Used for the CLI interface, panels, and interactive prompts.

  *  `Newtonsoft.Json` / `System.Text.Json`: Used for persistent data storage.

  *  `xUnit`: Used for automated unit testing of core logic.

## Architecture
The application follows a three-tier modular design with a clear separation between data models and logic:

  *  `Exercise.cs` **(Model):** Defines the exercise object (Name, Category, Description, IsCompleted).

  *  `WorkoutManager.cs` **(Logic):** Contains the brain of the app and handles completion tracking and random workout generation.

  *  `Program.cs` **(UI):** Handles the main execution loop, user input processing, and JSON serialization/deserialization.

  *  `PersistenceManager.cs` **(Data):** A dedicated module for saving and loading data to library.json which seperates file I/O from user interface logic.
