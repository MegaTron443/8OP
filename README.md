# 8OP — Dormitory Management System

A C# (.NET 8.0) console application for managing student dormitory accommodations, rooms, and academic groups (`8OP`)

## Project Structure

The repository is organized as a Visual Studio solution (`8OP.sln`) containing the main application and lab documentation:

* **`8OP/`** — Core .NET 8.0 console project:
  * `Program.cs` — Application entry point, user interface menus, and main execution loop.
  * `Controller.cs` — Application logic handling operations between students, rooms, groups, and the dormitory.
  * `Dorm.cs` — Data model representing the dormitory and its room capacity/allocation.
  * `Room.cs` — Data model representing individual dormitory rooms and occupancy.
  * `Group.cs` — Data model representing student academic groups.
  * `Student.cs` — Data model representing student records and assignments.
  * `8OP.csproj` — .NET 8.0 project configuration file.
* **`op8.pdf`** — Lab assignment specification and documentation

## Getting Started

### Prerequisites
* [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
* Visual Studio 2022, JetBrains Rider, or VS Code (optional)

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/MegaTron443/8OP.git](https://github.com/MegaTron443/8OP.git)
   cd 8OP
   ```
Build and run using the .NET CLI:
dotnet run --project 8OP/8OP.csproj
(Alternatively, open 8OP.sln in Visual Studio and press F5 to build and run.)
