# Token Workshed

A native macOS workbench for local MLX models on Apple Silicon. Workshed brings model setup, a guided quantization workflow, model-library management, and chat into one desktop app.

## Current release: v0.2.0 developer preview

- **Platform:** macOS 13 or later on Apple Silicon (arm64).
- **Installer:** the package is currently unsigned and not notarized, so Gatekeeper may block it.
- **First launch:** an internet connection is required to bootstrap Python and the vllm-mlx runtime.
- **Models:** model weights are downloaded separately and are not included in the installer.

See [Getting started](Getting-started) for the install and first-run outline, and the [v0.2.0 release notes](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/blob/main/RELEASE_NOTES_v0.2.0.md) for details.

## A verified workflow

The demonstrated end-to-end path uses ibm-granite/granite-4.0-h-350m: configure a 4-bit quantization work order in Workshed, run it, register the resulting model in the local library, select that model, and chat with it.

This confirms that workflow for the tested model and setup. It does not establish compatibility with every model, quantization method, evaluation step, or other model-development operation.

## Project links

- [Repository and downloads](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon)
- [README and feature overview](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/blob/main/README.md)
- [Roadmap and current priorities](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/projects)
- [Security policy](https://github.com/Taylor-He/token-workshed-for-Apple-Sillicon/blob/main/SECURITY.md)

The roadmap lists candidate work and may change; it is not a release schedule. For security issues, use the private reporting process in the security policy.