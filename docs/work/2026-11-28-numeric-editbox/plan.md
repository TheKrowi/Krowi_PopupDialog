# Plan: Blizzard's popup edit box stays digits-only after the number box
Spec: [spec.md](spec.md). Status: done

## Files that change
- `Krowi_PopupDialog.lua` (tabs): minor 0 → 1 (`NewLibrary`, line 8); `KROWI_EXTERNAL_LINK` gets `OnHide = function(dialog)` that calls `SetMaxLetters(0)` on `dialog.editBox or dialog.EditBox`; `KROWI_NUMERIC_INPUT` gets an `OnHide` that calls `SetNumeric(false)` and `SetMaxLetters(0)` on it; the `editBox:SetNumeric(false)` lines in its `EditBoxOnEnterPressed` and `EditBoxOnEscapePressed` (96, 104) go.
- `_Packaging/Changelog.md`: a `## 2.1` entry (no date until release day), `### Fixed`: "The number input and link dialogs no longer leave Blizzard's popup edit box digits-only or with a letter limit after they close with the mouse." (for addon authors).
- `CLAUDE.md`: Known debt, the `ShowNumericInput` edit-box line (77) goes; Taint-sensitive areas (44) says the edit box is reset in `OnHide`; Architecture lists the `OnHide` reset.
- The TOC `## Version` stays 2.0 until the release (`krowi:release` sets it with the changelog); the `## Interface` line is the release's job too.

## Order of work
1. **Reproduce (before any code edit),** Retail, then Mists Classic, one client at a time, each started by the kit, with the installed 2.0 copies (byte-identical to `main`, checked 2026-11-28):
   - `/run` that opens `ShowNumericInput('KPD test', 1, 99, 5, print)`, stores the frame from `StaticPopup_FindVisible('KROWI_NUMERIC_INPUT')` in a global and prints the `Krowi_PopupDialog_2` minor from `LibStub`.
   - `-Capture`, `-Click` on Cancel; `/run` printing `IsNumeric()` and `GetMaxLetters()` of that frame's edit box; `-Screenshot` of the chat. Expected: `true 2`.
   - The same with Accept (expected `true 2`), and with `ShowExternalLink` closed by its button (expected the link's length).
   - The results go into the spec's Root cause, Reproduction.
2. Make the code change; the plugin's hook syntax-checks it with Lua 5.1.
3. Deploy the worktree into Krowi_ExtendedVendorUI's embedded copy on each client: `Deploy.ps1 -WhatIf -Client <c> -Destination "<client>\Interface\AddOns\Krowi_ExtendedVendorUI\Libs\Krowi_PopupDialog"`, then without `-WhatIf` (`WowAddons.md`, Closing the loop, 5). Minor 1 beats Krowi_AchievementFilter's minor 0 copy wherever it loads.
4. Rerun step 1's commands after `/reload`: minor printed as 1; `false 0` after Cancel, Accept, Enter and Escape; the link dialog `0`; the number box still refuses letters while shown (typing a letter into it). `Read-GameErrors.ps1` after the next `/reload`: no new row.
5. Changelog and `CLAUDE.md` edits; `krowi:taint-reviewer` on the diff, with the case of an exclusive Blizzard dialog hiding ours; `/code-review`.
6. `Get-ChangeClass.ps1`, PR against `main` with `Closes #4`.

## Risks
- **A peer redeploys Krowi_ExtendedVendorUI** during the run (two KEVU sessions are open): its deploy puts KEVU's own 2.0 copy back. Guard: print the minor in every post-fix check; a 0 means redo the deploy.
- **My deploy replaces only `Libs\Krowi_PopupDialog`** inside the installed KEVU; the rest of whoever's KEVU build is there stays. Its next deploy undoes it, so nothing needs restoring.
- **Clicking a dialog button** needs a client the kit started (`-Click` refuses otherwise).
- The reset could fire while our dialog is still meant to be shown: it runs only from the frame's `OnHide`, and `OnShow` sets the box up again on every show (spec, Design).

## Where the build departed
- On Mists the before-run covered only the mouse Cancel (the Retail run had shown every path), and the after-run skipped Enter (Retail covered it; Escape ran on both).
- The test readout went into a font string on screen instead of chat, because the chat window on Retail is partly off screen.
- `Deploy.ps1 -Destination` also copied the library's TOC and LICENSE into KEVU's `Libs\Krowi_PopupDialog`; the game ignores them there, and KEVU's next deploy removes them.

## Proof
Chat screenshots of step 1 (bug: `true`) and step 4 (fix: `false 0`, minor 1) on Retail and Mists, `Read-GameErrors.ps1` with no new row, the taint review's verdict.
