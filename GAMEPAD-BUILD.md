# HDMI gamepad fork build

Based on Extend v0.0.27. The signed release uses application ID `io.github.jqssun.displayextend.gamepadtest`, versionCode 27001; debug builds have an additional .debug suffix. This deliberately keeps the official APK intact. The upstream signing private key is not available.

## Stable signing

Configure repository Actions secrets once, using a securely backed-up, user-owned long-term keystore:
- GAMEPAD_STORE: base64 of the JKS keystore.
- GAMEPAD_LOCAL: base64 of local.properties with storeFile=../upload.jks, storePassword, keyAlias, keyPassword.

Keep the same keystore, alias and application ID for future builds; increase versionCode for each release. Never commit signing files or passwords. The workflow cleans temporary signing files and verifies APK signatures and package identity; the artifact includes the certificate fingerprint and APK SHA256. Both secrets are required for signed builds. If neither is configured, CI generates an explicitly unsigned compile-only artifact. A single missing secret fails the build.

See the Actions tab for build status and artifacts. The first signed APK must be installed separately and granted Shizuku/accessibility permissions explicitly; avoid concurrent input routing by the original and fork services. No automatic deployment or reboot.

The auto-router remains experimental pending real controller binding readback, association ownership cleanup, service lifecycle and input focus verification.
