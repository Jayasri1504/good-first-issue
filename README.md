<p align="center"> <a href="https://goodfirstissue.xyloslabs.com" target="_blank"> <img src="assets/readme-logo.svg" alt="Good First Issue"> </a> </p> <p align="center"> <a href="https://github.com/Xylos-Labs/good-first-issue/stargazers"><img src="https://img.shields.io/github/stars/Xylos-Labs/good-first-issue" alt="GitHub stars"></a> <a href="https://github.com/Xylos-Labs/good-first-issue/network/members"><img src="https://img.shields.io/github/forks/Xylos-Labs/good-first-issue" alt="GitHub forks"></a> <a href="https://github.com/Xylos-Labs/good-first-issue/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Xylos-Labs/good-first-issue" alt="License: MIT"></a> <a href="https://github.com/Xylos-Labs/good-first-issue/issues"><img src="https://img.shields.io/github/issues/Xylos-Labs/good-first-issue" alt="Open issues"></a> </p>

Welcome!

Good First Issue is an initiative to curate easy pickings from popular projects, so developers who have never contributed to open source can get started quickly.

Open-source maintainers are always looking to get more people involved, but new developers generally think it is challenging to become a contributor. We believe getting developers to fix super-easy issues removes the barrier for future contributions. This is why Good First Issue exists.

Browse all new good first issues at goodfirstissue.xyloslabs.com - new good first issues are listed there.

Tracked repositories

Counts below cover open issues labelled good first issue or help wanted, plus the variants other projects use for the same idea: easy, E-good-first-issue, beginner and good-first-issue. "Open linked PRs" counts the open pull requests that mention a tracked issue number (for example "Fixes #123").

<!-- BEGIN REPOS -->
Repository	Language	Stars	Open issues	Open linked PRs
Xylos-Labs/agent-memory-mini	Python	3	15	5
Xylos-Labs/agent-ops-mini	Python	1	16	0
Xylos-Labs/xylos-llm-apps	Python	0	23	1
Xylos-Labs/dna-promoter-classifier	Python	1	5	0
microsoft/vscode	TypeScript	195410	114	0
kubernetes/kubernetes	Go	128910	100	2
vercel/next.js	JavaScript	143960	11	0
facebook/react	JavaScript	252412	1	0
python/cpython	Python	77939	0	0
golang/go	Go	139475	100	0
rust-lang/rust	Rust	122347	0	0
freeCodeCamp/freeCodeCamp	TypeScript	459930	11	9
firstcontributions/first-contributions	-	57088	1	0
nodejs/node	JavaScript	123564	13	0
supabase/supabase-py	Python	2645	0	0
eym-the-dev/applocktv	Kotlin	4	0	0
loophalt/loophalt	Python	44	65	24
getsentry/sentry	Python	45934	6	0
JeelGajera/jspdf-md-renderer	TypeScript	24	7	5
PicadoLabs/build-with-ai	JavaScript	8	3	0
ironbook-labs/ironbook	TypeScript	0	0	0
aden-hive/hive	Python	11204	195	4
arc53/DocsGPT	Python	18398	10	3
aregtech/areg-sdk	C++	369	11	0
arferreira/rapina	Rust	0	0	0
giselles-ai/giselle	TypeScript	561	0	0
kestra-io/kestra	Java	30454	52	2
kstonekuan/tambourine-voice	Rust	396	3	0
lingdojo/kana-dojo	TypeScript	3963	101	23
mlco2/codecarbon	Python	1959	6	1
petertzy/markdown-reader	Python	48	0	0
sandstorm-io/sandstorm	JavaScript	7079	15	5
foobara/foobara	Ruby	39	0	0
keephq/keep	Python	12582	12	1
<!-- END REPOS -->

The table above is refreshed daily by the refresh workflow (see .github/workflows/refresh.yml). Each count links to that repo's open tracked-issue search on GitHub. The raw data behind the table lives in data/issues.json (issues, with a linked_prs field per issue) and data/pull_requests.json (open pull requests linked to tracked issues).

Adding a new project

You are welcome to add a new project to Good First Issue, and we encourage all projects - old and new, big and small.

Suggest a repository by opening a request issue

To maintain the quality of projects in Good First Issue, please make sure the GitHub repository meets the following criteria:

Requirement	Description
Good First Issues	At least 3 open issues with beginner-friendly labels (good first issue, help wanted, etc.)
Active Maintenance	Recent commits and activity
README.md	Detailed setup instructions
CONTRIBUTING.md	Guidelines for new contributors
License	Valid open source license

Once your suggestion is reviewed and approved, it will be added to the tracked list above.

Add a repository
Add one owner/repo line to data/repositories.txt.
Run the fetch script to refresh the data and the table:
sh
python -m gfi.fetch
Commit data/repositories.txt, data/issues.json, data/pull_requests.json and README.md.

The repo must have open issues labelled good first issue or help wanted and be actively maintained - see CONTRIBUTING.md for the criteria.

How it works

gfi/fetch.py is stdlib-only Python 3.10+. It reads data/repositories.txt, calls the GitHub REST API for each repo (repo metadata, open issues for each tracked label, and open pull requests), writes data/issues.json and data/pull_requests.json, and rewrites the table in this README between the <!-- BEGIN REPOS --> and <!-- END REPOS --> markers. An issue carrying several tracked labels is listed once, with all of them recorded in its matched_labels field. The tracked labels live in the LABELS list in gfi/fetch.py.

sh
# Refresh the data (needs no token for the default repo list,
# but a token raises the limit from 60 to 5,000 requests/hour)
GITHUB_TOKEN=ghp_... python -m gfi.fetch

# Run the tests (stdlib unittest, no network)
python -m unittest discover -s tests -v

A scheduled workflow runs the fetch daily at 06:00 UTC and commits data/issues.json, data/pull_requests.json and README.md back to main when they change.

Contributors

Thanks to everyone who contributes to Good First Issue.

Contributors

License

MIT - see LICENSE.

To preview fetched counts without modifying generated JSON or this README, run python -m gfi.fetch --dry-run. Network requests and authentication behave as in a normal refresh.
