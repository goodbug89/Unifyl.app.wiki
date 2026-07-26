# Pro and Licensing

Unifyl is available in two tiers: **Free** and **Pro**. The Free tier provides core file management capabilities, while Pro unlocks all advanced features including AI, developer tools, media tools, and more. This page covers the feature comparison, purchasing, activation, and license management.

---

## Table of Contents

1. [Free vs Pro Feature Comparison](#free-vs-pro-feature-comparison)
2. [14-Day Free Trial](#14-day-free-trial)
3. [Purchasing Pro](#purchasing-pro)
4. [Buying Pro in the Mac App Store](#buying-pro-in-the-mac-app-store)
4. [License Activation](#license-activation)
   - [Entering Your License Key](#entering-your-license-key)
   - [LemonSqueezy API Integration](#lemonsqueezy-api-integration)
   - [Keychain Storage](#keychain-storage)
5. [Activation Limit](#activation-limit)
6. [Deactivation](#deactivation)
7. [Offline Grace Period](#offline-grace-period)
8. [Pro Title Bar Indicator](#pro-title-bar-indicator)
9. [Feature Gate System](#feature-gate-system)
10. [Troubleshooting](#troubleshooting)

---

## Free vs Pro Feature Comparison

### Core File Management

| Feature | Free | Pro |
|---------|:----:|:---:|
| Single/dual pane layout | Yes | Yes |
| Basic search and filter | Yes | Yes |
| FTP/SFTP (basic) | Yes | Yes |
| ZIP read (browse archives) | Yes | Yes |
| Bookmarks | Yes | Yes |
| Command Palette | Yes | Yes |
| Inline Terminal | Yes | Yes |
| File History | Yes | Yes |
| Checksum verification | Yes | Yes |
| File permissions editor | Yes | Yes |
| Git status badges | Yes | Yes |

### Advanced Tools (Pro Only)

| Feature | Free | Pro |
|---------|:----:|:---:|
| All remote protocols (FTPS, WebDAV, SMB, AFP, NFS) | - | Yes |
| All cloud providers (Google Drive, Dropbox, OneDrive, S3, B2, GCS, Azure) | - | Yes |
| Multi Rename | - | Yes |
| Directory Diff | - | Yes |
| Folder Sync | - | Yes |
| Archive write (create ZIP, 7z, TAR) | - | Yes |
| Clipboard history | - | Yes |
| Smart Folder (file cart) | - | Yes |
| Automation engine | - | Yes |
| App Uninstaller | - | Yes |
| Folder report | - | Yes |
| Media Converter & Audio Converter | - | Yes |
| EXIF Batch Editor | - | Yes |
| PDF Tools (merge/split) | - | Yes |
| Docker Explorer | - | Yes |
| Process File Map | - | Yes |
| Port / Socket Viewer | - | Yes |
| Content search (file contents) | - | Yes |
| Folder Heatmap | - | Yes |
| Large File Finder | - | Yes |
| File X-Ray | - | Yes |
| File Monitor | - | Yes |
| File Split/Merge | - | Yes |
| Batch extension change | - | Yes |
| Text tools | - | Yes |
| Diff Heatmap | - | Yes |
| SSH Tunnel Manager | - | Yes |
| Git Panel (full) | - | Yes |
| Log Viewer | - | Yes |
| Macro Recorder | - | Yes |
| Workspace layouts | - | Yes |
| Hex Editor | - | Yes |
| 3-Way Merge | - | Yes |
| Scheduled tasks | - | Yes |
| Incremental backup | - | Yes |
| Regex rename | - | Yes |
| Subtitle preview | - | Yes |

### AI Features (Pro Only)

| Feature | Free | Pro |
|---------|:----:|:---:|
| Semantic Search | - | Yes |
| AI Auto-Classify | - | Yes |
| AI Rename | - | Yes |
| Duplicate Intelligence (AI) | - | Yes |
| Smart Tagging (NLP) | - | Yes |
| Natural Language Commands | - | Yes |
| File Summarization | - | Yes |
| Enhanced Duplicates | - | Yes |
| Organization Recommendations | - | Yes |

---

## 14-Day Free Trial

New users receive a **14-day free trial** of all Pro features:

- The trial begins when Unifyl is first launched
- During the trial, all Pro features are fully functional
- No credit card or registration required
- An upgrade nudge banner appears as the trial nears expiration
- After the trial expires, Pro features show a feature-locked overlay

**Trial storage:** The trial start timestamp is stored in the **macOS Keychain** (not UserDefaults), making it tamper-resistant. Users cannot reset the trial by deleting preferences.

**Expired ratchet:** Once the trial expires, a permanent `trialExpired` flag is written to the Keychain. Even if the system clock is set backwards, the expired flag prevents re-activation of the trial. This ratchet mechanism ensures the 14-day trial cannot be extended through clock manipulation.

The `UpgradeSheet` and `UpgradeNudgeBanner` views handle trial-related UI prompts.

---

## Purchasing Pro

Unifyl Pro is available as a **one-time purchase for $39.99** (no subscription):

1. Click the upgrade prompt or navigate to the purchase option
2. The `CheckoutWebView` opens the LemonSqueezy checkout page in an embedded WebView
3. Complete the payment through LemonSqueezy's secure payment processor
4. Receive a license key via email
5. Enter the key in Unifyl to activate

Payment is processed by [LemonSqueezy](https://lemonsqueezy.com), a merchant of record that handles:
- Credit card processing
- VAT/sales tax calculation
- Invoicing and receipts
- Refund processing

---

## Buying Pro in the Mac App Store

Since 1.4.0 there are two ways to own Pro, and either one unlocks the same
feature set. The App Store edition uses an in-app purchase instead of a
license key.

| | Direct download | Mac App Store |
|---|---|---|
| Price | $39.99 one-time | $39.99 one-time (Apple's localized price) |
| Mechanism | LemonSqueezy checkout, license key by email | Non-consumable in-app purchase |
| Activation | Enter the key once | Nothing to enter — ownership is your Apple Account |
| Family Sharing | No | Yes |
| Second Mac | Same key, up to 3 activations | Sign in with the same Apple Account |

**To buy:** **Unifyl ▸ Unifyl Pro…** (added in 1.6.2 so the sheet is reachable
without hitting a locked feature first), or any upgrade prompt. On the App
Store build the button shows Apple's price for your region and goes straight
to the system purchase sheet.

**Restore Purchases** — same sheet — covers "I already bought this on another
Mac". It reports what actually happened rather than leaving you guessing:
restored, no purchase found on this Apple Account, or an App Store sync
failure with the real reason. An Ask to Buy purchase awaiting a family
organizer's approval says so and activates on its own once approved.

If you own a LemonSqueezy license *and* make an App Store purchase, whichever
resolves to Pro wins; the two never conflict. A license bought before 1.4.0
keeps working untouched — it restores from the Keychain on first launch of a
newer build with no action from you.

> **The two editions are separate apps.** The App Store build is sandboxed and
> omits what the sandbox forbids — the Git panel, Docker, ffmpeg-based media
> conversion, and Sparkle auto-update. Its paywall does not advertise them.
> Buying Pro in one channel does not unlock the other channel's app.

---

## License Activation

### Entering Your License Key

1. Go to **Settings** or click the upgrade prompt
2. The `LicenseActivationSheet` appears with a text field
3. Paste or type your license key
4. Click **Activate**
5. Unifyl contacts the LemonSqueezy API to validate and activate the key
6. On success, Pro features are immediately unlocked

### LemonSqueezy API Integration

The `LemonSqueezyClient` handles all license API communication:

**Activation** (`activate`):
1. Sends the license key and instance name (your Mac's name from `Host.current().localizedName`) to the LemonSqueezy activation endpoint
2. The API validates the key and creates an activation instance
3. Returns the tier (Pro), instance ID, and activation status
4. The instance ID is stored for future validation

**Validation** (`validate`):
1. Sends the license key and instance ID to the validation endpoint
2. The API confirms the license is still valid
3. Returns the current tier
4. Called on each app launch to verify the license

**Response handling**:
- Successful responses are decoded into typed response structures
- Error codes are mapped to `LemonSqueezyError` cases for clear error messaging

### Keychain Storage

License data is securely stored in the macOS Keychain using the `KeychainService`:

| Key | Value |
|-----|-------|
| `unifyl.license.key` | The license key string |
| `unifyl.license.tier` | The activated tier ("pro") |
| `unifyl.license.lastValidated` | Timestamp of last successful validation |
| `unifyl.license.instanceId` | The LemonSqueezy activation instance ID |

Using the Keychain ensures:
- License data survives app reinstalls (as long as the Keychain entry persists)
- Credentials are encrypted at rest by macOS
- Other applications cannot read the license data

---

## Activation Limit

Each license key supports activation on up to **3 devices**:

- Each Mac counts as one activation (identified by a unique instance ID)
- When you reach the limit, additional activations are rejected with the error: "Already in use on 3 devices. Please deactivate an existing device first."
- Deactivating a device frees up one activation slot

The `LemonSqueezyError.activationLimitReached` case handles this scenario with a clear error message.

---

## Deactivation

To deactivate Unifyl Pro on a specific device:

1. Go to Settings > License
2. Click **Deactivate**
3. The `LicenseManager` calls `LemonSqueezyClient.deactivate` with the stored key and instance ID
4. The API releases the activation slot
5. Local license data is cleared from the Keychain
6. The app reverts to the Free tier

This is useful when:
- Moving to a new Mac
- Reaching the activation limit
- Selling or giving away a Mac

---

## Offline Grace Period

Unifyl validates your license with the LemonSqueezy server on each launch. When the server is unreachable:

| Scenario | Behavior |
|----------|----------|
| **Within 30-day grace period** | Pro features remain active. The last validation timestamp is checked against the 30-day window. |
| **Past 30-day grace period** | Pro features are locked until a successful online validation. |
| **Transient network error** | Grace period applies. Includes timeout, DNS failure, server errors. |
| **Invalid key response** | Immediate revocation. The server definitively rejected the key. |

The `LicenseManager.applyGracePeriodFallback()` method handles the grace period logic:

1. Reads the `lastValidated` timestamp from the Keychain
2. If within 30 days of the last successful validation, maintains the Pro tier
3. If beyond 30 days, revokes the Pro tier locally

This ensures you can use Unifyl Pro during flights, in areas with poor connectivity, or when the LemonSqueezy server is temporarily down.

---

## Pro Title Bar Indicator

When Unifyl Pro is activated, the app title changes to include "Unifyl Pro" to confirm your active license status. This is visible in:

- The main window title bar
- The About dialog
- The Settings window

---

## Feature Gate System

The feature gating system is implemented through two key types:

### `AppTier` Enum

```
AppTier
├── .basic  (Free)
└── .pro    (Pro - $39.99)
```

The `AppTier.current` static property resolves to the runtime tier from `LicenseManager.shared.currentTier`.

### `Feature` Enum

Every feature in Unifyl is declared in the `Feature` enum with its required tier:

**Free features** (11): `dualPane`, `basicSearch`, `ftpSftp`, `zipRead`, `bookmarks`, `commandPalette`, `inlineTerminal`, `fileHistory`, `checksum`, `filePermissions`, `gitStatus`

**Pro features** (40+): Everything else, including all advanced tools and AI features.

The `FeatureGateManager` checks `Feature.requiredTier` against `AppTier.current`:
- If the user's tier meets or exceeds the required tier, the feature is accessible
- Otherwise, a `FeatureLockedOverlay` is displayed over the feature's view, with an upgrade prompt

### Gated Entry Points

Feature gates are enforced at **all** entry points into Pro features:

| Entry Point | Coverage |
|-------------|----------|
| **Menu bar** | All 9 menus gate Pro items before executing actions |
| **Command Palette** | 47+ Pro commands show upgrade prompt instead of executing |
| **Right-click context menu** | 9 Pro actions (Multi Rename, Smart Folder, Compress, etc.) are gated |
| **Keyboard shortcuts** | Ctrl+S (Smart Folder), Ctrl+H (Hex Editor), Ctrl+P (Process Map) check tier |
| **Developer menu** | Git Panel, Git History, Log Viewer require Pro |

This ensures there is no ungated path to any Pro feature, regardless of how the user attempts to access it.

---

## Troubleshooting

### "Invalid license key"

- Double-check the key for typos (copy-paste from the email to avoid errors)
- Ensure there are no leading or trailing spaces
- The key should be in the format provided by LemonSqueezy (typically a UUID-like string)
- If you purchased but did not receive a key, check your spam folder or contact support via the LemonSqueezy order page

### "Already in use on 3 devices"

- You have reached the activation limit of 3 devices
- Deactivate Unifyl on a device you no longer use:
  1. Open Unifyl on that device
  2. Go to Settings > License
  3. Click Deactivate
- If you no longer have access to the old device, contact support with your order ID to request a manual deactivation

### Offline validation fails

- Unifyl allows a 30-day grace period after the last successful validation
- If you have been offline for more than 30 days, connect to the internet and launch Unifyl to re-validate
- Ensure your network is not blocking connections to `api.lemonsqueezy.com`
- If behind a corporate firewall or VPN, check that HTTPS traffic to LemonSqueezy is allowed

### Pro features locked after update

- App updates may occasionally require re-validation
- Launch the app while connected to the internet to trigger automatic validation
- If the issue persists, try deactivating and reactivating with the same key
- Check that your Keychain has not been reset (e.g., after a macOS reinstall)

### License data lost after macOS reinstall

- If the Keychain was not migrated, the license data may be lost
- Simply re-enter your license key in Settings > License
- This uses one of your 3 activation slots (deactivate the old instance if needed)
- Your license key itself is not stored on the device -- it is always available in your purchase confirmation email

### Refund policy

- Refund requests are handled through LemonSqueezy's refund policy
- Contact support via the order confirmation page or receipt email
- Refunds are typically processed within 5-10 business days
