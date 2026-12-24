# Tokens Train

**English** · [Русский](./README.ru.md)

Sync Figma variables and CSS custom properties in both directions. If a designer changes a color in Figma and a developer changes a radius in CSS, you can keep both edits in one review. Choose which value to use for each token or skip it.

**[Download Tokens Train Local for Windows (.exe)](https://github.com/osvalduix/tokens-train/releases/latest/download/Tokens-Train-Local.exe)** · [Releases and checksums](https://github.com/osvalduix/tokens-train/releases) · [Changelog](./CHANGELOG.md)

> **The Tokens Train plugin is not yet available in Figma Community.** We'll add the link here when it launches. The Windows app requires the separate Figma plugin to compare variables.

[Privacy](./PRIVACY.md) · [Security and access revocation](./SECURITY.md) · [Support](https://github.com/osvalduix/tokens-train/issues)

## Quick start

Open a Figma file with local variables. Select **Generate CSS**, review the preview and download `tokens.css`. Change a value in a copy and select **Local file → Open CSS**. Choose which way to sync each difference. The original file on disk stays untouched.

## Choose a workflow

| Workflow | What you need | How it works |
| --- | --- | --- |
| Export CSS | Plugin only | Copy or download CSS without a GitHub account. |
| Manual import on macOS or Windows | Plugin only | Compare a copy and download your CSS edits as a separate file. |
| Live comparison on Windows | Plugin and **Tokens Train Local (TTL)** | Changes appear automatically. You confirm writes. |
| GitHub | Plugin only | Read CSS from a branch and commit updates. Auto-sync is optional. |

Tokens Train matches local Figma variables to CSS custom properties and flags conflicts. TTL gives the plugin access to one CSS file you select. Local workflows require no GitHub account.

## Install the plugin

If you already have a development build, load it in Figma Desktop.

1. Extract the archive to a permanent folder. Keep `manifest.json`, `code.js` and `ui.html` together.
2. Choose **Plugins → Development → Import plugin from manifest…** and select `manifest.json`.
3. Open a file with local variables and choose **Plugins → Development → Tokens Train**.

## Work with a file manually

Open a UTF-8 CSS file up to 1 MB. Reopen it after saving changes on disk. When sending Figma values to CSS, download the updated copy and review it before replacing your original. When sending CSS values to Figma, the plugin updates existing variables.

## Connect the optional Windows app

1. [Download TTL for Windows](https://github.com/osvalduix/tokens-train/releases/latest/download/Tokens-Train-Local.exe) and run `Tokens-Train-Local.exe`. No installation or administrator privileges are required.
2. Click **Select CSS…** and choose a file such as `tokens.css`.
3. Click **Generate code** and copy the single-use code. It expires after five minutes.
4. In the plugin, open **Local file**, paste the code and click **Connect**. Check the file path. TTL accepts up to 4,096 CSS edits per write.
5. Save a change in your editor or edit a Figma variable. With the tab open, the list refreshes about every 1.5 seconds. Click **Compare** to check immediately.

TTL starts in read-only mode. To write Figma values to disk, enable **Allow token writes until I quit the app** after pairing. On restart, TTL remembers the file and pairing but resets write access.

## Try a comparison

Create a number variable named `radius/card` in Figma and set it to `18`. Give it a different value in a test CSS file.

```css
:root {
  --radius-card: 24px;
}
```

Choose an action for `--radius-card`.

| Action | Result after confirmation |
| --- | --- |
| **Figma → CSS** | CSS gets `--radius-card: 18px;`. |
| **CSS → Figma** | The Figma variable `radius/card` becomes `24`. |
| **Skip** | Both values stay unchanged. |

Review the counts and confirm your choices. All rows start skipped in manual review. If both sides changed the same token since the last match, the plugin flags a conflict so you can choose the source.

## Connect GitHub

1. Open **GitHub**. Enter the repository as `owner/repo`, a branch and a path relative to the repository root, such as `src/styles/tokens.css`.
2. Public files can be read without a token. For private files, provide a token with read access to repository contents and enable **Use this token for reading too**.
3. To commit, create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) scoped to the selected repository with **Contents → Read and write**. Paste it into the plugin. It stays in memory for this session only.
4. Click **Compare**, choose directions and click **Apply**. The plugin commits CSS changes to the selected branch. Try a separate branch first.

> **GitHub auto-sync** becomes available once all values match. While the plugin is open, it can update Figma variables and create commits automatically. Clear the checkbox or close the plugin to stop it.

## Prepare your tokens

- The plugin updates existing `COLOR` and `FLOAT` variables. It does not create, delete or rename tokens.
- In **Web Code Syntax**, use `var(--radius-card)` or `--radius-card`. If left blank, spaces and slashes in variable names become hyphens.
- Supported values include HEX colors with or without alpha, numbers, `px` and simple `var(--token)` references. The plugin does not convert `rem`, `calc()` or gradients.
- For a single theme, use `:root` and leave the dark theme field blank. For **Light** and **Dark** modes (also **Светлая** and **Тёмная**), enter the exact dark selector from your CSS, such as `[data-theme="dark"]`.
- Use UTF-8 files up to 1 MB. For TTL, select a regular file on a local fixed drive without symbolic links.

## Connection and updates

- A **green dot** means TTL responded. If disconnected, check that TTL is running and the correct file is selected.
- **Update TTL** downloads the new version. Quit the old version from the system tray and run the download. Closing the window minimizes it to the tray.
- **Disconnect** revokes access when TTL 0.8.2 or later is running. If you get no confirmation, retry or use **Revoke access** in TTL.
- **CSS errors** appear on the affected token. Fix the value in your editor or restore it from Figma when available.

TTL listens only on this computer at `127.0.0.1:47832`. The paired plugin receives the full path and contents of the selected CSS file. Keep tokens in a separate file. The Windows build is unsigned. Verify its SHA-256 against the [latest release](https://github.com/osvalduix/tokens-train/releases/latest).
