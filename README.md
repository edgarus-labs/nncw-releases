# NNCW - Not Norton Commander

Two-panel file manager for Windows in the style of Norton Commander, with a Windows 2.01 and a DOS look. Freeware.

Download `nncw-<version>-x64.msi` from [Releases](../../releases/latest).

## What it does

- Copy, move, delete, find files, directory sizes, attributes, split and combine
- Viewer (text, hex, images) and editor
- FTP, FTPS, SFTP and SCP panels
- ZIP and other archives as directories
- cmd or PowerShell terminal behind the panels (Ctrl+O)

## Requirements

64-bit Windows 10 or 11. The terminal needs Windows 10 1809 or later. SFTP and SCP need the Windows OpenSSH client (Settings > System > Optional features).

## Install

Run the MSI.

- **Install**: for your account only, in `%LOCALAPPDATA%\Programs\NNCW`, no administrator rights.
- **Advanced**: for all users in `C:\Program Files\NNCW`, another folder, or a desktop shortcut.

Silent:

```
msiexec /i nncw-<version>-x64.msi /qn
msiexec /i nncw-<version>-x64.msi /qn ALLUSERS=1
```

The second command installs for all users and must run as administrator.

A new MSI replaces the installed version and removes what older NCW installers left behind. Settings in `%APPDATA%\NCW` are kept, also on uninstall.

The installer is not signed yet. If SmartScreen stops it: More info > Run anyway.

## License

Freeware, (c) 2026 Edgarus Labs. Free to use and pass on unmodified, not for sale. Full terms are in the installer.

Norton Commander is a trademark of its owner; NNCW is not affiliated with it.
