# SecondBrain OS — TODO

## 1. Fix Graphiti read path (write-only right now)

Graphiti ingests call transcripts but is never queried back into context.

**What's broken:** `buildSystemPrompt()` in `agent-memory.ts:362` only includes
Graphiti results if `graphitiQuery` is passed — but every caller omits it.

**Fix:** Pass `graphitiQuery` when building system prompts in `calls.ts`:
- Line 182: `ea.buildSystemPrompt(base, { maxMemoryChars: 2500, graphitiQuery: instructions })`
- Line 600: `ea.buildSystemPrompt(finalSystemPrompt, { maxMemoryChars: 2000, graphitiQuery: finalSystemPrompt })`
- Also `agent-memory.ts:547`: pass base prompt as the query

**Bonus:** Wire up `center_node_uuid` for graph traversal — currently implemented
in `graphiti-client.ts:119` but never used. Requires a contact name → entity UUID
lookup step before calling `searchKnowledge`.

---

## 2. Canada cold calling deployment

### Goal
Cheapest possible setup to run AI cold calls into Canada with contact history
via Graphiti.

### Phone number — cheapest Canadian DID

Use **voip.ms** with Vapi BYOC (Bring Your Own Carrier):
- Canadian DID: ~$0.85/month
- Outbound to Canadian mobiles: ~$0.009/min
- Outbound to Canadian landlines: ~$0.005/min
- Vapi BYOC lets you plug in any SIP trunk — voip.ms supports SIP

Alternative: **Telnyx** (~$1/month DID, $0.004/min outbound CA) — slightly
more expensive but better API and number porting support.

Avoid: Twilio for Canadian outbound — significantly more expensive (~$0.013/min).

### Vapi cost
- ~$0.05/min on top of carrier cost
- A 3-minute cold call ≈ $0.16 all-in (voip.ms + Vapi)

### Stack changes needed

1. **Add Canadian DID via voip.ms SIP trunk** registered in Vapi as BYOC number
2. **Add a "cold call" persona** in the personas config with:
   - Canadian-accented neutral English
   - CASL-compliant opener (identify caller, company, purpose immediately)
   - Opt-out handling ("remove me from your list" → log + never call again)
3. **Contact list management** — new module needed:
   - CSV import of leads (name, phone, company, province)
   - Track call attempts, outcomes, opt-outs in SQLite
   - Respect do-not-call per province (DNCL registry)
4. **Wire Graphiti read path** (see item 1 above) so the AI remembers
   previous interactions with each contact across call attempts

### CASL / DNCL compliance
- Register with Canada's National DNCL: ndnc.ca
- Log all calls with timestamp, number, outcome (required for 3 years)
- Implied consent window: 6 months from last interaction
- Express consent: no expiry but must be recorded
- Graphiti's `valid_at` / `invalid_at` can model consent windows naturally

### Rough monthly cost estimate (100 calls/day, avg 3 min)
| Item | Cost |
|---|---|
| Canadian DID (voip.ms) | $0.85 |
| Carrier minutes (300 min/day × 30) | ~$27 |
| Vapi (9000 min/month) | ~$450 |
| EC2 t3.small (existing) | ~$15 |
| **Total** | **~$493/month** |

To reduce Vapi cost: negotiate volume pricing or self-host an open-source
voice stack (Deepgram STT + ElevenLabs TTS + custom WebRTC) — drops voice
cost by ~60% but significant engineering work.

---

## 3. Legal compliance summary (GTA, Ontario)

- Inbound calls: CASL and DNCL do **not** apply — caller initiates contact
- Must disclose AI at call start and that call is being recorded
- Charge flat per-lead fee (e.g. $75) not % of job — avoids TRESA real estate law issues
- Register business name provincially ($60, Ontario Business Registry)
- Verify contractor clients are on Ontario Builder Directory (obd.hcraontario.ca)
- Basic privacy policy required (PIPEDA)
- HST registration required once revenue exceeds $30k/year

---

## 4. Qualifying scripts

### 4a. Laneway House Leads

**AI opener (mandatory):**
> "Hi there, thanks for calling! I'm an AI assistant and this call may be recorded.
> I help connect homeowners with laneway suite builders in the GTA.
> I just have a few quick questions to see if we can help — is that okay?"

**Qualifying questions (in order):**

1. **Ownership**
   > "Are you the homeowner at the property where you're looking to build?"
   - No → "Unfortunately we can only help property owners at this stage. Thanks for calling!"
   - Yes → continue

2. **Location**
   > "What area of the GTA is the property in?"
   - Target: East York, North York, Scarborough, Markham, Toronto proper
   - Outside GTA → "We're focused on the GTA right now but I can take your info for the future."

3. **Lot type**
   > "Does your property have a laneway or back alley running behind it,
   > or is there a detached garage at the back?"
   - Yes laneway/garage → strong signal, continue
   - No → "A rear laneway or garage makes things much simpler — your property
     may still qualify though. Do you know roughly how deep your lot is?"
   - Lot depth under ~24m → likely doesn't qualify, flag for manual review

4. **Stage**
   > "Have you looked into this at all yet — like permits or zoning,
   > or are you just starting to explore?"
   - Early stage → fine, note in lead
   - Already has drawings/permits → hot lead, flag as priority

5. **Timeline**
   > "Are you looking to get started within the next few months,
   > or is this more of a longer-term plan?"
   - Within 6 months → qualified
   - 6–12 months → warm, pass with note
   - No timeline / just curious → unqualified, offer to follow up later

6. **Budget awareness**
   > "Just so we match you with the right builder —
   > are you aware that laneway suites in Toronto typically start around $250,000?
   > Is that in the range you're thinking?"
   - Yes, aware → qualified
   - Shocked / not aware → educate briefly, still pass if interested
   - Way out of budget → unqualified

**Qualified → handoff:**
> "Great, sounds like your property could be a good fit.
> I'm going to send your info to one of our builder partners
> and they'll reach out within one business day to set up a free consultation.
> What's the best number and email to reach you?"

**Unqualified → graceful exit:**
> "Thanks so much for calling. Based on what you've shared,
> we might not be the best fit right now — but I'll make a note
> and if that changes, don't hesitate to call back."

**Lead score:** QUALIFIED if: owns property + GTA location + has laneway/deep lot + timeline under 12 months + budget-aware

---

### 4b. General Construction / Renovation Leads

**AI opener (mandatory):**
> "Hi, thanks for calling! I'm an AI assistant and this call may be recorded.
> We connect GTA homeowners with trusted local contractors.
> Mind if I ask a few quick questions to point you in the right direction?"

**Qualifying questions (in order):**

1. **Ownership**
   > "Are you the homeowner, or are you renting the property?"
   - Renting → "Our contractors work directly with property owners.
     You're welcome to have the owner call us — thanks for reaching out!"
   - Owns → continue

2. **Location**
   > "What neighbourhood is the property in?"
   - Target: East York, North York, Scarborough, Markham
   - Outside area → "We're focused on that part of the GTA right now —
     I'll take your info and follow up if that changes."

3. **Type of work**
   > "What kind of work are you looking to get done?"
   - Listen for: basement, addition, kitchen, bathroom, laneway, roofing, windows, full reno
   - Vague answer → "Is it more of a structural project like an addition or basement,
     or more of an interior reno like kitchen or bathroom?"
   - Note the category — routes to the right contractor

4. **Scope / size**
   > "Roughly how big is the project? For example, is it one room,
   > a full floor, or something bigger like an addition?"
   - Small (one room, <$20k) → lower priority, still pass
   - Medium (full basement, kitchen) → qualified
   - Large (addition, full reno) → priority lead

5. **Timeline**
   > "When are you hoping to get started?"
   - Within 3 months → hot lead
   - 3–6 months → qualified
   - No firm timeline → warm, follow up in 60 days

6. **Budget**
   > "Do you have a rough budget in mind, or are you still getting a sense of costs?"
   - Has budget in mind → note it, assess fit
   - No budget yet → fine, still qualify if other signals strong
   - Budget clearly too low for scope → flag for contractor to manage expectations

7. **Previous quotes**
   > "Have you gotten any quotes yet, or are we one of your first calls?"
   - First call → good, contractor gets first shot
   - Already have quotes → still pass, note competitive situation

**Qualified → handoff:**
> "Perfect — based on what you've described, I can match you with
> a contractor who specializes in [type of work] in your area.
> They'll reach out within one business day for a free quote.
> Can I grab your name, best number, and email?"

**Unqualified → graceful exit:**
> "Thanks for calling. I don't think we're the right fit for this one,
> but feel free to call back anytime if the project evolves."

**Lead score:** QUALIFIED if: owns property + GTA location + clear scope + timeline under 6 months

---

### Language note
For callers who open in Punjabi or Hindi, the AI should respond in kind.
Add Punjabi/Hindi versions of the opener as a stretch goal — significantly
improves qualification rate in Brampton, Markham, Scarborough markets.
