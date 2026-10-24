# Getting started

This guide covers the v0.2.0 developer preview. It is written for Apple Silicon Macs running macOS 13 or later.

## Before you install

- The release package is unsigned and not notarized. macOS Gatekeeper may block it; review this limitation before installing. If you are unsure whether to trust the package, wait for a signed and notarized release.
- An internet connection is needed on first launch to bootstrap Python and the vllm-mlx runtime.
- Model weights are separate downloads and are not bundled with the app.

Download the installer from the [v0.2.0 GitHub release](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/releases/tag/v0.2.0). See the [release notes](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/blob/main/RELEASE_NOTES_v0.2.0.md) for the current limitations.

## First launch

1. Install the package and open Token Workshed from Applications.
2. Keep the Mac online while the app prepares its Python and vllm-mlx runtime. The initial setup is separate from downloading a model.
3. If you use authenticated Hugging Face search or downloads, follow the account-binding prompt. The app stores its desktop state locally.
4. Use the model manager to find and download a model, then select it as the active model. Model size and memory needs vary; check the model publisher's requirements for your machine.
5. Open Chat and send a short prompt to confirm that the selected model starts and responds.

## Try the demonstrated Workshed flow

The v0.2.0 end-to-end example used ibm-granite/granite-4.0-h-350m:

1. In Workshed, configure a 4-bit quantization work order for the model.
2. Review the resolved preflight plan, then run the work order.
3. Register the resulting artifact in the local model library.
4. Select the registered model in the model manager and start a chat.

This path was exercised for that small model and setup. Other models, step combinations, training, distillation, and evaluation paths are not implied to be verified.

## If setup does not complete

Check that the Mac is online and that the selected model is available to your account. When sharing a failure report, include the macOS version, Apple Silicon chip, model ID, and exact error text. Remove access tokens, private prompts, personal data, and unrelated local paths from logs or screenshots.

For security concerns, follow the private reporting instructions in the [security policy](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/blob/main/SECURITY.md).