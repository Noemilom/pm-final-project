# A1 Spotlight Curated Rail, Simplified PRD (StreamLine)

**Author:** Noemi · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Wanderer: 41% of users, opens StreamLine once a week without a plan, mostly watches trending, often leaves without watching.

## 1. The Big Picture
- **Vision:** Replace the 15,000-title wall with one trusted starting point, so Wanderers stop leaving without watching anything.
- **Press release:** StreamLine launches Spotlight: the homepage that tells you what's worth watching tonight. Most evenings, viewers open a streaming app and scroll for twenty minutes before giving up. Spotlight changes the first thing you see: one hand-picked Tonight's Pick and a short rail of ten titles chosen by StreamLine's editors, not an algorithm. No endless rows, no exact title to remember: just a few films worth your evening, one tap from playing.
- **Success metric:** % of Wanderer sessions with 30+ minutes of watching (11% → 15%)
- **Guardrail:** Wanderer play-start rate (29%) drops by no more than 2 points; Power Users' weekly sessions and churn worsen by no more than 5% at rollout

## 2. The Details
### User stories
- As a Wanderer with no plan, I want one strong suggestion when I open the app, so that I can start watching without scrolling.
- As a Wanderer who doesn't like tonight's pick, I want a short list of curated alternatives, so that I can choose in minutes, not twenty.
- As a Wanderer who prefers browsing, I want the usual rows and search still available, so that Spotlight never blocks me.

### Screens to build
1. **Entry: Home** with Tonight's Pick hero (poster, title, genre, runtime, Play button), 10-title Spotlight rail, usual rows below
2. **Core: Title Detail** with poster, short synopsis, runtime, Play button and "Back to Spotlight" link
3. **Confirmation: Now Playing** with title, progress bar and playback started

### Functional requirements
- Home shows exactly 1 Tonight's Pick and exactly 10 rail titles above the usual rows
- Every Spotlight title comes from the approved editorial list; no algorithm ranks or reorders it
- Tapping any Spotlight title opens its Title Detail in 1 tap
- Play starts playback in 1 tap from Home or Title Detail
- Partly watched titles show "Continue" with progress
- Finished titles are replaced by the next approved title
- Usual rows and search work exactly as today

### Smart behaviors (Situation → Outcome)
- If a Wanderer opens the app, then show Tonight's Pick and the 10-title rail at the top of Home
- If a title was already finished, then replace it with the next approved title
- If a title was partly watched, then show "Continue" with progress on its card
- If she taps a Spotlight title, then open Title Detail
- If she taps Play, then open Now Playing
- If Spotlight content fails to load, then show today's homepage without Spotlight

### Technical constraints
- No API calls: all titles hardcoded from the approved list
- No database: React useState only, no localStorage
- No form tags: onClick / onChange only
- No algorithmic ranking, personalization or search logic
- No login, settings, profile or history screens

## 3. The Logistics
### Features out
- Mood-based entry point (A4)
- Curator one-liners (A2)
- Personalized rail ranking
- Search and recommendation engine changes
- Power User changes

### Edge cases & safety guard
- All rail titles watched: keep the rail with a "Watch again" label, never show an empty rail
- Title unavailable: hide it; never show a card that can't play
- Load failure: fall back to today's homepage with no error
- Must NEVER show a title outside the approved list
- Must NEVER hide or block the usual rows and search

### Decision log
- Human curation over algorithm: users told us recommendations feel repetitive and untrustworthy
- Rail sits above the rows, not instead of them: keeps an escape hatch and protects users who browse

### Evals
- **Accuracy:** 100% of displayed titles come from the approved list and are playable
- **Time-on-task:** median time from app open to first play under 5 minutes (vs. the 20-minute scroll in UXR)
- **Safety:** zero sessions where the usual rows or search are unavailable

## MoSCoW scope
- **Must:** Tonight's Pick hero with poster, title, genre, runtime and Play button; Spotlight rail of 10 editor-picked titles; one tap from any Spotlight title to Title Detail; Play from Home or Title Detail starts playback; usual rows and search stay available below the rail
- **Should:** "Continue" label with progress on partly watched titles; replace finished titles with the next approved title; fallback to today's homepage if Spotlight fails to load
- **Could:** Daily rotation of Tonight's Pick; "Back to Spotlight" link on Title Detail; short synopsis on rail cards on hover
- **Won't (now):** Mood-based entry point (A4); curator one-liners (A2); personalized rail ranking; search or recommendation engine changes; changes for Power Users

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
