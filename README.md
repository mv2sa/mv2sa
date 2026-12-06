# Hi, I’m Marcos Sant’Anna 👋

I’m a software engineering manager at LinkedIn with over a decade of experience in web development. In open source, I build tools that make AI coding agents easier to run, monitor, and configure.

[Find me on LinkedIn](https://www.linkedin.com/in/marcosvsantanna/)

## 🛠️ What I’m building

**See what your agents are doing. Decide what model they try next.**

### 🔎 [Agent Task Timeline](https://github.com/mv2sa/openchamber-agent-task-timeline) — OpenChamber extension

**Who ran what, and when?** See agent names in chat and automatically load earlier calls in Work Status. Matching numbered labels point to the same child chat. Use **Refresh** to check for updates.

<details>
<summary>Watch automatic history loading, numbered agents, and Refresh on desktop and mobile</summary>

*Agent Task Timeline 0.2.1 in stock OpenChamber, with synthetic chat data and a browser-emulated phone. Loading pauses are slowed for readability.*

**Desktop**

![Agent Task Timeline on desktop automatically loads earlier calls, numbers reused review chats, reveals a precise timestamp, and refreshes the results](https://raw.githubusercontent.com/mv2sa/openchamber-agent-task-timeline/d28295f918efcef35f5d8c61ef8d95c37d3cb594/docs/demos/desktop.gif)

**Mobile**

<img src="https://raw.githubusercontent.com/mv2sa/openchamber-agent-task-timeline/d28295f918efcef35f5d8c61ef8d95c37d3cb594/docs/demos/mobile.gif" alt="Agent Task Timeline on mobile auto-loads older calls, distinguishes reused child chats, refreshes the timeline, and opens a child conversation" width="390">

</details>

### 🔀 [OMOS Queues](https://github.com/mv2sa/omos-queues) — OpenChamber extension

**Give your agents a Plan B.** Choose which models OpenChamber tries next, reorder the fallback queue, and preview exactly what will change before you save. [See the queue editor](https://github.com/mv2sa/omos-queues/blob/main/docs/SCREENSHOTS.md)

<details>
<summary>Watch the model picker and diff preview</summary>

**Find a model**

![The model picker filters results and stages the selected model in the fallback queue](https://raw.githubusercontent.com/mv2sa/omos-queues/main/docs/screenshots/find-a-model.gif)

**Copy a queue and review the diff**

![A queue is copied and pasted, then the diff is previewed before returning to the editor](https://raw.githubusercontent.com/mv2sa/omos-queues/main/docs/screenshots/copy-and-review.gif)

</details>

### 🌱 Gaia Terrarium Tracker · *Pre-release*

**A local dashboard and care log for one terrarium or many.** Start with manual records, or connect cameras and sensors if your setup has them. I’m preparing a public, open-source release.

- **Follow enclosure conditions.** Track temperature and humidity across probes, compare readings with saved target ranges, and see where readings are missing.
- **See what changed.** Browse camera frames, notes, and uploads on a timeline, or check a live camera view.
- **Build a timelapse.** Turn saved camera photos from a date range into a downloadable video. Daily Best picks the clearest usable daylight frame from each day, and All Photos lets you filter out blurry, dark, or foggy frames.
- **Keep a resident log.** Record care notes, weights, and lengths for each animal.
- **Share a report.** Choose what to include and export a Markdown report from recorded data.

<details>
<summary>Preview Gaia: overview, trends, and reports</summary>

*Screenshots from the app’s synthetic demo enclosure.*

**Overview** — See the latest sensor readings and camera frame side by side.

![Gaia overview for the sample Arcadia enclosure, showing a probe reading and an illustrated camera frame](assets/gaia/overview.webp)

**Trends** — Compare probe histories and target ranges.

![Gaia trends showing temperature, humidity, and differences between probes over time](assets/gaia/trends.webp)

**Reports** — Choose a date range and sections, then download the result as Markdown.

![Gaia reports showing timeframe and section controls, a generated summary, and the Markdown download button](assets/gaia/reports.webp)

</details>

### 🍴 My forks

- [OpenChamber](https://github.com/mv2sa/openchamber) — A desktop and web interface for OpenCode.
- [OpenCode](https://github.com/mv2sa/opencode) — An open-source coding agent.
- [oh-my-opencode-slim](https://github.com/mv2sa/oh-my-opencode-slim) — Multi-agent orchestration and model routing for OpenCode.
- [Dagu](https://github.com/mv2sa/dagu) — A self-hosted orchestrator for scripts and jobs defined in YAML.

## 🤝 Recent upstream contributions

**June 4–December 4, 2026:** I opened **34 pull requests**, of which **24 merged**, and filed **20 issues** across these four projects.

- **[OpenChamber](https://github.com/openchamber/openchamber) · 20 PRs, 13 merged, 13 issues.** Fixed mobile chat layouts and worktree navigation, and made it possible for [extensions to link to a specific chat message](https://github.com/openchamber/openchamber/pull/7851).
- **[oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) · 11 PRs, 10 merged, 4 issues.** Improved model fallback and agent reliability, including how the tool [distinguishes repeated file reads from legitimate progress](https://github.com/alvinunreal/oh-my-opencode-slim/pull/1683).
- **[OpenCode](https://github.com/anomalyco/opencode) · 2 PRs, 0 merged, 2 issues.** Proposed fixes for [Codex routing after sign-in](https://github.com/anomalyco/opencode/pull/67062) and YAML frontmatter parsing, plus improvements to subagent visibility.
- **[Dagu](https://github.com/dagucloud/dagu) · 1 PR, 1 merged, 1 issue.** Fixed queue controls so [the dequeue action only appears when it’s available](https://github.com/dagucloud/dagu/pull/4242).

## 🌍 Other interests

I’m interested in agentic workflows, automation, and using teams of AI agents for public good. I’d like to explore how agent swarms could help researchers tackle open questions in medicine.
