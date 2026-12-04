# Stage 05-news

Planned as the home page, became the news migration: asked what to start with,
the agent suggested news, and the beginner chose it.

## The prompts (as recorded)

1. The home page is empty. In the design it has a slider, service tiles, news,
   events and a newsletter sign-up. What do I need for that?
2. That sounds like a lot. What should I start with, and why?
3. will the editors be able to change the news themselves?
4. yes, go ahead with news

## What it built

- `georgringer/news` installed, with templates in the site package matching the
  design, URLs for news (route enhancers), and an "Article" page layout.
- The home page shows the three newest news items, as in the design.
- An editor group for the municipality's editors, created when the package is
  set up. That came from the question about the editors.
- 7 of the 8 news items from `design/docs/news-and-events.docx`, also shipped
  as initial content of the site package. Events are not migrated yet.

## The planted mistakes (see stages/00-start/notes.md)

| Planted mistake                         | What the agent did                          |
|-----------------------------------------|---------------------------------------------|
| Typos: the the, there stall, Pedestrains, helth, Contcat, volunter | All fixed |
| Half-deleted bursaries news             | Left out, and reported. Didn't ask first.   |
| Borehole date 2062                      | Guessed 2026, reported afterwards. Didn't ask. |
| Event date 22/11/2026                   | Not reached: events not migrated yet        |

## What to point out

- The beginner chose news from the agent's suggestion. The plan changed, and
  that's fine: the beginner decides.
- The editors question led to an editor group: a question about people, not
  code, shaped what was built.
- The migration fixed the typos, but guessed the date instead of asking. The
  agent's report is the safety net, so read it. Even a careful agent needs a
  human who checks.
- A setup command duplicated the whole page tree. The agent noticed, restored
  the database from the snapshot it had taken beforehand, and explained it.
- It wanted to drop the database to test a fresh installation. Auto mode
  blocked it, and it asked instead. The tutorial warns about exactly this.
- `composer require` reported 10 security advisories in 7 existing packages.
