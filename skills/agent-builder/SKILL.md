---
name: agent-builder
description: Builds a Claude Code skill or agent from a YouTube channel's teaching, using last30days for research and youtube-agent for video work. Use only after the user said yes to the offer that CLAUDE.md makes when they ask to create an agent or skill with specific skills or for a specific task.
---

# Agent builder: YouTube channel to skill

The user's package for building agents. Three parts:

- **This playbook**: turn a whole YouTube channel into a skill or agent the user can run.
- **`last30days:last30days`**: what people say about the topic or the channel's methods in the last 30 days. Use it to check the teacher's rules against what works now.
- **`youtube-agent:yt-*`**: video tools. `yt-viral` ranks a channel's videos by outlier multiple (use it to pick which videos matter most); `yt-chapters` and `yt-edit` read transcripts with timecodes.

To pull videos, use the `watch` plugin (yt-dlp + ffmpeg + captions/Whisper) or `yt-dlp` directly.

## Steps

Ask for the channel link if the user has not given one. Ask which business task to test on if it is not clear.

1. **Pull every long video.** List the channel with `yt-dlp --flat-playlist -J <channel>/videos`; skip Shorts. For each video, read the transcript and what is shown on screen (`watch` gives frames). Done when every long video is either read or listed with the reason it was skipped.
2. **Write down every step, setting and rule** the teacher uses, each with its source: video title, URL and minute (`[Video, 12:40]`). Merge duplicates; where videos disagree, keep the newer one and note the conflict. Save this as `rules.md` beside the skill. Done when every rule has a source.
3. **Turn them into one skill**: a `SKILL.md` playbook Claude Code follows step by step, with each step ending on a checkable completion criterion. Put the long rule list in `rules.md` and point to it from the steps that need it. Follow `mattpocock-skills:writing-for-agents` for the wording.
4. **Add a loop** to the skill's last step: after every run, check the work against `rules.md`, fix what fails, and repeat until every rule passes or a failure needs the user's call. Hand back the work plus the pass/fail list.
5. **Test it on one real task in the user's business.** Run the new skill on it, show the result and the loop's pass/fail list, and fix the skill where it went wrong.
6. **Install it** per `C:\Dev\Skills Installed\CLAUDE.md`: skill folder in `skills\` (or an agent in `agents\`), catalog.json entry, live catalog entry, commit and push.
