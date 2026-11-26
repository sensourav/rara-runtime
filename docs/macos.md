# Run Rara on Apple Silicon macOS

1. Download the **macOS arm64** ZIP and its matching checksum from the [release](https://github.com/sensourav/rara-runtime/releases). Check the release notes for tested macOS versions. This preview is distributed without Apple notarization.
2. In Terminal, run `shasum -a 256` followed by the path to the downloaded ZIP. Compare the printed hash to the one in the release checksum.
3. Extract the ZIP in Finder and open `Rara.app`.
4. Type **I am happy today** and select **Predict emotion**. Look for **Happy** and **Positive**. The app can perform this prediction offline.

## If Gatekeeper blocks Rara

On first launch, macOS may show **“Rara” Not Opened** and say it couldn’t verify the app. Use the following steps only for a download from the official Rara Runtime Releases page whose SHA-256 matches the release checksum.

1. Close the alert.
2. Open **System Settings → Privacy & Security** and scroll to **Security**.
3. Select **Open Anyway** next to the Rara message, then confirm when prompted. Try opening the app first if the button is missing.

This creates an exception for the app. [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445)

If you encounter a different alert or the app fails to launch, report your macOS version, Rara version, and the exact message in [Issues](https://github.com/sensourav/rara-runtime/issues).
