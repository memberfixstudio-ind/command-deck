# Changelog

## Unreleased

- The highlighted result and the palette panel now stay visible in Windows High Contrast and other forced-colour modes, which remove box-shadows and backgrounds.
- Content search results now show the post type's readable name (for example "Course" or "Membership") instead of its internal slug such as `sfwd-courses`.
- The palette script now loads with the `defer` strategy instead of blocking the parser, and its settings tag is printed with `wp_print_inline_script_tag()` so a Content Security Policy plugin can add a nonce to it.
- The Recent list now ignores malformed or non-http(s) entries in browser storage, so corrupted data can no longer break the palette when it opens.
- Actions added through `command_deck_actions` without a `group` now land under "Actions" instead of rendering an empty group heading, and a non-string `keys` value is ignored instead of breaking the search.
- Screen readers now hear how many results a search found (or that nothing matched), announced once typing and searching settle, using `wp.a11y.speak()`.
- A slow search response for an earlier query can no longer appear under a newer one, or after the palette has been closed and reopened; pending searches are now cancelled when you keep typing or close the palette.
- Pressing Enter to confirm a word in an input method editor (Japanese, Chinese, Korean) no longer opens the highlighted result; the palette ignores keys while a composition is in progress.
- Actions added through the `command_deck_actions` filter are now validated: entries without a title or URL are skipped, and URLs are run through `esc_url_raw()` so a `javascript:` link can't be opened from the palette.
- The "(no title)" label for untitled search results is now translatable.
- Translations are now loaded from the plugin's `languages` folder (`load_plugin_textdomain()` plus a `Domain Path` header), so the palette can be translated without relying on WordPress.org language packs.
