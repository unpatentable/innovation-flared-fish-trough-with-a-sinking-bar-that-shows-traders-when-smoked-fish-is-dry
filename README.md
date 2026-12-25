# Flared Fish Trough with a Sinking Bar That Shows Traders When Smoked Fish Is Dry Enough to Keep

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Aquaculture](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=aquaculture)

---

### Why We Invented This Technology
Docket: open problem #12639 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
This is a wire-and-sheet trough that hangs in the drum or mud oven a fish smoker already owns. Its walls flare along a logarithmic profile. As a fish dries and thins, it sinks by a distance that depends on how much it has shrunk, not on how big it was. A loose bar resting on the fish follows them down past a sliding marker, so one mark signals "dry" for every size of fish. The same sinking moves drying fish from strong gas flow into gentler flow. Traders buy one trough at a time, keep their own fire, and need no turning, dials or training. The design is published openly.

## Background & Prior Work
The NSPRI kiln, the Chorkor oven and the FAO-Thiaroye technique improve heat, smoke or fuel use, but they ask traders to buy or build a new oven. Traders still judge dryness by feel, and mixed sizes finish unevenly.

The searches found V-shaped holders for other jobs. [US4630335A](https://patents.google.com/patent/US4630335A/en) uses flared walls to keep fish upright for a gutting machine. [CA 2237082](https://brevets-patents.ic.gc.ca/opic-cipo/cpd/fra/brevet/2237082/sommaire.html) holds many fish sizes in one tapered trough for deboning. Neither, as excerpted, uses fish sinking as a dryness signal. Published work shows the signal exists: [fish fillets can lose about half their thickness but only about a fifth of their length](https://www.researchgate.net/publication/230535931_Shrinkage_in_Fish_Muscle_During_Drying) during drying. The new step is a wall shape that turns this shrinkage into one size-independent reading.

## Competitive Landscape & Strategic Edge
The real competitor is the open drum with wire mesh, which is cheap, familiar and already paid for. Improved kilns compete with it as whole replacements, so the trader risks several days' cash before seeing any benefit. Moisture meters add batteries, calibration and a separate task. The blind spot is that developers have treated the oven as the product and dryness as a skill to be taught. Here the fish holder is the product and also shows the dryness. A trader can hang one trough beside her usual mesh, over the same fire, and compare the two results in a single batch. That side-by-side trial is meant to build trust without a demonstration programme.

## Core Concept
**Unit and use.** One trough is the complete saleable unit. It has five parts, all from ordinary stock:
- **Ribs:** 3 mm mild-steel wire, bent on a template and spaced 45 mm apart along four lengthwise rods.
- **Keel:** a folded 0.5 mm uncoated steel sheet outside the lower ribs, sloped about 3° to a drip can.
- **End plates:** about 270 mm tall, with hooks that hang on two bars laid across the oven mouth.
- **Follower bar:** 25 × 3 mm flat steel, about 0.35 kg, guided loosely by a slotted post at each end.
- **Slider:** a spring-wire friction loop on each post, carrying a metal strip with one notch.

The trader lays gutted fish belly-down and nose-to-tail, drops the bar on top, and pushes each slider down to the bar. The fire and her usual cover stay the same. When the bar reaches the notch, the fish is soft-smoked for quick sale. When it reaches the strip's lower end, the fish is dry enough to keep. If the two ends differ, the smaller drop counts.

**Why one mark fits every fish.** The gradient-index principle is applied to geometry. In a straight V, a large fish sinks farther than a small one for the same percentage shrinkage. Here the walls follow a graded flare. Take a fish of half-thickness *a* and half-depth *κa*, where *κ* is its depth-to-thickness ratio. The wall is shaped so the top of the fish sits at:

Z = ℓ ln(a/a₀)

If thickness and depth both shrink to a fraction *r* of their starting values, the drop is:

ΔZ = ℓ ln(1/r)

Starting size cancels out, much as equal distances on a slide rule represent equal ratios. With ℓ = 150 mm, r = 0.85 gives a 24 mm drop (about one finger) and r = 0.72 gives 49 mm (about two to three fingers). These *r* values are design estimates for whole, skin-on fish. The manufacturer must replace them with measured values before cutting strips. The trader never calibrates anything.

**Wall profile.** Treat the fish cross-section as an ellipse. The wall is the outer envelope of all such ellipses with their tops on the curve above:

- sin θ = −κa / (ℓ − κa)
- half-width x = a cos θ
- height z = ℓ ln(a/a₀) − κa + κa sin θ

For ℓ = 150 mm, κ = 1.4 and a₀ = 10 mm, the template points are:

| Fish thickness 2a (mm) | Half-width x (mm) | Wall contact z (mm) | Fish top Z (mm) |
|---|---|---|---|
| 14 | 7.0 | −64 | −54 |
| 20 | 9.9 | −15 | 0 |
| 30 | 14.8 | 36 | 61 |
| 40 | 19.5 | 70 | 104 |
| 50 | 23.8 | 92 | 137 |
| 60 | 27.6 | 106 | 165 |
| 70 | 30.6 | 115 | 188 |

A smooth curve through these points is cut once in plywood or steel and used as the bending jig. The working range is fresh fish 20–70 mm thick. The lower part of the curve receives fish after they shrink. Deep-bodied fish such as tilapia (κ ≈ 2.2) in this profile would drop roughly 5–7 mm too far near the dry mark. They need either a longer strip or a trough drawn with their own κ and a larger ℓ.

**Why the bar errs toward caution.** The bar rests on the highest fish, which in a batch of similar body shape are the thickest. Internal drying time rises roughly with thickness squared, so these are normally the last to dry. The bar cannot fall below any fish that is still standing high. A reading error of 5 mm corresponds to about 3% in thickness ratio. The bar's weight also helps shrunken fish reseat. Walls this steep can grip by friction and skin can stick, so the trader taps the bar once before reading it.

**Graded gas flow.** The keel is solid below z = −15 mm. Above that, punched holes give about 10% open area up to z = 20 mm, 25% up to 45 mm and 45% up to 70 mm. Beyond 70 mm there are only open ribs. A fresh 40 mm fish spans roughly z = 48–104 mm, mostly in open flow. At r = 0.72 it spans roughly 14–55 mm, inside the partly shielded zone. Fish therefore get strong flow while wet and gentler flow as they approach dryness, with no damper to adjust. Thin fish start low and get the gentler flow they need. This slows overdrying but does not stop it, so finished fish must still be removed.

**Fat and fire.** The keel catches most dripping fat before it reaches the embers, removing one source of soot and polycyclic aromatic hydrocarbons (PAHs). It should hang at least 400 mm above the embers and clear of flames. Troughs sit at 75 mm pitch, leaving about 36 mm between keels at their widest for rising gas. A 570 mm drum takes seven troughs in three lengths (about 530, 450 and 320 mm). A 1.2 × 0.6 m oven takes sixteen at 550 mm. On ovens with fixed mesh, the troughs stand on the mesh inside a sheet or clay skirt.

**Optional embodiment.** The descending bar could lower a flap that chokes the draft when fish are dry. This would make shut-off automatic, but a choked fire produces more carbon monoxide and tar. It should be tested only outdoors and is not part of the primary design.

## Physics & Logical Feasibility
Drying 10 kg of fish from 75% to 15% moisture leaves about 2.9 kg and removes 7.1 kg of water. At about 2.5 MJ/kg, that takes 18 MJ. With wood at 15 MJ/kg and an assumed 10–15% efficiency, fuel use is about 8–12 kg. The trough does not change this energy requirement. Any fuel saving would come from opening the cover less often.

A 300 mm ember bed at about 900 K sends roughly 3 kW/m² to a surface 500 mm above it. Spread over the keel's steep sides, this should hold the metal roughly 15–30 K above gas temperature, or about 105–120°C in 90°C gas. That estimate is well below fat-charring temperatures. The critical assumption is that thickness and depth shrink in similar, repeatable proportions for a given species and preparation.

## Implementation Readiness & Key Constraints
Every part uses existing stock and small-workshop skills: bending, punching, folding and spot or arc welding. Suggested stages, as planning estimates:

1. **Months 0–6:** Weigh and measure fish of three or four species through full drying. Test whether bar drop predicts mass loss across sizes.
2. **Months 6–12:** Fix strip lengths, keel holes and rib spacing. Measure PAHs, water activity and breakage against ordinary mesh.
3. **Months 12–24:** Sell, rather than give, single troughs to traders. Track use at 3, 6 and 12 months.

Estimated total cost is $120,000–180,000, under the $250,000 ceiling. The project should stop or redesign if stage 1 cannot separate under-dried from dry fish. The main dependency is shrinkage data for whole, gutted fish, because much published work uses fillets.

## Utility & Purpose
The trough targets losses that occur at the fire: thin fish burned, thick fish left damp and later moulding, and fish broken during turning. It addresses each named friction directly. Cost is split into single-trough purchases. Trading practice stays intact because the oven, fuel, cover and working hours do not change. Trust comes from a visible sign that trader and buyer can both check. Fish can travel to a nearby buyer in the trough, with bar and slider still showing the drop. The first users would be women processors and small traders handling catfish, mackerel, sardinella and similar round-bodied fish.

## Potential Applications & Impact
The same profile could serve solar tent dryers and salted-fish racks, where dryness is also judged by hand. With a new template and strip, it could suit other foods that shrink predictably, such as sausages, peppers, bananas or cassava pieces. Researchers could use it as a cheap, power-free record of drying progress in field trials.

The wider effect may be a shared physical language for dryness. If "one finger" and "bar at the bottom" become common terms, buyers could pay more for fish that will keep, which rewards good drying without inspectors. Urban healthcare offers a parallel: a peak-flow meter's sliding marker lets untrained people read a result at a glance. The long-term contribution is a general rule for building size-independent shrinkage gauges into ordinary food holders.

## Market/Adoption Feasibility (If Applicable)
A 550 mm trough uses about 1.2 kg of steel. Estimated workshop cost is $3–5, or roughly $21–35 for a drum set; local quotes are needed. As an illustration, if 10 kg of fresh fish costs $20 and the troughs cut losses by 10 percentage points, a set recovers $2 per batch and pays back in about 11–18 batches. Actual savings are unknown until trials. Local welders can copy the design from one template, and open publication lets them do so freely. Upkeep is limited to emptying the drip can and burning tar off over the fire. The main barrier is capacity, since traders will reject anything that cuts daily output.

## Risk & Counterarguments
The strongest objection is that fish may not shrink consistently. A dry crust can stall shrinkage, which delays the signal. Belly collapse can drop the bar early, which is the more dangerous error. Gutting and species-specific strips reduce this risk but do not remove it. Capacity is roughly equal to one flat layer in rectangular ovens and probably lower in round drums. Curled catfish and tiny fish such as anchovies do not fit and still need mesh. Insects and rewetting after sale are only indirectly reduced, so the trough alone should not be credited with eliminating the full 30–40% loss. The dry mark is a process guide, not a food-safety certificate, and coated or galvanised scrap must be avoided.

## Open Questions & Future Research Directions
- How repeatable is whole-fish shrinkage across species, fat content, season and freshness?
- Does bar drop track water activity closely enough to predict mould-free storage?
- How much do the graded holes reduce overdrying compared with open ribs?
- Can overlapping tails or two trough tiers raise drum capacity without uneven drying?
- Do buyers value the visible bar, and could dishonest sellers reset the slider?
- Could a small market gauge compare the bony head with the shrunken body, removing the need for a starting mark?
- Do traders still use the troughs after a year without outside support?

## Novelty Threshold Justification
**Classification: Medium Novelty**, a cross-domain synthesis with a specific new mechanism. The closest prior art found is US4630335A (upright fish between flared walls) and CA 2237082 (one tapered trough for many sizes). Both concern fish processing before smoking. [US8851063B1](https://patents.google.com/patent/US8851063B1/en) uses lid height to control smoker venting, but not to sense food. The new elements are the ellipse-envelope logarithmic wall that makes sinking independent of fish size, the follower bar and marker that read it, and the graded openings that shift drying fish into gentler flow. Three searches, reviewed as excerpts, cannot prove absence. Contact grills that track food thickness deserve a fuller check.

## References & Prior Art Checks
- NSPRI smoking kiln (from the problem brief)
- Chorkor oven and FAO-Thiaroye technique (from recall, not searched)
- [Shrinkage in Fish Muscle During Drying](https://www.researchgate.net/publication/230535931_Shrinkage_in_Fish_Muscle_During_Drying)
- [Agyei, 2025, catfish drying](https://doi.org/10.1155/jfpp/2179898): excerpts report variable thickness behaviour, supporting the calibration caution

**Prior art searched:**
1. "patent fish smoking or drying rack V-shaped tapered trough holds fish upright belly down, fish settles lower as it shrinks, indicates dryness"
   - Top results used: [US4630335A](https://patents.google.com/patent/US4630335A/en), [CA 2237082](https://brevets-patents.ic.gc.ca/opic-cipo/cpd/fra/brevet/2237082/sommaire.html)
2. "drying endpoint indicator using product shrinkage thickness mechanical gauge follower food drying fish meat moisture content displacement logarithmic taper"
   - Top results used: the two drying papers above
3. "patent dryer or smoker weight-bearing lid or plate rests on food and descends as product shrinks, position marker shows doneness or dryness, curved flared cradle independent of product size"
   - Top result used: [US8851063B1](https://patents.google.com/patent/US8851063B1/en); no direct match found

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/flared-fish-trough-with-a-sinking-bar-that-shows-traders-when-smoked-fish-is-dry-enough-to-keep)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-flared-fish-trough-with-a-sinking-bar-that-shows-traders-when-smoked-fish-is-dry-enough-to-keep)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-flared-fish-trough-with-a-sinking-bar-that-shows-traders-when-smoked-fish-is-dry-enough-to-keep)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Flared-Fish-Trough-with-a-Sinking-Bar-That-Shows-Traders-When-Smoked-Fish-Is-Dry-Enough-to-Keep.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Flared-Fish-Trough-with-a-Sinking-Bar-That-Shows-Traders-When-Smoked-F.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Flared-Fish-Trough-with-a-Sinking-Bar-That-Shows-Traders-When-Smoked.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RLMJI9p-XOFAMTEGTdUyIVI7bznUB1dLXZM6RhaLvxQ)
- [View Implementation Guide on Arweave](https://arweave.net/_NXdCVGWzB5qOXh0sSgquP3MRuhEQNQ0AZFYlFR_zL8)

**Suggested Citation:**
> Unpatentable.org (2026). *Flared Fish Trough with a Sinking Bar That Shows Traders When Smoked Fish Is Dry Enough to Keep.* Defensive Publication Series.
> https://unpatentable.org/innovation/flared-fish-trough-with-a-sinking-bar-that-shows-traders-when-smoked-fish-is-dry-enough-to-keep

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Aquaculture",
  "published": "2026-12-25",
  "arweave_main_tx": "RLMJI9p-XOFAMTEGTdUyIVI7bznUB1dLXZM6RhaLvxQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "_NXdCVGWzB5qOXh0sSgquP3MRuhEQNQ0AZFYlFR_zL8",
  "value_unlocked": "$0.006B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
