# Study Data and Evaluation Protocols

[Protocol JSON](../data/protocol-register.json) · [Protocol CSV](../data/protocol-register.csv) · [Comparison designs](../data/comparison-designs.json)

## Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model

[Paper](https://www.mdpi.com/2075-5309/16/12/2348)

Footprint mask and functional-area proportions → Semantic layouts and layered DXF

Ten test projects excluded from training; within-distribution target domain

Joint success uses area<6%,boundary>90%,connectivity>80%; four candidates selected from 200 per project for expert review.

**Budget.** 500 epochs, batch 4,RTX 3090

## FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design

[Paper](https://arxiv.org/abs/2609.36064)

Building massing encoded in a DSL → Labelled geometric spaces

Separate synthetic/OSM evaluations; human 100=50+50

Human uncertainty clusters votes by prompt; fourplan candidates perannotation task and reward normalization are distinct protocol elements.

**Budget.** Three post-training seeds and five evaluation seeds; frontier API baselines one run

## CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

[Paper](https://arxiv.org/abs/2612.05197)

Starting plan, active requirements, and one edit → Revised plan with retained compatible requirements

Source/building identifiers separate retrieval and evaluation; 20/180 memory partition

Acceptability=(request+retention+2*geometry)/4; usability separate; Table 2 uses 200 cases, Table 3 uses 20 held-out tests per dataset.

**Budget.** Same edit and workflow interfaces; cross-task checkpoints 0/60/120/180

## An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations

[Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

Residential brief and structured municipal rules → SVG room geometry

Studio–3 BHK; reference inputs and native graph-conditioned results separate

Cumulative ablations establish order-conditioned increments; broader rule portability requires separate tests.

**Budget.** Backbone comparison:8192 tokens per invocation, 3 refinements; general procedure cap 3–5

## AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing

[Paper](https://www.mdpi.com/2075-5309/16/13/2502)

Apartment geometry and fixed structural/opening elements → Generated plans and criterion scores

Selected generated output versus human reference per unit

Scores describe selected cases; retain selection and correction effort.

**Budget.** Selection from 2–3 variants per unit; default size controls

[Dataset and metric overview](benchmarks.md)


## C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model

[Paper](https://ieeexplore.ieee.org/document/11582704/)

The RPLAN evaluation addresses geometric violations, spatial compatibility and generated quality. Projection location, final intersections and inference budget define paired comparisons.

**Comparison.** Fix the denoiser and conditions; compare stepwise projection, final-only projection and raw outputs for boundary, area, intersection, compatibility and valid-candidate runtime.

## A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes

[Paper](https://doi.org/10.1080/17452007.2026.2651208)

The RPLAN proof of concept uses realism-oriented evaluation and workflow demonstration. Graph relations, vector geometry and BIM objects have their own validity tests.

**Comparison.** Fix input graphs and retain vectors, room boundaries and Revit objects; compare adjacency, openings and edit retention after each conversion, recording repair effort.

## Gradient-based representation for open-plan residential layout generation with architectural evaluation

[Paper](https://doi.org/10.1016/j.foar.2026.07.013)

Orthogonal and non-orthogonal conditions are compared through fragmentation, integration and common/private hierarchy. Vectorization thresholds and component realization are evaluation factors.

**Comparison.** Match generator, data and geometry for discrete labels versus continuous fields; vary vectorization thresholds and measure fragmentation, accessibility and spatial hierarchy.

## A visual privacy-aware plan layout generation framework

[Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

At 256×512 pixels, boundary/wall/entrance inputs map to functional furnishing zones; training uses 300 epochs and batch 1. Group sizes, augmentation and label provenance define comparison conditions.

**Comparison.** Split original projects before augmentation; match group sizes and training budgets, compare geometric privacy with independent expert ratings and test new entrances/boundaries.


## Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming

[Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

Thirty family scenarios cover 2–4 rooms and 65–137 m². The abstract reports OC 100%, RA 1.000, Adj 0.967 and PC 0.933 for open-space connectivity, room accessibility, adjacency and prompt compliance.

**Observed protocol.** Family briefs, room programs and area conditions → Feasible layouts and revised structured requirements

**Comparison design.** Fix briefs, solver time limits and language-model budgets; cross requirement structuring, MIP and conflict backtracking, measuring first-feasible time, individual requirements and revisions.

## Cascaded generative design framework for modular prefabricated buildings involving multi-performance response

[Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

Three prototypes have two, three and four bedrooms. Daylight, thermal comfort, age of air and energy are evaluated with both layout and envelope variables participating in the final changes.

**Observed protocol.** Standard dimensions, room adjacency and physical design variables → Modular plans and multi-objective candidate portfolios

**Comparison design.** First vary layouts with weather, operation and materials fixed, then add window and envelope variables. Match high-fidelity simulation calls for surrogate-assisted versus original search and retain objective-wise Pareto sets.

## HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes

[Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

The arXiv v1 floorplan experiment samples 500 outputs and reports 87.7% graph validity, plus typed/untyped graph diversity over 1–10 rooms. Its 24-person floorplan ranking and 30-person furnishing study address separate tasks.

**Observed protocol.** Boundaries, programs, positional/adjacency and opening requirements → K-D trees, opening attachments and derived geometry

**Comparison design.** Match training projects, prompts and sampling budgets for K-D trees versus room polygons. Measure coverage, overlap, door connectivity and both graph-diversity definitions; evaluate floorplan and furnishing stages separately.

## Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach

[Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

Repeated experiments cover 1,000, 1,400 and 1,800 m² capacity scenarios. Five feasible alternatives enter the 1,400 m² ranking; a changed developer unit-mix target shifts preference from A2 to A3.

**Observed protocol.** Capacity, encoded Vietnamese rules, unit mix and preferences → Feasible floor portfolios and preference rankings

**Comparison design.** Retain a fixed feasible portfolio while varying preference weights and unit-mix targets, measuring rank stability. Match evaluations for hybrid versus component searches and compare feasibility and solution coverage.

## A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning

[Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

Tell2Design experiments compare geometry and semantic alignment, with office and multi-apartment cases extending the input context. Retrieval, specialist planning, diagrams and diffusion occupy distinct transformation stages.

**Observed protocol.** Language, boundaries and optional reference layouts → Bubble diagrams, complete architectural plans and feedback

**Comparison design.** Fix the base model, precedent pool and total calls while crossing retrieval, specialist planning and feedback. Retain requirements, bubble diagrams and final geometry to measure stagewise constraint retention.

## Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement

[Paper](https://doi.org/10.1016/j.compind.2026.104527)

The multi-apartment task uses MSD-derived annotations with rule-assisted opening labels. Layout quality, room-type and opening-placement accuracy accompany encoded ADA/IBC access checks.

**Observed protocol.** Boundaries, structural walls, room masks, anchors and type lists → Layouts, openings, local revisions and IFC models

**Comparison design.** Hold room geometry fixed for learned versus rule-based openings, then fix opening conditions for local regeneration. Measure door connectivity, paths and clearances, retention outside edits, and geometry after IFC conversion.


## Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency

[Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

One educational/therapeutic reference graph has 55 spaces and 64 adjacencies. Each method uses 30 runs of 100 generations; mean final fitness is 0.751 for GA–SA and 0.472 for GA. Best-individual compliance is a separate statistic.

**Observed protocol.** 55 spaces,64 weighted adjacencies,area/width requirements → Candidate adjacency graphs and space attributes

**Comparison design.** Fix the reference graph and weight schedule; match evaluations for periodic versus stagnation-triggered local search. Report run distributions, best graphs and subsequent geometric realization separately.

## Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning

[Paper](https://doi.org/10.1007/s44223-026-00114-w)

Two hundred collected cases yield 149 original plans; augmentation produces three sets of 434 items. The application generates 120 block candidates. CNN probabilities classify precedent-source labels; functional, area and color-consistency checks occupy separate evaluation stages.

**Observed protocol.** Boundary,block,LoRA and ControlNet conditions → Selected blocks,detailed plans and stagewise scores

**Comparison design.** Split original projects before augmentation. Within a shared generation source, cross functional defects with valid examples, compare rule/CNN/architect selection and retain pre/post-selection coverage and edit effort.

## The application of a deep reinforcement learning method in performance-based building renovation

[Paper](https://doi.org/10.1093/jcde/qwag024)

One standard floor in a Hong Kong educational building has 25 rooms and six function types, with boundaries and function counts fixed. Table 3 reports PPO total annual load of 374,577.67 kWh and total flow distance of 89,868.00 m against the original and GA layouts.

**Observed protocol.** Fixed25-room geometry,function counts and activity model → Functional allocations and energy/flow evaluation

**Comparison design.** Fix room geometry, function counts and activity rules; match PPO/GA simulation calls and measure allocations, noise-adjacency proxies, center-distance proxies, energy and routed travel distances separately.

## Automated generation of housing layouts using graph-rules

[Paper](https://doi.org/10.1016/j.cag.2025.104506)

Examples cover 1BHK, 2BHK and 3BHK programmes with rectangular outer boundaries and potentially nonrectangular rooms. Manual customization participates in later boundary and room-shape changes.

**Observed protocol.** Rooms,required/prohibited adjacency and interior/exterior positions → Graphs and dimensioned rectangular/orthogonal plans

**Comparison design.** Match room lists, dimensions and allowed adjacencies; report enumerated-graph coverage, geometric realization rate, first-feasible time and manual revisions, grouped by constraint conflict.

## Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation

[Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

A merged pair of units in a 1987 Shanghai building tests four programmes. Programme 3 uses population 50 for 30 generations, reporting 23 Pareto alternatives and about 24.25 hours. Structural retention and local interventions define the renovation setting.

**Observed protocol.** Existing structure,service cores,room requirements and weather → Regenerated plans and daylight/energy Pareto alternatives

**Comparison design.** Fix structure, service cores, weather and operation; compare functional reassignment, boundary changes and local structural interventions, retaining demolition quantities, access, sDA and heating/cooling loads.

## Text-conditioned irregular floorplan generation via composable inpainting diffusion

[Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

The SwissDwellings-derived data use an 80/10/10 split. Acc counts a case as successful when more than half of its input conditions are realized. Full-model FID 5.84 and Acc 0.87 describe image distribution and success at that threshold.

**Observed protocol.** Structured text,partial graphs/sketches and boundary masks → Semantic plan images and extracted room-vector graphs

**Comparison design.** Cross text, graph, and sketch availability under fixed briefs; report per-condition satisfaction, protected-region preservation, and region-level conflicts.


## Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design

Publication / issue: 2026 · Conference: 2026-09-07/2026-09-11

[Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

A modular housing-reuse demonstration uses the existing Quarto Palazzo office building in Italy with a Portuguese RGEU rule configuration. Kitchen 6 m² and bathroom 3.5 m² are implemented study thresholds. Evaluation takes the form of interactive case demonstrations.

| Field | Study protocol |
| --- | --- |
| Task | Hierarchical parametric housing layouts with rule feedback |
| Input | Spatial relations,dimensions,containment and rule configuration |
| Output | Edited layouts and element-level rule feedback |
| Origin | Existing office-to-housing reuse case |
| Metrics | case rule feedback; element violation localization |
| Version/date | eCAADe2026Vol1pp101–110;conference2026-09-07/11 |

**Comparison design.** Fix the structural grid and rule version; vary area, openings and wheelchair-turning spaces separately and jointly. Measure feedback latency, rule triggers, revision counts and edit preservation for continuous versus end-stage checking.

## Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits

Publication / issue: 2026 · Conference: 2026-04-26/2026-05-02

[Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

The source corpus has 71,334 sequences, with training subsets of 500/1,000/2,000/5,000/10,000 pairs and fixed disjoint validation/test splits. Two reviewers adjudicate FPVI on ten outputs per condition at four training sizes through 5,000. SSIM saturation near 1,000 pairs applies to the fixed pix2pix architecture and training protocol.

| Field | Study protocol |
| --- | --- |
| Task | Direct/staged generation on grammar-consistent synthetic plans |
| Input | Parti or wall–door–window diagrams |
| Output | WDW and furnished floorplans |
| Origin | Ernst–Hong shape-grammar sequences |
| Train/validation/test | Five training sizes;fixed disjoint validation/test splits;shared indices across mappings |
| Metrics | SSIM mean/std; FPR; DPR; FPVI=0.8FPR+0.2DPR; epochs-to-best-validation |
| Budget | Adam lr2e-4 beta1=0.5;GAN BCE+L1(lambda100);batch4;maximum100epochs;validation-L1 early stopping patience10 |
| Version/date | CAADRIA2026Vol1pp519–528;conference2026-04-26/2026-05-02 |

**Comparison design.** Lock grammar, splits, rendering and optimization. Compare direct mapping, ground-truth wall–door–window input and predicted intermediate cascades across data sizes, retaining SSIM, FPR, DPR, FPVI, convergence epochs and total training cost.

## Automated Building Layout Generation and Evaluation through Stakeholder Values

First online: 2026-05-26 · Publication / issue: 2026-09-01

[Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

The publisher abstract reports hundreds of candidates with 90% uniqueness and case comparisons with human layouts. Physical indicators, stakeholder weights and value scores form three distinct layers; candidate uniqueness describes coverage, while performance indicators and preference ranking occupy distinct evaluation stages.

| Field | Study protocol |
| --- | --- |
| Task | Stakeholder-value-driven layout generation and selection |
| Input | Layout requirements and stakeholder weights |
| Output | Force-based candidates,performance indicators and value scores |
| Origin | Building-layout and human-reference cases in the study |
| Metrics | layout uniqueness; geometric indicators; stakeholder-weighted value scores |
| Version/date | Firstonline2026-05-26;print2026-09-01;32(3)04026022 |

**Comparison design.** Fix the candidate pool and geometric-indicator matrix, vary stakeholder weights and report rank changes, Pareto coverage and selection stability. In a separate experiment, change the generator and compare feasible-candidate coverage under the same preferences.

## A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary

First online: 2026-01-22 · Publication / issue: 2026-01-22

[Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

Housegan-Grid-derived graphs train wall-category prediction; mean test graph-reconstruction cross-entropy is 0.41. Illustrated generated cases have RAI above 50%; Fig. 2.8(8) has RAI 57% and REI 43%. The chapter was published in 2026 in the CDAC 2024 proceedings.

| Field | Study protocol |
| --- | --- |
| Task | Bubble-diagram/boundary/text to room-wall layouts |
| Input | Functional bubble diagrams,building boundary and language edits |
| Output | Grid wall categories and 3D room partitions |
| Origin | Housegan-Grid (derived from Housegan) |
| Metrics | wall-type reconstruction cross-entropy; Room Accessibility Index (RAI); Room Enclosure Index (REI) |
| Version/date | Firstonline2026-01-22;CDAC2024proceedings,pp19–30 |

**Comparison design.** Fix room programmes and boundaries; vary boundary complexity and edit instructions. Measure wall-category errors, room enclosure, door-route connectivity and changes to protected rooms, separating test reconstruction from new-layout generation.

## Single-Stage Graph-Based Floorplan Generation

First online: 2026-07-13 · Publication / issue: 2026-07-13

[Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

RPLAN uses a 74,000/3,000/3,000 split and 3,000 generated evaluation graphs. The 5M-parameter model has FID 19.14, versus 149.86 without alignment; GSDiff is 29M/FID 4.83. Disconnected-graph rates are 9.5%/18.2% and crossing-sample rates 36.6%/2.3% for this method/GSDiff.

| Field | Study protocol |
| --- | --- |
| Task | Joint wall-graph generation conditioned on junction count |
| Input | Wall-junction count and noisy graph |
| Output | Wall-junction coordinates,connections and room-type rendering |
| Origin | RPLAN;GSDiff graph preprocessing |
| Train/validation/test | 74000/3000/3000 |
| Metrics | FID; disconnected graph percent; crossing-sample percent; crossing penetration distance; seconds per sample; parameters |
| Budget | 6-layer GraphTransformer hidden256/8heads;1Mtraining steps,batch128,AdamWlr1e-3,weightdecay1e-4;RTX3090~72h;1000samplingsteps;timingbatch1 |
| Version/date | Publication2026-07-13;currentversion2026-07-24;IEEEAccess14pp111227–111239 |

**Comparison design.** Match node-count distributions, splits, rendering and sampling steps for joint versus staged generation. Report FID, connectivity, crossing severity, alignment error, memory and per-sample latency, retaining paired pre/post-repair outputs.


## Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit

Publication / issue: 2026-12-01

[Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

One Seoul apartment yields 48156 unique alternatives;23.32% improve all three objectives against its baseline. Objective priorities select different windows; daylight gains accompany reduced excessive exposure.

| Field | Study protocol |
| --- | --- |
| Task | Floorplan/window optimization under a fixed brief |
| Input | Three-bedroom apartment, window parameters and Seoul weather |
| Output | Candidate layouts and three performance objectives |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | annual energy use; thermal comfort; useful daylight illuminance; Pareto tradeoffs |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-12-01 |

**Scale.** 48156 unique evaluated alternatives; 1 Seoul apartment case

**Comparison design.** Compare room-only, window-only, and joint optimization with equal simulations; report valid-candidate yield and the three-objective Pareto front.

## FreeLayout: Free range multi-modal input to free form floorplan generation

Publication / issue: 2026-11

[Paper](https://doi.org/10.1016/j.aei.2026.105110)

SwissDwellings, MSD and RPLAN support full/sparse-input experiments, with hierarchical consistency, adjacency, boundaries and program semantics evaluated separately.

| Field | Study protocol |
| --- | --- |
| Task | Hierarchical generation from partial conditions |
| Input | Floor boundaries, text, relations and sketches |
| Output | Apartment segmentation and room layouts |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | constraint adherence; layout coherence; boundary adherence; sparse-input robustness |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-11 |

**Comparison design.** Fix the disclosed conditions and evaluate large-to-small consistency, local requirement satisfaction, and repair cost at each scale.

## Masked irregular layout planning from partial input with fused modalities

Publication / issue: 2026-10

[Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

The benchmark contains over 43000 apartments with irregular contexts. Post-alignment refines vectors into room polygons, providing paired raw/aligned evaluation stages.

| Field | Study protocol |
| --- | --- |
| Task | Irregular layouts from partial attributes |
| Input | Irregular boundaries and partial room attributes |
| Output | Room vectors and aligned polygons |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | semantic consistency; partial-condition adherence; polygon quality; decoding cost |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-10 |

**Scale.** >43000 apartment layouts; 6 modeled attribute types

**Comparison design.** Use shared masks and boundaries, varying missing regions systematically; report completion quality together with changes to the supplied geometry.

## Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings

Publication / issue: 2026-07

[Paper](https://doi.org/10.1016/j.autcon.2026.106878)

A historic-masonry reuse case demonstrates performance/cost tradeoffs among intervention strategies. Spatial alternatives, structural alternatives and their combinations remain distinct evaluation objects.

| Field | Study protocol |
| --- | --- |
| Task | Coordinated spatial/structural adaptive reuse |
| Input | Existing masonry, housing needs and intervention constraints |
| Output | Apartment allocations and structural interventions |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | static eccentricity; construction/demolition cost; spatial quality; intervention tradeoffs |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-07 |

**Comparison design.** Add a joint-search control under equal budgets and report spatial validity, structural objectives, intervention cost, and incompatible candidate pairings.

## A deep reinforcement learning-driven method for generating alternative architectural spatial layouts

Publication / issue: 2026-07-15

[Paper](https://doi.org/10.1016/j.jobe.2026.117198)

The residential case reports generation within 74 seconds after training. Generation latency, adaptation training and energy evaluation retain separate budgets.

| Field | Study protocol |
| --- | --- |
| Task | Room-agent goal-driven layouts |
| Input | Room brief and environmental conditions |
| Output | Multi-objective spatial alternatives |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | adjacency; orientation; energy objective; generation time; adaptation cost |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-07-15 |

**Scale.** 74 reported post-training generation seconds upper bound

**Comparison design.** Compare zero-update transfer, fixed-budget adaptation, and retraining, measuring retained brief conditions and independently simulated outcomes.

## Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow

First online: 2026-06-03 · Publication / issue: 2026-06-03

[Paper](https://doi.org/10.1007/s44223-026-00123-9)

Image translation uses 100 residential pairs at 256² for 500 epochs. An eight-person exploratory study compares two successive rounds; adjacency Jaccard, area deviation, privacy and center distances are separate scores.

| Field | Study protocol |
| --- | --- |
| Task | Symbolic adjacency feedback with image generation |
| Input | Adjacency matrices, privacy zones and sketches |
| Output | Layout images, rule feedback and user revisions |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | adjacency Jaccard; size deviation; privacy consistency; center-distance circulation proxy; task time |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First online: 2026-06-03 · Publication / issue: 2026-06-03 |

**Scale.** 100 paired residential images; 8 exploratory participants; 500 training epochs; 256 pixels per image side

**Comparison design.** Counterbalance task order and compare rules, generation, and their combination while checking matrix requirements after image and vector conversion.

## ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion

Publication / issue: 2026-06

[Paper](https://doi.org/10.1016/j.inffus.2025.104091)

Dialogue, initial layouts and edit regions jointly define iterative tasks. Track new requirements, compatible conditions and preserved regions per turn. The formal issue is June 2026.

| Field | Study protocol |
| --- | --- |
| Task | Language-interactive iterative vector generation |
| Input | Dialogue, initial plan and edit region |
| Output | Updated vector layout |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | text/layout alignment; local edit quality; condition preservation; interaction cost |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-06 |

**Comparison design.** Keep starting plans and edit sequences fixed, measuring requested-change success, preservation of earlier compatible requirements, and total dialogue cost.

## Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics

First online: 2026-02-22 · Publication / issue: 2026-05-01

[Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

With fixed contours/envelopes, the case reports up to 5.5% energy reduction, mainly from cooling. Editable spatial variables and load components define the result conditions.

| Field | Study protocol |
| --- | --- |
| Task | Thermal-zone topology optimization under fixed contours |
| Input | Mixed-use spaces and fixed envelopes |
| Output | Topology alternatives and simulated loads |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | energy use; cooling/heating components; Pareto performance; feature attribution |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First online: 2026-02-22 · Publication / issue: 2026-05-01 |

**Comparison design.** Compare topology-only and geometry-inclusive optimization under equal simulations, retaining annual and component loads and each permitted design variable.

## Deep learning and computer vision for small residential space layout generation and quantitative evaluation

Publication / issue: 2026-05-15

[Paper](https://doi.org/10.1016/j.jobe.2026.116144)

Drawing analysis covers 14373 plans; a 30 m² case supplies resident evaluation. Spearman 0.92 describes ranking correlation, with drawing and resident units kept separate.

| Field | Study protocol |
| --- | --- |
| Task | Quantitative evaluation of small-residential generation |
| Input | Small-residential plans, candidates and resident assessments |
| Output | Component scores and rankings |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | spatial openness; circulation; functional adaptation; Spearman rank correlation |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-05-15 |

**Scale.** 14373 analyzed floorplans; 30 m² in the resident-evaluation case

**Comparison design.** Hold out layouts and evaluators separately; fix the generator when comparing scoring models and report component correlations and worst-group outcomes.

## Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning

Publication / issue: 2026-04

[Paper](https://doi.org/10.1016/j.dibe.2026.100934)

The study examines reward design through geometric compliance, room connectivity, health-oriented habitability indicators and expert evaluation, retaining each spatial target separately.

| Field | Study protocol |
| --- | --- |
| Task | Controllable generation with health-oriented spatial rewards |
| Input | Residential constraints and spatial objectives |
| Output | Goal-driven residential layouts |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | geometric compliance; room connectivity; habitability proxies; expert evaluation |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-04 |

**Comparison design.** Ablate the reward components under fixed briefs and measure geometry, movement opportunities, and independent behavioural outcomes as separate stages.

## Floorplan Generation by Alternating Geometry and Semantics Optimization

First online: 2026-03-30 · Publication / issue: 2026-03-30

[Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

Geometry and semantic partitioning enter separate refinement steps, supporting matched-condition evaluation of diversity, shape and relations. First published March 30,2026.

| Field | Study protocol |
| --- | --- |
| Task | Alternating geometry/semantics optimization |
| Input | Boundary, topology or bubble graph |
| Output | Room boxes, semantic image and vector plan |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | layout diversity; geometric quality; topological consistency |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First online: 2026-03-30 · Publication / issue: 2026-03-30 |

**Comparison design.** Match correction budgets and compare fixed versus alternating semantic updates, measuring geometry, labels, relations, and repairs after each iteration.

## TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation

First arXiv: 2026-02-06 · First online: 2026-03-30 · Publication / issue: 2026-03-30

[Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

RPLAN and LIFULL evaluate hierarchical generation separately; abstract RPLAN FID1.84/MSE2.06 retain their definitions. First arXiv February 6 and formal online March 30,2026.

| Field | Study protocol |
| --- | --- |
| Task | Boundary-conditioned two-level vector generation |
| Input | Building boundary and entrance |
| Output | Semantic boxes and room polygons |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | FID; MSE; vector geometry; topological consistency |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First arXiv: 2026-02-06 · First online: 2026-03-30 · Publication / issue: 2026-03-30 |

**Scale.** 2 codebook levels

**Comparison design.** Hold code capacity and sampling budget fixed, decomposing reconstruction, room placement, polygon shape, and joint-condition errors.

## HouseTune: Two-Stage Floorplan Generation with LLM Assistance

First arXiv: 2024-11-19 · Publication / issue: 2026

[Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

The formal AAAI paper uses GPT-4o to extract 10000 initial solutions, with six-room ablations. FID, graph-edit compatibility and IoU are separate; one/two-stage comparisons retain their own table context.

| Field | Study protocol |
| --- | --- |
| Task | Language initialization and diffusion refinement |
| Input | Language, prompt examples and initial layout |
| Output | Refined residential floorplan |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | FID/diversity; graph-edit compatibility; subjective realism; macro/micro IoU |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First arXiv: 2024-11-19 · Publication / issue: 2026 |

**Scale.** 10000 LLM-extracted initial solutions; 6 rooms in ablation task

**Comparison design.** Cross shared initial layouts with alternative refiners, then fix the refiner when comparing language models; report brief retention and end-to-end time.

## Residential-ECG: AI-driven one-step generation of low-energy residential floor plans

Publication / issue: 2026-02-01

[Paper](https://doi.org/10.1016/j.scs.2026.107134)

Prediction R², candidate-selection gains and generated-layout energy changes belong to different stages; retain original candidates, selected records and generated alternatives separately.

| Field | Study protocol |
| --- | --- |
| Task | Energy-conditioned one-step residential generation |
| Input | Residential layouts and energy conditions |
| Output | Energy-conditioned candidate plans |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | surrogate R²; candidate selection gain; generated-layout energy change |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | Publication / issue: 2026-02-01 |

**Comparison design.** Fix weather, schedules, and plan origins, then independently simulate random and optimized outputs while reporting offline and online costs.

## FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs

First online: 2026-01-29 · Publication / issue: 2026-01-29

[Paper](https://doi.org/10.3390/buildings16030558)

The method uses 7000/500/500 training/validation/test images, distinguishing semantic color coding from geometric augmentation. Visible-patch distribution and missing-region geometry shape reconstruction.

| Field | Study protocol |
| --- | --- |
| Task | Self-supervised completion of incomplete plan images |
| Input | Partially visible line/color plans |
| Output | Completed 2D plan images |
| Origin | Cases, drawings or layouts in the original study |
| Metrics | image reconstruction; visible-region preservation; mask-pattern sensitivity |
| Generalization | Retain reported tasks/cases; proposed project holdouts follow the comparison design |
| Grouping | Proposed grouping by source project, occupant and related drawings before augmentation or multi-turn tasks |
| Version/date | First online: 2026-01-29 · Publication / issue: 2026-01-29 |

**Scale.** 7000 training images; 500 validation images; 500 test images

**Comparison design.** Keep masks and visible information fixed, testing retained regions, reconstructed room connections, and the effect of different missing-area fractions.


## Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones

First online: 2025-12-23 · Publication / issue: 2026-01-15

[Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

One eight-storey office prototype is evaluated in five city climates, with heating and cooling loads reported separately. Fixed operation supports climate comparisons, followed by prototype holdout and re-simulation of SHAP-guided changes.

| Field | Study protocol |
| --- | --- |
| Task | Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones |
| Input | Grid/geometric constraints, office prototype and climate |
| Output | 3D spatial layouts and heating/cooling outcomes |
| Metrics | Heating load; Cooling load; Re-simulation; Climate/prototype transfer |
| Version/date | First online: 2025-12-23 · Publication / issue: 2026-01-15 |

**Scale.** 8 office prototype floors; 5 city climates

**Comparison design.** First vary weather with geometry and operation fixed, then hold out a building type and re-simulate SHAP-motivated spatial changes.

## Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity

First arXiv: 2026-02-02 · Publication / issue: 2026

[Paper](https://doi.org/10.14428/esann/2026.es2026-75)

Boundary adherence, FID and Diversity Score are reported under fixed boundaries, with comparisons by training duration and guidance. Held-out outlines test the influence of dataset priors on generated distributions.

| Field | Study protocol |
| --- | --- |
| Task | Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity |
| Input | Building boundaries and room conditions |
| Output | Conditional floorplan distributions |
| Metrics | Boundary adherence; FID; Diversity Score; Outline holdout |
| Version/date | First arXiv: 2026-02-02 · Publication / issue: 2026 |

**Comparison design.** Fix boundary and room conditions, sweep guidance strength, and jointly report validity, FID, diversity, and held-out-outline performance.

## CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation



[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

Centroids/sizes, complex room shapes, openings and 3D conversion receive stage-specific evaluation. Matched room counts and structural conditions support SASCH, codebook and latent-diffusion ablations with connectivity, geometry and edit-preservation metrics.

| Field | Study protocol |
| --- | --- |
| Task | CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation |
| Input | Scene graphs and structural images |
| Output | Large-scale room layouts and openings |
| Metrics | Semantic/connection agreement; FID; Geometry; Edit preservation |

**Comparison design.** Fix room counts and input information, comparing coupled and decoupled position/shape generation, then test geometric scale and conversion sensitivity.

## Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation

First arXiv: 2026-02-23 · Publication / issue: 2026-07

[Paper](https://doi.org/10.1109/tvcg.2026.3665422)

Topology, geometry and user control are evaluated for boundary-conditioned generation. Matched parameters, conditions and inference budgets support joint-versus-staged comparisons through dimensions, door connections, coverage and diversity.

| Field | Study protocol |
| --- | --- |
| Task | Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation |
| Input | Outer boundaries and topology/geometry conditions |
| Output | Controllable vector floorplans |
| Metrics | Topology; Geometry; Dimension error; Diversity |
| Version/date | First arXiv: 2026-02-23 · Publication / issue: 2026-07 |

**Comparison design.** Compare joint and staged models under shared parameter and inference budgets, decomposing errors by relation and geometric requirement.

## Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards

First arXiv: 2026-05-13 · Publication / issue: 2026-07

[Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

Area, dimensions, connectivity and overlap receive separate scores, alongside joint constraint success. Fixed sampling/filtering budgets separate SFT and verifiable-reward contributions, with complexity evaluated by room count.

| Field | Study protocol |
| --- | --- |
| Task | Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards |
| Input | Numerical room requirements and connectivity briefs |
| Output | Structured-text floorplans |
| Metrics | Numerical adherence; Connectivity; Overlap; Joint success |
| Version/date | First arXiv: 2026-05-13 · Publication / issue: 2026-07 |

**Comparison design.** Add rewards individually at fixed sampling budgets, reporting each condition, joint validity, raw-candidate yield, and post-selection outcomes.

## GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework

First arXiv: 2025-11-29

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

Functional evaluation, energy surrogates and generated candidates receive separate metrics. PDE regression agreement, training-set filtering, generated Rationality and delta-EUI are distinguished, followed by independent simulation of selected/random plans under matched candidate budgets.

| Field | Study protocol |
| --- | --- |
| Task | GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework |
| Input | Functional/performance requirements and layout conditions |
| Output | Performance-guided candidate floorplans |
| Metrics | Evaluator regression; Rationality; Delta EUI; Independent simulation |
| Version/date | First arXiv: 2025-11-29 |

**Comparison design.** Match opening treatment and candidate budgets, report energy/function Pareto curves, and independently simulate selected and random plans.

## LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation



[Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

The 3,517 PISF public-space plans and residential benchmarks receive separate evaluation. Corridor openness, room count and non-Manhattan geometry define groups under matched conditions/sampling, using BIoU, FID, connectivity and geometry.

| Field | Study protocol |
| --- | --- |
| Task | LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation |
| Input | Structural conditions and spatial-layout requirements |
| Output | Public indoor floorplans |
| Metrics | BIoU; FID; Connectivity; Geometry |

**Scale.** 3517 public indoor floorplans

**Comparison design.** Stratify by corridor openness, room count, and non-axis alignment, tracking connectivity and geometry under equal conditioning information.

## Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

First arXiv: 2026-03-12

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

Room-instance token understanding, generation and editing receive separate evaluations. Matched conditions/edit scopes support parsing, raw/postprocessed geometry and unchanged-instance preservation, grouped by text and completion tasks.

| Field | Study protocol |
| --- | --- |
| Task | Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans |
| Input | Room-instance tokens, images or text conditions |
| Output | Understanding outputs, layouts and local edits |
| Metrics | Parsing; Geometry before/after processing; Edit preservation |
| Version/date | First arXiv: 2026-03-12 |

**Comparison design.** Use shared room edits and completion masks; measure token interpretation, raw geometry, repaired geometry, and preservation of untouched instances.

## Unified Vector Floorplan Generation via Markup Representation

First arXiv: 2026-04-06

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

Boundaries, rooms and doors share a markup grammar for single-floor layouts. Unconditional, boundary, graph and completion tasks receive separate tests with matched visible attributes, covering variable-length parsing, relations and new condition combinations.

| Field | Study protocol |
| --- | --- |
| Task | Unified Vector Floorplan Generation via Markup Representation |
| Input | Boundary/room/door markup and partial conditions |
| Output | Variable-length vector floorplan sequences |
| Metrics | Parsing validity; Condition adherence; Topology; Geometry |
| Version/date | First arXiv: 2026-04-06 |

**Comparison design.** Match input attributes across tasks and test parsing, relation preservation, geometry, and transfer to new combinations of conditions.

## What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation

First arXiv: 2026-04-09

[Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

The reported case changes ergonomic cost from 0.502 to 0.353 m and full coverage from 79.83% to 74.19%; both are retained. Loss-weight sweeps with fixed reference boundaries/entrances support coverage, proximity and door-path comparisons.

| Field | Study protocol |
| --- | --- |
| Task | What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation |
| Input | Boundaries, entrances and room sequences |
| Output | Ergonomically guided apartment layouts |
| Metrics | Ergonomic cost m; Full coverage; Proximity; Door paths |
| Version/date | First arXiv: 2026-04-09 |

**Comparison design.** Sweep loss weights and jointly evaluate coverage, proximity, valid door-connected paths, and independent architectural preferences.

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

Publication / issue: 2026-06

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

Room/furniture generation is evaluated by condition completeness in the 3D-FRONT indoor domain. Matched visible attributes support room-first, furniture-first and joint comparisons through placement, accessibility, edit preservation and conversion to building solids.

| Field | Study protocol |
| --- | --- |
| Task | Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion |
| Input | Heterogeneous room/furniture graphs and masked conditions |
| Output | Furnished 3D house layouts |
| Metrics | Placement; Accessibility; Edit preservation; Geometry conversion |
| Version/date | Publication / issue: 2026-06 |

**Comparison design.** Compare room-first, furniture-first, and joint generation under the same disclosed attributes, measuring placement, access, and edit preservation.

## HouseBench: Would You Live in a Generated Floor Plan?

First arXiv: 2026-12-01

[Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

The 300 dwellings provide hidden-reference briefs; 32 models are compared by input condition and complexity. Fixed evaluator versions support five-dimensional defect, deterministic geometry/topology and human-preference comparisons, including regional stability.

| Field | Study protocol |
| --- | --- |
| Task | HouseBench: Would You Live in a Generated Floor Plan? |
| Input | Residential briefs with hidden references |
| Output | Defect-level reviews and model comparisons |
| Metrics | Requirement/defect scores; Connectivity; Human agreement |
| Version/date | First arXiv: 2026-12-01 |

**Scale.** 300 reference dwellings; 32 evaluated models

**Comparison design.** Keep briefs and reviewer versions fixed, stratify by room and constraint counts, and compare defect locations with independent architect review.

## Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design

First arXiv: 2026-11-30

[Paper](https://arxiv.org/abs/2612.00528)

Adaptation is evaluated on 100 cases using a 64-dimensional boundary/entrance/room descriptor. A fixed retrieval corpus supports coverage-grouped matching, ARAP adaptation, refinement, room preservation and editing-time comparisons.

| Field | Study protocol |
| --- | --- |
| Task | Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design |
| Input | Target boundaries and precedent corpus |
| Output | Adapted plans with traceable precedents |
| Metrics | Adaptation score; Entrance alignment; Geometry; Editing time |
| Version/date | First arXiv: 2026-11-30 |

**Scale.** 100 evaluation cases; 64 descriptor dimensions

**Comparison design.** Hold the retrieval collection fixed and report relation matching, feasibility after adaptation, preserved rooms, and total modification time.

## FloorSight: Constraint-Guided Generation of Floorplan Room Graphs

First arXiv: 2026-11-28

[Paper](https://arxiv.org/abs/2611.38814)

Exact feasibility status and certification concern room-graph requirements. Rare-brief success, repair edits and filtering draws are reported separately, followed by tracking certified relations after diffusion-based geometric realization.

| Field | Study protocol |
| --- | --- |
| Task | FloorSight: Constraint-Guided Generation of Floorplan Room Graphs |
| Input | Partial room graphs and user graph requirements |
| Output | Room graphs satisfying defined requirements |
| Metrics | Brief success; Repair edits; Filtering draws; Geometry-stage adherence |
| Version/date | First arXiv: 2026-11-28 |

**Comparison design.** Recheck each certified relation after geometric realization and compare graph-stage, final-only, and transition-wise checking at equal sampling budgets.

## RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design

First arXiv: 2026-10-15

[Paper](https://arxiv.org/abs/2610.21366)

The 200 real before/after cases and 123 design points have separate units. Matched immutable structures/design-point sets support geometry-code execution, structural preservation, furniture placement and per-request completion metrics.

| Field | Study protocol |
| --- | --- |
| Task | RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design |
| Input | Existing residential state and design-point sets |
| Output | Renovation/furniture geometry programs |
| Metrics | Execution; Immutable-structure preservation; Placement; Request completion |
| Version/date | First arXiv: 2026-10-15 |

**Scale.** 200 real renovation cases; 123 design points

**Comparison design.** Compare room-first, furniture-first, and joint editing while tracking protected-element preservation and successful execution of each requested change.

## Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation

First arXiv: 2026-07-07

[Paper](https://arxiv.org/abs/2607.06483)

Three source corpora define domain-transfer comparisons, separating geometric validity and architectural preference. Fixed target-label budgets compare real/synthetic initialization with source-building splits and directional transfer tests.

| Field | Study protocol |
| --- | --- |
| Task | Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation |
| Input | Source corpora, synthetic pretraining and target adaptation examples |
| Output | Cross-domain conditional floorplans |
| Metrics | Geometry validity; Architectural preference; Target-label efficiency |
| Version/date | First arXiv: 2026-07-07 |

**Scale.** 3 source corpora

**Comparison design.** Hold the real adaptation budget fixed, separate buildings and origins across splits, and evaluate geometric validity and architectural preference independently.

## DPLAN: Minimal Connectivity to Floorplan Generation

First arXiv: 2026-06-19

[Paper](https://arxiv.org/abs/2606.21159)

Rectangular plots support door/non-adjacency requirements, with rectangular and orthogonal subdivisions recorded separately. Matched feasible/infeasible briefs support door-path, overlap, gap and runtime tests with explicit scale conditions.

| Field | Study protocol |
| --- | --- |
| Task | DPLAN: Minimal Connectivity to Floorplan Generation |
| Input | Rectangular plots, door connections and forbidden adjacencies |
| Output | Rectangular or orthogonal subdivisions |
| Metrics | Door/non-adjacency adherence; Overlap/gaps; Runtime |
| Version/date | First arXiv: 2026-06-19 |

**Comparison design.** Use matched feasible and infeasible briefs; test required doors, forbidden adjacency, geometric overlap, and time to a realizable partition.

## HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation

First arXiv: 2026-05-18

[Paper](https://arxiv.org/abs/2605.18932)

Hypergraph relations, geometric realization and local edits receive separate evaluation. Matched room relations, irregular boundaries and supervision/sampling budgets support relational, geometric, out-of-domain efficiency and edit-preservation metrics.

| Field | Study protocol |
| --- | --- |
| Task | HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation |
| Input | Room-hypergraph text and irregular boundaries |
| Output | Editable conditional floorplans |
| Metrics | Hypergraph consistency; Geometry; Data efficiency; Edit preservation |
| Version/date | First arXiv: 2026-05-18 |

**Comparison design.** Match room relations and boundary information, then measure hypergraph consistency, geometric realization, and preservation after a local edit.

## Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement

First arXiv: 2026-02-26

[Paper](https://arxiv.org/abs/2602.22507)

Version 4 analyzes functional distributions across four residential corpora and 15 countries, evaluating post-training on five diffusion backbones. Matched briefs/reward sweeps support IPD, PIAD, door-path and independent-use comparisons.

| Field | Study protocol |
| --- | --- |
| Task | Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement |
| Input | Floorplan access graphs and space-syntax feedback |
| Output | Theory-guided evaluation and post-trained layouts |
| Metrics | IPD; PIAD; Door paths; Independent use evaluation |
| Version/date | First arXiv: 2026-02-26 |

**Scale.** 4 residential corpora; 15 countries; 5 diffusion backbones

**Comparison design.** Sweep theory-guided reward weights on shared briefs, pairing graph integration with actual door-connected routes and independent use judgments.

## FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations

First arXiv: 2025-07-10

[Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

JSON/XML layouts diagnose distance, visibility, path and placement reasoning. Matched layouts/queries support free-code versus validated-geometry-tool comparisons through execution, numerical correctness, physical constraints and call cost.

| Field | Study protocol |
| --- | --- |
| Task | FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations |
| Input | Structured indoor layouts and spatial queries |
| Output | Spatial-reasoning answers and diagnostic scores |
| Metrics | Execution; Numerical accuracy; Physical-constraint adherence; Cost |
| Version/date | First arXiv: 2025-07-10 |

**Comparison design.** Compare free Python with verified geometry/solver interfaces using shared layouts, reporting execution, numerical correctness, planning correctness, and cost.

## FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction

First arXiv: 2025-06-12

[Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

The eCAADe study connects next-room vector prediction to progressive design. Fixed intermediate conditions and existing rooms support separate generation, preservation, image-metric and geometric checks.

| Field | Study protocol |
| --- | --- |
| Task | FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction |
| Input | Existing rooms and subsequent conditions |
| Output | Autoregressive room-by-room floorplans |
| Metrics | FID; PSNR; SSIM; Room preservation; Geometry |
| Version/date | First arXiv: 2025-06-12 |

**Comparison design.** Insert conditions midway through generation and measure subsequent-room success, completed-room preservation, repairs, and interaction time.

## MaskPLAN: Masked Generative Layout Planning from Partial Input



[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

Partial attributes and adjacency conditions define visible inputs. Fixed masks, attribute types and room counts support missingness-grouped geometry, input-preservation and relation metrics, with completion and free generation reported separately.

| Field | Study protocol |
| --- | --- |
| Task | MaskPLAN: Masked Generative Layout Planning from Partial Input |
| Input | Partial room attributes, adjacency and masks |
| Output | Completed layouts |
| Metrics | Geometry; Input preservation; Relation adherence; Missingness sensitivity |

**Comparison design.** Use identical masks and attributes across models, reporting reconstructed geometry, preserved input, and relation satisfaction by missingness level.

## Contrastive Diffusion Guidance for Spatial Inverse Problems

First arXiv: 2025-09-30 · Publication / issue: 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

Movement trajectories are observations. Fixed forward processes and coverage budgets support trajectory consistency, posterior diversity, unobserved-region uncertainty and sample-geometry tests, including surrogate-likelihood ablation.

| Field | Study protocol |
| --- | --- |
| Task | Contrastive Diffusion Guidance for Spatial Inverse Problems |
| Input | Human movement trajectories and observation conditions |
| Output | Posterior floorplan samples |
| Metrics | Trajectory consistency; Posterior diversity; Uncertainty; Geometry |
| Version/date | First arXiv: 2025-09-30 · Publication / issue: 2026 |

**Comparison design.** Report trajectory consistency and posterior variation separately, with matched observation coverage and geometric checks on sampled layouts.

## WAFFLE: Multimodal Floorplan Understanding in the Wild

First arXiv: 2024-12-01 · Publication / issue: 2025-02

[Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

Cross-type images and automatically curated text retain distinct provenance. Building/region holdouts support understanding, segmentation, image generation, text agreement and geometric/topological checks, with source rights and dataset versions tracked separately.

| Field | Study protocol |
| --- | --- |
| Task | WAFFLE: Multimodal Floorplan Understanding in the Wild |
| Input | Multi-type floorplan images and textual metadata |
| Output | Understanding, segmentation and conditional images |
| Metrics | Semantic understanding; Segmentation; Text agreement; Geometry/topology |
| Version/date | First arXiv: 2024-12-01 · Publication / issue: 2025-02 |

**Comparison design.** Hold out building identities and regions, and evaluate type/text consistency, geometric validity, and topology under style transfer.
