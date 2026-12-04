# Stage 02-dev-companion

Follows "Connect the TYPO3 Dev Companion" in the Getting Started tutorial:
https://github.com/TYPO3-Documentation/TYPO3CMS-Tutorial-GettingStarted/pull/919

## Before recording

- The laptop-wide dev companion entry is off (`claude mcp list` shows no
  `typo3-dev-companion`), so Claude starts without it, like on a newcomer's laptop.
- `ddev start` in `demo/`.
- Plain terminal tab, not inside tmux; window about 100 × 30 with a large font.

## The prompts

1. Start Claude in the recording (`claudia t3ca-02` or `claude`), then:

       Install https://github.com/TYPO3/dev-companion as a development
       dependency in this DDEV project, and configure it so that my AI client
       can use it.

2. Quit Claude. In the recording shell:

       ddev start

3. Start Claude again in `demo/`, and approve `typo3-dev-companion` when it asks.

4. The check:

       Which icon identifier is the right one for a delete button in the
       TYPO3 backend?

   It should answer `actions-delete`. Then:

       Which tools did you call?

   It must name `typo3_icon_lookup`.

5. Quit Claude, type `exit`, and save the stage.

## What to point out

- A language model knows TYPO3 only from its training data, and can't tell
  which version it is writing for. The dev companion answers for the version
  this project actually runs.
- It's an ordinary Composer package, installed as a development dependency.
  Anyone can repeat this from the tutorial.
- Keep "configure it so that my AI client can use it" in the prompt: without
  it, in the tutorial's tests the AI installed the package and stopped.
- What the installation wrote: `.mcp.json` (how Claude starts the server) and
  the task skills (the TYPO3 workflows the AI follows).
- Claude only reads the new configuration when it starts, hence quit and
  restart. A stopped DDEV project leaves the server without an answer, hence
  `ddev start`.
- "Which tools did you call?" is the proof: an answer that names no tool came
  from the language model's memory.
- The package is experimental and has no tagged release yet.
- Callback to stage 01: the AI chose the admin password, so its provider
  received it. The tutorial says to change it and the install tool password
  before deploying `settings.php`.
