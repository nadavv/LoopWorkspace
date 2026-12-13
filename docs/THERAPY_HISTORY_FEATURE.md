# Therapy settings history build: quick guide

**Once a month** (set a calendar reminder; TestFlight builds expire after 90 days),
**and when a new Loop version comes out**, from any browser:

1. GitHub → nadavv/LoopWorkspace → Actions → **5. Merge newest Loop and build** →
   Run workflow → branch **feature/therapy-settings-history** → Run.
   It merges the newest Loop release (if there is one), runs the history tests, and
   then starts a second run called **Build only**.
2. When **Build only** finishes, TestFlight → Loop → install that build.
3. Watch Loop for a day. If something's wrong, see steps 7 and 8.

Building isn't enough: the 90 days belong to the build **installed on the phone**.

There is no automatic schedule: GitHub keeps disabling the scheduled **4. Build Loop**
in Loop forks. That isn't something you did, and nothing here can fix it. If a workflow
shows as disabled, click **Enable workflow** and run it.

**If something goes wrong:**

4. The merge run is red: nothing was built, and the app on your phone is unaffected.
   Open the run to see why. A "merge conflict" or failed tests need someone who knows
   Swift (or an AI coding tool).
5. Workflow 5 isn't in the list: the repository's default branch must be
   `feature/therapy-settings-history` (Settings → General → Default branch).
6. Merging on the Mac still works: `cd ~/xcode/Loop/LoopWorkspace`, run
   `Scripts/update_feature_branch.sh`, then run workflow 5. To throw away a merge
   that wasn't pushed: `Scripts/update_feature_branch.sh --undo`.
7. A new build misbehaves: TestFlight → Previous Builds → install the last good one
   (each build works for 90 days).
8. The feature itself is the problem: build regular Loop. Actions → **4. Build Loop** →
   Enable workflow → Run workflow → branch **main** → Run, then install it from
   TestFlight. Allow about 25 minutes plus Apple's processing; if Loop isn't working
   meanwhile, the pump only runs its programmed basal. Settings carry over.

**Always:** keep TestFlight auto-update off, and screenshot the History before
deleting the app or switching phones.

## What's new

**Build 39** (Loop 3.14.15)

- Updated to Loop 3.14.15. No changes to the history feature.

**Build 38**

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
