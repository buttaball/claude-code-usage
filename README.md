# claude-usage

**Where your Claude Code tokens actually went.**

Claude Code already writes a JSONL transcript of every session to
`~/.claude/projects`. `claude-usage` reads them and tells you what they cost:
context re-sent per day, share per model, your worst sessions, and any
rate-limit rejections that were recorded along the way.

Standard library only. No dependencies, no API calls, no telemetry — it reads
files that are already on your disk.

```
$ claude-usage 7
last 7d — 14204 calls across 96 transcripts
context re-sent 3.1B tok   output 15.2M tok
context/call:  median 171.6k   p90 495.6k   max 886.8k

day           calls   context   output  avg ctx  subagent
2026-08-21     1642    288.4M     1.6M   175.6k         0
2026-08-22     2104    501.7M     2.1M   238.4k        12
2026-08-23      998    142.2M   903.1k   142.5k         0
2026-08-24     1035    405.0M     1.4M   391.3k         0
2026-08-25      763    282.3M   708.6k   370.0k         0
2026-08-26     2597    494.5M     2.6M   190.4k         6
2026-08-27     2056    320.9M     2.3M   156.1k         0

model                               calls   context  avg ctx   share
claude-opus-5                        7787    1.4B     173.0k   46.1%
claude-sonnet-5                      4688    926.5M   183.8k   29.5%
claude-haiku-4-5-20251001            1729    751.8M    25.3k   24.4%

worst sessions by context re-sent (top 8)
  session     calls   context  avg ctx  sleep-polls
  4bc907ec     1065    595.3M   559.0k          171
  b2da012a      755    206.9M   274.1k           48
  38e7ab96      474     99.5M   209.9k           38

rate-limit rejections: 4
  five_hour            4
  most recent:
    2026-08-22 20:06  five_hour

note: 5902 calls (42%) re-sent over 200k tokens of context.
      Past that point a session is not smarter, only more expensive per turn.
```

## Why "context re-sent" is the headline number

Every API call re-sends the entire conversation. A session that has grown to
400k tokens and answers "yes" still bills roughly 400k input tokens, not one.

So the number that moves your quota is not how much the model *wrote* — it is
how much conversation you *carried* to get there, multiplied by how many turns
you took. Output tokens are the small column on purpose.

Two patterns fall straight out of the report:

- **Sessions that grew too long.** The `avg ctx` column on a session is what
  every additional turn in it now costs. Past ~200k it is cheaper to start a
  fresh session than to ask one more question in the old one.
- **Sleep-polling.** `sleep-polls` counts foreground `Bash` calls containing
  `sleep` — an agent waiting on something by burning a full-context turn to do
  nothing. A session with a 500k context and 171 sleep-polls spent ~85B tokens
  waiting. That column exists because I found exactly that in my own logs.

## Install

```sh
git clone https://github.com/jackdavisonpowell-eng/claude-code-usage
cd claude-code-usage
install -m755 claude-usage ~/.local/bin/     # or anywhere on your PATH
```

Requires Python 3.9+. Nothing else.

## Usage

```sh
claude-usage                 # last 7 days
claude-usage 30              # last 30 days
claude-usage --json          # machine-readable, for dashboards or a status bar
claude-usage --limits        # only the rate-limit rejections
claude-usage --sessions 20   # list 20 worst sessions instead of 8
claude-usage --dir PATH      # transcripts somewhere non-standard
```

`CLAUDE_PROJECTS_DIR` overrides the default transcript location if you would
rather set it once in your shell profile.

## Reading the rate-limit section

Claude Code persists a `quotaLimits` block with `"status": "rejected"` whenever
a request is turned away, so your transcripts contain a timestamped record of
every wall you hit. `--limits` surfaces them.

This is useful because it is *measured* rather than guessed. If you want to
calibrate an actual usage budget, sum your consumption up to each rejection
timestamp — that sum is an observed ceiling for that window, and taking the
minimum across several rejections gives you a conservative one that
re-calibrates itself every time you hit a new limit.

## Caveats, stated plainly

- It sees **this machine only.** If you run Claude Code on several boxes, run
  it on each and add them up.
- The `units` field in `--json` weights models by relative price so mixed usage
  lands on one axis. It is a proxy for how a subscription weights models, not a
  billing figure — do not treat it as an invoice.
- Transcripts are matched by file modification time, so a window of *N* days
  includes any transcript touched in that period.

## License

MIT — see [LICENSE](LICENSE).
