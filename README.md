# A14 SentinelOS v2.0 Full

Custom rooted Android toolkit / firmware package for the Samsung Galaxy A14 4G SM-A145R.

Supported device:
- Samsung Galaxy A14 4G
- Model: SM-A145R / SM-A145R/DSN
- Firmware: A145RXXSEDZE4
- Android 15 / One UI 7
- Kernel: 6.6.92-android15-8-abA145RXXSEDZE4-4k

Do not flash this on A14 5G or other A14 variants.

Features:
- CPU_DVFS v5 Manual module
- Real big-cluster OC to 2.25GHz
- Little-cluster OC to 1.85GHz
- Sentinel Control app
- Manual CPU speed control
- Boot profiles
- Emergency OFF
- Thermal watchdog
- Privacy Center
- Backup Center
- Network Center
- Odin boot package tested
- TWRP installer
- Stock restore files included
- Optional Magisk, AdAway, and AFWall+ extras
- No forced wallpaper
- No intentional data wipe

Overclock proof:
/proc/cpufreq/sentinel_manual:
enabled=1 ll=1850000 l=2250000 unlock=3

/sys/devices/system/cpu/cpufreq/policy0:
min=1850000
max=1850000
cur=1850000

/sys/devices/system/cpu/cpufreq/policy6:
min=2250000
max=2250000
cur=2250000

CPU_DVFS v5 module SHA256:
b79816d81ed13a8f76fc776c0355a28620dddb53a25be3284300a99e7a94767f

Safety:
- 2.25GHz is the final OC target for this branch.
- Emergency off: adb shell su -c sentineldvfs off
- Disable boot profile: adb shell su -c sentinelprofile set off
- Restart watchdog: adb shell su -c sentinelwatch restart

Motto:
The only person who should control your phone is you.

Disclaimer:
Use at your own risk. This modifies boot and vendor_dlkm. Back up your device first.
