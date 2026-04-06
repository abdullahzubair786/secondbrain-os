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
