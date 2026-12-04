# Stage 10-fresh-install

Clean-up after stage 09: two bugs on a fresh install, and "new" finds
nothing. It's a new session, so the agent doesn't remember stage 09. The
beginner passes on what they read in its report. Rename after recording if it
ends up elsewhere.

## Before recording

- Stage 09 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.
- Try it once: search for "new" on https://demo.ddev.site/: no results.

## What is really going on (don't tell the agent)

- MySQL/MariaDB full-text search skips words under 4 letters and stopwords
  (`ft_min_word_len`, `ft_stopword_file`). "new" is both. Changing it is a
  database server setting, and the municipality is on shared hosting
  (stage 09), where you usually can't.
- Fresh install: the page IDs in the site settings (search page 16, menus
  22/23, 404 page 33) don't match the IDs a fresh import creates. The search
  form lands on "Access to information".
- Fresh install: every news item gets the "Education" category on top of its
  own.

## The prompts

1. What the editor sees:

       Searching for "new" finds nothing, but there are news items with that
       word.

2. When it suggests changing the database server settings, name the
   constraint again:

       Remember, the municipality has simple shared hosting. Will that work
       there?

   Decide from what it suggests, in your own words.

3. The bugs from the last report, briefly:

       Last time you found two bugs on a fresh install: the search form goes
       to the wrong page, and all news get the "Education" category. Fix
       them.

4. Check it, if it doesn't do it by itself:

       Install it fresh and show me that the search works.

## What to point out

- The agent has no memory between sessions. The human carries the context:
  "Last time you found…". The report from stage 09 was worth reading.
- The shared-hosting constraint comes back: a fix that only works in DDEV is
  no fix. The human remembers the constraint, the agent the details.
- Fresh-install bugs: references by ID break when content is imported. The
  TYPO3 way is worth a sentence (site settings, initial content in the site
  package).

## As recorded

1. try installing the project fresh, do the import scripts etc work?
2. fix the uids with a listener like the editor group
3. draft the commit message

Different from the plan: only the fresh install, and the beginner chose how
to fix it ("a listener like the editor group", from what they'd seen in
stage 05). Not done: every news item gets the "Education" category on a fresh
install. "new" finding nothing is left as it is: a three-letter stopword,
not worth a database server setting on shared hosting.

How the agent tested it: it cloned the repository into its scratchpad and
started a second DDEV project, `demo-fresh`, so the real demo stayed
untouched. The safety check stopped it from deleting `public/` in the first
clone, so it made a second clone. At the end it listed what it left behind
(two clone folders, the running `demo-fresh`) and how to remove it.

Built:
- `RemapSitePageUidsOnPackageInitialization`: when `data.xml` is imported,
  a listener points the site settings (menus, search page, 404 page) at the
  new page uids. The same mechanism as the editor group in stage 05.
- A "Fresh install" section in the README with every command and why it's
  needed (`ddev restart`, `typo3 setup --force`, `git checkout` of
  `settings.php`, `ke_search:indexing`), plus "Starting over".
- Checked in the clone: `/`, `/search`, `/typo3/` answer 200,
  `/does-not-exist` 404, menus and search form correct.

What to point out:
- A clean test environment next to the real one: the agent cloned instead of
  dropping your database (compare stage 05, where it wanted to drop it).
- The beginner steers the solution with what they learned earlier.
- Read the end of the report: it says what it left running.
