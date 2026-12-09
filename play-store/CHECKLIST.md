# Play Store checklist: Vitality

## Built by Muse (done or in progress)
- [x] App v1 (hosted edition) live, scan-first upgrade applied
- [ ] Static on-device edition built for wrapping (in progress)
- [ ] Android build workflow in this repo, green (APK + unsigned AAB artifacts)
- [x] Listing copy (LISTING.md)
- [x] Data Safety draft (DATA_SAFETY.md)
- [x] Privacy policy (PRIVACY_POLICY.md)
- [ ] Privacy policy hosted at a public URL (GitHub Pages, after the repo settles)
- [ ] App icon 512x512 PNG and feature graphic 1024x500
- [ ] Screenshots from a real device (after the APK is installed)

## Owner-only (Google requires the account holder personally)
- [ ] Play Console developer registration and $25 payment (one account covers both apps)
- [ ] Government ID verification
- [ ] Upload signing key created and kept by the owner; secrets added to GitHub
- [ ] Closed testing: 12+ testers opted in for 14 continuous days (personal accounts created after 13 Nov 2023), then production access application
- [ ] Final review of listing and declarations, and the Submit click

## Standing rules
- Nothing is submitted and no money is spent without the owner.
- Target API 36 (Android 16), signed AAB, Play App Signing.
- The wrapped app must request CAMERA only; the manifest audit in the workflow fails the build if audio, storage, media or location permissions appear.
