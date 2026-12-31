# Utilities

This folder contains reusable components and general features for the SharkExample app.

## Components

### UpdateManager
- **File**: `UpdateManager.swift`
- **Description**: GitHub Releases API integration for checking app updates
- **Usage**: Displays current version, checks for updates, opens release page
- **Note**: Requires `com.apple.security.network.client` entitlement

## Usage Example

```swift
// In SettingsView.swift
@StateObject private var updateManager = UpdateManager.shared

Button("Check for Updates") {
    Task {
        await updateManager.checkForUpdates()
    }
}
```

See [Shark UpdateManager](../Shark/Utilities/UpdateManager.swift) for the full implementation source.
