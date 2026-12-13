# 30-day GitHub Copilot lab

A daily, hands-on lab that takes a learner from Beginner toward Intermediate or Proficient in GitHub Copilot Verified Proficiency. Each day's activities run in three practice repos: GH-Training, copilot-practice-api and copilot-practice-web.

## Level goals

These are the levels the lab works toward.

- **Beginner:** The Beginner level represents first contact and early hands-on engagement with GitHub Copilot. A Beginner has used the chat panel on GitHub.com across multiple sessions and projects, and is aware of IDE features such as inline suggestions, inline chat, and the panel sidebar. At this stage, a learner understands what Copilot is, where it can be used, and how it might fit into everyday development workflows.
- **Intermediate:** The Intermediate level has moved beyond first contact, having now experimented with Copilot in different situations and surfaces. An Intermediate is familiar with web-based collaboration features, core IDE features, model management, agent configuration, customization options, and techniques for managing context.
- **Proficient:** The Proficient level represents a developer who can practically apply GitHub Copilot across typical scenarios, demonstrated through consistent hands-on usage across multiple repositories and extended periods. A Proficient user can use many web and IDE features, select appropriate models, and apply customizations to tailor Copilot for specific project needs. They have experimented with extended features and are aware of extensibility/integration options.

## How it works

- **Daily email:** every morning the *Lab daily tickler* workflow opens an issue titled `Lab day N of 30` and assigns it to the learner, so GitHub emails it to them. The issue is a to-do list for that day.
- **Missed days:** anything left unticked on earlier lab issues moves to a **Catch up first** list at the top of the next day's issue, and the old issue closes.
- **Extend the plan:** each email ends with an **Add 2 more days to my plan** link. It opens a ready-made issue; pressing **Create** adds 2 days, and a bot comment confirms the new length.
- **After the plan:** once the plan's days are over, a catch-up issue still appears each day until nothing is left unticked.

The plan lives in `lab/plan.json`, and progress (start date and extra days) in `lab/state.json`.

## Start the lab (learner)

1. Fork GH-Training, copilot-practice-api and copilot-practice-web into your account.
2. In your GH-Training fork, open **Actions** and enable workflows. Forks start with workflows off.
3. Turn on **Issues** under **Settings** > **General** > **Features**.
4. Run **Lab daily tickler** once from the Actions tab. Day 1 starts today; after that it runs every morning on its own.
5. Make sure GitHub can email you: **Settings** > **Notifications** > **Participating** > **Email**.

## Settings (optional)

Set these under **Settings** > **Secrets and variables** > **Actions** > **Variables**:

| Variable | Default | What it does |
|---|---|---|
| `LAB_LEARNER` | the repo owner | GitHub username that gets the daily issue |
| `LAB_TIMEZONE` | `America/Los_Angeles` | Time zone that decides what "today" is |

Each day uses at most one Copilot cloud agent run, so the lab doesn't burn through premium requests.
