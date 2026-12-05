# Destination Popups

Popups for destination cards are generated dynamically from JSON files.

- **Logic:** `js/dynamic-popups.js` (no need to edit for content changes)
- **Content:** JSON files in the `API` folder

## Add or edit a popup

To add a new popup or edit an existing one, make changes in the JSON files inside the `API` folder.

- **Edit:** find the destination in the JSON file and change the values.
- **Add:** copy an existing entry, paste it as a new one, and update the values.

## Linking a card to a popup

Each destination card has a `data-popup-trigger` attribute. Its value must match the unique `id` of the popup in the JSON file.

```html
 <button type="button" role="button" class="content-category__slide-wrapper" data-popup-trigger="your-popup-id">
```

When adding a new popup, use a new unique `id` in the JSON file and put the same value in the card's `data-popup-trigger` attribute.

## Notes

- Keep the JSON structure and field names unchanged, only edit the values.
- Make sure the JSON is valid (commas between entries, no trailing comma, text in double quotes).
- Every popup `id` must be unique.