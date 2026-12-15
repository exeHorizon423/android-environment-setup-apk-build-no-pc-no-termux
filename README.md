# Android APK Build Skill Environment Setup

**No PC · No Termux · No GitHub Actions · No Google Colab**

Claude AI Setup

Set up Android APK build tools inside an AI's Linux sandbox. No computer needed.
Made with Claude Sonnet 5.5. This is a personal project, not an official Anthropic or Google product.

## ⚠️ Warning: internet permission is required

The AI needs a Linux sandbox (code execution) with internet access to:

- `github.com` (release downloads and git clone)
- Ubuntu package servers (apt)

Without this access the setup will not work.

## 🔐 Give Claude internet permission

1. Open **Settings > Capabilities** on claude.ai in a web browser: https://claude.ai/settings/capabilities
2. Make sure code execution and **network access** are turned on.

Official help page: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude

What you can change depends on your plan (Team and Enterprise are controlled by the organization owner). Allow only as much access as you need.

## ⚠️ Internet permission is at your own risk

With internet access, Claude may:

- download the **wrong package or a broken file**
- download **unofficial or unauthorized packages** you did not expect
- be tricked by instructions hidden in downloaded content, which could expose data from your chat

Read what it downloads, do not keep passwords, signing keys or private files in the same session, and turn the extra access off when you are done. **You use this at your own risk.**

## No bypass, no jailbreak

This setup does **not** break any domain block, jailbreak the AI, or use any bypass list.
Everything is downloaded from **GitHub and Ubuntu's apt repositories**, which were already reachable.

## How to use

1. Give `android-setup.sh` to the AI (upload it or paste it).
2. Ask: "Read this script, then run it as root."
3. Ask it to report what worked and what failed.

## What works

- Java/Kotlin APKs built against Android SDK 23
- adb and fastboot installed
- Android Skills plugin for Claude Code (installed, not tested on real tasks)

## Known limits

- Building against SDK 35/36 does not work yet (the apt `aapt2` cannot read it)
- No Jetpack Compose or AndroidX
- NDK is installed but not tested with a build
- The NDK, SDK 35/36 files and x86_64 tools are **unofficial** third-party packages. Use at your own risk.
- Not tested on a completely fresh sandbox

## License

Each downloaded tool keeps its own license.
