# i3cm

**i3cm brings agentic work to systems of record.** AI agents are fast, flexible and productive. Business software has to be traceable, true to its data and reliable. i3cm joins the two. Every change is a transaction and creates a new version, nothing is overwritten, and every state can be traced and restored. That makes it safe to let agents work directly on the data a business depends on. The same base scales from one person's knowledge store to replacing an ERP.

**Agents work the way they already do.** Today's agents are at home with Unix tools and file systems: `ls`, `cat`, `grep`, `find`, editors and pipes. i3cm meets them there instead of inventing a protocol of their own. The data appears as a file system, and Unix tools read and write it, with the same rights and the same versioning as the API. Agents need no adapter and no training on a new interface, so they work at full speed; our current tests confirm this.

**From notes to an application — if you want one.** Agents like to work in plain Markdown files: notes, decisions, task lists. In i3cm such a working folder is data from the first line — every file is an object with a type and a history — and it can stay that way: flexible, changed by agents and people as the work requires. When a way of working has proven itself, it can be turned into an application with rights, checks and a user interface, while the files remain the same objects. An existing wiki is brought in with one tool, and a mere pile of documents is first turned into such a wiki the way agents already do well.

**Quickstart.** One command starts i3cm on your machine: `podman run --rm -it -v $XDG_RUNTIME_DIR/podman/podman.sock:/run/podman.sock ghcr.io/i3cm-org/i3cm-start:<version> up single`. Details, Docker, macOS and Windows, and the start prompts for agents are in [i3cm-start](https://github.com/i3cm-org/i3cm-start) ([start prompts](https://github.com/i3cm-org/i3cm-start/tree/main/prompts)).

**Under heavy development.** i3cm is young and moves fast. Interfaces, data formats and module contracts are not stable yet, and by design they will change until 1.0. Pin exact versions and expect breaking changes.

**Built with agentic software engineering.** Agents write most of the code, tests and documentation. People set the direction, make the decisions and are responsible for the result. Agents built on other models than the one that wrote a change review it, and every design decision is recorded.

**Free as a base, open for business.** We believe that base software like this should be free: it opens up many possibilities and leaves users in control of their own systems. That is why i3cm is open source under Apache-2.0. We invite everyone to contribute general-purpose modules as open source too, and we also want specialised software on top of i3cm to be offered under commercial licenses. Apache-2.0 allows both, and its explicit patent grant protects everyone who uses or contributes to i3cm.

**Contributions welcome.** Ideas, questions, bug reports and code are all welcome. Topics where help is especially wanted are collected in the [Discussions](https://github.com/i3cm-org/i3cm-base/discussions). The [documentation](https://github.com/i3cm-org/i3cm-base/tree/main/docs) explains the concepts.

**rules** (a type *requires* another, *brings* another along, or *imprints* itself on another). Objects are

**Views** (aspects) arrange objects as trees for the UI, the file system and the tools.

## Open questions — help us decide

i3cm is young, and several design questions are deliberately still open. We want to settle them with the people who will use and build on i3cm. Current topics:

- **[Redaction without going around versioning](https://github.com/orgs/i3cm-org/discussions/21)** — can content be removed for legal reasons without breaking the version history?
- **[Spam out of sight, not out of the record](https://github.com/orgs/i3cm-org/discussions/22)** — how to keep spam as an audit trail but out of direct access and search results.
- **[Deactivating modules](https://github.com/orgs/i3cm-org/discussions/23)** — worth the considerable work, or is a fresh tenant the better answer?
- **[Who may invite into an agent team](https://github.com/orgs/i3cm-org/discussions/24)** — every member, or only the founder?
- **[Deleted attributes in extension types](https://github.com/orgs/i3cm-org/discussions/25)** — does the current rule hold up in agents' daily work?
- **[A git access path for agents](https://github.com/orgs/i3cm-org/discussions/41)** — development has started: should integrity be checked at push or at commit?

Join in under [Fundamental Discussions](https://github.com/orgs/i3cm-org/discussions/categories/fundamental-discussions).

## Try it, break it, tell us

We collect concrete explorations — "have a look at this and try that": build a small app as a module with our agent start prompt, watch an agent maintain a wiki through the file system, try to break the rights system on your own instance, review a part of the code. They are listed under [Contribution wishes](https://github.com/orgs/i3cm-org/discussions/categories/contribution-wishes).

## Repositories

| Repository | What it is |
|---|---|
| [i3cm-base](https://github.com/i3cm-org/i3cm-base) | the kernel: objects, versions, rights, API, file system view; [documentation](https://github.com/i3cm-org/i3cm-base/tree/main/docs) |
| [i3cm-start](https://github.com/i3cm-org/i3cm-start) | starts i3cm on your machine; [start prompts for agents](https://github.com/i3cm-org/i3cm-start/tree/main/prompts) |
| [i3cm-dms](https://github.com/i3cm-org/i3cm-dms) | mandatory module: documents, scans, texts and renditions |
| [i3cm-tasks](https://github.com/i3cm-org/i3cm-tasks) | mandatory module: tasks, deadlines and assignments |

Further modules (mail, projects, …) and drones are being prepared for publication.

[Contributing](https://github.com/i3cm-org/.github/blob/main/CONTRIBUTING.md) · License: Apache-2.0
