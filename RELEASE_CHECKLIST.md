# Release checklist (run on a real phone, release build)
1. Reminders arrive with Battery Saver on.
2. Reminders arrive after forced Doze: adb shell dumpsys deviceidle force-idle
3. Timers return after a reboot.
4. Change timezone and clock; check the countdowns.
5. Revoke notifications while running; no crash.
6. Revoke exact alarms; reminders still arrive (possibly late).
7. Largest font size: all buttons reachable.
8. English and Nepali, light and dark.
9. Widget Pause, Start and +5 match the app.
10. Data Safety form: confirm no data collected or shared, after checking the merged manifest and dependencies.
11. 16 KB pages: zipalign -c -P 16 -v 4 app-release.apk, check .so ELF alignment in APK Analyzer, and run on a 16 KB emulator.
12. API 37: on a separate branch set compileSdk and targetSdk to 37, then repeat this list.
13. Play Console: declare the specialUse foreground service (screen-off pause).
14. Turn screen-off pause on; lock for 2 and 11 minutes and check the eye timer.
15. Play Console: background location and usage access need declarations and may be rejected. Test both denied and granted.
