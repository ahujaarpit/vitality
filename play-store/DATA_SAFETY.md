# Data Safety form: Vitality (draft for Console entry)

Basis: the Android app wraps the on-device web edition. Food logs, weight logs and profile data are stored on the device (local storage). Meal photos are processed to identify dishes; in the Android on-device edition, analysis runs against the built-in dish database on the device.

Declare in Play Console (verify against the final build before submitting):

- **Data collected:** Photos (app functionality, only when the user scans a meal); Health info: nutrition and weight entries the user logs (app functionality); App activity: none for analytics.
- **Data shared with third parties:** None sold. No advertising SDKs. No analytics SDKs.
- **Security:** Data encrypted in transit where any network call occurs; on-device data stays on device; users can delete all data from inside the app (clear data in settings) and by uninstalling.
- **Account:** No account required for the Android on-device edition.

IMPORTANT: if a future build sends meal photos to a cloud AI service for recognition, this form must be updated BEFORE that build is submitted (photos leave the device = data collected and transferred; the service, purpose and retention must be declared, and the privacy policy updated to match).
