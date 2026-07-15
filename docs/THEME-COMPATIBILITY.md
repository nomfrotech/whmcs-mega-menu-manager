# Theme Compatibility

WHMCS Mega Menu Manager supports several integration approaches so it can work with default and custom client-area themes.

## Native WHMCS navigation

Recommended when the theme renders the normal WHMCS primary and secondary navigation objects. This preserves the theme's existing menu markup and styling while allowing the addon to manage menu content.

## Direct managed output

Use when the addon should render the complete managed navigation through the client-area output flow.

## CSS selector mounting

Use a stable selector when a custom theme contains its own navigation container and does not expose a suitable native placement. Selectors should target a unique, durable wrapper rather than a class likely to change during theme updates.

## Smarty placement

Theme developers can use the supported Smarty output variable for precise placement in a template. Keep custom template changes documented so they can be reapplied or reviewed after theme updates.

## Testing checklist

- Guest and authenticated-client views.
- Desktop, tablet and mobile assignments.
- Menu keyboard and pointer interaction.
- Long translated labels.
- Nested links and promotional content.
- Theme updates and cache clearing.
- Browser console errors and conflicting scripts.

Custom theme work that requires private code or access should be handled through the official support channel rather than public GitHub Issues.
