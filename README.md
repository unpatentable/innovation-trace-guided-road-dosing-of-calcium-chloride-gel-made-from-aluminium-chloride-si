# Trace-Guided Road Dosing of Calcium Chloride Gel Made from Aluminium Chloride Side Streams

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Green Chemistry](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=green-chemistry)

---

### Why We Invented This Technology
Docket: open problem #12273 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Aqueous aluminium chloride side streams often depend on one outlet, and neutralising them normally ends in costly filtration. This concept removes the filter. Limestone fines and a little lime convert the whole stream into one pumpable product: aluminium hydroxide gel holding roughly 30% calcium chloride brine. The product is sprayed on nearby gravel, haul and forest roads. Dosing is stigmergic. Chloride-bearing surface stays visibly damp and dark, while depleted surface turns pale. Any passing vehicle fitted with a simple reflectance gate therefore reads the trace left by earlier vehicles and doses only pale segments. No central schedule or map is needed. A pilot of about 3,000 t/year is estimated at under $50,000.

## Background & Prior Work
Aluminium chloride liquor is conventionally sold for water treatment. A Norwegian regulator's page on [Elkem Bremanger](https://www.miljodirektoratet.no/hoeringer/2023/januar-2023/elkem-bremanger-soker-om-tillatelse-til-oppstart-av-pilotprosjekt-og-okte-utslippsgrenser-til-sjo/) documents such a stream, with weak demand sending some material to hazardous-waste landfill. The page also describes a proposed Al(OH)₃ pilot. The neutralisation chemistry is established: [US4105579A](https://patents.google.com/patent/US4105579A/en) makes pharmaceutical aluminium hydroxide gel from aluminium salts and carbonates. Calcium chloride is a proven dust suppressant, as shown in a [Swedish field study](https://www.diva-portal.org/smash/get/diva2:309927/FULLTEXT01.pdf).

Three things differ here. The gel and brine are deliberately never separated. The gel is used as a chloride-holding road binder. The deliquescent residue itself acts as the shared memory that directs later dosing.

## Competitive Landscape & Strategic Edge
Competing outlets include water-treatment coagulants, crystallised hexahydrate, calcined alumina with acid recovery, and filtered aluminium hydroxide. Coagulants return the plant to the same market. The others need evaporation, corrosion-resistant furnaces or filter presses. Commercial calcium chloride suppliers ship brine or flake over long distances and sell it for scheduled blanket application. The blind spot is treating gel as a dewatering problem. On a gravel road, retained brine is the wanted ingredient, and unreacted limestone is simply more road fines. The strategic edge is local: a plant with nearby quarries, forestry or terminals can replace imported chloride using trucks already moving in both directions.

## Core Concept
**1. One-pot conversion without filtration.** The preferred feed is 20–28 wt% AlCl₃. Neutralisation has two stages:

- Stage A, about 75% of acidity: 2AlCl₃ + 3CaCO₃ + 3H₂O → 2Al(OH)₃ + 3CaCl₂ + 3CO₂
- Stage B, about 25% of acidity: 2AlCl₃ + 3Ca(OH)₂ → 2Al(OH)₃ + 3CaCl₂

The balance for 1,000 kg of 25% liquor (1.875 kmol Al) is:

| In | kg | Out | kg |
|---|---|---|---|
| Liquor | 1,000 | Water | 712 |
| CaCO₃ (pure basis) | 211 | CaCl₂ | 312 |
| Ca(OH)₂ | 52 | Al(OH)₃ | 146 |
| | | CO₂ (vented) | 93 |

The liquid phase is therefore about 30.5% CaCl₂, close to commercial brine strength, with no evaporation. Slurry yield is 1,170 kg containing about 12.5% aluminium hydroxide solids. A 20% feed gives about 24–25% brine. A 10% feed gives only about 12%, so weak liquor should first be concentrated with plant waste heat.

**2. Heat-balanced alkali split.** Limestone neutralisation of Al³⁺ is endothermic, by about +72 kJ/mol Al from standard formation enthalpies (gibbsite basis; amorphous gel will be somewhat higher). Limestone alone would cool this batch by nearly 40 K and could stall it. Lime is exothermic, at about −97 kJ/mol Al. The 75:25 split limits the net fall to about 16 K. Starting at 60 °C, the batch dips to around 30 °C and recovers to about 44 °C before ambient losses. Lime also completes the slow final pH rise.

**3. Batch procedure.** Use a 20 m³ fibre-reinforced plastic or polyethylene-lined tank, vented outdoors, with an agitator.

1. Assay aluminium, free acid, iron and trace metals. Reject off-specification liquor.
2. Charge about 12 m³ (15 t) at 50–60 °C, leaving 40% freeboard for foam.
3. Feed limestone fines smaller than 150 µm over 6–8 hours. CO₂ averages about 95 m³/h over 8 hours. Slow the feed if foam rises.
4. When gas evolution fades, titrate a sample and add the required lime over 1–2 hours.
5. Hold for 2 hours. Release only at a stable pH of 7.0–7.8 with dissolved aluminium below the permitted limit. Do not exceed pH 8.5, where soluble aluminate begins to form.
6. Shear through a recirculation pump. If the gel is too stiff to spray, dilute with 10–50% water and raise the dose proportionally.

One batch per day for 200 days treats 3,000 t/year. Duplicate tanks add capacity in equal steps.

**4. The road as shared memory.** CaCl₂ is deliquescent above roughly 30–35% relative humidity at 20–25 °C. Dosed surface therefore draws moisture and stays dark. Rain and traffic remove chloride, and the surface dries and turns pale. The dark trace says "leave" and the pale trace says "dose". The trace fades as rain leaches the road, much as a pheromone evaporates, so the signal follows actual loss, not a calendar. The gel is intended to slow this fading by filling pores and lengthening the brine's diffusion path. That benefit is a hypothesis to be tested, not a demonstrated result.

**5. Reading and writing the trace.** A shrouded, LED-lit camera at the front of the truck compares the road with a fixed grey card, which gives reflectance R. Calibration patches on each road material give R_dry and R_damp. The controller calculates:

D = (R − R_damp) / (R_dry − R_damp)

- **Dose** when D > 0.5, averaged over a 5 m segment.
- **Skip** when D ≤ 0.5.
- **Operate only** 24–48 hours or more after rain, at 40–75% relative humidity. Otherwise rain-wet or very dry conditions mask the signal.

At 15 km/h (4.2 m/s), a nozzle 6 m behind the camera must open 1.4 s after detection, less the valve lag. Off-the-shelf 12 V valves suit this interval. The nominal dose is 1.1 kg slurry/m², or about 0.3 kg CaCl₂/m². False darkness causes only a missed dose, which the next vehicle can correct.

**6. Preventing runaway dosing.** A segment that turns pale within 10 days of dosing is probably leaching or draining badly. The driver leaves a paint mark at the verge, and later vehicles skip it until drainage is repaired. Dated verge marks also enforce a limit of two doses per segment per season. This second trace is needed because the first signal alone would keep feeding a leak.

**7. Backhaul adapted from shipping.** Limestone trucks leave the plant carrying slurry instead of running empty. Translucent roadside totes show their own level, so any equipped vehicle with spare capacity refills the lowest one. The same stigmergic rule thus coordinates both road dosing and stock.

## Physics & Logical Feasibility
Mass closes at 1,263 kg in and 1,263 kg out per tonne of liquor. Chloride is conserved, moving from aluminium to calcium. A 30% CaCl₂ brine lies near its eutectic at about −50 °C, so slurry stored outdoors should not freeze in ordinary winters. The optical signal is sound because water films reduce the reflectance of mineral surfaces. It indicates chloride only after rainwater has dried, hence the weather window.

At two full doses per year, a 6 m road takes 3.6 t CaCl₂/km, equivalent to 11.5 t liquor/km. A 3,000 t/year unit needs about 260 km, and 10,000 t/year needs about 870 km. Critical assumptions are low trace-metal content, feed strength of at least 20%, and enough roads within short haul.

## Implementation Readiness & Key Constraints
All components exist. An estimated budget is:

- Used tank and agitator: $15,000
- Pumps and venting: $5,000
- Bolt-on spray rig: $8,000
- Camera and controller: $1,000
- Chemical, leaching, friction and aquatic-toxicity tests: $10,000
- Trial materials: $4,000
- Permits: $4,000

The total is $47,000, assuming a road owner supplies the truck.

Months 0–3 cover liquor assays, 20-litre batches and leaching columns. Months 4–9 cover permits and tank commissioning. Months 10–18 compare gel, plain brine and untreated sections on 2–5 km of road. The main constraints are regulatory acceptance as a product, gel pumpability and seasonal storage. Large winter stock is outside this budget. It would need customer tanks or covered lined ponds.

## Utility & Purpose
The source gains a second outlet that does not depend on coagulant demand. It can take a routine share of the stream, then expand by adding tanks if the current buyer withdraws. Early beneficiaries are the producing plant, quarry and mine operators, forest-road owners, ports with unpaved yards, and rural municipalities. Residents gain from less airborne road dust, and owners lose fewer fines from the running surface. Immediate use should begin on the plant's own yards and a neighbouring quarry, where access, drainage and monitoring are controlled. Local limestone screenings, often low in value, also become a useful input.

## Potential Applications & Impact
Beyond public gravel roads, the slurry could treat mine haul roads, timber terminals, construction access tracks and unpaved port yards. The reflectance gate also works with ordinary calcium or magnesium chloride brine, so road owners could adopt it before the by-product is approved. Iron-bearing liquor may be usable where metals tests pass, since iron hydroxide is a similar solid. It darkens the surface, however, and requires recalibration.

The wider contribution is a design rule: when a treatment leaves a readable, decaying residue, that residue can replace central scheduling. This could inform low-cost maintenance in places without digital asset systems. For by-product chemistry, the lesson is to look for uses that value a wet, unseparated mixture before paying to separate it.

## Market/Adoption Feasibility (If Applicable)
The following figures are planning estimates per tonne of 25% liquor. Costs are limestone $6, lime $12, operation $10 and short-haul delivery $14, totalling $42. The tonne contains 0.312 t CaCl₂. If conventional product costs $300 per contained tonne delivered and this product sells at a 40% discount, revenue is about $56, leaving a margin near $14. Break-even is about $135 per contained tonne. Storage, capital recovery and compliance would reduce that margin, although avoided disposal fees could increase it. Haul distance is decisive because most of the product is water. Adoption should start with one anchor customer that already buys chloride.

## Risk & Counterarguments
Failure points include gel too stiff to spray, slick surfaces in rain, vehicle corrosion and heavy metals in the liquor. Chloride can harm vegetation and freshwater; the [US Forest Service guide](https://www.fs.usda.gov/t-d/pubs/pdf/99771207.pdf) flags possible trout effects from about 400 ppm. Dissolved aluminium is also toxic to fish, so acidic liquor must never be applied directly to roads. Use setbacks from streams and wells, dose caps, pH release limits and runoff sampling. By-product, waste and chemical-registration rules may apply. Limestone releases 93 kg CO₂ per tonne of liquor. If the gel fails to retain chloride, the product still works as conventional CaCl₂ treatment, but with a weaker advantage.

## Open Questions & Future Research Directions
The first question is whether gel slows chloride loss. Matched columns should receive equal chloride as gel or plain brine, then 100 mm of simulated rain. A proposed go criterion is at least 25% lower chloride loss. Other priorities are slurry viscosity across 10–15% solids, wet skid resistance, trace-metal leaching, and reflectance calibration on different aggregates. Field trials should compare trace-guided dosing with blanket dosing for chloride used per dust reduction achieved. An optional embodiment could react partly neutralised liquor directly with a carbonate road surface, saving lime. It carries a real risk of acidic aluminium runoff and should remain confined to lined test plots.

## Novelty Threshold Justification
**Medium Novelty.** Limestone neutralisation, aluminium hydroxide gel, calcium chloride dust control and selective spraying are individually known. The closest chemistry found is US4105579A. The closest spraying result, [US9037304](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9037304), concerns patchy wetting for vehicle traction. The new combination is an unfiltered, heat-balanced gel–brine made from the side stream, whose own deliquescent darkness tells later vehicles where to dose, plus a second mark that stops repeated feeding of leaks. The searches found no disclosure of this combination. They were limited and returned excerpts, not full claims, so a professional freedom-to-operate review is still advisable.

## References & Prior Art Checks
- [US4105579A](https://patents.google.com/patent/US4105579A/en), aluminium hydroxide gels
- [US9037304](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9037304), fluid delivery system
- [Swedish gravel-road study](https://www.diva-portal.org/smash/get/diva2:309927/FULLTEXT01.pdf)
- [US Forest Service palliative guide](https://www.fs.usda.gov/t-d/pubs/pdf/99771207.pdf)
- [Elkem Bremanger hearing](https://www.miljodirektoratet.no/hoeringer/2023/januar-2023/elkem-bremanger-soker-om-tillatelse-til-oppstart-av-pilotprosjekt-og-okte-utslippsgrenser-til-sjo/)
- From recall: standard formation enthalpies; CaCl₂ deliquescence and eutectic data

**Prior art searched:**
1. "patent dust suppressant gravel road calcium chloride aluminum hydroxide gel slurry from aluminum chloride solution neutralized with limestone by-product". Used: US4105579A, Swedish study, Forest Service guide.
2. "patent water truck haul road selective spraying dust suppressant based on sensed road surface moisture reflectance camera previously treated segments calcium chloride residual". Used: US9037304.
3. "aqueous aluminium chloride side stream silicon plant Elkem Bremanger Silgrain by-product new uses calcium chloride leaching retention gel dust control unpaved road". Used: Elkem hearing page, Swedish study.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/trace-guided-road-dosing-of-calcium-chloride-gel-made-from-aluminium-chloride-side-streams)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-trace-guided-road-dosing-of-calcium-chloride-gel-made-from-aluminium-chloride-side-streams)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-trace-guided-road-dosing-of-calcium-chloride-gel-made-from-aluminium-chloride-side-streams)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Trace-Guided-Road-Dosing-of-Calcium-Chloride-Gel-Made-from-Aluminium-Chloride-Side-Streams.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Trace-Guided-Road-Dosing-of-Calcium-Chloride-Gel-Made-from-Aluminium-C.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Trace-Guided-Road-Dosing-of-Calcium-Chloride-Gel-Made-from-Aluminium.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/PL0WuO5N_hF-6nrU4cyabkpZ0BZ264f3v-JRvg3EtrY)
- [View Implementation Guide on Arweave](https://arweave.net/V1AZ6XYRoKu2VdXWm1Y5PEw_cTrGwaxMnokrsHEoCTA)

**Suggested Citation:**
> Unpatentable.org (2026). *Trace-Guided Road Dosing of Calcium Chloride Gel Made from Aluminium Chloride Side Streams.* Defensive Publication Series.
> https://unpatentable.org/innovation/trace-guided-road-dosing-of-calcium-chloride-gel-made-from-aluminium-chloride-side-streams

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Green Chemistry",
  "published": "2026-12-26",
  "arweave_main_tx": "PL0WuO5N_hF-6nrU4cyabkpZ0BZ264f3v-JRvg3EtrY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "V1AZ6XYRoKu2VdXWm1Y5PEw_cTrGwaxMnokrsHEoCTA",
  "value_unlocked": "$0.33B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
