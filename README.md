# matter-drops

Release downloads for Matter Chain: the requester for Linux and Windows, its installers, and the
runtime with its code hash. No source lives here; each release names the commit it was built from.

## Install the requester

Linux and macOS:

```sh
curl -fsSL https://github.com/W-Industries-Luke/matter-drops/releases/latest/download/install.sh | sh
```

For a given release (testnet builds are pre-releases):

```sh
curl -fsSL https://github.com/W-Industries-Luke/matter-drops/releases/download/<tag>/install.sh | sh
```

Windows (PowerShell): download that release's `install.ps1`, then
`powershell -ExecutionPolicy Bypass -File install.ps1 -AddToPath`.

Each installer checks the download against the release's `SHA256SUMS` and refuses a mismatch, then
makes your key on your machine and shows its 24 recovery words. Your key never leaves your machine.

## Check a release

Every release lists its files with their SHA-256 and the runtime's blake2-256 code hash. The runtime
is reproducible: rebuilding it from the named commit gives the same hash.
