# Kaizel for Windows — downloads

This repository only hosts the Kaizel installer. Kaizel is an MCP server that
lets Claude and other AI models type and click in your Windows apps with real
keyboard and mouse input.

**Download the latest installer:**
https://github.com/jortega0033/kaizel-releases/releases/latest/download/KaizelSetup.exe

Read the install steps and the anti-cheat warning on the website first:
https://kaizel-win.web.app/#install

The installer is not code-signed yet, so Windows SmartScreen may warn you.
Each release lists the file's SHA-256 so you can check it with
`Get-FileHash KaizelSetup.exe` in PowerShell.

Kaizel bundles the Interception driver by Francisco Lopes, which is licensed
for non-commercial use. Kaizel is free for personal use and comes with no
warranty.
