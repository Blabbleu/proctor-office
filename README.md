# Proctor Office for Hermes Desktop

Desktop distribution of Proctor Office **1.1.1**. This repo contains the ready-to-load `plugin.js`, including its third-party notices, and no gateway backend or job data. The matching `proctor-office` backend must already be installed and enabled on your selected Hermes gateway.

## Install or switch from the ZIP

In Hermes Desktop, open **Capabilities → Plugins → Install from Git** and enter `https://github.com/Blabbleu/proctor-office`. Select **Desktop**. If the ZIP version already exists, allow replacement of **proctor-office**. This is a public download; no GitHub token is needed. Your gateway still controls access to job data and actions. No gateway reinstall is needed.

Install link: `hermes://plugin/install?repo=Blabbleu/proctor-office&force=1`.

For future builds use the update action if your Desktop version offers it for this plugin, or reopen the same install link and confirm replacement. New commits on `main` are the distribution source. Gateway and Desktop releases are separate. The editable source, gateway backend, and tests live in [the main Proctor repository](https://github.com/Blabbleu/Proctor/tree/main/addons/proctor-office).
