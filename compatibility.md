# Compatibility — OnePlus Open (`SM8550` / `kalama`)

## Supported Device

- **Device:** OnePlus Open
- **Hardware Models:** `CPH2551`
- **SoC:** Qualcomm Snapdragon 8 Gen 2 (`SM8550` / `kalama`)
- **Kernel KMI:** `android13-5.15`
- **Supported ROMs:** Stock ColorOS 17 (`5.15.197`) and 16 (`5.15.180`)

> **Important:**
> - Always back up your stock `boot.img` / `init_boot.img` before flashing.
> - Match the kernel sublevel in the ZIP filename to your installed firmware (`uname -r`). Never flash a lower kernel sublevel than your running OS.

## Kernel Version Matrix

> **Note:** OnePlus has discontinued OxygenOS. From version 17 onward the stock firmware is **ColorOS 17**, and all builds here target ColorOS 17 going forward.

| Build target | ROM | Kernel Version | Kernel Source Base |
|---|---|---|---|
| `OPEN-COS17-5.15.197` | ColorOS 17 | `android13-5.15.197` | `Enawba/android_kernel_common_oneplus_sm8550` (`oneplus/sm8550_c_17.0.0_oneplus_open`) |
| `OPEN-COS16-5.15.180` | ColorOS / OxygenOS 16 | `android13-5.15.180` | `OnePlusOSS/android_kernel_common_oneplus_sm8550` (`oneplus/sm8550_b_16.0.0_oneplus_open`) |
