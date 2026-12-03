# Personal CleanYourTV build

This repository builds the original [CleanYourTV](https://github.com/Gathin23/cleanyourtv) launcher on GitHub, avoiding a local Android development-tool installation.

The source is pinned to commit `b3ba652f81ef752d45ac93a950dd9256a09b3ada` and is not modified. The build keeps the default four-column layout, runs the launcher's unit tests, and verifies the APK signature. The workflow publishes the APK, its SHA-256 checksum, source information, and upstream license under **Releases**.

Download **CleanYourTV.apk** from the latest successful release. This is a personal build, not an official upstream release. It requires Android 8.0 or later. Installing it does not automatically disable apps or change the default launcher. Verify that it works before switching Home, and retain a working replacement or stock launcher for recovery.

The generated debug signing key is not retained between runs, so later builds may not install as an in-place update. Do not uninstall an active launcher to update it without first selecting and verifying another working Home app.

To build again, open **Actions → Build CleanYourTV launcher → Run workflow**. Only public upstream source is used; no TV settings or personal device data are included.
