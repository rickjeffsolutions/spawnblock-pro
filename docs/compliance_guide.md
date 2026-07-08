# SpawnBlock Pro — FSMA Part 112 Compliance Guide

> **Status:** DRAFT — Rowan said review by EOW but it's tuesday night and i'm writing this alone so whatever
> Last updated: 2026-06-30
> Covers: FDA FSMA Standards for the Growing, Harvesting, Packing, and Holding of Produce for Human Consumption (21 CFR Part 112)

---

## Who This Is For

If you grow mushrooms, sprouts, or any produce in a controlled dark environment and you're subject to the FDA's Produce Safety Rule, this doc explains how SpawnBlock Pro's data model maps to what the FDA actually wants to see during an inspection or audit.

This is not legal advice. Talk to your food safety lawyer or your state's department of ag before you go to market. We've tried to be accurate here but the FDA's own guidance documents contradict each other in at least three places that I found (see §112.161 vs the preamble discussion on page 487 of the final rule — they literally say different things about microbial criteria and I still don't fully understand which wins).

<!-- TODO: ask Priya if she can get a quote from the FSA attorney about the 112.161 thing before we publish this -->

---

## Quick Orientation: What Part 112 Actually Requires

Part 112 has 13 subparts. Not all of them apply to you depending on your operation type and size. SpawnBlock Pro targets **covered farms** under the full rule — if you're a qualified exempt facility or small/very small business still in your extension period, some of this won't kick in yet. Check your coverage status first.

The subparts most relevant to indoor/dark cultivation:

| Subpart | Topic | SpawnBlock Module |
|---------|-------|-------------------|
| B | General requirements | Settings → Farm Profile |
| C | Personnel qualifications & training | People → Training Records |
| D | Health & hygiene | People → Health Logs |
| E | Agricultural water | Water → Test Logs |
| F | Biological soil amendments | Substrate → Amendment Tracking |
| K | Sprouts (if applicable) | Sprouts → Full Protocol Suite |
| L | Equipment, tools, buildings | Equipment → Sanitation |
| N | Records | Reports → Export Center |

Subpart Subparts G, H, I, J (domesticated/wild animals, growing areas near hazards) are generally less relevant to sealed indoor operations but **do not assume you're exempt without reviewing the definitions**.

---

## Subpart N: Records — The One That Gets People

I'm putting this first because it's the one that actually bites people during inspections. The FDA can show up and ask for your records and you have 24 hours to produce them. If you're using spreadsheets or paper logs and you're a mid-sized operation, good luck.

### What the FDA Requires (§112.161)

You must establish and keep records documenting:

1. All training conducted under §112.22(c)
2. All water testing results
3. All soil amendment applications
4. Equipment sanitation records
5. Sprout-specific records (if applicable — see Subpart K)
6. Any corrective actions taken

Records must be:
- Kept for **2 years** (some sprout records: 2 years minimum, FDA may inspect further back)
- Accurate, legible, dated
- Signed or initialed by the person creating them
- Available within 24 hours of a regulatory request

### How SpawnBlock Pro Maps to This

Every record in SpawnBlock has three fields that map directly: `created_by` (user ID + display name), `created_at` (UTC timestamp, localized on export), and `record_type` (one of our controlled vocabulary terms that maps to the CFR section). When you export from **Reports → Export Center**, the PDF includes a header block:

```
Record Type: AGWATER_TEST
CFR Reference: 21 CFR § 112.44(a)
Recorded By: [name]
Recorded At: [timestamp]
Operation: [your farm name from Settings]
```

The FDA hasn't told us this format is officially blessed but we designed it to match what the compliance officer at the Oregon Dept of Ag told us she looks for during desk reviews. YMMV depending on your state. ¡No te olvides de verificar con tu asesor local!

<!-- note to self: the timestamp localization has a bug when farms are in hawaii timezone, see issue #441 — felix was going to fix it in the march release and it didn't make it in -->

---

## Subpart E: Agricultural Water

§112.41–112.50 covers water used in growing operations. For dark/indoor cultivation this typically means:

- Water used for misting/irrigation
- Water used in substrate hydration
- Water used for equipment cleaning that may contact produce

### Testing Requirements

For **water from a public water system (PWS):** You generally don't need to test for generic *E. coli* — you can rely on the PWS's compliance records. But you still need to document your water source and maintain evidence that you're using PWS water.

For **non-PWS water** (well water, collected rainwater, surface water): You need an annual survey plus microbial testing, frequency depending on the water use type. The math for calculating your geometric mean and statistical threshold value (STV) is... a lot. The FDA has a calculator tool. We also built one into SpawnBlock under **Water → Annual Assessment**.

### SpawnBlock Water Log Fields

Go to **Water → Test Logs → New Entry**. Required fields:

- `water_source_id` — link to a source you've registered under Water Sources
- `collection_date` — date sample was collected (not submitted to lab, *collected*)
- `lab_id` — your accredited lab's identifier (we don't validate this, you're responsible)
- `test_result_ecoli` — CFU per 100mL, numeric
- `test_method` — dropdown, we prepopulate with EPA Method 1603 and a few others
- `result_status` — computed automatically against your thresholds

For PWS sources, create a source of type "Public Water System" and attach your utility's annual Consumer Confidence Report PDF. That satisfies the documentation requirement.

<!-- this is honestly probably the most complete section of this doc, the rest i need to finish -->

---

## Subpart F: Biological Soil Amendments

This one is confusing because "soil amendments" applies even when you're not using soil. If you're using compost, manure-based substrates, or any animal-derived material in your substrate mix, Part 112 Subpart F applies.

### Treated vs Untreated

The rule distinguishes between treated and untreated biological soil amendments of animal origin (BSAAO):

- **Treated BSAAO** (e.g., properly composted substrate): Must meet process requirements in §112.54
- **Untreated BSAAO**: Very restricted, cannot contact produce or food contact surfaces

Most mushroom substrate operations use treated compost or pasteurized straw/sawdust mixes. You need to document:

1. What the amendment is
2. Who supplied it (supplier name and contact)
3. What treatment process it underwent (time/temp records if you're doing it yourself)
4. Application date and location (block ID in SpawnBlock terms)

### In SpawnBlock

Navigate to **Substrate → Amendment Tracking → Add Amendment**. Link it to a Substrate Batch. If you're purchasing pre-treated substrate from a supplier, upload their treatment certification under the "Supplier Docs" tab — we store these as attachments against the supplier record, not against individual batches, so make sure you have version-dated certs.

Note: if your supplier can't give you a treatment certification, that's a red flag and you should document what you know about their process anyway. Ignorance isn't a defense under Part 112. Je suis sérieux ici — on a vu des opérations se faire épingler là-dessus.

---

## Subpart C & D: Training and Health & Hygiene

### Training Records (§112.22)

Every person who handles covered produce or food-contact surfaces must be trained. The training must:

- Be conducted by a "qualified individual" (someone who has completed food safety training that meets Part 112's criteria)
- Cover hygiene, health policy, and the specifics of your operation
- Be documented

In SpawnBlock: **People → Training Records**. Each record ties a person to a training event. The training event has a `trainer_id` which should be your qualified individual. We print a training completion report you can have workers sign.

<!-- Rowan wants us to add digital signature capture here, that's on the roadmap as CR-2291, 
     probably Q3 but I wouldn't count on it given how Q2 went -->

### Health Records (§112.31–112.32)

You must have a documented health and hygiene policy and ensure sick workers are excluded from handling produce. You don't have to track diagnoses (that would be HIPAA territory) but you do need to document that the policy exists and was communicated.

SpawnBlock's **People → Health Logs** module is intentionally minimal for this reason. It records policy acknowledgment (date + signature) and allows a manager to log an exclusion event (date, shift, reason coded as one of a few non-diagnostic categories). We explicitly do not store health condition details.

---

## Subpart L: Equipment, Tools, Buildings

§112.111–112.127. You need records of:

- Equipment cleaning and sanitizing schedules
- Any repairs that could affect food safety
- Any pest activity and control measures

This is tracked in SpawnBlock under **Equipment → Sanitation Logs**. Each piece of equipment in your equipment registry gets a sanitation log. The log records who cleaned it, what sanitizer was used (link to your chemical registry), and the date/time.

For buildings, we have a basic **Facility Inspection** record type. It's not as detailed as some operations need. If you're running a large CGMP-adjacent facility, you might need something more than what we offer here — honestly consider a dedicated EHS platform for facility compliance and use SpawnBlock for the produce-specific stuff.

---

## Exporting for an FDA Inspection

When you get a notice (or an unannounced visit — they're allowed), go to:

**Reports → Export Center → FDA Part 112 Compliance Package**

Select a date range (at least 2 years back) and hit Generate. This creates a ZIP with:

- `farm_profile.pdf` — your operation details
- `water_tests/` — all water test logs in date order
- `substrate_amendments/` — all amendment records with linked supplier certs
- `training_records/` — all training completions
- `sanitation_logs/` — equipment and facility logs
- `index.json` — machine-readable manifest (for your lawyer, not the FDA)

Generation can take a few minutes for large operations. Don't close the browser tab. We email you a download link when it's ready.

<!-- there's a memory issue with the PDF renderer when you have >500 records in a single export,
     it just dies. tracked in #509. workaround: export in 6-month chunks. sorry. -->

---

## Sprouts (Subpart K)

If you grow sprouts — bean sprouts, alfalfa, anything people eat as sprouted seeds — Subpart K is significantly more stringent than the rest of Part 112. Spent water testing, 8-hour intervals during sprouting, the whole thing.

SpawnBlock has a dedicated **Sprouts** module. It's separate from the main substrate workflow because the requirements are different enough that we felt combining them would make both worse.

Full sprouts compliance guide: `docs/sprouts_subpartK.md`

<!-- that doc is also not done, i know, i know -->

---

## Common Mistakes We See

1. **Using collection date vs. report date for water tests.** The FDA cares when you collected the sample. If your lab takes 10 days to turn results around, the collection date is still what goes in the record.

2. **Not linking training to the qualified individual.** You can't just log "did training" — the QI has to be identified.

3. **Substrate supplier certs with no dates.** A cert that says "our compost meets Part 112 requirements" with no date or process details isn't worth much. Push your suppliers on this.

4. **Confusing exemptions with exclusions.** Qualified exempt facilities still have modified requirements (labeling + customer disclosure). "Exempt" doesn't mean "zero obligations."

5. **Forgetting that records must be available in 24 hours.** Not "will be available when we get the right person in." 24 hours, whatever it takes.

---

## References

- 21 CFR Part 112 (full rule text): https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-112
- FDA Produce Safety Rule Resources: https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-produce-safety
- FDA FSMA Produce Safety Alliance training materials: https://producesafetyalliance.cornell.edu/
- Your state department of agriculture (seriously, call them, most have free technical assistance programs)

---

*Questions or corrections → open an issue in the spawnblock-pro repo or email compliance@spawnblock.io. If something in here is wrong please tell me, I wrote most of this between 11pm and 2am over three nights and I am not a lawyer.*