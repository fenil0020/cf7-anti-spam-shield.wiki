# How It Works — 5 Layers of Protection

1. **Honeypot trap** — Adds a hidden field (`cf7as_hp_field`) that bots fill in but humans never see. JavaScript clears it on page load, so only automated submissions get caught.
2. **Time-based check** — Rejects submissions faster than a configurable threshold (default: 3 seconds). Bots submit instantly; humans don't.
3. **Rate limiting** — Blocks IPs exceeding a configurable number of submissions per hour (default: 5).
4. **URL limiting** — Rejects messages with more than a configurable number of URLs (default: 2).
5. **Disallowed words** — Blocks submissions containing known spam phrases plus your custom word list.

### Additional
- Optional Cyrillic character blocking
- Works alongside reCAPTCHA, Akismet, etc.
- No external API calls — everything runs locally
