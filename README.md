<p align="center">
  <strong>English</strong> &nbsp;&nbsp; <a href="README.pt-BR.md">Português</a> &nbsp;&nbsp; <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="https://pedroadami.com.br/quotula/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/quotula-logo-en-dark.svg">
      <img src="img/quotula-logo-en-light.svg" width="323" alt="Quotula. Your AI quotas. Always in sight.">
    </picture>
  </a>
</p>

<p align="center">
  With Quotula, you can see <strong>how much AI quota you have left</strong> and <strong>when it resets</strong> right on your Windows taskbar or Linux panel.
</p>

<p align="center">
  <img src="img/en-barra-borda.png" width="840" alt="Quotula at the edge of the screen with a ring for each AI service">
</p>

## How to get Quotula

| System | Where to download |
| --- | --- |
| **Windows 11 or Windows 10** (version 2004 or later) | [Get it from the Microsoft Store](https://apps.microsoft.com/detail/9N5QX3CB9PH2) or [download the x64 installer](https://github.com/pedroadami/quotula-releases/releases/latest/download/Quotula-Setup-x64.exe) |
| **Ubuntu, Debian, Linux Mint or Zorin OS** | [Follow the APT instructions](https://apt.pedroadami.com.br) to get updates with your system |
| **Arch Linux or CachyOS** | [Install `quotula-bin` from the `aur` folder](aur/) |
| **GNOME extension or other Linux distributions** | [Choose a package on the releases page](https://github.com/pedroadami/quotula-releases/releases) |

Open **Preferences** and select **Connect** to sign in to Claude Code, Codex or Antigravity. You can also enable Grok, which is off by default.

To install on Arch Linux or CachyOS, run:

```
git clone https://github.com/pedroadami/quotula-releases
cd quotula-releases/aur
makepkg -si
```

Then open Quotula from the menu or run `quotula`. Tested on CachyOS (Plasma 6, Wayland).

## What Quotula shows

Switch between **Used** and **Left** to see your quota for each account. The panel estimates when you’ll run out at your current pace and warns you if that’s less than an hour away.

<p align="center">
  <img src="img/en-painel.png" width="360" alt="Quota panel showing usage and reset times for each account">
</p>

<p align="center">
  <img src="img/en-tema.png" width="840" alt="Quotula appearance options for light, dark and system themes">
</p>

On Windows and in the Linux app, choose a light or dark theme or let Quotula follow your system.

## How Quotula handles your data

You sign in through each service’s official tool. Quotula uses that same tool to check your quota. It keeps 90 days of quota history on your computer.

## How to verify packages

Compare your ZIP file’s SHA-256 hash with the entry in `SHA256SUMS`. The file `SHA256SUMS.sig` contains the ECDSA P-256 signature for that list.

The `Quotula APT` key signs the APT repository. Its fingerprint is `5660 8B79 5244 D8CB E265 F31A 81D8 4C0E 0399 C544`.

---

This repository contains only release packages. The source code is private.

[Quotula](https://pedroadami.com.br/quotula/) is an independent, unofficial project. It is unaffiliated with Anthropic, OpenAI or Google.
