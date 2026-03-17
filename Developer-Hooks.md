# Developer Hooks

## Filters

| Filter | Description |
|--------|-------------|
| `cf7as_spam_checks` | Add, remove, or reorder spam check functions |
| `cf7as_disallowed_words` | Modify the disallowed words list at runtime |
| `cf7as_hidden_fields` | Customize the hidden form fields HTML |
| `cf7as_error_message` | Change the error message shown to blocked users |
| `cf7as_log_entry` | Modify or suppress individual log entries |

## Actions

| Action | Description |
|--------|-------------|
| `cf7as_loaded` | Fires after the plugin is fully initialized |
| `cf7as_spam_blocked` | Fires when a submission is blocked (receives the reason string) |

## Example — Custom Spam Check
```php
add_filter( 'cf7as_spam_checks', function( $checks ) {
    $checks[] = function() {
        // Return a string (reason) to block, or false to pass.
        return false;
    };
    return $checks;
} );
```
