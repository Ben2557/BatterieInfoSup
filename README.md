# 🔋 Battery Info Enhanced

**BatterieInfoSup** is a module that enables additional battery information in:

```
Settings > About phone > Battery information
```

---

## ⚠️ Compatibility

This module is **strictly based on**:

- **Android 13 (Tiramisu)**
- **One UI 5.1**
- Firmware: `S916BXXS3AWIF`

> ⚡ **Important:**  
> Do **NOT** install this module on other Android or One UI versions.  
> It may not work or could cause unexpected issues.

---

## ✨ Features

- Displays advanced battery information in system settings
- Enables hidden Samsung battery health (BSOH) settings

---

## 🛠️ Manual Installation (Advanced Users)

If you want to apply this tweak manually:

1. Copy the file:
   ```
   /system/etc/floating_feature.xml
   ```

2. Edit it and **add the following line at the very end**:

```xml
<SEC_FLOATING_FEATURE_BATTERY_SUPPORT_BSOH_SETTINGS>TRUE</SEC_FLOATING_FEATURE_BATTERY_SUPPORT_BSOH_SETTINGS>
```

3. Save the file and reboot your device

> ⚠️ Root access is required.

---

## 📦 Release

### v1.0
- Initial release

---

## ⚠️ Disclaimer

This module modifies system behavior.  
Use it at your own risk.  
I am not responsible for any damage or issues caused to your device.

---

## 🙌 Credits

- Based on Samsung One UI system features
- Tested on Galaxy S23+ firmware
- Credits goes to UN1CA for finding this.
