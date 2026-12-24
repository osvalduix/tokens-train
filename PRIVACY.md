# Tokens Train · Privacy

**English** · [Русский](./PRIVACY.ru.md)

This policy covers the Tokens Train Figma plugin and the optional Tokens Train Local (TTL) Windows app. You choose which features to use. We run no cloud service for processing files and use no built-in analytics, advertising trackers or automatic crash reports.

## Figma variables

The plugin requests local collections and variables in the current document, including names, IDs, keys, modes, values, references, scopes and CSS names from Web Code Syntax. It uses these to match variables and generate CSS. It does not request layer contents, images or your user profile.

Changes you apply to Figma become part of the open document and follow its sharing settings. Optional GitHub auto-sync can update Figma values and create commits while the plugin is open.

## CSS workflows

- **Generate CSS.** The plugin builds text in memory. Copying puts it on the system clipboard. Downloading saves it to your device. Generation requires neither a GitHub account nor TTL.
- **Open CSS manually.** The plugin reads the selected file's name and full contents into memory. It offers a new download for CSS changes and leaves the original untouched. Remove the copy in the plugin or close the plugin to end the session.
- **Local sync with TTL.** Over HTTP at `localhost:47832`, TTL sends the full file path, CSS contents, file version identifier, app version and write permission status to the plugin. While the connected local tab is open, the plugin periodically requests the file for comparison. To write changes, it sends selected replacements to TTL. Other modes may check whether a previously paired app is available without reading the CSS.
- **GitHub.** The plugin contacts `api.github.com` over HTTPS with your repository, branch and path. It downloads the entire CSS file for comparison. Writing sends the full updated file and creates a commit on the selected branch. Repository settings govern access to files and commit history. Keep secrets out of token files.

## Settings and credentials

The plugin uses Figma's local `clientStorage` for language, comparison settings, the last set of matching values and the TTL pairing key. Manual imports do not create a persistent comparison baseline for the copy. Other baselines can remain after disconnecting TTL and have no automatic expiration.

**GitHub tokens** stay in memory for the current plugin session. The plugin sends the token to GitHub in the authorization header for writes, authenticated reads and auto-sync. It never saves the token in preferences or sends it to TTL. Public CSS normally requires no token. Closing the plugin ends the session. To revoke the token, delete it in [GitHub settings](https://github.com/settings/personal-access-tokens).

**TTL** stores the path and pairing key in `%LOCALAPPDATA%\FlowCompanion\settings.bin`, protected by Windows DPAPI for the current user. The language preference lives separately in `settings.bin.lang`. The plugin stores its key in Figma's `clientStorage` without additional encryption by the plugin. Write permission resets when TTL quits. Closing the window minimizes TTL to the system tray.

The single-use pairing code expires after five minutes. When you copy it in TTL, the app asks Windows to exclude it from clipboard history and cloud sync. TTL tries to clear the code after 60 seconds or sooner after use if the clipboard has not changed. Third-party clipboard managers may keep their own history.

## Revoke access and delete data

1. Click **Revoke access** in TTL or **Disconnect** in the plugin while a compatible TTL is running. Check for confirmation. If TTL is unavailable, start it and retry. If you revoked access in TTL, also remove the invalid pairing in the plugin.
2. **Remove file** in TTL clears the selected path. To delete TTL settings, quit from the system tray and delete the settings files named above. This leaves the original CSS intact.
3. Delete unwanted downloads and clear your clipboard if needed. Manage Figma documents, client storage and repository data separately. Revoking credentials leaves commit history and previously saved documents in place.

## External services

After pairing, the plugin may check GitHub for the latest TTL release even when working only with local CSS. The update request excludes CSS, file paths, pairing codes, pairing keys and GitHub tokens. The download link opens GitHub. The optional tip link opens DonationAlerts in your browser. These services receive normal network information, including your IP address, and handle it under their own policies.

[Figma privacy policy](https://www.figma.com/legal/privacy/) · [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) · [DonationAlerts](https://www.donationalerts.com/)

## Contact

For data questions, use [project issues](https://github.com/osvalduix/tokens-train/issues). Never post keys, pairing codes, personal information or private project contents. For private matters, follow the [security reporting instructions](./SECURITY.md).
