# Project Cloner

A Windows Forms tool that clones a Unity project from GitHub and opens it in the matching Unity editor version.

## Features

- Clones a repository with **LibGit2Sharp**.
- Reads a GitHub personal access token from the `GITHUB_TOKEN` environment variable (or lets you enter one in the UI).
- Finds the installed Unity editor that matches the project's version and launches it, or reports that the version is not installed.
- Shows clear error dialogs (permissions, security, missing Unity, git errors).
- Runs long operations off the UI thread and returns results to it (`Loom`).

## Layout

| File | Role |
|---|---|
| `Form1.cs`, `Form2.cs`, `ErrorForm.cs` | Windows Forms UI |
| `GitMachanism.cs` | Clone and credential handling |
| `UnityOprations.cs` | Locates and starts the Unity editor |
| `Loom.cs` | Main-thread dispatcher |

## Requirements

Windows, .NET, Unity Hub or editors installed locally, and a GitHub token with access to the repositories you want to clone.

## Usage

```powershell
# set your own token for the session (never commit tokens)
$env:GITHUB_TOKEN = "<your token>"
```

Build and run the solution in Visual Studio, enter the repository URL and Unity version, and start.
