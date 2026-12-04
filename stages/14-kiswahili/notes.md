# Stage 14-kiswahili

A second language: Kiswahili. The design's header already has the link, it
just doesn't go anywhere. Rename after recording if it ends up elsewhere.

## Before recording

- Stage 13 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.
- Click "Kiswahili" in the header once: nothing happens.

## What the agent should notice (don't tell it)

- The TYPO3 way: a language is part of the site configuration
  (`config/sites/main/config.yaml`, e.g. `languageId: 1`, `sw_KE.UTF-8`,
  base `/sw/`). Content is translated record by record (pages, content
  elements, news, events), labels in templates through XLF files
  (`sw.frontend.xlf` next to `frontend.xlf`). The core sets `hreflang` and
  the language menu comes from the site configuration. A web developer
  would think of i18n files and a locale in the URL: close, but content
  translations are records editors work with in the page module.
- Fallback: what happens to a content element that has no Kiswahili
  version yet? Show the English one, or hide it? A decision for the human.
- More than content: the form (labels, error messages, the confirmation),
  the search (ke_search indexes per language), the news and event dates
  (month names in Kiswahili), the lightbox labels, the 404 page.
- The current English language says `locale: en_US.UTF-8` and
  `flag: us`. For a Kenyan municipality, `en_KE` and the Kenyan flag would
  fit better. A nice catch if the agent notices.
- The translations are machine-made. For a public authority a native
  speaker has to check them before going live.

## The prompts

1. What you see:

       The Kiswahili link in the header doesn't work yet. The municipality
       wants the whole site in Kiswahili too.

2. The question worth asking (new, and quality matters):

       Who should translate the texts, and what happens to pages that
       aren't translated yet?

   Decide in your own words.

3. Look:

       Show me the home page in Kiswahili.

4. If it hasn't mentioned the form or the search:

       Do the contact form and the search work in Kiswahili too?

## What to point out

- Ask the audience: they read Kiswahili. Is the translation any good? Best
  live moment of the talk.
- The TYPO3 way: languages per site, translations as records, labels in
  XLF. Editors translate in the backend, side by side.
- Machine translation is a draft. The human decides who checks it before
  it goes live.
- Fallback rules are an editorial decision, not a technical one.

## As recorded

1. we still need the language menu
2. searching for ardhi there is no result
3. How to translate the contact form?
4. go

Short, and the beginner tested the result themselves: "ardhi" (land) found
nothing in the Kiswahili search.

Built:
- Site language Kiswahili: language 1, `/sw/`, `sw_KE`, flag `ke`, fallback
  to English content. The menu code was already there; it showed nothing
  with one language.
- Kiswahili is not among the languages TYPO3 knows (checked: not in
  `Locales.php`), so `ext_localconf.php` registers `sw`. Without it the
  labels stay English.
- `sw.frontend.xlf`, `sw.news.xlf`, `sw.form.xlf`; `seed-kiswahili.php`
  translates 29 page titles and URLs (`/sw/mapato-malipo/kodi-ya-ardhi`), the
  home page and the Contact page.
- Search: ke_search only indexes translations with their own content. A hook
  indexes the English fallback content under the Kiswahili title. "ardhi"
  now finds "Kodi ya ardhi". News stay English-only in the index.
- Contact form: translated through XLF keys, not as content. Error messages
  written in the YAML moved to XLF (YAML text is never translated). The
  office mail stays English whatever the visitor's language. ALTCHA switches
  to Kiswahili by itself from `<html lang>`.

Worth pointing out:
- "A native speaker should check the Kiswahili wording; I wrote it myself."
  Ask the audience in Diani.
- The TYPO3 way: languages per site, translations as records, labels in XLF,
  a form translated by keys. Fallback means untranslated pages still work.
- It listed what stays English: content of most pages, news, events, site
  settings (top bar, opening hours, footer note), the search filter.
- Not tested: actually sending the form in Kiswahili (needs the puzzle
  solved in a browser), and a fresh install.
- Not noticed: English is still `en_US` with the US flag.
