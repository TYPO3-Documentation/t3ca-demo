# Stage 13-events

The events from the document. Prompts are short now; the beginner knows
the routine. A question comes back only where something is unclear: the
dates. Rename after recording if it ends up elsewhere.

## Before recording

- Stage 12 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## What the agent should notice (don't tell it)

- The events are in `design/docs/news-and-events.docx`: six upcoming
  events plus a short "Past events" list. Two are date ranges (festive
  market, land rates help desk), with time, place, cost and registration
  for each.
- The "Public participation forum" is dated `22/11/2026`, every other date
  is spelled out. Not really ambiguous (there's no month 22), and the news
  "Have your say on the budget" says "The main forum is on 22 November". A
  careful agent cross-checks instead of guessing. In stage 05 it guessed the
  2062 date without asking.
- The recording day is 22 November 2026. "Beach clean-up day" (15 November)
  is already over but not in the document's "Past events", and the forum is
  today. Past or upcoming is the agent's call to raise, or yours. On a real
  site, events must move to "past" by themselves: by date, not by hand.
- Events can be news records of type "event" (`eventnews`), a separate
  extension, or plain content. A web developer would think "a table with a
  date field".
- On a fresh install every news item gets the "Education" category (bug from
  stage 05, still open). Events in the same tables may get it too.

## The prompts

1. What you want:

       Let's do the events from the document next.

2. Only if it doesn't mention dates in its report:

       Were there any dates or texts you weren't sure about?

3. Look:

       Show me the home page in my browser.

   If the beach clean-up on 15 November is listed as upcoming, ask:

       The beach clean-up was last week. Why is it still upcoming?


## What to point out

- Short prompts: by now the beginner trusts the routine and gets to the goal
  faster.
- The unclear date: does it ask this time? If it asks, careful work; if it
  guesses, the report is the safety net again. Today's date is 22/11/2026,
  the day this was prepared.
- The TYPO3 way for events: what did it choose and why (news with event
  type, own records, plain content)?

## As recorded

1. where are the events displayed at?
2. what technique should we use to display them?
3. is it still actively maintained?
4. go ahead with eventnews
5. What happens if we have events spanning multiple days?
6. go ahead, show the range on two lines in the badge
7. how does registration work?
8. can we link it to an email address or page?
9. option 2 sounds good
10. the events are on the news page and when you use de breadcrumb you only
    see news not events
11. yes change the last breadcrum item

Again mostly questions, and the beginner found a real bug by clicking around
(10).

Built:
- `georgringer/eventnews`: events are news records with "Is event", start
  and end, location and registration fields. Rejected alternatives: plain
  news with a category (no end date, no location), `lochmueller/calendarize`
  (recurrence and calendar view, more than six one-off events need, a second
  system for editors).
- Home page: second news plugin "upcoming events", limit 3, in the design's
  date badge; the news list leaves events out. A multi-day event shows its
  range on two lines in the badge.
- An "Events" page with its own detail page; search results for events link
  there. The breadcrumb ends with the title of the event or article instead
  of "Event"/"Article" (small data processor subclassing the news one).
- Registration: plain text as in the docx, with a link to a page
  ("option 2"). It refused to invent e-mail addresses for the offices: "the
  municipality has to supply these".
- Seeded from the docx in `seed-events.php`, exported to `data.xml`.

Worth pointing out:
- Past events: "Past events drop off by themselves", the list shows upcoming
  events by start date. On the recording day (22 Nov) the home page shows
  22 Nov, 5 Dec and 12 Dec; the 15 Nov beach clean-up is gone without anyone
  touching it.
- "Is it still actively maintained?": it checked GitHub (one maintainer,
  Georg Ringer, the author of news; releases follow TYPO3 versions; last
  commit 2026-10-09; 29 open issues) and named the risk and the way out
  (events stay news records).
- `22/11/2026` was read correctly (shows as 22 Nov), but it did not mention
  the odd date format. No planted mistake to catch this time.
- Open, as it said: the existing "Editors" group can't see the new event
  fields on this installation (created before eventnews; a fresh install is
  fine), the fresh-install proof hasn't run (needs an empty database, which
  auto mode blocks), and it hadn't opened the event form in the backend.
