# Rara Runtime

Rara is an experimental, work-in-progress text emotion classifier. Type a sentence into the desktop app to see its predicted emotion and broader emotion group. Rara processes text locally and works offline. The preview keeps entered text in memory during use.

![Rara on macOS showing a predicted emotion and emotion group](assets/rara-macos-preview.png)

## Desktop preview

Check the [Releases page](https://github.com/sensourav/rara-runtime/releases) for published downloads. The preview is in preparation.

| Platform | Setup |
| --- | --- |
| Apple Silicon macOS (arm64) | [macOS launch guide](docs/macos.md) |
| 64-bit Windows (x64) | [Windows launch guide](docs/windows.md) |

The app bundles its runtime. Start with “I am happy today” and select **Predict emotion**. The reference model predicts **Happy** in the **Positive** group. Results reflect patterns learned by an experimental model. Short or ambiguous text can produce unexpected labels.

## Development

This repository hosts the desktop demo and its documentation. Development and training take place in the private [Rara repository](https://github.com/sensourav/Rara).

The next hardware milestone is offline inference on ESP32-S3. Conversational features and small language models are longer-term areas of exploration.

The desktop preview is available under the [Rara demo terms](DEMO-TERMS.md). Bundled third-party components have their own terms.
