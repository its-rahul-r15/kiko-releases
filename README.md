<div align="center">

<img src="images/logo.png" width="104" alt="Kiko logo" />

# Kiko

**Bolo. Kiko kar dega.**

A desktop assistant for Windows that takes requests in **Hindi, English and Hinglish**, by voice or by typing.

[![Latest release](https://img.shields.io/github/v/release/its-rahul-r15/kiko-releases?label=Latest%20release&style=for-the-badge&color=2563eb)](https://github.com/its-rahul-r15/kiko-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0f172a?style=for-the-badge)](https://github.com/its-rahul-r15/kiko-releases/releases/latest)

### [Download for Windows](https://github.com/its-rahul-r15/kiko-releases/releases/latest)

[Features](#features) · [Install](#install) · [Commands](#commands-to-try) · [How it works](#how-it-works) · [Privacy](#privacy-and-safety) · [FAQ](#faq)

<img src="/home-light.png" width="860" alt="Kiko dashboard, Home page in the light theme" />

</div>

## What is Kiko?

Kiko opens apps, arranges windows, controls volume and music, finds files, sets timers and answers questions about what is on your screen. Everyday commands run directly on your PC and need no account. For bigger requests, you connect an AI model with your own API key.

## Features

| | |
| --- | --- |
| **Three languages** | Say it the way you speak: *"Notepad kholo"*, *"Open Notepad"* or a mix of both. |
| **"Hey Kiko"** | Optional wake word, recognised on your PC by Windows speech recognition. |
| **Instant commands** | Volume, media, timers, sums, Windows settings pages, files and window layouts work without AI. |
| **Understands your screen** | With an AI model connected, ask *"What does this error mean?"* or *"Summarize this page"*. |
| **Multi-step tasks** | Joins steps in one request: *"Notepad kholo aur usme hello likho"*. |
| **Window layouts** | Places two to four windows side by side or in a grid, and can undo the last layout. |
| **Click by number** | *"Show numbers"* labels the buttons on screen. Then say *"click 5"*. |
| **Floating bar** | Press `Ctrl` + `Space` to show or hide Kiko on top of other apps. Hover over it to open the full bar. |
| **Your choice of AI** | Google Gemini, OpenAI, OpenRouter, Vercel AI Gateway, DeepSeek, or your own OpenAI-compatible server such as Ollama. |

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="/home-dark.png" alt="Home page in the dark theme" /><br /><sub><b>Home</b>, dark theme</sub></td>
    <td width="50%"><img src="/commands.png" alt="Commands page with examples" /><br /><sub><b>Commands</b> you can pick and edit</sub></td>
  </tr>
  <tr>
    <td><img src="images/voice.png" alt="Voice page" /><br /><sub><b>Voice</b>: wake word, microphone and replies</sub></td>
    <td><img src="images/ai-model.png" alt="AI model page" /><br /><sub><b>AI model</b>: bring your own key or server</sub></td>
  </tr>
  <tr>
    <td><img src="images/control.png" alt="Control page" /><br /><sub><b>Control</b>: what Kiko may do on its own</sub></td>
    <td><img src="images/welcome.png" alt="First launch: add a Gemini key or skip" /><br /><sub><b>First launch</b>: add a Gemini key or skip</sub></td>
  </tr>
</table>

<div align="center">

<img src="images/bar.png" width="448" alt="Kiko floating bar" />

<img src="images/bar-result.png" width="448" alt="Floating bar answering 15 x 12 kitna hai" />

<sub>The floating bar, and an instant answer to <i>"15 x 12 kitna hai"</i></sub>

</div>

## Install

**You need:** Windows 10 or 11 (64-bit), about 190 MB for the download, Google Chrome for YouTube and Google commands, and a microphone if you want to use voice.

1. Open the [latest release](https://github.com/its-rahul-r15/kiko-releases/releases/latest) and download the file ending in **`Setup.exe`**. The `.blockmap` and `latest.yml` files are used by the updater, so you can ignore them.
2. Run the file. Kiko is not code-signed yet, so Windows may show a warning. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. On first launch, Kiko offers to connect a Gemini key. Paste one from [Google AI Studio](https://aistudio.google.com/apikey), or choose **Skip for now** and use the instant commands.
4. To use the wake word, choose **Turn on "Hey Kiko"** in the sidebar. It stays off until you agree.

**Updates.** Kiko checks this repository for new versions. You can also use the download icon at the top of the dashboard.

**Startup.** Kiko starts with Windows by default. To change that, open **Windows Settings → Apps → Startup** and turn Kiko off.

**Uninstall.** Open **Windows Settings → Apps → Installed apps**, find Kiko and choose **Uninstall**.

## Commands to try

| For | Say or type |
| --- | --- |
| **Apps and sites** | *"Notepad kholo"* · *"Open calculator"* · *"YouTube par lofi music search karo"* |
| **Sound and music** | *"Volume badhao"* · *"Mute karo"* · *"Gaana pause karo"* · *"Agla gaana"* |
| **Windows** | *"Chrome and Notepad side by side"* · *"Swap sides"* · *"Desktop dikhao"* |
| **Browser** | *"Naya tab"* · *"Neeche karo"* · *"Band tab wapas kholo"* |
| **Files** | *"Desktop par Photos naam ka folder banao"* · *"Open downloads"* · *"Screenshot lo"* |
| **Quick answers** | *"15 x 12 kitna hai"* · *"500 ka 20%"* · *"5 minute ka timer lagao"* |
| **PC settings** | *"Bluetooth settings kholo"* · *"Wifi ki settings kholo"* · *"PC lock karo"* |
| **Your screen** (needs AI) | *"What does this error mean?"* · *"Summarize this page"* |

More examples are on the **Commands** page inside the app.

## How it works

```mermaid
flowchart LR
    A["You speak or type"] --> B{"Built-in command?"}
    B -- Yes --> C["Runs on your PC"]
    B -- No --> D["Your chosen AI model<br/>reads the request and screen"]
    D --> E{"Recognised as sensitive?"}
    E -- Yes --> F["Kiko asks you first"]
    E -- No --> G["Kiko does the step"]
    F -- Approved --> G
```

1. **Listen.** You say "Hey Kiko", use the microphone button, or type in the dashboard or floating bar.
2. **Match.** Kiko first checks its built-in commands. If one fits, it runs at once, without AI.
3. **Understand.** Otherwise the request goes to the AI model you connected, with a picture of your main display. Kiko also reads the names of buttons and fields, so it can find the right one.
4. **Act.** Kiko clicks, types or opens things one step at a time, and looks again before the next step.
5. **Stop.** Press `Esc` or **Stop** to end a task at any time.

## Privacy and safety

- **Your key is encrypted on your PC** and is used only with the provider you chose.
- **The wake word is local.** Windows listens for "Hey Kiko" on your PC. No audio is sent before you start an AI voice session.
- **AI requests share your screen.** They can send your words, your main display and, in voice sessions, your voice to your AI provider, which may charge for usage. Close private windows first.
- **Kiko asks first.** By default it asks before actions it recognises as sending, buying or deleting. Turning on **Hands-free** on the **Control** page skips most of these questions.
- **File commands never delete or overwrite.** They create, rename, find and open.

AI can misread a request or a screen, so keep an eye on important tasks.

## FAQ

<details>
<summary><b>Do I need an API key?</b></summary>
<br />
Not for instant commands. You need one for questions about your screen and for open-ended requests. You can add it later under <b>AI model</b>.
</details>

<details>
<summary><b>"Hey Kiko" does not respond. What should I check?</b></summary>
<br />
Make sure it is turned on in the sidebar, that your microphone is not muted in Windows, and that <b>Voice → Test microphone</b> shows a level. The wake word uses English (US) speech recognition. "Hey Kiko", the microphone button without an AI model, and spoken replies to typed commands use Windows PowerShell, so they do not work where an organisation blocks PowerShell scripts. Typed commands still work.
</details>

<details>
<summary><b>Can I use the microphone without an AI model?</b></summary>
<br />
Yes. The microphone button takes one spoken command in English (US) and puts it in the box for you to check and send. For a back-and-forth voice conversation, connect a Live model such as Gemini Live.
</details>

<details>
<summary><b>Does Kiko work offline?</b></summary>
<br />
Many built-in commands do, such as volume, timers, sums, files and window layouts. Websites and cloud AI models need the internet.
</details>

<details>
<summary><b>Is there a Mac or Linux version?</b></summary>
<br />
This repository currently provides the Windows installer only.
</details>

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/its-rahul-r15/kiko-releases/issues) with your Windows version, your Kiko version and the command you used. Please leave out API keys and private screenshots.

## License

Kiko is released under the MIT License. The full text and copyright notices are installed with the app.

---

<div align="center">

Made by **Rahul Sharma**

</div>
