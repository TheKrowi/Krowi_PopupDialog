# Intent: Blizzard's popup edit box stays digits-only after the number box
Author: Claude, from the taint review of Krowi_ExtendedVendorUI's item level work (KEVU `docs/work/107-item-level/gates.md`, row of 2026-11-27, Krowi: "Separate work item"); already listed in this repo's `CLAUDE.md`, Known debt. Source: GitHub issue #4 (opened 2026-11-28 at the design gate). Status: accepted

## Problem
`ShowNumericInput` shows its number box on one of Blizzard's shared `StaticPopup` frames and switches that frame's edit box to digits only. It switches it back only when the player closes the box with Enter or Escape. After a click on Accept or Cancel the edit box stays digits-only, so the next dialog with an edit box on that frame takes no letters until a `/reload`: Blizzard's delete confirmation for a good item ("type DELETE"), a friend note, a pet or guild bank tab name, and other addons' text dialogs. The player sees a box that ignores their typing. The link dialog and the number box also leave their letter limit on the frame, which cuts text in a later dialog that sets no limit of its own (Blizzard's `GOSSIP_ENTER_CODE`, other addons' dialogs).

Today the number box is used only by Krowi_ExtendedVendorUI (options button: custom rows, columns, housing quantity), on every client; its item level work (#107) adds two more uses.

## Proposed outcome
Closing either dialog in any way leaves Blizzard's edit box as Blizzard set it up: letters allowed, no letter limit the library put there.

## Affected users and systems
Players of an addon that embeds Krowi_PopupDialog 2.0 and calls `ShowNumericInput` (Krowi_ExtendedVendorUI), on Retail, Mists Classic, TBC Anniversary, Classic Era and WoW Forever; the copy loaded first wins (Krowi_AchievementFilter's, when it is enabled), so the fix reaches players once the consumers embed the new release. Blizzard's `StaticPopup1..N` frames and any dialog shown on them after ours.

## Constraints
No Blizzard function, dialog entry or frame field replaced or written; the two calls keep their signatures (`Krowi_PopupDialog_2`). One code path for every client. Bump the LibStub minor.

## Open questions
None; answered at the design gate (spec, Decision).
