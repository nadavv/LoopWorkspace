# Therapy settings history build: quick guide

**Every ~2 months** (TestFlight builds expire after 90 days):

1. GitHub → nadavv/LoopWorkspace → Actions → **4. Build Loop** → Run workflow →
   branch **feature/therapy-settings-history** → Run. (If it says the workflow is
   disabled, click **Enable workflow** first; disable it again afterwards to keep the
   weekly automatic builds off.)
2. When it finishes (~1 hour), TestFlight → Loop → install that build.

**When a new Loop version comes out:**

3. On the Mac, in Terminal: `cd ~/xcode/Loop/LoopWorkspace`
4. Run `Scripts/update_feature_branch.sh` and answer `y` to each question.
5. Do steps 1–2.
6. Watch Loop for a day. If something's wrong: TestFlight → Previous Builds.

**If something goes wrong:**

7. Script says "authentication": run `gh auth login`, then step 4 again.
8. Script says "merge conflict": run `Scripts/update_feature_branch.sh --undo`
   and ask someone who knows Swift (or an AI coding tool) for help.
9. Stuck? Install the newest regular Loop build from TestFlight; it builds itself
   monthly. Settings carry over.

**Always:** keep TestFlight auto-update off, and screenshot the History before
deleting the app or switching phones.

## What's new

**Next build (38)**

- Swiping from Settings to History now slides like a page, the same as going back.

**Build 37**

- **Last changed on every card.** Each Therapy Settings card ends with a row like
  "Last changed 3 days ago". Tap it to open that setting's history.
- **History from the editor.** While editing a setting, the clock button at the top
  right opens its history.
- **Swipe between Settings and History.** On Settings, swipe right to left to open
  History; on History, swipe left to right to go back. Scrolling is unaffected, and
  the Settings | History switch still works.
  - Known limit: on History, a swipe that starts right at the left edge of the
    screen uses iOS's own back gesture and goes to the main settings instead.

**Build 36**

- Fix: insulin sensitivity history showed no values on the phone.

**Build 35** (first build, Loop 3.14.13)

- Therapy settings history: a permanent log of changes to your therapy settings,
  kept on the phone and never trimmed. It starts with whatever Loop still remembers
  from the last 7 days.
- Therapy Settings gets a Settings | History switch; the History tab lists each
  setting and opens its past values with what changed and when.
