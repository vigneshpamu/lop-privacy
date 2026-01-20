# Privacy Policy for LOP Mobile ERP

**Last Updated**: January 20, 2026

## Introduction

LOP Mobile ERP ("we", "our", or "the app") is a mobile application that provides access to your Frappe ERP system. We are committed to protecting your privacy and ensuring the security of your data.

This Privacy Policy explains how we collect, use, store, and protect your information when you use our mobile application.

## Information We Collect

### 1. Authentication Information
- **Server URL**: The URL of your Frappe ERP server
- **Login Credentials**: Username and password (stored encrypted)
- **Authentication Tokens**: Access and refresh tokens for session management
- **User Profile**: Name, email, role, and other profile information from your ERP system

### 2. Business Data
- **Documents**: Business documents you create, view, or edit through the app
- **ERP Records**: Customer data, inventory items, invoices, and other business records
- **Form Data**: Draft documents and form data saved locally before submission

### 3. Device Information
- **Camera Access**: Used only for barcode scanning functionality (optional feature)
- **Network Status**: To detect connectivity for sync operations

## How We Use Your Information

We use the collected information solely for the following purposes:

1. **Authentication**: To securely log you into your Frappe ERP system
2. **Data Synchronization**: To sync business data between your device and ERP server
3. **Offline Functionality**: To provide draft saving and offline access to documents
4. **App Functionality**: To enable core ERP features like document management, inventory, and reporting

## Data Storage and Security

### Local Storage
- **Encryption**: All sensitive data (passwords, tokens) is encrypted using Flutter Secure Storage with platform-specific encryption:
  - Android: EncryptedSharedPreferences and Android Keystore
  - iOS: Keychain with hardware-backed encryption
- **Location**: Data is stored only on your device
- **Duration**: Authentication data persists until you log out or delete the app

### Data Transmission
- **HTTPS Only**: All communication with your ERP server uses HTTPS encryption
- **No Third-Party Servers**: Your data is transmitted only between your device and your Frappe ERP server
- **Token-Based Authentication**: Industry-standard OAuth2 token authentication

## Data Sharing

**We do NOT share your data with any third parties.**

Your data is transmitted only to:
- **Your Frappe ERP Server**: The server URL you provide during login
- This is a direct connection between your device and your own ERP system

We do not:
- Sell or rent your data to third parties
- Use analytics or tracking services
- Collect usage statistics
- Share data with advertising networks
- Store your data on our servers (we have no servers)

## Third-Party Services

The app does not use any third-party services except:
- **Your Frappe ERP Backend**: The ERP system you connect to (which you control)

The app does NOT use:
- Analytics services (Google Analytics, Firebase Analytics, etc.)
- Crash reporting services
- Advertising networks
- Cloud storage services

## Your Rights and Choices

You have the following rights regarding your data:

### 1. Access and Control
- **View Data**: Access all your data through the app interface
- **Modify Data**: Edit or update your information via the app
- **Export Data**: Export documents and records using app export features

### 2. Delete Data
- **Logout**: Removes authentication tokens from device
- **Uninstall App**: Deletes all locally stored data
- **Account Deletion**: Contact your ERP system administrator to delete server-side data

### 3. Permissions Management
- **Camera**: Can be disabled in device settings; only affects barcode scanning
- **Network**: Can be disabled in device settings; app will work in offline mode for cached data

## Data Retention

- **Local Device**: Data remains on your device until you logout, clear app data, or uninstall
- **Server-Side**: Data retention is controlled by your Frappe ERP server administrator
- **Authentication Tokens**: Expire automatically based on server configuration (typically 24-48 hours)

## Children's Privacy

This app is designed for business use and is not intended for children under 13. We do not knowingly collect information from children.

## Security Measures

We implement the following security measures:

1. **Encryption**: All sensitive data encrypted at rest and in transit
2. **HTTPS-Only**: No unencrypted network communication
3. **Token Management**: Automatic token refresh and expiration
4. **No Logging**: Credentials and sensitive data are never logged
5. **Platform Security**: Leverages Android Keystore and iOS Keychain hardware security

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated "Last Updated" date.

**Significant changes will be notified through:**
- App update release notes
- In-app notification
- Email notification (if email is available in your profile)

## Compliance

This app and privacy policy comply with:
- **GDPR** (General Data Protection Regulation)
- **Google Play Store** data safety requirements
- **Industry Standards** for data encryption and security

## Data Breach Protocol

In the unlikely event of a data breach:
1. We will investigate immediately
2. Affected users will be notified within 72 hours
3. We will provide guidance on protective actions
4. We will implement measures to prevent recurrence

**Note**: Since data is stored locally on your device and transmitted only to your ERP server, breach risk is minimal and limited to device compromise.

## Your Responsibilities

To maintain security:
- **Strong Passwords**: Use strong, unique passwords
- **Device Security**: Enable device lock screen and encryption
- **App Updates**: Keep the app updated to latest version
- **Server Security**: Ensure your ERP server uses HTTPS and proper certificates
- **Secure Networks**: Avoid using app on public/untrusted WiFi for sensitive operations

## Contact Us

For questions, concerns, or requests regarding this Privacy Policy or your data:

**Email**: support@mugen.ae
**Website**: https://mugen.ae
**Response Time**: Within 48 business hours

### Data Deletion Requests
To request deletion of your data:
1. Contact us at support@mugen.ae with subject "Data Deletion Request"
2. We will guide you through the process
3. App data can be deleted immediately by uninstalling the app
4. Server-side data deletion requires coordination with your ERP administrator

### Data Access Requests
To request a copy of your data:
1. Use the app's built-in export features
2. Or contact your ERP system administrator
3. Or contact us at support@mugen.ae for assistance

## Technical Details

### Data Encryption Specifications
- **Android**: AES-256 encryption via EncryptedSharedPreferences
- **iOS**: AES-256 encryption via Keychain with Secure Enclave
- **Network**: TLS 1.2 or higher for HTTPS connections

### Permissions Used
The app requests the following permissions:
- **INTERNET**: Required for ERP server communication
- **ACCESS_NETWORK_STATE**: To detect online/offline status
- **CAMERA**: Optional, only for barcode scanning feature

### No Background Data Collection
The app does NOT:
- Run background services
- Collect location data
- Access contacts or media
- Track app usage
- Monitor other apps

## International Data Transfers

Your data is transferred between:
- Your mobile device
- Your Frappe ERP server (location determined by your server setup)

**We do not transfer data internationally** unless your ERP server is hosted in a different country.

## Legal Basis for Processing (GDPR)

We process your data based on:
1. **Contract Performance**: To provide the app services you've requested
2. **Legitimate Interest**: To improve app functionality and security
3. **Consent**: For optional features like barcode scanning

## Effective Date

This Privacy Policy is effective as of January 20, 2026.

---

## Summary (TL;DR)

- ✅ Your data stays on your device (encrypted) and your ERP server
- ✅ We use HTTPS encryption for all communication
- ✅ We don't share, sell, or analyze your data
- ✅ No third-party tracking or analytics
- ✅ You can delete all data by uninstalling the app
- ✅ We comply with GDPR and Google Play policies
- ✅ Contact us anytime at support@mugen.ae

---

**Acknowledgment**: By using LOP Mobile ERP, you acknowledge that you have read and understood this Privacy Policy.

**Version**: 1.0
**Last Reviewed**: January 20, 2026
