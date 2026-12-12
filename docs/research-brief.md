# Floorplan Generation: Methods, Evaluation, and Research Questions

Floorplan generation connects spatial relations, geometric representations, and design feedback. Constraint solving, graph generation, vector diffusion, and language interaction expand the available conditions and editing operations. Evaluation connects these operations to door and wall continuity, dimensions, spatial use, and physical performance. The [paper catalogue](papers.md) and [experimental comparisons](evidence.md) provide complementary entry points.

## Explicit constraints provide a foundation for controllable generation

[Rectangular-arrangement enumeration in 1976](https://doi.org/10.1068/b030037) and the [1977 discussion of dimension optimization](https://doi.org/10.1068/b040081) already separated topology, dimensions, and optimality. Annealed neural networks, relational constraint satisfaction, and precedent graph editing subsequently developed search, spatial reasoning, and customization. These foundations make a modern model's contribution measurable through richer conditions, broader geometry, edit preservation, and computational cost.

A useful comparison gives a language-based generator, an explicit solver, and a precedent editor the same information and total budget. Measure feasible-solution yield first, followed by diversity and the cost of implementing a design change. The [constraint and reuse guide](constraints-and-reuse.md) develops these controls.

The [2022 hierarchical ABM/cGAN pipeline](https://doi.org/10.1016/j.jobe.2021.103822) separates topology and geometry through bubble diagrams, heatmaps, and final images. These transitions offer natural checkpoints for tracing constraint preservation. [MCTS/PSO residential search](https://doi.org/10.1016/j.jobe.2024.110546) adds a hybrid baseline for discrete positions and continuous dimensions. [Graph-based recommendation](https://doi.org/10.1016/j.jobe.2023.106378) supplies a retrieval baseline, with subsequent adaptation measured separately.

The [2007 review of architectural and engineering layout strategies](https://doi.org/10.1016/j.autcon.2006.12.008) connects objectives, constraints, and design processes. Contemporary [space-based CAD](https://doi.org/10.1016/j.autcon.2006.08.003) maintains geometric and spatial information through component hierarchies. Their shared question remains practical: how well does a modification preserve established relations and the semantics needed by downstream tools?

## Professional preference and image similarity measure different outcomes

In FloorPlan-LLaMa's class-conditioned experiment, reinforcement learning from human feedback changes FID from 15.92 to 16.72 and functionality from 6.27 to 7.18. These outcomes separate visual-distribution similarity from the professional objective represented by the scoring system. Independent architect review provides a third evaluation channel. The [experimental guide](evidence.md) preserves the conditions and values reported in ACL 2025 Tables 2–5.

Applying geometric checks, preference scoring, and independent review to the same candidates can locate their disagreements by defect type. The [2026 small-residential study](https://doi.org/10.1016/j.jobe.2026.116144) also connects spatial evaluation with resident rankings. Its 14,373 drawing samples and experience evaluation in a 30-square-metre case represent different statistical units. Independent layouts and independent evaluators provide useful axes for testing transfer.

## Functional objectives interact with geometric coverage

What a Comfortable World reduces ergonomic cost from 0.502 to 0.353 metres while full interior coverage changes from 79.83% to 74.19%. Both measurements belong in the interpretation of the ergonomic objective. [The experimental guide](evidence.md) records its ground-truth boundary and entrance conditions.

A loss-weight sweep can connect proximity cost with coverage, door connectivity, and shortest feasible routes. Evaluating these measures on the same candidates reveals how room proximity translates into usable circulation. Independent architectural review can then connect geometric changes to spatial experience.

## Energy-oriented design distributes computation across several stages

Iterative genetic search, performance-filtered training data, and inference-time feedback allocate computation differently. Residential-ECG reports separate experiments for the predictor, the filtered dataset, and the trained generator. GreenPlanner combines energy and functional evaluation, exposing their trade-offs. The [performance guide](performance-evidence.md) keeps each outcome attached to its comparison population and reference method.

A controlled experiment fixes operating conditions and candidate budgets, then independently simulates random and surrogate-optimized plans. Offline data construction, model training, and online design time remain separate cost items. This comparison can reveal whether a generator benefits from a learned distribution, continued search, or both.

[Applied Energy 2014](https://doi.org/10.1016/j.apenergy.2014.06.068) and [room-agent DRL in 2026](https://doi.org/10.1016/j.jobe.2026.117198) offer contrasting allocations of optimization and learning. The latter's generation and adaptation costs can be compared separately. The [2025 low-resource GAN stack](https://doi.org/10.1016/j.jobe.2025.114211) adds another accounting dimension: computational energy consumed by the generator itself.

## Interaction is evaluated through the complete design workflow

FloorplanQA's Python tool improves numerical distance and angle tasks, while its path and placement outcomes follow different patterns. CARD's stricter feedback thresholds increase iteration counts. A [2026 adjacency-driven Pix2Pix prototype](https://doi.org/10.1007/s44223-026-00123-9) distinguishes symbolic-interface scoring from visual assessment of generated images.

These studies motivate tracing a requirement through the interface, symbolic representation, final geometry, and subsequent repairs. Report preservation of intended relations, repair operations, and total time. Counterbalanced task order and independently checked geometry help separate interface assistance from user learning. The [interaction guide](interaction-and-shape.md) develops these designs.

Functional programmes also change the evaluation target. The [2021 emergency-department GAN study](https://doi.org/10.1016/j.jobe.2021.102539) connects image generation with a non-residential programme. The [2026 climate-adaptive office study](https://doi.org/10.1016/j.jobe.2025.115028) expands weather conditions while retaining a building prototype. Programme, weather, and building type therefore remain separate transfer dimensions.

## Representation transitions provide a map of design reliability

FloorSight certifies defined room-graph requirements. CG-Floor exposes alternative geometric-scale inputs. Image2Sim connects plan images with simulation models. Together, they identify interfaces where requirements, units, and semantics can be measured explicitly.

A shared brief can be traced through language, topology, doors and walls, vector geometry, and simulation. Recheck each requirement after every conversion and report failure locations with repair costs. This locates the component responsible for a loss of design intent. [Geometric interfaces](code-status.md), [method development](development.md), and [physical conversion](performance-evidence.md) explain the corresponding mechanisms.

[FloorDiffusion](https://doi.org/10.1016/j.jobe.2024.110320) provides an image-adaptation and inpainting route. Its pixel-level condition preservation can be paired with independently extracted geometry. The [2026 multi-shape modular framework](https://doi.org/10.1016/j.jobe.2026.117382) instead partitions an existing blueprint under wall-grid constraints. Their task definitions lead to different comparisons and outputs.

## Orientation defines the object counted as diversity

The [2017 floorplan-clustering study](https://doi.org/10.1016/j.autcon.2017.03.017) compares four descriptors on 72 generated plans. Its representations preserve rotations and reflections because orientation relates to site context. A diversity protocol can explicitly specify fixed north, allowed alignment, and mirror equivalence.

Grouping the same candidates under fixed-north and rotation-aligned protocols can separate outline variation from changes in room topology. Re-evaluating representative plans under orientation-dependent physical conditions adds a functional interpretation. This connects shape diversity with the decisions a designer actually makes.

## Parsing contributes its own errors to generated-plan evaluation

The [2026 scan-robustness study](https://doi.org/10.1016/j.autcon.2026.107193) varies drawing depiction while keeping layouts and labels fixed. [Multimodal symbol recognition](https://doi.org/10.1016/j.autcon.2025.106659) evaluates predefined and predicted vectors separately. [DAnO](https://doi.org/10.1016/j.aei.2025.103761) adds a semantic reasoning layer.

Native geometry and semantics can serve as references when a generated image enters a parser. Cross clean renderings and depiction shifts with reference and predicted vectors. Door localization, room connectivity, and dimension errors then identify contributions from generation and extraction. This produces a more actionable reliability profile for downstream design tools.

## Reading surveys by research purpose

| Purpose | Survey | Primary research route |
| --- | --- | --- |
| Layout objectives and process | [Architecture and engineering strategies, 2007](https://doi.org/10.1016/j.autcon.2006.12.008) | Rectangular arrangements, dimension optimization, and constraint solving. |
| Layout and operational energy | [Integration gaps, 2020](https://doi.org/10.1016/j.autcon.2020.103132) | Dynamic simulation, geometry optimization, performance generation, and model conversion. |
| Generation mechanisms | [Methods and applications, 2022](https://doi.org/10.1016/j.autcon.2022.104385) | Bottom-up, top-down, precedent-based, and hybrid approaches. |
| AI method families | [Spatial layout planning, 2023](https://doi.org/10.1016/j.autcon.2023.105019) | Images, graphs, performance, and agents; the review covers 589 journal articles. |
| Performance-oriented workflows | [High-performance floorplans, 2025](https://doi.org/10.1038/s44406-025-00002-8) | Interfaces among generation, performance evaluation, and optimization. |
| Data and evaluation choices | [Architectural generation, 2025](https://doi.org/10.1016/j.autcon.2025.106174) | Design tasks, representations, input/output conditions, and evaluation. |
| Drawing analysis and geometry | [Floorplan analysis, 2025](https://doi.org/10.1016/j.autcon.2025.106378) | Rooms, symbols, text, and semantic geometry extraction. |
| Engineering applications of drawings | [AEC drawing analysis, online 2026 and issue 2027](https://doi.org/10.1016/j.autcon.2026.107296) | Perception, structured reasoning, and engineering validation. |

Survey coverage provides a problem map. Each 2026 method's contribution and measured benefit remain attached to the input conditions, experiments, and professional checks in its primary paper.


## Privacy labels, continuous space, and projection constraints

[The privacy-aware framework](https://doi.org/10.1080/13467581.2026.2686914) reconstructs 174 public-restroom plans from competitions. AHP and entrance isovists define groups, with four gender/privacy-specific Pix 2 Pix models. The paper reports expert-score differences between groups. Matching group sizes, original-project holdouts and augmentation order can isolate the role of dataset selection. [Datasetv 1](https://data.mendeley.com/datasets/3 rsr 9 jj 8 wv/1) dates to 2025-08-18, separate from the paper's 2026-07-11 online date.

[Continuous open-plan representation](https://doi.org/10.1016/j.foar.2026.07.013) models functional transitions and overlap as fields, then converts outputs to vectors. Fragmentation, integration and common/private hierarchy complement image similarity. Holding the generator and geometry fixed while varying vectorization thresholds can expose changes in transitions, paths and allocated areas.

[C²Plan](https://ieeexplore.ieee.org/document/11582704/) adds inference-time boundary/area projection to progressive denoising, supporting a budget-matched comparison with final-only correction. [GAN–GAT to BIM](https://doi.org/10.1080/17452007.2026.2651208) provides a vector/room-boundary/Revit chain. Retaining stage-specific constraint scores and repair effort connects generation validity to an editable architectural state.


## From requirement solving to whole-home topology and performance selection

[Seven agents with MIP](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130) evaluate 30 scenarios spanning 65–137 m² and 2–4 rooms; the abstract reports OC 100%, RA 1.000, Adj 0.967 and PC 0.933. The solver handles encoded layout conditions, while minimal infeasible subsets identify requirements for backtracking. In the [bubble-diagram/diffusion workflow](https://doi.org/10.1061/JCCEE5.CPENG-7723), a director coordinates retrieval, specialists, execution and feedback. Tell2Design comparisons and office/multi-apartment cases serve experimental and application roles. A matched-budget comparison can retain condition transfer at each stage.

In its arXiv v1, [HomeWorld](https://doi.org/10.1007/978-3-032-37335-9_3) uses Qwen3-4B-Instruct with LoRA to predict K-D trees and attachments. Graph validity over 500 generated plans is 87.7%, versus 72.6% for the ProcTHOR reference: a 15.1-percentage-point difference. Typed/untyped diversity averages over 1–10 rooms are 22.4/6.9. Twenty-four participants rank floorplans with 3/2/1 scoring; the 30-person furnishing evaluation is a separate task. The representation ablation reports 16.2% disconnected outputs with polygons and 12.3% with K-D trees, supporting separate analysis of partitions, openings and graph connectivity. [Multistage diffusion](https://doi.org/10.1016/j.compind.2026.104527) uses MSD-derived annotations for layouts/openings, then access checks and local regeneration before IFC conversion.

[Modular multi-performance design](https://doi.org/10.1016/j.enbuild.2026.117818) starts from dimensions and adjacency matrices, jointly varying layouts, windows and envelopes in two-, three- and four-bedroom prototypes. Opening variable groups progressively can track gains from spatial organization and physical parameters. [Corridor-apartment optimization](https://doi.org/10.1108/ECAM-06-2026-1251) tests 1,000/1,400/1,800 m² capacities, forms feasible portfolios and applies SWARA–CoCoSo selection. Five alternatives in the 1,400 m² case support preference comparisons on fixed geometry. Retaining feasibility, performance and preference layers creates a continuous experimental object for design research.


## Graph search, renovation freedoms and evaluation signals

[Stagnation-triggered GA–SA](https://doi.org/10.52842/conf.ecaade.2026.1.021) compares thirty 100-generation runs on a fixed graph of 55 spaces and 64 adjacencies. Mean final fitness 0.751 versus 0.472 describes run distributions; best-individual area compliance 96% versus 78% and adjacency compliance 83% versus 62% describe another statistic. Retaining graph constraints, selected individuals and physical realization can make local repair comparable as a contribution to design generation.

[Gymnasium assessment](https://doi.org/10.1007/s44223-026-00114-w) selects 149 cases from 200, then augments three sets of 434 items for blocks, detailed plans and topology classification. Its 124-by-68-metre application generates 120 preliminary candidates before rule/CNN/architect selection. CNN scores describe correspondence with built-precedent graph patterns; stage two also checks brief-specific functions, area ratios and color consistency. Original-project identity, augmentation provenance and selection records can form an external evaluation protocol together.

[Educational-floor reassignment](https://doi.org/10.1093/jcde/qwag024) fixes 25 room boundaries and six function counts. Table 3 reports original/GA/PPO annual total loads of 377,976.22/376,041.04/374,577.67 kWh and total flow distances of 108,824.50/93,349.95/89,868.00 m. The nearest-restroom reward uses Euclidean center distances; operational travel and door-route distance are useful separate checks. [Residential regeneration](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation) tests four programmes on merged neighboring units. Programme 3 uses population 50 and 30 generations for 23 Pareto alternatives, coupling partitions, retained structure, daylight and heating/cooling loads.

[TextPLAN](https://doi.org/10.1016/j.autcon.2026.107037) evaluates language conversion, conditioned generation and vector extraction separately. Its SwissDwellings-derived data use an 80/10/10 split, fixed north and 512 pixels per 20 metres. Full-model FID is 5.84 and Acc is 0.87; Acc defines case success as realizing more than half the input conditions. Tell2Design splitting and 1,000 conversion-evaluation pairs occupy the language stage. Individual condition realization, thresholded case success and image distribution give interactive requirements explicit evaluation units.


## Joint wall graphs, deterministic rules and value mapping

[Graph Beta Diffusion](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation) places coordinates and edges in one denoiser. [RoomAgent](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) connects language conditions to spatial instances through grids and wall categories. Shared wall segments, grid edges and room polygons define distinct output objects for connectivity, intersection and editability measurements.

[ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf) returns element-level rule status on a hierarchical parametric graph, while [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) introduces stakeholder weights after performance indicators. A study can retain candidates, rule decisions, performance matrices, preference rankings and revision records as separate stages, tracing the selection history of each final design.

[The grammar benchmark](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits) supplies controlled aligned parti, wall–door–window and furnished representations. Compare information coverage and cascade error within a fixed grammar first, then extend generalization tests to new grammars, building types and real projects.
