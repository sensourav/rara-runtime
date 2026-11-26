# Run Rara on Windows x64

1. Download the **Windows x64** ZIP and its matching checksum from the [release](https://github.com/sensourav/rara-runtime/releases). Check the release notes for tested Windows versions and signing status.
2. In PowerShell, run `Get-FileHash -Algorithm SHA256` followed by the path to the downloaded ZIP. Compare the printed hash to the one in the release checksum.
3. Right-click the ZIP, choose **Extract All**, and open the extracted Rara folder. Double-click `Rara.exe` in that folder. Keep the executable and accompanying files together.
4. Type **I am happy today** and select **Predict emotion**. Look for **Happy** and **Positive**. The app can perform this prediction offline.

If Windows blocks the app or it fails to launch, verify the download and report the Windows version, Rara version, and exact error in [Issues](https://github.com/sensourav/rara-runtime/issues). The Windows package passed its automated packaged prediction test. A hands-on Windows launch test has been deferred for this preview.
