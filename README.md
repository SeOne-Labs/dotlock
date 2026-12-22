<p align="center"><img src="assets/dotlock.png" width="88" alt="DotLock"></p>

<h1 align="center">DotLock</h1>

<p align="center"><a href="README.md">English</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.zh-CN.md">简体中文</a></p>

Manage environment variables in a local encrypted vault. Compare Development, Staging and Production before copying selected keys.

**[Download for Windows x64 · v0.5.0](https://github.com/SeOne-Labs/dotlock/releases/download/v0.5.0/DotLock_0.5.0_x64-setup.exe)**

> Unsigned installer. Verify SHA-256 against the release checksum. Automatic updates are disabled in this build.

[Releases](https://github.com/SeOne-Labs/dotlock/releases) · [Security](SECURITY.md) · [SeOne Labs](https://github.com/SeOne-Labs)

## Sponsor DotLock

[![Saweria](https://img.shields.io/badge/Saweria-FFB627?style=for-the-badge&logoColor=black)](https://saweria.co/xseone) [![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/xseone)

[Donate via Saweria](https://saweria.co/xseone) · [Buy Me a Coffee](https://buymeacoffee.com/xseone)

## Quick start

1. Create a vault with a unique master password of at least 12 characters. There is no password reset.
2. Choose **New project**, select Development and use **Import .env**. Start with the sample below. Import leaves the original file on disk.

   ```dotenv
   PORT=3000
   LOG_LEVEL=debug
   ```

3. Open **Compare**, then press **Ctrl+Shift+P** and choose **Sync variables**. Choose Staging, select PORT and review the change before confirming. Production stays unchanged.
4. Use **Version history** to undo a change. The encrypted history retains up to 100 variable changes per project, including old values. **Ctrl+L** locks the vault.

## Backup and recovery

Choose **Encrypted backup** and move the .age copy from Downloads to safe storage. Test **Restore encrypted backup** in an empty profile using the password from the time of backup. Restore will not overwrite an existing vault.

> Clipboard history can retain copied values. DotLock has not undergone an independent security audit. Use test data first.

## CLI

The CLI prompts for the master password independently of desktop device verification. Replace Demo with your project name. The check command returns 1 for missing keys. Export prints names with empty values. Run passes values to the child process and its descendants. Use only trusted programs.

```sh
dotlock diff --project Demo --env development --to staging
dotlock check --project Demo --env staging --to production
dotlock export --example --project Demo --env development
dotlock run --project Demo --env development -- node server.js
```

## MCP

Choose **Export schema** and save the JSON array of names as schema.json. Review it before sharing. Configure a stdio client with the executable and arguments below. Replace both paths with absolute paths.

```json
{
  "mcpServers": {
    "dotlock": {
      "command": "/path/to/dotlock",
      "args": ["mcp", "/path/to/schema.json"]
    }
  }
}
```

`list_keys` · `missing_keys`

The tools read a static list. Export again after renaming keys. Never pass a vault or .env file to MCP. Key names may disclose project details.
