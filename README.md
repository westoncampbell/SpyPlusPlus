# Microsoft Spy++

**Microsoft Spy++** is a Windows diagnostic and debugging utility included with Microsoft Visual Studio. It provides a graphical interface for examining Windows processes, threads, windows, controls, and the messages exchanged between them.

Spy++ is primarily intended for developers investigating how Windows applications interact with the operating system, troubleshooting window behavior, or examining the underlying Win32 interface.

## Downloads

This repository contains a collection of historical Microsoft Spy++ versions, packaged as individual ZIP archives.

Each archive is named according to the Spy++ version displayed in the application's **About** dialog.

Depending on the release, an archive may include:

- Spy++ executable files.
- Architecture-specific executables and supporting DLLs.
- Hook DLLs.
- Help documentation (`.HLP` or `.CHM`).
- Help contents files (`.CNT`).
- Other supporting files required by that release.

The contents are preserved as collected and may vary between versions. Not every release includes the same set of files.

**Compatibility Note:** Older versions of Spy++ may not run correctly on modern versions of Windows. Compatibility depends on the release, Windows version, and required supporting components.

## What Does Spy++ Do?

Spy++ provides several tools for inspecting and monitoring Windows applications.

### Windows View

Displays a hierarchical tree of windows and controls currently present in the Windows desktop environment.

You can examine information such as:

- Window handles (HWND)
- Window class names
- Window titles
- Parent and child window relationships
- Window properties and styles

### Processes View

Displays a hierarchical listing of running processes, allowing you to examine individual processes and their associated threads and windows.

### Threads View

Displays the threads associated with running applications, including their thread IDs and relationships to processes.

### Messages View

One of Spy++'s most useful features is its ability to monitor Windows messages.

Windows applications communicate with the operating system and other windows through messages. Spy++ can capture and display these messages, including their parameters.

This can help developers:

- Investigate application behavior.
- Monitor mouse and keyboard messages.
- Troubleshoot window interactions.
- Understand how Windows controls communicate.
- Debug applications that use the Win32 API.

### Window Finder

The Finder Tool allows you to select a window directly by pointing at it with your mouse. Spy++ can then display information about the selected window or monitor its messages.

## 32-bit and 64-bit Versions

Depending on the release, Spy++ may include separate executables for different Windows architectures.

| Executable | Purpose |
|---|---|
| `spyxx.exe` | 32-bit Spy++ |
| `spyxx_amd64.exe` | 64-bit x64 Spy++ |
| `spyxx_ia64.exe` | Intel Itanium version, where available |

On 64-bit Windows, use the executable appropriate for the architecture of the application being inspected.

Not every release includes all architectures. The files available vary between versions.

## Version Collection

This repository aims to preserve as many distinct Microsoft Spy++ versions as possible, including historical releases distributed with different Visual Studio and Visual C++ packages.

Versions are identified by the version reported by Spy++ itself, rather than relying solely on the version numbers of individual supporting files.

The collection makes it easier to access, compare, and examine different generations of this utility.

## Important Notes

- Spy++ is a Microsoft-developed utility distributed as part of Visual Studio.
- This is an independent collection and is not affiliated with or endorsed by Microsoft.
- Microsoft retains all rights to its software and trademarks.
- Refer to Microsoft's applicable licensing terms for usage and redistribution conditions.

## Official Documentation

- [Introducing Spy++](https://learn.microsoft.com/en-us/visualstudio/debugger/introducing-spy-increment)
- [Using Spy++](https://learn.microsoft.com/en-us/visualstudio/debugger/using-spy-increment)
- [Spy++ Reference](https://learn.microsoft.com/en-us/visualstudio/debugger/spy-increment-reference)
- [Start Spy++](https://learn.microsoft.com/en-us/visualstudio/debugger/how-to-start-spy-increment)

---

**Microsoft Spy++ — Windows Application Inspection and Debugging Tool**
