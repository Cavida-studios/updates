# Cavida Admin 1.30.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Remove an individual item or a full stack from a selected inventory slot.
- Check the player, slot, quantity and item metadata before removal and refresh changed selections.
- Add the separate staff permission for item removal and record the slot and quantity in the SQL audit log.

Install the complete resource and verify slot removal with the installed inventory provider.

# Cavida Admin 1.29.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Inspect a player’s inventory directly from the online roster and resume the same screen when the inventory closes.
- Search players by job or character name and see character portraits and job labels in the roster.
- Browse assigned and available jobs side by side with grade and duty controls.
- Show job, VIP and case shortcuts in the player profile and suggest inventory items by name for the owner.

Install the complete resource and verify inventory focus and job changes in game.

# Cavida Admin 1.28.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Open the selected player’s native NextGen inventory in inspection mode with a separate staff permission.
- Choose jobs and grades from the framework catalog and display the active job and duty status.
- Show character names and Discord portraits on the online roster with initials as a fallback.
- Keep the online count consistent with the displayed roster.

Install the complete resource and verify the native inspection panel with the installed NextGen version.

# Cavida Admin 1.27.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Add confirmed inventory clearing and owner-only item grants for online players.
- Manage jobs, grades and duty status through AV Multijob with separate staff permissions.
- Show VIP status and token balances and restrict AV VIP changes to the owner.
- Record player actions in SQL and migrate administration settings to Cavida Beheer.

Install the complete resource and verify startup with cavida_admin_status. Check the linked inventory, job and VIP resources in game.

# Cavida Admin 1.25.1

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Initialize central settings from the existing server entry point so a stale 1.24.0 manifest cannot skip the settings module.
- Retry delayed SQL connections and bridge startup, and check staff access before opening the free camera.
- Wait briefly for dashboard reads and phone access without queuing writes during startup.
- Add the console-only cavida_admin_status command to report the loaded manifest, server code, database and settings state.

Install the complete resource including fxmanifest.lua. Run `refresh` and `ensure cavida_admin`, then verify both versions and startup state with `cavida_admin_status`.

# Cavida Admin 1.25.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later.

- Bring urgent, unassigned and personal tickets, team chat and duty status together in a compact workspace.
- Add exact number filters, keyboard search and paginated phone lists. Preserve drafts and reject stale responses when navigation or permissions change.
- Group nearby players on the live map and keep the selected player in focus when returning from a profile.
- Reduce free camera projection work, limit overlapping labels and recheck targets before moving or removing vehicles.
- Batch presence writes, separate staff suggestions from permission checks and prevent repeated console diagnostics from filling the live feed.
- Protect ticket transfers and refund records against conflicting changes and use a consistent time zone for staff shifts.
- Move server options to Cavida Beheer, retain existing settings during migration and register again after bridge or laptop restarts.

Review migrated settings in Cavida Beheer and restart cavida_admin to apply edits. Existing database records remain in place.
