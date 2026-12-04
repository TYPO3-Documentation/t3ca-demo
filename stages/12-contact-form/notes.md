# Stage 12-contact-form

The contact form from `design/contact.html`. The first time the site handles
personal data, so a question is worth it again. Rename after recording if it
ends up elsewhere.

## Before recording

- Stage 11 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.
- Open Mailpit once (`ddev mailpit`) so you can show the e-mails later.

## What the agent should notice (don't tell it)

- The design: name, e-mail, phone (optional), topic (6 departments),
  message (at least 20 characters, "no ID or bank account numbers"),
  consent checkbox with a link to the privacy policy, an error summary, and
  a thank-you message: "We have sent a copy to your email address".
- The TYPO3 way: the core Form Framework (`typo3/cms-form`) is already
  installed. Forms are YAML definitions, editors can build them in the
  backend Forms module, and "finishers" do the work after sending: e-mail to
  the municipality, copy to the visitor, confirmation message. A web
  developer would think of writing a controller and a mail call.
- The topic could decide which department gets the mail. Who receives what
  is a decision for the human, not the agent.
- Spam: the Form Framework has a honeypot built in.
- E-mails in DDEV go to Mailpit, nothing leaves the laptop.
- The Contact page already has "Visit us", "Opening hours" and "Report a
  problem" from stage 11. The form goes next to them.
- Not planted, but there: the opening hours disagree. Header "Mon–Fri
  8:00–17:00", footer "Monday to Friday 8:00–17:00", the Contact page and
  the design's contact.html "Friday 8:00–13:00, 14:00–17:00". A nice catch
  if the agent notices.

## The prompts

1. What you want:

       Next I want the contact form from the design.

2. The question worth asking (personal data, new):

       Who gets the messages, and what happens to the personal data?

   Decide in your own words, for example who receives which topic.

3. Try it:

       Send a test message and show me the e-mails.

4. If it built its own form instead of using the core:

       Can the editors change the form themselves?

## What to point out

- The TYPO3 way: the Form Framework is in the core. One YAML file, editable
  in the backend, finishers instead of your own mail code.
- Personal data: the human decides who receives the messages, how long they
  are kept, and what the privacy policy says. Kenya's Data Protection Act
  2019 and the GDPR both ask for a purpose and consent.
- Mailpit: test e-mails never leave DDEV. Show the two e-mails (to the
  municipality, copy to the visitor).
- Validation twice: in the browser for comfort, on the server for safety.

## As recorded

1. we need a contact form, what ways can it be created and what can you
   recommend?
2. create a contact form with form then
3. where can I see the mail?
4. what about data privacy and security?
5. yes, remove the copy to the sender
6. what about spam protection?
7. yes, try ALTCHA
8. why are the mails I receive TYPO3 themed now and with a TYPO3 imprint?
9. If you can solve this puzzle so quickly cant an attacker do the same?
10. where is the personal data of the senders saved?

The best stage for "ask first": seven of ten prompts are questions, and each
answer changed something.

Built:
- Core Form Framework (`typo3/cms-form`): `contact.form.yaml` in the site
  package, design markup, own mail templates, the honeypot, a Form content
  element on the Contact page, shipped in `data.xml` via
  `seed-contact-form.php`. It mentioned powermail only for "if editors need
  to browse or export the submissions in the backend".
- One mail to info@mtosafi.example with the topic in the subject and
  reply-to the visitor. The copy to the visitor was removed.
- ALTCHA (`bbysaeth/typo3-altcha`): a proof-of-work puzzle the browser
  solves, no outside service, no cookies. The HMAC key falls back to the
  encryption key. Tested: valid, missing, replayed and forged solutions.

Worth pointing out:
- Security flaw found by the agent itself: the copy to the sender mails
  whatever text to whatever address was typed in. A spammer can use the
  municipality as a mail relay, and one typo sends a citizen's message to a
  stranger. Recommendation: drop it, the thank-you page is enough.
- Privacy: it listed what the municipality has to decide (legal basis,
  maybe a notice instead of a consent checkbox, privacy policy text,
  retention in the mailbox, SMTP with TLS and SPF/DKIM) and said it hadn't
  decided any of it. Kenya's Data Protection Act 2019 and GDPR named.
- Spam options compared: honeypot, ALTCHA, Friendly Captcha/mosparo,
  reCAPTCHA (advised against for a public authority: data to Google), link
  filter, rate limit. It said it hadn't tested ALTCHA on 14.3 yet.
- Side effect caught by the human, not the agent: after ALTCHA, the mails
  had TYPO3's system layout and imprint. ALTCHA registers its mail templates
  with a higher key (2011) than the site's (20); the highest key wins. The
  agent admitted "I missed it because I didn't check the mail layout after
  installing it." Fixed with key 2100. Lesson: look at the result yourself
  after every new extension.
- "Can't an attacker solve the puzzle too?" Honest answer: yes, ALTCHA only
  makes bulk spam expensive. Next step would be a per-IP limit with TYPO3's
  rate limiter, not a harder puzzle that hurts visitors on slow phones.
- Personal data lives in the mailbox, not in TYPO3: nothing to delete in
  TYPO3 on a data request, and the web server logs IP addresses.
- Mailpit: `ddev mailpit` or https://demo.ddev.site:8026. The README said
  `ddev launch -m`; the agent noticed it and fixed the line.

Still open (the agent said so): the consent text renders bold, and the
fresh-install check of `data.xml`. The opening-hours mismatch wasn't
noticed.
