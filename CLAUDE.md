# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HidHide is a Windows kernel-mode filter driver that provides a "Gaming Input Peripherals Device Firewall" for Windows 10+. It allows selective hiding of HID (Human Interface Device) devices from specific applications while maintaining access for whitelisted applications. This is primarily used to prevent dual input issues when using virtual device feeder applications like vJoy and Joystick Gremlin.

## Architecture

The solution consists of four main components organized in a Visual Studio solution:

### Driver (`HidHide/`)
- **Core**: Windows kernel-mode filter driver (KMDF 1.13+)
- **Entry Point**: `src/Driver.c` - Main driver initialization and unload handlers
- **Device Management**: `src/Device.c` - Device creation and context management
- **Core Logic**: `src/Logic.c` - Whitelist/blacklist filtering, process monitoring
- **Control Device**: `src/ControlDevice.c` - IOCTL interface for configuration
- **Configuration**: Stores settings in registry under `HKLM\SYSTEM\CurrentControlSet\Services\HidHide\Parameters\`

### Command Line Interface (`HidHideCLI/`)
- **Purpose**: Command-line tool for driver configuration
- **Main**: `src/HidHideCLI.cpp` - Entry point and command parsing
- **Commands**: `src/Commands.cpp` - Implementation of CLI commands
- **Driver Communication**: `src/FilterDriverProxy.cpp` - IOCTL communication with driver

### GUI Client (`HidHideClient/`)
- **Purpose**: Windows GUI application for user-friendly configuration
- **Main Dialog**: `src/HidHideClientDlg.cpp` - Main application window
- **Applications Tab**: `src/WhitelistDlg.cpp` - Whitelist management
- **Devices Tab**: `src/BlacklistDlg.cpp` - Device blacklist management

### Service Watchdog (`Watchdog/`)
- **Purpose**: Service monitoring component
- **Dependencies**: Uses vcpkg for dependencies (vcpkg.json, vcpkg-configuration.json)

## Build Commands

### Using Visual Studio
The project uses Visual Studio 2022 with the following build configurations:
- **Debug**: Development builds with debugging symbols
- **Release**: Optimized builds for testing
- **Production Release**: Final production builds

Build the entire solution:
```cmd
msbuild /p:Configuration="Release" /p:Platform="x64" "HidHide.sln"
msbuild /p:Configuration="Release" /p:Platform="ARM64" "HidHide.sln"
```

### Driver Packaging
After building, create distribution packages:
```cmd
makecab.exe /f HidHide_x64.ddf
makecab.exe /f HidHide_ARM64.ddf
```

### Development Installation
For development testing, use the deprecated reinstall script:
```cmd
cd HidHide
ReinstallDriver.cmd
```

## Registry Configuration

The driver stores configuration in the Windows registry:
- **Service Parameters**: `HKLM\SYSTEM\CurrentControlSet\Services\HidHide\Parameters\`
- **WhitelistedFullImageNames**: REG_MULTI_SZ - Applications allowed to access hidden devices
- **BlacklistedDeviceInstancePaths**: REG_MULTI_SZ - Device instance paths to hide
- **Active**: DWORD - Enable/disable the service
- **WhitelistedInverse**: DWORD - Inverse whitelist behavior

## IOCTL Interface

The driver exposes a control device (`\\Device\\HidHide`) with the following IOCTLs:
- `IOCTL_GET_WHITELIST/IOCTL_SET_WHITELIST` - Manage application whitelist
- `IOCTL_GET_BLACKLIST/IOCTL_SET_BLACKLIST` - Manage device blacklist
- `IOCTL_GET_ACTIVE/IOCTL_SET_ACTIVE` - Control service state
- `IOCTL_GET_WLINVERSE/IOCTL_SET_WLINVERSE` - Control whitelist inverse mode

## Logging and Tracing

The driver provides comprehensive logging through Windows Event Tracing (ETW):
- **System Events**: Available in Event Viewer under Windows Logs → System
- **Detailed Tracing**: Available under Applications and Services Logs → Nefarius
- **Extended Tracing**: Controlled via `wevtutil` commands

Enable extended tracing:
```cmd
wevtutil set-log Nefarius-Drivers-HidHide/Diagnostic /e:false
wevtutil set-log Nefarius-Drivers-HidHide/Diagnostic /k:5
wevtutil set-log Nefarius-Drivers-HidHide/Diagnostic /e:true
```

## CI/CD

The project uses AppVeyor for continuous integration:
- **Build Script**: `appveyor.yml` - Automated build configuration
- **Artifact Collection**: `stage0.ps1` - PowerShell script for artifact management and code signing
- **Supported Platforms**: x64 and ARM64
- **Build Triggers**: Only on master branch, skips commits that only change .md files

## Key Security Features

- **Process Monitoring**: Tracks process creation and image loading for access control
- **Session Isolation**: Uses Windows session IDs for proper isolation
- **Registry Protection**: Secure storage of configuration in protected registry locations
- **Code Signing**: Production builds are digitally signed for Windows driver requirements

## Development Notes

- The driver uses Windows Driver Framework (WDF) for modern driver development
- All code follows Microsoft's driver development guidelines and SAL annotations
- The solution supports both x64 and ARM64 architectures
- Driver installation requires administrative privileges and may trigger system reboot
- The project is designed for Windows 10+ with KMDF 1.13+ support