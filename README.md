# MicroB Setting Releases

Public artifact-only distribution channel for **MicroB Setting** (`app.revanced.android.gms`).

This repository contains **only signed Android APKs, SHA-256 checksums, update manifests (`android-update.json`), and release notes**. Application source code is kept private in `Benighter/MicroB-Setting`.

## Latest Release: v1.0.1 (`250932011`)

- **APK**: `MicroB-Setting-1.0.1.apk`
- **APK SHA-256**: `9f10ae91cf50a3f38a04cebec3003123e9b4b12514d29a09de51d55be00af40a`
- **Signer Certificate**: `CN=Bennet Nkolele, OU=Benighter Software, O=Benighter Software, L=Johannesburg, C=ZA`
- **Signer SHA-256**: `B3:0A:A5:7A:CD:37:EA:8C:10:A3:26:47:D0:80:5E:B0:2F:AD:CF:2E:6F:61:0F:EB:2C:1F:47:15:AE:76:52:F5`
- **Update Feed**: `https://github.com/Benighter/MicroB-Setting-Releases/releases/latest/download/android-update.json`

### What's New in v1.0.1

- Fixed compatibility version reporting so YouTube ReVanced never shows an outdated version dialog.
- Rebranded completely as MicroB Setting with consistent naming and custom emerald icons.
- Self-built and signed with a private Benighter Software 4096-bit release key.
- Stripped 23 sensitive permissions (Camera, Contacts, SMS, Location, Storage, Phone State, Bluetooth, NFC, Sensors, Overlay).
- Includes Privacy & Trust Audit live request log and SHA-256 verified Check for Updates.
