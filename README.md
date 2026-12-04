# MA3 Vibe for Claude: Windows computer

The plugin marketplace for **MA3 Vibe** on a **Windows computer**. MA3 Vibe lets Claude Code work on a grandMA3 show with you. It is a beta for invited testers. After installing, the console tools and the knowledge base need a sign-in and beta access.

## Other computers

| Your computer | Marketplace |
| --- | --- |
| Mac with an Apple chip | `ma3-pro-plugins/ma3-vibe-claude-mac-apple-silicon` |
| Mac with an Intel processor | `ma3-pro-plugins/ma3-vibe-claude-mac-intel` |
| Windows | `ma3-pro-plugins/ma3-vibe-claude-windows` |

On a Mac, the Apple menu → **About This Mac** says which: **Chip** Apple M…, or **Processor** … Intel.

## Install

In the Claude desktop app: **Plugins** → **Add** → **Add marketplace** → **Add from a repository**, enter `ma3-pro-plugins/ma3-vibe-claude-windows` and click **Sync**. Then install **MA3 Vibe** from the plugin list.

In a terminal:

```text
claude plugin marketplace add ma3-pro-plugins/ma3-vibe-claude-windows
claude plugin install ma3-vibe@ma3-pro-plugins
```

Then start a new Claude Code session and run `/ma3-vibe:connect`.

## What is here

`.claude-plugin/marketplace.json` and this file. The marketplace file names the current version and where its zip is downloaded from (`shop.ma3-pro-plugins.com`), pinned by the zip's SHA-256. Claude Code downloads the zip from there and checks it against the hash. The file is updated with each release.

More: https://shop.ma3-pro-plugins.com
