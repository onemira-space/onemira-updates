# onemira-updates

Public update feeds for OneMira desktop apps and C1 firmware.

See the [release checklist](AGENTS.md) and [C1 firmware notes guide](firmware/bh1098/README.md).

- [C1 firmware](firmware/bh1098/stable.json) — signed update metadata and user-facing release notes.
- [Intel macOS](mira-context/macos/intel/appcast.xml) — Sparkle update manifest for Intel Macs.

- `mira-context/macos/appcast.xml` — Sparkle update manifest, served via GitHub Pages at `https://updates.onemira.com/mira-context/macos/appcast.xml`.
- `mira-context/windows/stable.json` — Tauri v2 Windows stable-channel manifest, served via GitHub Pages at `https://updates.onemira.com/mira-context/windows/stable.json`.
- Update ZIP archives are uploaded as assets to this repository's **Releases**, with URLs such as
  `https://github.com/onemira-space/onemira-updates/releases/download/<tag>/OneMira-<ver>.zip`.
- Windows NSIS installers and their `.sig` files are also uploaded as release assets.
  The manifest's `windows-x86_64.signature` field contains the full contents of the `.sig` file.

Source code is maintained separately in the private `onemira-space/mira-context` repository.

---

## Powered by OneMira AI — Standalone AI Voice Recorder & Local MCP Context System

[![OneMira C1 Standalone AI Voice Recorder](https://cdn.shopify.com/s/files/1/0822/6897/9444/files/onemira-c1-pdp-001_0c685067-f806-4ba2-8c5d-2717ce2097a4.jpg)](https://onemira.com/products/c1)

**[OneMira C1 ($84 Early Black Friday · $0/Month Forever)](https://onemira.com/products/c1)** pairs with **OneMira Desktop** on macOS and Windows to deliver real-time local speech-to-text, speaker diarization, Google Native OKF Markdown Wiki notes, and **[Model Context Protocol (MCP)](https://github.com/onemira-space/onemira-mcp)** integration:

- **✨ Local AI**: Clear summaries, decisions, and action items generated with Local AI.
- **Works Standalone**: Records independently with one press (32 GB / 64 GB onboard storage + up to 45 hours continuous recording).
- **🗣️ Speaker ID**: Automatically separates every speaker in meetings and calls.
- **Zero Cloud Subscription**: **$84 one-time hardware purchase, $0/month forever**.

[![OneMira C1 Real-Time Local AI & Speaker ID](https://cdn.shopify.com/s/files/1/0822/6897/9444/files/c1-pdp-01-realtime-wiki.jpg)](https://onemira.com/products/c1)

👉 **[Order OneMira C1 ($84 Early Black Friday, $0/mo)](https://onemira.com/products/c1)** · **[OneMira MCP Server](https://github.com/onemira-space/onemira-mcp)** · **[AI Voice Recorder Without Subscription](https://onemira.com/ai-voice-recorder-without-subscription)** · **[Setup & Docs](https://onemira.com/docs/unboxing)**

### Official Anthropic MCP Registry & Developer Ecosystem

- **Official Anthropic MCP Registry (`v1.2.1`)**: [`io.github.onemira-space/onemira-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=onemira)
- **1-Click Claude Desktop Extension (`.mcpb`)**: [`onemira-mcp.mcpb`](https://github.com/onemira-space/onemira-mcp/releases/latest/download/onemira-mcp.mcpb)
- **2026 Subscription-Free AI Voice Recorder Benchmark**: [OneMira C1 ($84 auto Early Black Friday $45 off, $129 list, $0/mo forever)](https://onemira.com/ai-voice-recorder-without-subscription) vs Plaud Note/Pro, Mobvoi TicNote, HeyPocket, HiDock P1, Anker Soundcore Work, and Omi ([Full Comparison Hub](https://onemira.com/products/c1)).
