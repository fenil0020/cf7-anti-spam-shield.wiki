# Installation

1. Upload the `cf7-anti-spam-shield` folder to `/wp-content/plugins/`
2. Activate the plugin through the Plugins menu in WordPress
3. Go to **Settings > CF7 Anti-Spam** to configure (optional — sensible defaults applied automatically)

## Requirements
- WordPress 5.5+
- PHP 7.4+
- Contact Form 7 (must be installed and active)

## Deploy via SSH (WP Engine)
```bash
cd /path/to/plugins && tar cz cf7-anti-spam-shield --exclude='.git' | \
  ssh {install}@{install}.ssh.wpengine.net \
  "cd /sites/{install}/wp-content/plugins && tar xz"

ssh {install}@{install}.ssh.wpengine.net "wp plugin activate cf7-anti-spam-shield && wp cache flush"
```
