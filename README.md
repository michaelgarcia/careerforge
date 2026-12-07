<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" alt="CareerForge: your next job, forged from your real career." width="100%">
</picture>

<br>

**Your AI job search partner. It finds the roles worth your time, writes applications that sound like you,<br>and preps you for every interview, using only what you've actually done.**

<br>

[![License: MIT](https://img.shields.io/badge/license-MIT-f97316?style=flat-square)](LICENSE)
![Runs in Claude Desktop](https://img.shields.io/badge/runs%20in-Claude%20Desktop-d97757?style=flat-square)
![No coding needed](https://img.shields.io/badge/no%20coding-needed-2ea44f?style=flat-square)
![Your data in a private folder](https://img.shields.io/badge/your%20data-private%20folder-555?style=flat-square)

[What it does](#-what-careerforge-does-for-you) · [Get started](#-get-started) · [How it works](#-how-it-works)

</div>

---

## ✨ What CareerForge does for you

<table>
<tr>
<td width="50%" valign="top">

### 📝 Applications that sound like you

A resume and cover letter tailored to each posting in minutes, plus answers to the tricky application questions. Every line comes from your real experience, so it reads like you at your best.

> 💬 *"Tailor my resume for this posting."*

</td>
<td width="50%" valign="top">

### 🔎 New jobs come to you

CareerForge searches LinkedIn and the career pages of the companies you're watching, drops the roles that break your dealbreakers, and ranks the rest. Run it whenever you like, or have it run every morning.

> 💬 *"Find me new jobs."*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎯 Know which jobs are worth it

Paste any posting and get a fit score with clear reasons, a check against every requirement, and an honest apply-or-skip call, plus the gaps you'd want to close.

> 💬 *"Is this a good fit?"*

</td>
<td width="50%" valign="top">

### 🎤 Walk into every interview prepared

Company research, the shape of the interview loop, likely questions for each round matched to your own stories, and a story bank to rehearse from.

> 💬 *"I have an interview at Acme on Tuesday."*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 Discover where you fit best

See which roles suit your background in today's market, with real postings, pay ranges and work-life balance. Then sharpen a positioning statement that guides everything else.

> 💬 *"What roles fit me?"*

</td>
<td width="50%" valign="top">

### 📋 Never lose track

Every application, its stage, how long since you last heard, and what to follow up on, along with your notes from each recruiter call.

> 💬 *"What should I follow up on?"*

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 💰 Negotiate with confidence

When an offer arrives, get pay research for the role and location so you know what's fair and where to push.

> 💬 *"They made me an offer. Is it any good?"*

</td>
</tr>
</table>

---

## 🚀 Get started

> [!NOTE]
> **What you need:** a paid Claude plan (Pro or higher) and two free apps. Setup takes about ten minutes, and you don't need a terminal.

1. **Install Claude Desktop** from **https://claude.com/download**. CareerForge runs in its **Code** tab.
2. **Install Git** from **https://git-scm.com/downloads** (on Windows, "Git for Windows"; on a Mac, typing `git` in Terminal offers to install it).
3. **Get CareerForge.** In Claude Desktop, open the **Code** tab, choose any folder (for example `Documents`), and say:
   > *"Clone https://github.com/michaelgarcia/careerforge into a folder called CareerForge."*

   <details><summary>Prefer a terminal?</summary>

   ```
   git clone https://github.com/michaelgarcia/careerforge.git CareerForge
   ```
   </details>
4. **Start a new session in the `CareerForge` folder and say "hi"**, or just ask for what you need. The first time, CareerForge offers a one-minute setup: it creates your private `user_data/` folder and installs what it needs (including Python, with your OK).

> [!IMPORTANT]
> Use the **Code** tab of Claude Desktop. Claude.ai Projects (Cowork) can't run scripts or write files, and CareerForge needs both.

That's it. From here, you [just ask](#-how-it-works).

---

## 🔥 How it works

### 💬 Just ask

Ask in plain English, like you would a career coach. There are no commands to learn and nothing to fill in first. Paste a posting, name a company, or say what's going on. If a request needs something CareerForge doesn't have yet, it tells you and offers to set it up.

- 🔎 **Looking for roles?** *"Find me new jobs"* · *"What roles fit my background?"*
- 🎯 **Found a posting?** *"Score this job: [link]"* · *"I want to apply to [link]"*
- 🎤 **Got an interview?** *"I have an interview at Acme on Tuesday"* · *"Research Acme for me"*
- 📋 **Keeping track?** *"I applied to Stripe"* · *"What should I follow up on?"*
- 💰 **Got an offer?** *"They made me an offer. Is it any good?"*

Say **"help"** any time to see where things stand. The [usage guide](docs/usage.md) lists everything you can ask, plus optional shortcuts.

### ⚒️ The more it knows, the better it gets

You can start without any of this. But this is where the results come from: every resume, fit score and interview prep is built from your story and aimed at your direction. CareerForge helps you build both, and you can add to them any time.

<table>
<tr>
<td width="50%" valign="top">

### 📂 Share your story

Drop whatever you have into one folder, `user_data/knowledge_base/sources/` (it appears after the first-time setup): resumes, your LinkedIn PDF, performance reviews, project write-ups, talk slides. PDF, Word, text or images, no tidying needed. Then say *"Build my profile."*

Remembered a project that isn't written down? Say *"I worked on…"* and CareerForge interviews you for the details.

</td>
<td width="50%" valign="top">

### 🧭 Set your direction

Tell it what you want, in a sentence:

> 💬 *"Remote or Chicago, $180k minimum, staff-level AI roles, no crypto."*

Not sure yet? Once your story is in, ask *"What roles fit me?"* CareerForge maps the roles that suit your background, then helps you sharpen your positioning.

</td>
</tr>
</table>

```mermaid
flowchart LR
  Y["💬 You ask<br/>in plain English"] --> H{{"⚒️ CareerForge"}}
  S["📂 Your story<br/>every fact traced to its source"] -. tailors .-> H
  P["🧭 Your direction<br/>location · salary · roles"] -. aims .-> H
  H --> C["🔎 Find jobs"]
  H --> D["🎯 Score fit"]
  H --> E["📝 Write applications"]
  H --> F["🎤 Prep interviews"]
  H --> G["🧭 Explore roles"]
  classDef hub fill:#f97316,stroke:#c2410c,color:#ffffff,font-weight:bold
  class H hub
```

### 🛡️ Built on trust

<table>
<tr>
<td width="33%" valign="top">

**✅ Never makes things up**

Every claim in a resume or cover letter traces back to one of your own documents. If you haven't done it, CareerForge won't say you have. It tells you where your gaps are instead.

</td>
<td width="33%" valign="top">

**🔒 Private by design**

Your documents and applications live in one private folder on your computer. They are never added to the project or published to GitHub, and updates never touch them.

</td>
<td width="33%" valign="top">

**🗣️ Your voice, not a template**

CareerForge chooses and frames your real experience for each role. It never swaps in a generic persona or inflates titles and numbers.

</td>
</tr>
</table>

---

## 🔒 Your data and updates

- **Everything personal lives in `user_data/`.** It's the only folder worth backing up.
- **To update, say *"update CareerForge."*** It backs up your data first, shows what's new, then updates.

> [!WARNING]
> Never delete the CareerForge folder and clone it again to fix a problem: that deletes your data too. Ask CareerForge to fix it, or restore a backup.

Backups, restoring, syncing to the cloud and upgrading older installs: see [Your data and updates](docs/usage.md#your-data-and-updates).

## 📚 Learn more

[Usage guide](docs/usage.md) · [What's new](CHANGELOG.md) · [MIT License](LICENSE)
