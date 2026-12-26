# Planning Support

**A prompt that builds your planning system in Claude.**

One central Claude project holds your goals, plan and calendar. It works on its own. If you already have other Claude projects, you can link as many as you like, and each one leaves it a short update. A private page shows you today, this week and your progress.

## Can't Claude projects already talk to each other?

Yes, on the Pro, Max and Ultra plans. One project can [message another](https://code.claude.com/docs/en/claude-projects#message-another-project), or [read it](https://code.claude.com/docs/en/claude-projects#let-claude-read-another-project) if you allow access. As of December 2026, Team and Enterprise plans don't have this. Projects are in beta, so check the current state.

**The built-in feature is enough** if you only want to pass on a decision, ask another project a question, or hand over some work.

**This setup is still useful if you want:**
- **A plan to follow:** steps to tick, a page showing today and your progress, and a monthly review.
- **A record you own:** dated updates in files you can open and edit yourself.
- **To share less:** each project writes a five-line update, and you choose what to leave out. Built-in access opens a project's conversation, threads, files and instructions to Claude in all your other projects.
- **Linked projects on a plan without the built-in feature.**

You can also use both: the built-in messages for quick questions, and this for the plan and the regular updates.

## Do I need other projects?

No. **Linking projects is optional.** It's there so the system can adapt to how you work and to what you already have:

- **You like everything in one place:** use only the central project.
- **You already have projects for work, health or a hobby:** keep them as they are and link the ones that matter to your plan.
- **You're not sure:** start with none and link one later. Nothing needs rebuilding.

## What you need

- A finished plan. The Life Organiser gives you one for 90 days. Any other method works too, because Claude first turns your plan into one simple format.
- A Claude plan with Projects, the kind with a project chat and threads. They were in public beta in December 2026, so check the current state: https://code.claude.com/docs/en/claude-projects
- A free GitHub account, if you want automatic updates from linked projects or a shared file for your steps. No coding needed.
- Optional: Google Calendar, connected at https://claude.ai/customize/connectors

## How to use it

1. **Make your plan first.** Request [The Life Organiser](https://lifestylebusiness.com/the-life-organiser/) through its form, run it in a separate Claude chat, and save the finished plan. Already have a plan? Use that.
2. At https://claude.ai/code, open Projects and create a new project, for example "My 2027".
3. Open [prompt.md](prompt.md), press the **Copy raw file** button above the text, and paste it into the project chat. Then answer the questions. Have your plan ready to paste or upload. You can stop and come back at any point.

## What you get

| Part | What it does |
|---|---|
| Your plan | Goals, small steps, a weekly rhythm and a minimum for bad weeks |
| A private GitHub repo | The steps you tick, and short updates from your other projects |
| Linked projects (optional) | As many as you like, or none. Add, pause or remove one at any time |
| A private page | Today, this week, your progress and your calendar |
| Reviews | A short message each month: what moved, what slipped, one focus |

Every stage from the repo onwards is optional, so you can stop when you have enough.

## Good to know

- Your own planning repo should be **private**. Only this prompt is public.
- The page can't save to GitHub by itself. A daily scheduled task carries your ticks over.
- Scheduled tasks and projects use up some of your Claude plan's allowance.
- Claude's features change, so some steps may look different from what's described here.

## Credits

- For the 90-day plan, this system was built around **The Life Organiser by Ali Abdaal**. His prompt is **not included here**. Get it from him, through the form on his page: https://lifestylebusiness.com/the-life-organiser/ (free; signing up also subscribes you to his newsletter, and you can opt out). Please don't repost his prompt or add it to copies of this file. This project isn't affiliated with him or endorsed by him.
- The page's design step (Stage 5) uses ideas from **antialgorithm by mankidev**, MIT licence: https://github.com/mankidev/antialgorithm
