Version 3 introduces a new baseline of WP 6.6. Anything which was deprecated by Gutenberg in WP 6.6 is still backward compatible and marked as @deprecated. Anything deprecated in WP 6.5 or earlier has been removed.

## Migration Process
1. Update site to WP 6.5.
2. Update this package to the latest version 2.*.
2. Convert all @deprecated items.
3. Update site to WP 6.6.
3. Update this package to version 3.*.
4. Convert all @deprecated items (_Recommended_).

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
1. `select('core/edit-post').isEditorPanelEnabled`  use 'core/editor'.
2. `select('core/edit-post').isEditorPanelOpened`  use 'core/editor'.
3. `select('core/edit-post').isEditorPanelRemoved`  use 'core/editor'.
4. `select('core/edit-site').getCurrentTemplateNavigationPanelSubMenu`
5. `select('core/edit-site').getHomeTemplateId`
6. `select('core/edit-site').getPage`
7. `select('core/edit-site').getNavigationPanelActiveMenu`
8. `select('core/edit-site').isNavigationOpened`
9. `dispatch( 'core/edit-post').removeEditorPanel` use 'core/editor'
10. `dispatch( 'core/edit-post').toggleEditorPanelEnabled` use 'core/editor'
11. `dispatch( 'core/edit-post').toggleEditorPanelOpened` use 'core/editor'
12. `dispatch( 'core/editor').clearSelectedBlock`
13. `dispatch( 'core/editor').selectBlock` use 'core/block-editor' 
14. The entire '@wordpress/element' package.
15. `_x`
16. `_nx` 
17. `BlockClientId` use `CreateBlock` 







