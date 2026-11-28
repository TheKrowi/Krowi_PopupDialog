# Spec: Blizzard's popup edit box stays digits-only after the number box
Intent: [intent.md](intent.md). Status: accepted

## Requirements
1. After `ShowNumericInput`'s box closes in any way (Accept or Cancel clicked, Enter, Escape, hidden by Blizzard or another dialog), the edit box of the frame it used is not numeric (`IsNumeric()` false).
2. After either dialog closes in any way, that edit box has no letter limit from the library (`GetMaxLetters()` 0, the template's default).
3. While the number box is shown it still takes digits only, up to the length of `Max`, and the callback still runs only for a number in range; the link dialog still refills its link.
4. Both calls keep their signatures; one code path for every client; the LibStub minor goes from 0 to 1.

## Root cause
`Krowi_PopupDialog.lua:83` sets `editBox:SetNumeric(true)` in the number dialog's `OnShow`; only `EditBoxOnEnterPressed` (:96) and `EditBoxOnEscapePressed` (:104) set it back. A click on Accept or Cancel runs `StaticPopup_OnClick`, which hides the frame without either. Blizzard never calls `SetNumeric` on the dialog edit box: `GameDialogMixin:SetupEditBox` (wow-ui-source `live/Interface/AddOns/Blizzard_StaticPopup_Game/GameDialog.lua:205-227`, the same in `classic`, `classic_anniversary`, `classic_era` and `forever`) sets the letter limit only when the dialog has `maxLetters`, and `StaticPopup_OnHide` (`live/.../Blizzard_StaticPopup/StaticPopup.lua:614-643`) clears only the text. So the next dialog shown on that frame inherits digits-only, and a dialog without `maxLetters` inherits our letter limit (`Krowi_PopupDialog.lua:27,39,84`). The edit box template sets no `letters` (`GameDialog.xml:201`, `forever` :210, and `AutoCompleteEditBoxTemplate`), so its default limit is 0, none.

Among Blizzard's own dialogs every edit box dialog but `GOSSIP_ENTER_CODE` sets `maxLetters` (scan of live `GameDialogDefs.lua` and `Mainline/GameDialogDefs.lua`), so the letter limit leak reaches mostly other addons' dialogs; the digits-only leak reaches all of them, Blizzard's `DELETE_GOOD_ITEM` confirmation ("type DELETE") first.

Reproduction: recorded in game before the fix (Verification, step 1).

## Design
Give both dialog entries an `OnHide(dialog)` that resets the edit box (`dialog.editBox or dialog.EditBox`): `SetNumeric(false)` for the number box and `SetMaxLetters(0)` for both. `StaticPopup_OnHide` calls `dialogInfo.OnHide` on every hide of the frame (live `StaticPopup.lua:626-629`; `classic`, `classic_anniversary`, `classic_era` :594-595; `forever` :643-644), which covers every close path in requirement 1, before Blizzard clears the text. The `SetNumeric(false)` lines in the Enter and Escape handlers (:96, :104) are then redundant and go. `OnShow` runs from the frame's own `OnShow` script (`GameDialogMixin:OnShow` → `StaticPopup_OnShow`, live `GameDialog.lua:692-693`, `StaticPopup.lua:581-586`), so when the frame comes back after its parent was hidden (Alt+Z), the number box is set up again (requirement 3).

## Options considered
1. **(Recommended) Reset both dialogs on hide:** digits-only off for the number box, letter limit off for both. The player can type letters again in every dialog after either box, on every client. Two small `OnHide` functions.
2. **The number box's digits-only setting only:** the agreed item at its narrowest. Fixes the "DELETE" box and every Blizzard dialog; the link dialog's and the number box's letter limits still cut later addon dialogs without a limit of their own (and `GOSSIP_ENTER_CODE`).
3. **The library's own frame** with its own edit box instead of Blizzard's `StaticPopup` frames: also removes the `shownDialogFrames` taint in Known debt (a Blizzard dialog shown while ours is open runs its accept tainted), but changes how both dialogs look on every client and is a much larger change. Offered as its own work item, not this one.

## Areas of concern
- **Taint and secret values:** the reset runs inside `StaticPopup_OnHide`, which runs tainted for our dialog anyway (its `which` is ours and the dialog was shown from addon code); it calls only widget methods on the edit box and writes no field. The new case: an exclusive Blizzard dialog hiding ours now runs our `OnHide` within its show path; the taint reviewer checks it. No secret values.
- **Clients:** the five clients the TOC lists share `Blizzard_StaticPopup` and `GameDialog`; source checked in all five branches.
- **Blizzard API changes:** `SetNumeric`, `SetMaxLetters`, `IsNumeric` and `GetMaxLetters` exist on every client (live `SimpleEditBoxAPIDocumentation.lua`); nothing deprecated.
- **Other addons:** they gain the fix; an addon that relied on our leftover settings does not exist knowingly.
- **Saved variables and migrations:** none.
- **Localization:** no new strings.
- **Embedded libraries:** this is the library; minor 0 → 1; the consumers pick it up with a submodule bump after its release (separate commits in each).
- **Player-facing text:** a changelog line for addon authors under 2.1.

## Verification
No suites in this repo; the test runs through Krowi_ExtendedVendorUI (`CLAUDE.md`, Testing in game), on Retail and Mists Classic, in a client the kit started:
1. Before the fix, with the library's `main`: open the number box (`/run` calling `ShowNumericInput`, the frame noted with `StaticPopup_FindVisible`), click Cancel with the mouse, print `IsNumeric()` and `GetMaxLetters()` on that frame's edit box (expected `true` and the length of `Max`, 2 for 99), and the same after a click on Accept. Then the link dialog, closed with its button: `GetMaxLetters()` is the link's length.
2. After the fix (minor 1, printed from `LibStub` in game to prove the tested copy is in use): the same steps print `false` and 0 each time, and also after Enter and Escape; the number box still refuses letters while shown; `Read-GameErrors.ps1` shows no new row.
3. `krowi:taint-reviewer` on the diff, with the exclusive-dialog case above.

## Decision
2026-11-28, Krowi: option 1, "Reset both on hide", both dialogs reset on every close. The library's own frame stays a separate item (Known debt). Krowi also chose to open a GitHub issue: #4.
