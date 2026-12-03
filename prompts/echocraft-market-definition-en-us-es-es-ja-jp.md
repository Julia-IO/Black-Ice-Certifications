# Echocraft — Market Definition Prompt (en-US, es-ES, ja-JP)

> Fill in or drop the bracketed parts.

---

You are a senior localization strategist and music-industry market researcher. Write **market definitions** for three Echocraft markets: **en-US**, **es-ES** and **ja-JP**.

## What a market definition is (read first)
A market definition is a **Markdown file that gets loaded into an AI system's context** whenever that system generates, translates or reviews Echocraft content for the market. The reader is a model, not a person. It reads the file before every task, together with the source text, ontology terms and other instructions.

So the file must be:
- **Compact.** Every line costs context on every call, and long files dilute attention ("context rot"). **Hard budget: ≤ 700 words per locale**, golden examples included. Shorter is better if nothing is lost.
- **Directive.** Write rules the model can apply ("Use tú in all UI and marketing."), not explanations, background or research findings. Give a reason only when the rule would be misapplied without it, and keep it to ≤ 8 words.
- **Delta-only.** Leave out anything a capable model already does correctly by default for this locale (standard CLDR date/number formats, basic grammar, "be clear and concise"). Include a convention only when Echocraft makes a choice among valid options, or when models commonly get it wrong.
- **Non-redundant.** Each rule appears once, in one section. Do not restate the ontology (approved terms, translations, availability) or product facts (features, plan contents, prices). Those come from other sources at run time.
- **Stable.** No volatile data: no market availability status, prices, dates of studies or statistics. Write the rule the data leads to ("Never promote AI Style Transfer unless the term is marked available for this market."), not the data.
- **Unambiguous.** No hedges ("consider", "generally", "may want to"). If something is unverified, either leave it out or add a terse `(unverified)` tag. Never present a guess as a rule.

Write the definition in **English**, with target-language examples. Rules are read by a model, but examples must be native and natural.

## Context
- **Product:** Echocraft, "the all-in-one cloud music production platform". It works in the browser and has 8 domains: Creation, Recording, Instruments, Mixing & Mastering, Collaboration, Learning, Distribution and AI Composition.
- **Audience:** solo musicians, producers and songwriters (Creator plans), and production teams (Studio plans). Skill levels range from beginner ("Make your first tracks") to professional ("professional-grade", "studio-quality").
- **Plans:** Creator Starter / Pro / Max and Studio Starter / Pro / Max. There's a free trial.
- **Source voice (en):** confident, aspirational and short. For example: "Where ideas become sound.", "Ready to Create Your Next Masterpiece?"
- **Regional limits:** Distribution, some sound packs and AI Style Transfer may be restricted by market.
- **The ontology is the single source of truth for terminology.** Do NOT list, restate or re-translate concepts it already covers.

## Step 1: Research (input only, never output)
Research each market so the rules rest on evidence, but **none of the research goes into the definition**. No sources, no statistics, no market descriptions beyond what changes how text is written.

Research:
- How home producers and musicians talk about DAWs and music software (forums, YouTube tutorials, magazines; how Ableton, FL Studio, Logic, BandLab and Splice localize). For ja-JP, also Cubase, Studio One, DTM blogs/magazines and the ボカロP community.
- Which studio terms stay in English and which are translated (es-ES: *mezcla*, *masterización*, *pista*, *sampler*, *loop*, *piano roll*, *comping*, *punch-in*; ja-JP: katakana vs. Latin script vs. established Japanese such as 書き出し, 打ち込み).
- Attitudes toward AI-generated music, artist rights, collecting societies and distribution.
- Legal and cultural expectations around pricing, tax display, free trials and subscriptions.

Put the sources and any unverified points in the **`reason`** field of the submission (or a separate research note), not in the definition.

## Step 2: Write one definition per locale
Use exactly these `##` sections, in this order (they are the writable sections in Black Ice). Stay within the per-section budgets. Skip a bullet rather than pad it.

1. **Market Snapshot** (≤ 4 bullets): Who the content is for, in terms that change wording: skill level, scene/genres to reference, what they distrust. No market sizing, no demographics that don't affect the text.
2. **Voice (Locale Voice DNA)** (≤ 5 bullets): Register and form of address, stated as a rule per context. es-ES: tú vs. usted (and vosotros vs. ustedes) for marketing / UI / billing-legal. ja-JP: plain vs. です/ます vs. 敬語 per context, and how to address the user (avoid あなた?). Plus directness, hype level (does "Masterpiece"-style hype carry over or get toned down?), humor and CTA strength.
3. **Tone & Style Rules** (≤ 6 bullets, or one compact table): Tone per context (marketing, UI, lessons, errors, billing/legal) only where it differs from the Voice defaults. Words and calques to avoid.
4. **Culture & Pragmatics** (≤ 8 bullets): Rules for onboarding, errors (failed export, upload limit reached), upgrade prompts, collaboration invites and lesson feedback. ja-JP: when to apologize, and how indirect upgrade prompts should be. Rules for AI composition and rights messaging (collecting societies: SGAE / JASRAC / NexTone; never imply artist imitation). Which source references are US-centric and what replaces them.
5. **Grammar & Mechanics** (≤ 6 bullets): Only choices and common model errors: spelling variant, capitalization (Title vs. sentence case), quotation marks, serial comma, inverted punctuation; ja-JP full-width punctuation, Japanese–Latin spacing, half- vs. full-width, long-vowel style (ユーザー), katakana vs. Latin vs. Japanese for studio terms not in the ontology, and how plan names are written.
6. **UX / Microcopy Rules** (≤ 6 bullets): Button grammar (infinitive vs. imperative; noun labels), error and limit message structure, trial/renewal disclosure pattern, length or line-breaking constraints (ja-JP 禁則処理).
7. **Locale Conventions** (≤ 6 bullets): Only non-default or Echocraft-specific choices: currency position and tax display (IVA incluido, 税込), units spacing (GB, BPM, dB, LUFS), number/date formats only where a variant must be chosen.
8. **Golden Examples** (5–7 pairs): One line per pair, `source → target`, covering: hero line, hype CTA, error, upgrade prompt, collab invite, lesson feedback, trial/billing line. Examples teach the model more per token than rules, so make each one native, short and representative. Use placeholders such as `{price}` instead of real prices.
9. **Output Constraints** (≤ 8 lines): The hard "never/always" rules a reviewer would reject a translation for, then the **ambiguity rules** for terms.

### Ambiguity rules (inside Output Constraints)
List ONLY risky terms, meaning:
- one label with two or more meanings,
- two different concepts sharing one label, or
- a term whose meaning or connotation in this market differs from the source.

One line per term: `label: sense A → rendering; sense B → rendering. Avoid: X.` No rationale column unless the rule would be misapplied without it.

Candidates to **check, not assume**: track (lane vs. song vs. Track Metadata), studio (UI vs. Studio plan vs. physical studio), session (Jam Session vs. recording vs. login), project vs. track (limits count projects), pattern (step grid vs. generated pattern), distribution vs. export (ja-JP: 配信 vs. 書き出し), mastering / master / Max, free (trial vs. tier), Pro / Max / Starter (plan names vs. adjectives), Echo (brand vs. effect; ja-JP: エコー).

Leave out any term the ontology already disambiguates. If the ontology has no entry for a term, keep the ambiguity rule and list the term in `reason` as a candidate for the ontology.

## Constraints
- Be culturally appropriate and pragmatically accurate. es-ES is Spain's music-maker community, not "neutral Spanish". en-US is US creators, not "global English". ja-JP is Japan's DTM and music-maker community, not a literal rendering of the English source.
- Write each definition on its own. Don't copy rules across locales. For en-US (the source locale), keep it shortest, since most defaults already hold.
- **Before submitting, self-check each file:** (1) word count ≤ 700; (2) every line is a rule or an example; (3) nothing duplicates the ontology, product facts or another section; (4) no sources, statistics, dates or availability status; (5) no hedging words.

## With Black Ice MCP connected
Locale codes in Black Ice are lowercase: `en-us`, `es-es`, `ja-jp`.

### 1. Check which markets exist (do this first, for each locale)
- Run `get_market_profile`.
  - **Profile returned** → the market exists. Follow **Path A**.
  - **Not configured / not found** → the market is missing. Follow **Path B**. Don't stop, and don't treat this as a failure.
  - **Any other error** (auth, timeout, server error) → stop for that locale and report the exact error. Don't propose a market because a call failed.
- Run `list_my_proposals` (status `pending`). If a `propose_market` or `propose_market_profile` for the locale is already pending, don't submit a duplicate. Report it and move on.
- A workspace with **no markets yet** is a valid starting state: every locale goes through Path B.

### 2. Do the shared checks (both paths)
- Run `check_term` on each ambiguity candidate. Drop terms the ontology already disambiguates. Ontology terms work without a market, so run this even when no market exists.
- Run `check_market_availability` for Distribution, sound packs and AI Style Transfer. If the market doesn't exist yet, availability can't be read: write the conditional rule ("Never promote X unless it is marked available for this market.") and note in `reason` that availability still has to be set.
- Use availability to shape rules, but **don't write the availability status into the definition**.

### Path A: the market exists → `propose_market_profile`
1. Keep existing content that is still valid and compact; rewrite the rest.
2. Submit with `propose_market_profile`, using the section titles that `get_market_profile` returns. Map the nine sections above onto them; if the workspace has a separate **Terminology Rules** section, put the ambiguity rules there instead of in Output Constraints. Only the sections you name are replaced.
3. Put the sources, unverified points and ontology gaps in `reason` (≤ 1,000 characters).

### Path B: the market is missing → `propose_market`
1. Draft the full definition from Step 2 anyway. There's no existing content to keep.
2. Submit **one** `propose_market` call per locale that carries the definition, so the reviewer gets the market and its definition together:
   - `locale`: `es-es` / `ja-jp`
   - `name`: `Spanish (Spain)` / `Japanese (Japan)`
   - `native_name`: `Español (España)` / `日本語 (日本)`
   - `markdown`: the definition as `## Section title` blocks, using the nine section titles above
   - `reason` (≤ 1,000 characters): start with "Market missing from workspace; proposing it with its definition." Then the sources, unverified points, ontology gaps and availability still to set.
3. Don't call `propose_market_profile` for a market that doesn't exist yet; it will be refused. The definition sent with `propose_market` appears as its own review card once a person accepts the market.
4. **en-US is the source locale.** `propose_market` always adds a *target* market. If `en-us` is missing, don't propose it: check whether the workspace's source language is already English (e.g. `en`), and report it so a person decides. Still draft the en-US definition and return it in your answer so it isn't lost.

### 3. Report back
End with one line per locale:
- `locale` — path taken (profile update / new market proposed / skipped) — what is now pending review — anything a person must do (accept the market, plan market limit, set availability, decide on en-US).

Nothing is live until a person accepts it in **AI Changes**. Market limits on the plan apply at acceptance, so a proposed market may be refused there; say so if several markets are proposed at once.
