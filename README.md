<h1 align="center">Langtool Premium - Grammar and Style Checker for Windows 10/11</h1>

<p align="center"><i>Langtool Premium scans documents, emails and reports for grammar, spelling and style issues before you publish or send. This page covers requirements, configuration paths, keyboard shortcuts, CLI flags and troubleshooting for administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Langtool Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://raulsidorov.github.io/langtool-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Langtool Premium is a Windows desktop proofing tool that reviews text in place and returns ranked corrections for grammar, spelling, punctuation and phrasing. It runs local checks against bundled rule sets and can optionally call a cloud proofing backend for deeper style review.

### What It Does

The application monitors the focused edit field in supported editors, browsers and Office applications, then underlines detected issues with a suggestion popup. A full-document review mode scans an entire file and produces an exportable issue report before you publish.

### Who It Is For

Technical writers, support teams, compliance reviewers and administrators who ship high-volume text and need a repeatable review pass. Centralized policy files let IT preload a house style and disable categories that do not apply to a team.

### What Ships in the Build

The installer bundles the Langtool desktop client, the `langtool-cli` helper binary, a set of default language rule packs, and a Word/Outlook integration bridge. Rule packs are versioned independently of the client and update on the configured channel.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 or later |
| CPU | Dual-core 1.8 GHz | Quad-core 2.8 GHz or faster |
| RAM | 4 GB | 8 GB |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling |
| Storage | 500 MB free | 2 GB free (rule packs and cache) |
| Language packs | 1 installed pack | 3 or more packs, SSD backed |

## Key Features

* **Inline issue highlighting** , underlines grammar, spelling and style problems in the active editor field as you type.
* **Full-document review** , scans an entire file and returns a scored report with per-category issue counts.
* **House style policies** , loads administrator-defined rule sets that override default severity and category toggles.
* **Suggestion ranking** , orders alternatives by confidence and shows the rule identifier behind each correction.
* **Office bridge** , hooks Word and Outlook through a background helper for in-ribbon proofing.
* **CLI batch mode** , processes folders of documents and emits JSON or SARIF reports for CI pipelines.
* **Rule pack updates** , pulls new language rules on a configurable channel without reinstalling the client.
* **Local-only mode** , disables all cloud calls so text never leaves the machine.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Langtool\settings.json` | Per-user client settings, keybinds and active rule packs |
| `%APPDATA%\Langtool\policies\` | House style policy files applied at startup |
| `%LOCALAPPDATA%\Langtool\Cache\` | Suggestion cache and recent document index |
| `%LOCALAPPDATA%\Langtool\Logs\` | Client and bridge log files, rotated daily |
| `%PROGRAMDATA%\Langtool\RulePacks\` | Machine-wide installed language rule packs |
| `%PROGRAMDATA%\Langtool\bridge.json` | Office bridge registration and port settings |

| Setting | Default | Notes |
| --- | --- | --- |
| `review.autoStart` | `true` | Launch client on sign-in; disable for kiosk images |
| `review.mode` | `inline` | `inline`, `batch` or `hybrid` |
| `cloud.enabled` | `false` | Enables cloud style backend; local-only when false |
| `update.channel` | `stable` | `stable`, `beta` or `pinned` |
| `logging.level` | `warn` | `error`, `warn`, `info` or `debug` |
| `telemetry.enabled` | `false` | Anonymous usage counters, off by default |
| `hotkey.toggle` | `Ctrl+Alt+L` | Global proofing toggle, editable per user |

## Mode Comparison

| Mode | Scope | Approx. throughput | Cloud calls | Best for |
| --- | --- | --- | --- | --- |
| Inline | Focused field | ~1,500 words/sec | Optional | Live editing in email and chat |
| Batch | Folder of files | ~40 files/min | Optional | Pre-publish review of reports |
| Hybrid | Whole document | ~900 words/sec | Yes | Long-form docs needing style depth |
| Local-only | Any scope | ~1,200 words/sec | Never | Regulated or air-gapped environments |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Toggle proofing on current field | `Ctrl+Alt+L` |
| Review full document | `Ctrl+Alt+R` |
| Accept top suggestion | `Ctrl+Alt+1` |
| Open suggestion popup | `Ctrl+Alt+Space` |
| Ignore rule for this document | `Ctrl+Alt+I` |
| Add word to dictionary | `Ctrl+Alt+D` |
| Open settings | `Ctrl+,` |
| Export issue report | `Ctrl+Alt+E` |
| Cycle rule category filter | `Ctrl+Alt+F` |
| Show tray menu | `Ctrl+Alt+T` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--input` | `path` | File or folder to review |
| `--mode` | `inline\|batch\|hybrid` | Select review mode |
| `--format` | `json\|sarif\|text` | Report output format |
| `--policy` | `name` | Apply a named house style policy |
| `--rules` | `list` | Restrict to comma-separated rule categories |
| `--local-only` | none | Force local checks, block cloud calls |
| `--fail-on` | `error\|warn` | Exit nonzero when issues meet severity |
| `--output` | `path` | Write report to a file instead of stdout |

```bash
langtool-cli --input "C:\Docs\Report.docx" --mode batch --format sarif --policy house --fail-on error --output report.sarif
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Review completed, no blocking issues |
| `1` | Issues found at or above `--fail-on` severity |
| `2` | Invalid arguments or unreadable input path |
| `3` | Rule pack or policy load failure |
| `4` | Cloud backend unreachable while enabled |

## Troubleshooting

### Suggestions do not appear in Word or Outlook

The Office bridge is not attached, so inline proofing never fires.

1. Confirm `LangtoolBridge.exe` is running in Task Manager.
2. Check `%PROGRAMDATA%\Langtool\bridge.json` for a port conflict with other add-ins.
3. Restart Outlook or Word after the bridge starts, add-ins load on launch.
4. Run the installer repair to re-register the Office add-in entry.

### Cloud review fails with backend unreachable

Hybrid mode cannot reach the proofing endpoint, and batch runs exit with code 4.

1. Verify the corporate proxy allows the endpoint listed in `settings.json`.
2. Set `cloud.enabled` to `false` or pass `--local-only` to keep working.
3. Confirm TLS inspection is not stripping the client certificate.
4. Check `%LOCALAPPDATA%\Langtool\Logs\` for the failing host and status code.

### Global hotkey does nothing

`Ctrl+Alt+L` is swallowed by another application or the tray client is not running.

1. Confirm the tray icon is present and not in an exited state.
2. Rebind `hotkey.toggle` in settings to avoid conflicts with screen recorders.
3. Sign out and back in so the global hotkey registration refreshes.
4. Check `logging.level` at `debug` to see whether registration was rejected.

### Rule pack update loop

The client re-downloads the same rule pack after each restart.

1. Check free space on the drive holding `%PROGRAMDATA%\Langtool\RulePacks\`.
2. Pin `update.channel` to `pinned` to stop automatic pack refreshes.
3. Delete the partial pack folder and let the client re-download once.
4. Verify the machine clock is correct, signature checks fail on skew.

## FAQ

### Can a team share one house style policy across machines?

Yes. Place the policy file in `%PROGRAMDATA%\Langtool\policies\` via Group Policy or an image build, and every user on that machine inherits the severity and category overrides.

### Does Langtool Premium send document text to the cloud by default?

No. `cloud.enabled` defaults to `false`, and `--local-only` forces local checks even when a cloud backend is configured. Hybrid mode is the only mode that calls the backend by default.

### How do I ignore a rule only for one project folder?

Run `langtool-cli --rules` with an exclusion list in a wrapper script, or drop a project policy file that sets the category severity to `off` and apply it with `--policy` for that folder.

## Notes

Langtool Premium is a commercial product; Microsoft, Word and Outlook are trademarks of Microsoft Corporation. Rule pack behavior and defaults may differ between client versions, so confirm settings against the build you deploy.