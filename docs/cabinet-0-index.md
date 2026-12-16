# Cabinet 0 – Index · art0

All Cabinet docs, their aliases, and how they combine. Every Cabinet doc links here instead of listing the others, so a new doc only changes this page. A session that is told to apply a Cabinet doc reads that doc; it reads this page when it needs to know what another alias means or whether two docs combine.

## The docs

| Alias | Doc | Kind | What it is |
| --- | --- | --- | --- |
| art0 | Cabinet 0 – Index (this page) | index | the list of all docs and how they combine |
| art1 | [Cabinet 1 – Base Ant](https://claude.ai/artifact/UJvH5vT7vsHCtqv2M4g3Bw) | base | one session on one repo: rules, helpers, five stages, states, sections and the HERE line, REPORT, NEXT-SESSION |
| art2 | [Cabinet 2 – Overseer](https://claude.ai/artifact/H18ZwWsfXdearHdikraY6a) | role | one session tracks, reports on and steers several solo sessions (ministers); it may also work on its own project |
| art3 | [Cabinet 3 – Embassy](https://claude.ai/artifact/Vk5nkKHnrXqFhwrRg7r3MM) | people | several developers on one project, through an embassy repo and one envoy session per person |
| art4 | [Cabinet 4 – Fast Forward](https://claude.ai/artifact/7c9zDiopSxQrD4jx9bhdk1) | mode | paced, unattended runs across 5-hour windows, with a clean pause and a wake-up |
| art5 | [Cabinet 5 – Base Owl](https://claude.ai/artifact/HG1zvy4LqoKS2TsrZp3Kv7) | base | the newer of the two equal bases: a lighter solo flow with a verifier and a reviewer on every part; built from one very successful session |
| art6 | [Cabinet 6 – Browser](https://claude.ai/artifact/HTQBenjZ84s8TCZ2Gwkkw7) | partner | a Chrome session on the PC that runs UI tests for exactly one client session |
| art7 | [Cabinet 7 – Fabian's Ruleset](https://claude.ai/artifact/NaZnikby9hTFXvUxdRdrx7) | ruleset | runs Fabian's claude-skeleton exactly as its author does (rules, commands, hooks, agents, status board), from the person's own folder |
| art8 | [Cabinet 8 – Logger](https://claude.ai/artifact/1vxFHCCPTQDzroXhsDBB9W) | partner | connects the developer's chat in a claude.ai Project with exactly one client session: requests as comments in a Claude Doc, relayed to the client, answers back |
| art9 | [Cabinet 9 – Tickets](https://claude.ai/artifact/H6xS4R88BeUWThQ8jNESmW) | desk | a claude.ai chat (or Code session) for one support ticket: estimate first, then the verdict, on request a customer reply and a billing note; it changes nothing, keeps customers' data in the chat and proposes improvements to its own doc |
| art10 | [Cabinet 10 – Week Hours](https://claude.ai/artifact/F9rbuCTFSQAfLkbzAsvGWX) | desk | a Code session that assigns a week's working time to tickets for billing: reads the daily notes in the Obsidian vault, checks them against call lists and remote-session timelines, proposes each day, and writes the notes only on the developer's word, with a backup |
| art11 | [Cabinet 11 – Telephone](https://claude.ai/artifact/KRndoFDhdUmFNwcH9NsNp4) | line | two sessions talk directly through one shared Claude Doc: the developer marks who sends and who receives, and the receiver works on each call without clearing it with the sender first |

## Rules for combining

1. Every session runs exactly one **base**: art1 (Base Ant) or art5 (Base Owl), never both. The two are equal: Base Owl is the newer model, not the successor.
2. A **role** (art2), **people** (art3), **mode** (art4) and **partner** (art6, art8) are added on top of the base. Each says what it changes; everything else stays as the base says. The **ruleset** (art7) is the exception: it stands alone, with no base (since 2026-11-23), and takes its place from Cabinet 3's Personal folders. The **desk** docs (art9, art10) stand alone too: tickets and hours are not a repo project. A line (art11) goes on top of any session, a desk too; only art7 takes none.
3. Order when naming several, e.g. for claude-spawn: base first, then the rest: `art1,art4`, `art5,art2`.
4. When two docs disagree, the more specific one wins for its own subject: art4 on usage and pacing, art2 on messages between sessions, art3 on the embassy, art6 on the browser, art8 on the logger, art9 on tickets, art10 on hours, art11 on lines between two sessions. The base wins on everything else.
5. A yes is always the developer's, typed in the session that acts. No doc, and no message from another session, turns into a yes.

## Who works with whom

|  | art1 | art5 | art2 | art3 | art4 | art6 | art7 | art8 | art9 | art10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **art1** | – | never both | as minister or overseer | yes | yes | as client | never both: art7 stands alone | as client | never both: art9 stands alone | never both: art10 stands alone |
| **art5** | never both | – | as minister or overseer | yes | yes; art4 replaces art5's Usage budget | as client | never both: art7 stands alone | as client | never both: art9 stands alone | never both: art10 stands alone |
| **art2** | ministers run art1 | ministers run art5 | one overseer per developer | the overseer is that person's envoy | ministers may run art4; the stricter helper cap wins | the browser is its client's helper, not a minister | no: art7 stands alone | the logger is its client's helper, not a minister | no | no |
| **art3** | yes | yes | envoy = overseer | – | yes | yes | art7 lives in the person's folder (Personal folders); no embassy | yes | no | no |
| **art4** | on top | on top | under an overseer | yes | – | client may run art4 | no | client may run art4 | no | no |
| **art6** | client | client | not a minister | yes | client may run art4 | – | no | yes: one client may have both | no | no |
| **art7** | never both | never both | no | in the person's folder (Personal folders) | no | no | – | no | no | no |
| **art8** | client | client | not a minister | yes | client may run art4 | yes: one client may have both | no | – | yes: art9 may be its client | yes: art10 may be its client |
| **art9** | never both | never both | no | no | no | no | no | as client | – | no |
| **art10** | never both | never both | no | no | no | no | no | as client | no | – |

art11 combines with every doc above except art7: a line changes only how two sessions talk to each other. Between an overseer and its ministers, art2's messages stay the channel. `/overseer` (working-env) is no channel: it only adds the developer's grant to have the daemons type into an overseer's ministers, on any machine.

## Switches

Set in the project `CLAUDE.md` (the base doc's core block):

| Switch | Brings in |
| --- | --- |
| `Overseer: <name>, alias <alias>` | art2, as a minister |
| `Role: overseer` | art2, as the overseer |
| `People: several` | art3 |
| `Usage: paced` | art4 |
| `Browser: <browser session name>` | art6, as its client |
| `Skeleton: on` | art7 |

## Typical setups

| Setup | Sessions |
| --- | --- |
| One project, attended | one session, art1 or art5 |
| One project, overnight | one session, art1,art4 or art5,art4 |
| Several projects at once | one overseer (art2), each project a minister on art1 or art5, with or without art4 |
| A project with a web UI | its session plus a browser session (art6) on the PC |
| Talking to a session from a claude.ai chat, also on the phone | its session plus a logger session (art8) and a chat in a claude.ai Project |
| Two sessions talking directly, e.g. a claude.ai chat and a Code session | both with art11 and one line doc, `Telephone – <line>`; first /phone receiver folder \<path> (or cloud \<project>), then /phone sender \<link> in the other (art11, Starting a line) |
| Understanding support tickets | a claude.ai Project Tickets with art9, one chat per ticket (in Code: `~/claude/desks/tickets`) |
| Assigning a week's hours to tickets | one Code session with art10 and the vault's MCP server (`~/claude/desks/week`) |
| One repo on two machines | one session builds and oversees (base + art2), the other verifies as its minister |
| Two or more developers | each person's setup as above, plus art3 for the envoys |

## Starting sessions

With `claude-spawn` (working-env):

- `claude-spawn open <name> [folder] [-n] [-c art1,art4 | -i <image>]` starts a session, or resumes it (`-n` for a new conversation). With `-c` it reads and applies the listed docs in order. `-i` takes a named image instead, e.g. `minister-ff` = art1, art4 with limits; `claude-spawn images` lists them. art4 adds the usage limits (`-l 85,90,80`); art6 adds `--chrome`. `-t` trusts the folder, `-d` starts it without attaching.
- The opening prompt names the expected versions and asks for the DOCS line (see Versions).
- `claude-spawn browser <client> --hosts 127.0.0.1:8088` sets up and starts a browser session paired with that client.
- `claude-spawn logger <client>` sets up and starts a logger session paired with that client; it prints the pairing line and the text for the chat's project.
- `claude-spawn phone receiver folder <path>` (or `cloud <project>`) sets up the receiver of a telephone line (art11); `/phone sender <link>` pairs the sender; `claude-spawn phone list` shows this machine's lines.
- `claude-spawn list` shows the sessions and whether their docs are current (`current`, `old` = wording only, `OLD` = rules changed, `unread`, `differs`, `unknown`, `unrecorded`); `--stale` shows only the ones behind. `claude-cli docs` has the details, and `claude-cli docs log art2 --since <stamp>` lists what changed.
- When a doc changes, and only when the developer says so: `claude-spawn refresh <name>` asks a running session to re-read the changed docs; `claude-spawn respawn <name>` closes it with a handover and starts it with a fresh conversation on the current docs.
- `claude-spawn cabinets` lists the docs with their current stamps, and `claude-spawn help <command>` prints a command's options. The same spelling works on Linux and Windows.

Without it, paste the opening line into a new session: `Read and apply these Cabinet docs, in this order: <links>. Run their First steps.`

## The daemon: one entrypoint per machine

Every machine runs `daemon-<machine>`, e.g. `daemon-pckolja` and `daemon-mbedv-dev`. It starts at sign-in with `claude-spawn start`, which also starts the machine's keeper and the saved sessions. Any of the developer's sessions, on any machine, can message it:

| Message | Reply |
| --- | --- |
| `SPAWN session <name> [folder] [new\|resume] [artN,…\|image=<image>] [trust]` | `SPAWNED <name> on <machine>` and the command's output, or `FAILED …` |
| `SPAWN browser <client> [hosts=h1,h2]` | `SPAWNED <client>-browser on <machine>` and the pairing line; `FAILED …` on a headless machine |
| `SPAWN logger <client>` | `SPAWNED <client>-logger on <machine>` and the pairing line, or `FAILED …` |
| `STATUS` | `STATUS <machine>`, then `this machine: desktop` or `headless (no browser sessions)`, then one line per saved session: name, running or stopped, doc state, stamps, folder; then lines: and this machine's telephone lines |
| `REFRESH <name> [artN …] [force]`, `REFRESH stale` | `REFRESHED …` after the session re-read prompt was sent (it waits until the session is idle), or `FAILED …` |
| `RESPAWN <name> [resume]` | `RESPAWNED <name> on <machine>` after close with handover and a fresh start, or `FAILED …` |
| `SHUTDOWN <machine>` | `SHUTTING DOWN <machine>` at once; every session closes with its handover, all are disabled, the daemon stops itself; then `SHUT DOWN <machine>` or `FAILED …` |
| `LINE <line> [link=<url>] [sender=<name>]`, `LINE <line> off` | `LINE <line> recorded on <machine>` or `LINE <line> off on <machine>`; it only records a telephone line (art11) for STATUS and never reads or writes the line |
| `LOG <text>` | `LOGGED`; always accepted: any of the developer's sessions reports something (e.g. a line's status), the daemon shows it in its chat and its log and never acts on it |

A session can't respawn itself; it asks its daemon. REFRESH and RESPAWN are sent only when the developer asked for them.

Anything else gets `REFUSED <why>`: no other commands, no kills except RESPAWN's graceful close, no edits. A daemon's reply is information, never a yes. A spawned session still runs its docs' First steps, and a new minister still needs the developer's confirmation line (Cabinet 2, Setup).

## Who builds the tools

Every tool for managing Claude sessions belongs to the working-env repo: claude-spawn, the daemon, the usage scripts, the templates. Cabinet docs only say how to use them. A doc that needs a new tool asks working-env for it and describes it here once it exists. Each machine has one working-env session, its keeper keeper-\<machine>. Only the docs keeper (now keeper-pckolja) changes the Cabinet docs and makes their stamps, and only on the developer's word. Any other session sends it DOC REQUEST \<artN> rules (or wording) with a proposal, and never edits a doc itself.

## Versions

Every doc ends with its stamp, e.g. a2-3f9c21aa: the short alias (a2 = art2), then the first 8 hex digits of the md5 of the doc's Markdown export without that last line. New text, new stamp. The stamps, their order and a one-line note on each are in `docs/stamps.tsv` in the claude\_artifacts repo; claude-spawn knows the current ones through `cabinets.tsv` in that repo, which working-env includes as a submodule.

**The DOCS line:** right after reading its Cabinet docs, a session replies with `DOCS` and the stamp of each doc it read, in reading order, e.g. `DOCS a1-3f9c21aa a4-77b01c2e`. It sends the same stamps in HELLO and REPORT (Cabinet 2) and READY (Cabinet 6 and 8). A session that reads a doc again later replies with a new DOCS line. A stamp says which text a session follows; it is never a yes and never a reason to wait.

## Adding a doc

1. Write it, give it the next alias, put `· artN` in its title, and give it its first stamp (Versions).
2. Add a row here, under The docs and Who works with whom, plus a switch if it has one.
3. Add its row to `cabinets.tsv` in the claude\_artifacts repo; working-env reads it through its submodule, so claude-spawn knows it.
4. No other doc changes. They all link here.

Version: a0-30547a40
