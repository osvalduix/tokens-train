# Tokens Train · Security

**English** · [Русский](./SECURITY.ru.md)

## Report a vulnerability

If **Report a vulnerability** is available on the [Security tab](https://github.com/osvalduix/tokens-train/security), use it to send a private report through GitHub.

Otherwise, [open a public issue](https://github.com/osvalduix/tokens-train/issues/new) titled **Private contact requested**. Write only “I would like to contact the maintainer about a security issue.” Keep all details private and wait for the repository owner to provide a private channel.

In your private report, include the plugin and TTL versions, operating system, Figma client and observed impact. Remove credentials, pairing codes, usernames, paths and real project data from examples. Never send live settings files.

## What can access your data

- The plugin generates CSS and handles manual file copies without the Windows app.
- Use a fine-grained GitHub token scoped to the repository you need. Private reads require **Contents → Read**. Commits require **Contents → Read and write**. Test on a separate branch first. Auto-sync can commit changes without asking for each one.
- The optional Windows app listens only on the loopback interface. It works with one selected CSS file on a fixed local drive. The paired plugin receives the full CSS and file path. Keep tokens in a separate file free of confidential data.
- The single-use code and persistent pairing key are separate. Write permission lasts until TTL quits. Check it again after changing files or pairing again. TTL checks the file version before writing. Back up important data.
- The [privacy policy](./PRIVACY.md) explains storage and data transfers. Local settings also depend on the security of your Windows account and Figma client.

## If a credential is exposed

1. For GitHub, immediately revoke the token in [access settings](https://github.com/settings/personal-access-tokens), turn off auto-sync and review recent commits.
2. For local access, click **Revoke access** in TTL. **Disconnect** in the plugin also requests revocation from a running TTL 0.8.2 or later. Treat revocation as incomplete until confirmed. Quitting TTL stops the service but leaves the pairing in place.
3. Review your CSS and Figma document history. Pair again only on a trusted device.

## Verify a download

Download the app only from [project releases](https://github.com/osvalduix/tokens-train/releases). TTL 0.8.2 has no publisher signature. Compare the command output with the SHA-256 listed for your release. If they differ, do not run the file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Tokens-Train-Local.exe'
```

A matching checksum helps verify that the file matches the published copy. It does not establish the publisher's identity.
