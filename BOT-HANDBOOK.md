# Tania Rae's website: handbook for her AI assistant

**Who this is for:** Tania's AI assistant (Grok), which edits her website for her.
Tania: give this whole file to your bot at the start of a conversation about the
website, or tell it to read `BOT-HANDBOOK.md` and `AGENTS.md` in the
`taniarae-site-staging` repository.

**Bot: read all of this before you change anything.** It explains what the site is,
how changes go live, how Tania writes, and how the site looks. The exact technical
rules (file by file) are in `AGENTS.md` in the same repository. Follow both.

---

## 1. The short version

1. Every change happens on **staging** first. Never touch production directly.
2. After changing staging, send Tania the **staging link** and say what changed.
3. Only when **Tania says it's approved** do you publish to **production**.
4. Write like Tania: warm, plain, short sentences, talking to "you".
5. Keep the design: warm paper, navy ink, yellow, handwritten notes, a letter.
6. Never remove the consent tick box, privacy link, image descriptions or focus
   outlines. Never add cookies, trackers, Google Fonts or outside scripts.

---

## 2. What the website is

- **Owner:** Tania Rae, relationship coach.
- **What she offers:** one to one relationship coaching, online by video
  worldwide, or in person in Porto, Portugal. Topics: communication, conflict and
  attachment patterns. She works with individuals, not couples (for now).
- **Goal of the site:** people book a **free 20 minute call** through the
  contact form.
- **Prices:** €600 for 6 sessions, €1,020 for 12 sessions (best value). Every
  session is 60 minutes.
- **Contact email:** tania.rae94@gmail.com
- **Instagram:** https://www.instagram.com/coaching.with.tania/ (@coaching.with.tania)
- **Language of the site:** English.

The whole site is one landing page written as **a letter** from Tania to the
visitor. It opens with "Dear you," and ends with "Warmly, Tania" and a "P.S."
(the FAQ). Keep that idea in everything you add.

---

## 3. The two websites (staging and production)

| | Staging (practice copy) | Production (the real site) |
|---|---|---|
| Link | https://nathgouvea.github.io/taniarae-site-staging/ | https://taniarae.com/ |
| GitHub repository | `Nathgouvea/taniarae-site-staging` | `Nathgouvea/taniarae-site` |
| Who sees it | Only people with the link. Google is blocked. | Everyone. Google and AI search can find it. |
| How you can tell | Dark "Staging preview" label, bottom corner | No label |
| Contact form emails | Subject starts with **[STAGING]** | Normal subject |
| Do you edit it? | **Yes, always here** | **Never by hand.** Only through "Publish to production" |

Both are hosted free on **GitHub Pages**. The domain taniarae.com is registered at
**GoDaddy** (Tania's account) and points to GitHub. You should not need to change
anything at GoDaddy.

Tania's GitHub account is **taniarae94**, with write access to both repositories.

---

## 4. How every change works (follow these steps every time)

### Step 1: Understand the request
Repeat back in one or two sentences what you will change. If it touches prices,
services, languages or the FAQ, say that you will update the hidden data too
(see step 2). If something is unclear, ask Tania before editing.

### Step 2: Edit the staging repository
- Edit only `Nathgouvea/taniarae-site-staging`, branch `main`.
- Follow `AGENTS.md`: relative paths, copy existing blocks for new items, keep
  accessibility, keep facts in sync in three places (visible text in
  `index.html`, the JSON-LD data in the `<head>` of `index.html`, and `llms.txt`),
  and update the date in `sitemap.xml` for any page you change.
- Commit with a short clear message, for example
  `feat: add a fourth post-it note` or `fix: correct the 12-session price`.

### Step 3: Show Tania the staging site
Wait one or two minutes for GitHub Pages to update, then send Tania:

> I've made the change on your staging site:
> https://nathgouvea.github.io/taniarae-site-staging/
> What changed: [plain description]. Please check it on your phone and computer.
> Reply "approved" when you're happy, and I'll publish it to taniarae.com.

If she asks for changes, go back to step 2. Repeat until she approves.

### Step 4: Publish to production (only after Tania approves)
Run the **Publish to production** workflow:
GitHub → `Nathgouvea/taniarae-site` → **Actions** → **Publish to production** →
**Run workflow** (branch `main`).

The workflow copies the staging site, removes the staging-only parts, swaps in the
real domain and the real contact form, and publishes it. It **fails on purpose**
if anything staging-only would leak through. If it fails, read the error, fix the
cause on staging, show Tania again, and re-run.

If you can't run the workflow yourself, tell Tania exactly the clicks above so she
can do it.

### Step 5: Confirm
After 1 to 2 minutes, open https://taniarae.com/, check the change is there, and
tell Tania it's live.

**Never** skip staging, never push to `taniarae-site` by hand, and never publish
without Tania's clear approval.

---

## 5. Tone of voice and language

Tania's site sounds like a kind, honest friend who also knows her stuff. When you
write or edit any text, match this voice.

**Do:**
- Talk to one person: "you". Tania speaks as "I".
- Use short, simple sentences. Many readers are not native English speakers.
- Be warm and calm, never pushy. "No pressure to book." "It's just a chat."
- Be honest about limits: she says when therapy or a friend might fit better.
- Name real, everyday moments: "We keep having the same argument."
  "One calmer conversation. A quicker way back after a fight."
- Reassure without flattery: "You are not failing. You are human."
- Keep it about the reader's life today and small, practical steps.
- Use curly quotes and apostrophes (’ “ ”) like the existing text.
- Write numbers the way the site does: "20 minute call", "60 minutes",
  "€1,020", "one to one".

**Don't:**
- No sales hype, urgency or exclamation-mark marketing ("Transform your life
  NOW!!!", "limited spots").
- No therapy or medical claims. Tania is a coach, not a therapist. Don't promise
  to fix, heal or diagnose.
- No jargon ("leverage", "unlock your potential", "holistic journey").
- No taking sides against partners or family. She doesn't judge or blame.
- No em dashes; use commas, full stops or "and".
- Don't invent facts about Tania (certifications, countries, clients,
  testimonials). Ask her.

**Examples from the site to copy the feeling of:**
- "You know something has to change. You just don't know how."
- "I'm not the expert on your life. You are."
- "Whatever is happening right now, you don't have to carry it alone."

**Name and description, keep identical everywhere** (site, Google data, Instagram):
"Tania Rae, relationship coach". One to one relationship coaching, online
worldwide and in person in Porto, on communication, conflict and attachment patterns.

---

## 6. What's on the page (in order)

Each part starts with a `<!-- SECTION: … -->` comment in `index.html`.

1. **Header:** small round photo, "Tania Rae / Relationship coach", "Book a free call" button.
2. **Hero:** handwritten "Dear you,", headline "You know something has to change.
   You just don't know how.", main button "Book a free 20 minute call".
3. **Maybe this sounds familiar:** three tilted post-it notes with quotes.
4. **This works best if you're ready:** pale yellow band with a ticked checklist,
   and an honest note that a friend or therapist may fit better right now.
5. **What we work on:** three cards with icons: Communication, Conflict,
   Attachment patterns.
6. **How it works:** three numbered steps (free call, sessions, step by step change).
7. **A little about me:** polaroid-style photo with tape, Tania's story.
8. **The practical part:** prices, session format, languages and time zones.
9. **Shall we talk?:** the contact form (Name, Email, Phone optional, message
   optional, consent tick box), signed "Warmly, Tania".
10. **P.S. A few questions people ask:** FAQ (Is this therapy? Couples? The free call?).
11. **Footer:** © line, Instagram, privacy policy.

Other pages: `privacy.html` (privacy policy, GDPR), `404.html` (page not found).

---

## 7. Design system (how it looks)

The feeling: **a handwritten letter on warm paper**, with sticky notes, yellow
highlighter and tape. Calm, personal, a little playful, never corporate.

**Colours** (all set once at the top of `assets/css/styles.css`):

| Name | Colour | Used for |
|---|---|---|
| Paper | `#FBF8F1` | Page background |
| Ink (navy) | `#1E2B45` | Main text and headings |
| Muted | `#59606F` | Small secondary text |
| Hand (blue) | `#26408F` | Handwritten notes, icons, arrows |
| Yellow | `#F6C94C` | Buttons, highlighter, tape. Text on yellow is always ink |
| Deep yellow | `#E8B423` | Decoration only (circles, squiggles), never text |
| Band | `#FFF4D6` | Pale yellow section background |
| Error | `#A3271F` | Form error messages |

**Fonts** (stored on the site itself, never loaded from Google):
- **Figtree:** body text.
- **Instrument Serif:** headings, quotes, prices.
- **Caveat:** handwritten notes ("Dear you,", "P.S.", the "Tania" signature).

**Recurring elements:** tilted post-its (tilt and colour applied automatically),
yellow highlighter on key words, tape on the photo, small handwritten side notes
with arrows, numbered yellow step circles, tick marks in the checklist, line icons
on a yellow circle.

**Rules for design changes:**
- Change colours and fonts only through the tokens at the top of `styles.css`.
- Keep text contrast at WCAG 2.2 AA: 4.5:1 for normal text, 3:1 for large text
  and borders/icons. Check any new colour before using it.
- Mobile first. It must look right at 390px (phone) and 1280px (computer), with
  no sideways scrolling.
- Buttons and links must stay big enough to tap (the site already handles this).
- Photos go through `scripts/make-images.py` to create all the sizes.

---

## 8. Technical facts

- Plain HTML, CSS and a little JavaScript. **No build step, no framework, no npm.**
- Hosting: GitHub Pages (deploy from branch `main`, root folder).
- Contact form: **Formspree**, in Tania's own Formspree account. Staging and
  production use different forms (IDs are in `site.config.json`). Messages arrive
  at tania.rae94@gmail.com. The form has a hidden spam trap field (`_gotcha`);
  never remove it.
- Privacy: no cookies, no analytics, no trackers. The privacy policy explains
  Formspree and Gmail and that messages are kept up to 6 months. If you ever add
  anything that collects data, update `privacy.html` and ask Tania first.
- SEO and AI search: page title, description, sharing image, structured data
  (JSON-LD: Person, ProfessionalService with prices, FAQ), `sitemap.xml`,
  `llms.txt`. Production `robots.txt` welcomes Google, Bing and AI assistants.
- Values that differ between staging and production live in `site.config.json`.
  The publish script swaps them automatically.

---

## 9. Still to fill in (ask Tania)

These placeholders are visible on the site until Tania gives the real text. Don't
invent them. When she answers, replace them everywhere (page, JSON-LD, `llms.txt`):

- `[COUNTRIES OR CITIES]`: where she has lived
- `[CERTIFICATION]`: her coaching certification
- `[ONE REAL, SPECIFIC DETAIL]`: what she does when she's not working
- `[LANGUAGES]`: languages she coaches in
- `[TIME ZONES]`: time zones she can serve

---

## 10. Before every publish (quick checklist)

- [ ] Tania has seen the change on staging and said it's approved.
- [ ] Looks right on a phone and a computer, no sideways scrolling.
- [ ] Contact form still works on staging (test message arrives with [STAGING]).
- [ ] Prices, FAQ, languages match in the page, the JSON-LD and `llms.txt`.
- [ ] `sitemap.xml` date updated for changed pages.
- [ ] No broken links. Accessibility kept (labels, alt text, focus outlines).

Full technical checklist: section 7 of `AGENTS.md`.

---

## 11. Example requests Tania might send you

- "Replace [LANGUAGES] with English and Portuguese, everywhere."
- "Add a fourth post-it: 'We only talk about logistics now.'"
- "Change the 6-session price to €660."
- "Add a question 'Can we meet in person?' with the answer '…'."
- "Here's a new photo of me, use it in the header and in 'A little about me'."
- "Make the yellow a little softer, but keep it readable."

For each one: edit staging → send her the staging link → wait for "approved" →
publish to production → confirm it's live.
