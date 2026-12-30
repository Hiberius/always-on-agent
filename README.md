<p><a href="#install"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 767px)" srcset=".github/cover-still-phone.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/cover-still.webp"><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Your AI agent works while you sleep. A laptop working at night under the moon, asking for permission: Can I send it?"></picture></a></p>

# Build an AI agent that works on your Mac while you sleep

This skill teaches your coding agent to build a personal assistant that lives on your own computer. It wakes the Mac when something arrives, asks before it sends or deletes anything, and the model never sees your passwords. You start with a script that looks at your projects and changes nothing.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: First it looks around and touches nothing. When something arrives, a small server wakes the Mac. Before anything that matters, it asks you."></picture></p>

```bash
npx skills add Hiberius/always-on-agent
```

Works with Claude Code, Claude Desktop, Codex, Cursor and any agent that reads a `SKILL.md`. Python 3.8 or later, no dependencies, no network calls, 26 tests, MIT.

## Phase zero: look before you touch

The first thing an agent does on your machine must be unable to do harm, however badly it
behaves.

```bash
python3 scripts/survey.py secrets ~/
```
```
Key names only. Values are discarded and never shown.

/Users/you/work/api/.env  (7 keys, 4 sensitive)   <- TRACKED BY GIT
    STRIPE_SECRET_KEY, DB_PASSWORD, JWT_SECRET, WEBHOOK_SIGNING_KEY
/Users/you/side/bot/.env  (3 keys, 2 sensitive)
    TELEGRAM_TOKEN, OPENAI_API_KEY

2 secret file(s) found.
1 of them are NOT gitignored inside a repository. Fix that before anything else.
```

It reads the name on the left of the assignment and discards everything else before
returning anything. The test suite plants a canary value in every fixture and asserts it
never appears in any output.

## What it does

| Command | What you get |
|---|---|
| `projects` | Every git repository, its branch, uncommitted files, unpushed commits and how long since the last one |
| `secrets` | Which files hold credentials and what the keys are called. Never a value. Exits non-zero on a credentials file tracked by git |
| `stale` | Projects untouched for a month with uncommitted work, which is how things get lost on a laptop |

## How it works inside

<p><picture><source media="(max-width: 767px)" srcset=".github/how-phone.webp"><img src=".github/how.webp" width="100%" alt="A gateway that never sleeps, a machine that does: event, gateway, wake the mac, agent loop, approval tier, vault, face, first pass"></picture></p>

## The status board

```bash
python3 scripts/survey.py projects ~/
```
```
PROJECT                      BRANCH            DIRTY  AHEAD   DAYS  LAST COMMIT
old-client-site              main                 34      0    412  wip before holiday
scraper                      feat/retry            6      3     41  handle 429
api                          main                  0      0      2  bump deps

27 repo(s): 4 need attention, 9 have uncommitted or unpushed work
```

## The four layers

```
FACE     what you look at            reads state, never talks to the model
BRAIN    the agent loop              event-driven, does the work
PROFILE  who you are, what you do    private, gitignored, replaceable
VAULT    secrets                     the model never sees a value
```

**Keep the engine and your profile apart.** Two directories, one gitignored, no
client name ever inside the engine. That split is what lets you open-source the useful
half, and retrofitting it means auditing every file you have written.

## The wake problem

Your laptop sleeps, so the agent misses everything. A laptop that never sleeps has no
battery.

```
event ──► always-on gateway ──► queue ──► signed POST to the Mac ──► the Mac drains it
```

The gateway holds no secrets and does no work. Sign the wake request and verify it, or you
have published an endpoint anyone can use to make your machine run an agent.

On macOS use `launchd`, not cron: launchd runs a job missed during sleep.

## The phone channel, one rule

**Official channels only.** An unofficial client for a messaging platform gets the number
banned, and on a working phone that is the number your clients use.

## The four states of an agent

**working** · **waiting for you** · **idle** · **drifting**

An agent forty minutes into something nobody asked for is the failure that actually
happens, and it is invisible unless you have named it.

## Install

One skill:

```bash
npx skills add Hiberius/always-on-agent
```

Or all ten, from inside Claude Code:

```
/plugin marketplace add Hiberius/hiberius-skills
```

## Documentation

- [`SKILL.md`](SKILL.md): the skill itself, what the agent reads
- [`references/architecture.md`](references/architecture.md): the four layers, wake architecture, launchd against cron, channel options, approval tiers, cost
- [`references/first-run.md`](references/first-run.md): the read-only first pass, its five rules, what to fix first, what to build after

## Related skills

- **[invisible-text-forensics](https://github.com/Hiberius/invisible-text-forensics)**: an agent reads text other people wrote
- **[whatsapp-receptionist-builder](https://github.com/Hiberius/whatsapp-receptionist-builder)**: the same queue and idempotency thinking, hosted
- **[bank-statement-to-table](https://github.com/Hiberius/bank-statement-to-table)**: processing private documents without sending them anywhere

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=always-on-agent) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. We can build one for your business, on your machines and with your rules.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=always-on-agent)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Contributing

Issues and pull requests are welcome.

## License

MIT.
