# Floorplan Generation: Methods and Experimental Conditions

[Topic catalogue](../README.md) · [Key experiments](evidence.md) · [Data protocols](protocols.md)

## CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

[2026-12-03 · manuscript] · arXiv · [Paper](https://arxiv.org/abs/2612.05197)

Mingchen Gao, Tianyou Bai, Zixiang Zhang, Cheng-Lin Liu, Yan-Ming Zhang

A training-free planning/refinement/validation workflow links spatial instances to local feedback. Adaptive memory reconciles active requirements and reusable conditional lessons.

IFCD uses 200 single-update cases per dataset. Cross-task memory evaluation separates 20 fixed tests from 180 source cases on each dataset.

**Comparison design.** Hold edits and starting plans fixed; compare history, requirement ledgers, and conditional memory using request satisfaction, retention, geometry, and calls.

## HouseBench: Would You Live in a Generated Floor Plan?

First arXiv: 2026-12-01 · arXiv

[Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

Yuxin Yang, Sizhong Qin, Wenjun Zhuang, Qing Cai, Wenjie Liao, Xinzheng Lu

Hidden-reference residential briefs combine deterministic geometry and topology checks with defect-level review across 32 models. The assessment connects a shared requirement set to functional organization and spatial use.

The 300 dwellings provide hidden-reference briefs; 32 models are compared by input condition and complexity. Fixed evaluator versions support five-dimensional defect, deterministic geometry/topology and human-preference comparisons, including regional stability.

**Comparison design.** Keep briefs and reviewer versions fixed, stratify by room and constraint counts, and compare defect locations with independent architect review.

## AURA: Automated universal floor plan replication for airflow and thermal analysis

[2026-12-01 · publication] · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115387) · [Code](https://github.com/juliet29/p1gen) · [Data](https://data.mendeley.com/datasets/3hx2jr44jb/1)

Juliet Nwagwu Ume-Ezeoke, Catherine Gorlé, Rishee K. Jain

svg 2 plan repairs sketch geometry and plan 2 eplus builds EnergyPlus models with an Airflow Network for early layout comparisons.

Three apartment cases vary construction, window size, and door operation within specified physical conditions.

**Comparison design.** Compare manual and automated geometry/opening mappings, then cross door schedules and window sizes while retaining candidate rankings and conversion cost.

## Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit

Publication / issue: 2026-12-01 · Building and Environment

[Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

Jongbaek An, Jaewon Jeoung, Taehoon Hong, Jimin Kim

Fixed boundaries, room composition and adjacency define a three-bedroom apartment search. EnergyPlus and NSGA-II compare floorplan/window configurations across energy, comfort and daylight.

One Seoul apartment yields 48156 unique alternatives;23.32% improve all three objectives against its baseline. Objective priorities select different windows; daylight gains accompany reduced excessive exposure.

**Comparison design.** Compare room-only, window-only, and joint optimization with equal simulations; report valid-candidate yield and the three-objective Pareto front.

## Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement

Publication / issue: 2026-12 · Computers in Industry

[Paper](https://doi.org/10.1016/j.compind.2026.104527)

Haolan Zhang, Ruichuan Zhang

Uses separate layout and opening diffusion with boundary, structural-wall, room-mask, spatial-anchor and type-list conditions, followed by accessibility-guided local regeneration and IFC conversion.

The multi-apartment task uses MSD-derived annotations with rule-assisted opening labels. Layout quality, room-type and opening-placement accuracy accompany encoded ADA/IBC access checks.

**Comparison design.** Hold room geometry fixed for learned versus rule-based openings, then fix opening conditions for local regeneration. Measure door connectivity, paths and clearances, retention outside edits, and geometry after IFC conversion.

## Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design

First arXiv: 2026-11-30 · arXiv

[Paper](https://arxiv.org/abs/2612.00528)

Camilo Cruz Gambardella, Victor Calixto, Wanchao Su, Duncan Maxwell

Geometric descriptors retrieve related precedents, followed by as-rigid-as-possible deformation and anti-degeneration correction. The evaluation uses 100 RPLAN cases and preserves the design origin of adapted plans.

Adaptation is evaluated on 100 cases using a 64-dimensional boundary/entrance/room descriptor. A fixed retrieval corpus supports coverage-grouped matching, ARAP adaptation, refinement, room preservation and editing-time comparisons.

**Comparison design.** Hold the retrieval collection fixed and report relation matching, feasibility after adaptation, preserved rooms, and total modification time.

## FloorSight: Constraint-Guided Generation of Floorplan Room Graphs

First arXiv: 2026-11-28 · arXiv

[Paper](https://arxiv.org/abs/2611.38814)

Harmanjot Singh, Konstantinos Divriotis, Michalis Vazirgiannis

Exact feasibility states for partial room graphs guide generation, while certification checks the defined graph requirements. The mechanism supplies explicit feedback for rare combinations of requested relations.

Exact feasibility status and certification concern room-graph requirements. Rare-brief success, repair edits and filtering draws are reported separately, followed by tracking certified relations after diffusion-based geometric realization.

**Comparison design.** Recheck each certified relation after geometric realization and compare graph-stage, final-only, and transition-wise checking at equal sampling budgets.

## Room-level conditional graph neural networks for shear wall layout generation in high-rise buildings

[2026-11 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107189)

Hao Leng, Ying Zhou, Yuqing Gao

Room-adjacency graphs, FiLM conditioning, and dual-stream training generate preliminary shear walls along room boundaries at adjustable density.

Experiments use 143 residential plans with finite-element cases for the preliminary structural interface.

**Comparison design.** Hold room layouts and loads fixed, compare wall-density controls, and report geometry, structural responses, and candidate filtering.

## FreeLayout: Free range multi-modal input to free form floorplan generation

Publication / issue: 2026-11 · Advanced Engineering Informatics

[Paper](https://doi.org/10.1016/j.aei.2026.105110)

Hang Zhang, Anton Savov, Benjamin Dillenburger

Dual-mode SDXL diffusion joins floor-to-apartment and apartment-to-room generation. DMPI embeds partial text, graphs and sketches; spatial attention aligns tokens and regions.

SwissDwellings, MSD and RPLAN support full/sparse-input experiments, with hierarchical consistency, adjacency, boundaries and program semantics evaluated separately.

**Comparison design.** Fix the disclosed conditions and evaluate large-to-small consistency, local requirement satisfaction, and repair cost at each scale.

## Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach

First online: 2026-10-16 · Publication / issue: 2026 · Engineering, Construction and Architectural Management

[Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

Vu Hong Son Pham, Luu Ngoc Quynh Khoi, Nguyen Huu Gia Nam

Embeds selected Vietnamese fire, circulation and geometric rules in hybrid GA–SA–PSO search for corridor apartment floors, then applies SWARA weighting and CoCoSo selection.

Repeated experiments cover 1,000, 1,400 and 1,800 m² capacity scenarios. Five feasible alternatives enter the 1,400 m² ranking; a changed developer unit-mix target shifts preference from A2 to A3.

**Comparison design.** Retain a fixed feasible portfolio while varying preference weights and unit-mix targets, measuring rank stability. Match evaluations for hybrid versus component searches and compare feasibility and solution coverage.

## RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design

First arXiv: 2026-10-15 · arXiv

[Paper](https://arxiv.org/abs/2610.21366)

Jingguo Liu, Yuanqing Liu, Chong Zhang, Yue Yang

Geometry-as-Code jointly represents residential renovation and furniture placement. The workflow distinguishes protected structural elements from editable design elements and evaluates 200 real renovation cases.

The 200 real before/after cases and 123 design points have separate units. Matched immutable structures/design-point sets support geometry-code execution, structural preservation, furniture placement and per-request completion metrics.

**Comparison design.** Compare room-first, furniture-first, and joint editing while tracking protected-element preservation and successful execution of each requested change.

## An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations

[2026-10-15 · online] · Discover Artificial Intelligence · [Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

Aarnav Kembhavi, Aryan Rai, Prakhar Parashar, Ananmay Lohia, Mihir Arya, T. Padmashree

Dual retrieval of precedents and rules connects planning, coordinates, SVG, and deterministic evaluation through persistent constraint state.

The 200 runs concern single-storey rectangular housing and encoded dimensional checks; repository substitution and cumulative ablations have separate conditions.

**Comparison design.** Fix model, rules, and calls; factorially vary retrieval and refinement, tracking violation categories, retained conditions, and valid candidates.

## Cascaded generative design framework for modular prefabricated buildings involving multi-performance response

Publication / issue: 2026-10-01 · Energy and Buildings

[Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

Min Li, Hanxiao Pang, Sheng Yao, Jingyu Yuan, Yuheng Feng, Fei Jiao

Generates rural modular housing from standardized room dimensions and adjacency matrices, coupling genetic search, simulated annealing and neural acceleration before optimizing layouts, windows and envelope materials.

Three prototypes have two, three and four bedrooms. Daylight, thermal comfort, age of air and energy are evaluated with both layout and envelope variables participating in the final changes.

**Comparison design.** First vary layouts with weather, operation and materials fixed, then add window and envelope variables. Match high-fidelity simulation calls for surrogate-assisted versus original search and retain objective-wise Pareto sets.

## Masked irregular layout planning from partial input with fused modalities

Publication / issue: 2026-10 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

Hang Zhang, Anton Savov, Benjamin Dillenburger

A graph-structured Transformer jointly models six attributes: type, location, size, adjacency, region and windows. Dynamic masking and vector/image fusion support partial conditioning and parallel decoding.

The benchmark contains over 43000 apartments with irregular contexts. Post-alignment refines vectors into room polygons, providing paired raw/aligned evaluation stages.

**Comparison design.** Use shared masks and boundaries, varying missing regions systematically; report completion quality together with changes to the supplied geometry.

## BlueprintAgent: Constraint-Triggered Targeted Revisits for Simulation-Ready Generation from Scanned Structural Blueprints

[2026-10 · publication] · EMNLP 2026 Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.634/)

Zhouyuan Xu, Chen Yang, Linhao Wang, Jiansheng Fan, Chen Wang

Entity-level conflicts in support, span, and continuity checks trigger targeted reinspection of scanned structural blueprints by multimodal models.

Structural-frame extraction provides an interface mechanism adjacent to room-layout design.

**Comparison design.** Fix the validator and compare final filtering, whole-image retries, and entity-level revisits by repair, unintended changes, and calls.

## FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design

[2026-09-28 · manuscript] · arXiv · [Paper](https://arxiv.org/abs/2609.36064) · [Code](https://github.com/AutodeskAILab/floora)

Sahand Rezaei-Shoshtari, Patryk Wozniczka, Shu Ishida, Gregg Streuber, Farnoosh Javadi, Jeffrey Landes, Angela Ju, Muhammad Azam, Bryan Lim, Johan Luttun, Indrajeet Haldar, Jonathan Shaw, Beatriz Guerra, Ivan Sosnovik, James Stoddart, Robert Giaquinto, Adam Gaier

A compact architectural DSL and tokenizer support pretraining, architect-edited supervision, and GRPO with normalized preference and verifiable rewards.

Massing-conditioned multifamily housing is evaluated on synthetic and OSM settings. Human evaluation covers 100 inputs and 10 raters, with prompt-clustered uncertainty.

**Comparison design.** Match massings, token budgets, and samples; compare tokenizers and reward combinations using joint checks and architect preference.

## Gradient-based representation for open-plan residential layout generation with architectural evaluation

First online: 2026-09-08 · Publication / issue: 2026 · Frontiers of Architectural Research

[Paper](https://doi.org/10.1016/j.foar.2026.07.013)

Berfin Yildiz, Gulen Cagdas, Ibrahim Zincir

Represents open-plan functional transitions and overlap as continuous spatial fields, converts generated alternatives to vectors and combines architectural, spatial-performance and similarity evaluation.

Orthogonal and non-orthogonal conditions are compared through fragmentation, integration and common/private hierarchy. Vectorization thresholds and component realization are evaluation factors.

**Comparison design.** Match generator, data and geometry for discrete labels versus continuous fields; vary vectorization thresholds and measure fragmentation, accessibility and spatial hierarchy.

## Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency

Publication / issue: 2026 · Conference: 2026-09-07/2026-09-11 · eCAADe 2026

[Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

Dania Al-Harasis, Wassim Jabi

Searches adjacency and room attributes against a fixed spatial-programme graph, triggering simulated annealing at GA stagnation and applying final local refinement.

One educational/therapeutic reference graph has 55 spaces and 64 adjacencies. Each method uses 30 runs of 100 generations; mean final fitness is 0.751 for GA–SA and 0.472 for GA. Best-individual compliance is a separate statistic.

**Comparison design.** Fix the reference graph and weight schedule; match evaluations for periodic versus stagnation-triggered local search. Report run distributions, best graphs and subsequent geometric realization separately.

## Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design

Publication / issue: 2026 · Conference: 2026-09-07/2026-09-11 · eCAADe 2026

[Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

Miguel Caroço, Tiago Farinha, Inês Caetano, António Leitão

ComplyScan represents spaces, adjacency and containment in a hierarchical parametric graph. Rule functions query the building root; a Julia validator returns element-level feedback to the design interface after layout edits.

A modular housing-reuse demonstration uses the existing Quarto Palazzo office building in Italy with a Portuguese RGEU rule configuration. Kitchen 6 m² and bathroom 3.5 m² are implemented study thresholds. Evaluation takes the form of interactive case demonstrations.

**Comparison design.** Fix the structural grid and rule version; vary area, openings and wheelchair-turning spaces separately and jointly. Measure feedback latency, rule triggers, revision counts and edit preservation for continuous versus end-stage checking.

## Single-Agent RL approach for path planning and floor plan design in dynamic environments

[2026-09 · publication] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104461)

Isabelle Fitkau, Timo Hartmann

PPO modifies door placement while learning navigation in multi-room environments. Path-policy updates and changes to openings create an environment-design feedback loop.

Door configuration is the decision unit; crowd movement and evacuation rules define additional professional conditions.

**Comparison design.** Keep room geometry fixed and compare fixed openings, optimized openings, and joint policy updates using path cost and door-validity checks.

## HyperMB: A hypergraph representation and learning framework for modular building layout design decisions

[2026-09 · publication] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104799)

Yuchen Gao, Weisheng Lu, Yi Zhang, Ziyu Peng

Rooms and walls form nodes, while higher-order hyperedges describe modules. The tasks include room classification, module-feasibility prediction, and module-hyperedge generation.

The 91% validity result for simple layouts refers to module-hyperedge generation.

**Comparison design.** Compare room graphs, room–wall bipartite graphs, and module hypergraphs on shared data, followed by an independent geometric realization check.

## An integrated intelligent design framework for modular buildings: From multi-shape layout generation to structural performance comparison

[2026-09 · publication] · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117382)

He Zhao, Jie-Feng He, Chen Wang

Dynamic backtracking arranges multi-shape modules, including L-shaped components, within a predesigned blueprint and wall grid. Structural and economic comparisons follow placement.

Reported 50–60-second cases concern module placement relative to manual work on existing layouts.

**Comparison design.** Fix the blueprint and module library, comparing backtracking, constraint solving, and learned assistance by coverage, seams, collisions, and search effort.

## A Unified Engineering–Semantic Framework for Transforming AI-Generated Residential Floor Plans into CAD Drawings and BIM Models

[2026-08-26 · publication] · Buildings · [Paper](https://doi.org/10.3390/buildings16173422)

Yujia Xie, Ting Zhou

ColorPlan, TopoPlan, and PolyPlan representations map to a common engineering-semantic JSON interface before CAD and BIM conversion.

The 165 single-storey samples already meet conversion prerequisites, defining the conversion-success denominator.

**Comparison design.** Separate input eligibility, semantic translation, and CAD/BIM completion; track lost room, opening, scale, and material information at each transition.

## A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning

First online: 2026-08-07 · Publication / issue: 2026-11-01 · Journal of Computing in Civil Engineering

[Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

Haolan Zhang, Ruichuan Zhang

A director coordinates requirement interpretation, multimodal precedent retrieval, specialist planning, bubble-diagram execution and rule/language feedback; diffusion converts the finalized diagram into a complete layout.

Tell2Design experiments compare geometry and semantic alignment, with office and multi-apartment cases extending the input context. Retrieval, specialist planning, diagrams and diffusion occupy distinct transformation stages.

**Comparison design.** Fix the base model, precedent pool and total calls while crossing retrieval, specialist planning and feedback. Retain requirements, bubble diagrams and final geometry to measure stagewise constraint retention.

## Single-Stage Graph-Based Floorplan Generation

First online: 2026-07-13 · Publication / issue: 2026-07-13 · IEEE Access

[Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

Yusuke Takeuchi, Qi An, Atsushi Yamashita

Single-stage Graph Beta Diffusion jointly generates wall-junction coordinates and edges, conditioned on junction count. Noise-scheduled Manhattan alignment supplies an orthogonality training signal.

RPLAN uses a 74,000/3,000/3,000 split and 3,000 generated evaluation graphs. The 5M-parameter model has FID 19.14, versus 149.86 without alignment; GSDiff is 29M/FID 4.83. Disconnected-graph rates are 9.5%/18.2% and crossing-sample rates 36.6%/2.3% for this method/GSDiff.

**Comparison design.** Match node-count distributions, splits, rendering and sampling steps for joint versus staged generation. Report FID, connectivity, crossing severity, alignment error, memory and per-sample latency, retaining paired pre/post-repair outputs.

## A visual privacy-aware plan layout generation framework

First online: 2026-07-11 · Publication / issue: 2026 · Journal of Asian Architecture and Building Engineering

[Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

Raşit Eren Cangür, Ayşe Özlem Dal, Orkan Zeynel Güzelci

Uses AHP weights and isovists to label privacy in 174 public-restroom plans, trains four gender/privacy-specific Pix 2 Pix models and evaluates perceived privacy with experts.

At 256×512 pixels, boundary/wall/entrance inputs map to functional furnishing zones; training uses 300 epochs and batch 1. Group sizes, augmentation and label provenance define comparison conditions.

**Comparison design.** Split original projects before augmentation; match group sizes and training budgets, compare geometric privacy with independent expert ratings and test new entrances/boundaries.

## Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation

First arXiv: 2026-07-07 · arXiv

[Paper](https://arxiv.org/abs/2607.06483)

Matthieu Ospici, Arnaud Gueze, Luc Bourrat, Adrien Bernhardt

Synthetic pretraining supplies geometrically legal layouts for data-efficient adaptation among RPLAN, MagicPlan, and Swiss Dwellings.

Three source corpora define domain-transfer comparisons, separating geometric validity and architectural preference. Fixed target-label budgets compare real/synthetic initialization with source-building splits and directional transfer tests.

**Comparison design.** Hold the real adaptation budget fixed, separate buildings and origins across splits, and evaluate geometric validity and architectural preference independently.

## Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings

Publication / issue: 2026-07 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.106878)

Daniele M.S. Paulino, Corentin Fivet, Heather Ligler, Rebecca Napolitano

a-ARCH links interactive apartment allocation, daylight and circulation with multi-objective structural optimization. Sequential coupling and parallel alternatives target static eccentricity and construction/demolition cost.

A historic-masonry reuse case demonstrates performance/cost tradeoffs among intervention strategies. Spatial alternatives, structural alternatives and their combinations remain distinct evaluation objects.

**Comparison design.** Add a joint-search control under equal budgets and report spatial validity, structural objectives, intervention cost, and incompatible candidate pairings.

## A deep reinforcement learning-driven method for generating alternative architectural spatial layouts

Publication / issue: 2026-07-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2026.117198)

Min Chae Seo, Bo Rang Park, Young Jae Choi, Jin Chul Park, Jin Woo Moon

Room agents first learn adjacency, orientation and energy objectives, then train jointly in a multi-objective policy. Additional learning adapts the system to changed tasks.

The residential case reports generation within 74 seconds after training. Generation latency, adaptation training and energy evaluation retain separate budgets.

**Comparison design.** Compare zero-update transfer, fixed-budget adaptation, and retraining, measuring retained brief conditions and independently simulated outcomes.

## AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing

[2026-06-24 · online] · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/13/2502)

Jan Szot, Bartosz Regulski, Ewa Pruszewicz-Sipińska

Nine Polish apartment units compare PlanFinder outputs with architect references through binary and weighted architectural, spatial, and ergonomic criteria.

The February 2026 version runs in Revit 2026; selected outputs come from 2–3 variants per unit under fixed components and default dimensional controls.

**Comparison design.** Retain every candidate and selection time; compare scores before and after correction, with mandatory criteria, preferences, and manual effort separated.

## DPLAN: Minimal Connectivity to Floorplan Generation

First arXiv: 2026-06-19 · arXiv

[Paper](https://arxiv.org/abs/2606.21159)

Rohit Lohani, Krishnendra Shekhawat

Required door connections and forbidden adjacency define a graph construction problem. Planar embedding then supports rectangular or orthogonal partitions.

Rectangular plots support door/non-adjacency requirements, with rectangular and orthogonal subdivisions recorded separately. Matched feasible/infeasible briefs support door-path, overlap, gap and runtime tests with explicit scale conditions.

**Comparison design.** Use matched feasible and infeasible briefs; test required doors, forbidden adjacency, geometric overlap, and time to a realizable partition.

## Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model

[2026-06-11 · online] · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/12/2348)

Zimo Chen, Yufei Liu, Zhenling Wu, Bing Li

Boundary masks and functional-area conditions guide two-stage grid diffusion, with circulation generated before the complete semantic layout and a statistical area constraint.

The study uses 600 standard-floor training samples and 10 held-out projects; boundary matching, circulation connectivity, and joint success have distinct definitions.

**Comparison design.** Fix project splits and candidate budgets while ablating circulation staging and area statistics; report raw joint validity and selection effort.

## Text-conditioned irregular floorplan generation via composable inpainting diffusion

First online: 2026-06-05 · Publication / issue: 2026-10 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

Hang Zhang, Anton Savov, Benjamin Dillenburger

Composable diffusion connects structured language, graphs, and sketches with irregular floorplans. Region-specific conditions and boundary inpainting organize flexible generation and editing.

The SwissDwellings-derived data use an 80/10/10 split. Acc counts a case as successful when more than half of its input conditions are realized. Full-model FID 5.84 and Acc 0.87 describe image distribution and success at that threshold.

**Comparison design.** Cross text, graph, and sketch availability under fixed briefs; report per-condition satisfaction, protected-region preservation, and region-level conflicts.

## HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes

First arXiv: 2026-06-04 · First online: 2026-09-13 · Publication / issue: 2026-09-13 · Conference: 2026-09-08/2026-09-12 · ECCV 2026

[Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

Wenbo Li, Xiaoliang Ju, Zipeng Qin, Rongyao Fang, Hongsheng Li

Serializes prompt-conditioned floorplans as K-D trees with door/window attachments, using Qwen3-4B and LoRA for axis-aligned partitioning before whole-home furnishing and manipulable-object placement.

The arXiv v1 floorplan experiment samples 500 outputs and reports 87.7% graph validity, plus typed/untyped graph diversity over 1–10 rooms. Its 24-person floorplan ranking and 30-person furnishing study address separate tasks.

**Comparison design.** Match training projects, prompts and sampling budgets for K-D trees versus room polygons. Measure coverage, overlap, door connectivity and both graph-diversity definitions; evaluate floorplan and furnishing stages separately.

## Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow

First online: 2026-06-03 · Publication / issue: 2026-06-03 · Architectural Intelligence

[Paper](https://doi.org/10.1007/s44223-026-00123-9)

Md. Fahim Hasan Rezve, Shuva Chowdhury

A symbolic layer encodes and scores adjacency/privacy, while Pix 2Pix translates sketches into plans. Interactive feedback supports successive spatial revisions.

Image translation uses 100 residential pairs at 256² for 500 epochs. An eight-person exploratory study compares two successive rounds; adjacency Jaccard, area deviation, privacy and center distances are separate scores.

**Comparison design.** Counterbalance task order and compare rules, generation, and their combination while checking matrix requirements after image and vector conversion.

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

Publication / issue: 2026-06 · CVPR 2026 Main Conference

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

Shuhan Miao, Biru Cao, Junling Zhuang

A heterogeneous room/furniture graph and shared graph autoencoder support masked conditional latent diffusion for furnished-house layouts.

Room/furniture generation is evaluated by condition completeness in the 3D-FRONT indoor domain. Matched visible attributes support room-first, furniture-first and joint comparisons through placement, accessibility, edit preservation and conversion to building solids.

**Comparison design.** Compare room-first, furniture-first, and joint generation under the same disclosed attributes, measuring placement, access, and edit preservation.

## ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion

Publication / issue: 2026-06 · Information Fusion

[Paper](https://doi.org/10.1016/j.inffus.2025.104091)

Luping Li, Xing Su, Han Lin, Haoying Han, Chao Fan, Zhao Zhang, Hongzhe Yue

A language design agent interprets intent; ConDiffPlan conditional diffusion generates vector layouts and supports localized edits to existing plans.

Dialogue, initial layouts and edit regions jointly define iterative tasks. Track new requirements, compatible conditions and preserved regions per turn. The formal issue is June 2026.

**Comparison design.** Keep starting plans and edit sequences fixed, measuring requested-change success, preservation of earlier compatible requirements, and total dialogue cost.

## Automated Building Layout Generation and Evaluation through Stakeholder Values

First online: 2026-05-26 · Publication / issue: 2026-09-01 · Journal of Architectural Engineering

[Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

Vijayalaxmi Sahadevan, Kane Borg, Koshy Varghese, Vishal Singh

VALGEN generates building layouts with a force-based method, computes seven geometric performance indicators, then maps them to stakeholder-weighted value scores for interactive comparison.

The publisher abstract reports hundreds of candidates with 90% uniqueness and case comparisons with human layouts. Physical indicators, stakeholder weights and value scores form three distinct layers; candidate uniqueness describes coverage, while performance indicators and preference ranking occupy distinct evaluation stages.

**Comparison design.** Fix the candidate pool and geometric-indicator matrix, vary stakeholder weights and report rank changes, Pareto coverage and selection stability. In a separate experiment, change the generator and compare feasible-candidate coverage under the same preferences.

## HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation

First arXiv: 2026-05-18 · arXiv

[Paper](https://arxiv.org/abs/2605.18932)

Nikita Klimenko, Hesam Salehipour, Parham Eftekhar, Amir Khasahmadi, Ramon Elias Weber

An LLM learns a textual hypergraph representation that separates room relationships from irregular boundaries. This representation supports relational control and editing.

Hypergraph relations, geometric realization and local edits receive separate evaluation. Matched room relations, irregular boundaries and supervision/sampling budgets support relational, geometric, out-of-domain efficiency and edit-preservation metrics.

**Comparison design.** Match room relations and boundary information, then measure hypergraph consistency, geometric realization, and preservation after a local edit.

## Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards

First arXiv: 2026-05-13 · Publication / issue: 2026-07 · ACL 2026 Findings

[Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

Luis Lara, Aristides Milios, Zhihao Luo, Aditya Sharma, Ge Ya Luo, Christopher Beckham, Florian Golemo, Christopher Pal

Area, dimension, and connection requirements become verifiable rewards for reinforcement learning over structured text floorplans.

Area, dimensions, connectivity and overlap receive separate scores, alongside joint constraint success. Fixed sampling/filtering budgets separate SFT and verifiable-reward contributions, with complexity evaluated by room count.

**Comparison design.** Add rewards individually at fixed sampling budgets, reporting each condition, joint validity, raw-candidate yield, and post-selection outcomes.

## C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model

Publication / issue: 2026 · Conference: 2026-05-13/2026-05-15 · IEEE indexing: 2026-07-06 · CSCWD 2026

[Paper](https://ieeexplore.ieee.org/document/11582704/)

Huande Liu, Weiping Zheng, Dongwei Liu

Embeds semantic and boundary conditions, then combines progressive denoising with training-free boundary/area projection for vector layouts.

The RPLAN evaluation addresses geometric violations, spatial compatibility and generated quality. Projection location, final intersections and inference budget define paired comparisons.

**Comparison design.** Fix the denoiser and conditions; compare stepwise projection, final-only projection and raw outputs for boundary, area, intersection, compatibility and valid-candidate runtime.

## Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics

First online: 2026-02-22 · Publication / issue: 2026-05-01 · Energy and Buildings

[Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

Peiying Huang, Xing Zheng, Yi Zhang, Pengyuan Shen

Multi-objective evolution and dynamic energy simulation search thermal-zone topology in mixed-use multistory buildings; random forests and interpretable analysis summarize layout features.

With fixed contours/envelopes, the case reports up to 5.5% energy reduction, mainly from cooling. Editable spatial variables and load components define the result conditions.

**Comparison design.** Compare topology-only and geometry-inclusive optimization under equal simulations, retaining annual and component loads and each permitted design variable.

## Deep learning and computer vision for small residential space layout generation and quantitative evaluation

Publication / issue: 2026-05-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2026.116144)

Yi Man, Changxiang Ding, Zihuan Zhang, Ping Shu

Graph 2Plan and Pix 2PixHD generate functional/furniture layouts for small residences; space syntax, visual analysis and multicriteria evaluation connect openness, circulation, function and adaptability.

Drawing analysis covers 14373 plans; a 30 m² case supplies resident evaluation. Spearman 0.92 describes ranking correlation, with drawing and resident units kept separate.

**Comparison design.** Hold out layouts and evaluators separately; fix the generator when comparing scoring models and report component correlations and worst-group outcomes.

## Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation

Publication / issue: 2026 · Conference: 2026-04-26/2026-05-02 · CAADRIA 2026

[Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

Yin Zhang, Frederick Chando Kim

Room agents form bubble diagrams, followed by weighted Voronoi subdivision, grid assignment and circulation refinement. Existing structure/service cores constrain regeneration; NSGA-II couples daylight with heating/cooling loads.

A merged pair of units in a 1987 Shanghai building tests four programmes. Programme 3 uses population 50 for 30 generations, reporting 23 Pareto alternatives and about 24.25 hours. Structural retention and local interventions define the renovation setting.

**Comparison design.** Fix structure, service cores, weather and operation; compare functional reassignment, boundary changes and local structural interventions, retaining demolition quantities, access, sDA and heating/cooling loads.

## Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits

Publication / issue: 2026 · Conference: 2026-04-26/2026-05-02 · CAADRIA 2026

[Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

Yichao Shi, Tzu-Chieh Kurt Hong

Deterministic shape grammar supplies aligned parti, wall–door–window and furnished-plan sequences. Fixed models and splits compare direct and two-stage mappings; SSIM and expert FPVI track appearance, functionality and drafting quality.

The source corpus has 71,334 sequences, with training subsets of 500/1,000/2,000/5,000/10,000 pairs and fixed disjoint validation/test splits. Two reviewers adjudicate FPVI on ten outputs per condition at four training sizes through 5,000. SSIM saturation near 1,000 pairs applies to the fixed pix2pix architecture and training protocol.

**Comparison design.** Lock grammar, splits, rendering and optimization. Compare direct mapping, ground-truth wall–door–window input and predicted intermediate cascades across data sizes, retaining SSIM, FPR, DPR, FPVI, convergence epochs and total training cost.

## What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation

First arXiv: 2026-04-09 · Eurographics 2026 Short Papers

[Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

Piotr Nieciecki, Aleksander Plocharski, Przemyslaw Musialski

Differentiable room-proximity costs and dynamic weighting guide GPT-2 vector-sequence generation. Ergonomic cost changes from 0.502 to 0.353 metres, alongside full coverage changing from 79.83% to 74.19%.

The reported case changes ergonomic cost from 0.502 to 0.353 m and full coverage from 79.83% to 74.19%; both are retained. Loss-weight sweeps with fixed reference boundaries/entrances support coverage, proximity and door-path comparisons.

**Comparison design.** Sweep loss weights and jointly evaluate coverage, proximity, valid door-connected paths, and independent architectural preferences.

## Unified Vector Floorplan Generation via Markup Representation

First arXiv: 2026-04-06 · CVPR 2026 Main Conference

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

Kaede Shiohara, Toshihiko Yamasaki

A common markup grammar represents boundaries, rooms, and doors as variable-length sequences across conditioning tasks.

Boundaries, rooms and doors share a markup grammar for single-floor layouts. Unconditional, boundary, graph and completion tasks receive separate tests with matched visible attributes, covering variable-length parsing, relations and new condition combinations.

**Comparison design.** Match input attributes across tasks and test parsing, relation preservation, geometry, and transfer to new combinations of conditions.

## A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes

First online: 2026-04-06 · Publication / issue: 2026 · Architectural Engineering and Design Management

[Paper](https://doi.org/10.1080/17452007.2026.2651208)

Xueliang Yang, Qian Chen

Combines GAN and graph attention for vector layouts, connecting room boundaries to parametric models through RevitAPI and an interactive editing prototype.

The RPLAN proof of concept uses realism-oriented evaluation and workflow demonstration. Graph relations, vector geometry and BIM objects have their own validity tests.

**Comparison design.** Fix input graphs and retain vectors, room boundaries and Revit objects; compare adjacency, openings and edit retention after each conversion, recording repair effort.

## Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning

Publication / issue: 2026-04 · Developments in the Built Environment

[Paper](https://doi.org/10.1016/j.dibe.2026.100934)

Yi Man, Hanhan Zhang, Ping Shu

Rein 2Plan maps proactive-health factors into computable spatial rewards and uses multi-agent deep reinforcement learning to control residential layout goals.

The study examines reward design through geometric compliance, room connectivity, health-oriented habitability indicators and expert evaluation, retaining each spatial target separately.

**Comparison design.** Ablate the reward components under fixed briefs and measure geometry, movement opportunities, and independent behavioural outcomes as separate stages.

## Floorplan Generation by Alternating Geometry and Semantics Optimization

First online: 2026-03-30 · Publication / issue: 2026-03-30 · Computer Graphics Forum 2026

[Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

Wenming Wu, Sizhe Hu, Ligang Liu, Liping Zheng, Xiao‐Ming Fu

Alternating refinement of room boxes and a semantic image jointly defines vector plans. Boundaries, topology graphs and bubble diagrams supply different conditioning levels.

Geometry and semantic partitioning enter separate refinement steps, supporting matched-condition evaluation of diversity, shape and relations. First published March 30,2026.

**Comparison design.** Match correction budgets and compare fixed versus alternating semantic updates, measuring geometry, labels, relations, and repairs after each iteration.

## HouseTune: Two-Stage Floorplan Generation with LLM Assistance

First arXiv: 2024-11-19 · Publication / issue: 2026 · AAAI 2026

[Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

Ziyang Zong, Guanying Chen, Zhaohuan Zhan, Fengcheng Yu, Guang Tan

An LLM produces structured Layout-Init through stepwise prompts. Dual-noise prior-preserved diffusion uses this initial layout during noising/denoising to generate Layout-Final.

The formal AAAI paper uses GPT-4o to extract 10000 initial solutions, with six-room ablations. FID, graph-edit compatibility and IoU are separate; one/two-stage comparisons retain their own table context.

**Comparison design.** Cross shared initial layouts with alternative refiners, then fix the refiner when comparing language models; report brief retention and end-to-end time.

## Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

First arXiv: 2026-03-12 · CVPR 2026 Main Conference

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

Sizhong Qin, Ramon Elias Weber, Xinzheng Lu

Discrete room-instance tokens connect floorplan understanding, generation, and editing through a shared representation.

Room-instance token understanding, generation and editing receive separate evaluations. Matched conditions/edit scopes support parsing, raw/postprocessed geometry and unchanged-instance preservation, grouped by text and completion tasks.

**Comparison design.** Use shared room edits and completion masks; measure token interpretation, raw geometry, repaired geometry, and preservation of untouched instances.

## Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning

First online: 2026-03-12 · Publication / issue: 2026-03-12 · Architectural Intelligence

[Paper](https://doi.org/10.1007/s44223-026-00114-w)

Zhenyu Wang, Yufan Meng, Chen Xu, Fang Zheng

Generates gymnasium blocks and detailed plans in two stages. Explicit rules screen outputs, a CNN ranks topology/area-pattern similarity to built precedents, and architects select the next-stage input.

Two hundred collected cases yield 149 original plans; augmentation produces three sets of 434 items. The application generates 120 block candidates. CNN probabilities classify precedent-source labels; functional, area and color-consistency checks occupy separate evaluation stages.

**Comparison design.** Split original projects before augmentation. Within a shared generation source, cross functional defects with valid examples, compare rule/CNN/architect selection and retain pre/post-selection coverage and edit effort.

## The application of a deep reinforcement learning method in performance-based building renovation

First online: 2026-03-12 · Publication / issue: 2026-04 · Journal of Computational Design and Engineering

[Paper](https://doi.org/10.1093/jcde/qwag024)

Anqi Dai, Xinyi Zhang, Mingchun Hu, Xiaohu Liu

A single-agent PPO policy reallocates functions inside fixed room boundaries, using action masks and occupant-activity simulation to guide energy and user-flow objectives.

One standard floor in a Hong Kong educational building has 25 rooms and six function types, with boundaries and function counts fixed. Table 3 reports PPO total annual load of 374,577.67 kWh and total flow distance of 89,868.00 m against the original and GA layouts.

**Comparison design.** Fix room geometry, function counts and activity rules; match PPO/GA simulation calls and measure allocations, noise-adjacency proxies, center-distance proxies, energy and routed travel distances separately.

## Why floor plan object detection breaks under real scans: a controlled study of robustness limits

[2026-03-09 · online] · publication 2026-11 · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107193) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness) · [Project](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6378246) · [Data](https://doi.org/10.5281/zenodo.18890484)

Andrea Carrara, Stavros Nousias, André Borrmann

Paired clean and scanned drawings retain layout and labels while object depiction and backgrounds vary independently.

The outcome is object-detection localization under declared classes, scales, and thresholds.

**Comparison design.** Cross clean, object-shift, and background-shift conditions with native and extracted geometry, tracking errors introduced by parsing.

## Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement

First arXiv: 2026-02-26 · arXiv

[Paper](https://arxiv.org/abs/2602.22507)

Zhuoyang Jiang, Dongqing Zhang, Qingxiang Liu, Yuxuan Liang

Space-syntax analysis extracts circulation graphs and theory-driven functional-distribution measures for post-training guidance.

Version 4 analyzes functional distributions across four residential corpora and 15 countries, evaluating post-training on five diffusion backbones. Matched briefs/reward sweeps support IPD, PIAD, door-path and independent-use comparisons.

**Comparison design.** Sweep theory-guided reward weights on shared briefs, pairing graph integration with actual door-connected routes and independent use judgments.

## Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation

First arXiv: 2026-02-23 · Publication / issue: 2026-07 · IEEE Transactions on Visualization and Computer Graphics

[Paper](https://doi.org/10.1109/tvcg.2026.3665422)

Shidong Wang, Renato Pajarola

An end-to-end diffusion model jointly predicts topological and geometric layout information, consolidating stages otherwise represented by separate networks.

Topology, geometry and user control are evaluated for boundary-conditioned generation. Matched parameters, conditions and inference budgets support joint-versus-staged comparisons through dimensions, door connections, coverage and diversity.

**Comparison design.** Compare joint and staged models under shared parameter and inference budgets, decomposing errors by relation and geometric requirement.

## TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation

First arXiv: 2026-02-06 · First online: 2026-03-30 · Publication / issue: 2026-03-30 · Computer Graphics Forum 2026

[Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

Biao Xiong, Zhen Peng, Ping Wang, Qiegen Liu, Xian Zhong

A two-level VQ-VAE first codes semantic room boxes, then refines local polygons. CodeTree unifies the hierarchy; an autoregressive Transformer samples from boundary conditions.

RPLAN and LIFULL evaluate hierarchical generation separately; abstract RPLAN FID1.84/MSE2.06 retain their definitions. First arXiv February 6 and formal online March 30,2026.

**Comparison design.** Hold code capacity and sampling budget fixed, decomposing reconstruction, room placement, polygon shape, and joint-condition errors.

## Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity

First arXiv: 2026-02-02 · Publication / issue: 2026 · ESANN 2026

[Paper](https://doi.org/10.14428/esann/2026.es2026-75)

Leonardo Stoppani, Davide Bacciu, Shahab Mokarizadeh

Boundary cross-attention strengthens site conditioning, while a condition-specific Diversity Score tracks variation under shared requirements.

Boundary adherence, FID and Diversity Score are reported under fixed boundaries, with comparisons by training duration and guidance. Held-out outlines test the influence of dataset priors on generated distributions.

**Comparison design.** Fix boundary and room conditions, sweep guidance strength, and jointly report validity, FID, diversity, and held-out-outline performance.

## Residential-ECG: AI-driven one-step generation of low-energy residential floor plans

Publication / issue: 2026-02-01 · Sustainable Cities and Society

[Paper](https://doi.org/10.1016/j.scs.2026.107134)

Pengyu Zeng, Yujian Huang, Jun Yin, Yi Zhang, Shuai Lu

An energy surrogate connects to the generator, bringing performance conditioning into one-step residential generation. Predictor and generator retain task-specific evaluation.

Prediction R², candidate-selection gains and generated-layout energy changes belong to different stages; retain original candidates, selected records and generated alternatives separately.

**Comparison design.** Fix weather, schedules, and plan origins, then independently simulate random and optimized outputs while reporting offline and online costs.

## Predicting building layout structure and features via planar duality and graph neural networks

[2026-02 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106681)

Kuntao Hu, Nannan Zhang, Tianning Yao, Ziqi Xu, Xing Chen, Liang Sun

Planar duality adds face adjacency to node–edge representations for joint layout-feature and connectivity prediction.

The data contain 48 plans from nine educational buildings; feature prediction and realized geometry have different outputs.

**Comparison design.** Match data and parameter counts for node–edge versus node–edge–face models, then attach the same decoder and geometric checker.

## Automated generation of housing layouts using graph-rules

Publication / issue: 2026-02 · Computers & Graphics

[Paper](https://doi.org/10.1016/j.cag.2025.104506)

Shiksha, Rohit Lohani, Krishnendra Shekhawat, Arsh Singh, Karan Agrawal

Uses graph rules for adjacency, prohibited adjacency, interior/exterior room placement and circulation, producing room graphs and dimensioned rectangular or orthogonal housing layouts.

Examples cover 1BHK, 2BHK and 3BHK programmes with rectangular outer boundaries and potentially nonrectangular rooms. Manual customization participates in later boundary and room-shape changes.

**Comparison design.** Match room lists, dimensions and allowed adjacencies; report enumerated-graph coverage, geometric realization rate, first-feasible time and manual revisions, grouped by constraint conflict.

## FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs

First online: 2026-01-29 · Publication / issue: 2026-01-29 · Buildings

[Paper](https://doi.org/10.3390/buildings16030558)

Jing Zhong, Ran Luo, Peilin Li, Tianrui Li, Pengyu Zeng, Zhifeng Lei, Tianjing Feng, Jun Yin

Patch-based MAE with a lightweight ViT reconstructs missing regions from visible line/color plans, comparing random and contiguous masking patterns.

The method uses 7000/500/500 training/validation/test images, distinguishing semantic color coding from geometric augmentation. Visible-patch distribution and missing-region geometry shape reconstruction.

**Comparison design.** Keep masks and visible information fixed, testing retained regions, reconstructed room connections, and the effect of different missing-area fractions.

## A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary

First online: 2026-01-22 · Publication / issue: 2026-01-22 · AI for Architecture · CDAC 2024 proceedings (2026)

[Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

Ximing Zhong, Jiadong Liang, Xianchuan Meng

RoomAgent converts bubble diagrams, building boundaries and language requests into room features. RoomGNN predicts wall categories between grid nodes and instantiates 3D room partitions, with subsequent language-driven size and position edits.

Housegan-Grid-derived graphs train wall-category prediction; mean test graph-reconstruction cross-entropy is 0.41. Illustrated generated cases have RAI above 50%; Fig. 2.8(8) has RAI 57% and REI 43%. The chapter was published in 2026 in the CDAC 2024 proceedings.

**Comparison design.** Fix room programmes and boundaries; vary boundary complexity and edit instructions. Measure wall-category errors, room enclosure, door-route connectivity and changes to protected rooms, separating test reconstruction from new-layout generation.

## Multimodal integration for advanced floor plan symbol spotting

[2026-01 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106659)

Jici Xing, Guowei Gao, Tianyi Zeng, Jianga Shang, Yu Han, Zhenghua Tao, Guoying Liu

Raster, geometric, and textual cues support symbol recognition under predefined and predicted vector conditions.

Symbol categories and instances are the outputs; room/opening topology has an additional evaluation interface.

**Comparison design.** Keep drawings fixed while replacing reference vectors with predictions, and measure symbol errors and downstream connectivity changes.

## Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones

First online: 2025-12-23 · Publication / issue: 2026-01-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

Peiying Huang, Yanxiang Yang, Wen Gao, Xing Zheng, Pengyuan Shen

Grid and geometric constraints generate three-dimensional spatial arrangements for an eight-storey office. Simulation and SPEA-2/HypE search connect with RF/SHAP analysis across five climates.

One eight-storey office prototype is evaluated in five city climates, with heating and cooling loads reported separately. Fixed operation supports climate comparisons, followed by prototype holdout and re-simulation of SHAP-guided changes.

**Comparison design.** First vary weather with geometry and operation fixed, then hold out a building type and re-simulate SHAP-motivated spatial changes.

## LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation

 · NeurIPS 2026 Main Conference

[Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

Tongyang Dai, Ruipeng Gao, Feng Liu, Wenqiu Bai, Lingkun Li, Qiang Ni

A latent Brownian bridge connects structural conditions with public indoor floorplans, including open corridors and non-Manhattan geometry. The reported PISF collection contains 3,517 plans.

The 3,517 PISF public-space plans and residential benchmarks receive separate evaluation. Corridor openness, room count and non-Manhattan geometry define groups under matched conditions/sampling, using BIoU, FID, connectivity and geometry.

**Comparison design.** Stratify by corridor openness, room count, and non-axis alignment, tracking connectivity and geometry under equal conditioning information.

## CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation

 · CVPR 2026 Main Conference

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

Hongjin Lian, Jian Ma, Hongjie Chen, Jia Li, Ruizhen Hu, Yu-Kun Lai, Kun Li

Semantic-centroid heatmaps and latent diffusion separate room position from shape. The hierarchy targets large room counts and complex floorplan geometry.

Centroids/sizes, complex room shapes, openings and 3D conversion receive stage-specific evaluation. Matched room counts and structural conditions support SASCH, codebook and latent-diffusion ablations with connectivity, geometry and edit-preservation metrics.

**Comparison design.** Fix room counts and input information, comparing coupled and decoupled position/shape generation, then test geometric scale and conversion sensitivity.

## Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming

Publication / issue: 2026 · KIISE Transactions on Computing Practices

[Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

Sung Woo Hwang, In Kyu Park, Namhyuk Ahn

Seven sequential language agents structure spatial requirements; mixed-integer programming constructs layouts and minimal-infeasible-subset backtracking revises conflicting conditions.

Thirty family scenarios cover 2–4 rooms and 65–137 m². The abstract reports OC 100%, RA 1.000, Adj 0.967 and PC 0.933 for open-space connectivity, room accessibility, adjacency and prompt compliance.

**Comparison design.** Fix briefs, solver time limits and language-model budgets; cross requirement structuring, MIP and conflict backtracking, measuring first-feasible time, individual requirements and revisions.

## LLM-based framework for automated and customized floor plan design

[2025-12 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106512)

Zijin Qiu, Jiepeng Liu, Yantao Wu, Pengkun Liu, Hongtuo Qi, Haobo Liang, Yi Xia

A syntax tree organizes natural-language requirements. Two LLM roles support recognition/augmentation and vector generation, alongside the Tell 2 Floorplan collection.

Automatically augmented labels can inherit the recognition model’s interpretation choices.

**Comparison design.** Separate recognition from generation and compare human-checked versus augmented instructions, with language robustness and geometry measured independently.

## FlexPlan: High-flexibility interactive floorplan design based on ArchiGraph

[2025-12 · publication] · Graphical Models · [Paper](https://doi.org/10.1016/j.gmod.2025.101303)

Zhan Wang, Junhao Wang, Zongpu Li, Hao Su, Pei Lv, Mingliang Xu

ArchiGraph organizes precedent matching, room determination, and layout generation. RelationNet predicts adjacency; BoxNet predicts boxes before alignment and shape processing.

The reported speedup of up to 20 times belongs to a specific comparison and processing stage.

**Comparison design.** Measure each stage plus manual repair for a fixed mid-design change, including unaffected-room preservation and final constraint satisfaction.

## Automated simulation modeling and sustainable performance evaluation for flat layout design

[2025-12 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106556)

Wenli Liu, Zhaoji Wu, Xingyu Tao, Helen H.L. Kwok, Jack C.P. Cheng

Image 2 Sim converts floorplan images into physical models, while GAXGBoost learns room-level performance through whole-apartment error. The interface supplies feedback for design generation.

Windows, balconies, wall thickness, and unsuccessful conversions affect the simulation labels.

**Comparison design.** Compare manual and automatic conversion before surrogate training, retaining mapping errors, conversion failures, and candidate-ranking agreement.

## GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework

First arXiv: 2025-11-29 · CVPR 2026 Findings

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

Pengyu Zeng, Yuqin Dai, Jun Yin, Jing Zhong, Ziyang Han, Chaoyang Shi, ZhanXiang Jin, Maowei Jiang, Yuxing Han, Shuai Lu

Functional and energy evaluators connect filtered training data with feedback-driven generation. The paper reports rationality and ΔEUI for different conditioning variants.

Functional evaluation, energy surrogates and generated candidates receive separate metrics. PDE regression agreement, training-set filtering, generated Rationality and delta-EUI are distinguished, followed by independent simulation of selected/random plans under matched candidate budgets.

**Comparison design.** Match opening treatment and candidate budgets, report energy/function Pareto curves, and independently simulate selected and random plans.

## Controllable and flexible residential floor plan layout design based on multi-agent deep reinforcement learning with layout prior size and similar experience abandon

[2025-11 · publication] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2025.103702)

Gan Luo, Xuhong Zhou, Liang Feng, Jiepeng Liu, Pengkun Liu, Yunzhu Liao, Wenchen Shan, Hongtuo Qi

Multi-agent reinforcement learning combines layout-prior sizes with rejection of similar experiences to improve control over residential arrangements.

Agents, priors, and experience selection provide distinct sources of improvement.

**Comparison design.** Ablate agent coordination, size priors, and experience filtering under identical training interactions and evaluate unfamiliar briefs.

## FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation

[2025-10-27 · publication] · ACM Multimedia 2025 · [Paper](https://doi.org/10.1145/3746027.3754556) · [Project](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf)

Wenming Wu, Tianlei Sheng, Gaofeng Zhang, Liping Zheng

Boundary-related patch construction and semantic labels split floorplan generation into learnable partition and room-interpretation stages.

Patch quality and subsequent semantic labelling contribute distinct errors, especially under complex non-orthogonal boundaries.

**Comparison design.** Hold partitions fixed when comparing label models, then hold labels fixed when varying patch construction; report joint geometry and semantic validity.

## Unified residential floor plan generation with multimodal inputs

[2025-10 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106408)

Pengyu Zeng, Jun Yin, Miao Zhang, Jizhizi Li, Yachao Zhang, Shuai Lu

A unified workflow combines multiple input modalities for residential floorplan generation and conditional design.

Each combination discloses a different amount of spatial information.

**Comparison design.** Cross modality availability and introduce controlled conflicts, reporting per-modality response and joint constraint satisfaction.

## Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner

[2025-10 · publication] · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/TVCG.2025.3559682) · [Code](https://github.com/shidong-wang/DiffPlanner)

Shidong Wang, Renato Pajarola

Direct vector diffusion generates rooms, adjacency, and partitions through staged prediction and training-time alignment mechanisms.

The implementation and experimental variants include geometric post-processing.

**Comparison design.** Compare raw and processed outputs using the same samples, tracking topology, dimensions, repair changes, and total generation time.

## Contrastive Diffusion Guidance for Spatial Inverse Problems

First arXiv: 2025-09-30 · Publication / issue: 2026 · ICLR 2026 Main Conference

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

Sattwik Basu, Chaitanya Amballa, Zhongweiyang Xu, Jorge Vančo Sampedro, Srihari Nelakuditi, Romit Roy Choudhury

Contrastive trajectory–layout embeddings supply a smooth surrogate likelihood for diffusion posterior sampling from walking trajectories.

Movement trajectories are observations. Fixed forward processes and coverage budgets support trajectory consistency, posterior diversity, unobserved-region uncertainty and sample-geometry tests, including surrogate-likelihood ablation.

**Comparison design.** Report trajectory consistency and posterior variation separately, with matched observation coverage and geometric checks on sampled layouts.

## Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model

[2025-09 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106332)

Haolan Zhang, Ruichuan Zhang

Transformer diffusion combines room-level and global conditions for complex multi-unit plans, followed by accessibility checking and correction.

Accessibility depends on the implemented rules and resulting geometry, alongside image or overlap measures.

**Comparison design.** Keep rules and thresholds fixed and report pre/post-correction accessibility, door widths, paths, geometric validity, and additional repair cost.

## AI-based generation and optimization of energy-efficient residential layouts controlled by contour and room number

[2025-08-26 · publication] · Building Simulation · [Paper](https://doi.org/10.1007/s12273-025-1337-4)

Pengyu Zeng, Jun Yin, Yujian Huang, Jing Zhong, Shuai Lu

Genetic search uses room blocks as chromosomes and diffusion/predictor feedback for iterative optimization. The predictor is trained from 71,125 simulated RPLAN layouts; the abstract reports 17.5% energy reduction against its best baseline.

The result concerns the complete iterative workflow under its experimental conditions.

**Comparison design.** Compare search and one-step generation with shared physical settings, separating label construction, training, online search, and independent simulation.

## Prompts to layouts: Hybrid graph neural network and agent-based model for generative architectural design

[2025-08 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106253)

Yangpeng Xin, Ying Zhou, Yuanyuan Liu

GraphSAGE translates requirements into spatial relations before rule-based agents organize rooms.

The abstract reports 150 building samples, with rules and tuning contributing to the total design budget.

**Comparison design.** Hold samples, rule counts, and manual effort fixed while testing new building types and final valid-layout yield.

## FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations

First arXiv: 2025-07-10 · ICML 2026 Main Conference

[Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

Fedor Rodionov, Abdelrahman Eldesokey, Michael Birsak, John Femiani, Bernard Ghanem, Peter Wonka

JSON/XML layouts support diagnostic tasks for distance, visibility, placement, and paths. The benchmark isolates reasoning capabilities used by design workflows.

JSON/XML layouts diagnose distance, visibility, path and placement reasoning. Matched layouts/queries support free-code versus validated-geometry-tool comparisons through execution, numerical correctness, physical constraints and call cost.

**Comparison design.** Compare free Python with verified geometry/solver interfaces using shared layouts, reporting execution, numerical correctness, planning correctness, and cost.

## FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction

First arXiv: 2025-06-12 · eCAADe 2025

[Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

Jun Yin, Pengyu Zeng, Jing Zhong, Peilin Li, Han Zheng, Tiancheng Zeng, Miao Zhang, Jingxuan Li, Shuai Lu

Autoregressive next-room vector prediction adapts a language-model generation process to progressive spatial design.

The eCAADe study connects next-room vector prediction to progressive design. Fixed intermediate conditions and existing rooms support separate generation, preservation, image-metric and geometric checks.

**Comparison design.** Insert conditions midway through generation and measure subsequent-room success, completed-room preservation, repairs, and interaction time.

## Generative AI in architectural design: Application, data, and evaluation methods

[2025-06 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106174) · [Project](https://yonsei.elsevierpure.com/en/publications/generative-ai-in-architectural-design-application-data-and-evalua/)

Suhyung Jang, Hyunsung Roh, Ghang Lee

A review organizes 161 journal studies from 2014–2024 by models, design tasks, input/output representations, and evaluation choices.

Its counts describe the review corpus across architectural design tasks.

**Comparison design.** Map each primary study to its task, statistical unit, and evaluation stage before comparing generation, semantic conversion, and professional checks.

## A review of artificial intelligence methodologies in computational automated generation of high performance floorplans

[2025-04-16 · publication] · npj Clean Energy · [Paper](https://doi.org/10.1038/s44406-025-00002-8)

Ahmed Meselhy, Amal Almalkawi

The review organizes generation, performance evaluation, and optimization as a connected high-performance floorplan workflow.

Its synthesis provides a problem map, with method-specific empirical claims traced to primary studies.

**Comparison design.** Use the generation–conversion–evaluation stages to classify each primary study’s inputs, costs, physical checks, and outcome population.

## FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation

[2025 · bibliographic year] · ACL 2025 Main Conference · [Paper](https://aclanthology.org/2025.acl-long.331/)

Jun Yin, Pengyu Zeng, Haoyuan Sun, Yuqin Dai, Han Zheng, Miao Zhang, Yachao Zhang, Shuai Lu

Architectural preference scoring supports RLHF for floorplan generation. Tables 2–5 report different directions of change for image similarity and professional scoring.

ARS is a reward-model score, while Section 6 contains a separate human evaluation.

**Comparison design.** Score identical candidates using geometric rules, the preference model, and independent architects; retain evaluator and regional subgroups.

## CARD: Cross-modal Agent Framework for Generative and Editable Residential Design

[2025 · bibliographic year] · EMNLP 2025 Main Conference · [Paper](https://aclanthology.org/2025.emnlp-main.473/)

Pengyu Zeng, Jun Yin, Miao Zhang, Yuqin Dai, Jizhizi Li, ZhanXiang Jin, Shuai Lu

Specialized cross-modal agents, point representations, and a knowledge base coordinate residential generation, auditing, and editing.

Tables 1–3 cover non-text, template-text, and free-text inputs; semantic thresholds define a separate criterion from deterministic geometric checks.

**Comparison design.** Match disclosed information and total iteration time, measuring geometric validity and request satisfaction across each input regime.

## Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution

[2024-12-15 · publication] · Expert Systems with Applications · [Paper](https://doi.org/10.1016/j.eswa.2024.125167) · [Project](https://hub.hku.hk/handle/10722/382577)

Peiyang Su, Xiao Lin, Weisheng Lu, Feng Xiong, Ziyu Peng, Yang Lu

Self-organizing agents use perception, planning, and action with Monte Carlo tree search under room-count, area, adjacency, and boundary conditions.

The study addresses complex high-rise residential plans; programme transfer is a separate comparison.

**Comparison design.** Stratify rooms, boundary concavity, and adjacency density, tracking joint validity, first-feasible time, and diversity at equal search budgets.

## WAFFLE: Multimodal Floorplan Understanding in the Wild

First arXiv: 2024-12-01 · Publication / issue: 2025-02 · WACV 2025

[Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

Keren Ganon, Morris Alper, Rachel Mikulinsky, Hadar Averbuch-Elor

Wikimedia Commons supplies 18,556 cross-type drawings with text metadata for understanding, segmentation, and type/boundary-conditioned generation.

Cross-type images and automatically curated text retain distinct provenance. Building/region holdouts support understanding, segmentation, image generation, text agreement and geometric/topological checks, with source rights and dataset versions tracked separately.

**Comparison design.** Hold out building identities and regions, and evaluate type/text consistency, geometric validity, and topology under style transfer.

## Cons2Plan: Vector Floorplan Generation from Various Conditions via a Learning Framework based on Conditional Diffusion Models

[2024-10-28 · publication] · ACM Multimedia 2024 · [Paper](https://doi.org/10.1145/3664647.3680681)

Shibo Hong, Xuhong Zhang, Tianyu Du, Sheng Cheng, Xun Wang, Jianwei Yin

Conditional embeddings and diffusion handle graphs, boundaries, and combined inputs, with specialized node and edge modelling components.

Input conditions and component-specific prediction errors define the architecture comparison.

**Comparison design.** Match disclosed attributes, parameters, and inference budgets when comparing specialized conditional modules with a shared sequence representation.

## Floor plan generation: The interplay among data, machine, and designer

[2024-10-09 · online] · publication 2025-06 · International Journal of Architectural Computing · [Paper](https://doi.org/10.1177/14780771241290649)

Fatemeh Mostafavi, Casper van Engelenburg, Seyran Khademi, Georg Vrachliotis

Quantitative measures and designers’ qualitative judgments are combined on MSD to examine architectural quality in complex floorplans.

The article first appeared online in 2024 and belongs to a 2025 issue; design preference and automatic similarity have separate outcome definitions.

**Comparison design.** Evaluate identical candidates with automated metrics and independent designers, stratifying disagreement by scale, topology, and functional defects.

## FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting

[2024-10 · publication] · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2024.110320) · [Code](https://github.com/JongHwa-Shim/FloorDiffusion) · [Data](https://github.com/JongHwa-Shim/FloorDiffusion/blob/master/datasets.zip)

Jonghwa Shim, Jaeuk Moon, Hyeonwoo Kim, Eenjun Hwang

Parameter-efficient adaptation brings pretrained diffusion into the floorplan domain, while inpainting supports outline and local-space conditions with diverse image outputs.

Image quality, vector parsing, dimensional accuracy, and room connectivity describe different stages.

**Comparison design.** Keep seeds and training budgets fixed across adaptation methods, extracting geometry independently and counting parsing failures in evaluation.

## GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation

[2024-08-29 · manuscript] · publication 2025-04-11 · AAAI 2025 · [Paper](https://doi.org/10.1609/aaai.v39i16.33904) · [Code](https://github.com/SizheHu/GSDiff)

Sizhe Hu, Wenming Wu, Yuntao Wang, Benzhu Xu, Liping Zheng

Diffusion generates wall junctions and a Transformer predicts wall segments. Alignment losses and random-interpolation self-supervision strengthen structural geometry.

The author protocol uses topology and boundary intersection subsets of 757 and 378 samples, respectively, each repeated five times.

**Comparison design.** Reuse the exact condition-specific subsets and repeats, separating junction error, edge connectivity, final geometry, and variation across runs.

## MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes

[2024-07-14 · manuscript] · publication 2024-11-05 · ECCV 2024 · [Paper](https://doi.org/10.1007/978-3-031-73636-0_4) · [Code](https://github.com/caspervanengelenburg/msd) · [Project](https://caspervanengelenburg.github.io/msd-eccv24-page/) · [Data](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings)

Casper van Engelenburg, Fatemeh Mostafavi, Emanuel Kuhn, Yuntae Jeon, Michael Franzen, Matthias Standfest, Jan van Gemert, Seyran Khademi

A benchmark for building complexes expands floorplan evaluation to whole-floor structures, many rooms, and more varied geometry.

Room counts and scene scale specify a different evaluation population from small-apartment datasets.

**Comparison design.** Stratify room count and whole-floor complexity, fixing access-graph semantics and testing non-axis-aligned conditions separately.

## Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)

[2024-02 · publication] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2023.105243) · [Project](https://bilab.engineering.nyu.edu/projects/ai-arch)

Keundeok Park, Semiha Ergan, Chen Feng

Shared/private area organization, visibility, and connectivity are compared between real residential layouts and House-GAN++ outputs to examine implicit architectural rules.

RPLAN and the evaluated generator define the population for the selected rules.

**Comparison design.** Hold adjacency and areas fixed while varying doors and sightlines; compare privacy judgments, reachability, and regional conventions.

## MaskPLAN: Masked Generative Layout Planning from Partial Input

 · CVPR 2024 Main Conference

[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

Hang Zhang, Anton Savov, Benjamin Dillenburger

A graph-based dynamically masked autoencoder completes layouts from partial room attributes and adjacency conditions.

Partial attributes and adjacency conditions define visible inputs. Fixed masks, attribute types and room counts support missingness-grouped geometry, input-preservation and relation metrics, with completion and free generation reported separately.

**Comparison design.** Use identical masks and attributes across models, reporting reconstructed geometry, preserved input, and relation satisfaction by missingness level.

## HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising

[2023 · bibliographic year] · CVPR 2023 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) · [Code](https://github.com/aminshabani/house_diffusion)

Mohammad Amin Shabani, Sepidehsadat Hosseini, Yasutaka Furukawa

Continuous and discrete denoising jointly generate room and door polygon corners under graph conditions.

The supplied room graph and corner counts form part of the input information.

**Comparison design.** Match graphs and corner-count conditions before comparing parallelism, corner sharing, door connectivity, and geometric validity.

## WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs

[2022-07-22 · publication] · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3528223.3530135) · [Code](https://github.com/cgjiahui/WallPlan) · [Project](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf)

Jiahui Sun, Wenming Wu, Ligang Liu, Wenjie Min, Gaofeng Zhang, Liping Zheng

Wall junctions and segments form a native graph representation with room semantics learned through graph traversal and prediction.

Section 7 describes learned constraint satisfaction and counterexamples under supplied conditions.

**Comparison design.** Record condition satisfaction before and after repair, with wall continuity, room semantics, and sampling diversity evaluated separately.

## Generative Layout Modeling using Constraint Graphs

[2021-10 · publication] · ICCV 2021 Main Conference · [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)

Wamiq Para, Paul Guerrero, Tom Kelly, Leonidas Guibas, Peter Wonka

Autoregressive element and constraint-graph generation is followed by linear-programming-based geometric solving.

Generated constraints and their geometric feasibility are distinct stages of the process.

**Comparison design.** Compare solver acceptance and rejected graph types under matched constraints, then report feasible-solution time and geometric objectives.

## Graph2Plan: Learning Floorplan Generation from Layout Graphs

[2020-04-27 · manuscript] · publication 2020-08-12 · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3386569.3392391) · [Code](https://github.com/HanHan55/Graph2plan) · [Data](https://github.com/HanHan55/Graph2plan)

Ruizhen Hu, Zeyu Huang, Yuhan Tang, Oliver Van Kaick, Hao Zhang, Hui Huang

Layout graphs and building boundaries condition a network that supports precedent retrieval and sparse user guidance.

Relations pass through graph, image, box, and geometric-refinement interfaces.

**Comparison design.** Hold retrieved graphs and boundaries fixed and inspect adjacency, dimensions, and protected rooms after each representation change.

## Data-driven interior plan generation for residential buildings

[2019-11-08 · publication] · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3355089.3356556) · [Project](https://wutomwu.github.io/publications/2019-DeepLayout/paper.pdf) · [Data](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform)

Wenming Wu, Xiao-Ming Fu, Rui Tang, Yuhan Wang, Yu-Hao Qi, Ligang Liu

RPLAN supports data-driven residential generation through a room-first, wall-second learning pipeline.

Regional residential patterns and raster-to-vector rules define the data and realization setting.

**Comparison design.** Split by building origin and compare the learned stages with shared refinement, measuring room placement, wall geometry, and transfer.
