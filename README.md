# Metaustral Agent

Metaustral Agent is a local desktop app that runs on your own machine and connects
to Metaustral Cloud to sync data pipelines, run scheduled jobs, and manage Transfer
Connections between your local databases and Metaustral.

This repository publishes the downloadable desktop installers only. It does not
contain source code.

## Download

Get the latest version for your operating system from the
[Releases page](https://github.com/Metaustral/metaustral-agent/releases/latest):

| OS | File |
|---|---|
| Windows | `MetaustralAgent-Setup-<version>.exe` |
| macOS | `Metaustral Agent-macOS.zip` |
| Linux | `MetaustralAgent-<version>-x86_64.AppImage` |

### First-time install notes

- **Windows**: the installer is not yet code-signed, so SmartScreen may show an
  "unknown publisher" warning. Click "More info" → "Run anyway" to proceed.
- **macOS**: the app is not yet notarized, so Gatekeeper will show an "unidentified
  developer" warning on first launch. Right-click the app → "Open" to proceed.
- **Linux**: after downloading, mark the AppImage as executable
  (`chmod +x MetaustralAgent-*.AppImage`) and run it directly — no installation step
  needed.

## Support

For questions or issues, contact Metaustral support or visit
[metaustral.com](https://www.metaustral.com).

## License

Copyright © Metaustral. All rights reserved. See [LICENSE](LICENSE).
