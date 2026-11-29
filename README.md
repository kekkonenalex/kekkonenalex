# Hi, I'm Alex Kekkonen 👋

**AI Development Lead at [JIS Automation](https://www.jis.fi)** · Finance student at **Hanken School of Economics**

I build practical AI systems: LLM-powered agents, automation pipelines and full-stack apps that people actually use. With a background in finance, I focus on turning AI into working tools that solve real business problems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-alexkekkonen-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexkekkonen/)
[![Email](https://img.shields.io/badge/Email-alexkekkonen67%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:alexkekkonen67@gmail.com)

---

## 🔧 What I work with

- **AI & LLMs:** Anthropic Claude API, AI agents, Model Context Protocol (MCP), Claude Code skills, multi-agent workflows
- **Languages:** Python, TypeScript, JavaScript, SQL
- **Web:** Next.js, React, Tailwind CSS, PWAs
- **Data & backend:** Supabase / PostgreSQL (Row Level Security, RPC functions), REST APIs
- **Automation & DevOps:** GitHub Actions, Vercel cron, Selenium, Excel automation (openpyxl, SheetJS)

## 🚀 Featured projects

### Otso: a personal AI assistant *(private, code available on request)* · [architecture map](https://kekkonenalex.github.io/otso-map/)
<img src="assets/otso-banner.png" alt="Otso's mark, a bear's head drawn in green aurora rays under an aurora curtain, beside the wordmark OTSO" width="100%">

My own AI assistant, named after the bear of Finnish folklore. It runs around the clock on a small Azure server and talks to me in Telegram and a private web app, by text or by voice. It plans my day from my calendar, Moodle and email, logs expenses, answers in Finnish or English, and asks before doing anything it can't undo. It's built to be cheap: a fast Claude model by default, the larger one only for hard reasoning, and it keeps working when the API credit runs out.

**Otso Markets**, its portfolio analyst, is a second Telegram bot. It follows my holdings across three brokers every hour, explains big moves with sources, scores each holding nightly with four statistical models, keeps a paper portfolio to grade its own calls, and writes a weekly review.
`Python` `Anthropic API` `Telegram Bot API` `Azure` `Tailscale` `SQLite` `Deepgram`

### [World Cup 2026 Predictions](https://github.com/kekkonenalex/worldcup-2026) · [live site](https://www.wc2026-predictions.site/)
A full-stack prediction game with group-stage scores, knockout brackets, awards, private leagues and live leaderboards. It includes a custom scoring engine, automated match sync from the football-data.org API, and email reminders.
`Next.js 16` `TypeScript` `Supabase` `Tailwind` `Vercel` `Resend`

### [Kulujenseuranta: expense tracker PWA](https://github.com/kekkonenalex/kulujenseuranta)
A mobile-first expense tracker with budgets and forecasting. Its secure, least-privilege token API lets an iPhone Shortcut and a personal **AI assistant** log, read and undo expenses.
`JavaScript` `Supabase` `PostgreSQL RLS` `PWA`

### [dotfiles: AI developer environment](https://github.com/kekkonenalex/dotfiles)
Custom Claude Code skills (multi-agent councils, judge-and-synthesise runs, self-verification modes), a TypeScript MCP server for live web search, and cross-platform bootstrap scripts.
`Claude Code` `MCP` `TypeScript`

### Flight Deal Agent *(private, code available on request)*
An autonomous agent that monitors flight prices hourly. It uses an LLM-in-the-loop to summarise deals, has a pluggable data-source interface and sends deduplicated email alerts.
`Python` `Anthropic API` `GitHub Actions` `Supabase` `pytest`

### Vinted Reseller Automation *(private, code available on request)*
Scheduled inventory and sales tracking for a reselling side business. It scrapes listings, detects sales automatically and generates Excel profit reports.
`Python` `Selenium` `openpyxl` `GitHub Actions`

---

📫 Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/alexkekkonen/).
