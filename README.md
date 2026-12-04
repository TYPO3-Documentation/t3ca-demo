# AI meets TYPO3: the demo project

The TYPO3 site an AI agent (Claude Code with the
[TYPO3 Dev Companion](https://github.com/TYPO3/dev-companion)) built for
"Mto Safi", a fictional municipality on the Kenyan coast. It was built step by
step for two talks at TYPO3 Camp Africa 2026 in Diani. Each step is a tag
`stage-<NN-slug>`.

- **Slides:** open `slides/index.html` (part 1) or `slides/part2.html` (part 2)
  in a browser. The photos are not in the repository.
- **Handout:** [`handout/handout.pdf`](handout/handout.pdf)
- **Every stage:** `stages/<NN-slug>/dialogue.md` (the prompts and answers),
  `notes.md` (what to look out for), `session.cast` (the recording, play it
  with `./stage play <NN>`)
- **Questions and the online workshop:**
  [Discussions](https://github.com/TYPO3-Documentation/t3ca-demo/discussions)

## Fresh install

A clone holds the code and the configuration, not the database or the files in
`fileadmin/`. These steps bring it up as https://demo.ddev.site/ with the
content the sitepackage ships (`packages/mtosafi_sitepackage/Initialisation/`).

    ddev start
    ddev composer install
    ddev restart
    ddev exec bash -c 'TYPO3_DB_DRIVER=mysqli TYPO3_DB_HOST=db TYPO3_DB_PORT=3306 \
        TYPO3_DB_DBNAME=db TYPO3_DB_USERNAME=db TYPO3_DB_PASSWORD=db \
        TYPO3_SETUP_ADMIN_USERNAME=admin TYPO3_SETUP_ADMIN_PASSWORD="<password>" \
        TYPO3_SETUP_ADMIN_EMAIL=admin@example.com TYPO3_PROJECT_NAME="Mto Safi" \
        TYPO3_SERVER_TYPE=other vendor/bin/typo3 setup --force --no-interaction'
    git checkout config/system/settings.php
    ddev exec typo3 ke_search:indexing

What each step is for:

- `ddev restart` is not optional. DDEV writes `config/system/additional.php`
  (database and trusted hosts) only on a start that finds TYPO3 installed, and
  the first start ran before `composer install`.
- `typo3 setup` creates the tables and the backend user `admin`, and sets up
  every extension. For the sitepackage that imports the page tree, the news, the
  events, the home page and the search from `data.xml`, and creates the backend
  user group "Editors". Choose a password with upper and lower case letters, a digit and a
  special character, or the setup refuses it.
- `--force` is needed because `config/system/settings.php` is in the repository.
  The setup rewrites that file: it drops the extension configuration and writes
  a new encryption key and install tool password. `git checkout` restores the
  committed one; the installation runs on it.
- `typo3 extension:setup` alone does not work on an empty database: it logs in
  the command line user before it creates any table and fails with
  `Table 'db.be_users' doesn't exist`.
- The search index is built by `ke_search:indexing` only, nothing builds it on
  its own.

Log in at https://demo.ddev.site/typo3/ as `admin`.

After the setup, `git status` shows `config/sites/main/config.yaml` and
`settings.yaml` as changed. The import gives the pages new uids, and the
sitepackage points the menus, the search page and the 404 page at them (see
"Page uids in the site settings" in `packages/mtosafi_sitepackage/README.md`).
Keep the change in your installation and do not commit it.

### Starting over

The setup refuses a database that holds tables already, so it cannot run twice
on the same installation. Remove the project with its database and run the
steps again:

    ddev delete --omit-snapshot --yes
    git checkout config/

## Seed scripts

The content in `data.xml` is not edited by hand. It is written by the scripts in
`Build/Initialisation/` and exported from there; the order and the export
command are in `packages/mtosafi_sitepackage/README.md`.

## The talk: recording and presenting the stages

The talk is shown as recorded stages rather than live, so it needs neither the
AI's time nor the internet.

- `demo/` is the TYPO3 project the AI builds, a git repository of its own. Each
  stage is a tag `stage-<NN-slug>` in it.
- `stages/<NN-slug>/` keeps what git cannot: the recorded AI session
  (`session.cast`), the database (`db.sql.gz`), `fileadmin.tar.gz`, and
  `notes.md` with the prompt and what to point out.
- `./stage` moves between them. `./stage help` lists the commands.

### Recording, at home

    sudo apt install asciinema        # once
    ./stage record 01-ddev-setup      # work with the AI in demo/, then type exit
    ./stage record 02-site-package
    ./stage list

`./stage save <NN-slug>` saves the current state without a recording.

### Before travelling

Switch the Wi-Fi off, then:

    ./stage rehearse

It switches to every stage in order and checks that the site answers.

### On stage

    ./stage play 2      # replay the AI session of stage 2, sped up
    ./stage go 2        # show its result in the browser
    ./stage next

`SPEED=8 ./stage play 2` replays faster. While Claude thinks, only the spinner
moves; `play` squeezes each such stretch to 1.5 seconds (`squeeze-cast`).
`THINK=5` keeps more of it, `THINK=0` plays the recording unchanged.

### Reading instead of watching

`stages/<stage>/dialogue.md` holds the prompts of a stage and the answer Claude
gave at the end of each turn, without tool calls and their output. `./stage
save` writes it from Claude Code's session log, which only exists on the
computer the stage was recorded on. To write it again:

    ./extract-dialogue stages/12-contact-form          # final answers only
    ./extract-dialogue stages/12-contact-form --all    # also Claude's notes in between

### Handout

[`handout/handout.pdf`](handout/handout.pdf): the talk's takeaways on four pages, with the prompts,
the commands and the official links. `handout/make-pdf` writes it from `handout/handout.html`.

### Repository

This branch holds both: the TYPO3 project at the top level, and the talk
material in `slides/`, `stages/`, `handout/` and the scripts. Until
2026-12-04 the talk material lived on its own branch `presenter`.

`./stage` switches a second clone of this repository in `demo/` between the
stages, so that this one stays as it is. To set it up:

    git clone git@github.com:TYPO3-Documentation/t3ca-demo.git t3ca-2026
    git clone git@github.com:TYPO3-Documentation/t3ca-demo.git t3ca-2026/demo

From stage 02 on, the dev companion's skills are not in git: they are copies
that go stale. After `./stage go 2` or later, generate them once with
`ddev exec vendor/bin/typo3-dev-companion install --agent=claude`, or
`update` where they were installed before.

The recordings are finished. To record more, keep in mind that `demo/` and this
folder now push to the same branch: `./stage save` commits the code in `demo/`
and the recording here, so pull one into the other before you push.

### License

GPL-2.0-or-later, like TYPO3. See `LICENSE`.
