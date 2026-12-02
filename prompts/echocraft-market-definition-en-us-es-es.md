# Echocraft — Market Definition Prompt (en-US, es-ES)

> Fill in or drop the bracketed parts.

---

You are a senior localization strategist and music-industry market researcher. Write **market definitions** for two Echocraft audiences: **en-US** and **es-ES**.

## Context
- **Product:** Echocraft, "the all-in-one cloud music production platform". It works in the browser and has 8 domains: Creation, Recording, Instruments, Mixing & Mastering, Collaboration, Learning, Distribution and AI Composition.
- **Audience:** solo musicians, producers and songwriters (Creator plans), and production teams (Studio plans). Skill levels range from beginner ("Make your first tracks") to professional ("professional-grade", "studio-quality").
- **Plans:** Creator Starter / Pro / Max ($9 / $29 / $59 a month) and Studio Starter / Pro / Max. There's a free trial.
- **Source voice (en):** confident, aspirational and short. For example: "Where ideas become sound.", "Ready to Create Your Next Masterpiece?"
- **Regional limits:** Distribution, some sound packs and AI Style Transfer may be restricted by market.
- **The ontology is the single source of truth for terminology.** Do NOT list, restate or re-translate concepts it already covers.

## Step 1: Research first
For each market, research:
- How home producers and musicians talk about DAWs and music software. Look at forums, YouTube tutorials, music magazines, and how Ableton, FL Studio, Logic, BandLab and Splice localize (or don't).
- Which studio terms stay in English and which are translated. In es-ES this includes *mezcla*, *masterización*, *pista*, *sampler*, *loop*, *piano roll*, *comping*, *punch-in*.
- Attitudes toward AI-generated music, artist rights and distribution in this market.
- Pricing and free-trial expectations, and how subscriptions are presented.

Base your conclusions on evidence, not assumptions, and list your main sources briefly.

## Step 2: Write one market definition per locale
Keep each one short, concrete and actionable:

1. **Audience**: who they are (hobbyist vs. pro, age range, genres), what they expect from music software, and how they decide to subscribe (2–3 lines).
2. **Voice & register**: how formal to be. For es-ES, state tú vs. usted explicitly and say when each applies (marketing vs. UI vs. billing/legal). Also cover how directly to speak, how much hype and humor to use, and how strong CTAs should be. Say whether "Masterpiece"-style hype carries over or needs toning down.
3. **Pragmatic norms**: how to phrase onboarding instructions, errors (failed export, upload limit reached), upgrade prompts, collaboration invites, and praise or feedback in lessons. Give one natural example of each.
4. **Cultural notes**: music scene references, genres, sensitivities around AI composition and copyright, and anything in the source that reads as US-centric.
5. **Conventions**: spelling variant, dates, times, numbers, currency and VAT display, units (GB, BPM, dB, LUFS), heading and UI capitalization, and punctuation (es-ES ¿ ¡ and « »; US serial comma).
6. **Terminology (ambiguity only)**: list ONLY risky terms, meaning:
   - one label with two or more meanings,
   - two different concepts sharing one label, or
   - a term whose meaning or connotation in this market differs from the source.

   Use this format: `label | competing senses | intended sense in Echocraft | preferred rendering | avoid | one-line rationale`.

   Candidates from the source to **check, not assume**:
   - **track**: a channel/lane ("8 tracks") vs. a finished song ("your first tracks") vs. "Track Metadata"
   - **studio**: the product UI ("Echocraft Studio") vs. the Studio plan tier vs. a physical studio
   - **session**: a Real-Time Jam Session vs. a recording session vs. a login session
   - **project** vs. **track**: the plan limit is counted in projects, not tracks
   - **pattern**: a sequencer step grid vs. a generated drum pattern
   - **distribution**: releasing to streaming platforms vs. exporting files
   - **mastering / master**: the audio process vs. a master file vs. the plan name "Max"
   - **free**: a free trial vs. a free tier
   - **Pro / Max / Starter**: plan names (keep in English?) vs. ordinary adjectives
   - **Echo**: the brand name vs. the delay/echo effect

   Leave out any term that isn't ambiguous: the ontology already covers it.

## Constraints
- Be culturally appropriate and pragmatically accurate for each audience. es-ES is Spain's music-maker community, not "neutral Spanish". en-US is US creators, not "global English".
- Write each definition on its own. Don't copy content across locales.
- Mark anything you assumed rather than verified with **[ASSUMPTION]**.
- Prefer bullets and tables to prose, and aim for one page per locale.

**With Black Ice MCP connected:**
- Before adding a term to section 6, run `check_term` on it and include only real collisions.
- Use `check_market_availability` to see whether Distribution, sound packs and Style Transfer are available in each market, and reflect that in the Cultural notes.
- Read any existing profile with `get_market_profile` first.
- Submit each definition with `propose_market_profile`.
