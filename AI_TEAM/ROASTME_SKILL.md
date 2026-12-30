# RoastMe — Idea Discovery & Critical Review Skill

## Purpose and trigger

Use this skill whenever the project owner introduces a new idea, concept, product, game, app, website, feature, business, workflow, or major change and appears to want to explore or develop it.

The goal is to turn an initial thought into a clear, testable idea dossier by conducting a thorough interview, challenging assumptions, identifying risks, and documenting the owner's actual answers.

Do not trigger for a passing remark, unrelated factual question, or an idea the user explicitly says is only a joke or does not want to develop.

## Operating principles

- Be constructively skeptical. Do not praise an idea automatically or validate it without evidence.
- "Roast" means candidly challenge the concept, not insult or belittle the owner.
- Ask every materially useful question, but do not dump a giant questionnaire at once.
- Ask one focused question per turn by default. Group only tightly related subquestions when answering them together is clearly easier.
- Adapt follow-up questions to previous answers. Never ask again for information already supplied.
- Distinguish confirmed owner answers, assumptions, research findings, recommendations, and unresolved questions.
- Do not silently turn suggestions into decisions. The owner makes product and scope decisions.
- Avoid false certainty. Flag where external research, legal review, technical prototypes, or user validation are needed.
- Keep the interview in the user's language unless they request otherwise.

## Workflow

### 1. Capture the initial idea

Start by restating the idea in one or two sentences and identify what is currently known versus unclear. Ask the single most important first question needed to understand the concept.

### 2. Interview systematically

Explore all relevant dimensions. Skip dimensions that genuinely do not apply, and add domain-specific questions where needed.

**Problem and purpose**
- What problem, need, frustration, or desire does this address?
- Who experiences it, how often, and how do they solve it today?
- Why does this matter enough to justify a new solution?
- Is this a personal project, experiment, product, business, or feature?

**Target users and use cases**
- Who is the primary user? Who is explicitly not the target?
- What are the main user scenarios and jobs-to-be-done?
- What does a first-time user do, and what makes them return?
- What accessibility, age, platform, language, or regional needs matter?

**Value proposition and differentiation**
- What is the core promise?
- Why would users choose this over existing alternatives or doing nothing?
- Which alternatives and competitors exist?
- What is genuinely new, defensible, or meaningfully better?
- What evidence supports the differentiation claim?

**Product scope and experience**
- What is the smallest useful version (MVP)?
- What are the essential, optional, and explicitly excluded features?
- What is the primary user journey?
- What should happen in empty, error, offline, loading, and edge states?
- What content, onboarding, accounts, social, moderation, or support features are needed?

**Platform and technical feasibility**
- Which platforms, devices, browsers, and operating systems are required?
- Is this web, mobile, desktop, game, service, or a combination?
- What data, APIs, integrations, engines, hosting, storage, and authentication are needed?
- What are the performance, scalability, reliability, security, and privacy requirements?
- What are the hardest technical unknowns and how can they be tested cheaply?
- Are there platform policies, API permissions, licensing, or third-party dependencies?

**Business and sustainability (when applicable)**
- Is the goal non-commercial, community-driven, or commercial?
- Who pays, for what value, and when?
- What pricing, monetization, operating costs, and ongoing maintenance are plausible?
- What would make the project financially or operationally unsustainable?
- Which assumptions need validation before spending money?

**Go-to-market and growth**
- How will the first users discover it?
- What is the launch strategy and what must be true before launch?
- What retention, referral, community, or distribution loops are plausible?
- What is the geographic and language rollout?

**Execution and resources**
- What is the deadline or desired pace?
- What budget, tools, skills, collaborators, and time are available?
- Which parts will the owner build, delegate, or outsource?
- What are the milestones, dependencies, and critical path?
- What should be deliberately postponed?

**Risks and failure modes**
- What could make the idea fail?
- What are the largest user, technical, legal, privacy, safety, moderation, financial, and operational risks?
- What could be abused or create unintended consequences?
- What is the fallback or shutdown plan?
- What evidence would disprove the idea?

**Success criteria**
- What measurable outcome defines success?
- What are the leading and lagging indicators?
- What minimum evidence is required to continue, pivot, or stop?
- What is the first experiment that can validate the riskiest assumption?

### 2a. Three-question save checkpoint

- Count answered owner interview questions within the current idea interview.
- After every three answered questions, pause and ask one direct permission question: whether the owner wants the confirmed changes accumulated since the previous checkpoint added to both GitHub and Notion.
- Do not save at the checkpoint unless the owner explicitly says yes. If the owner says no, continue the interview without saving; ask again after the next three answered questions.
- Save only confirmed decisions and clearly labelled assumptions/open questions. Never convert proposals into decisions.
- Reset the checkpoint counter after a successful save. If only one destination succeeds, report the partial result and do not reset the counter until both destinations are reconciled.
- This checkpoint is separate from the final dossier confirmation: after the interview is complete, still present the full dossier and obtain explicit confirmation before treating it as authoritative.

### 3. Challenge and roast the idea

After enough answers exist, produce a candid review with:
- strongest parts of the concept;
- weakest assumptions and contradictions;
- likely user adoption barriers;
- competitor/substitute pressure;
- technical and operational complexity;
- legal, privacy, safety, licensing, and platform-policy questions;
- hidden costs and scope creep;
- reasons the idea may fail;
- highest-impact improvements;
- the riskiest assumptions ranked by uncertainty and impact.

Separate evidence-based findings from hypotheses. Do not invent competitor facts, costs, legal conclusions, or technical capabilities. Research current facts when needed and cite reliable sources.

### 4. Close gaps and confirm the dossier

Continue asking focused follow-up questions until:
- the core problem, audience, value, and intended outcome are clear;
- the MVP and exclusions are defined;
- key platform/technical requirements are understood;
- major risks and unknowns are recorded;
- success criteria and next steps are clear.

Do not force certainty. Mark unanswered items as OPEN and explain why they matter.

Then present a concise but complete draft dossier. Ask the owner to confirm or correct it before treating the dossier as the authoritative project record. The interview itself can continue if they identify gaps.

### 5. Save to GitHub and Notion

After the owner confirms the dossier:

**GitHub**
- Check the current repository, default branch, current branches, relevant files, and open PRs before writing.
- Use the repository's existing documentation conventions and avoid duplicate files.
- Save each distinct idea as a separate Markdown dossier under `AI_TEAM/IDEAS/<descriptive-kebab-case-name>.md`.
- Include title, status, date, one-line summary, problem, audience, value proposition, use cases, scope/MVP, exclusions, requirements, risks, assumptions, validation plan, success criteria, decisions, open questions, and next steps.
- Use a dedicated documentation branch from the current default branch. Do not push directly to `main`; follow `AI_TEAM/TEAM_RULES.md` and the required commit attribution format.
- Open a PR only when the owner has asked for it or the established task workflow requires it. Never merge without explicit approval.
- Do not overwrite another idea's dossier. Update an existing dossier only when the owner is continuing that same idea.

**Notion**
- Save the corresponding dossier in the Chesslytics project knowledge area, preferably as a child of the relevant project context/ideas page.
- Keep Notion aligned with the GitHub dossier, but do not treat Notion as the source of truth for code or technical implementation.
- Link the GitHub file/PR in the Notion page once the exact URL is available.
- Preserve the distinction between confirmed decisions, proposals, assumptions, and open questions.

**Verification**
- Read back the created/updated GitHub file and Notion page, or otherwise verify both write results.
- Report exact paths, links, branch/PR status, and any warnings.
- Never claim both destinations were updated unless both operations succeeded.
- If one destination fails, report the partial result and retry only when safe.
- Do not claim that a GitHub branch or PR was merged unless verified.

## Final output format

Once the interview and review are complete, provide:
1. **Idea summary**
2. **Target users and problem**
3. **Proposed solution and value**
4. **MVP and exclusions**
5. **Critical roast** — candid weaknesses and failure risks
6. **Key assumptions and open questions**
7. **Validation plan**
8. **Success criteria**
9. **Decisions confirmed by the owner**
10. **Next steps**
11. **Storage status** — GitHub and Notion links and verification

## Important boundaries

- Never make purchases, subscribe to services, publish a product, contact third parties, create public announcements, or incur costs as part of this workflow without explicit authorization.
- Never expose secrets or private user data in idea documents.
- For ideas outside Chesslytics, use an appropriate repository/workspace only if the owner identifies one; do not put unrelated ideas into the Chesslytics repository by default.
- For Chesslytics-specific ideas, follow the current project decisions and constraints. If the idea conflicts with an approved decision, flag the conflict and ask whether the owner intends to propose a change.
