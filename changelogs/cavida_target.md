# cavida_target 1.6.0 (Test Release)

- Replace the connector, decorative borders and extra headers with a single menu sized to its actions. Show a short key prompt for a single action.
- Open the eye on target acquisition and blink once when the pointer takes focus. Keep the eye still during selection and respect reduced motion.
- Show one selection and its position in compact mode. Right-click expands the list with the current selection intact.
- Hide proximity markers while the menu is open and restore the latest projected positions when aiming away.
- Honor the first pointer movement even with zero reported movement and keep search results usable when only one action remains.

Chromium layout, animation and interaction checks, Lua simulations and isolated MariaDB settings checks passed. FiveM in-game validation remains pending.

# cavida_target 1.5.0 (Test Release)

- Introduce an eye reticle, a linked selection indicator and two HUD layouts. Set the screen side, compact mode and scale from 85% to 135% in Cavida Beheer.
- Search action labels and descriptions with mouse focus. Restore the selected action when leaving search or returning from nested menus.
- Recover native controls after NUI focus loss and reject stale callbacks or actions removed during a pending interaction check.
- Reuse visible options and send only the new selection and menu revision when scrolling through an unchanged list.
- Expand the local library to 108 vector icons with 657 recognized names and support custom reticle icons via targeticon or targetIcon.

Local checks passed in Chromium, Lua 5.4 and an isolated MariaDB instance, including settings migration and an end-to-end NUI simulation. FiveM in-game validation remains pending.

# cavida_target 1.4.0 (Test Release)

- Redesign the interaction menu with a diamond reticle, a line to the active row, a single E keycap and 44 local vector icons.
- Keep the highlighted action and E in sync across mouse, wheel, Tab and arrow input. Support clicking the reticle after taking mouse focus.
- Clear stale actions in empty menus and reject delayed selection, back and close requests after a menu or focus change.
- Skip unchanged marker messages, reuse action rows and marker elements, and respect reduced motion and centrally managed accent colors.

Local Chromium checks, Lua 5.4 simulations and isolated MariaDB settings tests passed. FiveM in-game validation remains pending.

# cavida_target 1.3.1 (Test Release)

- Keep legacy CheckEntity interactions attached to the entity under the current aim and correct the installation documentation encoding.
- Make E, left-click and vehicle-context controls select the same action shown on screen, with stable option identities and focus-safe dispatch.
- Reduce option evaluation, world-pool scans and NUI traffic, and simplify proximity markers and action rows.
- Audit the ox_target, qb-target and qtarget public export contracts, add bt-target aliases, and correct legacy entities, bones, zones, filters, callbacks and event payloads.
- Use Cavida Bridge for framework and inventory selection, add network entity cleanup and preserve centrally managed settings.

Local Lua runtime simulation and Chromium NUI checks passed. FiveM in-game validation remains pending.

# cavida_target 1.2.6

- Besturingsexports zijn beschikbaar tijdens de opstart. De interactielus wacht op de gereedmelding.

# cavida_target 1.2.5

- De ox_target-registratie-exports voor zones en modellen zijn beschikbaar vóór SQL-gereedmelding, zodat ox_inventory ze tijdens initialisatie kan gebruiken.
- De centrale instellingenservice ontvangt de Target-standaardwaarden. De interactie-interface wacht op gereedmelding.

# cavida_target 1.2.4

- Blauwe standaardaccenten voor het interactiemenu. Bestaande opgeslagen kleurkeuzes blijven behouden.

# cavida_target 1.2.3

- Server- en clientinitialisatie wachten op gereedmelding van Cavida Bridge, centrale instellingen en SQL.
- Eigen Cavida-afhankelijkheden en SQL-initialisatie worden gecontroleerd voordat de resource gereed wordt gemeld; bestaande gegevens blijven behouden.

# cavida_target

## 1.2.2

- Centrale registratie van target- en interactieinstellingen.
- Instellingen registreren automatisch in Cavida Beheer op Cavida Desktop.
- Centrale persistente instellingen met serverautorisatie, revisiecontrole en migratie van bestaande waarden.
- Geen handmatig te bewerken configbestanden meer; wijzigingen gelden na resourceherstart.

Lokale controles uitgevoerd. Live FiveM-tests zijn voor deze release op expliciet verzoek overgeslagen.

## 1.2.1

- Execute the selected target action with E, alongside the existing left-click selection.
- Support E while the menu has mouse focus and prevent repeated keyboard activation.
- Suppress native pickup/context controls while targeting; preserve floating markers and wave animations.

## 1.2.0

- Add subtle Cavida wave animations to the active reticle and gently floating proximity markers.
- Position entity markers above model bounds and follow moving targeted objects, vehicles and peds.
- Preserve marker identities across updates and support animation settings and reduced motion.

## 1.1.0

- Replace the large interaction panel with compact floating action rows beside a small diamond reticle.
- Remove the title, counters, distance badge and persistent control banners from the target UI.
- Use subtle proximity dots and a configurable mint accent while retaining existing target exports and interaction behavior.

## 1.0.2

- Register ox_target, qb-target and qtarget compatibility exports before loading the interaction runtime.
- Prevent duplicate export handlers when runtime control exports are added.
- Correct installation order: start cavida_bridge and cavida_target before ox_inventory, the framework and target consumers.

## 1.0.1

- Filter invalid world-geometry and streaming entity handles before reading models.
- Catch model-native failures so they do not terminate the target loop.
- Reset raycast state when closing so repeated Alt activations start cleanly.

## 1.0.0

- New Cavida interface with proximity dots, compact action menu, scroll selection and optional mouse control.
- Compatibility providers and export aliases for ox_target, qb-target and qtarget.
- Zones, entities, models, bones, conditional actions, consumer cleanup and central version registration through cavida_bridge.
