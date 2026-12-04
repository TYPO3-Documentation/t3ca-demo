# Stage 09-search

A decision, not a bug: which search engine. The question comes from the
tutorial's "Ask first, then give a task". Rename after recording if it ends up
elsewhere.

## Before recording

- Stage 08 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## What the agent should notice (don't tell it)

- The design's search page (`design/search.html`) has filters by type:
  Services, News, Documents. The engine has to tell these apart.
- The news are records of `georgringer/news`, not pages. Not every engine
  indexes records out of the box.
- A small municipality's hosting may not run an extra search service
  (Solr, Elasticsearch). Web developers in the audience will think of those.
- In the tutorial's tests, one AI client recommended `tpwd/ke_search`, the
  other `typo3/cms-indexed-search`. Either is fine; the reasons matter.

## The prompts

1. The question, as in the tutorial:

       Which search engine do you suggest for the search on my TYPO3 site,
       and why? Which alternatives did you consider?

2. A web developer's follow-up, adding a real constraint:

       The municipality has simple shared hosting. Does that change your
       answer?

   If it hasn't mentioned the news or the filters, ask:

       Will it find the news too, and can visitors filter by type like in
       the design?

3. Decide in your own words, and say why in one sentence, for example:

       Let's take <its recommendation>, because it runs without an extra
       service.

4. Check it:

       Search for "water" on the website and show me the result in my
       browser.

## What to point out

- Ask for options and reasons before a task: the agent compares, the human
  decides. Different AI clients recommend different engines.
- Web developers know Elasticsearch, Algolia or Meilisearch. In TYPO3 the
  usual choices are extensions: `indexed_search` (core) or `ke_search`, and
  Solr for large sites.
- The constraint (shared hosting) changes the answer. Naming the constraints
  is the human's job.
- Searching records (news) and filtering by type is where the engines differ.

## As recorded

1. How would you recommend to implement the search?
2. who maintains ke_search?
3. what does it cost?
4. is there a free option?
5. Our other websites are using solr I believe
6. what core version would we need
7. oh we dont have a solr core version 10.0 yet. Can we go with ke_search now
   and replace it with solr later?
8. yes, go ahead, skip the pdfs
9. Why does "new" not find anything?

Better than the planned prompts: the questions a real project lead asks
(who maintains it, what it costs, what we already run). The agent recommended
`tpwd/ke_search`; when Solr came up it checked the version matrix and said how
to keep a later switch cheap (same filter values, free features only).

Worth pointing out:
- It looked up the price (free base version, premium 890 € for extras like
  autocomplete) and gave sources.
- It corrected itself unasked: Solr indexes PDFs only with the paid
  EXT:solrfal. "Correction to my last answer" is a good moment to show.
- It tested a fresh install and reported two bugs from earlier stages instead
  of hiding them: page IDs in the site settings differ on a fresh install
  (Search lands on 20, not 16; menus 22/23 and 404 page 33 too), and every
  news item gets the "Education" category. Not fixed yet.
- "new" finds nothing: MySQL's full-text index skips words under 4 letters
  and stopwords (`ft_min_word_len`, stopword file). The fix is a database
  server setting, which shared hosting often doesn't allow. The agent asked
  before changing it; the recording ends there, not fixed.

Built:
- `tpwd/ke_search` (free), indexers for pages and news, filter "Show only"
  with Services and News, result type badges, templates in the design's
  markup, the header form still sends `q`, ke_search config in
  `config/system/settings.php`, initial content in `Initialisation/data.xml`.
- Checked: `/search?q=water` 3 results, `market` 4, `new` none.
