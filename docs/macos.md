# Run Rara on Apple Silicon macOS

1. Download the **macOS arm64** ZIP and its matching checksum from the [release](https://github.com/sensourav/rara-runtime/releases). Check the release notes for tested macOS versions and signing status.
2. In Terminal, run `shasum -a 256` followed by the path to the downloaded ZIP. Compare the printed hash to the one in the release checksum.
3. Extract the ZIP in Finder and open `Rara.app`.
4. Type **I am happy today** and select **Predict emotion**. Look for **Happy** and **Positive**. The app can perform this prediction offline.

If macOS blocks the app, check that the ZIP came from the release and that the checksum matches. Report the macOS version, Rara version, and exact alert in [Issues](https://github.com/sensourav/rara-runtime/issues). For other launch errors, extract a fresh copy of the complete app and try that copy.
