# Shift Handoff Summary Skill

Converts messy end-of-shift production notes into a standardized three-part pass-down for incoming shift supervisors—use it whenever you need to turn raw floor notes into a scannable handoff update.

## Example Input
> Ran 4 tech lines today on 5am-3pm shift, target was 120 units and we finished 118. Two units stuck waiting on control boards from receiving. Line 2 barcode scanner kept freezing around 11am and cost us about 20 mins before maintenance recalibrated it at 1:15. Make sure morning crew runs those 2 held units first and checks the scanner at startup. No safety issues.

## Example Output
**1. Output vs. Target**
- Completed 118 of 120 target units (98.3%); 2 units held.

**2. Bottlenecks & Root Causes**
- **2 units delayed awaiting control boards from receiving.**
- **Line 2 barcode scanner froze (20-minute delay)**; maintenance recalibrated at 1:15 PM.

**3. Next-Shift Action Items**
- Prioritize the 2 held units at shift startup.
- Verify Line 2 barcode scanner read rate before full run.

## How to Install
- **Claude Code:** Copy the `shift-handoff-summary` folder into `~/.claude/skills/` and restart Claude Code.
- **ChatGPT:** Go to **Plugins → Skills**, create a new skill, and paste the contents of `shift-handoff-summary/SKILL.md`.
