# Finvu Flutter App - Authentication & Session Management

## Overview

This document explains the complete authentication flow in the Finvu Flutter app, including PIN verification, Silent Network Authentication (SNA), OTP fallback, device binding, and session management.

## Authentication Flow Diagram

```mermaid
flowchart TD
    Start([App Launch]) --> Splash[Splash Screen]
    Splash --> CheckSIM[Check SIM Ejection Events]
    CheckSIM --> CheckSecret{Secret Key<br/>Exists?}
    
    CheckSecret -->|Yes| CompareTimestamp{Compare SIM<br/>Ejection Timestamp}
    CompareTimestamp -->|SIM Ejected After<br/>Secret Creation| DeleteSecret[Delete Secret,<br/>DeviceID, Timestamp]
    DeleteSecret --> LoginPage[Login Page]
    CompareTimestamp -->|No SIM Ejection<br/>or Before Secret| LoginPage
    CheckSecret -->|No| LoginPage
    
    LoginPage --> ChooseLogin{Login Type?}
    ChooseLogin -->|PIN Login| PINForm[AA Handle + PIN Form]
    ChooseLogin -->|Mobile Login| MobileForm[Mobile Number Form]
    
    %% PIN Login Flow
    PINForm --> SecurityCheck[Check Device Security<br/>- Secure Lock Enabled?<br/>- Device Compromised?]
    SecurityCheck -->|Not Secure| SecurityError[Show Security Error Dialog]
    SecurityError --> LoginPage
    SecurityCheck -->|Secure| Initialize[Initialize FinvuManager<br/>Connect to Server]
    
    Initialize -->|Connection Failed| Error[Show Error]
    Error --> LoginPage
    Initialize -->|Connected| SubmitPIN[Submit AA Handle + PIN]
    
    SubmitPIN --> CheckDeviceBinding{Device Binding<br/>Enabled?}
    
    CheckDeviceBinding -->|No| SimpleLogin[Login with<br/>AA Handle + PIN Only]
    SimpleLogin -->|Success| LoggedIn[Logged In<br/>Navigate to Main Page]
    SimpleLogin -->|Failed| LoginError[Show Login Error]
    LoginError --> PINForm
    
    CheckDeviceBinding -->|Yes| ReadStored[Read Stored Credentials<br/>- SECRET_KEY<br/>- DEVICE_ID_KEY]
    ReadStored --> GenerateTOTP{Secret<br/>Exists?}
    GenerateTOTP -->|Yes| TOTP[Generate TOTP from Secret]
    GenerateTOTP -->|No| NoTOTP[No TOTP]
    TOTP --> LoginWithDevice[Login with<br/>AA Handle + PIN + TOTP + DeviceID]
    NoTOTP --> LoginWithDevice
    
    LoginWithDevice --> CheckBindingValid{Device Binding<br/>API Enabled?}
    CheckBindingValid -->|No| LoggedIn
    CheckBindingValid -->|Yes| CheckValid{deviceBindingValid<br/>== true?}
    
    CheckValid -->|Yes| LoggedIn
    CheckValid -->|No| NeedAuth[Need Authentication<br/>Status: needAuthentication]
    
    NeedAuth --> FetchUserInfo[Fetch User Info<br/>Get Mobile Number]
    FetchUserInfo --> DeviceBindingPage[Device Binding Page]
    
    %% Device Binding Flow
    DeviceBindingPage --> StartSNA[Start SNA Headless<br/>Silent Network Auth]
    StartSNA --> SNAWait[Wait for SNA Result]
    
    SNAWait --> SNAResult{SNA Result?}
    
    SNAResult -->|ONETAP Success| SNASuccess[Received Token]
    SNASuccess --> DeviceBindingRequest[deviceBindingRequest<br/>with Token + DeviceID]
    DeviceBindingRequest --> StoreCredentials[Store Credentials<br/>- SECRET_KEY<br/>- DEVICE_ID_KEY<br/>- SECRET_TIMESTAMP_KEY]
    StoreCredentials --> LoggedIn
    
    SNAResult -->|INITIATE| InitiateSNA[SNA Initiated<br/>Delivery Channel: SMS/WhatsApp]
    InitiateSNA --> PlatformCheck{Platform?}
    PlatformCheck -->|iOS| ShowOTP[iOS: Show OTP Input]
    PlatformCheck -->|Android| StartTimer[Android: Start Timer<br/>Wait for Auto-Read]
    
    StartTimer --> AutoReadOTP{OTP Auto-Read?}
    AutoReadOTP -->|Yes| AutoSubmit[Auto-Submit OTP]
    AutoReadOTP -->|No| TimerExpired{Timer<br/>Expired?}
    TimerExpired -->|Yes| ShowOTP
    TimerExpired -->|No| AutoReadOTP
    
    ShowOTP --> UserEnterOTP[User Enters OTP]
    AutoSubmit --> VerifyOTP[Verify OTP via Headless]
    UserEnterOTP --> VerifyOTP
    
    VerifyOTP --> VerifyResult{Verification<br/>Result?}
    VerifyResult -->|Success ONETAP| SNASuccess
    VerifyResult -->|Invalid OTP| InvalidOTP[Show Invalid OTP Error]
    InvalidOTP --> ShowOTP
    VerifyResult -->|Error| BindingError[Show Device Binding Error]
    BindingError --> RetryLogin[Retry Login]
    RetryLogin --> LoginPage
    
    %% Session Management
    LoggedIn --> MainPage[Main Page]
    MainPage --> APIRequest[API Request]
    APIRequest --> SessionCheck{Session<br/>Valid?}
    
    SessionCheck -->|Valid| Success[Request Success]
    SessionCheck -->|Expired| SessionExpired[Error: logout or<br/>sessionDisconnected]
    
    SessionExpired --> ErrorUtils[ErrorUtils.hasSessionExpired]
    ErrorUtils --> ShowDialog[Show Session Expired Dialog]
    ShowDialog --> UserAck[User Clicks OK]
    UserAck --> ClearSession[Clear Session]
    ClearSession --> Splash
    
    %% Subsequent Logins
    Splash -->|Subsequent Login| PINForm
    PINForm -->|Device Binding Valid| LoggedIn
    
    style LoggedIn fill:#90EE90
    style SessionExpired fill:#FFB6C1
    style SecurityError fill:#FFB6C1
    style BindingError fill:#FFB6C1
    style LoginError fill:#FFB6C1
    style InvalidOTP fill:#FFB6C1
```

## Detailed Flow Explanation

### 1. App Launch & Splash Screen

**Location**: `lib/features/splash/splash_page.dart`, `lib/features/splash/bloc/splash_bloc.dart`

**Process**:
- App initializes Otpless SDK for SNA
- Checks for SIM card ejection events using `getEjectedSimEntries()`
- Monitors SIM ejection in real-time via `setSimEventListener()`
- If a secret exists and SIM was ejected after secret creation, deletes:
  - `SECRET_KEY`
  - `DEVICE_ID_KEY`
  - `SECRET_TIMESTAMP_KEY`
- Navigates to login page

**Edge Case - SIM Ejection**:
```dart
// If SIM ejected after secret was created, clear device binding
if (firstAbsentTransactionTime > storedAbsentTransactionTime) {
  await storage.delete(storage.SECRET_KEY);
  await storage.delete(storage.DEVICE_ID_KEY);
  await storage.delete(storage.SECRET_TIMESTAMP_KEY);
}
```

### 2. PIN Verification (First Factor)

**Location**: `lib/features/auth/login/bloc/login_bloc.dart`, `lib/features/auth/login/views/aa_handle_passcode_form.dart`

**Process**:

#### Step 2.1: Security Checks
- Verifies device has secure lock enabled (PIN/Pattern/Face ID)
- Checks if device is compromised (rooted/jailbroken)
- If security checks fail, shows error dialog with option to open settings

#### Step 2.2: Connection Initialization
- Initializes `FinvuManager` with API endpoint and certificate pins
- Connects to Finvu server
- If already connected, skips initialization

#### Step 2.3: PIN Submission
- User enters AA Handle (username) and Passcode (PIN)
- If device binding is enabled:
  - Reads stored `SECRET_KEY` and `DEVICE_ID_KEY` from secure storage
  - Generates TOTP (Time-based One-Time Password) from secret if available
  - Calls `loginWithUsernameAndPasscode(aaHandle, passcode, totp, deviceID)`
- If device binding is disabled:
  - Calls `loginWithUsernameAndPasscode(aaHandle, passcode, null, null)`

**TOTP Generation**:
```dart
// Generate TOTP from stored secret
if (secret != null) {
  totp = TOTPGenerator().generateTOTP(secret);
  // Uses SHA1, 6 digits, configurable interval
}
```

### 3. Device Binding Validation

**Location**: `lib/features/auth/login/bloc/login_bloc.dart` (lines 99-110)

**Process**:
- After PIN login, checks `loginResponse.deviceBindingValid`
- If `deviceBindingAPIEnabled` is true:
  - If `deviceBindingValid != true`:
    - Fetches user info to get mobile number
    - Emits `LoginStatus.needAuthentication`
    - Navigates to Device Binding page
  - If `deviceBindingValid == true`:
    - User is logged in (no SNA/OTP needed)
- If `deviceBindingAPIEnabled` is false:
  - User is logged in directly

**Why SNA/OTP Not Required After First Time**:
- After first successful device binding, `SECRET_KEY` and `DEVICE_ID_KEY` are stored
- On subsequent logins, TOTP is generated from stored secret
- Server validates TOTP + DeviceID combination
- If valid, `deviceBindingValid == true` and user is authenticated
- Only PIN is required, no need for SNA/OTP again

### 4. Silent Network Authentication (SNA)

**Location**: `lib/features/deviceBinding/device_binding_page.dart`

**Process**:

#### Step 4.1: SNA Initiation
- Starts headless authentication via Otpless SDK
- Passes mobile number and country code
- Attempts silent authentication using network-based methods

#### Step 4.2: SNA Result Handling

**ONETAP Success** (Best Case):
- SNA succeeds silently
- Receives token from Otpless
- Calls `deviceBindingRequest(token, deviceID, ...)`
- Server returns `secret` in response
- Stores credentials:
  ```dart
  storage.store(SECRET_KEY, resp.secret);
  storage.store(DEVICE_ID_KEY, deviceID);
  storage.store(SECRET_TIMESTAMP_KEY, DateTime.now().millisecondsSinceEpoch);
  ```
- Navigates to main page

**INITIATE** (SNA Failed, OTP Required):
- SNA cannot authenticate silently
- Receives delivery channel (SMS/WhatsApp)
- **iOS**: Immediately shows OTP input form
- **Android**: 
  - Starts timer (configurable interval from remote config)
  - Waits for OTP auto-read from SMS
  - If auto-read succeeds, auto-submits OTP
  - If timer expires, shows OTP input form

**OTP_AUTO_READ** (Android Only):
- SMS received and OTP extracted automatically
- Auto-submits OTP for verification

**VERIFY**:
- OTP verification in progress

**Error Cases**:
- Invalid OTP: Shows error, allows retry
- Network error: Shows device binding error
- Other errors: Shows error, option to retry login

### 5. OTP Fallback Flow

**Location**: `lib/features/deviceBinding/device_binding_page.dart`

**Process**:
- User manually enters 6-digit OTP
- OTP is submitted via `startHeadless()` with OTP parameter
- Otpless SDK verifies OTP
- On success, returns ONETAP token
- Device binding completes with token

**Edge Cases**:
- Invalid OTP: Shows snackbar, allows retry
- Timer expiration: Shows error, allows retry
- Network failure: Shows error, option to retry login

### 6. Session Management

**Location**: `lib/common/utils/error_utils.dart`, `lib/common/widgets/base_page.dart`

#### Session Expiration Detection

**Error Codes**:
- `FinvuErrorCode.logout` (code 9000)
- `FinvuErrorCode.sessionDisconnected` (code 8000)

**Detection**:
```dart
static bool hasSessionExpired(FinvuError? error) {
  return error?.code == FinvuErrorCode.logout ||
         error?.code == FinvuErrorCode.sessionDisconnected;
}
```

#### Session Expiration Handling

**Location**: `lib/features/home/home_page.dart`, `lib/common/widgets/base_page.dart`

**Process**:
1. API request fails with session expiration error
2. `ErrorUtils.hasSessionExpired()` returns true
3. `BasePage.handleSessionExpired()` is called
4. Shows non-dismissible dialog: "Session Expired - Please login to continue"
5. User clicks "OK"
6. Navigates to Splash Page (clears navigation stack)
7. Splash page navigates to Login Page
8. User must re-authenticate

**Re-authentication After Session Timeout**:
- User enters PIN (AA Handle + Passcode)
- If device binding is still valid (`deviceBindingValid == true`):
  - Only PIN required, logged in immediately
- If device binding is invalid:
  - Goes through SNA/OTP flow again
- If secret was deleted (e.g., SIM ejection):
  - Must complete full device binding again

#### Why Device Binding May Be Invalid After Session Timeout

**Scenarios**:
1. **Server-side invalidation**: Server may invalidate device binding for security
2. **Secret expired**: TOTP secret may have expired on server
3. **Device changed**: DeviceID mismatch
4. **SIM ejection detected**: Secret was deleted due to SIM ejection

### 7. Edge Cases & Error Handling

#### Edge Case 1: Device Binding Disabled
- If `remoteConfig.deviceBindingEnabled == false`:
  - No TOTP/DeviceID sent
  - No device binding validation
  - Simple PIN login only

#### Edge Case 2: Device Binding Enabled but API Disabled
- If `deviceBindingAPIEnabled == false`:
  - TOTP and DeviceID sent but not validated
  - Always logs in after PIN verification
  - No SNA/OTP flow

#### Edge Case 3: Secret Missing on Subsequent Login
- If secret was deleted (SIM ejection, app reinstall):
  - TOTP is null
  - DeviceID may be null
  - Server may require device binding again
  - User goes through SNA/OTP flow

#### Edge Case 4: Invalid TOTP
- If TOTP generation fails or is incorrect:
  - Server rejects login
  - May require device re-binding
  - User goes through SNA/OTP flow

#### Edge Case 5: Network Failure During SNA
- SNA fails due to network issues
- Falls back to OTP
- If OTP also fails, shows error
- User can retry

#### Edge Case 6: OTP Auto-Read Failure (Android)
- SMS received but OTP not extracted
- Timer expires
- User manually enters OTP

#### Edge Case 7: Multiple Login Attempts
- If login fails with `authLoginRetry` error:
  - Automatically retries once
  - If still fails, shows error

#### Edge Case 8: Mobile Number Not Linked
- If `authLoginVerifyMobileNumber` error:
  - Shows dialog to add mobile number
  - User verifies mobile number with OTP
  - After verification, retries login

#### Edge Case 9: Security Compromised Device
- If device is rooted/jailbroken:
  - Shows security error dialog
  - Blocks login until device is secure
  - No option to bypass

#### Edge Case 10: No Secure Lock
- If device doesn't have PIN/Pattern/Face ID:
  - Shows security error dialog
  - Option to open settings
  - Blocks login until secure lock is enabled

## Storage Keys

**Secure Storage** (`lib/common/utils/secure_storage_util.dart`):
- `SECRET_KEY`: TOTP secret for device binding
- `DEVICE_ID_KEY`: Unique device identifier (UUID)
- `SECRET_TIMESTAMP_KEY`: Timestamp when secret was created (for SIM ejection detection)

## Remote Config Flags

**Location**: `lib/common/utils/remote_config_service.dart`

- `deviceBindingEnabled`: Enable/disable device binding feature
- `deviceBindingAPIEnabled`: Enable/disable device binding API validation
- `deviceBindingOtpTimerInterval`: Timer interval for OTP auto-read (Android)
- `totpGenerationInterval`: TOTP generation interval (default: 30 seconds)

## Authentication States

**LoginStatus Enum** (`lib/features/auth/login/bloc/login_state.dart`):
- `unknown`: Initial state
- `isAuthenticatingUsernamePasscode`: PIN verification in progress
- `isSendingOtp`: OTP sending in progress
- `isAuthenticatingOtp`: OTP verification in progress
- `loggedIn`: Successfully authenticated
- `needAuthentication`: Device binding required (SNA/OTP)
- `otpSent`: OTP sent, waiting for input
- `mobileNumberVerified`: Mobile number verified
- `invalidOtp`: OTP verification failed
- `connectionEstablished`: Connected to server
- `error`: Authentication error occurred

## Security Considerations

1. **Secure Storage**: All sensitive data (secret, deviceID) stored in Flutter Secure Storage
2. **TOTP**: Time-based one-time passwords prevent replay attacks
3. **Device Binding**: Links device to user account, prevents unauthorized access
4. **SIM Ejection Detection**: Clears credentials if SIM is removed (potential device theft)
5. **Security Checks**: Validates device security before allowing login
6. **Certificate Pinning**: SSL pinning for secure API communication
7. **Session Timeout**: Automatic logout on session expiration

## Summary

1. **First Time Authentication**:
   - PIN verification → Device binding check → SNA attempt → OTP fallback if needed → Store credentials → Logged in

2. **Subsequent Authentications**:
   - PIN verification → Generate TOTP from stored secret → Validate with server → If valid, logged in (no SNA/OTP)

3. **Session Timeout**:
   - Detect expiration → Show dialog → Navigate to login → Re-authenticate (may need SNA/OTP if device binding invalid)

4. **Device Binding Not Required After First Time**:
   - Stored SECRET_KEY + DEVICE_ID_KEY allow TOTP generation
   - Server validates TOTP + DeviceID combination
   - If valid, `deviceBindingValid == true`, no SNA/OTP needed
