# VICE Launcher

**Your game. Your configuration. Your way.**

<p align="center">
  <img src="assets/VICE-wordmark.png" width="400" alt="VICE Launcher">
</p>

![Version](https://img.shields.io/badge/version-2.4.2-ff69b4)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-8257e5)
![Go](https://img.shields.io/badge/built%20with-Go-00ADD8)
![Status](https://img.shields.io/badge/status-Preview-orange)

## Overview

VICE is a modern, independent Windows game launcher designed to simplify the management, configuration, and launching of PC ports.

Featuring a Miami-inspired interface, vibrant gradients, smooth animations, and extensive customization options, VICE brings everything you need into one cohesive application.

No more juggling batch files, manually setting environment variables, or digging through folders every time you want to play.

## Features

### Game management
- Manage multiple port installations from a single launcher.
- Configure game executables and installation directories.
- Launch and stop games directly from the home screen.
- Create desktop shortcuts.
- Track playtime.
- Check for port updates.

### Launch profiles
- Create and manage multiple launch configurations.
- Switch between performance and graphical presets.
- Configure custom launch arguments.
- Manage environment variables.
- Execute pre-launch and post-launch PowerShell scripts.
- Import, export, and duplicate profiles.

### Diagnostics
- Live game output and session logs.
- Launch warnings and error reporting.
- Previous session history.
- Copy and export diagnostic logs.

### Controller support
VICE includes experimental automatic PlayStation 5 DualSense-to-Xbox controller translation.

Once the required dependencies are installed, translation activates automatically during game sessions without requiring an additional application or toggle.

- USB and Bluetooth connectivity.
- Virtual Xbox 360 controller emulation.
- Analog thumbstick and trigger support.
- Automatic reconnection and cleanup.

### AI-assisted configuration
Generate configuration prompts for coding assistants such as OpenAI Codex and Claude Code to help configure unfamiliar ports and their launch requirements.

### Designed for Windows
- Modern, animated interface.
- Custom VICE branding.
- Responsive layouts.
- Reduced-motion support.
- Configuration backup and restoration.
- Lightweight Go backend.

## Installation

### Installer

1. Download the latest installer from the Releases section.
2. Run the downloaded setup executable.
3. Select your preferred installation location.
4. Complete the installation.
5. Launch VICE from the Start menu or desktop shortcut.

### Portable executable

VICE can also be launched directly using the standalone executable without installing the application.

## Tutorial: Setting up your first port

Getting a port running with VICE is straightforward. You only need a working port, your game files, and its launch requirements.

### Step 1: Prepare your port

Before opening VICE, make sure you have:

- A downloaded and compiled port, or a precompiled release.
- Your legally obtained game files.
- Any dependencies required by the port.

VICE manages and launches existing ports. It does not compile ports or provide game files.

### Step 2: Add your port

Open VICE and add a new port configuration.

Give your port a recognizable name so you can easily identify it later. This is especially useful if you have multiple versions or builds installed.

### Step 3: Configure your paths

Specify the locations required by your port.

| Setting | Description |
|---|---|
| Port location | The folder containing your port installation. |
| Game location | The folder containing your game files. |
| Executable | The executable responsible for starting the port. |
| Working directory | The directory from which the executable should run, if required. |

Make sure these paths point to the correct files and folders.

If your port does not launch from an executable, you can also specify a PowerShell command which will be executed in the port directory when you press play. 

### Step 4: Create a launch profile

Launch profiles allow you to save different configurations without manually changing your settings every time you play.

For example, you could create profiles for:

- Balanced performance
- Maximum FPS
- High-quality graphics
- Experimental settings

Each profile can have its own launch arguments, environment variables, and scripts.

### Step 5: Configure launch arguments

If your port requires additional command-line arguments, enter them into your profile's launch arguments field.

Refer to your port's documentation for the correct arguments.

If your port does not require additional arguments, you can leave this field empty.

### Step 6: Configure environment variables

Some ports use environment variables to control their graphics backend, memory management, debugging, performance settings, or other behavior.

Instead of manually entering these variables into a terminal every time you launch the game, you can save them directly in VICE.

For each required variable:

1. Enter the variable name.
2. Enter its corresponding value.
3. Save your configuration.

VICE applies these variables automatically when launching the port.

You only need to configure them once per profile.

### Step 7: Configure launch scripts (optional)

If your port requires commands to run before or after the game launches, you can configure them using VICE's script support.

- **Pre-launch scripts:** Run preparation commands before starting the game.
- **Post-launch scripts:** Run commands after the game session ends.

If your port does not require scripts, leave these fields empty.

Only execute scripts from sources you trust.

### Not sure what settings your port needs?

VICE includes AI-assisted configuration tools to make setting up unfamiliar ports easier.

1. Open VICE's AI-assisted configuration feature.
2. Generate a configuration prompt.
3. Open a coding assistant such as OpenAI Codex or Claude Code.
4. Give the assistant access to your port's source code or documentation.
5. Paste the generated prompt.
6. Review the configuration provided by the assistant.
7. Apply the recommended settings in VICE.

This can help identify:

- The correct executable.
- Required launch arguments.
- Required environment variables.
- Working directory requirements.
- Pre-launch and post-launch commands.
- Available performance configurations.

Always review AI-generated configurations before using them.

### Step 8: Launch your game

Return to the main launcher screen, select your port and preferred profile, and press **Play**.

VICE will handle the configured launch process automatically.

Your settings are saved, so the next time you want to play, simply select your profile and launch the game.

### Troubleshooting

If your game fails to launch, check the following:

| Problem | What to check |
|---|---|
| Game does not start | Executable path and required dependencies. |
| Game closes immediately | Session logs, launch arguments, and environment variables. |
| Game files not found | Game location and working directory. |
| Poor performance | Port-specific performance settings and selected profile. |
| Controller not detected | Controller connection and required translation dependencies. |
| Settings not working | Whether the correct launch profile is selected. |

VICE's built-in session logs can help identify the cause of launch failures.

## DualSense setup

VICE can automatically translate input from a PlayStation 5 DualSense controller into Xbox controller input for ports that require XInput.

### Requirements

- ViGEmBus virtual gamepad driver.
- `SDL2.dll` (x64).
- `ViGEmClient.dll` (x64).

### Installation

1. Install the required virtual gamepad driver.
2. Obtain the required DLLs from trusted sources.
3. Place both DLLs inside the following directory:

```text
%APPDATA%\VICE Launcher\Controller\
```

4. Restart VICE.
5. Connect your DualSense controller using USB or Bluetooth.
6. Launch your game.

Controller translation will activate automatically when its dependencies are available. No additional toggle is required.

**Note:** Controller support is experimental. Vibration forwarding, adaptive triggers, native haptics, motion controls, and touchpad input are not currently supported. ViGEmBus is also a retired project.

## Configuration storage

VICE stores application settings, port configurations, and session information in:

```text
%APPDATA%\VICE Launcher\
```

Back up this directory before installing experimental builds or making significant configuration changes.

Configuration backups can also be managed directly through the application settings.

## Technology

| Component | Technology |
|---|---|
| Backend | Go |
| Interface | HTML, CSS, JavaScript |
| Communication | Local HTTP API |
| Controller input | SDL2 |
| Virtual controller | ViGEm |
| Installer | NSIS |
| Platform | Windows x64 |

## Current version

### VICE 2.4.2 Preview

- Official VICE branding and application icon.
- Integrated launcher and installer branding.
- About VICE section in Settings.
- Application version and platform information.
- Improved settings responsiveness.
- Improved session management.
- Optimized live log rendering.
- Experimental DualSense translation.
- Windows GUI executable.

## Security

VICE supports user-configured executable commands and PowerShell scripts. Always review imported profiles and commands before executing them.

Current preview builds are unsigned and may receive heuristic antivirus detections. These detections have not been independently resolved. Review the source code and exercise appropriate caution when running preview builds.

## Contributing

Suggestions, bug reports, and improvements are welcome.

When reporting an issue, please include:

- VICE version.
- Windows version.
- Steps to reproduce the issue.
- Expected and actual behavior.
- Relevant diagnostic logs, with sensitive information removed.

## Disclaimer

VICE is an independent, unofficial launcher. It is not affiliated with, endorsed by, or sponsored by Rockstar Games, Take-Two Interactive, Sony Interactive Entertainment, or Microsoft.

VICE does not include game files. Users are responsible for obtaining their games and associated software legally.

VICE requires legally obtained files and provides no emulation software or games at all.
---

**VICE Launcher**

Built for players who want more control.
