# Graphdiyne: The First Non-Natural Two-Dimensional All-Carbon Allotrope Made by Chemical Coupling

- Date / date: 2026-12-11 13:17 (Asia/Shanghai)
- Field / field: Chemistry (Chemistry Prize track)
- Status / status: Open — formal statement, NOT proved

> Honesty boundary: This repository records a research survey of a topic "promising for a Nobel Prize this year." "Promising candidate" reflects public visibility and influence only; it is **not a prize prediction and does not claim original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` in `Topic.lean` does not represent a completed proof.

## Research Background

The carbon family has long been dominated by a small set of allotropes: natural graphite (sp²) and diamond (sp³), and the synthetic fullerenes (sp², Nobel Prize in Chemistry 1996), carbon nanotubes (sp²), and graphene (sp², Nobel Prize in Physics 2010, Geim and Novoselov). These materials are built almost entirely on a single hybridization state, whereas chemists have long sought an all-carbon two-dimensional network that combines sp and sp² hybridization and can be constructed by directed chemical methods.

In 2010, the group of Yuliang Li at the CAS Key Laboratory of Organic Solids, Institute of Chemistry, Chinese Academy of Sciences (Beijing National Laboratory for Molecular Sciences, BNLMS), published "Architecture of graphdiyne nanoscale films" in Chemical Communications (2010, 46, 3256–3258, DOI: 10.1039/B922733D). Using hexaethynylbenzene as the monomer, they carried out a cross-coupling (Glaser–Hay-type terminal-alkyne coupling) on the surface of copper foil, with the copper acting simultaneously as the growth substrate and as the copper catalyst. This produced a large-area continuous graphdiyne (GDY) film of about 3.61 cm²; a device measurement gave a conductivity of 2.516×10⁻⁴ S·m⁻¹, indicating semiconducting behavior. The paper was featured as a Showcase / Hot article by the journal.

Structurally, graphdiyne is a two-dimensional planar all-carbon network in which sp² benzene-ring nodes are linked by conjugated 1,3-butadiyne (diyne) bridges. Unlike sp²-only graphene, it retains both the sp triple-bond skeleton and the sp² conjugated rings, and therefore carries intrinsic nanopores and a theoretically non-zero direct band gap. Early DFT-plus-Boltzmann-transport predictions place a direct band gap of about 0.46 eV and an expected room-temperature in-plane electron mobility on the order of 10⁴–10⁵ cm²·V⁻¹·s⁻¹. This direction has **not yet received the Nobel Prize in Chemistry**.

## Production Process (Chemical Synthesis Route)

- **Monomer and substrate:** hexaethynylbenzene (a benzene ring bearing a terminal alkyne at all six positions) serves as the precursor; copper foil acts as both growth substrate and source of the copper catalyst for the Glaser–Hay coupling.
- **Film-forming reaction:** under an organic-base promoter and copper-containing conditions, terminal alkynes of neighboring molecules oxidatively couple into butadiyne (–C≡C–C≡C–) bridges, progressively cross-linking into a continuous two-dimensional network on the foil; the copper can be removed by etching.
- **Process challenges:** high crystallinity, controlled defect density, and large-area uniformity remain the core bottlenecks; later routes include modified Glaser–Hay, interfacial growth, solution-phase powder polymerization, and substrate transfer.
- **Verifiable metrics:** conductivity (the 2010 film at ~2.516×10⁻⁴ S·m⁻¹), FT-IR/Raman diyne fingerprint peaks, XRD/SAED layered order, and AFM thickness/morphology.

## Application Scenarios

- **Energy storage:** anode for lithium-/sodium-ion batteries (N-, P-, As-doped graphdiyne is reported for high lithium storage), as well as lithium-metal anode scaffolds and interfaces.
- **Catalysis and photocatalysis:** as a metal-free electron-transport layer or co-catalyst enhancing the photocatalytic activity of semiconductors such as TiO₂, and as a carbon support for electrocatalysis (hydrogen evolution, CO₂ reduction, etc.).
- **Semiconductors and optoelectronics:** the theoretical band gap and high mobility suggest a potential two-dimensional semiconductor, transparent conductor, and flexible-electronics material.
- **Separation and adsorption:** intrinsic nanopores enable molecular sieving and gas adsorption.

## Open Problem

This is a materials-chemistry topic; its core open statement can be expressed as:

> Can a scalable, highly crystalline, defect-controlled chemical synthesis of graphdiyne (and related sp/sp² carbon allotropes) be developed, stably delivering in repeatable experiments the theoretically predicted band gap, mobility, and macroscopic conductivity — thereby moving "the first chemically synthesized non-natural two-dimensional carbon material" from a laboratory film toward a device-ready, mass-producible material system?

This question sits at the intersection of synthetic chemistry and materials characterization. This repository provides no proof; the placeholder `sorry` in `Topic.lean` marks it as an open goal.

## Expected Contribution

- Trace the monomer–coupling–film route and structural features of the first chemical synthesis of graphdiyne (Li G., Li Y. et al., 2010).
- Record the evidence basis for its theoretical electronic structure (~0.46 eV direct gap, high-mobility prediction) and its applications in energy storage, catalysis, and semiconductors.
- Clarify the conceptual boundary between graphdiyne (all-carbon sp/sp² network) and graphene (sp²), fullerenes/carbon nanotubes, and MOF/COF organic–metal/covalent frameworks.

## Limitations and Risks

- The 2010 film was polycrystalline and low-order; the measured conductivity is far from the theoretical mobility, and single-crystal, large-area high-quality synthesis remains non-generalized.
- Theoretical band gap/mobility vary with sample, measurement, and model; reported values are dispersed and should not be quoted as fixed material parameters.
- Most applications (storage, catalysis, optoelectronics) remain at the laboratory-demonstration stage without mature mass production or industrial validation.
- Whether this direction will be nominated for, or receive, the Nobel Prize in Chemistry cannot be verified (nominations are confidential); this repository makes no prize prediction, and its major-award backing (Citation Laureates / Breakthrough Prize, etc.) is currently limited.
- This repository is an open-problem stub; the cloud has no Lean toolchain or Mathlib, and `candidateStatement` is a placeholder, not a formalized theorem.

## References

1. Li G., Li Y., Liu H., Guo Y., Li Y., Zhu D., "Architecture of graphdiyne nanoscale films", Chemical Communications 46, 3256–3258 (2010), DOI: 10.1039/B922733D (RSC article page with authors, affiliation and abstract): https://pubs.rsc.org/en/Content/ArticleLanding/2010/CC/B922733D
2. Institute of Chemistry, CAS, "The Institute of Chemistry successfully synthesizes a new carbon allotrope — graphdiyne" (hexaethynylbenzene copper-foil coupling, 3.61 cm² film, semiconducting properties and prospects): http://www.iccas.ac.cn/news/kyjz/202307/t20230726_6835130.html
3. "Excellent Anode Performance of N-, P-, and As-Doped Graphdiynes for Lithium-Ion Batteries", ACS Omega (includes the 0.46 eV gap and 10⁵-order-mobility theoretical recap): https://pubs.acs.org/doi/full/10.1021/acsomega.3c04605
4. Graphdiyne: synthesis, properties, and applications (review on structure, band gap and applications): http://jinzhanggroup.pku.edu.cn/publications/254.pdf
5. Official announcement of the 2026 Nobel Prize in Chemistry (Kagan / Soai, non-linear effects and autocatalysis in asymmetric synthesis; avoidance reference): https://www.nobelprize.org/prizes/chemistry/2026/press-release/

## Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # English abstract, line-aligned with the Chinese
├── Topic.lean       # Lean 4 open-problem stub (sorry is an open goal, not a proof)
├── lakefile.toml    # Lake config, lean_lib name NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## License

Released under Apache-2.0; content is a compilation of public sources and does not represent the position of any institution.
