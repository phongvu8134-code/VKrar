# VKrar
High-speed modular archive manager for Windows — faster and more capable than WinRAR.

Changelog v1.0.0
- First release

Changelog v1.0.1
- Full 28-format compression support: Added native archive writers for .zipx, .rar (via WinRAR CLI when installed), .tar.*, .zst, .gz, .xz, .bz2, .lz4, .br, .lz, .z, .cab, .iso (ISO 9660 + Joliet Unicode), .cpio, .arj, .lzh, .ar, and .uue across Create, Convert, and Clean & Compress views.
- Fixed WinRAR password prompts (.rar, .7z, .zip): Automatically opens the password dialog when previewing, opening, extracting, or testing password-protected WinRAR archives (both standard -p and encrypted filenames -hp), plus an inline Enter password button in the archive header.
- Upgraded Cloud Hash Guard & VirusTotal: Checks SHA-256 availability on VirusTotal before opening links (no more "Item not found" dead pages for newly created/private files), adds one-click Upload to VirusTotal (opens the upload page and selects the file in Explorer), optional VirusTotal API Key for direct in-app scanning, and a local Windows Defender scan shortcut.
- Bilingual Setup & Uninstaller: Added full Vietnamese / English switching to VKrar-Setup.exe and Uninstall.exe, synced automatically with VKrar and VKrarUpdater.
Smarter Auto-Updater: Automatically resolves the latest GitHub Release via vX.Y.Z, X.Y.Z, or /releases/latest and prioritizes downloading VKrar-Setup.exe.
