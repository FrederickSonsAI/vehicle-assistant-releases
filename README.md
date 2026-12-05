# Vehicle Assistant: pre-release builds

Vehicle Assistant is an Android app that reads what a vehicle's computer reports through a paired OBD2 adapter, explains trouble codes in plain words, and talks with the driver by voice. It is made by Frederick & Sons.

This repository holds only the test builds of the app and a small version file (`update.json`) that the app reads to find a newer build. Each release has two files: the APK and `update.json`. The newest release is the one the app offers.

- These are **pre-release builds for testers**, signed with a debug key until the app is on Google Play. They are not a store release.
- Android installs an update only over an app signed with the same key, and it always asks you to confirm.
- The signing certificate SHA-256 of every build here is:

  `F8:79:17:D3:30:AD:14:60:95:7B:83:DF:7C:48:BE:5A:4C:C5:4B:70:26:A9:89:F6:BC:E9:AF:67:7D:3C:F9:E0`

- Each release also lists the SHA-256 of its APK, and `update.json` carries it too. The app checks it before it asks Android to install anything.
- The source code is private. This repository has no source code and no secrets.

The app checks for updates at most once a day, and when you tap Check for updates in its More screen. It never checks while the vehicle is moving. Checking contacts GitHub, which can see your phone's internet address; it sends nothing about you or your vehicle.
