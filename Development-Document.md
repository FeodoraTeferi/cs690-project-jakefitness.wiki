## Technical Stack
* ****Language:**** C#
* ****Framework:**** .NET 8.0 Console Application
* ****Storage:**** File-Based Storage (JSON)
* ****Libraries:****
  * `Spectre.Console`: Used for the CLI interface, color-coding, and arrow-key navigation.
  * `System.Text.Json`: Used for persistent data storage.

## Architecture
The application follows a modular design with a clear separation between data models and logic:

`Exercise.cs`: Defines the exercise object with `required` properties to ensure data integrity.

`Program.cs`: Handles the main execution loop, user input processing, and JSON serialization/deserialization.

**Data Persistence:** Exercises and schedules are stored in local `library.json` and `schedule.json` files, ensuring your data is saved between sessions.