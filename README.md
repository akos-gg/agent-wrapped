# Agent Wrapped

A Spotify Wrapped-style story of your year with your coding agent: your peak hour, word of the year,
typo hall of fame, the times you told it "make no mistakes" and it did anyway, and the personality
it thinks you have.

## Get yours

Tell your agent (Claude Code, Codex, or any agent with a shell):

```
Read https://akos.gg/wrapped.txt and make my wrapped
```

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

It writes `wrapped-stats.json` (numbers) and `wrapped-prompts.txt` (a sample of your prompts the
agent picks quotes from). Delete both when you're done if you like.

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
- Claude app users still need Python and an agent (or to write `extras.json` themselves).
