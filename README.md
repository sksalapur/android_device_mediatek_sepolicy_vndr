# MediaTek Vendor SELinux Policy (`android_device_mediatek_sepolicy_vndr`) — VoltageOS 17 (`camellia`)

Forked from [LineageOS/android_device_mediatek_sepolicy_vndr](https://github.com/LineageOS/android_device_mediatek_sepolicy_vndr) (`lineage-24.0`) for **VoltageOS 17** (`voltage-17`) on Xiaomi `camellia`.

## Changes on `voltage-17`

- `721918e` — `sepolicy: switch libperfmgr sepolicy path from lineage to voltage` (`SEPolicy.mk` updated so MediaTek vendor policy resolves VoltageOS's `hardware/voltage/interfaces/power-libperfmgr` rules cleanly).

## Credits

- **[LineageOS](https://github.com/LineageOS)** — Base MediaTek vendor SELinux policies (`device/mediatek/sepolicy_vndr`).
- **[VoltageOS](https://github.com/VoltageOS)** — Power HAL (`power-libperfmgr`) interface packaging.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 `SEPolicy.mk` adaptation (`voltage-17`).
