Version 3 introduces a new baseline of WP 6.6. Anything which was deprecated by Gutenberg in WP 6.6 is still backward compatible and marked as @deprecated. Anything deprecated in WP 6.5 or earlier has been removed.

## Suggested Migration Process
1. Update site to WP 6.5.
2. Update this package to the latest version 2.*.
2. Convert all @deprecated items.
3. Update this package to version 3.*.

## Removed Items:
1. `useSelect` without specifying `deps`.
2. `RichText.multiline`
3. `RichText.onSplit`
4. `colorOptions` in favor of `Array<ColorOption>`.
5. `CheckboxControl.heading`.
6. `ColorPicker.defaultValue`.
7. `PopoverProps.anchorRef` use `anchor`.
8. `PopoverProps.getAnchorRect` use `anchor`.
9. `PopoverProps.isAlternate` use `variant`.
10. @wordpress/components `ServerSideRender` use `@wordpress/server-side-render`.
11. `select('core').getAuthors`.
12. `select('core/editor').getBlockIndex`.
13. `select('core/editor').getBlocks` use 'core/block-editor'.
13. `select('core/editor').getSelectedBlockClientId` use 'core/block-editor'.






