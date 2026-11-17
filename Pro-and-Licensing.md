# Pro and Licensing

Unifyl is available in two tiers: **Free** and **Pro**. The Free tier provides core file management capabilities, while Pro unlocks all advanced features including AI, developer tools, media tools, and more. This page covers the feature comparison, purchasing, activation, and license management.

---

## Table of Contents

1. [Free vs Pro Feature Comparison](#free-vs-pro-feature-comparison)
2. [14-Day Free Trial](#14-day-free-trial)
3. [Purchasing Pro](#purchasing-pro)
4. [Buying Pro in the Mac App Store](#buying-pro-in-the-mac-app-store)
5. [License Activation](#license-activation)
   - [Entering Your License Key](#entering-your-license-key)
   - [LemonSqueezy API Integration](#lemonsqueezy-api-integration)
   - [Keychain Storage](#keychain-storage)
6. [Activation Limit](#activation-limit)
7. [Deactivation](#deactivation)
8. [Offline Grace Period](#offline-grace-period)
9. [Pro Status Indicators](#pro-status-indicators)
10. [Feature Gate System](#feature-gate-system)
11. [Troubleshooting](#troubleshooting)

---

## Free vs Pro Feature Comparison

### Core File Management

| Feature | Free | Pro |
|---------|:----:|:---:|
| Dual-pane layout | Yes | Yes |
| Basic search and filter | Yes | Yes |
| FTP, FTPS and SFTP (password or SSH key) | Yes | Yes |
| ZIP read (browse archives) | Yes | Yes |
| Creating archives (Compress…) | Yes | Yes |
| Bookmarks | Yes | Yes |
| Command Palette | Yes | Yes |
| Inline Terminal ¹ | Yes | Yes |
| File History | Yes | Yes |
| Checksum verification | Yes | Yes |
| File permissions editor | Yes | Yes |
| Git status badges ¹ | Yes | Yes |

¹ Direct-download build only; the Mac App Store edition does not include these.

### Advanced Tools (Pro Only)

| Feature | Free | Pro |
|---------|:----:|:---:|
| WebDAV and SMB connections | - | Yes |
| All cloud providers (Direct: Google Drive, Dropbox, OneDrive, S3, B2, GCS, Azure Blob · App Store: S3, B2, GCS, Azure Blob) | - | Yes |
| Multi Rename | - | Yes |
| Directory Diff | - | Yes |
| Folder Sync | - | Yes |
| Archive write (copy, move, delete, rename inside an existing archive) | - | Yes |
| Clipboard history | - | Yes |
| Smart Folder (file cart) | - | Yes |
| Automation engine ¹ | - | Yes |
| App Uninstaller | - | Yes |
| Folder report | - | Yes |
| Media Converter & Audio Converter ¹ | - | Yes |
| EXIF / Metadata Editor | - | Yes |
| PDF Tools (merge/split) | - | Yes |
| Docker Explorer ¹ | - | Yes |
| Process File Map ¹ | - | Yes |
| Port / Socket Viewer ¹ | - | Yes |
| Content search (file contents) | - | Yes |
| Folder Heatmap | - | Yes |
| Large File Finder | - | Yes |
| Reclaim Space | - | Yes |
| File X-Ray | - | Yes |
| File Monitor | - | Yes |
| File Split/Merge | - | Yes |
| Batch extension change | - | Yes |
| Text tools | - | Yes |
| Diff Heatmap | - | Yes |
| SSH Tunnel Manager ¹ | - | Yes |
| Git Panel (full) ¹ | - | Yes |
| Log Viewer | - | Yes |
| Macro Recorder | - | Yes |
| Workspace layouts | - | Yes |
| Hex Editor | - | Yes |
| 3-Way Merge | - | Yes |
| Scheduled tasks ¹ | - | Yes |
| Incremental backup | - | Yes |
| Regex rename | - | Yes |
| Subtitle preview | - | Yes |

### AI Features (Pro Only)

| Feature | Free | Pro |
|---------|:----:|:---:|
| Semantic Search | - | Yes |
| AI Category Tags | - | Yes |
| AI Rename | - | Yes |
| Duplicate Detector | - | Yes |
| Smart Tagging (NLP) | - | Yes |
| Natural Language Commands | - | Yes |
| File Summarization | - | Yes |
| Enhanced Duplicates | - | Yes |
| Organization Suggestions | - | Yes |
| [Auto-pilot](Auto-Pilot) (Downloads tidying) | - | Yes |

---

## 14-Day Free Trial

New users receive a **14-day free trial** of all Pro features:

- The trial begins automatically when Unifyl is first launched — there is nothing to start
- During the trial, all Pro features are fully functional
- No credit card or registration required
- The bottom banner shows the days remaining ("PRO Trial: N day(s) remaining") with a **Buy Now** link, and the upgrade sheet shows "Free trial active · N days remaining"
- After the trial ends, using a Pro feature opens the upgrade sheet instead of the feature

**Trial storage:** The first-launch timestamp is stored in the **macOS Keychain** (with a copy in UserDefaults that is only used as a fallback), so deleting preferences does not reset the trial.

**Expired ratchet:** Once the trial expires, a permanent expired flag is written to the Keychain. Even if the system clock is set backwards, the flag prevents the trial from reactivating. (A single launch with an implausible clock — more than about a year past first launch — is treated as a broken clock rather than an expired trial.)

The `UpgradeSheet` and `UpgradeNudgeBanner` views show the trial state.

---

## Purchasing Pro

Unifyl Pro is available as a **one-time purchase for $24.99** (no subscription):

1. Choose **Unifyl ▸ Unifyl Pro…**, or click any upgrade prompt
2. Click **Buy Pro — $24.99 once**. The `CheckoutWebView` opens the LemonSqueezy checkout page in an in-app sheet
3. Complete the payment through LemonSqueezy's secure payment processor
4. Receive a license key via email
5. Enter the key in Unifyl to activate (the Enter License Key sheet opens by itself when the checkout reaches its order confirmation)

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
| Price | $24.99 one-time | One-time; the App Store shows Apple's price for your region |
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

A license bought before 1.4.0 keeps working untouched — it restores from the
Keychain on launch of a newer build with no action from you.

> **The two editions are separate apps.** The App Store build is sandboxed and
> omits what the sandbox forbids — the Git panel and Git status badges, Docker,
> the terminal, SSH tunnels, media conversion, Process Map, Port Viewer, the
> automation engine and scheduled tasks, the Google Drive / Dropbox / OneDrive
> connections, plugins, and Sparkle auto-update. Its paywall does not advertise
> them. The App Store build has no license-key field and the direct build has no
> in-app purchase, so buying Pro in one channel does not unlock the other
> channel's app.

---

## License Activation

### Entering Your License Key

1. Choose **Unifyl ▸ Unifyl Pro…** (or click an upgrade prompt) and click **Have a license key?**
2. The `LicenseActivationSheet` ("Enter License Key") appears with a text field
3. Paste or type your license key
4. Click **Activate** (or press Return)
5. Unifyl contacts the LemonSqueezy API to validate and activate the key
6. On success, Pro features are immediately unlocked

This applies to the direct-download build; the App Store edition uses the in-app purchase instead.

### LemonSqueezy API Integration

The `LemonSqueezyClient` handles all license API communication:

**Activation** (`activate`):
1. Sends the license key and instance name (your Mac's name from `Host.current().localizedName`) to the LemonSqueezy activation endpoint
2. The API validates the key and creates an activation instance
3. Returns the tier (Pro) and the instance ID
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
| `unifyl.license.maxObservedDate` | Latest clock time seen, used to detect the system clock being set backwards |

Using the Keychain ensures:
- License data survives app reinstalls (as long as the Keychain entry persists)
- Credentials are encrypted at rest by macOS
- Other applications cannot read the license data

---

## Activation Limit

Each license key supports activation on up to **3 devices**:

- Each Mac counts as one activation (identified by a unique instance ID)
- When you reach the limit, additional activations are rejected with the error: "Already in use on 3 devices. Please deactivate an existing device first."
- Releasing an activation frees up one slot (see [Deactivation](#deactivation))

The `LemonSqueezyError.activationLimitReached` case handles this scenario with a clear error message.

---

## Deactivation

Unifyl 1.8.0 has **no in-app Deactivate button** — there is no License tab in Settings. To move Pro to a new Mac when all 3 activations are in use, contact support with your order ID (from your receipt email) and ask for the old activation to be released.

When Unifyl itself drops a license — the server rejects the key as invalid, or the offline grace period runs out — it clears the local license data from the Keychain and the app returns to the Free tier.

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

The 30-day window is measured against a clock that never runs backwards (`maxObservedDate`), so setting the system clock back does not extend it.

This ensures you can use Unifyl Pro during flights, in areas with poor connectivity, or when the LemonSqueezy server is temporarily down.

---

## Pro Status Indicators

- **Without Pro**, the toolbar shows a small **FREE** chip next to the Unifyl name, and menu items for Pro features carry an orange **PRO** tag. Both disappear once Pro is active.
- **With Pro active**, the About window is titled "Unifyl Pro", and **Unifyl ▸ Unifyl Pro…** shows "Unifyl Pro is active" instead of the purchase options.

---

## Feature Gate System

The feature gating system is implemented through two key types:

### `AppTier` Enum

```
AppTier
├── .basic  (Free)
└── .pro    (Pro - $24.99)
```

The `AppTier.current` static property resolves to the runtime tier from `LicenseManager.shared.currentTier`, which is Pro if either the LemonSqueezy license or the App Store purchase says so.

### `Feature` Enum

Every feature in Unifyl is declared in the `Feature` enum with its required tier:

**Free features** (11): `dualPane`, `basicSearch`, `ftpSftp`, `zipRead`, `bookmarks`, `commandPalette`, `inlineTerminal`, `fileHistory`, `checksum`, `filePermissions`, `gitStatus`

**Pro features** (53): Everything else, including all advanced tools and AI features.

`FeatureGateManager.isUnlocked(_:)` compares `Feature.requiredTier` with the active tier (the license tier, raised to Pro while the trial is running):
- If the active tier meets the required tier, the feature is accessible
- Otherwise `requestUpgrade(for:)` opens the upgrade sheet, headlined with the feature's name ("Multi-Rename is part of Unifyl Pro")
- In the App Store edition, a feature that edition cannot run shows an explanation ("… is not available in the Mac App Store variant") instead of a purchase prompt

### Gated Entry Points

Feature gates are enforced at every entry point into Pro features:

| Entry Point | Coverage |
|-------------|----------|
| **Menu bar** | Pro items are tagged PRO and check the tier before running |
| **Command Palette** | Pro commands show the upgrade sheet instead of executing |
| **Right-click context menu** | Pro actions (for example Add to Smart Folder) check the tier |
| **Keyboard shortcuts** | e.g. Ctrl+S (Add to Smart Folder Cart) and Ctrl+H (Clipboard History) check the tier |
| **Connect to Server** | Choosing a Pro protocol shows the upgrade sheet before you fill in the form; connecting checks again |
| **Archives** | Editing inside an existing archive — including dropping files onto an archive — checks the tier at a single choke point |

---

## Troubleshooting

### "Invalid license key."

- Double-check the key for typos (copy-paste from the email to avoid errors)
- Leading and trailing spaces are trimmed automatically
- If you purchased but did not receive a key, check your spam folder or contact support via the LemonSqueezy order page

### "Already in use on 3 devices"

- You have reached the activation limit of 3 devices
- There is no in-app Deactivate button, so contact support with your order ID to have an activation you no longer use released

### Offline validation fails

- Unifyl allows a 30-day grace period after the last successful validation
- If you have been offline for more than 30 days, connect to the internet and launch Unifyl to re-validate
- Ensure your network is not blocking connections to `api.lemonsqueezy.com`
- If behind a corporate firewall or VPN, check that HTTPS traffic to LemonSqueezy is allowed

### Pro features locked after update

- Launch the app while connected to the internet to trigger automatic validation
- If the issue persists, enter the same key again via **Unifyl ▸ Unifyl Pro… ▸ Have a license key?**
- Check that your Keychain has not been reset (e.g., after a macOS reinstall)

### License data lost after macOS reinstall

- If the Keychain was not migrated, the license data may be lost
- Simply re-enter your license key via **Unifyl ▸ Unifyl Pro… ▸ Have a license key?**
- This uses one of your 3 activation slots (contact support to release the old one if needed)
- Your license key itself is always available in your purchase confirmation email

### Refund policy

- Refund requests are handled through LemonSqueezy's refund policy
- Contact support via the order confirmation page or receipt email
