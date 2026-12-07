# Ali Market Android app

This branch adds a separate Capacitor Android build setup. It does not change the live GitHub Pages website.

## App identity

- App name: Ali Market
- Android application ID: in.alimarket.app
- Web content: copied from the existing website files into app-web during the build

## Test build

1. Open the GitHub Actions tab.
2. Select **Build Ali Market Android APK**.
3. Select **Run workflow** on the android-app-setup branch.
4. When the workflow finishes, download the `ali-market-debug-apk` artifact.
5. Install and test the APK on an Android phone.

The debug APK is only for testing. It is not the signed Android App Bundle required for a Play Store release.

## Before Play Store release

- Test customer sign-in, product browsing, cart, checkout, order history, admin flows, and location permission on real devices.
- Prepare a privacy policy that accurately describes Supabase authentication, customer/order data, and location use.
- Create and securely store an Android upload key. Never commit the keystore or passwords to this repository.
- Configure release signing and build a signed AAB.
- Complete the Play Console app listing, data-safety form, content rating, screenshots, and any required testing/review steps.
- Confirm the developer account's age and identity requirements with an eligible adult account holder if needed.

## Notes

The first workflow produces a debug APK for functional testing only. It does not publish anything to Google Play.
