# Changelog

## 1.0.0
- Initial release
- Honeypot hidden field trap
- Time-based submission check
- IP rate limiting
- URL count limiting
- Disallowed word/phrase blocking
- Optional Cyrillic character blocking
- Spam log with statistics
- Settings page with tabbed interface
- Developer hooks and filters

## 1.0.1
- Fixed honeypot false positives: renamed field from `cf7as_website_url` to `cf7as_hp_field` to prevent browser autofill
- Honeypot starts with empty value instead of "placeholder"
- Uses `autocomplete="new-password"` for stronger autofill prevention
- Updated author name to Supple
