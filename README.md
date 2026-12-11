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

- [vibetter](https://github.com/neerajbhargav/vibetter): an MCP server for Claude Code and Cursor that machine-checks every file:line citation it parses. On 66 questions over three pinned open-source repos, its retrieval puts 79.8% of the answer-bearing lines in front of the model, where the first version put 0%. That is with no file named and a 60,000-character context.
- [sidegig](https://github.com/neerajbhargav/sidegig): a free, open-source browser sidebar and new tab with your signed-in apps and an AI assistant. Its sign-in code detector went from 53.3% to 77.3% recall at 96.7% precision on a 330-email held-out set.
- [splitter](https://github.com/neerajbhargav/splitter): shared expenses and personal finance, exact to the cent. I built it because Splitwise capped me at four expenses a day, and I use it from my phone's home screen. It enforces Postgres row-level security on every table and passes 341 offline tests.
- [Four apps that live in a link](https://nebhron.vercel.app): Toolbench, PDF-OS, Crosstalk and Git Subway Map, single-file apps I built with Claude. Each opens from a link, and files stay on your device.

**Writing:** [An Agent You Can't Measure Is One You Can't Trust](https://neerajbhargav.com/writing/eval-harness-trust) | [Forward-Deployed: Operating Five AI Systems End-to-End](https://neerajbhargav.com/writing/forward-deployed-five-systems)

**2026 in code**

[![My 2026 GitHub Wrapped](https://git-wrapped.com/api/github/wrapped-card?username=neerajbhargav&theme=0)](https://git-wrapped.com/profiles/neerajbhargav)

[neerajbhargav.com](https://neerajbhargav.com) | [YC Work at a Startup profile](https://neerajbhargav.com/yc) | [LinkedIn](https://www.linkedin.com/in/neerajbhargav) | [X](https://x.com/nebhron) | rondlanbr@gmail.com
