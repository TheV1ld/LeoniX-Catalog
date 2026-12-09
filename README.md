# LeoniX Mod Catalog

Public metadata for [LeoniX Launcher](https://github.com/TheV1ld/LeoniX-Launcher). The client reads `catalog.json` directly from GitHub. No account, API token or dedicated catalog server is required.

The initial catalog is empty. Only submit mods you own or have permission to distribute. Upload the DLL in your repository's GitHub Releases, then add an entry in `mods` with a pull request:

```json
{
  "id": "author.example-mod",
  "name": "Example mod",
  "description": "What the mod does.",
  "version": "1.0.0",
  "author": "Author",
  "api": "thevild-v1",
  "download": "https://github.com/OWNER/REPO/releases/download/v1.0.0/mod.dll",
  "sha256": "REPLACE_WITH_64_HEX_SHA256_DIGEST",
  "logo": ""
}
```

Supported APIs: `thevild-v1` and `leonix-hot-v1`, Windows x64. Logo is optional and should link to a PNG or JPG hosted on GitHub. Unsupported DLLs can be stored in the launcher's library but cannot be enabled. Dependencies and asset bundles are not installed automatically in this version.

Use the launcher's **Publish a mod** tab to prepare a DLL and entry JSON. It performs no automatic upload. Catalog updates must preserve `schemaVersion: 1`, unique stable IDs, valid HTTPS GitHub URLs and correct SHA-256 checksums.

TheVild — founder. Knoxeer — co-founder. [Telegram @LeoniX_VI](https://t.me/LeoniX_VI).
