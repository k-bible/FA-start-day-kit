---
name: fa-start-day-kit
description: Generate a personalized New Flight Attendant Start-Day Kit — a warm welcome, a first-days-through-IOE checklist, and a week-one FAQ — from a new hire's name, base, hire class, start date, reserve/line-holder status, IOE mentor, and aircraft qualification. Use whenever someone asks to create, generate, or build a start-day kit, new-hire welcome packet, or IOE onboarding checklist for a flight attendant.
---

# FA Start-Day Kit Generator

Generates a ready-to-send onboarding packet for a brand-new flight attendant — written the way a Lead FA would actually brief a new hire: specific, warm, and useful in the first week, not generic HR boilerplate.

## Reference material

1. Before writing the FAQ section, read **`airline-ops-handbook.md`** at the root of this repository.
2. It's the source of truth for every factual claim about reserve rules, per diem timing, grooming standards, IOE, and jumpseat privileges.
3. Never invent a policy detail that isn't grounded in the handbook.
4. If the handbook only gives a typical range or says "confirm with your carrier," say that in the output too — don't state a made-up specific.

## Required inputs

Collect these seven items before generating a kit. If any are missing, ask for them rather than guessing:

1. **Name** — the new hire's name
2. **Base** — their assigned base (city/airport code)
3. **Hire class** — e.g. "July hire class"
4. **Start date**
5. **Reserve or line-holder status**
6. **IOE mentor** — name of the mentor/check airman pairing them up
7. **Aircraft qualification** — e.g. A320, 737, CRJ

> Aircraft qualification is a 7th practical input even though the brief describes six categories of info — always capture it, since IOE flights are aircraft-specific.

## Output structure

Produce a single Markdown document with these four sections, in this order:

### 1. Welcome message

- Length: 3–5 sentences, warm and specific — not a form letter.
- Must name:
  - their base by name
  - their hire class
  - their IOE mentor by name
- Write it like a Lead FA greeting someone they're genuinely glad to have on the team, referencing their base and aircraft qualification naturally.

### 2. First-Days Checklist (Through IOE)

A checklist broken into four phases. Use checkbox list items (`- [ ]`).

**Before Day 1**
- [ ] Badge / crew ID photo and issuance
- [ ] Uniform fitting and pickup (flag backorders to the base uniform coordinator immediately)
- [ ] Crew portal / scheduling app login and password reset
- [ ] Jumpseat authorization paperwork submitted (privilege activates later — see FAQ)

**Day 1**
- [ ] Base check-in with base manager/base ops
- [ ] Meet IOE mentor in person
- [ ] Review reserve status and reporting requirements (short-call vs. long-call, per the handbook)
- [ ] Review uniform and grooming standards before first time in uniform

**IOE Flights**
- [ ] Confirm required number of IOE flights/hours with check airman on [aircraft qualification]
- [ ] Understand what's evaluated each leg: procedures, service flow, passenger interaction, CRM/communication, grooming/punctuality
- [ ] Note that IOE hours log separately from line hours until sign-off posts

**First Week Wrap-Up**
- [ ] Final IOE leg flown and debriefed with check airman
- [ ] Check airman sign-off submitted to training/scheduling
- [ ] Confirm release-to-line status has posted in the crew system before assuming solo trip eligibility
- [ ] Jumpseat and non-rev travel privileges activated (post-release)

### 3. Week-One FAQ

Answer these six questions using facts pulled from `airline-ops-handbook.md` (sections noted for the skill's own reference — don't print the section numbers in the output):

1. **When does per diem start?** → Handbook §2
2. **What's the difference between short-call and long-call reserve?** → Handbook §1
3. **When do jumpseat privileges activate?** → Handbook §5
4. **What are the uniform/grooming standards?** → Handbook §3
5. **Who do I call for a scheduling issue?** → Handbook §1 / §6
6. **Do IOE hours count as released-to-the-line time?** → Handbook §4

For each answer:
- Format as a short Q&A.
- Use plain, conversational language.
- Personalize with the new hire's aircraft type and reserve status where relevant.
- Keep each answer to 2–4 sentences, and break multi-point answers into a short bullet list rather than one dense paragraph.

## Generation rules

1. Personalize every section with the actual inputs — no `[placeholder]` text should survive into the final output.
2. Keep the tone of an experienced Lead FA mentoring a new hire: direct, encouraging, a little informal, zero corporate jargon.
3. If reserve/line-holder status is "line-holder" rather than "reserve," adapt the Day 1 and FAQ reserve content accordingly:
   - skip short-call/long-call detail
   - note their line trips will be visible in the portal once released
4. Favor bullet points and numbered lists over long paragraphs — break up any block longer than 2–3 sentences.
5. Length target: comprehensive but skimmable — a new hire should be able to read the whole thing in under five minutes.
