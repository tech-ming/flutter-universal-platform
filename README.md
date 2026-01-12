# Universal Platform - A Web-safe Platform class
[![pub package](https://img.shields.io/pub/v/universal_platform.svg)](https://pub.dev/packages/universal_platform)

Currently, if you include the _dart.io.Platform_ anywhere in your code, your app will throw the following error on Web:
```
Unsupported operation: Platform._operatingSystem
```

Additionally, when using HarmonyOS customized Flutter, calling non-existent platform getters will throw:
```
NoSuchMethodError: No static getter 'isOhos' declared in class 'null'
```

With this plugin you can perform platform detection on all platforms, including Web and HarmonyOS, without errors.

## 🔨 Installation
```yaml
dependencies:
  universal_platform: ^1.0.0+1
```

### ⚙ Import

Remove any usages of _dart.io.Platform_, and replace with this:
```dart
import 'package:universal_platform/universal_platform.dart';
```

## 🕹️ Usage

This acts as a drop-in replacement for dart.io.Platform, with a different name for improved clarity.

```dart
//This will explode on Web
bool isIos = Platform.isIOS;

//This will not :)
bool isIos = UniversalPlatform.isIOS;
bool isWeb = UniversalPlatform.isWeb;

// HarmonyOS (Ohos) support - safe detection without NoSuchMethodError
bool isOhos = UniversalPlatform.isOhos;

// Mobile detection includes iOS, Android and HarmonyOS
bool isMobile = UniversalPlatform.isMobile;
```

## 📱 Supported Platforms

- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux
- ✅ iOS
- ✅ Android
- ✅ Fuchsia
- ✅ **HarmonyOS (Ohos)** - Safe detection using `Platform.operatingSystem` to avoid NoSuchMethodError


## 🐞 Bugs/Requests

If you encounter any problems feel open an issue. If you feel the library is missing a feature, please raise a ticket on Github and we'll look into it. Pull request are also welcome.

## 📃 License

MIT License
