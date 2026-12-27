# Cavida Lib 3.43.14

Test release for FiveM validation. Requires cavida_bridge 1.13.5 or later and its SQL storage.

- Fix input dialogs that stopped rendering when a field had no label. Use its placeholder or field number instead.
- Preserve field order and validation, handle empty option lists and cancel invalid dialogs without trapping focus.
- Ignore malformed radial menu updates and keep the active menu usable.
- Register interface settings in Cavida Beheer and use the framework selected by Cavida Bridge.
- Store language and notification preferences in SQL, preserve legacy values and reject stale saves.
- Remove development commands and preview code from the installed resource.

Back up the existing resource and databases. Install the complete cavida_lib folder and restart the server with oxmysql and the framework available before cavida_bridge. Check the original dialog in game before production use.
