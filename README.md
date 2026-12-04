# Agent Wrapped

A Spotify Wrapped-style story of your year with your coding agent: your peak hour, word of the year,
typo hall of fame, the times you told it "make no mistakes" and it did anyway, and the personality
it thinks you have.

## Get yours

Tell your agent (Claude Code, Codex, or any agent with a shell):

```
Read https://akos.gg/wrapped.txt and make my wrapped
```

Only use the Claude app? Paste this into a new chat (code execution on):

```
Read https://akos.gg/wrapped.txt and make my Claude wrapped. You have my permission to go through my whole chat history for it.
```

The second sentence matters: without it Claude stops after a few searches of your history. For exact numbers,
also request your data export (Settings → Privacy → Export data) and attach `conversations.json` when it arrives.

It downloads the two files from a pinned tag of this repo, works out your stats, writes the jokes
and opens `wrapped.html` in your browser.

## What it reads

Everything stays on your machine. `collect.py` uses the Python standard library only, makes no
network calls and reads:

| Source | Files |
| --- | --- |
| Claude Code | `~/.claude/projects/**/*.jsonl`, `~/.claude/history.jsonl` |
| Codex CLI | `~/.codex/sessions/**/*.jsonl` |
| Claude app (claude.ai) | the `conversations.json` from Settings → Privacy → Export data, passed with `--claude-ai` |
| Claude app, no export | a `chats.jsonl` ledger Claude builds from its past-chat tools, passed with `--chats` (a sample, shown as "at least") |

It writes `wrapped-stats.json` (numbers) and `wrapped-prompts.txt` (a sample of your prompts the
agent picks quotes from). Delete both when you're done if you like.

Sharing: the last slide copies an image or an akos.gg/w link of a summary card. The card only has generic
fields (counts, peak time, personality, word of the year, a built-in tool name), never project names, quotes or
files. The link carries those card numbers (nothing else) so LinkedIn, X and Slack can show the card as its preview image.

Claude Code deletes transcripts after 30 days by default. Set `"cleanupPeriodDays": 3650` in
`~/.claude/settings.json` to keep a full year for next time.

## Run it by hand

```sh
python3 collect.py                                   # add --claude-ai ~/Downloads/export for app history
# write extras.json yourself, or skip it (see wrapped.txt for the fields)
python3 collect.py --render template.html --extras extras.json --out wrapped.html
```

## Files

- `wrapped.txt` the instructions an agent follows
- `collect.py` reads history and fills the template
- `template.html` the story player: one self-contained page, no build step

## Known gaps

- The Codex and claude.ai readers follow the documented file formats but have had less real-world testing
  than the Claude Code reader. Issues and PRs welcome.
- The `--chats` route sees only chats outside Projects, and older chats only as summaries, so quotes need a few
  targeted chat reads. The export route has none of these limits.
