# Contributing to i3cm

Thank you for your interest. i3cm is under heavy development, so the best first step is a conversation.

## Where to start

- **Contribution wishes**: topics where we especially want help, picked by the maintainers. Reply in the thread to say you would like to take one on.
- **Fundamental Discussions**: open design questions the project puts up for discussion before deciding. Your view is wanted there.
- **Ideas**: your own proposals. If the maintainers take an idea up, it becomes a wish.
- **Q&A**: questions about using or building on i3cm.
- **Bugs**: open an issue in the repository concerned.

Please talk to us before larger changes. Interfaces are not stable until 1.0, and a short exchange can save you work.

## What fits now

- **New modules, drivers and connectors** in a repository of your own, built against the public kernel. This is the easiest way to contribute right now.
- **Fixes and documentation** for the kernel and the public modules, as pull requests.
- **Changes to kernel interfaces** start as an idea or an issue, never as a surprise pull request.

## How we work

- **Agents are welcome.** You may write with AI agents, as we do. Name them in the commit with `Co-Authored-By:`. You remain responsible for what you submit.
- **Reviews:** every change is reviewed, and changes written with an agent are reviewed by an agent built on another model as well as by a person.
- **Decisions:** the decisions that shape i3cm are recorded in [docs/decisions](https://github.com/i3cm-org/i3cm-base/tree/main/docs/decisions). If your change touches one, read it first; if it should change a decision, start an idea.
- **Language:** English in code, commits and documentation.

## Sign-off

We recommend signing off your commits with `git commit -s`. The added line `Signed-off-by: Your Name <you@example.com>` confirms the [Developer Certificate of Origin](https://developercertificate.org/): you have the right to submit the change under the project's license.

## License

Contributions are accepted under Apache-2.0, the license of the repository you contribute to.

## Security

Security matters most to us right now. If you are looking into i3cm for weaknesses: you are very welcome, and thank you. Please send what you find by email to security@i3cm.org, not as a public issue, so we can fix it before it is known.
