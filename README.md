<p align="center">
  <img src="docs/kaizel.png" width="128" height="128" alt="Kaizel, a pixel-art helper with an amber halo">
</p>

<h1 align="center">Kaizel</h1>

<p align="center">
  <b>Let your AI do the clicking.</b><br>
  A free Windows app that lets an AI assistant like Claude use your programs for you.
</p>

<p align="center">
  <a href="https://github.com/jortega0033/kaizel-releases/releases/latest/download/KaizelSetup.exe"><b>Download for Windows</b></a>
  ·
  <a href="https://kaizel.web.app">Website</a>
  ·
  <a href="#install">Install guide</a>
  ·
  <a href="#safety">Safety</a>
  ·
  <a href="#questions">Questions</a>
</p>

<p align="center">
  <a href="https://github.com/jortega0033/kaizel-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/jortega0033/kaizel-releases?label=release&color=f0ae3c"></a>
  <img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011-141210">
  <img alt="Works with any MCP client" src="https://img.shields.io/badge/MCP-server-141210">
  <img alt="Free for personal use" src="https://img.shields.io/badge/price-free%20for%20personal%20use-141210">
</p>

Kaizel types, clicks and fills in forms the way a person would, while you
watch and take over whenever you like.

- **Move the mouse and it stops.** It carries on when you let go.
- **Ctrl Alt Esc switches it off.** From any program, at any time.
- **It asks before sending, paying or deleting.** Only you can say yes.

This repository hosts the Kaizel installer and its release notes. The full
guide also lives at [kaizel.web.app](https://kaizel.web.app).

> [!WARNING]
> **Play online games on this PC? Read this first.** Some anti-cheat systems
> refuse to start, or may flag your account, while the Interception driver is
> installed, even with Kaizel closed. Use another PC or a virtual machine if
> that matters. Uninstalling removes the driver after a restart.

## Contents

- [Download](#download)
- [Hand off the boring clicks](#hand-off-the-boring-clicks)
- [How it works](#how-it-works)
- [What the AI can do](#what-the-ai-can-do)
- [Why apps believe it](#why-apps-believe-it)
- [Compared with built-in computer use](#compared-with-built-in-computer-use)
- [What people use it for](#what-people-use-it-for)
- [Safety](#safety)
- [Install](#install)
- [All 26 tools](#all-26-tools)
- [Questions](#questions)
- [Release history](#release-history)
- [Credits and legal](#credits-and-legal)

## Download

**[KaizelSetup.exe](https://github.com/jortega0033/kaizel-releases/releases/latest/download/KaizelSetup.exe)**
always points to the newest release.

| | |
|---|---|
| Version | 0.1.5 |
| Works on | 64-bit Windows 10 and 11 |
| Size | 3.7 MB |
| SHA-256 | `d5d649f45bbba43946c133c87df68452e8468fc6e4bed4a8c744f4976f24c50c` |

The installer isn't code-signed yet, so Windows SmartScreen may warn you.
Choose **More info**, then **Run anyway**. To check the file first, run this in
PowerShell and compare the result with the SHA-256 above (each release lists
its own):

```powershell
Get-FileHash KaizelSetup.exe
```

## Hand off the boring clicks

Some jobs are just copying things from one screen into another. If you can
explain the job to an AI, Kaizel lets it do the clicking for you.

1. **You ask.** Tell your AI app what you need, in plain words. "Enter these
   five invoices into the accounting program."
2. **It works on your screen.** The AI looks at the screen, finds the right
   boxes and buttons, and types into them. Only in programs you've allowed.
3. **You stay in charge.** Touch the mouse and it pauses. Before anything that
   can't be undone, like sending or paying, it asks you.

## How it works

Kaizel is a small program that runs next to your AI app. The AI asks it to look
at the screen, click and type. Kaizel checks your rules first, then does it
with a real keyboard and mouse signal.

AI apps such as Claude Code and Claude Desktop can use add-ons through an open
standard called **MCP** (Model Context Protocol). Kaizel is one of those
add-ons, made for Windows.

Once it's connected, the AI gets new tools: take a screenshot, find the Send
button, click it, type this text, wait until "Message sent" appears. The AI
decides which tool to use next. Kaizel carries it out on your screen.

Before every key or click, Kaizel checks three things: are you using the mouse
right now, is this program on your allow-list, and does this action need your
OK. If any answer says stop, it stops and tells the AI why.

The tray icon shows what the agent is doing:

<p><img src="docs/tray.png" width="420" alt="Four tray icons: idle, driving with an amber frame, paused with closed eyes, and switched off with red eyes"></p>

Idle · driving · paused while you use the mouse · switched off.

## What the AI can do

Six abilities, all checked against your safety rules.

| | Ability | What it means |
|---|---|---|
| 01 | **Real keyboard and mouse input** | Keys go through the Interception driver, where your USB keyboard sits. Hotkeys, push-to-talk and remappers respond to them. |
| 02 | **Finds buttons by name** | Windows keeps a list of every button and field for screen readers. The AI asks for "Send" and clicks it, wherever the window is. |
| 03 | **Screenshots that fit the model** | 4K and multi-monitor captures get shrunk to a size the model accepts, with zoom for small print. Works over Citrix and RDP too. |
| 04 | **Waits instead of guessing** | For a window to open, for text like "Message sent", or for a pixel to change. |
| 05 | **Several steps in one call** | Focus, click, type and wait in one request. It stops at the first step that fails. |
| 06 | **Moves like a person, or a robot** | Curved mouse paths and a human typing rhythm. Switch it off for straight moves and fixed timing in tests. |

A real exchange, trimmed:

```text
> find_elements({"name": "send"})
3 element(s) in "Inbox - Mail":
  #0 [Button]    "Send"          center=(1412,903)
  #1 [MenuItem]  "Send/Receive"  center=(318,64)
  #2 [Hyperlink] "Send feedback" center=(96,1180)

> click_element({"name": "Send", "control_type": "Button"})
clicked [Button] "Send"

> wait_for_text("Message sent", 5000)
found "Message sent" in "Inbox - Mail"
```

## Why apps believe it

Most automation tools use Windows' `SendInput`, which marks every event as
injected. Plenty of software ignores marked events. Kaizel's input enters below
that point, where your keyboard does, so the mark is never set.

| | SendInput tools | Kaizel |
|---|---|---|
| Injected flag | Set on every event | Not set |
| Global hotkeys, push-to-talk | Often ignored | Work |
| Mouse motion | Jumps to the target | Curved, or straight for tests |
| Any Unicode text | Yes | Through a clipboard fallback |
| Kernel driver | Not needed | Needed; the installer adds it |

## Compared with built-in computer use

Claude Desktop and the ChatGPT desktop app can control your PC now. If they
handle your apps well, use them. Kaizel covers what they don't: apps that
ignore software keystrokes, and agents running outside those two apps.

| | Built-in computer use | Kaizel |
|---|---|---|
| Where it runs | Inside that company's desktop app | Any MCP client: Claude Code (CLI included), Claude Desktop, Codex CLI and others |
| Which model | That company's models | Whatever your client runs |
| How keys reach apps | Not documented | Through a driver, like a USB keyboard |
| Safety | Each vendor's own, such as per-app approval in Claude | Allow and deny lists, pause on touch, panic key, confirm before Send, Pay or Delete |
| Cost | Paid plans | Free for personal use |

Checked December 2026. Both change often; check their docs.

## What people use it for

| Use | Why Kaizel |
|---|---|
| **Old ERP and accounting apps** | Where the screen is the only way in, and the job never justified an integration. |
| **Copying between programs** | The same details from emails, spreadsheets or PDFs into forms, again and again. |
| **Citrix and remote desktop** | They only send a picture of the screen. Screenshots, zoom and pixel waits still work. |
| **Hotkeys and push-to-talk** | Apps that ignore injected keys respond to Kaizel's: recorders, remappers, voice apps. |
| **Hands-free work** | Say what you want and let the agent click. Useful with a tremor, RSI or limited movement. |
| **Smoke tests** | Straight moves and fixed timing, then an agent clicks through your Windows build. |
| **Demos and walkthroughs** | Curved cursor paths and natural typing, so recordings look like a person made them. |

**Not for bots or cheating.** No game bots, fake engagement, exam cheating or
anti-cheat evasion. Anti-cheat software spots the driver anyway, and those
programs are on the deny-list.

## Safety

An AI on your desktop works inside your logged-in session, next to your email
and files. Kaizel is built to back off the moment you move, and to touch only
what you allow.

### Your controls

| Control | What it does |
|---|---|
| **The panic key: Ctrl+Alt+Esc** | Switches the agent off from anywhere, in every running copy of Kaizel, and lets go of any held keys. Turn it back on from the tray icon when you're ready. `kaizel.exe --disarm` does the same from a script or shortcut; there is deliberately no command to turn it back on. |
| **Pauses when you move** | Touch the keyboard or mouse and it stops, then waits for 1.5 seconds of stillness. It checks between keystrokes. |
| **Asks before it can't undo** | Send, Pay, Buy, Delete, Submit, Enter in a chat box and send shortcuts (Ctrl+Enter, Alt+S) all need your OK in a dialog the AI can't click. Cancel is the default. |
| **Allow-list** | Only windows you allow, for typing, clicking and reading. Notepad, Calculator and Paint to start; add more from **Edit allow-list** in the tray. Clicks must land inside an allowed window. |
| **Deny-list** | Password managers, banking, admin windows, anti-cheat and exam software are always refused. |
| **Private windows stay black** | Deny-listed windows are blacked out in every screenshot. One switch blacks out everything not allowed, too. |
| **Dry run** | Every check runs, nothing is sent, and the AI hears what it would have done. Rehearse a prompt safely. |
| **Visible while working** | A frame and banner show on screen while it types or clicks. Stuck keys are released automatically. |
| **Limits and logs** | Cap actions per minute to stop runaway loops. Log every allow, block and confirmation as text or JSON. |

Each AI app starts its own copy of Kaizel in the background. Only one copy
shows the tray icon, and the off switch and tray settings apply to every copy
at once.

### What it never touches

Some programs are refused no matter what your allow-list says: **password
managers, banking apps, Windows admin prompts, any program running as
administrator, anti-cheat software and exam software**. Those windows are also blacked out in every screenshot the AI
receives.

Kaizel's own confirmation box is on that list too, so the AI can never click
"OK" for you.

Kaizel also refuses editor windows that show its settings files, and if the
allow-list file gains new entries, Kaizel asks you before it uses them.

The AI also can't turn the safety checks off. Pausing on touch, confirmations
and the allow-list are changed from the tray icon or the settings you give the
server, never through a tool the AI can call.

### Good habits

1. **Start small.** Keep the default allow-list (Notepad, Calculator, Paint)
   until you trust how it behaves.
2. **Rehearse with a dry run.** Every check runs but nothing is typed or
   clicked, and the AI hears what it would have done.
3. **Watch the first real runs.** Stay at the desk. Touch the mouse to pause,
   or press Ctrl Alt Esc to stop.
4. **Leave confirmations on.** Turn them off only for tasks you've watched run
   safely many times.
5. **Be careful with browsers.** A web page can hide text written to trick an
   AI. Don't allow a browser for tasks that read pages you don't trust.

## Install

You need Windows 10 or 11 (64-bit), admin rights once (for the keyboard
driver), and an AI app that supports MCP, such as Claude Desktop or Claude Code.

### 1. Run the installer

[KaizelSetup.exe](https://github.com/jortega0033/kaizel-releases/releases/latest/download/KaizelSetup.exe)
installs the server, the driver and a tray icon to:

```text
C:\Program Files\Kaizel\kaizel.exe
```

Restart when asked; the driver loads at boot. Choose **Restart**, not Shut
down: with Fast Startup on, Shut down does not load new drivers. Setup checks
the driver after installing it and tells you if it could not be installed.
On its options page you can
tick **Start Kaizel on login** and **Configure Claude Desktop**. Its last page
can open the README, the AI instructions and the MCP config in Notepad.

### 2. Connect your AI app

**Claude Desktop:** tick *Configure Claude Desktop* in the installer. It works
with the regular and the Microsoft Store version.

**Claude Code:** run this once.

```powershell
claude mcp add kaizel "C:\Program Files\Kaizel\kaizel.exe"
```

**Other MCP clients:** use the same path in their MCP settings. The installer
also writes a ready-to-paste snippet to `C:\Program Files\Kaizel\mcp-config.json`
(tray → *Open MCP config*).

### 3. Choose which apps it may use

Open **Edit allow-list** from the tray icon, or set it in the server's
environment. An entry matches a window title, or an exact program name ending
in `.exe`. Browsers match by program name only.

```json
"env": {
  "KAIZEL_ALLOWLIST": "notepad,calculator,paint",
  "KAIZEL_LOG": "C:\\Users\\you\\kaizel.log"
}
```

Then try it on Notepad first: ask your AI to write a short poem in Notepad, and
grab the mouse halfway through.

### If clicks and keys do nothing

The tray menu shows a warning when the keyboard and mouse driver is missing or
not loaded yet, and Kaizel tells the AI what to ask you. To check yourself, run:

```powershell
& "C:\Program Files\Kaizel\kaizel.exe" --driver-status
```

Exit code 0 means ready. 1 means restart Windows. 2 means the driver isn't
installed: run KaizelSetup.exe again, then restart. 3 means it was uninstalled
and stops working at the next restart: run KaizelSetup.exe again first.

### Uninstall

Open **Settings → Apps → Installed apps**, find Kaizel and choose Uninstall.
The keyboard driver is removed too, after a restart.

If you added Kaizel to Claude Code, also run:

```powershell
claude mcp remove kaizel
```

## All 26 tools

Before any of them sends input, it checks whether you're using the mouse,
whether the window is allowed, and whether the action needs your OK.

**See**

| Tool | What it does |
|---|---|
| `screenshot` | The desktop or one window, sized for the model, with the mapping back to screen pixels. |
| `zoom` | A region at full detail, for small text. |
| `find_elements` | Controls from the accessibility tree: name, type, centre, bounds. |
| `cursor_position` | Where the cursor is and what's under it (allowed windows only). |
| `list_windows` | Titles of the windows it may use; others are only counted. |

**Click and type**

| Tool | What it does |
|---|---|
| `click_element` | Click a control by name, such as Send. |
| `click_in_window` | Click a spot given as a fraction of a window. |
| `mouse_click`, `double_click`, `triple_click` | With Ctrl, Shift or Alt held when needed. |
| `drag`, `scroll`, `mouse_move` | Press-drag, wheel with modifiers, curved moves. |
| `type_text` | Real keystrokes; stops if focus moves. |
| `press_key`, `key_combo` | Single keys and shortcuts like Ctrl+S. |
| `key_down`, `key_up` | Hold and release; a watchdog frees stuck keys. |
| `focus_window` | Bring an allowed window to the front. |

**Wait**

| Tool | What it does |
|---|---|
| `wait_for_text` | Until text appears in a window. |
| `wait_for_window` | Until a window opens. |
| `wait_for_pixel` | Until a point on screen changes colour. |

**Data and control**

| Tool | What it does |
|---|---|
| `read_clipboard`, `set_clipboard` | Copy text out, paste text in. Only reads text copied from an allowed window. |
| `batch` | Several actions in one call, stopping at the first failure. |
| `release_all_keys` | Let go of every key and modifier. |

## Questions

<details>
<summary><b>What does Kaizel actually do?</b></summary>

It gives an AI assistant a keyboard and mouse on your Windows PC. The AI can
look at the screen, find buttons and boxes, click and type, so it can do tasks
in programs that have no other way to be automated.
</details>

<details>
<summary><b>Do I need to know how to code?</b></summary>

No. The installer can connect Claude Desktop for you; tick "Configure Claude
Desktop" while installing. For Claude Code you run one command, shown in
[Install](#2-connect-your-ai-app).
</details>

<details>
<summary><b>What is MCP?</b></summary>

Model Context Protocol, an open standard that lets AI apps use add-ons. Kaizel
is an MCP add-on: your AI app starts it in the background and calls its tools.
</details>

<details>
<summary><b>Does Kaizel send my screen anywhere?</b></summary>

Kaizel itself doesn't go online. It hands screenshots to the AI app you use,
and that app sends them to its AI model, under that app's own privacy terms.
Windows you've blocked are blacked out before the AI sees them.
</details>

<details>
<summary><b>Which AI apps can use it?</b></summary>

Anything that speaks MCP and can start a local server, such as Claude Code or
Claude Desktop. The AI calls tools like `click_element` and `type_text`, and
Kaizel turns them into real input.
</details>

<details>
<summary><b>How is it different from Claude's or ChatGPT's computer use?</b></summary>

Its keys go through a driver, so apps that ignore software input still respond.
It works with any MCP client and model, including Claude Code's CLI on Windows,
which has no computer use of its own. It's free for personal use and adds its
own controls: pause on touch, a panic key, and a confirmation before Send, Pay
or Delete.
</details>

<details>
<summary><b>Is it safe to let an AI use my computer?</b></summary>

It runs in your real session, so treat it like handing someone your keyboard.
Start with the default allow-list, try a dry run, watch the first real runs,
and leave confirmations on. Be careful with browsers: a web page can hide text
written to trick an AI, so don't allow one for tasks that read pages you don't
trust.
</details>

<details>
<summary><b>Why do I see more than one Kaizel running?</b></summary>

Each AI app, and each Claude Code window, starts its own copy of Kaizel in the
background, and Kaizel may also run from the Start menu or at login. Since
0.1.2 only one copy shows a tray icon, and Ctrl+Alt+Esc or the tray's off
switch stops all of them at once.
</details>

<details>
<summary><b>Can it type emoji and other languages?</b></summary>

It types through your keyboard layout, like a real keyboard. Characters the
layout can't produce are skipped, unless the AI turns on a clipboard fallback
that pastes them. Your clipboard is restored afterwards.
</details>

<details>
<summary><b>Does it work in games?</b></summary>

No, and it isn't meant to. Anti-cheat programs are on the deny-list, and some
refuse to start, or may flag your account, just because the driver is
installed. If you play online games on this PC, use another machine.
</details>

<details>
<summary><b>Why does Windows SmartScreen warn me?</b></summary>

The installer isn't code-signed yet. Choose **More info**, then **Run anyway**.
Check the file against the SHA-256 in the release notes with
`Get-FileHash KaizelSetup.exe` first if you like.
</details>

<details>
<summary><b>What does it cost?</b></summary>

Nothing, for personal and non-commercial use. It depends on the Interception
driver, which is also free for non-commercial use only. Commercial use needs a
license from the driver's author.
</details>

Something not working? [Open an issue](https://github.com/jortega0033/kaizel-releases/issues)
with your Windows version, your AI app and what you asked it to do.

## Release history

Full notes and checksums are on the [releases page](https://github.com/jortega0033/kaizel-releases/releases).

- **0.1.5:** Setup offers to restart Windows after a first driver install
  (0.1.4 checked the driver too late to ask).
- **0.1.4:** Setup checks that the keyboard and mouse driver really
  installed, and Kaizel says plainly when the driver is missing or needs a
  restart (tray, AI messages, and `kaizel.exe --driver-status`).
- **0.1.3:** safety release. New allow-list entries need your OK, clicks
  must land in an allowed window, admin windows are refused, send shortcuts
  ask first and the confirmation box defaults to Cancel, and reading tools and
  the clipboard follow the allow-list. New installs no longer allow Chrome,
  and reinstalling keeps your Claude Desktop settings.
- **0.1.2:** one off switch for every running copy of Kaizel. Ctrl+Alt+Esc and
  the tray switch stop them all, only one tray icon shows, and
  `kaizel.exe --disarm` was added. The installer's last page can open the
  README, the AI instructions and the MCP config in Notepad.
- **0.1.1:** "Configure Claude Desktop" also works with the Microsoft Store
  version of Claude Desktop.
- **0.1.0:** first release.

## Credits and legal

Input goes through the [Interception](https://github.com/oblitum/Interception)
driver by Francisco Lopes, used under its non-commercial license. Kaizel is
written in Rust.

Kaizel is provided "as is", without warranty of any kind. An AI using your
computer can make mistakes, including sending, buying or deleting things, and
you are responsible for what you let it do. Use it at your own risk.

Kaizel is an independent project, not affiliated with or endorsed by
Anthropic or OpenAI. Claude, Claude Code and Claude Desktop are trademarks of
Anthropic. ChatGPT and Codex are trademarks of OpenAI. Windows is a trademark
of Microsoft.
