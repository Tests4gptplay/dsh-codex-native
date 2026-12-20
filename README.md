# Codex Native for DSH

Use your ChatGPT account to work with Codex models inside DeepSeek Harness. Chat, share images, use tools and skills, and continue longer tasks without leaving DSH.

[简体中文](README.zh.md) · [What's new in 0.2.5](RELEASE_NOTES.md)

## What you can do

- **Sign in and choose a model:** use your ChatGPT account, refresh the models available to it, and choose a model and thinking effort. New model choices and runtime updates are picked up when needed, without a separate manual update routine.
- **Chat and work with images:** send text and images, use DSH tools, and continue conversations with their earlier tool results and image attachments, including after a restart.
- **Carry out local tasks with permission:** connect Codex command and file-operation requests to DSH approval prompts. Approve an offered action once or reject it; the plugin does not silently grant lasting permission. Available actions still depend on your installed tools and sandbox settings.
- **Answer questions in the conversation:** select an option or enter your own answer. Your answer is sent back to the task and shown in chat without another send step.
- **Find and use skills:** search skills from local files and connected plugins, then read the instructions needed for the task. Choose DSH-managed discovery or the native skill catalog, and optionally set a skill-context budget.
- **Manage longer conversations:** use context compaction and overflow recovery, retain conversation continuity, and keep startup diagnostics out of replies and summaries. Explicit image/context settings remain under your control.
- **Check account usage:** query quota and Token history on demand, view daily totals and reference-period groups, and clear the displayed table before querying again. Consumption totals and the current context window are tracked separately.
- **Use familiar settings:** sign in or out, change native model settings, and use the bilingual interface with DSH's current theme.
- **Maintain a supported Windows screenshot helper:** view troubleshooting guidance and status, repair the supported known helper, release a selected stuck helper or roll it back. Repair and interruption require confirmation. This assists an installed Computer Use setup; it does not itself provide a desktop-control engine or fix every screenshot problem.

## Install or update

Current version: **0.2.5**. The fixed tag and installation package include runtime files; no build is needed.

**First installation (Desktop):** Open **Plugins → Add plugin** in the sidebar (or **Install a third-party plugin** in the arrow menu). Paste the complete line below into **Package name or address**, click **Install**, check the version and click **Enable now**.

```text
github:Tests4gptplay/dsh-codex-native#v0.2.5
```

**npm installation:** You can also enter `@tests4gptplay/dsh-codex-native@0.2.5` in **Package name or address**.

The matching unscoped package is `dsh-codex-native@0.2.5`. Both provide the same `codex-local` route; do not enable both at once.

**Automatic context capacity:** An explicit model `contextWindow` takes priority. Otherwise use capacity returned by App Server, then the exact matching default in the official `models_cache.json` under the same `CODEX_HOME`. The catalog is reread after model-list refreshes, so newly advertised models need no hardcoded name table. If neither official source provides capacity, configure it explicitly rather than relying on a guessed value.

**Updating:** Use the same dialog with the new versioned source above, verify the installed version and enable it. Retain existing settings and user files. If DSH reports that it is already installed or requires removal first, follow that message to remove only the plugin entry and install the new version; do not clear DSH data or manually delete plugin directories. Restart only when DSH asks you to; fully quit and reopen it, including the Desktop tray process.

After enabling, sign in through the plugin settings if needed and select a model in DSH. Updating does not require clearing account storage.

**Alternative package:** Paste this `.tgz` URL into the same **Package name or address** field, or download it and enter its full absolute path. No extraction is needed. The path must be on the computer running DSH.

```text
https://github.com/Tests4gptplay/dsh-codex-native/releases/download/v0.2.5/dsh-codex-native-0.2.5.tgz
```

**Web:** Run this on the computer hosting the service. Stop the corresponding Web profile before updating and restart it after success. Web and Desktop installations are separate.

```sh
dsh plugin --profile web add 'github:Tests4gptplay/dsh-codex-native#v0.2.5'
```

Alternatively, replace the source in the command with the `.tgz` URL above or the downloaded file's absolute path.

## Important limits

Approval prompts do not bypass the sandbox. Windows helper maintenance is Windows-only and supports a specific known helper version; read its guidance before applying a repair. Linux and macOS runtime selection is included, but this release does not claim new macOS live testing. See the [release notes](RELEASE_NOTES.md) for the verified scope and remaining test boundaries.

## More information

[Detailed setup](https://github.com/Tests4gptplay/dsh-codex-native/blob/main/docs/INSTALL.md) · [Configuration and engineering records](https://github.com/Tests4gptplay/dsh-codex-native/tree/main/docs) · [Source and issue reports](https://github.com/Tests4gptplay/dsh-codex-native)

Community integration; DeepSeek Harness is developed by DeepSeek and Codex by OpenAI. Original project and artwork attribution are retained in the [upstream MIT license](LICENSE-UPSTREAM-MIT), [project credits](https://github.com/Tests4gptplay/dsh-codex-native/blob/72b092f364c913722e2013de43878d22b35fc741/README.md#license-and-attribution), and the bundled Lobe Icons license. Reference-period dates use codex-reset.com announcements.

## 支持项目 / Support

[GitHub Sponsors](https://github.com/sponsors/Tests4gptplay) · [Ko-fi](https://ko-fi.com/kou392350) · [支付宝 / Alipay](https://github.com/Tests4gptplay/dsh-codex-native/blob/main/SPONSOR.md)

## Bundled recovery skill

[Windows Computer Use recovery](skills/windows-computer-use-recovery/SKILL.md). AI entry: `codex_computer_use_recovery(action="guide")`.

## License

The project's own work, where it has the right to relicense, is available under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Third-party material keeps its original license, and prior MIT releases retain their original terms. The imported baseline and reused upstream code remain [MIT](LICENSE-UPSTREAM-MIT).
