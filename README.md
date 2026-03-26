# Torn Mail Templates

A Tampermonkey userscript for Torn that adds mail template management to the compose page, plus mail shortcut buttons on the Advanced Search page.

## Installation

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Click the link below to install the script (or copy the link for Torn PDA and add as a remote script):

**[⬇️ Install Torn Mail Templates](https://raw.githubusercontent.com/GlasnostDev/torn-mail-templates/main/torn-mail-templates.user.js)**

Tampermonkey will open automatically and prompt you to confirm the installation.

## Features

- **Save & load templates** — store reusable subject/body combinations and load them with one click
- **Template variables** — use `{{@name}}` and `{{@xid}}` in templates; they resolve to the recipient's name and ID when loaded
- **Quick Send** — send button with a built-in 10-second cooldown timer
- **Recently messaged tracking** — mail icons on the Advanced Search page turn dark red if you've messaged that player recently
- **Export / Import** — back up your templates to a JSON file or restore them on another device
- **Mobile support** — enlarged touch targets and layout adjustments for mobile

## Template Variables

| Variable | Description | Example |
|---|---|---|
| `{{@name}}` | Recipient's display name | Glasnost |
| `{{@xid}}` | Recipient's player ID | 1844049 |

Variables are resolved when a template is **loaded**, not when saved, so the same template works for any recipient.

## Updating

The script checks for updates automatically via Tampermonkey. You can also trigger a manual check from the Tampermonkey dashboard.

## Author

Created by [Glasnost \[1844049\]](https://www.torn.com/profiles.php?XID=1844049). Xanax always appreciated 🙂
