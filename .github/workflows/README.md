# Bouriko workflows

Checked 2026-12-26. **Nothing here runs on a schedule, and nothing posts a video publicly.** `daily.yml`,
`breaking-tech.yml` and `jjk-culling-game-experimental.yml` are locked with `on: {}`. GitHub still shows a failed run for
them after a push. That comes from the lock and can be ignored.

| Workflow | Trigger | Role |
|---|---|---|
| `daily.yml` | locked, never runs | Old daily build, no publishing step |
| `breaking-tech.yml` | locked, never runs | Old breaking tech watch; its publish step only prints that publishing is locked |
| `build.yml` | manual, or a push to `main` changing `.github/bouriko-test-trigger.txt` | Test the media clips or build a full video (no publishing) |
| `home-youtube-render.yml` | manual | Request clips from the private Windows runner, then render a review video (no publishing) |
| `media-quality-smoke.yml` | manual, or a push to `main` changing the media code it tests | Offline media tests (no publishing) |
| `connect-tiktok.yml` | manual | One-time TikTok OAuth connection |
| `tiktok-draft.yml` | manual | Send one video, given by URL, to the connected TikTok account's drafts; the owner posts it in the app |
| `yt_check.yml` | manual | YouTube refresh-token check |
| `anime-clip-pull-test.yml` | manual | JJK experiment: clip retrieval probe (no publishing) |
| `anime-provider-connectivity.yml` | manual, or a push changing this file | JJK experiment: provider reachability (no publishing) |
| `anime-youtube-scene-test.yml` | manual, or a push to `main` changing this file | JJK experiment: authorized YouTube scene test (no publishing) |
| `jjk-culling-game-experimental.yml` | locked, never runs | JJK experiment: render preview (no publishing) |

The JJK experiment workflows stay isolated until the JJK video is approved. The JJK V4 pipeline work
(ElevenLabs narrator, visual plans, diagram and caption components) is on `claude/inspiring-goodall-8iff31`.
It is not merged because it makes ElevenLabs the only narrator, and `docs/JJK_PHASE1_STATUS.md` on that branch
records an unresolved ElevenLabs HTTP 402 blocker. See the Vandam integration debt register.

Safety note: Reviewing this README does not authorize altering these workflows or changing publishing behavior. Check each workflow source and current run evidence before any automation changes.
