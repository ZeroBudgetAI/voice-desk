# Voice Desk 1.1 Beta · Zero Budget AI

Create voiceovers on your Windows PC with Kokoro. Choose from 31 voices in American English, British English and Spanish. Your scripts and audio stay on your PC.

**[Download Voice Desk for Windows x64](https://github.com/ZeroBudgetAI/voice-desk/releases/download/v1.1.0-beta/VoiceDesk-1.1-Setup-x64.exe)** · 370 MB · Free

## Install

1. Use Windows 10 or 11 (64-bit) with at least 1 GB of free disk space. Keep your internet connection on during setup.
2. Download the installer above. This beta is unsigned. Check the SHA-256 checksum below before opening it. If Windows reports a security concern, stop and investigate.
3. Run the installer. It includes the Kokoro model and Python runtime. Setup downloads three audio packages from PyPI and checks their hashes. No separate Python installation or account is needed.

## Make a voiceover

Open Voice Desk, choose Michael for US English, paste a short script and generate your first take. Try “Welcome to my channel. Today we’re making our first AI voiceover.” Adjust speed and listen again. Export MP3 for sharing or WAV for editing. Each take supports up to 6,000 characters.

The history keeps your text and audio locally. Replay, rename or delete takes there. Back up any takes you want to keep before deleting them. After setup, voice generation works offline.

## Verify your download

In PowerShell, open the folder containing the installer and run

    Get-FileHash .\VoiceDesk-1.1-Setup-x64.exe -Algorithm SHA256

Expected SHA-256

    E471E4C0BCAFB21F1CD8CD9169632832C3772108E2F6BFB024EBA474F58F2277

## Acknowledgments

Voice Desk is an independent interface by Zero Budget AI, unaffiliated with Hexgrad. It uses [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) and [Kokoro ONNX](https://github.com/thewh1teagle/kokoro-onnx). See [component notices](NOTICE.txt) and the included runtime licenses. Report issues without sharing personal scripts, account information or local file paths.
