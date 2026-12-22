<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="SapoWhisper icon">
</p>
<h1 align="center">SapoWhisper</h1>
<p align="center">Speak, and the text appears where you were typing.</p>
<p align="center"><strong>English</strong> &nbsp; <a href="README.es.md">Español</a></p>
<p align="center">
  <a href="https://github.com/StevenACZ/SapoWhisper/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/SapoWhisper?label=release&color=2563eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 or later">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="MIT license"></a>
  <a href="https://github.com/StevenACZ/SapoWhisper"><img src="https://img.shields.io/github/stars/StevenACZ/SapoWhisper?label=stars&color=f59e0b" alt="GitHub stars"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/SapoWhisper/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac"></a>
  <a href="https://sapo.stevenacz.com/"><img src="https://img.shields.io/badge/Website-4b5563?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Dictating a sentence with SapoWhisper and the text appearing in a note">
</p>

## Features

- **One shortcut:** press Option + Space, speak and press it again. The text is pasted into the app you were using. You can change the shortcut.
- **Offline or cloud:** Whisper on your own Mac, your own NVIDIA server, Deepgram or ElevenLabs.
- **Realtime dictation:** the audio is saved while you speak, and an optional backup engine can process the full recording.
- **Searchable history:** play any recording, or transcribe it again with another engine.
- **Nothing gets lost:** pause, resume or cancel a recording, and recover interrupted ones when you reopen the app.
- **Your vocabulary:** add names and technical terms so they are written correctly. It starts empty and is kept across updates.
- **Optional AI cleanup:** tidy up or translate the text with an OpenAI compatible provider.
- **English and Spanish** interface.

### Transcription engines

| Engine | Where it runs | Best for |
| --- | --- | --- |
| Whisper MLX | Your Mac | Offline dictation, after downloading a model |
| Local AI Server | Your network | Using an NVIDIA server you own |
| Deepgram Nova-3 | Cloud | Accurate finished recordings |
| Deepgram Flux | Cloud, realtime | Fast live dictation |
| ElevenLabs Scribe | Cloud, finished or realtime | Scribe transcription |

## Install

You need an Apple Silicon Mac (M1 or later) with macOS 14 or later.

**Download:** get the DMG from the [latest release](https://github.com/StevenACZ/SapoWhisper/releases/latest), open it and drag SapoWhisper to Applications. It is signed and notarized.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask sapowhisper
```

SapoWhisper looks for new versions on GitHub every 30 minutes and when your Mac wakes. You install them with one click, and you can turn the check off in Settings.

## Permissions

- **Microphone:** to record your voice.
- **Accessibility:** to paste the text for you.
- **Input Monitoring:** only if you choose a double modifier shortcut.
- **Local Network:** only if you use your own server.

## Privacy

Recordings and transcripts stay in the local history, under the retention settings you choose. Whisper MLX processes the audio on your Mac. A cloud engine or your own server receives the audio and the recognition hints it needs, and the optional AI cleanup sends the text to the provider you pick. API keys live in the macOS Keychain. More in [SECURITY.md](SECURITY.md).

## Build from source

You need Xcode, its Metal Toolchain and `gitleaks`.

```sh
git clone https://github.com/StevenACZ/SapoWhisper.git
cd SapoWhisper
make tools
make ci-check
```

Then open `SapoWhisper.xcodeproj` and run the `SapoWhisper` scheme.

## Learn more

- [Architecture](ARCHITECTURE.md)
- [How the engines are measured](BENCHMARKS.md)
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## License

[MIT](LICENSE)
