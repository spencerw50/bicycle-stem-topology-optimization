# bicycle-stem-topology-optimization
# Structural Design Optimization for Metal Additive Manufacturing (DFAM)

Capstone project for the **Build Fellowship — Structural Design Optimization for Metal Additive Manufacturing** program (completed August 24, 2026)[cite: 15, 16]. This project models, structurally analyzes, and topology-optimizes a lightweight bicycle stem for metal additive manufacturing[cite: 16, 17, 20].

📄 **Full Presentation Deck:** [`Spencer W. final presentation structural design optimization fellowship.pdf`](./Spencer%20W.%20final%20presentation%20structural%20design%20optimization%20fellowship.pdf) *(update filename if different in your repo)*

---

## Key Results Summary

* **Mass Reduction:** Reduced stem mass from **260.463 g** to **149.655 g** (**110.808 g** / **42.54%** weight savings)[cite: 25].
* **Manufacturing Cost Savings:** Reduced single-unit Protolabs DMLS (`AlSi10Mg`) quote from **$1,391.50** to **$1,230.77**, saving **$160.73 per part**.
* **Baseline Structural Performance:** Across initial extreme load cases (1,600 N downward hard landing, ±500 N vertical handlebar twist, 900 N lateral pull, and 900 N upward pull), `AlSi10Mg` achieved a minimum safety factor of **4.636** (vs. **3.129** for 316L stainless steel and **17.244** for Ti6Al4V) while offering the best cost-to-strength ratio[cite: 19].
* **Final Split-Clamp Load Envelope:** Achieved a peak von Mises stress of **181.9 MPa** (`1.819e+02 MPa`) and a minimum factor of safety of **1.6** under the 1,600 N downward hard-landing load case with simulated M5 fasteners at 5 N·m torque[cite: 24, 25].

---

## Design & Engineering Workflow

1. **Baseline CAD & Geometry (`Fusion 360`):**
   * Modeled a 90 mm stem with a **6°** angular offset, **31.8 mm** handlebar clamp diameter, and **28.6 mm** steerer tube clamp diameter, inspired by the Ritchey Classic C220 84D stem and designed around M5 clamp bolts[cite: 17].
2. **Material Trade-Off & FEA (`Altair Inspire`):**
   * Evaluated **AlSi10Mg**, **316L Stainless Steel**, and **Ti6Al4V** under extreme rider load cases with the steerer clamp fixed, selecting **AlSi10Mg** for its strength-to-cost balance[cite: 19].
3. **Topology Optimization & PolyNURBS Reconstruction:**
   * Ran mass-minimization topology optimization in `AlSi10Mg` with a **3 mm** minimum thickness constraint across extreme load cases, followed by **PolyNURBS** surface fitting and Boolean combination with clamp partitions[cite: 20, 21].
   * Re-modeled steerer clamp bolt supports (stiffness optimization retaining 35% build space; simulated 5,000 N bolt-hole loads) and split the handlebar clamp with two **2 mm** slots, edge fillets, and flattened fastener seating faces[cite: 22, 23].
4. **Printability & Cost Analysis:**
   * Evaluated SLM/DMLS build orientation, recoater clearance, and print displacement/failure metrics in `Altair Inspire`, noting that clamp geometry and build-plate orientation/support blocking are key areas for further refinement[cite: 27, 28, 29, 30].

---

## Tools & Materials
* **CAD & Simulation:** Autodesk Fusion 360, Altair Inspire (FEA, Topology Optimization, PolyNURBS, Print Layout/Simulation)[cite: 17, 20, 21, 27]
* **Target Material & Process:** Aluminum `AlSi10Mg` via Selective Laser Melting (SLM) / Direct Metal Laser Sintering (DMLS)[cite: 20, 27]

---

## Future Work
* Refine handlebar and steerer tube clamp geometries to raise the minimum safety factor under hard-landing loads[cite: 25].
* Further optimize build-plate orientation, support blocking, and stem-body mass distribution (currently ~18–22 g heavier than the reference Ritchey stem)[cite: 25, 28].
