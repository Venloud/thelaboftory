# The Lab of Tory (formerly Bouriko)

**Status, 2026-12-26: this video builder is parked.** It is an old project. Current Lab of Tory videos are not
made with the code in this repo, and nothing here runs on a schedule or posts a video by itself.

This repo was called `bouriko-shorts`, so many files and workflows still use the name Bouriko.

## What the builder does

It makes narrated Shorts, mostly about everyday tech: one Kokoro narrator, free photos and videos, timed captions, sound
effects, and a Remotion renderer. No character appears on screen.

The first idea, a cartoon caveman named Bouriko corrected by a talking Rock Phone, was dropped.

## Where it stopped

- **Last full video that passed:** [October 25, 2026](https://github.com/Venloud/thelaboftory/actions/runs/40246793731), 79 seconds.
- **Last build:** [October 26, 2026](https://github.com/Venloud/thelaboftory/actions/runs/40254036122). It failed while rendering because one downloaded clip could not be played.
- **Known problems:** [fix checklist](docs/BOURIKO_FIX_CHECKLIST_2026-10-25.md). No box is ticked, although some of the fixes were made.

## If you pick it up again

Start with the clip that could not be played. To test, open GitHub Actions, choose **Bouriko Build**, then
**Run workflow**. `media_only` checks the clips and `full_video` makes a video. Download the
`bouriko-remotion-test` artifact and watch it.

- [What each workflow does](.github/workflows/README.md)
- [Settings](config.json)
- [Secrets and setup](SETUP.md)

## Old notes

Their video format, voice and project status are out of date, and they disagree with each other in places. The rules about
facts, secrets and publishing still apply:
[CLAUDE.md](CLAUDE.md), [CHATGPT.md](CHATGPT.md), [FIRST_TASK.md](FIRST_TASK.md), [NEW_CHAT.md](NEW_CHAT.md),
[CHARACTER_PROMPTS.md](CHARACTER_PROMPTS.md), [CLAUDE_BOURIKO_NEXT_PASS.md](CLAUDE_BOURIKO_NEXT_PASS.md).
