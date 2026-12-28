# Build Events

Build events are commands that RAD Basic runs after a project builds successfully. Use them to copy the executable to a deployment folder, copy configuration or data files next to it, sign it, or run any other tool. They work like the post-build events of Visual Studio.

!!! note
    Build events are a RAD Basic feature. VB6 has no equivalent, and they are not stored in the `.vbp` file, so the project still opens in VB6 (see [Where build events are stored](#where-build-events-are-stored)).

---

## Configure post-build events

1. Open the project properties: menu **Project -> *ProjectName* Properties...**
1. Select the **Build Events** tab.
1. Type the commands in **Post-build event command line**, one command per line.
1. Close the window. The project is saved with the new build events.

![Build Events tab in the project properties](assets/project-properties-build-events.png)

The list at the bottom shows the available [macros](#macros) with their values for the current project. Double-click a macro to insert it at the cursor position in the command line.

Empty lines are ignored, and spaces at the start and end of each line are removed.

---

## How build events run

- Each line runs as a separate command with `cmd.exe`, in the order you typed them. You can use any command that works in a Command Prompt: built-in commands such as `copy`, `xcopy` or `mkdir`, batch files (`.bat`, `.cmd`) and executables.
- They run after every successful build, also when the project is up-to-date and nothing was compiled. They don't run when the build fails.
- The working directory is the output directory, `$(TargetDir)`. RAD Basic creates it if it doesn't exist.
- The output of each command (standard output and standard error) appears in the IDE **Output** window, preceded by the command itself with its macros already replaced.
- If a command ends with an exit code other than `0`, the remaining commands don't run and the build fails with this error:

```text
error: Post-build event exited with code 1: copy /y "C:\Projects\MyApp\config.ini" "C:\Projects\MyApp\build\x86\"
```

!!! tip
    Some tools return a non-zero exit code that doesn't mean an error. For example, `robocopy` returns `1` when it copied files. To keep the build from failing, end the command with a check of its own, for example: `robocopy "$(ProjectDir)data" "$(TargetDir)data" /e & if errorlevel 8 (exit 1) else (exit 0)`

---

## Macros

Macros are replaced with their values before each command runs. Directory macros end with a backslash (`\`), as in Visual Studio, so you can append a file name directly: `$(ProjectDir)config.ini`.

| Macro | Description | Example value |
|---|---|---|
| `$(ProjectDir)` | Directory of the project file (`.vbp`). | `C:\Projects\MyApp\` |
| `$(ProjectPath)` | Full path of the project file. | `C:\Projects\MyApp\Project1.vbp` |
| `$(ProjectFileName)` | File name of the project file. | `Project1.vbp` |
| `$(ProjectName)` | Project name. | `MyApp` |
| `$(TargetDir)` | Output directory, where the executable is built. It depends on the active build profile. | `C:\Projects\MyApp\build\x86\` |
| `$(TargetPath)` | Full path of the built executable. | `C:\Projects\MyApp\build\x86\MyApp.exe` |
| `$(TargetFileName)` | File name of the built executable. | `MyApp.exe` |
| `$(TargetName)` | File name of the built executable, without extension. | `MyApp` |
| `$(TargetExt)` | Extension of the built executable (`.exe` or `.ocx`). | `.exe` |
| `$(WorkDir)` | Work directory of the project, which contains the `build` folder. | `C:\Projects\MyApp\` |
| `$(Platform)` | Active build profile: `x86` (32-bit) or `x64` (64-bit). | `x86` |

Macro names aren't case-sensitive. An unknown macro, such as `$(Configuration)`, is left in the command as it is.

!!! warning
    Paths often contain spaces. Always enclose macros that expand to paths in double quotes: `"$(TargetPath)"`.

---

## Examples

Copy the executable to a `dist` folder of the project, creating it the first time:

```text
if not exist "$(ProjectDir)dist" mkdir "$(ProjectDir)dist"
copy /y "$(TargetPath)" "$(ProjectDir)dist\"
```

Copy a configuration file next to the executable, so the program finds it when you run it from the IDE:

```text
copy /y "$(ProjectDir)config.ini" "$(TargetDir)"
```

Keep a separate copy for each build profile:

```text
xcopy /y /i "$(TargetPath)" "$(ProjectDir)dist\$(Platform)\"
```

Run a batch file of the project, passing it the executable path:

```text
call "$(ProjectDir)tools\deploy.bat" "$(TargetPath)"
```

---

## Where build events are stored

Build events are saved in the `.rbproperties` file next to the project file (for example `Project1.vbp.rbproperties`), with one `PostBuildEvent` line per command:

```text
PostBuildEvent=if not exist "$(ProjectDir)dist" mkdir "$(ProjectDir)dist"
PostBuildEvent=copy /y "$(TargetPath)" "$(ProjectDir)dist\"
```

This file holds the RAD Basic settings that VB6 doesn't have, such as build profiles and visual styles. Keep it in source control together with the `.vbp` file to share the build events with your team.

The command line compiler `rbc` reads the same file, so build events also run when you build the project outside the IDE with `rbc build` or `rbc rebuild-all`.
