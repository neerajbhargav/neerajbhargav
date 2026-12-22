## Neeraj Bhargav Rondla

Applied AI Engineer in New York. I take hard, ambiguous problems end to end, ship them with agents, and prove they work with evals, health checks and audits.

I'm Head of AI and the only AI engineer at Landair Advisors, a NYC commercial real estate brokerage. I run its AI end to end and built the broker platform its advisors work in, where hand-built valuations rose from 17 to 200 a week. The headline system is an agentic Claude pipeline that finds the person behind LLC-owned buildings: on the partners' 99 hard test properties, it names the right owner and a working phone for 91.

**How I run production**

- **Agents are my team.** They build in parallel, each in its own git worktree, under an operating protocol I wrote: test, explain, self-review, and a review from a second model. Hooks block destructive commands before they run, and 500+ rulings live in one numbered decision register.
- **The eval can say no.** A 3-run test on a 15-row labeled set rejected my own model upgrade (53% vs 67%). Only the committed scorer produces a number I quote.
- **Users are the feedback loop.** Broker right/wrong verdicts flow hourly into an append-only regression set, and a wrong flag lowers that answer's confidence.
- **Health checks and audits never stop.** A 15-minute heartbeat with alerts, a check that the deployed commit matches main, and multi-agent read-only audits every 1 to 3 weeks. A fresh log is not a successful job: checks look for exit evidence.
- **Ship without losing anything.** Deploys pin the exact commit, core data is append-only, and every paid lookup is stored so it is never paid for twice.

**Start here**

- [retest](https://github.com/neerajbhargav/retest): replays Claude Code bug reports against any released version, with a script standing in for Claude, and names the release that broke or fixed each one. Of 32 fixes Anthropic asked users to check, 29 work, one covers half the report, and two don't fix what was reported.
- [nyc-property-agent](https://github.com/neerajbhargav/nyc-property-agent): ask Manhattan's deeds, building permits and tax lots in plain English. The agent writes read-only SQL behind a three-layer guard, stops itself at a cost limit, and answers with the query, the rows it read and a trace of every call. Recorded answers at [nyc-property-agent.vercel.app](https://nyc-property-agent.vercel.app).
- [vibetter](https://github.com/neerajbhargav/vibetter): an MCP server for Claude Code and Cursor that machine-checks every file:line citation it parses. On 66 questions over three pinned open-source repos, its retrieval puts 79.8% of the answer-bearing lines in front of the model, where the first version put 0%. That is with no file named and a 60,000-character context.
- [sidegig](https://github.com/neerajbhargav/sidegig): a free, open-source browser sidebar and new tab with your signed-in apps and an AI assistant. Its sign-in code detector went from 53.3% to 77.3% recall at 96.7% precision on a 330-email held-out set.
- [splitter](https://github.com/neerajbhargav/splitter): shared expenses and personal finance, exact to the cent. I built it because Splitwise capped me at four expenses a day, and I use it from my phone's home screen. It enforces Postgres row-level security on every table and passes 341 offline tests.
- [Four apps that live in a link](https://nebhron.vercel.app): Toolbench, PDF-OS, Crosstalk and Git Subway Map, single-file apps I built with Claude. Each opens from a link, and files stay on your device.
- [deployership](https://github.com/neerajbhargav/deployership): 3D status cards for Mac apps and the people who build them. Every finish and figure is earned from public evidence (Homebrew, GitHub, the Mac App Store), with its source and date on the back of the card. Live at [deployership.vercel.app](https://deployership.vercel.app).

**Small tools**

- [claude-code-usage](https://github.com/neerajbhargav/claude-code-usage): a banner and status line for Claude Code with context-window fill, the 5-hour block reset clock and token totals, read from local transcripts.
- [receipts](https://github.com/neerajbhargav/receipts): signed receipts for agent runs, a hash-chained, Ed25519-sealed log of what an agent did, with verify and replay.
- [nebhron](https://github.com/neerajbhargav/nebhron): a marketplace and CLI for agent skills, MCP servers and curated harness bundles.

**Writing:** [An Agent You Can't Measure Is One You Can't Trust](https://neerajbhargav.com/writing/eval-harness-trust) | [When Verification Is the Product](https://neerajbhargav.com/writing/cross-verification-product)

**2026 in code**

[![My 2026 GitHub Wrapped](https://git-wrapped.com/api/github/wrapped-card?username=neerajbhargav&theme=0)](https://git-wrapped.com/profiles/neerajbhargav)

[neerajbhargav.com](https://neerajbhargav.com) | [YC Work at a Startup profile](https://neerajbhargav.com/yc) | [LinkedIn](https://www.linkedin.com/in/neerajbhargav) | [X](https://x.com/nebhron) | rondlanbr@gmail.com
