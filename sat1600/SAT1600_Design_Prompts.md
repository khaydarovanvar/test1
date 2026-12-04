# SAT1600 — Design Prompt Pack (all 84 screens)

Source: `SAT1600_Complete_Rewritten_Specification.html`
Coverage: 37 student pages + 23 admin pages + 16 AI student pages + 8 AI admin capabilities = **84 screens**, each with its own prompt.

**Contents**
- Part A: Walkthrough of the spec, plus issues to fix before design starts
- Part B: Global Context block (paste once per session, or put it before each prompt)
- Part C: 7 shared components to design first (C1–C7)
- Part D: Student app, 37 prompts (W-S01 … W-S46)
- Part E: Admin panel, 23 prompts (W-A01 … W-A24)
- Part F: AI mock and practice for students, 16 prompts (AI-01 … AI-16)
- Part G: AI administration, 8 prompts (AI-A01 … AI-A08)
- Part H: Optional prompts for screens the flows need but the spec doesn't define
- Part I: Suggested build order

**How to use the prompts**
1. Paste the **Global Context** (Part B) at the start of a design-tool session. If the tool doesn't remember earlier messages, put it before each page prompt.
2. Design the **shared components** (Part C) first. Later prompts refer to them as C1–C7.
3. Run the page prompts in the order from Part I. Each prompt works on its own in Figma AI / Figma Make, v0, Lovable, Stitch, Claude, or as a brief for a human designer.
4. Prompts keep the spec's IDs (W-S…, W-A…, AI-…) so every screen traces back to the requirement.

---

## Part A — Walkthrough of the spec

### What the document is
A product and design handoff for **SAT1600**, a web platform for Digital SAT preparation in **English, Russian and Uzbek (Latin)**. A mobile app shares the same data and rules ("same data and rules as mobile" is part of every student page's acceptance criteria). The spec covers four connected products:

1. **Student app**: onboarding, lessons, question practice, mock tests, vocabulary, planner, analytics, account.
2. **Admin panel**: content (questions, courses, lessons, videos, translations), exams, students, billing, support, system.
3. **Mock test engine**: an original split-screen exam interface "inspired by PlaynTest-style workflows" (question left, tools right).
4. **AI layer**: tutor, exam analysis, mistake intelligence, Desmos coach, personalized plan, plus the admin tools that govern it.

### Scope math
| Block | IDs | Screens |
|---|---|---|
| Student app | W-S01–W-S28, W-S38–W-S46 | 37 |
| Admin panel | W-A01–W-A09, W-A11–W-A24 | 23 |
| AI mock & practice (student) | AI-01–AI-16 | 16 |
| AI administration | AI-A01–AI-A08 | 8 |
| **Total** | | **84** |

School competitions (**W-S29–W-S37** and **W-A10**) were removed on purpose, which is why the ID numbers skip.

### How each page is specified
Each core page has 9 fields: id, title, purpose, layout, rules, states, data, responsive, acceptance. **Four of them are the same boilerplate on every page.** All 37 student pages share one `states`, `data` and `responsive` text, and acceptance has only 2 versions (one for students, one for admin). The page-specific information is only **purpose, layout and rules**. The prompts below turn the boilerplate into concrete states for each page, e.g. "timer expired" for the exam, "storage full" for downloads, "nickname taken" for profile.

### Design system from the spec
- **Mascot:** the SAT1600 penguin (green jacket, black-and-white body, orange beak and feet). Its appearance must not change.
- **Palette:** deep green `#06452F`, emerald `#078443`, pale mint `#EAF7EF`, background `#F5F8F6`, text `#14231C`, secondary `#68766F`, gold `#E5A927`, white `#FFFFFF`.
- **Type:** Inter or Manrope.
- **Breakpoints:** designed for desktop first at 1440×900 and 1366×768, tested at 1280 / 1024 / 768 / 390.
- **Student shell:** left sidebar (primary Home, Learn, Practice; secondary Planner, Analytics, Vocabulary, Bookmarks) + top bar (search, notifications, language, profile).
- **Admin shell:** role-aware. Suggested roles: Super Admin, Content Manager, Translator/Reviewer, Teacher/School Manager, Support Agent, Finance Admin, Analyst.

### The four rules that run through almost every screen
1. **Subject scope: Math / Reading & Writing / Both.** The student must choose explicitly before any practice set or mock starts. There is no silent default. Mock scopes are *Full SAT*, *Math-only* or *R&W-only*. The chosen scope stays visible on the lobby card, instructions, exam header, results and history. A single-subject mock is labeled as a section simulation and is never presented as a full SAT. This is a reusable component (C1).
2. **The exam engine.** Question on the left, tools (Desmos, scratchpad, reference) on the right, a fixed top toolbar (section, server timer, exit) and a fixed bottom nav (back/next, navigator, submit). The panes never overlap. On narrow screens they switch to Question/Tools tabs. Its state machine is `ready → in_progress → section_break → submitted / expired → results_ready`. Every answer autosaves, the attempt survives a refresh, and submit is idempotent. **During a timed mock the server blocks hints, explanations, answer keys and all AI.** The design must be original, not a copy of Bluebook or PlaynTest.
3. **Honesty.** No made-up scores, testimonials, counts, rankings or revenue. Every score is an *unofficial SAT1600 estimate* with methodology and version, and is never implied to be a College Board score. The target score is a goal, not a prediction. AI output separates observed facts from hypotheses, and learners can correct the AI's classification of their mistakes.
4. **Localization.** Interface language and learning-content language are separate settings. Switching never resets progress, answers, timers, bookmarks, subscriptions or profile. Translations are versioned and reviewed. Machine translation is never approved automatically.

### Mode matrix (spec §4)
| | Full SAT | Math-only | R&W-only | AI Practice |
|---|---|---|---|---|
| Subject scope | Math + R&W | Math | R&W | Math, R&W or Both |
| Timer / navigation | Blueprint-controlled | Blueprint-controlled | Blueprint-controlled | Optional practice timer |
| AI hints / tutor | Blocked | Blocked during timed mock | Blocked during timed mock | Available on demand |
| Desmos | Only in permitted Math section | When permitted | Not shown unless allowed | Available, with coaching |
| Scoring | Unofficial combined estimate | Labeled Math-only result | Labeled R&W-only result | Practice accuracy / mastery |

### Issues in the spec to fix before design starts
1. **Leftover competition references.** Competitions were removed, but 4 pages still mention them: **W-S12** (dashboard "competition summary"), **W-A12** (admin analytics "competition"), **W-A15** (permission group "competition"), **W-A22** (settings tab "competition"). The prompts below leave them out.
2. **Overlapping pages.** Several pairs describe the same screen twice. Pick one as the main page, or design the pair as one page with tabs. The prompts are written so each pair shares structure:
   - Mock flow: W-S23 / W-S24 / W-S25 ↔ AI-01 / AI-03 / AI-05 (AI-02 and AI-04 add the steps between them)
   - Admin exams: W-A09 Mock Test Builder ↔ AI-A01 Blueprint Builder + AI-A02 Mock Test Assembly
   - Tutor config: W-A20 ↔ AI-A03
   - Offline: W-S42 Install/Offline Library ↔ W-S44 Offline Downloads
   - Mistakes: W-S20 Mistake Review ↔ AI-10 Mistake Intelligence
   - Planning: W-S22 Study Planner ↔ AI-14 Personalized Study Plan
   - Progress: W-S28 Analytics ↔ AI-11 Time Management + AI-15 Multi-Test Progress
   - Admin home: W-A01 Admin Dashboard ↔ W-A13 Admin Center
3. **Screens the flows need but the spec doesn't define:** email verification (W-S03 requires it), set-new-password (W-S05 only covers the request), checkout/payment result (W-S40 upgrade), section break (part of the exam state machine), 404 / session expired / maintenance. Part H has optional prompts for them.
4. **Navigation gap.** The sidebar lists Home, Learn, Practice. Mock Tests and AI Practice have no place in it. The prompts put them under **Practice** (Question bank · Mock tests · AI Practice).
5. **Accessibility problems in the palette** (checked against WCAG AA):
   - Gold `#E5A927` on white is **2.1:1**, so never use it for text. Use it only as a fill or icon, with dark text on top (ink on gold = 7.8:1).
   - Secondary `#68766F` passes on white (4.76:1) but fails on the background `#F5F8F6` (4.45:1) and on mint (4.32:1). On tinted surfaces use `#5E6C65` (≥ 5.0:1).
   - Emerald `#078443` passes on white (4.78:1) and as a button fill with white text, but fails as text on background (4.47:1) and mint (4.34:1). On mint, use deep green `#06452F` for text (10:1).
   - The palette has **no error or warning colors**. The prompts add error `#C0362C` (5.5:1) and warning `#8F5B00` (5.7:1). These are my additions, so swap them if the brand defines its own.
6. **Real-world checks:** the Desmos API needs an API key and its terms accepted for production use. Digital SAT timings and structure must be checked against College Board before any blueprint is published (the spec also says this). The prompts use the current public structure as placeholder content only.

---

## Part B — Global Context (paste first)

```text
You are designing SAT1600 — a desktop-first web app for Digital SAT preparation used by
high-school students (mainly Uzbekistan and neighbouring countries) in English, Russian and
Uzbek (Latin), plus a role-based admin panel. A mobile app shares the same data and rules.

BRAND
- Mascot: the SAT1600 penguin — green jacket, black-and-white body, orange beak and feet.
  Never alter it. Use it small and purposeful: onboarding, empty states, celebrations.
  Never on exam screens or in the admin panel.
- Colors: Deep green #06452F (sidebar, headings, top bars) · Emerald #078443 (primary
  buttons, links on white, selected borders) · Pale mint #EAF7EF (selected fills, info boxes)
  · Background #F5F8F6 · Surface #FFFFFF · Text #14231C · Secondary text #68766F on white
  (use #5E6C65 on tinted surfaces) · Gold #E5A927 for streaks/achievements as fills and icons
  only (never text on white) · Border #DCE7E0 · Error #C0362C · Warning #8F5B00.
  Text on mint uses deep green. Status is never color-only: always icon + text.
- Type: Inter for UI (Manrope allowed for headings). Scale 32/24/20/16/14/12. Tabular
  numerals for scores, timers, counts. Must render Cyrillic and Uzbek Latin (oʻ, gʻ).
- Shape: cards 14px radius, controls 8px, 1px borders, soft shadow 0 3px 14px
  rgba(21,60,40,0.04), 8px spacing grid. Tone: calm, academic, encouraging — not childish,
  not casino-gamified.

LAYOUT
- Design at 1440×900; must also work at 1366×768. Annotate reflow at 1280, 1024, 768, 390.
- Student shell: left sidebar 248px (collapses to 72px icons at ≤1280). Primary: Home ·
  Learn · Practice (Question bank, Mock tests, AI Practice). Secondary: Planner · Analytics ·
  Vocabulary · Bookmarks. Bottom: Help · Settings. Top bar 64px: global search,
  notifications bell with unread count, language switcher EN/RU/UZ, avatar menu (Profile,
  Subscription, Settings, Sign out). Mobile: bottom tab bar (Home, Learn, Practice, Planner,
  More). No competitions or leaderboards anywhere.
- Focus mode (exams, diagnostic, flashcards): no sidebar, minimal top bar.
- Admin shell: role-aware left nav (only sections the role can access), top bar with
  environment badge, global search, role badge, profile. Dense, table-first, no mascot.

CONTENT RULES
- Realistic sample data: student "Madina", target 1450, exam date 13 Mar 2027 (99 days away),
  latest estimate 1310. Never invent testimonials, rankings, user counts, prices or revenue.
- Every score reads "Unofficial SAT1600 estimate" with a "How we estimate" link. Never
  "official", "predicted", "guaranteed" or "College Board score".
- Interface language and learning-content language are two separate settings; changing
  language never resets progress, answers, timers, bookmarks or subscription.
- Russian text runs ~30% longer than English: size buttons, tabs and headers for it.

STATES — for each screen include the relevant ones: loading (skeletons), empty (penguin +
one action), error (inline + retry), success (toast), disabled/locked by plan (lock icon +
reason + "See plans"), offline (banner + what still works), permission denied.

ACCESSIBILITY — WCAG 2.2 AA contrast, visible 2px emerald focus ring, keyboard path for
everything (alternatives to drag-and-drop), labels for icon-only buttons, reduced-motion
variants, 44px minimum touch targets on mobile.

OUTPUT — High-fidelity desktop screen(s), annotated interactions, and notes or frames for
smaller breakpoints. Reuse the same components across all screens.
```

---

## Part C — Shared components (design these first)

### C1 · Subject Scope Selector
Used by W-S18, W-S23, AI-01, AI-08 and indirectly every mock and practice screen.
```text
Design a reusable "Subject scope selector" component for SAT1600, in two variants.

Variant A — Practice (Question Practice, AI Practice): three equal, large selectable cards
in one row:
- Math — function-graph icon; subtitle: Algebra · Advanced Math · Problem-Solving & Data
  Analysis · Geometry & Trigonometry.
- Reading & Writing — open-book icon; subtitle: Information & Ideas · Craft & Structure ·
  Expression of Ideas · Standard English Conventions.
- Both — two-overlapping-shapes icon; subtitle: "Mixed set from both subjects".

Variant B — Mock (Mock lobby / selection): Full SAT (Math + Reading & Writing) · Math only
· Reading & Writing only. Single-subject cards carry the line "Section simulation — not a
full SAT".

States: no default selection (unless the student saved a preference → small "Your usual
choice" tag); hover; focus ring; selected (emerald 2px border, mint fill, check icon top
right, "Selected" for screen readers); disabled (lock icon + reason, e.g. not in plan);
error ("Choose a subject to continue" when Start is pressed with nothing selected).

Also design the persistent "scope chip" shown after selection on lobby cards, instructions,
exam header, results and history: FULL SAT · MATH ONLY · R&W ONLY · MIXED — each with an
icon + text, not color alone.

Keyboard: radio-group semantics, arrow keys move between cards.
Responsive: becomes a 3-button segmented control at ≤768px.
```

### C2 · Question Workspace (split screen)
Used by W-S10, W-S18, W-S24, AI-03, AI-07, AI-09. AI-03 is the canonical version.
```text
Design the reusable "Question workspace" layout for SAT1600, used for the diagnostic,
practice, AI practice and timed mock tests. Original design — not a copy of Bluebook.

Structure: fixed top bar (56px) · content region with two panes · fixed bottom bar (64px).
Only the content region scrolls; each pane scrolls independently.
- Left pane (question): section/module label, question number, "Mark for review" (flag +
  text), stem supporting rich text, LaTeX math, tables, charts/images with alt text, and
  R&W passages (one short text or two paired texts); answer area = 4 choice rows A–D with an
  optional answer-eliminator (strike-through) or a numeric grid-in with format hints.
- Divider: draggable with a visible grip, keyboard-resizable (arrow keys), double-click to
  reset to 55/45; minimum widths question 520px, tools 360px.
- Right pane (tools): Desmos graphing calculator (only when allowed), scratchpad, reference
  sheet, AI Tutor tab (practice modes only). Collapsible to a 48px icon rail.
- Bottom bar: Back · navigator trigger "7 of 22 ▴" (opens C3) · Next (+ mode-specific
  Submit / Check answer).

Show 4 mode frames side by side:
1) Diagnostic — no correctness feedback, save status visible.
2) Practice — feedback + explanation after submit, AI Tutor tab.
3) AI Practice — hint ladder and AI Tutor tab open by default.
4) Timed mock — server timer, no Tutor tab, no hints, no feedback.

Responsive: ≥1024 keep both panes; below that use "Question | Tools" tabs; mobile shows the
question first and opens tools in a full-screen drawer. Nothing ever overlaps question text
or answer options. Focus is trapped in an open drawer and returns to its trigger on close.
```

### C3 · Question Navigator
```text
Design the "Question navigator" popover opened from the bottom bar of every question
workspace.

Content: title "Math · Module 2 — Questions"; legend with icon + text for Answered,
Unanswered, Marked for review, Current; grid of numbered tiles (1–22 or 1–27):
answered = filled emerald tile with a check, unanswered = dashed outline, marked = flag in
the corner, current = thick ring (+ "Current" for screen readers). Footer: counts
"19 answered · 2 unanswered · 3 marked" and a "Go to review page" link.

States: hover/focus per tile; disabled tiles for questions in a locked/finished module.
Variants: desktop popover (11-column grid) and mobile bottom sheet (6-column grid).
```

### C4 · Score Estimate Card
```text
Design the "Score estimate card" used on diagnostic results, dashboard, mock results,
profile and analytics.

Content: label "Unofficial SAT1600 estimate"; big tabular number (48–56px) with range
below ("1270–1350"); section split for full SAT (Math 680 · R&W 630); source line ("From
SAT1600 Mock 4 · 2 Dec 2026 · scoring v3"); "How we estimate" link opening a methodology
modal; optional slim goal bar ("Goal 1450 · 140 to go").

Variants: large hero, medium dashboard card, compact table row, and a single-subject card
("Math-only section estimate 680") that never shows a total.
States: no estimate yet (CTA "Take the diagnostic"), computing (skeleton), not comparable
(badge "Different scoring version").
Never use the words official, predicted or guaranteed.
```

### C5 · State Kit
```text
Design a state kit every SAT1600 screen reuses:
- Loading: skeletons shaped like cards, tables and charts (no full-page spinners).
- Empty: small penguin illustration (consistent pose set: waving, reading, holding a flag),
  one-sentence explanation, one primary action.
- Error: inline field error (error red + icon + text); page-level error card with Retry
  and a support link; never blame the user.
- Success: toast (bottom-left on desktop, top on mobile) with optional Undo.
- Locked by plan: lock icon, reason, "See plans" link.
- Offline: top banner "You're offline — downloaded lessons and practice still work.
  Changes will sync." + per-feature disabled reasons.
- Reconnecting / syncing indicator; "Saved · 2s ago" save status.
- Permission denied: "You don't have access to this page" + what to do (plan for students,
  who to contact for admins).
- Maintenance banner.
Show each state in English and in Russian to check text length.
```

### C6 · Admin Data Table + Detail Drawer
```text
Design the SAT1600 admin "data table" pattern: filter bar (search + filter chips + "More
filters" panel + saved views), sortable column headers, column chooser, row checkboxes with
a bulk-action bar that appears on selection (destructive actions in error red, always
confirmed), status chips (icon + text), row actions menu, pagination with rows-per-page,
density toggle (comfortable / compact), sticky header, and empty / no-results / loading /
error states. Include a right-side detail drawer (480px) with tabs Overview · Activity ·
Audit, and a permission-masked cell variant ("•••• Restricted" + lock icon + tooltip
naming the required role). Desktop-first; at 768px rows become cards.
```

### C7 · Onboarding Frame & Stepper
```text
Design the onboarding frame for SAT1600 with a 6-step indicator: Language · Account · Goal
· Exam date · Routine · Diagnostic. Top: logo left, step indicator center (numbered dots
with labels on desktop; "Step 3 of 6" + progress bar on mobile), "Exit" right (progress is
saved). Body: centered content, max 760px, with a small penguin next to the title.
Footer: Back (text button) · Skip (only where allowed) · Continue (primary; when disabled
show the reason). Show completed, current and upcoming step states.
```

---

## Part D — Student app (37 pages)

### W-S01 · Welcome / Landing Entry
*Spec purpose:* Introduce SAT1600 and convert visitors into registered learners. · *Shell:* public, no sidebar
```text
Design the public landing page for SAT1600 (no app sidebar), 1440×900, full scrolling page.
Goal: a first-time visitor understands SAT1600 in 5 seconds and clicks "Get started".

Layout, top to bottom:
1. Header (72px, white): logo left; links Courses · Pricing · FAQ; compact language
   dropdown (EN / RU / UZ); "Sign in" ghost button; "Get started" emerald primary button.
2. Hero (two columns): left — H1 "Prepare for the Digital SAT with a plan built around
   you", one-line subhead naming the three pillars (video lessons, targeted practice,
   Digital SAT–style mock tests), primary "Get started", secondary "Sign in". Right — the
   penguin mascot beside a cropped, realistic preview of the student dashboard (score
   estimate card, today's plan).
3. Benefits: 4 cards with line icons — Lessons in EN/RU/UZ · Question bank by domain and
   difficulty · Mock tests with the Desmos calculator · AI tutor that explains, not just
   answers.
4. "How it works" 3-step strip: Set target & exam date → Take a diagnostic → Follow your
   daily plan.
5. Learning preview: tabbed showcase (Lesson player / Practice question / Results) using
   real UI crops.
6. Social proof slot: design a verified-testimonial card (photo, name, school, verified
   score badge with date) AND the fallback where the whole section is hidden when no
   verified content exists.
7. Pricing teaser, FAQ accordion (5 items), footer with links, language switcher, legal and
   the disclaimer "SAT is a trademark of the College Board, which is not affiliated with
   SAT1600."

Show hover/focus on CTAs and the language dropdown open.
Responsive: at 1024 the hero stacks (text first, visual second); at 390 the header becomes
logo + "Get started" + menu icon and benefit cards become a vertical list.
Avoid: fake counters ("10,000+ students"), generic stock photos, College Board logos.
```

### W-S02 · Language Selection
*Spec purpose:* Choose interface language. · *Shell:* onboarding (C7), step 1
```text
Design the "Choose your language" onboarding screen (C7 frame, step 1 of 6), 1440×900.
Goal: pick the interface language confidently in one click.

Layout: centered card (max 720px) on #F5F8F6; small waving penguin beside the title.
- Title in all three languages, stacked: "Choose your language / Выберите язык / Tilni
  tanlang".
- Three large selectable cards in a row: English · Русский · Oʻzbekcha (lotin). Each card:
  language name in its own script, EN/RU/UZ badge, one sample UI sentence in that language.
  Selected card: emerald border, mint fill, check icon top-right.
- Live preview strip below: a mini sidebar + button rendered in the chosen language.
- Helper note: "You can choose the language of lessons separately later. Changing language
  never resets your progress."
- Footer: Continue (primary).

States: default (preselected from browser locale, labelled "Detected"), selected, saving,
save error with retry, offline.
Responsive: at 768 cards stack full-width; at 390 the preview strip is hidden.
Avoid: country flags for languages; Uzbek Cyrillic (spec is Uzbek Latin only).
```

### W-S03 · Registration
*Spec purpose:* Create a secure student account. · *Shell:* onboarding, step 2
```text
Design the "Create your account" screen (onboarding step 2 of 6), 1440×900.
Goal: create a secure student account with minimal friction.

Layout: split screen — left 45% deep-green brand panel with the penguin, 3 short benefits
(Personal study plan · Mock tests with Desmos · Progress synced across web and phone) and
the step indicator; right 55% white panel with the form (max 420px, vertically centered).
Form: SSO buttons first (design a configurable list, e.g. "Continue with Google"), divider
"or with email", Full name, Email, Password with show/hide toggle, strength meter and a live
requirements checklist, consent checkbox "I agree to the Terms and Privacy Policy" (links),
optional marketing opt-in (unchecked), "Create account" primary, "Already have an account?
Sign in". Annotate autocomplete attributes (name, email, new-password) for password
managers.

States: empty; inline errors (invalid email, weak password); neutral duplicate message
("If this email is already registered, sign in or reset your password"); submitting
(button spinner, fields locked); rate-limited ("Too many attempts — try again in 5
minutes"); success → "Check your email" panel showing the address, "Resend" with cooldown
timer and "Change email".
Responsive: at 1024 the green panel becomes a slim top banner; at 390 single column with
full-width SSO buttons.
Avoid: asking for phone, birthday or school here (minimum data).
```

### W-S04 · Login
*Spec purpose:* Authenticate returning users. · *Shell:* public, no sidebar
```text
Design the "Sign in" screen for returning students, 1440×900. Reuse the Registration split
template for consistency.
Goal: fast, secure sign-in that returns the user to where they were going.

Layout: left green panel (penguin, "Welcome back", small line "Your plan is waiting");
right form column (max 400px): SSO buttons, divider, Email, Password with show/hide eye
toggle, "Forgot password?" link aligned right above the field, "Keep me signed in"
checkbox, "Sign in" primary, "New to SAT1600? Create an account".
If redirected from a protected page, show an info banner: "Sign in to continue to Mock
Test Lobby".

States: empty; loading; generic error "Email or password is incorrect" (never say which);
lockout after repeated failures with countdown; session-expired banner ("You were signed
out for security — sign in again"); offline ("Sign-in needs a connection"); SSO failure.
Responsive: green panel hidden below 1024; at 390 compact logo + small mascot header.
```

### W-S05 · Password Recovery
*Spec purpose:* Recover account access. · *Shell:* public, no sidebar
```text
Design the password recovery flow, 1440×900, as three states of one centered card (440px)
on #F5F8F6 with a small penguin holding a key.
Goal: recover access without revealing whether an email is registered.

A) Request: "Forgot your password?", one-line explanation, Email field, "Send reset link"
   primary, "Back to sign in" link.
B) Sent (neutral): envelope illustration, "If an account exists for madina@example.com,
   we've sent a reset link. It works once and expires soon." Actions: "Resend link" with
   cooldown ("Resend in 0:45"), "Try another email", "Back to sign in". Tip: check spam.
C) Set new password (opened from the email link): new password + confirm, strength meter,
   "Update password"; plus the expired/used-link variant ("This link has expired — request
   a new one").

States: validation error, sending, rate-limited, offline.
Responsive: card is full-width with 16px margins at 390.
```

### W-S06 · Target Score Setup
*Spec purpose:* Capture the student's SAT goal. · *Shell:* onboarding, step 3
```text
Design "Set your target score" (onboarding step 3 of 6), 1440×900.
Goal: capture a goal score that drives recommendations — clearly a goal, never a
prediction.

Layout (max 760px, centered):
- Title "What score are you aiming for?" + subtitle "We use this to prioritise what you
  study. It's your goal, not a prediction."
- Big score display (e.g. 1450, 64px tabular numerals) with a slider 400–1600 in steps of
  10, −/+ buttons and direct numeric input (keyboard accessible).
- Quick-pick chips: 1200 · 1300 · 1400 · 1500 · 1550+.
- Collapsible "Do you have a previous score? (optional)": total (400–1600) or Math / R&W
  (200–800 each), source (Official SAT / PSAT / Practice test), date.
- Mint explanation box: how the target is used (topic priority, plan intensity).
- Footer: Back · Skip for now · Continue.

States: invalid value (e.g. 1610 or not a multiple of 10 → inline correction), saving,
saved, offline (stored locally, syncs later).
Responsive: at 390 the slider spans full width and chips scroll horizontally.
Avoid: "You will get 1450", probability-of-success meters.
```

### W-S07 · Exam Date Setup
*Spec purpose:* Record planned SAT date. · *Shell:* onboarding, step 4
```text
Design "When is your SAT?" (onboarding step 4 of 6), 1440×900.
Goal: record the planned exam date (or "not sure") and reminder preferences.

Layout: two columns in a centered 880px container.
- Left: inline month calendar with keyboard navigation; past dates disabled; selected date
  in an emerald circle. Above it a toggle "I'm not sure yet" — when on, the calendar dims
  and an estimate dropdown appears (In about 1 / 2 / 3 / 6 months).
- Right: live countdown card — "13 March 2027 · 99 days to go" with a 14-week bar and what
  it means ("Enough time for ~4 full mock tests").
- Reminder preferences: "Weekly progress summary", "Exam countdown reminders (30, 7 and 1
  day before)", channel chips (Email / Push), all opt-in.
- Small text: "Times shown in Asia/Tashkent (change)".
- Footer: Back · Skip · Continue.

States: nothing selected, date selected, not sure, very close date warning ("Less than 2
weeks — we'll build an intensive plan"), saving, offline.
Responsive: at 768 columns stack (calendar first); at 390 native date input + countdown card.
Avoid: listing official test dates as confirmed; if ever shown they must be admin-maintained
and labelled "Verify on collegeboard.org".
```

### W-S08 · Daily Study Goal
*Spec purpose:* Create a realistic routine. · *Shell:* onboarding, step 5
```text
Design "Build your weekly routine" (onboarding step 5 of 6), 1440×900.
Goal: set a realistic schedule the system turns into an editable plan.

Layout:
- Title + subtitle "Pick the days and time you can study. You can change this anytime."
- Week selector: 7 day chips Mon–Sun; selected = study day, unselected = rest day (moon
  icon + "Rest" label). Default Mon–Fri on.
- Minutes per day: segmented 15 · 30 · 45 · 60 · 90 · Custom; link "Set different times per
  day" expands to a per-day row.
- Reminder time picker (e.g. 18:30) + "No reminders" option.
- Sticky summary card on the right: "3 h 45 min per week · 5 study days · ~70 sessions
  before 13 Mar", workload label (Light / Balanced / Intensive) and a gentle note if the
  total looks tight for the goal ("This may be tight for 1450 — you can adjust later").
- Footer: Back · Continue.

States: no days selected (Continue disabled with reason), valid, intensive warning, saving.
Responsive: at 390 day chips wrap into 2 rows; the summary becomes a sticky bottom bar with
the weekly total + Continue.
Avoid: guilt or streak-pressure language.
```

### W-S09 · Diagnostic Introduction
*Spec purpose:* Explain the initial assessment. · *Shell:* onboarding step 6 / focus mode
```text
Design "Diagnostic test — before you start" (onboarding step 6 of 6; also reachable later
from the dashboard), 1440×900, minimal chrome (logo + Exit).
Goal: the student starts calmly and understands it's a baseline, not an official score.

Layout (centered 880px):
- Badge "Baseline assessment", title "Let's find your starting point", penguin with a
  clipboard.
- Three fact tiles: Subjects (Math + Reading & Writing) · Questions (e.g. 40) · Estimated
  time (~45 min) — values come from the diagnostic blueprint.
- "What to expect" list with icons: answers save automatically; you can pause and resume
  (show the rule from the blueprint); Desmos is available on Math questions; no
  explanations until the end.
- "How results are used": builds your study plan; result is an unofficial estimate, not a
  College Board score.
- Device check row: connection ✓, screen size ✓ (≥1024px recommended).
- Actions: "Start diagnostic" primary, "Do it later" secondary (dashboard shows a reminder
  card).
Variant: existing session → "Resume diagnostic · 18 of 40 answered".

States: new, resume, expired session ("Start a new diagnostic"), offline (Start disabled
with reason), loading.
Responsive: tiles stack at 390.
```

### W-S10 · Diagnostic Test
*Spec purpose:* Measure starting ability. · *Shell:* focus mode, C2 diagnostic mode
```text
Design the diagnostic test workspace using the Question workspace (C2) in "diagnostic"
mode, 1440×900, focus mode (no sidebar).
Goal: answer questions with zero worry about losing work.

Layout:
- Top bar: "Diagnostic · Math" label, "Question 12 of 40" with a thin progress bar, timer
  only if the diagnostic is timed (otherwise hidden, with "Show time" toggle), save status
  ("Saved · 2s ago" / "Saving…" / "Offline — answers kept on this device"), "Pause & exit".
- Left pane: question number, Mark for review, stem (math, tables, charts, passages), four
  large choice rows A–D or a grid-in field with format hints.
- Right pane: Desmos for Math (collapsible); collapsed rail for Reading & Writing.
- Bottom bar: Back · navigator "12 / 40 ▴" (C3) · Next.

States: answer selected; marked; autosave failed (inline retry, answer kept locally);
reconnecting banner; resumed toast ("Welcome back — continuing at question 12"); final
"Submit diagnostic" confirmation listing unanswered questions; double-submit prevented
("Submitting…", disabled).
Responsive: below 1024 a single column with the question first; tools in a full-screen
drawer via a "Calculator" button; bars stay fixed.
Avoid: any correctness feedback or red/green on choices during the diagnostic.
```

### W-S11 · Diagnostic Results
*Spec purpose:* Turn baseline performance into next steps. · *Shell:* student shell
```text
Design "Your starting point" — diagnostic results, 1440×900, student shell.
Goal: convert the baseline into one clear, honest next step.

Layout:
- Hero (C4 large): "Unofficial SAT1600 estimate 1180" with range 1130–1230, "Based on 40
  diagnostic questions · method v1.2 · How we estimate", next to "Goal 1450 · 270 to go".
- Section cards: Math 610 (range) · Reading & Writing 570 (range).
- Domain breakdown (bars or table) for all 8 domains — Algebra, Advanced Math, Problem-
  Solving & Data Analysis, Geometry & Trigonometry, Information & Ideas, Craft &
  Structure, Expression of Ideas, Standard English Conventions — with accuracy, sample size
  ("n = 5") and a status label (Strength / Developing / Priority).
- "Start here": top 3 priority topics, each with its reason ("3 of 4 incorrect on Linear
  equations in two variables") and links Watch lesson · Practice 10 questions.
- Primary "Create my study plan"; secondary "Review my answers".
- Penguin celebrates finishing the diagnostic (not the score).

States: scoring in progress (skeleton + "Scoring your answers…"), partial diagnostic
(wider ranges + note), error.
Responsive: section cards stack; domain table becomes cards at 390.
Avoid: implying the number is official, comparisons with other students, "fail" language.
```

### W-S12 · Student Dashboard
*Spec purpose:* Provide a central daily learning workspace. · *Shell:* student shell (Home)
```text
Design the student Home dashboard, 1440×900, student shell with Home active.
Goal: in 3 seconds the student knows what to do next and clicks "Continue".

Layout (12-column grid):
- Greeting row: "Good evening, Madina" + date; right: chip "SAT in 99 days".
- Row 1 (dominant): Continue Learning card (8 cols) — thumbnail, "Linear equations in two
  variables · Lesson 3 of 6 · 7:42 left", progress bar, big "Continue" button, and "Next
  up" with 2 plan items. Right (4 cols): Today's goal ring (32 / 45 min) and streak
  (12 days, gold flame icon + text).
- Row 2: score card (C4 medium) — Target 1450 vs Latest estimate 1310 with source mock and
  date + sparkline; Math and R&W progress cards; "This week" plan card (5 tasks with
  checkboxes, "Open planner").
- Row 3: Recommended practice (3 chips from weak skills), recent activity, upcoming
  suggestion ("Next full mock: Saturday").
Do NOT include a competition, leaderboard or ranking module (removed from scope).

States: brand-new user (no estimate → "Take the diagnostic to see your starting estimate"),
no exam date set, overdue tasks, offline banner, loading skeleton.
Responsive: at 1024 sidebar collapses to icons and cards go 2-up; at 390 order is Continue
→ Today's goal → Score → Plan, with the bottom tab bar.
Avoid: more than one primary button above the fold; invented "students like you" stats.
```

### W-S13 · Learning Center
*Spec purpose:* Browse the learning catalog. · *Shell:* student shell (Learn)
```text
Design the Learn catalog ("Learning Center"), 1440×900, student shell with Learn active.
Goal: find the right lesson fast and see what's done, in progress or locked.

Layout:
- Header: "Learn" + search ("Search lessons, topics, skills…") + Filters button + grid/
  list toggle.
- Subject tabs: Math · Reading & Writing (each with overall progress %).
- "Recommended path" strip: 4 next topics in priority order with reason badges ("From
  your diagnostic").
- Domain grid: 4 cards per subject — icon, name, topic and lesson counts, progress bar,
  state chip (Not started / In progress / Mastered), lock + "Pro" chip if not entitled.
- Filter panel: Level (Foundation / Core / Advanced), Status, Type (Video / Practice),
  Content language.
- "Recently viewed": 4 lesson mini-cards with resume points.

States: search with no results (penguin + suggestion "Try 'quadratics'"), locked content
tooltip ("Included in Pro — See plans"), loading skeleton, offline (only downloaded items,
tagged "Available offline").
Responsive: 2 domain cards per row at 1024, 1 per row at 390; tabs become a segmented control.
```

### W-S14 · SAT Math Domain
*Spec purpose:* Explore Math domains. · *Shell:* student shell (Learn › Math)
```text
Design the SAT Math overview page, 1440×900, student shell, breadcrumb Learn › Math.
Goal: see all 4 Math domains, their topics, and the best next topic.

Layout:
- Header: "SAT Math", overall mastery 42%, "Practice all Math" button.
- Mint banner "Recommended next topic: Nonlinear functions — builds on Linear functions
  (mastered)" + Start.
- 4 domain cards: Algebra · Advanced Math · Problem-Solving & Data Analysis · Geometry &
  Trigonometry — progress bar, lesson/practice counts, "Practice domain".
- Topic tree for the selected domain (domains list left 4 cols, topics right 8 cols).
  Topic row: name, lesson count, practice count, mastery state with icon + text (Not
  started / Learning / Practiced / Mastered), prerequisite hint ("Needs: Linear equations
  in one variable" link), actions Open · Practice.
  Example Algebra topics: Linear equations in one variable; Linear functions; Linear
  equations in two variables; Systems of two linear equations; Linear inequalities.

States: prerequisite not met (soft lock with explanation, still openable), locked by plan,
new user (no progress), loading.
Responsive: domain cards 2×2 at 1024; tree becomes an accordion at 768.
```

### W-S15 · Reading & Writing Domain
*Spec purpose:* Explore Reading & Writing domains. · *Shell:* student shell (Learn › R&W)
```text
Design the SAT Reading & Writing overview page, 1440×900, student shell, breadcrumb Learn ›
Reading & Writing. It must mirror the Math page (W-S14) so both feel like one system.
Goal: see the 4 R&W domains and jump into a skill's lesson or targeted practice.

Layout:
- Header: "Reading & Writing", overall skill progress, "Practice all R&W".
- 4 domain cards: Information & Ideas · Craft & Structure · Expression of Ideas · Standard
  English Conventions — progress ring, lesson and practice counts.
- Skill list for the selected domain (e.g. Craft & Structure → Words in context; Text
  structure and purpose; Cross-text connections). Row: skill name, question format icon
  (short passage / paired passages), 5-segment skill meter, lesson and practice counts,
  actions Open lesson · Targeted practice.
- Side card: "Build vocabulary for Words in context" → Vocabulary (W-S26).

States: same as the Math page (prerequisite hints, locked, empty, loading).
Responsive: same as the Math page.
```

### W-S16 · Topic Detail / Lesson List
*Spec purpose:* Explain topic objectives and sequence. · *Shell:* student shell
```text
Design a topic detail page, e.g. "Linear equations in two variables", 1440×900, student
shell.
Goal: understand what the topic covers and continue the right lesson.

Layout:
- Breadcrumbs: Learn › Math › Algebra › Linear equations in two variables.
- Header: title, 2-line description, chips (Algebra · Core · ~55 min), "3 of 6 lessons"
  progress, bookmark icon.
- Left (8 cols): "What you'll learn" — 4 objectives; ordered lesson list: number, title,
  type icon (video / reading / practice), duration, status with icon + text (Completed /
  In progress — 7:42 left / Not started / Locked). Current lesson highlighted with
  "Continue".
- Right (4 cols, sticky): Prerequisites card (mastery state of each), Related practice
  (Quick 10 · By difficulty · Mixed), Your stats (accuracy 64% over 25 questions).

States: all completed ("Practice to master" CTA), missing prerequisite banner, locked
lesson tooltip, loading.
Responsive: right column moves under the header at 1024; compact rows at 390.
```

### W-S17 · Video Lesson Player
*Spec purpose:* Deliver localized teacher videos and slides. · *Shell:* student shell (sidebar collapsed)
```text
Design the video lesson player, 1440×900, student shell with the sidebar collapsed to icons.
Goal: watch, read along, take notes, then jump into practice.

Layout:
- Top: breadcrumbs, lesson title "Lesson 3: Slope-intercept form", language controls
  "Video: Русский · Captions: Oʻzbekcha".
- Left (~65%): 16:9 player with layout toggle Teacher / Slides / Teacher + Slides
  (picture-in-picture). Controls: play, ±10s, timeline with chapter ticks and bookmark
  markers, speed (0.75–2×), captions menu (EN / RU / UZ / Off), quality, fullscreen.
- Right (~35%) tabs: Transcript (auto-scroll, current line highlighted, click to seek,
  search) · Notes (timestamped, "Add note at 04:12") · Bookmarks.
- Below the player: key-formula summary card; "Check your understanding" with 3 related
  questions and "Practice now"; Previous / Next lesson; "Mark as complete".

States: resume prompt ("Resume from 04:12?"), buffering, video not available in the chosen
language (offer the others), captions missing for a language, offline (plays only if
downloaded).
Responsive: at 1024 the right panel becomes tabs under the player; at 390 full-width player.
Accessibility: keyboard shortcuts (K, J, L, C) listed in a "?" popover.
```

### W-S18 · Question Practice
*Spec purpose:* Provide focused SAT practice. · *Shell:* student shell (Practice › Question bank)
```text
Design Question Practice + Question Bank as two screens, 1440×900, student shell with
Practice active.

(A) Setup / Question Bank
- Step 1, most prominent: Subject Scope Selector (C1, practice variant) — Math · Reading &
  Writing · Both. No preselection unless the student saved a preference. Everything below
  stays greyed with the hint "Choose a subject to see domains" until a choice is made.
- After choosing, filters adapt: Math → Math domains/skills; R&W → R&W domains and
  passage formats; Both → two filter groups labelled by subject + a "Mixed session" toggle.
- Filters: domain, topic, difficulty (Easy / Medium / Hard), score band / skill, solved
  status (Unsolved / Solved / Incorrect), Marked for review, Redo list, number of
  questions (10 / 20 / 30 / custom), Timed / Untimed.
- Right summary card: "24 questions match · Math · Algebra · Medium · Untimed" + "Start
  session"; saved presets.
- Table view toggle: question ID, subject label, domain, difficulty, status, last attempt.

(B) Practice session — C2 in practice mode: top bar (subject chip, "Question 4 of 20",
optional timer, End session); left question with Flag + Bookmark; right pane Desmos (Math
only, when permitted) or reference tools; bottom Back / navigator / Submit / Next. After
Submit: correct/incorrect state with icon + text, explanation unfolds below the choices
with "Ask AI tutor"; attempt chip ("Your 2nd attempt"). Each question submits once.

States: no subject chosen, no matching questions ("Widen difficulty"), premium filters
locked, filters restored when returning, offline (answers queued).
Responsive: filters become a bottom sheet at 768; the session goes single column with a
tools drawer.
```

### W-S19 · Explanation & AI Tutor
*Spec purpose:* Teach the reasoning behind answers. · *Shell:* student shell
```text
Design the Explanation & AI Tutor screen shown after answering a practice question,
1440×900, student shell.
Goal: teach the reasoning; offer hints first if the student wants to retry.

Layout (two columns):
- Left (~60%): the question (collapsed to a summary + "Show full question"); student's
  answer vs correct answer with icon + text; tabs: Step-by-step solution (numbered,
  expandable steps with rendered math) · Concept (short recap card linking to the lesson)
  · Why the other choices are wrong (one card per distractor, e.g. "B — you multiplied
  instead of dividing") · Hints (ladder Hint 1 → Hint 2 → Hint 3 → Show solution, each
  revealed by click).
- Right (~40%): AI Tutor panel — header "AI Tutor · based on this question's approved
  solution", conversation history, suggestion chips ("Explain step 2 differently", "Why
  not C?", "Give me a similar question"), composer, source chips showing the grounding
  (lesson / approved solution), "Report a problem", usage indicator if quotas apply.

States: tutor typing; tutor unavailable or quota reached (approved solution stays visible);
solution missing ("Solution not available yet — reported to our team"; AI disabled for this
question instead of guessing); reported content.
Responsive: at 1024 the tutor becomes a right slide-over; at 390 a full-screen chat sheet.
Avoid: AI text without its grounding source. This screen never appears in timed mocks.
```

### W-S20 · Mistake Review
*Spec purpose:* Turn incorrect responses into revision. · *Shell:* student shell (Practice › Mistakes)
```text
Design Mistake Review, 1440×900, student shell (Practice › Mistakes). Add a tab
"Intelligence" that opens AI-10.
Goal: turn wrong answers into targeted re-practice.

Layout:
- Header: "Mistakes to review" + count (38 open) + "Retry selected" primary.
- Insight strip (3 cards): "Repeated: Systems of equations — 4 mistakes in 2 weeks", "Most
  common tag: Misread question (9)", "Fixed this week: 6".
- Filter bar: subject, domain, topic, source (Practice / Mock / Diagnostic), error tag,
  date range, status (Open / Retried / Mastered).
- Master–detail: left table (question snippet, subject chip, domain, date, your answer,
  correct answer, error tags, attempts) with checkboxes; right detail pane: full question,
  your answer vs correct (icon + text), explanation, error-tag editor (Concept gap,
  Calculation slip, Misread prompt, Strategy, Time pressure, Guess), "Retry this question".
- Mastery rule shown as progress dots: an item becomes Mastered only after repeated correct
  retries (e.g. 2 correct on different days).
A retry creates a new attempt; the original stays in history.

States: no mistakes yet ("Nothing to fix yet — keep practising"), all cleared, filtered
empty, retry in progress.
Responsive: list and detail become separate screens at 768.
```

### W-S21 · Bookmarks
*Spec purpose:* Store questions, lessons and vocabulary. · *Shell:* student shell (Bookmarks)
```text
Design Bookmarks, 1440×900, student shell with Bookmarks active.
Goal: find anything saved and reopen it in its original context.

Layout:
- Header: "Bookmarks" + search + sort (Newest / Oldest / Subject / Tag).
- Tabs with counts: Questions (42) · Lessons (12) · Vocabulary (85).
- Tag chips row (user tags "Before mock", "Hard", "Formulas") + "Manage tags".
- Questions tab: rows — subject chip, question snippet, domain, difficulty, saved date,
  tags, last result; actions Open · Remove.
- Lessons tab: cards — thumbnail, title, topic, saved position ("at 04:12"), Resume.
- Vocabulary tab: word, short definition, status (Learning / Known), "Study as flashcards".
- Bulk mode: checkboxes → action bar (Add tag · Remove · Study selected).
- Sync indicator: "Synced across devices · 2 min ago".

States: empty tab (penguin + "Use the bookmark icon on any question to save it"), removal
with Undo toast, offline (changes pending sync).
Responsive: rows become cards; bulk bar sticks to the bottom at 390.
```

### W-S22 · Study Planner
*Spec purpose:* Organize preparation around exam date. · *Shell:* student shell (Planner)
```text
Design the Study Planner, 1440×900, student shell with Planner active. Add an "AI plan"
view that opens AI-14.
Goal: see and adjust the plan leading to the exam date.

Layout:
- Header: "Study plan", chip "SAT in 99 days", view switch (Week / Month / Agenda), "Edit
  study goal".
- Main (9 cols) Week view: 7 columns Mon–Sun with task cards — subject stripe + text label,
  e.g. "Math · Lesson · 20 min", "R&W · Practice 15 Qs · 25 min", "Mock · Full SAT ·
  2 h 14 min". Rest days shaded with a moon icon; today highlighted. Cards drag to
  reschedule AND have a "Move to…" menu (keyboard alternative).
- Right rail (3 cols): weekly goal (minutes done / planned, tasks 7 / 12), per-day workload
  meter (warns when a day exceeds the set minutes), "Overdue (2)" with "Reschedule all",
  reminder settings link.
- Task card states: planned, in progress, completed (check + muted), overdue (warning icon +
  text), skipped.
- Month view: calendar with task-density dots and the exam date flagged.

States: no plan yet ("Create my plan"), overloaded day warning, offline edits pending,
drag in progress (drop zones highlighted).
Responsive: at 768 the week becomes a day-by-day agenda; drag is replaced by a "Move" sheet.
```

### W-S23 · Mock Test Selection
*Spec purpose:* Choose full, section or module practice. · *Shell:* student shell (Practice › Mock tests)
```text
Design the Mock Test catalog, 1440×900, student shell (Practice › Mock tests). Same flow as
AI-01 — keep them consistent.
Goal: choose exactly what kind of mock to take — scope first, then type.

Layout:
- Step 1 (required): Subject Scope Selector (C1, mock variant) — Full SAT (Math + Reading &
  Writing) · Math only · Reading & Writing only. Nothing below is active until chosen.
- Step 2: test type — Full-length simulation · Section test · Custom subject practice mock
  (only when enabled; otherwise shown as unavailable with a reason).
- Catalog grid of test cards: "SAT1600 Mock 3", scope chip (FULL SAT / MATH ONLY / R&W ONLY;
  single-subject cards add "Section simulation — not a full SAT"), duration, question
  count, blueprint version ("v2026.2"), language, permitted tools (Desmos icon only where
  allowed), attempts left ("1 of 2"), status (New / In progress → Resume / Completed → View
  results), lock + "Pro" if not entitled.
  Sample values (blueprint-driven, verify before launch): Full SAT 98 Q · 2 h 14 min; Math
  44 Q · 70 min; R&W 54 Q · 64 min.
- Right rail: "Before you start" summary, device checklist, test history (date, scope,
  estimate).
- "Continue" opens instructions — it never starts the timer.

States: unfinished session banner ("You have an unfinished Math-only mock — Resume / Discard"
with confirmation), not entitled, no attempts left, offline (catalog cached, start disabled).
Responsive: cards 2 per row at 1024, 1 per row at 390; the scope selector always comes first.
```

### W-S24 · Digital SAT Mock Test
*Spec purpose:* Deliver a focused Digital SAT-style simulation. · *Shell:* focus mode, C2 timed mode
```text
Design the timed Digital SAT–style mock exam workspace, 1440×900, focus mode (no sidebar,
no notifications), using C2 in "timed mock" mode. Must match AI-03. Original SAT1600
design — not a copy of Bluebook.
Goal: a calm, distraction-free exam that never loses an answer.

Layout:
- Top toolbar (fixed 56px): left "Full SAT · Math · Module 1" (scope + section + module);
  center server-synced countdown "34:12" with a Hide toggle (last 5 minutes: warning color
  + "5 minutes left" text); right Directions, Desmos (only when permitted), Reference
  sheet, Exit (confirmation).
- Left pane: "Question 7", Mark for review (flag + label), stem with math / chart / table;
  for R&W a short passage above the question; choices A–D as large rows with an
  answer-eliminator toggle; grid-in field with allowed-format helper.
- Right pane: official Desmos graphing calculator for Math — resizable via the divider,
  collapsible; for R&W collapsed to a thin rail.
- Bottom bar (fixed 64px): student nickname left; "Question 7 of 22 ▴" navigator (C3)
  center; Back / Next right.
- Also design the section-break screen: "Break · Next: Math" with countdown and "Resume
  testing" (only if the blueprint allows returning early).

States: subtle autosave indicator; connection lost (answers stored locally, server timer
continues, banner "Reconnecting…"); time expired (module auto-submitted, calm message);
restored after refresh ("Restored — 3 answers synced"); exit confirmation ("Your attempt
stays in progress").
Hard rule: no hints, AI tutor, correctness feedback or explanations anywhere on this screen.
Responsive: below 1024 the right pane becomes Question / Tools tabs; bars stay fixed and only
the content region scrolls.
```

### W-S25 · Mock Test Results
*Spec purpose:* Explain performance after a mock test. · *Shell:* student shell
```text
Design Mock Test Results, 1440×900, student shell. Same page as AI-05 — keep one design.
Goal: explain performance honestly and point to what to study next.

Layout:
- Header: "SAT1600 Mock 4 · Full SAT · completed 2 Dec 2026", scope chip, blueprint and
  scoring version.
- Score hero (C4): "Unofficial SAT1600 estimate 1310" (range 1270–1350) · Math 680 ·
  R&W 630, note "Scoring model v3 — not an official College Board score · How we estimate".
  Raw accuracy tiles shown separately and styled differently from the scaled estimate:
  "Math 33 / 44 correct · R&W 38 / 54 correct".
- Single-subject variant: only that section's estimate, labelled "Math-only section
  simulation", no total.
- Domain breakdown: 8 bars with accuracy + question count.
- Pacing: time used vs allowed per module; questions that took > 2× the median highlighted.
- Answer review table: Q#, module, domain, your answer, correct answer, result (icon +
  text), time spent, Review (opens AI-07).
- Strengths / priority skills and recommendations with CTAs (Practice skill, Watch lesson,
  Add to plan). Actions: Review mistakes · AI analysis (AI-06) · Retake later.

States: results processing, expired attempt (scored on answered questions, with a note),
comparison unavailable (different scoring version).
Responsive: tables become cards at 768.
```

### W-S26 · Vocabulary
*Spec purpose:* Build SAT vocabulary. · *Shell:* student shell (Vocabulary)
```text
Design the Vocabulary library, 1440×900, student shell with Vocabulary active.
Goal: find, learn and track SAT words with translations.

Layout:
- Header: "Vocabulary" + counts (Learning 64 · Known 210 · New 1,240) + "Study flashcards"
  primary.
- Toolbar: search (word, definition or translation), topic filter (Science, History,
  Literature, Transitions…), status filter, translation language (RU / UZ / none),
  Table / Cards view toggle.
- Table: word (part of speech + pronunciation button), definition, example sentence with
  the word highlighted, synonym chips, translation, tags, status selector (New / Learning /
  Known), bookmark.
- Row click → right drawer: larger example, related words, where it appeared ("Seen in a
  Craft & Structure question").
- Bulk select → add to a flashcard deck.

States: empty search, filtered empty, loading, offline (downloaded decks only).
Responsive: table becomes word cards at 768; drawer becomes full screen at 390.
```

### W-S27 · Vocabulary Flashcards
*Spec purpose:* Support active recall and spaced repetition. · *Shell:* focus mode
```text
Design the flashcard study session, 1440×900, focus mode ("Exit" top-left, no sidebar).
Goal: quick active recall with spaced repetition.

Layout:
- Top: deck name "SAT words · Learning", progress bar "12 / 30", counts (Review again 3 ·
  Known 9).
- Center: large card (~640×400). Front: word, part of speech, pronunciation button; flip
  with click or Space (reduced motion: crossfade instead of 3D flip). Back: definition,
  example sentence, translation (RU / UZ per setting), synonyms.
- After flipping, two big buttons: "Review again" and "I know it", with keyboard hints
  (1 / 2) and the next review time under each ("in 10 min" / "in 3 days").
- End-of-session screen: words reviewed, % known, next review due, "Study 10 more" /
  "Back to vocabulary"; penguin celebrates.

States: nothing due ("All caught up — next review tomorrow 09:00"), offline (works and syncs
later).
Responsive: card fills the width at 390; swipe left/right as an alternative to the buttons.
```

### W-S28 · Analytics
*Spec purpose:* Show evidence of learning progress. · *Shell:* student shell (Analytics)
```text
Design the student Analytics page, 1440×900, student shell with Analytics active. Add tabs
"Time" (AI-11) and "Mock progress" (AI-15).
Goal: show real evidence of progress — and its limits.

Layout:
- Filters: date range (Last 30 days), subject (All / Math / R&W), source (All / Practice /
  Mocks).
- KPI row (4 tiles): latest estimate 1310 (unofficial, from Mock 4) · questions answered
  612 · accuracy 68% · study time 21 h 40 m — each with change vs previous period and
  sample size.
- Score trend line: mock estimates over time with range bands, target line at 1450, points
  labelled by mock; a visible break where scoring versions differ.
- Math vs R&W accuracy (small multiples) and domain mastery (8 domains × weeks heat table).
- Weekly question volume bars; time per question by difficulty.
- Mock history table: date, scope, estimate, Math, R&W, Review.
- Recommendations: 3 insights linked to practice, e.g. "Geometry & Trig accuracy 48%
  (n = 25) → Practice 15 questions".

States: not enough data ("Answer at least 20 questions to see trends"), filtered empty,
loading.
Responsive: charts go full width at 1024; KPI tiles 2×2 at 390; tables become cards.
Avoid: any chart without its sample size; percentiles vs other students.
```

### W-S38 · Profile
*Spec purpose:* Show learning identity and progress. · *Shell:* student shell
```text
Design the student Profile page, 1440×900, student shell (avatar menu › Profile).
Goal: show learning identity and progress, with full control over what is public.

Layout:
- Header card: avatar (initials fallback), nickname "@madina_k" (shown publicly by default
  instead of the real name), display name (private by default), target 1450 chip, member
  since, "Edit profile" button, visibility chip ("Profile: Private").
- Stats row: best practice estimate 1310 (unofficial, with date), study days 47, questions
  solved 612, lessons completed 38.
- Achievements grid: earned badges (gold fill, dark text label) and locked badges (grey,
  with the requirement), e.g. "7-day streak", "First full mock", "100 Algebra questions".
- Activity heatmap (last 12 weeks).
- Visibility card: toggles "Public profile", "Show estimate", "Show achievements" + "Preview
  as others see it".

States: new user (few stats, CTA to diagnostic), public-preview mode, loading.
Responsive: header stacks and stats become 2×2 at 390.
```

### W-S39 · Settings
*Spec purpose:* Control preferences, privacy and security. · *Shell:* student shell
```text
Design Settings, 1440×900, student shell.
Goal: control preferences, privacy and security in one predictable place.

Layout: left vertical tab list (240px) + content panel. Tabs: Language & content ·
Appearance · Notifications · Privacy · Accessibility · Account & security · Connected
accounts · Data.
Show these tabs:
- Language & content: Interface language and Learning-content language as two separate
  selectors (EN / RU / UZ), caption default language, and the note "Changing language never
  resets your progress, answers, bookmarks or plan."
- Accessibility: text size, reduced motion, high-contrast mode, extra spacing for reading,
  keyboard shortcuts list.
- Account & security: change password (current + new), active sessions with "Sign out
  other devices", two-step verification if supported.
- Data: "Export my data" (request → email when ready); "Delete account" in a danger zone
  with a confirmation modal (type DELETE, explain what is removed and any grace period).
Saving: toggles auto-save with a "Saved" toast; sensitive actions ask for the password again.

States: saving, error, unsaved-changes guard, offline.
Responsive: at 768 the tab list becomes an index page you drill into.
```

### W-S40 · Subscription
*Spec purpose:* Explain and manage plan. · *Shell:* student shell
```text
Design Subscription & billing, 1440×900, student shell (avatar menu › Subscription).
Goal: understand the current plan and manage it honestly.

Layout:
- Current plan card: plan name + interval, status chip (Active / Trial / Past due /
  Cancelled — access until …), price in the configured currency (placeholder in UZS format,
  e.g. "000 000 soʻm / month"), next renewal date, payment method from the provider (brand
  + last 4 only), buttons Change plan · Cancel subscription.
- Entitlements with usage from the server (e.g. Mock tests 3 / 5 this month, AI tutor
  messages 120 / 300 today).
- Plan comparison table (plans and features from configuration), current plan highlighted,
  Upgrade / Downgrade with effective date ("Downgrade takes effect on 4 Jan 2027").
- Billing history: date, description, amount, tax, status (Paid / Refunded / Failed),
  invoice download.
- Cancel modal: what you lose, the date access ends, optional reason, "Keep plan" (primary)
  / "Cancel subscription".

States: payment failed banner ("Update payment method"), pending provider confirmation
("Updating your plan…"), free user, currency unavailable in region.
Responsive: comparison table becomes swipeable plan cards at 768.
Avoid: dark patterns (hidden cancel, pre-checked upsells) and invented prices.
```

### W-S41 · Notifications
*Spec purpose:* Review account and learning updates. · *Shell:* student shell
```text
Design the Notification center, 1440×900, student shell (bell › View all). Also design the
bell dropdown (latest 5 + "View all").
Goal: catch up on updates and jump to the right page.

Layout:
- Header: "Notifications" + "Mark all as read" + "Notification preferences" link (→ Settings).
- Category tabs: All · Learning · Plan & reminders · Mock tests · Account & billing · Support.
- List grouped Today / This week / Earlier. Row: category icon, title ("Your Mock 4 results
  are ready"), one-line body, time, unread dot (with "Unread" for screen readers), hover
  actions (Mark read/unread, Delete). The whole row deep-links to the related page.
- Bulk select with an action bar.

States: empty ("You're all caught up"), filtered empty, loading, offline (cached list; read
state syncs later).
Responsive: tabs scroll horizontally at 390; swipe a row to mark it read.
```

### W-S42 · Install / Offline Library
*Spec purpose:* Install PWA and manage offline content. · *Shell:* student shell
```text
Design "Install app & offline library", 1440×900, student shell.
Goal: help the student install the web app and understand what works offline.

Layout:
- Install card: device-aware instructions — Desktop Chrome/Edge (Install button), Android,
  iOS Safari (Share → Add to Home Screen, 3 illustrated steps). Status chip: Installed /
  Not installed / Not supported in this browser.
- Sync panel: connection state, last sync time, pending changes ("3 answers waiting to
  sync"), app version and an "Update available — Reload" banner.
- Offline library summary: storage bar (1.2 GB used on this device), counts by type
  (Lessons 12 · Question sets 5 · Vocabulary decks 2), "Manage downloads" → W-S44.
- "What works offline" table with icon + text: downloaded lessons — yes; downloaded practice
  sets — yes (answers sync later); flashcards — yes; mock tests — no (need a connection);
  AI tutor — no.

States: sync conflict ("This answer changed on another device — keep which?"), storage
nearly full, update ready.
Responsive: cards stack at 768.
```

### W-S43 · Edit Profile
*Spec purpose:* Edit student details. · *Shell:* student shell
```text
Design Edit Profile, 1440×900, student shell (Profile › Edit).
Goal: update a few personal details safely; collect only what's needed.

Layout: centered form card (max 640px).
- Avatar: current avatar, "Upload photo" (JPG/PNG up to 5 MB; circular crop modal),
  "Remove", or choose a preset penguin-themed avatar.
- Display name (required); Nickname (unique, inline availability check); Grade (optional:
  9 / 10 / 11 / 12 / Gap year); Region (optional); Email with a "Verified" badge — "Change
  email" opens a modal that sends a code to the new address and keeps the old one active
  until it is confirmed.
- Helper text under each optional field explaining why we ask.
- Footer: Cancel · Save changes (disabled until something changes).

States: validation errors, nickname taken, upload too large / failed, email change pending
("Verify your new email — code sent to …"), saving, saved toast.
Responsive: full-width form at 390.
```

### W-S44 · Offline Downloads
*Spec purpose:* Manage offline content. · *Shell:* student shell
```text
Design the Offline Downloads manager, 1440×900, student shell (Install & offline › Manage
downloads).
Goal: see and control every downloaded item.

Layout:
- Header: "Downloads" + storage bar (used / free) + "Download recommended" + "Remove all"
  (confirmation).
- Tabs: All · Lessons · Question sets · Vocabulary · Queued / Failed.
- Table: item (thumbnail + title), type, size, status with progress (Queued · Downloading
  45% · Paused · Downloaded · Failed + reason · Update available v1.3), version, last
  updated, actions (Pause / Resume, Retry, Update, Remove).
- Queue controls: Pause all / Resume all; "Download on Wi-Fi only" toggle.

States: storage full (blocking alert with suggestions to free space), partial download,
new content version ("A newer version of this lesson is available — your notes are kept"),
offline (queue waits), empty ("Nothing downloaded yet").
Responsive: table becomes a list with progress bars at 768.
```

### W-S45 · Help & Support
*Spec purpose:* Help users resolve issues. · *Shell:* student shell
```text
Design the Help Center, 1440×900, student shell (Help).
Goal: students solve problems themselves or reach support easily.

Layout:
- Hero: "How can we help?" + large search with instant suggestions; penguin with a headset.
- Category cards (6): Getting started · Account & sign-in · Subscription & payments ·
  Practice & mock tests · Desmos calculator · Technical & offline.
- Popular articles (8) with reading time.
- Contact block: "Message support" (opens W-S46; shows the honest expected reply time,
  e.g. "Usually replies within 24 h"), "Report an issue" (category, page, description,
  screenshot, "include device info" toggle), "My tickets" with open count.
- Article template: breadcrumb, title, body, "Was this helpful? Yes / No", related articles.

States: no search results (suggest contacting support), loading, offline (cached articles).
Responsive: categories 2-up at 768, 1-up at 390.
Avoid: account data in public articles; promising instant or live help.
```

### W-S46 · Support Chat
*Spec purpose:* Communicate with support. · *Shell:* student shell
```text
Design Support Chat (ticket conversation), 1440×900, student shell (Help › My tickets).
Goal: a clear, secure conversation with support tied to a ticket.

Layout (two columns):
- Left (320px): ticket list — subject, status chip (Open / Awaiting your reply /
  Resolved), last message time, unread dot; "New request" button.
- Right: conversation — header with ticket reference "#SUP-10428 · Payment not
  reflected", status, category, created date, agent status ("Support team · usually replies
  within 24 h"; show "online" only when actually staffed); thread with student messages
  right (mint), agent messages left (white), system events centered ("Ticket assigned",
  "Marked resolved"); attachments as file chips (type, size, "Scanned"); composer with
  attach (allowed types e.g. PNG, JPG, PDF up to 10 MB), Send, "Mark as resolved".

States: message queued offline ("Will send when you're back online"), attachment rejected
(type / size / failed scan), closed ticket (reopen option), agent typing, no tickets yet.
Responsive: list and conversation become separate screens at 768.
```

---

## Part E — Admin panel (23 pages)

Admin context to include with every admin prompt: *role-aware admin shell, dense and table-first, no mascot. Uses the C6 table pattern. Every sensitive action is confirmed and audit-logged, and controls the role can't use are hidden or shown disabled with the reason.*

### W-A01 · Admin Dashboard
*Spec purpose:* Show operational overview.
```text
Design the SAT1600 Admin Dashboard, 1440×900, admin shell (role: Super Admin).
Goal: see platform health at a glance and drill into any number.

Layout:
- Header: "Dashboard", date range (Today / 7d / 30d / Custom), freshness label "Data as of
  10:42 · refreshes every 15 min", Export (permission-gated).
- KPI cards (6): New registrations · Active students (7-day) · Schools · Published
  questions · Published courses · Mock tests completed — value, change vs previous period,
  sparkline; each card links to its filtered detail page.
- Charts: registrations & active users (line); mock completions by scope (Full SAT /
  Math-only / R&W-only, bars).
- Alerts panel: severity icon + text ("12 questions failed translation validation",
  "Payment webhook delays", "Desmos error rate 2.1%"), each linking to its queue.
- Activity feed: recent admin actions (actor, action, time) → Audit logs.

States: loading skeletons; one source down (card shows "Unavailable — Retry"); role without
revenue permission (card hidden, never shown as zero); new platform (empty).
Responsive: KPI cards 3-up at 1024, 2-up at 768, 1-up at 390.
```

### W-A02 · Student Management
*Spec purpose:* Search and manage student accounts.
```text
Design Student Management, 1440×900, admin shell (Students), using C6.
Goal: find any student and take safe, audited actions.

Layout:
- Header: "Students" + total count + Export (role-gated) + saved views.
- Filters: search (name, email, nickname, ID), status (Active / Suspended / Pending
  verification / Deleted), school, subscription (Free / paid plans / Past due), joined
  date, language.
- Table: checkbox, student (avatar, name, email — masked for roles without PII access),
  ID, status chip, school, subscription, joined, last active, actions (View, Suspend,
  Reactivate, Send password reset, Resend verification).
- Detail drawer (480px): profile summary, subscription, learning summary (latest estimate,
  questions answered, last mock), sessions/devices, support tickets, audit trail tab.
- Suspend / reactivate modal: reason (select + note) required, confirmation, logged.

States: no results, permission-limited view (masked fields with lock + "Requires Support
role"), bulk action confirmation, loading, error.
Responsive: hide low-priority columns at 1024; cards + full-page detail at 768.
```

### W-A03 · Question Bank (admin)
*Spec purpose:* Browse and maintain questions.
```text
Design the admin Question Bank, 1440×900, admin shell (Content › Questions), using C6.
Goal: browse, find and maintain thousands of versioned questions.

Layout:
- Header: "Question bank", counts by status, "New question" primary, Import.
- Advanced filters: subject, domain, topic/skill, difficulty, locale (EN / RU / UZ with
  translation status), status (Draft / In review / Published / Retired), author, updated
  date, used in mocks (yes/no), has open issues.
- Search by ID, text or LaTeX.
- Table: checkbox, ID (e.g. M-ALG-00421), version (v3), one-line rendered stem preview,
  subject, domain, difficulty, locale status (EN ✓ RU ✓ UZ pending), status, usage count,
  updated by / at, actions.
- Bulk actions: change status, assign reviewer, add tag, export — the confirmation modal
  summarises impact ("23 questions; 4 are used in published mocks and will keep their
  current version").
- Row click → preview panel rendering the question in each locale + "Open in editor".

States: empty filter result, duplicate ID warning on import, loading, publish not permitted.
Responsive: desktop-first; at 768 list cards with key fields.
```

### W-A04 · Question Editor
*Spec purpose:* Create or revise SAT questions.
```text
Design the Question Editor, 1440×900, admin shell (sidebar collapsed).
Goal: create or revise an SAT question with confidence it is correct in every language.

Layout (three panes):
- Left editor (~45%): locale tabs EN · RU · UZ with status dots; question type (Multiple
  choice / Student-produced response); passage/stimulus (rich text, tables, image upload
  with required alt text); stem (rich text + LaTeX equation editor with live render);
  choices A–D, each with a "correct" radio and a distractor rationale — or accepted answers
  with allowed formats for grid-in; step-by-step explanation blocks; hint ladder 1–3.
- Middle (~30%): metadata — subject, domain, skill ID (from the taxonomy), difficulty,
  calculator allowed, estimated time, tags, source/rights, linked lessons.
- Right (~25%): live preview toggle (practice view / mock view / mobile) and validation
  report (✓ answer key set, ✓ explanation present, ✕ RU explanation missing, ⚠ math differs
  between locales).
- Top bar: "M-ALG-00421 · v4 draft", workflow stepper Draft → In review → Approved →
  Published, autosave status, Save draft, Submit for review, Version history (diff view).

States: validation errors blocking publish, someone else editing (conflict banner),
published version locked ("Editing creates v5"), reviewer comment thread.
```

### W-A05 · Course Management
*Spec purpose:* Organize courses and paths.
```text
Design Course Management, 1440×900, admin shell (Content › Courses).
Goal: organise courses → domains → topics → lessons and publish safely.

Layout:
- Toggle between Table view (course, subject, locale, status, lessons, enrolled students,
  updated, actions Edit / Duplicate / Archive) and Structure view.
- Structure view split: left (40%) hierarchy tree with drag-to-reorder plus Move up/down
  buttons — Course "SAT Math (RU)" › Domain › Topic › Lesson, status dot per node; right
  (60%) selected node details — title per locale, status (Draft / Published / Archived),
  locale coverage, lesson count, prerequisites, entitlement (Free / paid), last edited.
- Archive flow: dependency check modal ("Used by 2 study plans and 1 recommendation —
  archive anyway?").
- Publish flow: pre-publish checklist (all lessons have content, translations approved,
  media processed).

States: unsaved order changes bar (Save order / Discard), validation errors, empty course.
```

### W-A06 · Lesson Editor
*Spec purpose:* Build structured lessons.
```text
Design the Lesson Editor, 1440×900, admin shell (sidebar collapsed).
Goal: build structured lessons from blocks, preview them, and publish through review.

Layout:
- Top bar: breadcrumb (Course › Topic › Lesson), title, locale tabs, autosave status,
  Version history, Preview, Submit for review.
- Left rail block library: Text, Heading, Equation, Worked example, Video, Image, Callout
  (Tip / Warning), Resource file, Linked questions, Quick check.
- Center canvas: stacked blocks with drag handles (plus move buttons), block toolbar (move,
  duplicate, delete), inline equation editing with live render, video block showing
  processing status and caption languages.
- Right panel: lesson settings — objectives, estimated duration, prerequisites, linked
  practice questions (search + attach by ID), entitlement, translation status per block.

States: broken link / media validation errors, missing translation badges per block, inline
review comments, published lesson read-only with "Create new version".
```

### W-A07 · Video Management
*Spec purpose:* Manage lesson videos.
```text
Design Video Management, 1440×900, admin shell (Content › Videos), using C6.
Goal: upload, process and publish lesson videos with captions and rights confirmed.

Layout:
- Header: "Videos", "Upload videos" (drag-and-drop modal), storage usage.
- Upload queue panel (collapsible): file, progress, processing status (Uploading /
  Processing / Ready / Failed).
- Asset table: thumbnail, title, audio language, course / lesson link, duration, processing
  status, captions (EN ✓ RU ✓ UZ missing), rights (Owned / Licensed until date /
  Unverified), publication status, version (v2 replaces v1), actions.
- Detail drawer: player preview, caption upload/editor (VTT/SRT with validation), thumbnail
  picker, "Replace video" (creates a new version; old stays live until publish), where-used
  list.

States: processing failed with reason, caption validation errors (overlapping timings),
rights not verified (publish blocked), empty library.
```

### W-A08 · Translation Management
*Spec purpose:* Coordinate EN/RU/UZ localization.
```text
Design Translation Management, 1440×900, admin shell (Content › Translations; role
Translator/Reviewer).
Goal: move EN / RU / UZ content through translate → review → approve without breaking math
or variables.

Layout:
- Header: locale coverage bars (e.g. RU 92% approved, UZ 71% approved) + filters: content
  type (Question, Lesson, UI string, Caption), locale, status (Missing / Machine draft /
  Translated / In review / Approved / Needs update — source changed), translator, reviewer.
- Queue (left 40%): item, type, source updated, status, assignee, due date.
- Comparison editor (right 60%): source (EN) left, target (RU / UZ tabs) right, segment by
  segment; protected tokens ({name} variables, LaTeX, answer IDs) shown as locked chips
  that can't be edited or deleted; length indicator; machine suggestion labelled "Machine
  translation — not approved".
- Actions: Save, Submit for review, Approve (reviewer only), Request changes (comment).

States: placeholder mismatch error, math mismatch error, source changed after approval
("Needs update"), approve not permitted.
```

### W-A09 · Mock Test Builder
*Spec purpose:* Assemble and validate tests.
```text
Design the Mock Test Builder, 1440×900, admin shell (Exams › Mock tests). It overlaps
AI-A01 (blueprints) and AI-A02 (assembly) — share their components.
Goal: assemble a valid mock for a specific scope and lock it once published.

Layout:
- Top bar: "SAT1600 Mock 6", version "v2026.3 draft", status, Validate, Preview as student,
  Publish (locks the version).
- Step tabs: 1 Scope · 2 Structure & timing · 3 Question pool · 4 Routing · 5 Review.
- Scope: radio cards Full SAT (Math + R&W) · Math-only · R&W-only · Section/module variant;
  languages.
- Structure: modules table (order, question count, duration, break after, calculator,
  navigation rule).
- Question pool: per-module distribution matrix (domain × difficulty, target vs actual),
  question picker with bank filters; subject guard — Math items can't be added to an
  R&W-only blueprint (disabled with tooltip) and vice versa.
- Routing: module-2 path thresholds; only verified routing configs selectable.
- Right rail: live validation (✓ counts, ✓ timing, ✕ 2 questions lack RU translation,
  ⚠ duplicate question across modules).

States: published (read-only + "Create new version"), validation failures blocking publish,
unsaved changes.
```

### W-A11 · Subscription Management
*Spec purpose:* Manage plans and subscribers.
```text
Design Subscription Management, 1440×900, admin shell (Billing; role Finance Admin).
Goal: manage plans and subscribers with the payment provider as the source of truth.

Layout:
- Tabs: Plans · Subscribers.
- Plans: table/cards (name, price per currency, interval, entitlements, status Active /
  Hidden / Archived, subscriber count) + "Create plan" with an entitlement checklist editor.
- Subscribers (C6): filters (status Active / Trial / Past due / Cancelled / Expired, plan,
  provider, renewal date); columns student, plan, status, started, renews/ends, provider
  (whichever are integrated), last transaction status, entitlements, actions (View,
  Cancel, Refund — permission-gated).
- Detail drawer: timeline of provider events (webhooks received, idempotency keys),
  invoices, manual actions with actor.
- Refund / cancel modal: amount, reason, confirmation, "Requires Finance Admin" note; result
  stays "Pending" until the provider confirms.

States: provider sync delay warning, webhook failure alert, permission denied.
```

### W-A12 · Admin Analytics
*Spec purpose:* Understand platform performance.
```text
Design Admin Analytics, 1440×900, admin shell (Analytics; role Analyst).
Goal: understand platform performance with clearly defined metrics.

Layout:
- Filters: date range, segment (locale, region, plan, school), compare to previous period.
- Anchor tabs: Users (DAU / WAU / MAU, new vs returning) · Retention (signup-week cohort
  heat table) · Learning (lesson completion funnel, practice accuracy by domain) · Mock
  tests (completions by scope, average estimate trend with sample size) · Revenue
  (authorized roles only: recurring revenue, conversions, refunds).
- Every chart: title, info icon with the metric definition ("Active user = at least one
  learning event in the period"), estimate labels, data freshness.
- Export (role-restricted, aggregated only, creates an audit event).
No competition metrics (feature removed from scope).

States: insufficient data, no revenue permission (section replaced by a lock message — not
zeros), loading.
```

### W-A13 · Admin Center
*Spec purpose:* Role-aware administration home.
```text
Design the Admin Center — the role-aware admin home, 1440×900, admin shell. Show the
Content Manager version and annotate variants for other roles.
Goal: every admin sees their own work queue first.

Layout:
- Greeting "Good morning, Dilnoza", role badge "Content Manager", environment badge
  "Production".
- Task shortcuts (only authorised ones): New question · Review queue · Translation queue ·
  Upload video · Build mock.
- "Waiting for me" review queue table: item, type, submitted by, waiting time, priority,
  Open.
- System alerts filtered to the role, each deep-linking to its queue.
- My recent actions; saved views (pinned filtered tables).
Variants: Support Agent → ticket queue first; Finance Admin → payment exceptions first;
Super Admin → everything + link to the Dashboard (W-A01).

States: empty queue ("Nothing waiting for you"), loading.
```

### W-A14 · User Roles & Accounts
*Spec purpose:* Manage staff/admin identities.
```text
Design User Roles & Accounts (staff management), 1440×900, admin shell (System › Staff;
role Super Admin), using C6.
Goal: manage staff identities and roles safely.

Layout:
- Tabs: Staff · Invitations.
- Staff table: name, email, role chips, status (Active / Suspended), two-step status, last
  sign-in, actions (Change role, Suspend, Remove).
- Invitations table: email, role, invited by, sent, expires in, status (Pending / Expired /
  Accepted), actions Resend / Revoke.
- "Invite staff" modal: email, role select with description and permission summary,
  expiry.
- Detail drawer: profile, roles, effective permissions summary, activity (link to Audit).
- Guards shown as disabled controls with explanations: you can't grant a role above your
  own; the last Super Admin can't be removed or demoted.

States: invitation expired, role change confirmation with required reason, permission denied.
```

### W-A15 · Role Permissions
*Spec purpose:* Configure granular access.
```text
Design the Role Permissions matrix, 1440×900, admin shell (System › Permissions).
Goal: configure granular access and preview its effect before saving.

Layout:
- Left: roles list — Super Admin, Content Manager, Translator/Reviewer, Teacher/School
  Manager, Support Agent, Finance Admin, Analyst — + "Create custom role".
- Main: matrix for the selected role, collapsible groups Students · Content · Exams ·
  Billing · Reports · Settings (no Competition group — removed from scope). Rows are
  resources (e.g. Content › Questions), columns are actions (View / Create / Edit / Review
  / Publish / Delete / Export) with checkbox states allowed / not allowed / inherited.
- Right: "Effective access preview" — pick a user or role to see what they can do; a diff of
  pending changes ("+ Publish questions, − Export students").
- Save needs confirmation + reason; it is audit-logged.
- Guard: Super Admin role locked; warning if a change would leave nobody able to manage
  roles.

States: unsaved changes bar, conflicting edit by another admin, permission denied.
```

### W-A16 · Audit Logs
*Spec purpose:* Review administrative/security actions.
```text
Design Audit Logs, 1440×900, admin shell (System › Audit logs), using C6 in compact density.
Goal: investigate who did what, when, and with what outcome.

Layout:
- Read-only banner: "Audit logs are append-only and can't be edited."
- Filters: date/time range, actor, action type (sign-in, role change, publish, refund,
  export, settings change, result adjustment), target type, outcome (Success / Failed /
  Denied), IP / country; search by actor or target ID.
- Table: timestamp with timezone, actor (name + role), action, target (linked), outcome
  chip, source (web / API), request ID (monospace).
- Detail drawer: safe before → after diff (secrets and sensitive personal data shown as
  "[redacted]"), context, related events.
- Export (restricted; the export itself is logged).

States: no events, long-running query, permission denied.
```

### W-A17 · Support Tickets
*Spec purpose:* Triage student support.
```text
Design the Support Tickets console, 1440×900, admin shell (Support; role Support Agent).
Goal: triage and resolve student issues within SLA.

Layout (three columns):
- Left (220px) views with counts: My open · Unassigned · Waiting on student · Escalated ·
  All.
- Middle (380px) ticket list: ID, subject, requester, category, priority chip, status, SLA
  timer ("Due in 3 h"; warning then error style with text as it nears/breaches), assignee.
- Right conversation: requester summary (safe fields only: plan, locale, account status),
  thread mixing public replies and internal notes (tinted background + "Internal" label),
  attachments (scanned, protected download), composer with Reply / Internal note toggle,
  saved replies, Assign, Priority, Escalate, Close.

States: SLA breached, attachment blocked, merged ticket, empty queue.
```

### W-A18 · Payment Details
*Spec purpose:* Inspect transactions and invoices.
```text
Design Payment Details, 1440×900, admin shell (Billing › Payments; role Finance Admin),
using C6.
Goal: inspect and reconcile payments and perform authorised refunds.

Layout:
- Filters: date range, status (Succeeded / Pending / Failed / Refunded / Partially refunded
  / Disputed), provider, currency, amount range, customer search.
- Summary row for the filtered range: gross, refunds, net.
- Table: date, transaction ID, provider reference, customer, plan, amount + currency,
  status, reconciliation (Matched / Mismatch), invoice, actions.
- Detail drawer: payment timeline (created → authorised → captured → refunded), provider
  status, invoice PDF, refund history, "Refund" → modal (full / partial, reason,
  confirmation, audit note).
- Card data: only brand + last 4 digits, ever.

States: reconciliation mismatch alert, refund pending provider confirmation, permission
denied.
```

### W-A19 · Notification Management
*Spec purpose:* Create targeted announcements.
```text
Design Notification Management, 1440×900, admin shell (Communication).
Goal: create, test and send targeted notifications responsibly.

Layout:
- Campaign list: name, channel (In-app / Email / Push), audience size, status (Draft /
  Scheduled / Sending / Sent / Cancelled), schedule, delivery stats (delivered, opened,
  clicked).
- Composer (full page): channel, category (Learning / Product / Billing / System — decides
  which consent applies), content tabs EN / RU / UZ with preview, deep-link picker, audience
  builder (rules: locale, plan, last active, exam date within N days, school) with live
  estimated count and "Only users who consented" indicator, schedule (now / date-time +
  timezone), sending rate limit.
- Preview panel: in-app, email and push.
- "Send test to me"; confirmation modal for large audiences ("You're about to notify
  12,480 students").

States: missing translation blocks sending, empty audience, sending progress, failed
deliveries.
```

### W-A20 · AI Tutor Configuration
*Spec purpose:* Configure AI tutor and safeguards. (AI-A03 is the same page; see Part G.)
```text
Design AI Tutor Configuration, 1440×900, admin shell (AI › Tutor; role Super Admin).
Goal: configure the tutor safely, version every change, and test before rollout.

Layout: section nav (left) + settings (center) + test console (right).
- General: enabled toggle; provider / model selection (names from server config; key shown
  only as "Configured ✓", never the value).
- Languages: EN / RU / UZ.
- Behavior: tutor modes (hint ladder, explain solution, alternative method, similar
  question), tone, maximum hint depth.
- Scope: allowed contexts — Practice ✓, Post-test review ✓, Timed mock ✗ (locked off, can't
  be enabled).
- Limits: daily quota per plan, rate limits, maximum response length.
- Safety: moderation, grounding required (answer only from approved content), behaviour when
  the approved solution is missing (decline + flag).
- Prompt versions: list (version, author, date, status) with diff view.
- Fallback: provider down → show approved explanations only.
- Test console: choose question ID + locale, type a student message, see the reply with
  grounding sources, latency and cost.
- Rollout bar: Save draft → Test → Roll out to X% → 100%; Roll back.

States: provider unhealthy, invalid config, unsaved changes.
```

### W-A21 · Desmos Settings
*Spec purpose:* Configure official calculator integration.
```text
Design Desmos Settings, 1440×900, admin shell (System › Integrations › Desmos).
Goal: configure the official Desmos Graphing Calculator API safely.

Layout:
- Status card: Connected / Error, last check time, API version in use, API key "Configured
  ✓" (never displayed).
- Configuration: API version select, allowed origins list (add / remove with validation),
  calculator options supported by the API.
- Availability toggles: Practice (Math) · Mock tests (only where the blueprint permits) ·
  AI Desmos Coach.
- "Test launch": opens an embedded calculator preview to verify it loads on this origin.
- Error log table: time, origin, error, browser, count.
- Links to the official API documentation and terms.

States: origin blocked, key missing, test failed.
```

### W-A22 · Platform Settings
*Spec purpose:* Manage global configuration.
```text
Design Platform Settings, 1440×900, admin shell (System › Platform settings; role Super
Admin).
Goal: manage global configuration with validation, versioning and audit.

Layout: tabs General · Locales · Curriculum · Plans · Integrations · Security ·
Notifications (no Competition tab — removed from scope).
Show:
- General: platform name, support email, default interface language, default content
  language, timezone, maintenance banner text.
- Locales: EN / RU / UZ enabled toggles, fallback order, date and number format previews.
- Security: password policy, session lifetime, two-step verification required for staff,
  sign-in rate limits.
Every tab: unsaved-changes bar with Save (impactful changes require a reason), change
history (version, actor, diff, restore).

States: validation errors, high-impact confirmation ("This affects all students"),
permission denied.
```

### W-A23 · System & Maintenance
*Spec purpose:* Monitor services and maintenance.
```text
Design System & Maintenance, 1440×900, admin shell (System › Health).
Goal: monitor services and schedule maintenance; health views are read-only.

Layout:
- Service health grid: Web app · API · Database · Payments · Desmos · AI provider · Email ·
  Video delivery — each card with status (Operational / Degraded / Down, icon + text),
  latency, error rate, last check, 30-day uptime bar.
- Backups: last backup time, status, retention. "Restore" is only a link to a separate,
  elevated workflow — not a button here.
- Incidents: open / resolved, severity, start, duration, postmortem link.
- Maintenance schedule: upcoming windows with a preview of the student-facing banner;
  "Schedule maintenance" requires elevated permission + confirmation.

States: degraded service alert, stale data, permission-limited view (no schedule button).
```

### W-A24 · Integrations
*Spec purpose:* Manage external services.
```text
Design Integrations, 1440×900, admin shell (System › Integrations).
Goal: manage external services and webhook health.

Layout:
- Provider cards grouped: Calculator (Desmos) · Payments · Email · Sign-in (SSO) · Video ·
  Analytics. Card: name, status (Connected / Needs attention / Not connected), last sync,
  environment, actions Configure / Test / Reconnect.
- Webhooks tab: endpoints, event types, signature verification status, last delivery,
  failure rate, recent deliveries (status code, latency, retries) with "Redeliver".
- Configure drawer: OAuth connect or server-side secret fields (masked "Configured ✓",
  Rotate), test result.
- Change history (audited).

States: expired token → Reconnect, signature verification failing, test failed.
```

---

## Part F — AI mock tests & practice, student (16 pages)

Rule for every prompt in this part: *in timed mocks the server blocks AI, hints, explanations and answer keys. AI appears only in practice and after a test. AI output always shows its evidence and is labelled when it is a hypothesis.*

### AI-01 · Mock Test Lobby
```text
Design the Mock Test Lobby, 1440×900, student shell (Practice › Mock tests). It is the
detailed version of W-S23's selection step — same components.
Goal: configure a mock precisely. Continuing opens instructions; it never starts the timer.

Layout:
- Step 1 — Scope (C1 mock variant): Full SAT (Math + Reading & Writing) · Math only ·
  Reading & Writing only. Single-subject cards say "Subject-specific SAT1600 simulation —
  not a full SAT".
- Step 2 — Format: Full-length mock / Section test (options filtered by scope).
- Step 3 — Blueprint & language: published blueprint (e.g. "Digital SAT style · v2026.2")
  and content language (EN / RU / UZ).
- Sticky summary (right): scope chip, duration, question count, modules, break rules,
  permitted tools (Desmos only for Math), attempts remaining, device readiness (screen
  ≥1024px ✓, connection ✓, supported browser ✓).
- Primary "Continue to instructions"; secondary Back.

States: unfinished attempt (Resume vs Start new with confirmation), not entitled, device
check failed (with how to fix), offline.
Responsive: steps stack; summary becomes a sticky bottom sheet at 390.
```

### AI-02 · Exam Instructions & Check
```text
Design Exam Instructions & Check, 1440×900, focus mode (logo + Exit only).
Goal: the student understands the rules and explicitly agrees before the server creates the
attempt.

Layout (centered 880px, sticky footer):
- Header: scope chip + "SAT1600 Mock 4 · Full SAT".
- Module structure diagram from the blueprint, e.g. R&W Module 1 (27 Q · 32 min) → R&W
  Module 2 (27 Q · 32 min) → Break (10 min) → Math Module 1 (22 Q · 35 min) → Math
  Module 2 (22 Q · 35 min).
- Rule cards: Timer (server-controlled; keeps running if you close the tab) · Navigation
  (move freely inside a module; no return to a submitted module) · Break · Autosave &
  recovery · Calculator (Desmos in Math) · Disabled during the test (hints, AI tutor,
  explanations — available after results).
- Device & network check: live results with icon + text (Connection stable ✓, Screen width
  ✓, Clock in sync ✓) + "Run checks again".
- Checkbox "I understand these rules".
- Footer: Back · "Start test" (disabled until the box is checked; then "Creating your
  attempt…" and the workspace opens).

States: check failed (with fixes), attempt creation error, attempt already open on another
device.
```

### AI-03 · Timed Exam Workspace — PlaynTest-inspired
```text
Design the timed exam workspace (PlaynTest-inspired split screen, original SAT1600 design,
green/white identity), 1440×900, focus mode. This is the canonical version of C2 "timed
mock" mode; W-S24 must match it.
Goal: distraction-free testing with question and tools side by side, never overlapping.

Layout:
- Top bar (fixed 56px): "Math · Module 2", server-synced timer with Hide toggle and a
  5-minute warning (warning color + text), tools (Desmos, Reference), Exit (confirmation).
- Left pane (question, min 560px): subject/section label, "Question 14", Mark for review,
  stem / passage / diagram, answer options with eliminator, grid-in field.
- Draggable divider: visible grip, arrow-key resizing, double-click resets to 55/45.
- Right pane (tools, resizable, collapses to a 48px rail): official Desmos graphing
  calculator for Math when permitted; R&W shows the collapsed rail.
- Bottom bar (fixed 64px): Back · navigator "14 of 22 ▴" (C3) · Next; on the last question
  "Review" leads to AI-04.

Deliver three frames: (1) Math with Desmos open at 55/45, (2) R&W with tools collapsed,
(3) 1024px tablet with Question / Tools tabs.
Make visible: no AI, hints or feedback; only the content region scrolls; on narrow screens
focus stays inside an open tool drawer and returns to its trigger on close.
```

### AI-04 · Review & Submit
```text
Design the module Review & Submit page, 1440×900, focus mode (top bar and timer still
running).
Goal: see what's unanswered or marked, go back to it, then submit exactly once.

Layout:
- Header: "Check your work · Math · Module 2" + timer.
- Counts with icon + text: Answered 19 · Unanswered 2 · Marked for review 3.
- Question grid: 22 numbered tiles (answered = filled, unanswered = dashed outline, marked
  = flag); clicking a tile opens that question when the blueprint allows return.
- List view toggle: Q#, status, "Go to question".
- Footer: "Back to questions" · "Submit module" (primary).
- Confirmation modal: "You have 2 unanswered and 3 marked questions. After submitting you
  can't return to this module." Buttons: Review unanswered · Submit module. After click the
  button locks with "Submitting…"; extra clicks do nothing.

States: time expired (auto-submitted notice), submission failed (retry; answers are safe),
last module ("Finish test" instead of "Submit module").
```

### AI-05 · Mock Results
```text
Design Mock Results, 1440×900, student shell. Same page as W-S25 — one design; this prompt
adds the honesty order and methodology detail.
Goal: completion → raw performance → unofficial estimate, in that order.

Layout:
- Completion banner: "Test complete · Full SAT · SAT1600 Mock 4".
- Raw performance first: correct / total per module (R&W M1 21/27, M2 17/27; Math M1 18/22,
  M2 15/22).
- Estimate card (C4): "Unofficial SAT1600 estimate 1310 (1270–1350)", "Scoring model v3 ·
  blueprint v2026.2 · How we estimate" (opens a methodology modal), "Not a College Board
  score".
- Section and domain breakdown with question counts; pacing per module (time used vs
  available, 5 slowest questions).
- Next steps: Review questions (AI-07) · AI exam analysis (AI-06) · Similar questions
  (AI-13) · Update my plan (AI-14).

States: results computing, single-subject result (only that section, labelled "Math-only
section simulation").
```

### AI-06 · AI Exam Analysis
```text
Design AI Exam Analysis, 1440×900, student shell.
Goal: a short, evidence-based debrief that keeps facts and AI hypotheses visibly separate.

Layout:
- Header: "Analysis of SAT1600 Mock 4", generated time, note "AI-generated — check the
  evidence".
- Two visibly different card styles:
  · "What happened" (facts) — solid cards with data: "Missed 5 of 7 Advanced Math
    questions", "Used 41% of Module 2 time on the last 6 questions", "4 unanswered".
  · "Possible reasons" (AI hypotheses) — dashed-border cards labelled "Hypothesis", careful
    wording ("Possibly misreading 'NOT' in questions 8 and 15"), linked evidence questions,
    and "Doesn't fit? Tell us".
- Priority skills (top 3) with plain-language reasons (no promised point gains) and CTAs
  Practice · Watch lesson · Add to plan.
- Wrong / unanswered questions table → AI-07; pacing summary → AI-11.

States: generating (progress), AI unavailable (factual breakdown only), not enough data.
```

### AI-07 · Question Review + AI Tutor
```text
Design Question Review with AI Tutor (after a test), 1440×900, student shell. Use the same
split pattern as the exam for familiarity.
Goal: understand each question, verified solution first, AI as support.

Layout:
- Top: pager "Mock 4 · Math M2 · Q14 of 22", filter (Incorrect / Unanswered / Marked / All),
  version tag "M-ADV-00188 v3".
- Left: original question exactly as delivered (that version); student's answer vs verified
  answer (icon + text); approved step-by-step solution; alternative method (collapsible);
  progressive hints; "Try again first" mode hiding the answer.
- Right tabs: AI Tutor (chat grounded in the approved solution, suggestion chips, source
  chips) · Desmos (Math).
- "Report an issue" (wrong key, typo, translation) → short form.

States: solution missing or inconsistent → "Solution unavailable — we've flagged this
question" and AI explanation disabled for it; tutor quota reached; offline.
```

### AI-08 · AI Practice Setup
```text
Design AI Practice Setup, 1440×900, student shell (Practice › AI Practice).
Goal: build a personalised practice session — clearly labelled practice, not a mock.

Layout (one page with live summary):
- Badge: "AI Practice — not a mock exam".
- Subject: C1 practice variant (Math / Reading & Writing / Both). Both → subject balance
  slider (e.g. 50 / 50); every question later shows its subject label.
- Focus: "Recommended for me" (weak skills preselected, each with its reason) or a manual
  skill tree with checkboxes.
- Difficulty: Adaptive (recommended) / Easy / Medium / Hard.
- Length: 10 / 20 / 30 questions or 15 / 30 / 45 minutes.
- Content language.
- Coaching intensity: Light (hints on request) · Standard (hint ladder) · Guided (tutor
  checks in after each mistake) — one-line description each.
- Summary card + "Start practice".

States: not enough questions for the selection, AI unavailable (start without coaching),
AI features not in plan.
```

### AI-09 · AI Practice Session
```text
Design the AI Practice Session, 1440×900, focus mode with light chrome, using C2 in
"AI practice" mode.
Goal: practise with on-demand coaching; results saved separately from mocks.

Layout:
- Top bar: "AI Practice · Math · Algebra" badge, "6 / 20", optional timer (hideable), Pause,
  End session.
- Left: question with Mark / Bookmark, choices, "Check answer".
- Right tabs: AI Tutor · Desmos (Math) · Notes. The tutor offers a hint ladder first
  ("Hint 1: What is the question asking?") before a full explanation; the explanation needs
  an explicit click.
- After checking: result (icon + text), short explanation, "Ask why", "Next question".
- Session summary: accuracy, skills practised, time, mistakes added to review, "Add to
  plan".

States: paused overlay, tutor thinking, tutor unavailable (approved explanations still
shown), session resumed.
Responsive: below 1024 tabs Question / Tutor / Desmos.
```

### AI-10 · Mistake Intelligence
```text
Design Mistake Intelligence, 1440×900, student shell (the "Intelligence" tab of Mistake
Review, W-S20).
Goal: see patterns in mistakes with evidence, and correct the AI when it's wrong.

Layout:
- Filters: skill, mistake category, date range, test / source.
- Category overview: bars for candidate categories — Concept gap · Calculation slip ·
  Misread prompt · Strategy · Reasoning · Time pressure · Uncertain guess — with counts and
  an "AI-suggested" label.
- Evidence list: each card shows question snippet, your answer, correct answer, AI's
  candidate category with a one-line reason, and "Is this right?" (Confirm / Change
  category / Not sure). Changed items get a "Corrected by you" tag.
- Skill × category heat table to spot clusters.
- Suggested remediation per top category (e.g. "Misread prompt → practise NOT / EXCEPT
  questions + Read-twice strategy lesson").

States: too few mistakes yet, classification pending, filtered empty.
```

### AI-11 · Time Management Analysis
```text
Design Time Management Analysis, 1440×900, student shell (Analytics › Time).
Goal: show how time was actually spent and what to change — based only on recorded events.

Layout:
- Selectors: attempt (Mock 4) + module.
- Per-question timeline: bars in question order (seconds per question), result shown by
  icon / pattern (correct / incorrect / unanswered), median line, revisits marked.
- Time by skill / topic table: average time, accuracy, count.
- Pace chart: cumulative time vs even-pace line per module, showing where the student fell
  behind.
- Accuracy vs time scatter (one dot per question).
- Recommendations tied to evidence, e.g. "6 questions took over 2 minutes and 4 were wrong
  → practise flagging and returning later".

States: single attempt (comparison disabled), not enough data.
Avoid: words about feelings or confidence ("nervous", "panicked", "unsure").
```

### AI-12 · Desmos AI Coach
```text
Design the Desmos AI Coach (practice only), 1440×900, focus mode.
Goal: learn to solve SAT Math with Desmos, step by step.

Layout (three regions):
- Left (35%): the Math question + "Desmos strategy" label.
- Center (40%): the official Desmos graphing calculator (live).
- Right (25%): coach steps — "1. Type y = 2x² − 3x − 5", "2. Find the x-intercepts",
  "3. Which choice matches?" — each with "Insert expression" (adds it to Desmos through the
  API) and "Explain". The coach only describes calculator state it can read through the API;
  if it can't, it asks the student to check ("Where does the graph cross the x-axis?").
- Toggle: "Show me" / "Let me try".

States: Desmos failed to load (algebraic method instead), Desmos expression error, coach
unavailable.
Responsive: below 1280 the coach docks under the question; below 1024 use tabs Question /
Calculator / Coach. Never overlay the question or answer options.
```

### AI-13 · Similar Question Set
```text
Design Similar Question Set, 1440×900, student shell.
Goal: practise more questions like a missed one, from validated sources only.

Layout:
- Header: "More like Question 14 · Advanced Math · Nonlinear equations · Hard" with the
  original question in a collapsed preview.
- Set options: count (5 / 10), difficulty (same / one step easier / mixed), subject locked to
  the original's subject.
- Question cards: ID, skill tags, difficulty, source badge "Verified question bank".
  AI-drafted items are not shown to students until they pass independent review (if the
  platform allows an unscored preview, label it "Draft — not reviewed").
- "Start set" primary; "Add to plan".

States: few verified matches ("Only 3 verified matches — include mixed difficulty?"),
loading.
```

### AI-14 · Personalized Study Plan
```text
Design the Personalized Study Plan, 1440×900, student shell (Planner › AI plan; shares
components with W-S22).
Goal: turn verified weak-skill evidence into a weekly plan the learner controls.

Layout:
- Header: "Your plan to 13 March", plan version, "Replan".
- Evidence summary: 3 priority skills with evidence links ("Advanced Math: 38% on 26
  questions across Mocks 3–4").
- Week-by-week timeline: tasks (type, skill, effort "25 min", due date), completion
  checkboxes, weekly load vs available time.
- Each task: "Why this?" popover (evidence), Swap, Move, Remove.
- Replan dialog: diff of changes (+2 tasks, −1 task, 3 moved) → Accept / Keep current plan.
- Learner controls: lock tasks, rest days, maximum minutes per day.

States: no evidence yet (prompt to take the diagnostic), behind schedule (catch-up options,
no guilt), replan pending.
```

### AI-15 · Multi-Test Progress
```text
Design Multi-Test Progress, 1440×900, student shell (Analytics › Mock progress).
Goal: compare mock attempts only when the comparison is valid.

Layout:
- Attempt selector: list of mocks with scope, date, blueprint version and scoring version;
  select up to 5.
- Comparison chart: estimates with ranges; non-comparable attempts drawn separately with a
  break in the line and a caveat badge ("Scoring v2 vs v3 — not directly comparable").
- Side-by-side table: section estimates, raw accuracy, domain accuracy, pacing.
- Caveats panel explaining form / version differences in plain language.
- Scope guard: Math-only results are compared only with the Math sections of other
  attempts (labelled as such).

States: only one attempt, non-comparable selection warning.
```

### AI-16 · AI Learning History
```text
Design AI Learning History, 1440×900, student shell (Profile › AI history).
Goal: find past tutor conversations and explanations; control what is kept.

Layout:
- Search + filters: type (Tutor chat / Explanation / Reported issue / Remediation session),
  subject, date.
- Timeline list: auto title ("M-ALG-00421 · Why is B wrong?"), date, subject chip, linked
  question or lesson, report status (Open / Fixed).
- Detail pane: full transcript with grounding sources, "Continue this conversation"
  (practice only), Delete.
- Privacy panel: retention setting (e.g. 90 days / 1 year / until I delete), "Delete all
  history" with confirmation, plain explanation of how the data is used.

States: empty history, deleted item with Undo, retention-expired notice.
```

---

## Part G — AI administration (8 capabilities)

### AI-A01 · Exam Blueprint Builder
```text
Design the Exam Blueprint Builder, 1440×900, admin shell (Exams › Blueprints). Blueprints
define the rules that mock forms (W-A09, AI-A02) must follow.
Goal: configure, version, validate, approve and publish exam structures.

Layout:
- Left: blueprint list — name, scope (Full SAT / Math-only / R&W-only / section), version,
  status (Draft / In review / Approved / Published / Retired).
- Main editor: ordered vertical timeline of sections and modules (drag or Move up/down).
  Each module card: subject, question count, duration, break after (length), calculator
  policy (Desmos allowed / not), navigation policy (free within module / no return),
  adaptive routing to module 2 (thresholds), link to the scoring map.
- Validation panel: scope consistency (no Math modules in an R&W-only blueprint), total
  time, counts, and a required reviewer tick "Checked against current official Digital SAT
  rules (date)".
- Workflow bar: Save version · Submit for approval · Approve (a different reviewer) ·
  Publish (locks it).

States: validation failures, published = locked (Clone to edit), diff between versions.
```

### AI-A02 · Mock Test Assembly
```text
Design Mock Test Assembly, 1440×900, admin shell (Exams › Assembly).
Goal: assemble balanced forms from approved question versions against a blueprint.

Layout:
- Choose blueprint → its structure appears as module slots.
- "Auto-assemble" with constraints (domain distribution, difficulty curve, exclude recently
  used items, required locales) + manual swap per slot.
- Coverage dashboard: target vs actual per domain and difficulty, duplicates across forms,
  translation completeness (EN / RU / UZ), answer key verified ✓, solution present ✓.
- Slot table: position, question ID + version, domain, difficulty, locale coverage, flags.
- "Approve form" → publish to the student catalog.

States: not enough eligible questions, duplicates found, missing translations (blocking).
```

### AI-A03 · AI Tutor Configuration (AI admin)
```text
Design the AI Tutor "Modes, routing & safety" settings, 1440×900, admin shell. Build it as a
section of the AI Tutor Configuration page (W-A20) — one page, not two.
Goal: control what the tutor may do, for whom, and what happens when it fails.

Layout:
- Permitted tutor modes matrix: rows = modes (Hint ladder, Full explanation, Alternative
  method, Similar question, Desmos coach, Exam analysis), columns = contexts (Practice,
  Post-test review, Timed mock — Timed mock column locked "Blocked by policy").
- Languages: EN / RU / UZ per mode, with a fallback language.
- Hint depth: maximum hints before the full solution.
- Model routing table: task → model tier (names from server config), timeout, retry,
  fallback.
- Quotas by plan: messages per day, analyses per month.
- Safety rules: grounding required, refusal on missing / inconsistent solutions, moderation
  level, PII redaction in logs.
- Versioning: every change saved as a version with diff; test before rollout.

States: invalid routing (no fallback set), unsaved changes, provider down.
```

### AI-A04 · AI Output QA Queue
```text
Design the AI Output QA Queue, 1440×900, admin shell (AI › QA queue; reviewers).
Goal: catch and fix incorrect AI output quickly and record every decision.

Layout:
- Filters: issue type (Incorrect math / Unsupported claim / Translation issue / User report /
  Model regression), source (automatic check / student report / sample audit), locale,
  severity, status.
- Queue list (left): item, type, severity, report count, age.
- Review pane: original context (question + approved solution), the AI output with the
  problem spans highlighted, automatic check results, the student's report text. Decisions:
  Confirm issue (choose category) · Dismiss · Fix content (opens the Question Editor) ·
  Escalate as model regression. Reviewer note required; decision history shown.
- Regressions tab: failure rates by prompt / model version.

States: empty queue, conflicting reviewer decisions.
```

### AI-A05 · Mistake Taxonomy & Skill Map
```text
Design Mistake Taxonomy & Skill Map, 1440×900, admin shell (AI › Taxonomy).
Goal: manage the versioned IDs that AI analysis, plans and remediation depend on.

Layout (tabs):
- Skill map: tree Subject › Domain › Skill with stable IDs (e.g. MATH.ALG.LIN2V), version,
  status, linked lessons / questions counts, remediation mapping (lessons, practice sets).
- Mistake categories: Concept gap, Calculation slip, Misread prompt, Strategy, Reasoning,
  Time pressure, Uncertain guess — each with definition, evidence rules (which signals
  qualify), examples, names in EN / RU / UZ, remediation mapping.
- Versioning: draft changes, diff vs published, publish new version; retiring an ID requires
  mapping it to a replacement.

States: ID conflict, unmapped skills warning.
```

### AI-A06 · Similar-Question Review
```text
Design Similar-Question Review, 1440×900, admin shell (AI › Similar questions).
Goal: no generated or suggested item reaches students without independent verification.

Layout:
- Queue: candidate items with source question, similarity score, estimated difficulty,
  status.
- Review workspace: source question and candidate side by side; independent solver panel
  (the reviewer solves blind before the key is revealed); key match check; solution editor;
  near-duplicate warning; difficulty rating; translation status (EN / RU / UZ each needs
  review).
- Decision: Approve to bank (creates a new versioned question) · Request changes · Reject
  (reason required).

States: solver answer ≠ generated key (blocking), near-duplicate, missing translation.
```

### AI-A07 · AI Usage & Cost Dashboard
```text
Design the AI Usage & Cost Dashboard, 1440×900, admin shell (AI › Usage; Super Admin /
Finance / Analyst).
Goal: monitor AI volume, latency, failures and cost from actual provider records.

Layout:
- Filters: date range, provider / model, feature (Tutor chat, Hints, Exam analysis,
  Mistake classification, Desmos coach, Similar questions), locale, plan.
- KPI tiles: requests, p50 / p95 latency, failure rate, total cost (labelled with source and
  freshness: "Provider billing · final after 24 h"), cost per active learner, quota hits.
- Charts: requests and cost over time stacked by feature; latency distribution; failures by
  type; top cost drivers table.
- Quotas: limits per plan vs usage; count of learners hitting limits (aggregated).
- Budget alerts.

States: provider billing delay, no data.
```

### AI-A08 · Exam Integrity & Audit
```text
Design Exam Integrity & Audit, 1440×900, admin shell (Exams › Integrity; restricted access).
Goal: review objective exam events fairly; no automated penalties.

Layout:
- Banner: "Restricted area — every view is logged".
- Case list: attempt ID, student (pseudonymised by default; "Reveal" requires a reason),
  test, objective flags (concurrent sessions, timer desync, unusual reconnect pattern),
  status (Open / Under review / Resolved / Appealed).
- Case detail: timeline of objective events with timestamps, attempt data, reviewer notes,
  decision form (No action / Warning / Invalidate result) with required reason; a
  consequential decision needs a second reviewer; preview of the student notification;
  appeal thread.
- Full audit trail of views and decisions.

Avoid: "cheating scores", AI-only verdicts, any inference about emotions or intent.
```

---

## Part H — Optional: screens the flows need but the spec doesn't define

These go beyond the spec's 84 screens. Use them if the gaps from Part A apply.

### X-01 · Verify Email
```text
Design "Verify your email" (after registration), 1440×900, onboarding frame. Envelope
illustration with the penguin, the address used, "Open your email app", 6-digit code input
as an alternative to the link, "Resend" with cooldown, "Change email". States: verifying,
verified (auto-continue to Target Score), wrong / expired code, too many attempts.
```

### X-02 · Checkout & Payment Result
```text
Design the checkout hand-off and result pages for upgrading a plan, 1440×900. Step 1: order
summary (plan, interval, price from configuration, taxes, renewal terms, what's included,
cancellation policy link) + provider choice + "Continue to secure payment" (provider-hosted
page; SAT1600 never collects card numbers). Step 2: result pages — Success (entitlements now
active, receipt link, "Start learning"), Pending ("We're confirming your payment with the
provider"), Failed (reason if known, try again, choose another method).
```

### X-03 · Section Break
```text
Design the exam section-break screen, 1440×900, focus mode: "Break — Math starts in 09:42",
a calm illustration (no mascot clutter), what's next (Math · 2 modules · 44 questions ·
Desmos available), "Resume testing" (only if the blueprint allows early return), reminder
that the timer is server-controlled. States: break ending (auto-start countdown), connection
lost during break.
```

### X-04 · System Pages
```text
Design SAT1600 system pages, 1440×900, all with the penguin and one clear action: 404 ("This
page wandered off" → Home), 500 / unexpected error (Retry, Status page link), Session expired
(Sign in again; preserves the intended destination), Maintenance (planned window, what still
works offline, expected return time), No permission (what's needed and who to ask). Each in
EN and RU.
```

---

## Part I — Suggested build order

1. **Foundation:** Global Context (Part B) → C5 State Kit → C1 Subject Scope Selector → C4 Score Estimate Card → C7 Onboarding frame → C6 Admin table.
2. **Shells:** W-S12 Student Dashboard (fixes the student shell) and W-A13 Admin Center (fixes the admin shell).
3. **Exam engine** (hardest part, and everything else reuses it): C2 + C3 → AI-03 → W-S24 → AI-04 → X-03 → W-S10.
4. **Onboarding:** W-S01 → W-S02 → W-S03 → X-01 → W-S04 → W-S05 → W-S06 → W-S07 → W-S08 → W-S09 → W-S11.
5. **Learning:** W-S13 → W-S14 → W-S15 → W-S16 → W-S17 → W-S26 → W-S27.
6. **Practice & review:** W-S18 → W-S19 → W-S20 → AI-10 → W-S21 → AI-08 → AI-09 → AI-12 → AI-13.
7. **Mock flow:** W-S23 / AI-01 → AI-02 → (exam) → W-S25 / AI-05 → AI-06 → AI-07.
8. **Progress & planning:** W-S22 → AI-14 → W-S28 → AI-11 → AI-15.
9. **Account:** W-S38 → W-S43 → W-S39 → W-S40 → X-02 → W-S41 → W-S42 → W-S44 → W-S45 → W-S46 → AI-16 → X-04.
10. **Admin, content:** W-A03 → W-A04 → W-A05 → W-A06 → W-A07 → W-A08.
11. **Admin, exams:** AI-A01 → W-A09 → AI-A02 → AI-A08.
12. **Admin, operations:** W-A01 → W-A02 → W-A17 → W-A11 → W-A18 → W-A19 → W-A12.
13. **Admin, system & AI:** W-A14 → W-A15 → W-A16 → W-A22 → W-A23 → W-A24 → W-A21 → W-A20 + AI-A03 → AI-A04 → AI-A05 → AI-A06 → AI-A07.

Tip: design one screen per prompt. After the first few screens, add "Match the style of the screens already created" to each prompt so the tool stays consistent.
