# ZgData Toolkit 1.4.0

Current production build: 03.09.2026.

Production artifact: ZgDataToolkit-1.4.0-win-x64.zip
SHA256: 2948d35813fa3c5acebafe120e4ce0cb320b2e33b34a15fe6f6ceecb6bbd1717

## New in the current build

### Account / Mail / Connection Rescue
- Outlook/Mail configuration inventory for migration and troubleshooting.
- Windows Credential inventory without extracting or displaying saved passwords.
- Mapped drive/NAS discovery including persistent/disconnected mappings.
- TEST CURRENT CREDENTIAL performs a real access test using the current Windows session and reports WORKS / FAILS / UNKNOWN.
- Credential impact analysis checks Windows Services and Scheduled Tasks before a password change.
- Reconnect / Replace Credential uses the Windows credential prompt; the password remains outside Toolkit.
- COPY USERNAME / TARGET / UNC, OPEN SHARE, OK / OBSERVE / ACTION REQUIRED statuses.
- Improved Chrome and Edge Password Manager navigation.
- License / Migration inventory retained; demo credential section removed.

### Network Discovery / Asset Scanner V1-V5
- Automatic local IPv4 adapter/CIDR detection and parallel LAN discovery.
- IP, hostname, ping, MAC and vendor hints.
- QUICK / STANDARD / DEEP service and TCP port discovery.
- SMB share discovery and UNC actions.
- Device classification for Windows, Linux, NAS, printers, network appliances, cameras/NVR and VM/host systems.
- PING, WEB UI, OPEN SHARE, RDP, WAKE ON LAN and clipboard actions.
- Snapshot/history comparison with NEW / CHANGED / MISSING states.
- HTML and CSV reports.
- UI improvements for readable headers, horizontal scrolling, action feedback and persistent selected-row highlighting.

## Existing 1.4.0 modules retained
- Network & Cloud Diagnostics
- Apross Client Monitor / Resource Guard
- GDI / USER Limits
- Printer Diagnostics & Repair
- System Health
- Apross Regional Settings
- Storage / SMART Diagnostics
- Windows Repair & Health
- Performance / Full Gas
- Startup / Services Diagnostics

Security note: diagnostic reports do not include credential passwords, credential blobs or authentication tokens.