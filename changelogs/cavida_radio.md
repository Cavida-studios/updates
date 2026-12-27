# Cavida Radio 1.8.0

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later, SQL storage, ox_lib and pma-voice.

- Add an unassigned FiveM push-to-talk binding. Hold the chosen key to transmit on the current channel without opening the handset or holding F7.
- Keep the side button available and prevent one input from stopping another input or emergency voice.
- Register updates and administrator settings with Cavida Bridge 1.13.5. Manage radio settings and dispatch locations in Cavida Beheer.
- Store character preferences, unit settings, the audit log and recordings in SQL. Preserve legacy files and local values during migration.

Install the complete cavida_radio folder. Keep the existing configuration, KVP data and server recordings in place for the first import. Back up the database before upgrading. Restart cavida_radio after changing settings in Cavida Beheer.

The push-to-talk binding starts empty. Select a free key in the FiveM key bindings menu. Avoid double binding the native voice command. In-game voice validation is pending.
