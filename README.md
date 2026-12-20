Device Info Monitor — BY VELLUNBRA

Android Device Spoof Tester · Per-App Spoof Checker · Device Identifier Monitor · LSPosed

Device Info Monitor is a passive Android diagnostic module for LSPosed that helps users inspect and test device identification information exposed to individual applications.

It can be used as an Android device spoof checker to help verify whether selected spoofed device identifiers are reflected in the target application's process and to observe selected Java API calls at runtime.

Main Features

- Per-app device spoof testing: inspect device identification information from a specific application's process.
- Android ID monitoring: observe selected Android ID API calls.
- SystemProperties monitoring: inspect selected Android system properties.
- Build information monitoring: view device model, manufacturer, brand, device name and fingerprint.
- Telephony identifier monitoring: observe selected TelephonyManager API calls.
- Serial number monitoring: observe Build serial API calls.
- Runtime event history: view observed calls and timestamps.
- Compact floating panel: diagnostic information displayed over the target application.
- LSPosed scope support: choose which applications are monitored.

What Can Be Checked?

Device identification information

- "Build.MODEL"
- "Build.MANUFACTURER"
- "Build.BRAND"
- "Build.DEVICE"
- "Build.FINGERPRINT"
- "Build.SUPPORTED_ABIS"
- Selected Android system properties
- Android ID
- Selected telephony identifiers
- Device serial number

Observed Java API calls

- "Settings.Secure.getString"
- "Settings.Secure.getStringForUser"
- "SystemProperties.get"
- "SystemProperties.getInt"
- "SystemProperties.getLong"
- "SystemProperties.getBoolean"
- "TelephonyManager.getImei"
- "TelephonyManager.getDeviceId"
- "TelephonyManager.getMeid"
- "TelephonyManager.getSimSerialNumber"
- "TelephonyManager.getSubscriberId"
- "TelephonyManager.getLine1Number"
- "Build.getSerial"

How It Helps With Spoof Testing

Device Info Monitor helps investigate questions such as:

- Does the target application see the expected device model?
- Are selected Build properties showing the spoofed values?
- What Android ID is available to the target process?
- Which monitored Java APIs are being called?
- Are selected device identifiers being returned with unexpected values?

The module does not modify or spoof device identifiers. It is designed for passive inspection and per-application diagnostics.

Installation

1. Install the Device Info Monitor APK.
2. Enable the module in LSPosed.
3. Add the target application to the module scope.
4. Force-stop the target application.
5. Open the target application again.
6. Inspect the floating diagnostic panel.

Requirements

- Android device
- LSPosed framework
- Device Info Monitor APK

Important Limitations

Device Info Monitor is a diagnostic tool, not a universal spoof detection or verification system.

It observes only selected Java API calls covered by its hooks. Native JNI/C++ calls, direct file access and unsupported APIs may not appear.

Values displayed as available in the target process do not necessarily mean the application queried them. An observed API call also does not prove that the application used the returned value.

Therefore, the module can help evaluate spoofing behavior, but cannot guarantee that every identifier has been successfully spoofed or that an application sees no other identifying information.

Privacy

Device identifiers can contain sensitive information. Avoid publishing diagnostic logs containing personal identifiers.

Project Information

- Project: Device Info Monitor
- Version: 2.0
- Author: VELLUNBRA
- Platform: Android
- Framework: LSPosed
- Category: Android Diagnostics / Device Spoof Testing / Privacy

Search Keywords

Android Spoof Tester, Android Spoof Checker, Device Spoof Test, Per-App Spoof Checker, Device Identifier Checker, Android Device ID Monitor, LSPosed Module, Android Build Properties, Android ID Checker, Device Fingerprint Checker, Android Privacy Diagnostics.

---

BY VELLUNBRA
