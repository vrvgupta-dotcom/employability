# Chat

_Started 2026-08-29 03:12 UTC_

---

## User



## User

<system-info comment="Only acknowledge these if relevant">
Project title is now "Employability book microsite"
Project currently has 1 file(s)
Current date is now August 29, 2026
</system-info>

<attached aesthetic_system_instructions>
A design system or theme is attached to this project. That attachment already answers the visual-style question: apply it. Do NOT ask the user which visual style to use — no questions about vibe, colors or palette directions (including color-swatch svg-options questions), typography, mood, or art direction, and skip the "divergent visuals" question from the question-asking tips; offer divergent visual directions only if the user themselves asks for alternatives. This rule bans asking the user to pre-pick a style in the abstract — swatches, mood words, palette pickers. It does not ban asking them to choose among candidates you have already built: putting built candidates on a file-options board for the user to pick from is encouraged. Treat the attachment as the confirmed starting point and product context — the "confirm the starting point" tip is already satisfied, so do not ask the user to confirm or re-pick it. Spend your questions on everything else you need: audience, purpose, content, structure, scope, interactions, tone of copy.
</attached aesthetic_system_instructions>

<attached_files>
- uploads/Book Cover1.jpg
- uploads/Book Cover.png
</attached_files>

<pasted_text name="Pasted text (119 lines)">
# Build Prompt: WTF Is Employability? — Book Microsite

*Hand this whole document to whatever builds the site (Claude Code, v0, Lovable, a developer). It contains the brand system to match, the full copy library, and the technical spec. Everything in quotes is real text from the book or the existing portfolio family — use it as-is, don't paraphrase or substitute your own copy.*

---

## 1. Context

You are building a single-page marketing microsite for **"WTF Is Employability? — The Biggest Lie Told to Young India"**, a nonfiction book by Vikas Gupta, live now on Kindle.

This book already has a presence on the author's main portfolio, **author.vikasgupta.world**, where it's listed as a "Standalone Title" alongside two book trilogies. Each of those trilogies already has its **own dedicated microsite on a subdomain**:

- `aitrilogy.vikasgupta.world` — The AI Trilogy
- `aiimpact.vikasgupta.world` — The AI and India Trilogy

This project extends that same pattern to the standalone title. **Recommended subdomain: `employability.vikasgupta.world`** (alternative if a punchier option is wanted: `wtf.vikasgupta.world`).

Because this is one book, not a trilogy, don't force a three-book grid onto it. Instead, translate the sibling sites' "three-part" instinct onto this book's own real structure: it already has three parts — **The Lie, The Truth, The Playbook** — use those as the site's spine, the same way the trilogy site uses its three books.

## 2. Brand system to match (non-negotiable)

Pull these exactly from `author.vikasgupta.world` and `aiimpact.vikasgupta.world` — this site is a sibling, not a new brand:

- **Voice:** declarative, urgent, second person. Short punchy headline statements in caps, rhetorical questions used as section openers, then answered. Compare the trilogy site's "THE QUESTION IS NOT WHETHER INDIA WILL ADOPT AI. INDIA WILL." — this book's equivalent hard-declarative is **"There are not enough jobs."** Use it the same way: as a headline weapon, not a caveat.
- **Structure motifs:** numbered sections (01, 02, 03…), arrow indicators (↓ ↗) as scroll/link cues, book cover as the dominant visual anchor, topic tags under each major content block (short caps words, comma-separated), "EXPLORE →" style CTA verbs.
- **Layout family:** minimalist, high-contrast, large type-scale jumps between headline and body, no decorative illustration beyond the book cover — the typography *is* the design.
- **Navigation pattern:** fixed header, anchor-link scrolling (not multi-page), sections named plainly.
- **No newsletter signup, no comment section, no chapter downloads** on the sibling sites — match that restraint. CTAs are: buy link, media inquiries, speaking inquiries.
- **Author bio — reuse verbatim, don't rewrite, no headshot needed (the sibling sites don't lean on author photography — keep this text-led):**
  &gt; "Vikas Gupta is a policy commentator and rights advocate whose work centres on the people a system prefers not to count. An alumnus of the Indian Institute of Management, Ahmedabad, he writes and speaks on public policy, economic opportunity, and the institutions that shape young lives."
- **Footer:** `© 2026 · All Rights Reserved` — match this exact style.
- **Cross-link back:** the header or footer should link back to `author.vikasgupta.world` the way a sibling site would (check how the trilogy sites reference the parent portfolio, and mirror it — likely an author name/logo link).

## 3. Hero art

Use the book's photo-illustration cover — a capped-and-gowned graduate, back to camera, facing a queue that ends at a door marked "VACANCY." **Use the cooler-toned grayscale/red version, not the sepia one** (higher contrast, reads better at scale and against a light UI). File: `Book Cover1.jpg` in the manuscript folder. This image is strong enough to anchor the hero section the way each trilogy's three covers anchor theirs — don't bury it small in a corner.

## 4. The buy link (live now — use everywhere a CTA is called for)

**https://www.amazon.in/dp/B0HG6WB2LG**

The book is already published. Every `BUY` / `Get it on Kindle` CTA on the site — header nav, hero, and the dedicated buy section — should point straight to this link. There is no placeholder state to design for.

## 5. Information architecture

1. **Nav header** — anchors: The Lie / The Truth / The Playbook / About / Contact, plus a `BUY ON KINDLE` CTA linking to the URL in §4.
2. **Hero** — cover art (large), title, subtitle, the hook line from §6.1, and a primary `BUY ON KINDLE` button.
3. **The premise** — one tight paragraph stating the thesis plainly: employability is a supply-side alibi for a demand-side jobs shortage. Use §6.2.
4. **Three-part breakdown** — one card per part (The Lie / The Truth / The Playbook), styled like the trilogy site's per-book cards: a guiding question, 2–3 sentences, topic tags, and the fixed pull-quote + stat pair given for that part in §6.3. Use exactly the quotes given — don't substitute others from the manuscript.
5. **Numbers that don't add up** — a stat-grid section using exactly the six stats in §6.4, styled as bold callouts. This is the scroll-stopping section — treat it with as much visual weight as the hero.
6. **About the author** — verbatim bio (§2), text-only, no photo. Link to LinkedIn (`https://www.linkedin.com/in/vikas1gupta/`) and back to the main portfolio.
7. **Buy / Contact** — primary `BUY ON KINDLE` CTA to the §4 link, plus media inquiries and speaking inquiries, mirroring the sibling site's contact block pattern.
8. **Footer** — `© 2026 · All Rights Reserved`, nav links repeated, link to `author.vikasgupta.world`.

## 6. Copy library (final — use exactly as written)

### 6.1 — Hero hook
Headline:
&gt; "You are not unemployable. You never were."

Subhead:
&gt; "There are not enough jobs — and 'employability' is the word we invented to avoid saying so."

### 6.2 — The premise
&gt; "Employability" is not a skill you lack; it is a story that powerful people tell so they never have to say the true sentence out loud: there are not enough jobs, and there will not be enough jobs, and no one is coming to fix that for you. The word shifts the blame for a structural failure — of the economy, of business, of the state — onto the individual young person, who is then sold the cure by the very people who benefit from the disease.

### 6.3 — Per-part cards (fixed — one pull-quote + one stat pair each)

**Part One · The Lie**
Guiding question: *"If the graduates are unemployable, why are twenty-five lakh of them fighting to become peons?"*
Tags: SKILLS GAP · RIGGED NUMBERS · WHO GETS PAID · THE IIT ALIBI

Pull-quote:
&gt; "In 2025 Rajasthan advertised 53,749 posts for peons... Nearly twenty-five lakh people applied, among them 129 engineers, 393 postgraduates and one chartered accountant. If the most qualified in the room are fighting for the least qualified job in the building, the shortage is not of skills. It is of jobs."

Stat pair: **24.76 lakh** applicants for 53,749 peon posts (Rajasthan, 2025) · **42%** unemployment among graduates under 25, vs ~3% nationally

**Part Two · The Truth**
Guiding question: *"If growth is real, why aren't the jobs?"*
Tags: JOBLESS GROWTH · THE FACTORY THAT NEVER CAME · THE DEMOGRAPHIC BOMB · THE GIG MIRAGE

Pull-quote:
&gt; "Let me say the sentence the whole establishment has arranged its vocabulary to avoid: there are not enough jobs in India, there have not been for a long time, and there will not be for the foreseeable future."

Stat pair: **~1 crore** enter the labour force every year · **8.7 crore** young Indians neither working, studying, nor training (NITI Aayog)

**Part Three · The Playbook**
Guiding question: *"Given that the system will not provide, how do I build a life anyway?"*
Tags: OWN AN ASSET · SKILLS THAT COMPOUND · BECOME FINDABLE · BUILD YOUR OWN SAFETY NET

Pull-quote:
&gt; "A job is rented time: it stops the moment you stop. An asset is something you own that pays whether or not anyone chose you. In an economy of scarce chairs, stop waiting to be hired and build a chair of your own."

Stat pair: **99 of 100** lose — and losing says nothing about your worth · **Not your fault** — and still your responsibility. Hold both.

### 6.4 — Stat grid (fixed set of six — use exactly these, in this order)

1. **24.76 lakh** applicants for 53,749 peon posts (Rajasthan, 2025) — including 129 engineers and one chartered accountant
2. **3.1%** the official unemployment rate (PLFS) — **9%+** what CMIE finds counting less generously; **17%** for graduates
3. **~40–50%** of students unplaced at several new IITs — the most skilled cohort in the country
4. **1 in 5** PMKVY (flagship skilling scheme) trainees ever placed, on the government's own numbers
5. **8.7 crore** young Indians NEET — not working, studying, or training (NITI Aayog)
6. **1 in 1,000** the UPSC success rate — ~10 lakh candidates for ~1,000 posts

### 6.5 — Closing line
Use this as a full-bleed statement section immediately before the footer:
&gt; "They have been taking young Indians for a ride for thirty years. You are the generation that gets to decide it stops."

## 7. Technical requirements

- Single self-contained responsive page (matches sibling sites' single-page pattern); anchor-link navigation, no multi-route setup needed.
- Mobile-first: the target reader is scrolling on a phone. Stat cards and pull-quotes should stack cleanly, not shrink to unreadable.
- No external image/library dependencies beyond the cover art and system/Google fonts — keep it lightweight and fast.
- Accessible contrast (this book's palette leans red/black/white — check contrast ratios on the stat callouts, not just the hero).
- Every buy CTA on the page points to `https://www.amazon.in/dp/B0HG6WB2LG` — verify this at the end, don't leave any stray placeholder link.

## 8. What "done" looks like

A visitor arriving from `author.vikasgupta.world`'s book card should feel zero brand seam — same voice, same restraint, same typographic confidence — while landing on a page that argues the book's actual thesis in sixty seconds of scrolling, using the book's own words, and can click straight through to buy it on Kindle.
</pasted_text>

<!-- The user explicitly selected the following skills for this project, as attachments to their message. These are not optional context — they define how you work. Use them. -->
<attached-skill name="Design Components">
This project uses Design Components: every design is a single streaming `Name.dc.html` file. The full authoring spec is in your system prompt under "Writing code — Design Components" — follow it. Author and edit `.dc.html` content with the `dc_write`, `dc_html_str_replace`, `dc_js_str_replace`, and `dc_set_props` tools (not `write_file`; `str_replace_edit` works but won't stream); template edits stream into the live preview as you type.
</attached-skill>

<attached-skill name="Design System (design system)">
[Design System] This project uses the **Design System** design system. This is a binding choice for visual style — every visual must follow it. Don't invent colors, type, spacing, or components not grounded here.

Scope: the design system is a visual style reference only. Its guide may describe example products, brands, or people that are unrelated to the user and unrelated to the subject of this conversation. Never treat anything in the design system as a fact about the user, their work, or the topic they asked about.

    Explore it to find what you need:
    - Always copy out the fonts and colors you need
    - For prototypes and designs, always copy out any relevant components
    - If the design system contains existing mocks of products, and you were asked to design or prototype something similar, copy and fork those mocks to start your design. This helps you make high-quality designs.

    Explore it quickly to find relevant UI kits (e.g. mocks of existing products you can copy and fork)

Full system at `/projects/f7ceab3c-0073-4a6e-9914-98e2c951f001/`. Before producing any visuals, explore it: call `list_files("/projects/f7ceab3c-0073-4a6e-9914-98e2c951f001/")` to see the structure, then `read_file` the README/base.md or whatever index file it has. Don't guess at the design system's contents.

CSS tokens: the guide may describe tokens in prose, but the exact `--*` names are defined in the design system's stylesheet(s). Before writing any `var(--*)`, look up the real name in the design system's `.css` files (`list_files` + `read_file` under `/projects/f7ceab3c-0073-4a6e-9914-98e2c951f001/`). Never guess a token name — an unresolved `var()` silently falls back to the browser default.

For assets and UI kits beyond the guide: `read_file("/projects/f7ceab3c-0073-4a6e-9914-98e2c951f001/<path>")` and `copy_files` to bring them into the current project.
</attached-skill>

## Assistant

_[tool: list_files]_

_[tool: read_skill_prompt]_

_[tool: update_todos]_

_[tool: dc_write]_

_[tool: ready_for_verification]_

_[tool: update_todos]_

_[tool: screenshot]_

_[tool: multi_screenshot]_

The site looks solid across all sections — hero, three-part cards, stats grid, closing statement, about, and footer all rendering cleanly. Let me know if you'd like any changes.

