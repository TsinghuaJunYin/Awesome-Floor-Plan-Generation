# Key Experiments: Results and Comparison Conditions

Input conditions, training data, rendering, and selection vary across studies. The comparisons below retain each paper's own settings and reference methods. They provide an experimental map for interpreting mechanisms and designing controlled follow-up studies.

## FloorPlan-LLaMa: professional preference and image-distribution measures

[ACL 2025 Section 5.4 and Tables 2–5](https://aclanthology.org/2025.acl-long.331/) report image measures and ARS on publication page 6647.

| Class-conditioned generation | Without RLHF | With RLHF | Outcome |
| --- | --- | --- | --- |
| FID ↓ | 15.92 | 16.72 | Image-distribution distance increases. |
| Functionality ↑ | 6.27 | 7.18 | Functional score increases. |
| Flow ↑ | 5.91 | 6.53 | Circulation score increases. |
| Overall ↑ | 6.31 | 6.62 | Overall score increases. |

Text-conditioned generation has the same directional pattern: FID changes from 15.43 to 16.73, while Overall rises from 7.08 to 7.25. ARS uses the paper's FloorPlan-MPS scoring system. Independent human evaluation appears separately in Section 6.

A shared candidate set can receive reward-model scores, independent expert review, and deterministic geometric checks. Comparing disagreement by defect type can test whether preference improvements transfer across evaluators and regions. These channels connect the optimized objective to observable architectural properties.

## CARD: input modality identifies the relevant comparison

[EMNLP 2025 Tables 1–3](https://aclanthology.org/2025.emnlp-main.473/) cover non-text, template-text, and free-text tasks on publication pages 9309–9310.

| Input | Within-paper comparison | Result |
| --- | --- | --- |
| Non-text room blocks | CARD / HouseDiffusion | FID 8.41 / 28.72. |
| Template text | CARD / Tell2Design | FID 7.65 / 11.01; micro IoU 0.89 / 0.77. |
| Free text | CARD / Holodeck | FID 11.4 / 21.2. |

Section 4.3 evaluates similarity thresholds of 0.7, 0.8, and 0.9 over 100 test groups. Average iterations are 1.8, 3.1, and 4.9, respectively; each iteration averages 70.6 seconds. Threshold and iteration budget therefore form part of the outcome.

A controlled interaction study can fix input information and compare success against total time or model-call budgets. Final door connectivity, dimensions, and boundary compliance provide architectural checks alongside the feedback criterion. This makes cross-modal organization and iteration measurable through the complete workflow.

## GreenPlanner: predictor, training distribution, and generator outcomes

[CVPR 2026 Findings Sections 4.4–4.6](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html) report Tables 2–3 and Figure 4 on publication pages 8601–8602.

Table 2 gives PDE regression against EnergyPlus as R² 0.99 and MSE 0.46. Across 100 runs, reported totals are 7.3 milliseconds and 1.2 × 10⁶ milliseconds for the comparison. These describe predictor fit and computation in that experiment.

Section 3.3 constructs a filtered and regenerated training collection. Its 100% compliance refers to the retained training samples under the implemented conditions. Table 3 separately measures generated outputs:

| Variant | ΔEUI | Rationality |
| --- | --- | --- |
| Graph conditioning with green constraints | −10.4% | 58.8% |
| Corresponding graph variant without green-performance constraints | −2.5% | 61.6% |
| Boundary conditioning with green constraints | −13.1% | 66.3% |

Figure 4 describes random insertion of a small number of openings for some baselines lacking doors or windows. Opening treatment therefore accompanies cross-method energy results. A shared evaluation can report EUI, functional validity, and opening rules together, then independently simulate optimized candidates.

## FloorPlan-DeepSeek: progressive generation adds process-level outcomes

The [eCAADe 2025 conference manuscript](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf) reports experiments and discussion on publication pages 182–183. The [conference programme](https://ecaade2025.metu.edu.tr/sessions-04-september-2025-thursday/) identifies the title and authors.

Next-room vector prediction connects multimodal inputs with progressive generation. Reported image results are FID 16.465, PSNR 76.564, and SSIM 0.934. The discussion identifies complex semantics, detailed opening conditions, multi-level design, and mixed use as further directions.

A process-level test can introduce a new requirement midway through generation. Measure subsequent-room success, preservation of completed rooms, repairs, and interaction time under shared preprocessing. This connects the next-room mechanism to a designer's ability to revise an evolving plan.

## FloorplanQA: tool benefits vary with the spatial task

[ICML 2026 Table 2](https://proceedings.mlr.press/v306/rodionov26a.html), paper page 8, compares GPT-4.1 on HSSD layouts with and without a Python interpreter.

| Task | Original | With tool | Change in percentage points |
| --- | --- | --- | --- |
| Pair Distance | 56.0 | 99.0 | +43.0 |
| View Angle | 55.0 | 96.0 | +41.0 |
| Max Box | 7.5 | 3.0 | −4.5 |
| Shortest Path | 25.0 | 12.5 | −12.5 |

The analysis connects numerical gains with remaining errors in boundary contact, collision definitions, and incomplete search. FloorplanQA evaluates structured spatial reasoning. A tool-interface experiment can compare freely generated Python, verified geometric primitives or solvers, and their combination. Executability, numerical correctness, planning correctness, and total cost describe complementary outcomes.

## A map of controlled follow-up experiments

| Question | Motivating methods | Shared comparison | Outcomes |
| --- | --- | --- | --- |
| How do preference and geometry interact? | FloorPlan-LLaMa and HouseBench. | Apply preference scores, blind review, and deterministic checks to identical candidates. | Score correlations, hard-constraint failures, evaluator-group differences. |
| Where do topological requirements change during realization? | [FloorSight Section 8](https://arxiv.org/html/2611.38814) and [constraint-graph generation](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html). | Recheck the same conditions after graph, polygon, and door/wall conversion. | Stage-wise retention, infeasibility, and repair cost. |
| How do energy and function trade off? | GreenPlanner and the [Seoul multiobjective study](https://doi.org/10.1016/j.buildenv.2026.115357). | Sweep performance-reward weights under fixed conditions and independent simulation. | Pareto fronts, valid-candidate yield, surrogate/simulator ranking agreement. |
| What does interaction gain under a shared budget? | CARD, FloorPlan-DeepSeek, and [iPLAN](https://openaccess.thecvf.com/content/CVPR2022/html/He_iPLAN_Interactive_and_Procedural_Layout_Planning_CVPR_2022_paper.html). | Compare one-shot generation, repeated sampling, and feedback iteration within equal time. | Success–budget curves, preservation outside edits, operation counts. |
| Which tool interface supports each spatial task? | FloorplanQA and [RLVR](https://aclanthology.org/2026.findings-acl.1326/). | Provide verified interfaces for collision, visibility, and shortest paths. | Execution, numerical and planning correctness, and cost. |

These proposed designs connect the cited results through explicit controls and outcome definitions.

## Physical scale connects geometry with simulation

[CG-Floor's conversion interface](code-status.md) supports reference and predicted physical scales. A shared plan can therefore be evaluated under alternative scale estimates. Edge lengths, door widths, areas, and physical outputs expose the consequences of scale recovery. The [performance guide](performance-evidence.md) follows this interface into independent simulation.

## Implicit rules connect topology with residential experience

[Park, Ergan, and Feng](https://doi.org/10.1016/j.autcon.2023.105243) examine shared/private area organization, visibility, and connectivity in RPLAN and House-GAN++ outputs. Their analysis provides specific architectural properties for evaluating generated residential plans.

Hold room connections and area conditions fixed while changing doors and sightlines. Measure reachability, visibility from the entrance into private rooms, and independent architect judgments. Regional-use groups provide a further comparison axis. This design can determine how privacy-related experience varies among plans with the same connectivity result.

The [interaction guide](interaction-and-shape.md) also distinguishes image reconstruction, design completion, shape generation, and architectural usability. These task definitions supply appropriate conditions for comparing partial-input and editing methods.

## What a Comfortable World: ergonomic cost and interior coverage

The [Eurographics 2026 Short Paper 3 programme](https://eg2026.github.io/program/) identifies the title, authors, and track. [Sections 5–6 and Table 1](https://arxiv.org/html/2604.08411v1) report the following comparison:

| Metric | Cross-entropy baseline with the same architecture | Ergonomic loss |
| --- | --- | --- |
| Ergonomic cost in metres ↓ | 0.502 | 0.353 |
| Full interior coverage in percent ↑ | 79.83 | 74.19 |
| Parsable sequences in percent ↑ | 99.93 | 99.93 |

The test conditions include the ground-truth boundary and entrance door. The loss primarily represents proximity among rooms and between rooms and the entrance. Room-count and room-type controls, logical errors, and geometric coverage remain relevant to interpreting the result.

A loss-weight sweep can measure proximity, coverage, door-connected feasible routes, and independent architectural preference together. The [author implementation](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) supplies baseline and loss configurations for such a comparison. This links the optimized distance objective with actual circulation through the generated geometry.

## Wall graphs and complex whole-floor search provide complementary controls

[WallPlan](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf) jointly predicts geometry and room semantics through wall junctions and segments. Section 7 describes learned constraint satisfaction and examples that violate input requirements. Per-condition checking can therefore accompany its wall-level control.

[MCTS-MAS](https://doi.org/10.1016/j.eswa.2024.125167) preprocesses room counts, areas, adjacency, and outer boundaries. Self-organizing agents use perception, planning, and action with Monte Carlo tree search to construct complex high-rise residential plans. The [institutional abstract](https://hub.hku.hk/handle/10722/382577) describes this search and adaptation mechanism.

A common evaluation can stratify room count, boundary concavity, and adjacency density. Compare constraint search, wall-graph generation, and deterministic repair under shared sampling or search budgets. Report per-constraint satisfaction, whole-plan joint validity, time to first feasible plan, and diversity after repair. [MSD](https://caspervanengelenburg.github.io/msd-eccv24-page/) adds whole-floor and non-axis-aligned conditions for testing scale transfer.

## Retrieval, parsing, and architectural evaluation form distinct stages

[GNN precedent recommendation](https://doi.org/10.1016/j.jobe.2023.106378) approximates graph-edit distance for retrieval. The [2025 floorplan-analysis review](https://doi.org/10.1016/j.autcon.2025.106378) organizes boundaries, types, objects, and text. [Jang and colleagues](https://doi.org/10.1016/j.autcon.2025.106174) review 161 architectural-generation journal studies from 2014–2024, showing uneven coverage of design stages, representations, and evaluation.

A shared brief can receive separate scores for precedent matching, candidate geometry, semantic door/wall recovery, and architectural conditions. Time and final valid-candidate yield connect retrieval reuse with generation from a new brief. This can distinguish library coverage from useful recombination.

## Rotation and reflection define diversity equivalence

[Rodrigues and colleagues](https://www.mafalda-sampayo.com/pdfs/2017rodriguesrodriguessampayogaspargomesantunes.pdf), Sections 1–2 on publication pages 49–50, compare four shape descriptors. They fix Ward hierarchical clustering and Euclidean distance on 72 EPSAP-generated detached-house plans. Their descriptors preserve rotations and reflections to retain site and orientation context.

Compare fixed-north and rotation-aligned outline distances on the same candidates, then add room-connectivity and spatial-type differences. Independent reviewers can select representative plans before shared-condition orientation evaluation. Unique topologies, shape-group coverage, and selection time make the diversity comparison useful for design browsing.

## Scan depiction and predicted vectors expose extraction errors

The [2026 scan study](https://doi.org/10.1016/j.autcon.2026.107193) changes object depiction and background while preserving layouts and labels. Strict localization degrades more readily than coarse detection. [Multimodal symbol recognition](https://doi.org/10.1016/j.autcon.2025.106659) tests predefined and predicted vectors separately. Figure 10 of [SCG segmentation](https://repos.hcu-hamburg.de/bitstream/hcu/1063/1/1-s2.0-S0926580524003856-main.pdf) illustrates differences when deriving connectivity from pixel outputs.

Use native geometric and semantic truth to construct clean-rendering, object-depiction, and background-shift conditions. Cross these with reference and predicted vectors. Report opening localization, room connectivity, and dimension error, attributing changes to generation or extraction. [DAnO Sections 3–6](https://doi.org/10.1016/j.aei.2025.103761) add a queryable semantic layer. Comparing geometric and knowledge-graph rules can measure repairs, erroneous changes, and preservation of correct relationships.

## Survey dates and data coverage retain distinct meanings

The [AEC drawing review](https://doi.org/10.1016/j.autcon.2026.107296) first appeared online on 2026-10-05 and belongs to a 2027 issue. Its perception-to-engineering perspective complements generation-focused reviews. [CFP](https://doi.org/10.1016/j.autcon.2025.106023) and [MLSTRUCT-FP](https://doi.org/10.1016/j.autcon.2023.105132) expand drawing types and whole-floor settings. Annotation objects can be aligned explicitly with the semantics required by each generation task.

## Sparse trajectories and joint interiors change available information

[CoGuide, ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) infers floorplans from trajectories. Contrastive embeddings smooth likelihood guidance through a non-differentiable forward process. Multiple layouts can explain a trajectory, motivating separate evaluation of observed-region consistency and posterior variation in unobserved space.

[Nestwork, CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) jointly represents rooms and furniture in a heterogeneous graph. The [institutional description](https://sites.gatech.edu/research/spotlight-2026/) explains joint modelling and conditions of varying completeness. Compare rooms-then-furniture generation, joint generation, and post-generation repair under shared briefs, candidate counts, and total time. Measure room relations, furniture placement, openings, and edit preservation together.

[BlueprintAgent, EMNLP 2026 Findings](https://aclanthology.org/2026.findings-emnlp.634/) uses constraint-triggered local revisits for structural extraction. Its mechanism motivates comparing final filtering, full-image retry, and entity-level revisiting with the same validator. Repair rate, unintended changes, calls, and preservation outside edited regions define a focused interface experiment.

## Dual graphs and semantic views connect features with usable geometry

[DualGAT](https://doi.org/10.1016/j.autcon.2025.106681) adds face adjacency to node–edge representations. Its tasks include 21-dimensional node features and connectivity prediction on 48 plans from nine educational buildings. With data and parameter count fixed, a node–edge versus node–edge–face comparison can precede a shared geometric decoder and checker.

[Multiple spatial views](https://doi.org/10.1016/j.autcon.2021.104041) transform BIM room data into functional views with semi-automatic spatial classification. Tracking area, adjacency, and use interpretation before and after conversion can locate semantic changes. [Constraint methods](constraints-and-reuse.md) provide dimensional comparators, and [physical interfaces](performance-evidence.md) connect these outputs with simulation.

## Building identity and type support evaluation beyond residential collections

[WAFFLE, WACV 2025](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) organizes 18,556 web floorplans across building types, regions, and drawing formats. Section 3 describes sources; Section 5 demonstrates text- and structure-conditioned generation. The [author repository](https://github.com/TAU-VAILab/WAFFLE) connects data organization, fine-tuning, and model entry points.

Building- and region-grouped holdouts can distinguish duplicate drawings, type transfer, and drawing-style transfer. Report building-type recognition, text/legend consistency, geometric validity, and topology. This connects churches, schools, castles, and residential drawings to explicitly defined transfer conditions.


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


## Controlled grammar, joint wall graphs and interactive assessment

| Study | Reported setting and observation | Comparison object |
| --- | --- | --- |
| [Grammar benchmark](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits) | 71,334 source sequences; five training sizes; U-Net/PatchGAN, batch 4, maximum 100 epochs, validation-L1 early stopping; SSIM plateaus near 1,000 pairs; two-reviewer FPVI adjudication | Fixed splits/rendering; direct mapping, oracle WDW and predicted-WDW cascades |
| [Graph Beta Diffusion](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation) | 74,000/3,000/3,000 split;3,000 generated graphs; FID 19.14 versus 149.86 without alignment;5M parameters; about 72 RTX3090 training hours | Junction-count conditioning, graph rendering and 1,000 sampling steps; structural errors and distributional similarity |
| [RoomAgent](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) | Mean wall-category reconstruction cross-entropy 0.41; Fig. 2.8(8) RAI 57% / REI 43%; two language-edit examples | Reconstruction, conditional generation and editing assessed separately |
| [ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf) | Quarto Palazzo reuse demonstration with area, opening and accessibility rules from an RGEU configuration | Fixed structure/rule version; localized triggers and edits |
| [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) | Seven geometric indicators mapped to weighted values; abstract reports hundreds of candidates with 90% uniqueness | Retained candidate geometry, indicator matrix and stakeholder weights |

Graph Beta reports 13.25/12.65 seconds per sample and 5/29M parameters for its model/GSDiff on RTX3090 at batch 1. HouseGAN++ has bubble-diagram conditioning, retained as a separate task definition. Disconnected graphs 9.5/18.2% and crossing samples 36.6/2.3% are separate measurements; penetration distance describes sub-pixel T-junction deviations and larger intersections.

Grammar expert review covers training sizes 500, 1,000, 2,000 and 5,000, with ten outputs per condition. FPVI combines function and drafting as 0.8 FPR + 0.2 DPR. The 10,000-pair setting belongs to the image/data-scaling experiment. Read the fixed-architecture saturation point together with convergence and training cost.
