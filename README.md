# Inlay Thor

Press **B** to hide the keyboard. While the same search field still has focus, press **A** once to reopen it. Press A again to type the highlighted character. This unofficial build follows your Inlay **Close** and **Select** mappings.

[Download the signed APK](https://github.com/BlakeDoggo777/inlay-thor/releases/download/v1.4.1/Inlay-Thor-1.4.1.apk) · [Release and checksums](https://github.com/BlakeDoggo777/inlay-thor/releases/tag/v1.4.1)

## Install through Obtainium

In **Add app**, paste the following into **App source URL** and add the app.

    https://github.com/BlakeDoggo777/inlay-thor

Install and open **Inlay Thor**. Use the setup prompts to enable **Inlay Thor - Gamepad Keyboard** and choose it as the active keyboard. On a Thor with A on the right and B at the bottom, press the physical A when asked which button selects, then B when asked which button closes.

Android keeps the official Inlay and this build separate because they have different signing certificates. You can leave Inlay installed. To transfer your settings, open **Back up and restore** in the original app and choose **Back up settings**. In Inlay Thor, choose **Restore from backup** and pick that file. It includes learned words, so keep it private.

## Behavior and limits

The shortcut works in active text fields, including search boxes. If the app removes focus, consumes A before Android sends it to the keyboard, or you navigate elsewhere, select the field again. The change uses Android’s keyboard service and adds no permissions. Inlay Thor has no internet permission.

## Source and verification

Based on [dakingeman/inlay 1.4.0](https://github.com/dakingeman/inlay/tree/97f8fb1d470da8578d2ee52b500c00fce9d9582b) under GPLv3. Thanks to the original Inlay contributors. The release includes the [complete modified source](https://github.com/BlakeDoggo777/inlay-thor/releases/download/v1.4.1/Inlay-Thor-source.tar.gz), the patch and license. GitHub's automatically generated source archives contain only this project's workflow files and documentation.

To rebuild, unpack the modified source, install JDK 21 and Android SDK 37, then run `chmod +x gradlew` and `./gradlew :app:testDebugUnitTest --tests com.example.gridime.ReopenGateTest :app:assembleRelease`. The resulting unsigned APK needs a signing identity. The initial build workflow creates a new identity and must not be used to sign updates. Updates require the same signing key and a higher version code.

Android package ID is `io.github.blakedoggo777.inlaythor`. The signing certificate SHA-256 fingerprint is `59c7229efcf0e50713be232ce0e7269ceebe9bd0c79d9ef72c670015894e71fa`.
