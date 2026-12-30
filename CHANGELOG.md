# Dashboard Module

## v13.1.1 (2026-12-30)
 * Czech wording: "Dashboard" instead of "Nástěnka"

## v13.1 (2026-12-30)
 * [FEATURE] the module holds its own translation strings, with Czech added; update together with the Translation module v13.2, which no longer carries them

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5

## v9.0 (2022-05-18)
 * JabiruCMS on Laravel 9

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility

## v3.1.0
 * [ADDED] Created & loading a settings config file
 * [ADDED] No widget dashboard now used by default
 * [ADDED] Dashboard settings with welcome title and description
 * [ADDED] New welcome box displayed on the dashboard
 * [REMOVED] Gridstack (widgets) from overwritten dashboard. To enable again, set <code>dashboard..useViewNamespaces.resources</code> to <code>false</code>

## v3.0.0
 * [CHANGED] Making <code>WidgetServiceProvider</code> not deferred anymore

## v2.5.0
 * [ADDED] New Sidebar event handler class replacing the old <code>SidebarExtender</code> class
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section

## v2.0.0
 * [ADDED] Laravel 5.4 compatibility
 * [CHANGED] Using new more flexible way of handle permissions via middleware
