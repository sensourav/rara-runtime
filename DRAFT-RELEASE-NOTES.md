# Rara Runtime v0.1 Preview

> **Release status:** Published pre-release. This is an experimental preview build and is not a production release.

Rara is an experimental text emotion classifier. The desktop app lets you enter a sentence and see a predicted fine-grained emotion alongside its broader emotion group. Prediction runs locally on your computer, so the app can be used offline after download. No Python installation, GitHub account, or access to the development repository is required to run the packaged app.

## What's included

- **A simple desktop interface** with a sentence editor, a **Predict emotion** button, and a result panel showing the predicted emotion and broader group.
- **Standalone offline inference.** The model assets and the runtime needed for prediction are bundled with the application.
- **Two desktop packages:** Windows 64-bit (x64) and Apple Silicon macOS (arm64).
- **SHA-256 checksum files** alongside both ZIP downloads so you can verify each archive before extracting it.

The current experimental model predicts 24 fine-grained emotion labels organised into three broader groups: **Positive**, **Negative**, and **Neutral**. The reference example, `I am happy today`, is expected to produce **Happy** in the **Positive** group.

## Downloads

Download the ZIP for your platform from the assets attached to this release. Each archive has a matching `.sha256` file.

| Platform | Application archive | Checksum file |
| --- | --- | --- |
| Windows 64-bit (x64) | `Rara-windows-x64.zip` | `Rara-windows-x64.zip.sha256` |
| Apple Silicon macOS (arm64) | `Rara-macos-arm64.zip` | `Rara-macos-arm64.zip.sha256` |

## Verify and run

Verify the ZIP before extracting it. Compare the SHA-256 value printed by your operating system with the value in the matching checksum file attached to this release.

**Windows (PowerShell)**

```powershell
Get-FileHash -Algorithm SHA256 .\Rara-windows-x64.zip
```

Extract the complete ZIP, open the extracted `Rara` folder, and double-click `Rara.exe`. Keep the executable and its accompanying files together in that folder.

**Apple Silicon macOS (Terminal)**

```bash
shasum -a 256 Rara-macos-arm64.zip
```

Extract the ZIP in Finder and open `Rara.app`.

The first macOS launch may be blocked by Gatekeeper because this preview is distributed **without Apple notarization**. Only use the macOS security override after confirming that the ZIP came from the official Rara Runtime release and its SHA-256 checksum matches. Close the warning, open **System Settings → Privacy & Security**, select **Open Anyway** for Rara, and confirm the prompt. See the [macOS launch guide](https://github.com/sensourav/rara-runtime/blob/main/docs/macos.md) for the detailed steps.

For Windows troubleshooting, see the [Windows launch guide](https://github.com/sensourav/rara-runtime/blob/main/docs/windows.md).

## Privacy and local processing

Rara performs prediction locally and works offline. Text entered into the app is held in the app's memory while it is running; this preview does not send the entered text to a hosted prediction service.

The application includes the inference runtime and the model assets required for offline prediction. The training source, raw training dataset, experiment materials, and private build workflow are not part of this desktop release.

## Known limitations

- **Experimental model:** Rara is a work in progress, not a production-grade emotion or sentiment system. Its predictions reflect patterns learned from a small experimental dataset of 480 examples across 24 labels; they should not be treated as reliable real-world assessments of a person's emotional state.
- **Input sensitivity:** Short, ambiguous, or unfamiliar text can produce unexpected labels. If none of the words in a sentence are recognised by the model vocabulary, the app asks you to try simpler words.
- **Platform validation:** Both packaged applications passed the automated prediction self-test in the build workflow. This verifies that the bundled model can be loaded and can produce the reference prediction; it is not a substitute for interactive launch testing on every supported Windows or macOS version and device.
- **macOS signing:** The macOS preview is not notarized. Gatekeeper may therefore display a warning on first launch.
- **Platform coverage:** These downloads target Windows x64 and Apple Silicon macOS arm64. Other architectures and operating systems are not supported by this preview. Tested OS-version details and Windows signing status should be confirmed in the release documentation before publication.

## Terms

The proprietary portions of this preview are provided for **personal evaluation**. Commercial use and redistribution of proprietary portions are not granted. Bundled third-party components remain subject to their respective licences. Read the [Rara desktop preview terms](https://github.com/sensourav/rara-runtime/blob/main/DEMO-TERMS.md) before using the application.

## Next milestone

The next hardware milestone is offline inference on a physical **ESP32-S3** board. The goal is to compare its prediction with the desktop reference and measure RAM use, flash use, and inference latency. This is future work and is not included in v0.1.