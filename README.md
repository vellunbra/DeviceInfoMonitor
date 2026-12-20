Device Info Monitor — BY VELLUNBRA

A passive Android device identification monitor for LSPosed.

Device Info Monitor is an Android diagnostic module designed to help users understand which device identification information is available to an application and which selected Java API calls are observed at runtime.

Features

- Android ID monitoring.
- Android SystemProperties monitoring.
- Device identification through Android Build fields.
- Telephony identifier API monitoring.
- Build serial API monitoring.
- Runtime event history with timestamps.
- Compact floating diagnostic panel.
- LSPosed application scope support.

Monitored information

Device properties

- "Build.MODEL"
- "Build.MANUFACTURER"
- "Build.BRAND"
- "Build.DEVICE"
- "Build.FINGERPRINT"
- "Build.SUPPORTED_ABIS"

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

Requirements

- Android device.
- LSPosed framework.
- Device Info Monitor APK.

Installation

1. Install the APK.
2. Enable Device Info Monitor in LSPosed.
3. Add the target application to the module scope.
4. Force-stop the target application.
5. Open the application again.
6. The diagnostic panel should appear.

Important limitations

Device Info Monitor is a passive diagnostic tool.

It only observes selected Java API calls instrumented by the module. It does not guarantee detection of every device information access.

Native JNI/C++ calls, direct file access and APIs not covered by the hooks may not be detected.

Information displayed as available in the application process does not necessarily mean that the application queried it.

An observed API call does not prove that the returned information was used by the application.

Privacy

Device identifiers may be sensitive information. Do not share diagnostic logs containing personal device identifiers publicly.

Project information

- Project: Device Info Monitor
- Version: 2.0
- Author: VELLUNBRA
- Platform: Android
- Framework: LSPosed
- Category: Android Diagnostics / Device Identification

Português

O Device Info Monitor é um módulo de diagnóstico passivo para Android e LSPosed.

Ele permite visualizar informações de identificação do dispositivo disponíveis no processo de um aplicativo e registrar chamadas Java selecionadas relacionadas a identificadores do dispositivo.

O objetivo é facilitar testes, diagnósticos e análises de privacidade no Android.

---

BY VELUNBRA
