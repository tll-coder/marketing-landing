# The Learning Lab — Website Redesign Specification

## PART 3: THE REIMAGINED WEBSITE

---

# PHASE 1: SITE ARCHITECTURE

## Design Philosophy

The new site follows the "elite education" playbook distilled from Harvard, Cate, UPenn, and Minerva — but adapted for a local premium service that needs to convert parents, not impress academics.

**Core principle:** The website should feel like walking into a beautifully designed office and having a warm, confident conversation with someone who clearly knows what they're doing. Not a brochure. Not a startup. A practice.

**Navigation mental model for parents:**
```
"What is this?" → "What do they offer?" → "Who are these people?" → "How do I start?"
     HOME            PROGRAMS              OUR STORY            GET STARTED
```

## Site Map (4 pages + persistent nav CTA)

```
thelearninglab.space/
├── / ........................... HOME (does 80% of the selling)
├── /programs ................... PROGRAMS (all offerings, organized by student need)
├── /our-story .................. OUR STORY (founders, team, philosophy, "why")
└── /get-started ................ GET STARTED (what to expect, FAQ, book consultation)
```

## Navigation Bar

```
┌─────────────────────────────────────────────────────────────────────┐
│  [TLL Logo]     Programs    Our Story    Events    中文    [Schedule a Free Consultation]  │
└─────────────────────────────────────────────────────────────────────┘
```

- **Logo:** Left-aligned. The Learning Lab wordmark.
- **Nav links:** Programs | Our Story | Events (links to Eventbrite or a simple list, not a full page) | 中文
- **CTA button:** "Schedule a Free Consultation" — always visible, deep navy with gold accent. This is the persistent conversion action on every page.
- **No hamburger on desktop.** Four items fit comfortably.
- **Mobile:** Hamburger with full-screen overlay (like Cate). CTA button persists as a sticky bottom bar.

## Why This Architecture

1. **4 pages, not 12.** Parents comparing 3-5 services don't have time to explore deep sites. Every page earns its existence.

2. **No "Counseling vs. STEM Coaching" split in the nav.** The current site's biggest structural problem is bifurcating the business. Parents don't arrive knowing "I need STEM coaching" vs. "I need college counseling." They arrive thinking "I need help with my kid." The Programs page lets them self-sort AFTER understanding the full picture.

3. **"Get Started" replaces "Contact."** "Contact" is passive and generic. "Get Started" implies forward motion and matches the consultation-first sales model. It also pre-educates parents on what to expect, reducing Daniel's phone-time explaining the process.

4. **Events stays lightweight.** Events are a lead-gen tool, not a content destination. A simple link to an events platform (or a minimal listing) keeps the nav clean without losing the functionality.

5. **No separate "Services" page buried under /about.** Programs is a top-level nav item — the second thing a parent clicks after landing on the homepage.

6. **Addresses the "Daniel bottleneck."** Our Story introduces the TEAM and the SYSTEM (the Sprout/Searcher/Separator methodology), not just Daniel. This positions the business as a practice with a method, not a one-man consultancy.

---

# PHASE 2: PAGE-BY-PAGE DESIGN SPECIFICATION

---

## NEW DESIGN SYSTEM

### Color Palette (Premium Education)

| Role | Color | Hex | Rationale |
|---|---|---|---|
| **Primary** | Midnight Navy | `#0F2B4C` | Deep, authoritative blue. Aligns with the elite education color language (Harvard's indigo, UPenn's Penn Blue, Cate's institutional blue). Signals trust, intellect, seriousness. |
| **Accent** | Warm Gold | `#C4943D` | Warm metallic gold. Differentiates from the sea of blues. Evokes achievement, aspiration, California warmth. Used sparingly — buttons, accent lines, hover states. |
| **Dark Background** | Deep Charcoal | `#141414` | Near-black for hero sections and dramatic contrast blocks. Like Harvard's #0E0E0E. |
| **Light Background** | Warm White | `#F8F7F5` | Not pure white. A warm, paper-like off-white (similar to Minerva's beige). Feels premium, not clinical. |
| **Section Alternate** | Soft Ivory | `#F0EDE8` | For alternating content sections. Adds rhythm without introducing a new color. |
| **Body Text** | Ink | `#1A1A1A` | Near-black. Maximum readability. |
| **Secondary Text** | Slate | `#5A6370` | For meta text, captions, labels. |
| **Divider/Border** | Mist | `#D8D4CE` | Subtle warm gray for structural lines. |

**No green.** No purple. No multi-color palette. One brand color (navy) + one accent (gold) + neutrals. This is the elite site discipline.

### Typography (2 families only)

| Role | Font | Weight | Rationale |
|---|---|---|---|
| **Headings** | **Playfair Display** (serif) | 400 (regular) | A premium editorial serif available via Google Fonts. Similar in spirit to Chronicle Display (Minerva) and EB Garamond (UPenn) — transitional, elegant, with beautiful contrast. Never bold for headings. |
| **Body/UI** | **Inter** (sans-serif) | 400 (regular), 500 (medium), 600 (semi-bold) | Clean, modern, highly readable. Similar role to GT America (Harvard) or Neue Haas Grotesk (Minerva). The default Framer font — zero additional loading cost. |

**Heading Scale:**

| Element | Size (desktop) | Size (mobile) | Weight | Line-height | Letter-spacing |
|---|---|---|---|---|---|
| H1 (hero) | 72px | 40px | 400 | 1.05 | -1px |
| H2 (section) | 48px | 32px | 400 | 1.15 | -0.5px |
| H3 (subsection) | 32px | 24px | 400 | 1.2 | -0.25px |
| H4 (card title) | 24px | 20px | 400 | 1.3 | 0 |
| Body Large | 20px | 18px | 400 | 1.6 | 0 |
| Body | 17px | 16px | 400 | 1.65 | 0 |
| Label/Meta | 13px | 12px | 600 | 1.4 | 1.5px (uppercase) |

### Buttons

**Primary CTA:**
```
Background: #C4943D (warm gold)
Text: #FFFFFF
Font: Inter Semi-Bold, 14px, uppercase, letter-spacing 1.2px
Padding: 16px 32px
Border-radius: 0 (square corners — like Cate, signals formality)
Hover: background darkens to #A87D30
```

**Secondary CTA:**
```
Background: transparent
Text: #0F2B4C
Border: 1.5px solid #0F2B4C
Font: Inter Semi-Bold, 14px, uppercase, letter-spacing 1.2px
Padding: 16px 32px
Border-radius: 0
Hover: background fills to #0F2B4C, text turns white
```

**Text Link CTA (editorial style, like Harvard):**
```
Text: #0F2B4C
Font: Inter Medium, 16px
Animated underline on hover (grows from left, 2px solid #C4943D)
Right arrow icon (→) with subtle translate-x on hover
```

### Spacing

| Token | Value | Usage |
|---|---|---|
| Section padding | 100px (desktop) / 64px (mobile) | Between major content sections |
| Content max-width | 1200px | Main container |
| Prose max-width | 680px | Body text columns (for optimal readability) |
| Card gap | 32px | Between cards in a grid |
| Grid margin | 48px (desktop) / 24px (mobile) | Page edge padding |

### Photography Treatment
- All photos get a subtle **warm tone correction** (slight warmth boost) for consistency
- Hero photos: full-bleed with **dark overlay** (linear-gradient: rgba(20,20,20,0.55) to rgba(20,20,20,0.3))
- Section photos: either full-bleed or constrained to 50% width in a text+image split
- All photos: **no border-radius** (square crops — elite, not startup)
- Hover on photo cards: subtle scale to 1.03 with 0.4s ease

### Accent Details
- **Gold accent bar:** 40px wide, 3px tall, #C4943D — used below section headings (like UPenn's signature motif)
- **Section transitions:** Alternate between warm-white (#F8F7F5) and deep-charcoal (#141414) backgrounds for rhythm (like Harvard's dark/light alternation)

---

## PAGE 1: HOME (/)

The homepage does 80% of the selling. It tells a complete story in one scroll: emotional hook → credibility → what we do → how it works → proof → CTA.

### Section 1: HERO
**Background:** Motion Video (C0057.MP4 or C0041.MP4) playing on loop, muted, with dark overlay (55% opacity over #141414). Fallback: full-bleed photo.
**Layout:** Full viewport height (100vh). Content vertically centered, left-aligned within a 680px max-width container.

**Content:**
```
[LABEL — Inter Semi-Bold, 13px, uppercase, gold, letter-spacing 2px]
THE TRI-VALLEY'S PREMIER STUDENT MENTORSHIP PRACTICE

[H1 — Playfair Display, 72px, white, line-height 1.05]
The mentors your
student will actually
listen to.

[BODY — Inter Regular, 20px, rgba(255,255,255,0.8), max-width 520px]
We guide ambitious students through STEM, college admissions,
and the high school years — with the kind of relationship
that earns their trust and transforms their trajectory.

[PRIMARY CTA]                    [SECONDARY CTA]
Schedule a Free Consultation     Learn How It Works ↓
(gold button)                    (white outline button)
```

**Why this hero works:**
- Leads with the emotional insight, not a feature list
- "Actually listen to" mirrors the exact language from the best testimonial
- Positions as a "practice" (like a medical or legal practice — premium, relationship-based)
- Video background creates the cinematic gravitas of elite sites
- Label text ("Premier Student Mentorship Practice") sets the premium frame

### Section 2: CREDIBILITY BAR
**Background:** #0F2B4C (midnight navy) — a thin, high-contrast strip immediately below the hero.
**Layout:** Full-width, horizontally centered, ~80px tall.

**Content:**
```
[LABEL — Inter Medium, 13px, uppercase, rgba(255,255,255,0.5), letter-spacing 2px]
OUR STUDENTS HAVE BEEN ADMITTED TO

[LOGO ROW — white university logos, evenly spaced, ~40px tall]
Harvard    Stanford    MIT    UC Berkeley    UCLA    UPenn    USC    Vanderbilt
```

**No carousel.** Static logos. Carousels feel cheap. Static logos feel like a matter-of-fact credential.

### Section 3: THE PROBLEM (Emotional Resonance)
**Background:** #F8F7F5 (warm white).
**Layout:** Two-column split — text left (55%), photo right (45%).

**Left column content:**
```
[LABEL — gold accent bar + "WHY FAMILIES COME TO US"]

[H2 — Playfair Display, 48px, #0F2B4C]
Your student is under
more pressure than ever.

[BODY — Inter, 17px, #1A1A1A, 680px max]
UC acceptance rates have dropped below 11% for Tri-Valley students.
Competition for top programs is fiercer every year. And at home, the
stakes are causing tension — because students stop listening to the
people who care most.

[PULL QUOTE — Playfair Display Italic, 28px, #0F2B4C, gold left-border 3px]
"My son listens to him when he doesn't listen to us.
I can count on talking with Daniel to understand and
translate my concerns to him."
— Annie, Amador Valley HS Parent

[BODY — Inter, 17px]
This is the most common thing we hear from families. It's not that
parents don't know what's best — it's that teenagers need to hear it
from someone else. That's what we do.
```

**Right column:** Full-height photo.
- **Photo:** `Open House_Aug2024-16.jpg` — Daniel (in Cal polo) surrounded by parents and students, intimate conversation. Shows the exact dynamic the copy describes.

### Section 4: THE APPROACH (How It Works)
**Background:** #141414 (deep charcoal) — dark section for dramatic contrast.
**Layout:** Full-width dark block. Centered H2 + 3-column cards below.

**Content:**
```
[CENTERED HEADER]
[LABEL — gold accent bar + "OUR APPROACH"]

[H2 — Playfair Display, 48px, white]
A system built around your student.

[SUBTITLE — Inter, 20px, rgba(255,255,255,0.7), max-width 600px, centered]
Every student arrives at a different stage. Our proprietary assessment
identifies where they are — and builds a personalized plan from there.

[THREE CARDS — side by side, each ~360px wide]

┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│ [Gold numeral "01"]  │  │ [Gold numeral "02"]  │  │ [Gold numeral "03"]  │
│                      │  │                      │  │                      │
│ SPROUTS              │  │ SEARCHERS            │  │ SEPARATORS           │
│ Grades 7–9           │  │ Grades 9–10          │  │ Grades 10–12         │
│                      │  │                      │  │                      │
│ Building the         │  │ Discovering passions  │  │ Standing out with a  │
│ foundation: study    │  │ and direction: STEM   │  │ unique story:        │
│ habits, academic     │  │ exploration, career   │  │ competition wins,    │
│ confidence, and the  │  │ exposure, and finding │  │ research portfolios, │
│ mindset to take      │  │ the thing that lights │  │ and essays that      │
│ ownership of their   │  │ them up.             │  │ admissions officers  │
│ education.           │  │                      │  │ remember.            │
│                      │  │                      │  │                      │
│ [See Programs →]     │  │ [See Programs →]     │  │ [See Programs →]     │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘

Cards: background #1F1F1F, subtle gold top-border (3px), text white.
Hover: card lifts with box-shadow and top-border brightens.
```

**Why this section matters:** The Sprout/Searcher/Separator framework is currently wasted IP. Developing it here:
1. Helps parents self-identify ("my kid is a Searcher")
2. Positions TLL as having a methodology, not just ad-hoc tutoring
3. Makes the assessment feel valuable (it maps to a framework, not just a sales call)

### Section 5: WHAT WE OFFER (Programs Overview)
**Background:** #F8F7F5 (warm white).
**Layout:** Full-width. Centered header, then 2x2 card grid.

**Content:**
```
[CENTERED HEADER]
[LABEL — gold accent bar + "WHAT WE OFFER"]

[H2 — Playfair Display, 48px, #0F2B4C]
Four ways we support your student.

[2x2 CARD GRID]

┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│ [Photo — top half of card]      │  │ [Photo — top half of card]      │
│ STEM Coaching-8.jpg             │  │ Study Hall-6.jpg                │
│                                 │  │                                 │
│ STEM COACHING                   │  │ COLLEGE COUNSELING              │
│ Grades 7–11                     │  │ Grades 9–12                     │
│                                 │  │                                 │
│ Private coaching + lab sessions │  │ Multi-year mentorship plans     │
│ to build competition-ready      │  │ that help students discover     │
│ portfolios in CS, robotics,     │  │ their strengths, build a        │
│ data science, and AI.           │  │ standout profile, and navigate  │
│                                 │  │ applications with confidence.   │
│ From $395/month                 │  │                                 │
│ [Learn More →]                  │  │ [Learn More →]                  │
└─────────────────────────────────┘  └─────────────────────────────────┘

┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│ [Photo — top half of card]      │  │ [Photo — top half of card]      │
│ summer study hall 25.jpg        │  │ Berkeley Field Trip-22.jpg      │
│                                 │  │                                 │
│ STUDY HALL                      │  │ SUMMER PROGRAMS                 │
│ All grades                      │  │ Grades 8–11                     │
│                                 │  │                                 │
│ An in-person space with         │  │ Intensive camps in              │
│ study coaches Mon–Thu,          │  │ entrepreneurship and software   │
│ 4:30–6:30pm. Homework help,     │  │ development. Students pitch     │
│ study planning, and the focus   │  │ at UC Berkeley and build        │
│ environment they need.          │  │ portfolio-ready projects.       │
│                                 │  │                                 │
│ [Learn More →]                  │  │ [Learn More →]                  │
└─────────────────────────────────┘  └─────────────────────────────────┘

Cards: white background (#FFFFFF), no border-radius, subtle shadow.
Photos: square-cropped, no border-radius, object-fit cover.
"Learn More →" links to /programs with anchor scroll to relevant section.
```

### Section 6: WHAT MAKES US DIFFERENT
**Background:** #F0EDE8 (soft ivory) — subtle contrast shift.
**Layout:** Centered header, then alternating text+image rows (3 rows).

**Content:**
```
[CENTERED HEADER]
[LABEL — gold accent bar + "THE LEARNING LAB DIFFERENCE"]

[H2 — Playfair Display, 48px, #0F2B4C]
Not a tutoring center.
A mentorship practice.

[ROW 1 — Image left (50%), Text right (50%)]
Photo: IMG_5389.jpeg (students at Meta/Facebook sign)

  INDUSTRY & CAMPUS TRIPS
  We don't just teach theory. We take students to
  Meta, UC Berkeley, and Silicon Valley companies so
  they can see where their work leads. These
  experiences become the stories that set their
  applications apart.

[ROW 2 — Text left (50%), Image right (50%)]
Photo: USACO Class Dec2024-12.jpg (Jerry teaching at whiteboard)

  THE PRO MENTOR NETWORK
  Our mentors come from Facebook, Robinhood, Accenture,
  and UC Berkeley. They've competed at ICPC World Finals
  and qualified for AIME. Your student learns from people
  who've done what they aspire to do.

[ROW 3 — Image left (50%), Text right (50%)]
Photo: TLL Bday_Mar15-25.jpg (parents in lounge, intimate conversation)

  A PARTNER FOR THE WHOLE FAMILY
  We don't just work with your student — we work with you.
  Regular progress updates, honest conversations about
  what's working, and the translation layer between what
  you know is best and what your teenager is ready to hear.
```

### Section 7: RESULTS & TESTIMONIALS
**Background:** #141414 (deep charcoal) — dark section.
**Layout:** Full-width dark block. Stats bar + testimonial carousel.

**Content:**
```
[STATS BAR — 4 columns, centered]
[Large numbers in Playfair Display, 56px, gold. Labels in Inter, 13px, white uppercase]

    50+                 90%+               6                  4:1
  Families         Students admitted    Years of          Average
  mentored         to target school   STEM teaching      student-to-
  since 2023                          experience        mentor ratio

[DIVIDER — thin gold line, 80px, centered]

[TESTIMONIAL CAROUSEL — one quote at a time, centered, max-width 700px]

[Large opening quotation mark — Playfair Display, 120px, gold, decorative]

"Compared to our older daughter's counselor, Daniel was
always positive and gave specific advice that made the
experience a lot more hopeful."

— Rajeev, Parent of UC Berkeley admit

[Navigation dots below — gold active, gray inactive]

[Additional testimonials in carousel:]

"Daniel was super helpful in guiding my college application
process where everything is confusing. He was always easily
accessible: be it answering questions or reviewing my essay."

— Jenny, Admitted to UC San Diego, UIUC, Wisconsin-Madison (full ride),
  University of Washington

"Daniel provided detailed, caring feedback. You could tell
he truly cared about his students' futures."

— Maggie, Admitted to University of Pennsylvania
```

**Note on stats:** The numbers above are illustrative. Daniel should fill in real metrics. Even modest numbers ("50+ families") are better than no numbers.

### Section 8: THE FOUNDERS
**Background:** #F8F7F5 (warm white).
**Layout:** Full-width. Photo on left (45%), text on right (55%).

**Content:**
```
Photo: Jerry and Daniel Group Portraits-8.jpg (the candid laughing shot — warmth, personality, trust)

[LABEL — gold accent bar + "MEET THE FOUNDERS"]

[H2 — Playfair Display, 48px, #0F2B4C]
Jerry & Daniel

[BODY — Inter, 17px]
We started The Learning Lab because we saw the same thing over
and over: brilliant students with no direction, overwhelmed parents
with no partner, and a system that rewards conformity over curiosity.

We come from Facebook, Robinhood, and Accenture. We've competed
at ICPC World Finals and coached students into Harvard, Stanford,
MIT, and the top UCs. But what we're most proud of is the
relationships we build — the kind where a student texts us at 11pm
about an essay, and we text back.

[TEXT LINK CTA]
Read our full story →  (links to /our-story)
```

**Why this section addresses the Daniel bottleneck:** By introducing BOTH founders together in a warm, equal presentation — and talking about "we" not "I" — the site frames the experience as a team practice. The photo of them laughing together humanizes both and shows partnership. Parents see a team, not a solo operator.

### Section 9: UPCOMING EVENTS (Lightweight)
**Background:** #F0EDE8 (soft ivory).
**Layout:** Centered header + 2-3 event cards in a row.

**Content:**
```
[CENTERED HEADER]
[LABEL — gold accent bar + "UPCOMING EVENTS"]

[H2 — Playfair Display, 48px, #0F2B4C]
See us in person.

[SUBTITLE — Inter, 17px, centered, max-width 500px]
Free workshops and seminars for Tri-Valley families.

[2-3 EVENT CARDS — simple, clean]
┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│ APR 12                │  │ MAY 3                │  │ JUN 7                │
│                      │  │                      │  │                      │
│ Summer STEM           │  │ UC Application       │  │ Open House &         │
│ Planning Workshop    │  │ Strategy Night       │  │ Student Showcase     │
│                      │  │                      │  │                      │
│ Saturday, 2pm        │  │ Saturday, 2pm        │  │ Saturday, 10am       │
│ San Ramon            │  │ Online               │  │ San Ramon            │
│                      │  │                      │  │                      │
│ [Register →]         │  │ [Register →]         │  │ [Register →]         │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘

Cards: white background, gold left-border accent (3px), no radius.
Date: Inter Semi-Bold, 14px, gold, uppercase.
Title: Playfair Display, 24px, navy.
Details: Inter, 15px, slate gray.
```

### Section 10: FINAL CTA
**Background:** Full-bleed photo with dark overlay (55%).
**Photo:** `Jerry STEM Coaching-10.jpg` (Jerry presenting to full room — shows scale and community).
**Layout:** Centered text over photo, vertically padded 120px.

**Content:**
```
[H2 — Playfair Display, 48px, white, centered]
Your student's next chapter
starts with a conversation.

[BODY — Inter, 20px, rgba(255,255,255,0.8), centered, max-width 560px]
Schedule a free 30-minute consultation. We'll learn about your
student, discuss where they are, and share how we can help —
with no pressure and no commitment.

[TWO BUTTONS — centered, side by side]
[Schedule a Free Consultation]     [Text Us: (925) XXX-XXXX]
(gold filled)                      (white outline)
```

**Note:** Recommend Daniel get a local 925 (Tri-Valley) area code number to replace the 267 (Pennsylvania) number.

### FOOTER
**Background:** #0F2B4C (midnight navy).
**Layout:** 3-column + bottom row.

```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  THE LEARNING LAB                Programs          Get In Touch │
│  Premier Student Mentorship      STEM Coaching     info@thelearninglab.space │
│  in the Tri-Valley               College Counseling  (925) XXX-XXXX │
│                                  Study Hall         San Ramon, CA    │
│  [WeChat QR Code]                Summer Programs                    │
│                                                                │
│                                  Company                        │
│                                  Our Story                      │
│                                  Get Started                    │
│                                  Events                         │
│                                                                │
├────────────────────────────────────────────────────────────────┤
│  © 2026 The Learning Lab. All rights reserved.      EN | 中文  │
└────────────────────────────────────────────────────────────────┘

Colors: white text on navy. Links: rgba(255,255,255,0.6), hover to white.
WeChat QR code: small, subtle, bottom-left — shows cultural awareness without being heavy-handed.
```

---

## PAGE 2: PROGRAMS (/programs)

### Hero
**Background:** #0F2B4C (midnight navy). No photo — clean, confident, text-only hero (like elite interior pages).
**Height:** ~40vh (shorter than homepage hero).

```
[H1 — Playfair Display, 56px, white, centered]
Programs

[SUBTITLE — Inter, 20px, rgba(255,255,255,0.7), centered, max-width 560px]
Whether your student needs to discover their passion, build
competitive skills, or navigate the admissions process — we have
a structured path for every stage.

[GOLD ACCENT BAR — centered, 40px wide, 3px]
```

### In-page Navigation (sticky on scroll)
```
[Horizontal pill-style anchors — Inter Medium, 14px, uppercase]
STEM Coaching   |   College Counseling   |   College Application   |   Study Hall   |   Summer Programs
```
Clicking each scrolls to that section. Active section gets gold underline.

### Program Section Template (repeated for each program)
Each program follows the same layout: alternating image side (left/right) per section.

---

**SECTION: STEM COACHING**
**Background:** #F8F7F5

```
[Layout: Photo left 45% | Content right 55%]

Photo: Open House_Aug2024-5.jpg (Jerry leaning over students at laptops, hands-on coaching)

[LABEL — "GRADES 7–11"]

[H2 — Playfair Display, 40px, #0F2B4C]
STEM Coaching

[H3 — Inter Medium, 20px, #5A6370]
Private coaching and guided lab sessions to build
competition-ready skills and portfolios.

[BODY]
Our STEM program pairs your student with an expert coach for
weekly one-on-one sessions, supplemented by small-group lab time
with peers. Students choose a track — or explore multiple areas
before specializing.

[TRACKS — 2-column list with gold bullet dots]
• Data Science & AI            • Web Development
• Programming & Math           • Robotics
• Game Design

[DETAILS — Icon + text rows]
📐  30-min private coaching weekly + 1.5-hr guided lab sessions
👥  Maximum 10 students per cohort
🏆  Competition prep: USACO, Congressional App Challenge, Science Fairs
📊  Shared workspace with progress tracking and milestone check-ins

[PRICING — prominent but tasteful]
$395/month  ·  Try your first month for $195

[CTA BUTTON]
Schedule a Free Consultation →
```

---

**SECTION: COLLEGE COUNSELING**
**Background:** #F0EDE8

```
[Layout: Content left 55% | Photo right 45%]

Photo: TLL Bday_Mar15-27.jpg (Daniel presenting to room full of parents in beautiful lounge)

[LABEL — "GRADES 9–11"]

[H2] College Counseling

[H3] Multi-year mentorship plans to discover strengths,
build a standout profile, and prepare for admissions.

[BODY]
This isn't a checklist service. It's a long-term partnership where
your student works with a counselor who knows them deeply — their
strengths, their struggles, and the story only they can tell.

We start with a comprehensive profile assessment, then build a
personalized multi-year plan covering academics, extracurriculars,
and the experiences that make a student genuinely compelling.

[WHAT'S INCLUDED — clean checklist with gold checkmarks]
✓  Personalized Profile Assessment
✓  4-Year Course Plan
✓  Extracurricular & Activity Strategy
✓  SAT/ACT Planning
✓  Summer Program Applications
✓  College List Development
✓  Long-Term Mentorship & Accountability
✓  Regular Parent Updates

[BODY — smaller, italic]
Pricing is discussed during your free consultation, as plans are
customized to each student's needs and timeline.

[CTA]
Schedule a Free Consultation →
```

---

**SECTION: COLLEGE APPLICATION**
**Background:** #F8F7F5

```
[Layout: Photo left 45% | Content right 55%]

Photo: Daniel and Jerry online seminar-2.jpg (both founders at laptop, collaborative)

[LABEL — "GRADE 12"]

[H2] College Application Support

[H3] In-line essay editing and big-picture strategy to
write your best applications.

[BODY]
Senior year is a marathon. Students face writer's block, decision
fatigue, and the pressure of dozens of deadlines. We provide a
dedicated counselor who keeps them motivated, on track, and
writing essays that admissions officers remember.

[THREE-TIER PACKAGES — horizontal cards]

┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  UC + CSU     │  │  5-SCHOOL    │  │  10-SCHOOL   │
│  STARTER      │  │  PREMIER     │  │  COMPREHENSIVE│
│               │  │              │  │              │
│  Strong UC    │  │  Everything  │  │  Full support │
│  profile +    │  │  in Starter  │  │  for reach,   │
│  4 polished   │  │  + Common    │  │  target, and  │
│  essays for   │  │  App and     │  │  safety       │
│  any app.     │  │  private     │  │  schools.     │
│               │  │  school      │  │              │
│               │  │  essays.     │  │              │
└──────────────┘  └──────────────┘  └──────────────┘

All tiers include: Strategic Profile Advising · College List & Major Strategy
Essay Ideation + Editing · Letter of Rec Advising · Final Red Flag Review
Waitlist & Appeals Support · College Freshman Mentorship

[CTA]
Schedule a Free Consultation →
```

---

**SECTION: STUDY HALL**
**Background:** #F0EDE8

```
[Layout: Content left 55% | Photo right 45%]

Photo: Study Hall-6.jpg (students at table with bookshelf, warm and focused)

[LABEL — "ALL GRADES"]

[H2] Study Hall

[H3] A focused space with real coaches — not just a room
with a textbook.

[BODY]
Think of it as a mental gym. Students come Mon–Thu from 4:30–6:30pm
to a coached study environment where they get homework help,
learn self-study techniques, and build the habits that carry them
through high school and beyond.

[DETAILS]
📍  In-person, San Ramon  ·  Mon–Thu, 4:30–6:30pm
👥  1:8 coach-to-student ratio
📊  Weekly progress summaries sent to parents
🎓  Designed by UC Berkeley and UChicago alumni

[CTA — softer, since this is a lower-commitment offering]
Try a free session →
```

---

**SECTION: SUMMER PROGRAMS**
**Background:** #F8F7F5

```
[Layout: Photo left 45% | Content right 55%]

Photo: Berkeley Field Trip-22.jpg (students on UC Berkeley campus, sunny, aspirational)

[LABEL — "GRADES 8–11  ·  SUMMER 2026"]

[H2] Summer Programs

[H3] Intensive camps that produce portfolio-ready projects
and real-world skills.

[PROGRAM 1]
SUMMER STARTUP CAMP  ·  4 weeks
Build a real product. Learn React, Firebase, marketing, and
branding. Pitch your startup at UC Berkeley. Mentored by
engineers from Amazon, YCombinator founders, and UC Berkeley faculty.

Two sessions: June 9–July 5  |  July 14–August 9
12 spots per session  ·  $4,950 ($450 early bird discount)

[PROGRAM 2]
PROJECT LEAD  ·  3 weeks
For students ready to tackle real data problems. Build
database, API, and analysis skills. Produce a capstone
research project for your portfolio.

[CTA]
Schedule a Free Consultation →
```

---

### Bottom CTA (shared across all interior pages)
Same as Homepage Section 10 but with slightly different copy:

```
[Full-bleed photo with overlay]
Photo: TLL Bday_Mar15-18.jpg (full room event, "Ethical AI for School" presentation)

[H2] Not sure which program fits?

[BODY]
That's exactly what the free consultation is for. In 30 minutes,
we'll learn about your student and recommend a personalized path.

[Schedule a Free Consultation]     [Text Us: (925) XXX-XXXX]
```

---

## PAGE 3: OUR STORY (/our-story)

### Hero
**Background:** Full-bleed photo with dark overlay.
**Photo:** `Jerry and Daniel Group Portraits-5.jpg` (both founders, golden hour, outdoor, professional and warm).
**Height:** ~50vh.

```
[H1 — Playfair Display, 56px, white]
Our Story

[SUBTITLE — Inter, 20px, rgba(255,255,255,0.7)]
Two industry veterans. One mission: give Tri-Valley
students the mentorship we wish we'd had.

[GOLD ACCENT BAR]
```

### Section 1: THE ORIGIN
**Background:** #F8F7F5

```
[Layout: Full-width prose, centered, max-width 680px]

[H2] Why we started The Learning Lab.

[BODY — editorial, narrative tone]
We met in the Tri-Valley while both of us were mentoring students
on the side — Jerry through STEM coaching, Daniel through college
counseling. We kept hearing the same thing from parents:

[PULL QUOTE — Playfair Display Italic, 28px, gold left-border]
"I know what my kid should be doing. But they won't
listen to me. They need to hear it from someone else."

We realized that the core problem wasn't academic — it was
relational. Students didn't need another tutor. They needed a
trusted adult outside the family who could earn their respect,
push them when they needed pushing, and be there when they
needed support.

So we built The Learning Lab: a mentorship practice where long-term
relationships come first, and academic outcomes follow naturally.
```

### Section 2: MEET THE TEAM
**Background:** #F0EDE8

```
[Layout: Two equal columns, side by side]

┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│                                 │  │                                 │
│  [Photo: Jerry — professional]  │  │  [Photo: Daniel — speaking to   │
│  Jerry STEM Coaching-8.jpg      │  │  parent]                        │
│  (standing, coaching student)   │  │  Open House_Aug2024-22.jpg      │
│                                 │  │  (at Fei Xiang, with parent)    │
│  JERRY LI                       │  │  DANIEL HUANG                   │
│  Co-Founder, STEM Director      │  │  Co-Founder, Counseling Director│
│                                 │  │                                 │
│  Former Senior Software         │  │  Former Consultant & Product    │
│  Engineer at Facebook &         │  │  Manager at Accenture &         │
│  Robinhood. UCLA Computer       │  │  various startups.              │
│  Science. 12 years of STEM      │  │  8+ years as a college          │
│  teaching experience.           │  │  counselor. 12+ years tutoring  │
│                                 │  │  STEM and English.              │
│  COMPETITION ACHIEVEMENTS:      │  │                                 │
│  • ICPC World Finalist          │  │  APPROACH:                      │
│  • 5x AIME Qualifier            │  │  Socratic teaching method.      │
│  • USA(J)MO Qualifier           │  │  Focuses on selective UCs       │
│  • Science Olympiad Medalist    │  │  and top programs in STEM,      │
│                                 │  │  Business, and Law.             │
│  jerry@thelearninglab.space     │  │  daniel@thelearninglab.space    │
│                                 │  │                                 │
└─────────────────────────────────┘  └─────────────────────────────────┘

[BELOW — smaller cards for additional mentors]

[3-column row]
AKSHAY JAIN                  JADE LI                    YAO WANG
Senior Software Engineer     [Title]                    [Title]
NYU Alumnus                  [Brief bio]                [Brief bio]
(Helix, Robinhood,
Uber, Facebook)
```

**Why equal treatment matters:** The current site makes Daniel the face and gives Jerry less narrative space. By presenting them as equal co-founders with equal visual weight, parents are primed to trust BOTH — reducing the "I only want Daniel" bottleneck.

### Section 3: OUR METHOD
**Background:** #F8F7F5

```
[H2] The Sprout → Searcher → Separator Method

[BODY]
Every student is on a journey. We've identified three stages that
every high schooler passes through — and designed our programs
to meet them exactly where they are.

[VISUAL PROGRESSION — horizontal timeline or three connected cards]

SPROUT (Grades 7–9) ──→ SEARCHER (Grades 9–10) ──→ SEPARATOR (Grades 10–12)

Building foundation.       Finding direction.          Standing out.
Study habits, academic     STEM exploration,           Competition wins,
confidence, ownership      career exposure,            research projects,
of their education.        discovering passion.        compelling applications.

[BODY]
Some students move through all three stages with us. Others join
at a specific phase. During your free consultation, we'll identify
where your student is and what they need most right now.
```

### Section 4: THE SPACE
**Background:** #F0EDE8

```
[H2] Where we work.

[2-column layout: text left, photo grid right]

We're based in San Ramon in a professional workspace designed
for focused learning — not a strip-mall tutoring center.

Our study hall, coaching sessions, and events happen in a space
with natural light, comfortable seating, and the kind of
environment that signals to students: this matters.

[Photo grid — 2x2, square crops:]
Top-left: summer study hall 25.jpg (the beautiful green-view WeWork space)
Top-right: TLL Bday_Mar15-1.jpg (event schedule on glass door — shows professionalism)
Bottom-left: TLL Bday_Mar15-31.jpg (1:1 coaching at table)
Bottom-right: Open House_Aug2024-18.jpg (students coding in classroom)

San Ramon, CA  ·  Tri-Valley
```

### Bottom CTA
Same pattern as other pages — full-bleed photo with overlay + consultation CTA.
**Photo:** `Berkeley Field Trip-4.jpg` (large group photo at UC Berkeley, sunny — shows community and scale).

---

## PAGE 4: GET STARTED (/get-started)

This page exists to **remove every possible reason a parent might hesitate** to book the consultation. It answers unspoken questions, sets expectations, and makes booking frictionless.

### Hero
**Background:** #0F2B4C (midnight navy). Text-only, shorter hero.

```
[H1 — Playfair Display, 56px, white]
Get Started

[SUBTITLE — Inter, 20px, rgba(255,255,255,0.7)]
Everything begins with a free 30-minute conversation.
No commitment. No pressure. Just clarity.

[GOLD ACCENT BAR]
```

### Section 1: HOW IT WORKS
**Background:** #F8F7F5

```
[H2] Three steps to get started.

[THREE-STEP HORIZONTAL FLOW with connecting lines]

   ┌──────────────┐         ┌──────────────┐         ┌──────────────┐
   │  01           │  ────→  │  02           │  ────→  │  03           │
   │               │         │               │         │               │
   │  SCHEDULE     │         │  ASSESS       │         │  BEGIN        │
   │               │         │               │         │               │
   │  Book a free  │         │  We meet with │         │  Your student │
   │  30-minute    │         │  you and your │         │  starts with  │
   │  consultation │         │  student to   │         │  their mentor │
   │  with our     │         │  understand   │         │  and you get  │
   │  team.        │         │  where they   │         │  regular      │
   │               │         │  are and what │         │  progress     │
   │               │         │  they need.   │         │  updates.     │
   └──────────────┘         └──────────────┘         └──────────────┘

Step numbers: Playfair Display, 40px, gold.
Step labels: Inter Semi-Bold, 14px, uppercase, navy.
Step descriptions: Inter, 16px, slate.
```

### Section 2: WHAT TO EXPECT
**Background:** #F0EDE8

```
[H2] What happens during the consultation.

[Layout: Text left 55%, Photo right 45%]
Photo: Open House_Aug2024-14.jpg (Daniel talking casually with parents)

[BODY]
The consultation is a relaxed conversation — not a sales pitch.
Here's what we typically cover:

• Your student's current situation: grades, interests, challenges
• What you've tried so far and what's (or isn't) working
• Your goals for their high school years and beyond
• An honest assessment of where we can help — and whether
  we're the right fit

You'll walk away with a clear picture of your options,
whether or not you decide to work with us.

[TWO DETAILS — icon + text]
📍  In person (San Ramon) or video call — your choice
⏱  30 minutes  ·  Completely free

[CTA]
[Schedule Your Free Consultation]  (gold button, full width on mobile)
```

### Section 3: FREQUENTLY ASKED QUESTIONS
**Background:** #F8F7F5

```
[H2] Common questions from parents.

[ACCORDION — clean, minimal, one open at a time]

▼ How is The Learning Lab different from Kumon, C2, or other tutoring centers?
  We're not a tutoring center. We're a mentorship practice. Tutoring centers
  focus on drilling content. We focus on building a long-term relationship
  with your student — understanding their strengths, developing their
  direction, and coaching them through the decisions that shape their future.
  Our mentors come from Facebook, Robinhood, and Accenture, not from a
  tutoring franchise.

▼ My student is already a strong student. Do they need this?
  Many of our students are already high-performing. The challenge isn't
  ability — it's direction, differentiation, and the pressure of an
  increasingly competitive admissions landscape. We help strong students
  become distinctive ones.

▼ How long do most families work with you?
  Most counseling families work with us for 2-3 years, starting in 9th or
  10th grade. STEM coaching families typically stay for 1-2 years as students
  build competition portfolios. But we also work with 12th graders who need
  focused application support for a single season.

▼ Can I choose which mentor my student works with?
  During the consultation, we'll recommend the best mentor match based on
  your student's needs, personality, and goals. Both our founders and our
  broader team bring different strengths — we'll find the right fit.

▼ What if we just need help with college applications?
  Absolutely. Our College Application packages are designed for 12th graders
  who need focused essay and strategy support. We offer three tiers depending
  on how many schools you're targeting.

▼ Do you offer any trial or introductory options?
  STEM Coaching offers a first month at $195 (regular price $395/month).
  Study Hall offers a free first session. For counseling, the free
  consultation itself is your opportunity to experience our approach
  before committing.

▼ Is everything in person?
  Study Hall and most coaching sessions are in-person at our San Ramon
  workspace. College counseling sessions can be in-person or virtual.
  We also maintain text and email access between sessions — your student
  can reach their mentor anytime.

Accordion style: Playfair Display for question, Inter for answer.
Active question: gold left-border. Smooth height transition.
```

### Section 4: BOOKING WIDGET
**Background:** #141414 (deep charcoal).

```
[H2 — white, centered]
Ready when you are.

[SUBTITLE — Inter, 18px, rgba(255,255,255,0.7), centered]
Pick a time that works for your family.

[EMBEDDED GOOGLE CALENDAR APPOINTMENTS WIDGET]
Or style a direct CTA if embedding isn't clean:

[Schedule a Free Consultation]    [Or text us: (925) XXX-XXXX]
(gold filled)                     (white outline)

[SMALL NOTE — Inter, 14px, rgba(255,255,255,0.5)]
Prefer to message? Email info@thelearninglab.space
or reach us on WeChat.
```

---

# PHASE 3: PHOTO & VIDEO ASSIGNMENTS

## Complete Asset Map

### MOTION VIDEOS

| Video | Recommended Usage | Treatment |
|---|---|---|
| **C0057.MP4** (271MB) | **Homepage hero background** — primary choice. Loop, muted, dark overlay 55%. | Autoplay, muted, loop. Poster frame from video or use Placeholder for video.png. Dark gradient overlay. |
| **C0041.MP4** (185MB) | Homepage hero background — backup/A-B test alternative. | Same treatment as above. |
| **C0037.MP4** (235MB) | Consider for /our-story page as a section background, or hold for future video testimonial editing. | If used, same muted-loop treatment. |

### BEST OF PHOTOS — PRIMARY SELECTIONS

| Photo | Page | Section | Usage |
|---|---|---|---|
| **Jerry and Daniel Group Portraits-5.jpg** | Our Story | Hero (full-bleed with overlay) | The "official" founders portrait. Golden hour, outdoor, professional. Used as the Our Story hero background with dark overlay. |
| **Jerry and Daniel Group Portraits-8.jpg** | Home | Section 8: The Founders | The candid laughing shot. Shows warmth, personality, genuine friendship. Perfect for the "Meet the Founders" section where you want parents to feel trust and likability. |
| **Jerry and Daniel Group Portraits-10.jpg** | — | Available for nav/footer, or press/media | Indoor, clean background, professional headshot feel. Good for situations where you need a more formal, cropped portrait. |
| **Daniel and Jerry online seminar-2.jpg** | Programs | College Application section | Both founders at laptop, collaborative, natural. Shows them working together. |
| **Jerry STEM Coaching-8.jpg** | Our Story | Meet the Team — Jerry's card | Jerry standing over a student at a computer, actively coaching. Shows the 1:1 dynamic. The Learning Lab signage visible in background adds brand reinforcement. |
| **Jerry STEM Coaching-10.jpg** | Home | Section 10: Final CTA (full-bleed overlay) | Jerry presenting to a packed room of parents and students. Shows scale, community, credibility. Perfect for the "your student's next chapter" closing CTA. |
| **Robotics Class_July2024-26.jpg** | Home | Section 5 "What We Offer" cards — could supplement STEM card | Daniel teaching robotics hands-on to two kids. Shows the mentor-student interaction. Warm, personal. |
| **Robotics Class_July2024-27.jpg** | Programs | STEM Coaching section — inline accent photo | Close-up of a girl deeply focused on building a robot. Shows engagement, concentration, real project work. |
| **Study Hall-6.jpg** | Home + Programs | Section 5: "What We Offer" → College Counseling card AND Programs: Study Hall section | Students at a wooden table with bookshelf behind. Warm lighting, studious atmosphere. The most "premium education" feeling photo in the set. |
| **summer study hall 25.jpg** | Home + Our Story | Section 5: "What We Offer" → Study Hall card AND Our Story: The Space section | Beautiful WeWork space with floor-to-ceiling windows, greenery outside, students studying at table. The single best "environment" photo. Shows this isn't a strip-mall center. |
| **TLL Santa Cruz Retreat Dec2024-8.jpg** | Our Story | Optional: community section | Jerry and Daniel at dinner table, casual, real friendship. Could work in "our story" narrative but setting is very casual — use with judgment. |
| **USACO Class Dec2024-12.jpg** | Home | Section 6: "What Makes Us Different" → Pro Mentor Network row | Jerry standing at whiteboard teaching small group of students at a conference table. Shows intimate class size, professional setting, active teaching. |
| **IMG_5389.jpeg** | Home | Section 6: "What Makes Us Different" → Industry & Campus Trips row | **THE HERO PHOTO for differentiation.** Students standing in front of the META/Facebook sign. Instantly communicates "these kids go to real tech companies." No other local tutoring center has this photo. |

### GENERAL PHOTOS — SECONDARY SELECTIONS

| Photo | Page | Section | Usage |
|---|---|---|---|
| **Berkeley Field Trip-1.jpg** | — | Optional: Programs → Summer section or Events | "The Learning Lab @ UC Berkeley" presentation slide visible. Shows institutional partnership. |
| **Berkeley Field Trip-4.jpg** | Our Story | Bottom CTA (full-bleed overlay) | Large group of TLL students outside at UC Berkeley. Sunny, diverse, aspirational. Great for closing CTA — shows the community. |
| **Berkeley Field Trip-22.jpg** | Home + Programs | Section 5: Summer Programs card AND Programs: Summer section | Students walking on Berkeley campus, candid, sunny, California golden light. The most "Cate School" feeling photo — aspirational, place-based. |
| **Open House_Aug2024-1.jpg** | — | Not recommended for website | Brochures on table. Too static/corporate for a premium website. Better for print collateral. |
| **Open House_Aug2024-2.jpg** | Home | Section 3: The Problem — could alternate with -16.jpg | Daniel speaking from front of room to engaged parents. Shows authority and parent engagement. |
| **Open House_Aug2024-4.jpg** | Programs | STEM Coaching section (primary photo) | Jerry leaning over multiple students at laptops, actively helping. Shows the hands-on coaching dynamic at scale. Multiple students visible = shows class environment. |
| **Open House_Aug2024-5.jpg** | Programs | STEM Coaching section — alternate/mobile crop | Same scene, closer angle. Better for mobile crops. Jerry's focused attention on individual student is clear. |
| **Open House_Aug2024-14.jpg** | Get Started | "What to Expect" section | Daniel chatting casually with a parent near a glass office wall. Relaxed, approachable, exactly what the consultation will feel like. |
| **Open House_Aug2024-16.jpg** | Home | Section 3: The Problem (primary choice) | Daniel in Cal polo surrounded by a small circle of parents and students, mid-conversation. Shows the intimate, personal dynamic that differentiates TLL. This photo IS the brand. |
| **Open House_Aug2024-18.jpg** | Our Story | The Space — photo grid (bottom-right) | Wide shot of students coding at desks in classroom. Shows the learning environment at work. |
| **Open House_Aug2024-20.jpg** | Home or Programs | Results section — or STEM section | Students on stage with prizes/awards in hand, Jerry beside them. Shows outcomes and celebration. Competition achievement made visual. |
| **Open House_Aug2024-22.jpg** | Our Story | Meet the Team — Daniel's card | Daniel at a table with laptop and brochures, talking to a standing student at Fei Xiang Bilingual School. Shows community engagement and Daniel's direct accessibility. |
| **TLL Bday_Mar15-1.jpg** | Our Story | The Space — photo grid (top-right) | Event schedule cards on glass door (Ethical AI Seminar, College Major Planning, Startup Hackathon Demo). Shows the breadth and sophistication of programming. |
| **TLL Bday_Mar15-13.jpg** | Home or Our Story | Optional: community/parent section | Parents sitting together on couches in beautiful lounge, engaged in conversation. Shows the parent community and the quality of the space. |
| **TLL Bday_Mar15-18.jpg** | Programs | Bottom CTA on Programs page (full-bleed overlay) | Full room "Ethical AI for School" event. Both founders presenting. Shows packed events, relevant topics, professional presentation. |
| **TLL Bday_Mar15-20.jpg** | — | Alternate for -18.jpg | Same event, slightly different angle, Daniel pointing at screen. |
| **TLL Bday_Mar15-25.jpg** | Home | Section 6: "Partner for the Whole Family" row | Parents in intimate conversation in lounge with large windows and greenery behind. Shows the family-level relationship. Warm, relaxed, beautiful setting. |
| **TLL Bday_Mar15-27.jpg** | Programs | College Counseling section (primary photo) | Daniel presenting to full room in beautiful lounge space with decorative shelving. Shows authority in an elevated setting. The space looks premium. |
| **TLL Bday_Mar15-31.jpg** | Our Story | The Space — photo grid (bottom-left) | Jerry 1:1 with student at laptop in glass-walled conference room. Intimate coaching moment, professional setting. |
| **TLL Bday_Mar15-37.jpg** | Programs or Our Story | STEM section or team section | Jerry and ~10 students group photo at whiteboard covered in diagrams. Shows the class size, whiteboard work, and Jerry's rapport with students. |
| **TLL Bday_Mar15-39.jpg** | Our Story | Optional: community section | Jerry chatting with two students at an event, casual and natural. Shows approachability. |
| **TLL Bday_Mar15-43.jpg** | Our Story or Footer | Team section or About header | Full team (5 people) holding the moss-art TLL logo. Shows the team, the brand, and a moment of pride. Could work as the Our Story hero alternative. |
| **PLAY UC Seminar_14July2024-7.jpg** | Home or Programs | Section 6 or Counseling section | Daniel on stage with mic, presenting "How to select my majors?" to large audience with PLAY Leadership banner. Shows thought leadership, public speaking, community partnerships. |
| **Financial Aid OH-5.jpg** | — | Optional: diversity of presenters | Full room event with a female presenter. Shows that TLL events feature diverse voices, not just the two founders. |

### PHOTOS NOT RECOMMENDED FOR WEBSITE

| Photo | Reason |
|---|---|
| Berkeley Field Trip-3.jpg, -8.jpg, -13.jpg | Duplicative of better Berkeley shots already selected |
| Open House_Aug2024-3.jpg, -7.jpg, -12.jpg, -21.jpg, -23.jpg, -27.jpg | Redundant with stronger open house selections |
| TLL Bday_Mar15-3.jpg, -6.jpg, -8.jpg, -15.jpg, -19.jpg, -22.jpg, -26.jpg, -28.jpg, -29.jpg, -38.jpg, -41.jpg | Redundant or too similar to selected shots |
| PLAY UC Seminar_14July2024-1.jpg, -10.jpg | Weaker versions of the -7.jpg selection |
| Financial Aid OH-7.jpg | Redundant with -5.jpg |
| Jerry Graduation.jpeg | Personal photo (graduation gown). Could undermine professional positioning. Better for a personal blog post than the main site. |
| TLL Santa Cruz Retreat Dec2024-8.jpg | Too casual (dinner table with food). Fun but doesn't communicate premium service. |

---

## SUMMARY: WHAT THIS REDESIGN ACHIEVES

### For Goal (a): "Do more heavy lifting of initial education"
- The homepage tells a complete story: problem → approach → programs → proof → CTA
- The Programs page gives detailed information so parents arrive at the consultation already informed
- The Get Started page sets expectations, answers FAQs, and reduces the need for Daniel to explain basics on every call
- The Sprout/Searcher/Separator framework gives parents a vocabulary to self-identify their student's stage

### For Goal (b): "Elevate the brand for pricing power"
- Design system matches the visual language of elite educational institutions (dark heroes, serif headings, monochromatic palette, generous whitespace, square corners)
- Photography treatment (full-bleed, dark overlays, professional crops) elevates the existing photo library dramatically
- Motion video hero creates the cinematic first impression that no competitor in the Tri-Valley has
- "Mentorship practice" positioning (not "tutoring center") justifies premium pricing through language alone
- Testimonials and outcomes are presented with the editorial gravity of a Harvard or Cate site

### For Goal (c): "Clean link for founders to share"
- 4-page site is easy to navigate — no rabbit holes, no dead ends, no "Coming Soon" pages
- Every page has a persistent "Schedule a Free Consultation" CTA
- The homepage alone is a complete pitch — if a parent only visits one page, they get the full picture
- Mobile-first sticky CTA bar means even a phone link share converts well

### For the Daniel bottleneck:
- Both founders presented equally throughout the site (photos, bios, mentions)
- The Sprout/Searcher/Separator framework positions the METHOD as the product, not any individual person
- Team members beyond Jerry and Daniel are given real presence on the Our Story page
- Copy uses "we" and "our team" consistently, never centering one individual
- The consultation is framed as "meet our team" not "meet Daniel"
