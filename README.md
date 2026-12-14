# Awesome AI Floorplan Generation

Spatial representations, constraint solving, geometric editing, professional preferences, and performance feedback.

[Web edition](index.html) · [Research Insights](docs/insights.md) · [Paper Catalogue](docs/papers.md) · [Publication Index](docs/by-source.md) · [Datasets and Evaluation](docs/benchmarks.md) · [Method Overview](docs/research-brief.md) · [Key Experiments](docs/evidence.md) · [Development](docs/development.md) · [Author Resources](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Two-stage diffusion with area constraints](assets/figures/university-research-diffusion-2026-fig-02.png)](assets/figures/university-research-diffusion-2026-fig-02.png)

**Two-stage diffusion with area constraints.** A circulation stage precedes functional-space generation, while a statistical network incorporates functional-area proportions.

Figure 2 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](docs/benchmarks.md) · [Author code and implementations](docs/software.md) · [Source index](docs/by-source.md)

## Contents

- [News](#news)
- [Research Insights](#research-insights)
- [Papers by topic](#papers-by-topic)
  - [Surveys](#surveys)
  - [Constraint solving and precedent adaptation](#constraint-solving-and-precedent-adaptation)
  - [Graphs and adversarial generation](#graphs-and-adversarial-generation)
  - [Diffusion and vector generation](#diffusion-and-vector-generation)
  - [Language and interactive design](#language-and-interactive-design)
  - [Performance-driven design](#performance-driven-design)
  - [Data and evaluation](#data-and-evaluation)
- [Datasets and evaluation](docs/benchmarks.md)
- [Publication index](docs/by-source.md)

- [Classics and foundations](#classics-and-foundations)

## Data and metrics

[Datasets and evaluation](docs/benchmarks.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![From architectural drawings to model conditions](assets/figures/university-research-diffusion-2026-fig-01.png)](assets/figures/university-research-diffusion-2026-fig-01.png)

**From architectural drawings to model conditions.** Annotation, augmentation and scale conversion turn drawings into boundary, geometric-proportion and functional-area conditions.

Figure 1 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## Code and data

[Author implementations and resources](docs/software.md) · [Source index](docs/by-source.md)

## News


- **2026-12-13:** Added 4 attributed paper figures connecting methods, results and evaluation.

- **2026-12-11:** Added 24 study protocols connecting graph requirements, numeric constraints, retrieval adaptation and joint room/furniture editing. Original inputs, sampling budgets and geometry-stage outcomes accompany the comparisons.

- **2026-12-11:** Updated 15 studies with hierarchical conditioning, vector codebooks, health-oriented spatial rewards and performance-design settings. Publication dates, evaluation units and staged outputs accompany the method comparisons.

- **2026-12-10:** Added ComplyScan’s hierarchical rule feedback, a controlled grammar/pix2pix benchmark, VALGEN’s stakeholder-value mapping, RoomAgent’s wall-category generation and single-stage Graph Beta Diffusion. Five protocol entries align splits, structural metrics, expert review and selection stages.

- **2026-12-10:** Added five studies on graph-rule generation, stagnation-triggered search, gymnasium assessment and functional/climate-aware renovation. Expanded six study protocols and verified TextPLAN’s first-online date and thresholded accuracy definition.

- **2026-12-10:** Added six studies on MIP conflict recovery, modular multi-performance design, K-D tree generation, corridor-floor search, bubble-diagram planning and accessibility-guided opening generation. Expanded the paired protocols and HomeWorld author resources.

- **2026-12-10:** Added [C²Plan](https://ieeexplore.ieee.org/document/11582704/) projection, [GAN–GAT/Revit](https://doi.org/10.1080/17452007.2026.2651208), [continuous open-plan fields](https://doi.org/10.1016/j.foar.2026.07.013), and [privacy-aware generation](https://doi.org/10.1080/13467581.2026.2686914), with stage-specific comparisons and the privacy dataset entry.

- **2026-12-10 · Topic update:** [LayoutGen](https://link.springer.com/article/10.1007/s44163-026-02481-9) connects retrieval with geometric feedback. [PlanFinder evaluation](https://www.mdpi.com/2075-5309/16/13/2502) traces candidate selection and architectural criteria. Foundations cover data, graph constraints, walls, and vector denoising.

- **2026-12-10 · Literature update:** [FLOORA](https://arxiv.org/abs/2609.36064) connects architectural syntax, preference, and verification. [CoPlan](https://arxiv.org/abs/2612.05197) connects requirement retention with interactive revision. [Research-building diffusion](https://www.mdpi.com/2075-5309/16/12/2348) adds circulation staging and area control.

- **2026-12-10 · Research guide update:** Constraint solving and renovation, shape and interaction, performance workflows, experimental comparisons, and geometric-scale interfaces now share connected English guides. Paired outcomes retain their input conditions, comparison populations, units, and computational budgets.
- **2026-12-09 · Collection update:** The paper catalogue now connects constraint solving, graph generation, vector diffusion, interactive design, and performance interfaces through topic and publication indexes. The evaluation guide groups seven resources by task, statistical unit, input conditions, and comparison protocol.
- **2026-12 · HouseBench:** [Hidden-reference briefs and defect-level review](https://arxiv.org/abs/2612.01873) connect residential generation to requirement satisfaction, functional organization, circulation, and daylight and ventilation.
- **2026-12 · AURA:** [Geometry repair and EnergyPlus model construction](https://doi.org/10.1016/j.buildenv.2026.115387) connect early layout sketches to airflow and thermal comparisons through svg2plan and plan2eplus.

## Research Insights


### 1. Spatial representation: carry room relations through to doors, walls and routes

- **From relation graphs to usable plans.** [Graph2Plan](https://doi.org/10.1145/3386569.3392391) jointly models room graphs and building boundaries;[HouseDiffusion](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) jointly generates room and door corners;[HomeWorld](https://doi.org/10.1007/978-3-032-37335-9_3) generates partitions and door/window attachments separately. Compare whether adjacency becomes door connectivity, clearance and whole-home reachability, and recheck global routes after local edits.
- **Connectivity and planar embedding have different costs.** The 5M-parameter [Graph Beta Diffusion](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation) model reports 9.5% disconnection versus 18.2% for GSDiff, but 36.6% versus 2.3% crossing-edge samples. At 1000 sampling steps, runtimes are 13.25 and 12.65 seconds per sample. Report connectivity, crossings, room enclosure and repaired results together, including sampling and repair costs.
- **Constraints must survive representation changes.** [C²Plan](https://ieeexplore.ieee.org/document/11582704/) projects boundary and area constraints during denoising. Conversion from vector layouts to Revit or continuous fields to drawings also needs area, opening and circulation checks. Retain paired generated, converted and repaired outputs.


[![Trace vector polygons into walls, doors and engineering semantics](assets/figures/engineering-semantic-cad-bim-fig-04.png)](assets/figures/engineering-semantic-cad-bim-fig-04.png)

**Trace vector polygons into walls, doors and engineering semantics.** PolyPlan parses HouseDiffusion polygons and adjacency, regularizes coordinates and wall axes, and generates openings and engineering–semantic JSON. Track geometry, openings and connectivity through each stage.

Figure 4 · Yujia Xie et al. · [Paper](https://www.mdpi.com/2075-5309/16/17/3422) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Rules and solvers: turn violations into specific edits

- **Separate prediction, solving and feedback.** [Neural-Guided Layout](https://doi.org/10.1016/j.autcon.2023.104962) predicts topology/geometry before optimization produces an orthogonal drawing;[Floor-Plan-RLVR](https://aclanthology.org/2026.findings-acl.1326/) encodes connectivity, dimensions and area in verifiable rewards;[LayoutGen](https://link.springer.com/article/10.1007/s44163-026-02481-9) retrieves precedents/rules and revises SVG through deterministic checks. Compare individual and joint constraint satisfaction and time to the first feasible result.

[![Inspect staged generation through error distributions](assets/figures/university-research-diffusion-2026-fig-05.png)](assets/figures/university-research-diffusion-2026-fig-05.png)

**Inspect staged generation through error distributions.** The research-building diffusion study compares single-stage and two-stage area-ratio errors. Preserve percentage error and image-proportion axes, and interpret the distributions alongside functional-area conditions and sampling settings.

Figure 5 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Conflict feedback should identify what to change.** The [seven-agent/MIP approach](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130) traces requirements through minimal infeasible subsets;[ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf) returns element-level rule feedback. Record the triggering clause, affected spaces and retention of original requirements for each edit to compare solver, agent and manual intervention.

### 3. Preferences and evaluators: specify what a score improvement means

- **Functional quality and image distribution can move differently.** In [FloorPlan-LLaMa](https://aclanthology.org/2025.acl-long.331/) category-conditioned experiments, RLHF changes FID from 15.92 to 16.72 and the functional score from 6.27 to 7.18. Report geometric checks, reward scores and blinded architect assessments separately on the same candidates.

[![Read design differences by professional sub-indicator](assets/figures/university-research-diffusion-2026-fig-09.png)](assets/figures/university-research-diffusion-2026-fig-09.png)

**Read design differences by professional sub-indicator.** Reference and AI plans are compared across spatial organization, functional-space morphology, and innovation/inspiration. Means, error bars and test annotations connect aggregate assessments to individual design criteria.

Figure 9 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Label provenance shapes selection signals.** [Visual-privacy generation](https://doi.org/10.1080/13467581.2026.2686914) selects training samples through AHP weights and entrance visibility; the [gymnasium evaluator](https://doi.org/10.1007/s44223-026-00114-w) constructs classes from built precedents and generated plans with functional defects. Independent-project tests and source-balanced defect samples help distinguish performance learning from provenance recognition.
- **Separate feasibility from preference ranking.** [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) maps seven geometric measures to stakeholder weights. In the 1400-square-metre [corridor-apartment case](https://doi.org/10.1108/ECAM-06-2026-1251), changing apartment-mix targets switches the preferred A2/A3 solution. Retain feasible candidates before varying weights to distinguish design improvements from changed objectives.

[![Professional evaluation of reference and generated plans](assets/figures/university-research-diffusion-2026-fig-08.png)](assets/figures/university-research-diffusion-2026-fig-08.png)

**Professional evaluation of reference and generated plans.** Score distributions separate spatial organization, functional-space morphology, design inspiration and overall assessment.

Figure 8 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Data and conditions: vary input information and training scale separately

- **More input can affect metrics differently.** In [TextPLAN](https://doi.org/10.1016/j.autcon.2026.107037) structured-prompt experiments, 60% input gives FID 5.39 versus 5.84 at 100%. The protocol fixes north orientation and maps 512 pixels to 20 metres. Track condition fulfillment, position accuracy and image distribution alongside the training-mask distribution.

[![Define completion conditions through visible patches](assets/figures/fp-mae-fig-04.png)](assets/figures/fp-mae-fig-04.png)

**Define completion conditions through visible patches.** FP-MAE pairs original plans with randomly masked inputs. Visible-patch locations and counts define the input conditions; retain masking strategy, representation and evaluation regions when comparing completions.

Figure 4 · Jing Zhong et al. · [Paper](https://www.mdpi.com/2075-5309/16/3/558) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Intermediate drawings carry supervision.** The [shape-grammar benchmark](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits) fixes pix2pix and data splits across five training scales, with an SSIM plateau after approximately 1000 pairs. Wall/door/window inputs already specify openings and partitions; evaluate two-stage systems with both reference and predicted intermediate drawings, and report functional quality and cascading errors.
- **Diversity depends on the equivalence relation.** The [floorplan-clustering study](https://doi.org/10.1016/j.autcon.2017.03.017) compares four descriptors on 72 EPSAP plans while retaining rotation and reflection differences. Fixed-north and alignment-permitted protocols produce different groups; report topology diversity, outline variation and orientation-dependent performance separately.


[![Retain room semantics alongside drawing representations](assets/figures/fp-mae-fig-03.png)](assets/figures/fp-mae-fig-03.png)

**Retain room semantics alongside drawing representations.** FP-MAE’s colored subset distinguishes bathrooms, living rooms, kitchens, balconies and bedrooms through a common legend. The examples show room composition and outline variation within the residential representation.

Figure 3 · Jing Zhong et al. · [Paper](https://www.mdpi.com/2075-5309/16/3/558) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. Performance-driven design: trace layouts into structure, behavior and simulation

- **Check conversion before interpreting physical gains.** Across three apartment cases,[AURA](https://doi.org/10.1016/j.buildenv.2026.115387) repairs geometry with svg 2plan and builds EnergyPlus models with Airflow Network through plan 2eplus. Check layout, thermal-zone and opening mappings while keeping weather, materials and schedules consistent.

[![Connect generated layouts to CAD/BIM through a shared intermediate layer](assets/figures/engineering-semantic-cad-bim-fig-01.png)](assets/figures/engineering-semantic-cad-bim-fig-01.png)

**Connect generated layouts to CAD/BIM through a shared intermediate layer.** The engineering–semantic framework routes semantic rasters, graphs and polygons through shared JSON into CAD and BIM. The workflow links transformation quality, time and human–machine comparisons to these stages.

Figure 1 · Yujia Xie et al. · [Paper](https://www.mdpi.com/2075-5309/16/17/3422) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Professional interfaces require different outputs.** [RC-GNN](https://doi.org/10.1016/j.autcon.2026.107189) generates preliminary shear walls from room adjacency, and office ABM adds occupant behavior. The [modular multi-performance workflow](https://doi.org/10.1016/j.enbuild.2026.117818) also varies layouts, window sizes and envelope materials. Separate layout-only gains from joint parameter changes, and retain structural, circulation and physical outcomes individually.

### 6. Tasks and editing: evaluate shared requirements within explicit change limits

- **Use common briefs and localized defects.** [HouseBench](https://arxiv.org/abs/2612.01873) organizes 300 homes into briefs with hidden reference plans, combining geometric/topological checks and defect-level reviews across requirements, rooms, functional organization, circulation, and daylight/ventilation. Retain defect locations and architect checks so they can become local editing instructions.

[![Map structural elements into tool-readable inputs](assets/figures/planfinder-polish-evaluation-2026-fig-05.png)](assets/figures/planfinder-polish-evaluation-2026-fig-05.png)

**Map structural elements into tool-readable inputs.** The PlanFinder study illustrates Revit wall-reference adjustments, with red lines marking wall paths around structural elements. Retain original elements and the geometry actually supplied to the tool when comparing outputs.

Figure 5 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Renovation freedom determines comparison difficulty.** The [educational-building PPO study](https://doi.org/10.1093/jcde/qwag024) reallocates functions among 25 existing rooms. Moving boundaries or allowing local demolition creates a larger design space. Specify permitted actions, and report room-center distance, door-route distance, total occupant travel and the actual extent of changes separately.


[![Ground comparisons in the same reference apartments](assets/figures/planfinder-polish-evaluation-2026-fig-02.png)](assets/figures/planfinder-polish-evaluation-2026-fig-02.png)

**Ground comparisons in the same reference apartments.** The PlanFinder study presents nine reference apartments with unit identifiers, areas and architectural elements. Use the same outlines, entrances, windows and fixed elements to specify shared comparison conditions.

Figure 2 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers by topic

### Surveys

- [2025-06 · publication] **[Generative AI in architectural design: Application, data, and evaluation methods](https://doi.org/10.1016/j.autcon.2025.106174)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106174) · [Project](https://yonsei.elsevierpure.com/en/publications/generative-ai-in-architectural-design-application-data-and-evalua/)

- [2025-04-16 · publication] **[A review of artificial intelligence methodologies in computational automated generation of high performance floorplans](https://doi.org/10.1038/s44406-025-00002-8)** · npj Clean Energy · [Paper](https://doi.org/10.1038/s44406-025-00002-8)

### Constraint solving and precedent adaptation

- [2026-11-30 · First arXiv] **[Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528)** · arXiv · [Paper](https://arxiv.org/abs/2612.00528)

- [2026-11-28 · First arXiv] **[FloorSight: Constraint-Guided Generation of Floorplan Room Graphs](https://arxiv.org/abs/2611.38814)** · arXiv · [Paper](https://arxiv.org/abs/2611.38814)

- [2026-10-16 · First online] **[Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach](https://doi.org/10.1108/ECAM-06-2026-1251)** · Engineering, Construction and Architectural Management · [Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

- [2026-09-07 · Conference] **[Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency](https://orca.cardiff.ac.uk/id/eprint/187075/)** · eCAADe 2026 · [Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

- [2026-09-07 · Conference] **[Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/)** · eCAADe 2026 · [Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

- [2026-09 · publication] **[Single-Agent RL approach for path planning and floor plan design in dynamic environments](https://doi.org/10.1016/j.aei.2026.104461)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104461)

- [2026-07-15 · Publication / issue] **[A deep reinforcement learning-driven method for generating alternative architectural spatial layouts](https://doi.org/10.1016/j.jobe.2026.117198)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117198)

- [2026-07 · Publication / issue] **[Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings](https://doi.org/10.1016/j.autcon.2026.106878)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.106878)

- [2026-06-19 · First arXiv] **[DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159)** · arXiv · [Paper](https://arxiv.org/abs/2606.21159)

- [2026-02 · Publication / issue] **[Automated generation of housing layouts using graph-rules](https://doi.org/10.1016/j.cag.2025.104506)** · Computers & Graphics · [Paper](https://doi.org/10.1016/j.cag.2025.104506)

- [2026 · Publication / issue] **[Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)** · KIISE Transactions on Computing Practices · [Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

- [2025-11 · publication] **[Controllable and flexible residential floor plan layout design based on multi-agent deep reinforcement learning with layout prior size and similar experience abandon](https://doi.org/10.1016/j.aei.2025.103702)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2025.103702)

- [2024-12-15 · publication] **[Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution](https://doi.org/10.1016/j.eswa.2024.125167)** · Expert Systems with Applications · [Paper](https://doi.org/10.1016/j.eswa.2024.125167) · [Project](https://hub.hku.hk/handle/10722/382577)

### Graphs and adversarial generation

- [2026-09-08 · public date] **[Gradient-based representation for open-plan residential layout generation with architectural evaluation](https://doi.org/10.1016/j.foar.2026.07.013)** · Frontiers of Architectural Research · [Paper](https://doi.org/10.1016/j.foar.2026.07.013)

- [2026-09 · publication] **[HyperMB: A hypergraph representation and learning framework for modular building layout design decisions](https://doi.org/10.1016/j.aei.2026.104799)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104799)

- [2026-06-03 · First online] **[Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow](https://doi.org/10.1007/s44223-026-00123-9)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00123-9)

- [2026-06 · Publication / issue] **[Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)** · CVPR 2026 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

- [2026-04-06 · public date] **[A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes](https://doi.org/10.1080/17452007.2026.2651208)** · Architectural Engineering and Design Management · [Paper](https://doi.org/10.1080/17452007.2026.2651208)

- [2026-03-30 · First online] **[Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

### Diffusion and vector generation

- [2026-12 · Publication / issue] **[Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement](https://doi.org/10.1016/j.compind.2026.104527)** · Computers in Industry · [Paper](https://doi.org/10.1016/j.compind.2026.104527)

- [2026-11 · Publication / issue] **[FreeLayout: Free range multi-modal input to free form floorplan generation](https://doi.org/10.1016/j.aei.2026.105110)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.105110)

- [2026-10 · Publication / issue] **[Masked irregular layout planning from partial input with fused modalities](https://doi.org/10.1016/j.autcon.2026.107120)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

- [2026-07-13 · First online] **[Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766)** · IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

- [2026-06-11 · online] **[Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model](https://www.mdpi.com/2075-5309/16/12/2348)** · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/12/2348)

[![Generated layouts under shared boundary conditions](assets/figures/university-research-diffusion-2026-fig-04.png)](assets/figures/university-research-diffusion-2026-fig-04.png)

**Generated layouts under shared boundary conditions.** Compare reference layouts and model outputs under the same boundary maps, following circulation, region shape and functional organization.

Figure 4 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


- [2026-05 · public date] **[C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model](https://ieeexplore.ieee.org/document/11582704/)** · CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582704/)

- [2026-02-23 · First arXiv] · Publication 2026-07 **[Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/tvcg.2026.3665422)** · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/tvcg.2026.3665422)

- [2026-02-06 · First arXiv] · Publication 2026-03-30 **[TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation](https://doi.org/10.1111/cgf.70360)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

- [2026-02-02 · First arXiv] · Publication 2026 **[Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://doi.org/10.14428/esann/2026.es2026-75)** · ESANN 2026 · [Paper](https://doi.org/10.14428/esann/2026.es2026-75)

- [2026-01-29 · First online] **[FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs](https://doi.org/10.3390/buildings16030558)** · Buildings · [Paper](https://doi.org/10.3390/buildings16030558)


[![Compare masks and reconstructions through aligned columns](assets/figures/fp-mae-fig-05.png)](assets/figures/fp-mae-fig-05.png)

**Compare masks and reconstructions through aligned columns.** FP-MAE aligns original plans, masked inputs, reconstructions and reconstructions combined with visible regions. The columns distinguish preservation of observed content from completion of missing structure across masking patterns.

Figure 5 · Jing Zhong et al. · [Paper](https://www.mdpi.com/2075-5309/16/3/558) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- [2026 · Publication / issue] **[LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation](https://neurips.cc/virtual/2026/poster/152710)** · NeurIPS 2026 Main Conference · [Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

- [2026 · Publication / issue] **[CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html)** · CVPR 2026 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

- [2025-10-27 · publication] **[FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation](https://doi.org/10.1145/3746027.3754556)** · ACM Multimedia 2025 · [Paper](https://doi.org/10.1145/3746027.3754556) · [Project](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf)

- [2025-10 · publication] **[Unified residential floor plan generation with multimodal inputs](https://doi.org/10.1016/j.autcon.2025.106408)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106408)

- [2025-10 · publication] **[Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner](https://doi.org/10.1109/TVCG.2025.3559682)** · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/TVCG.2025.3559682) · [Code](https://github.com/shidong-wang/DiffPlanner)

- [2025-09-30 · First arXiv] · Publication 2026 **[Contrastive Diffusion Guidance for Spatial Inverse Problems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html)** · ICLR 2026 Main Conference · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

- [2025-09 · publication] **[Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model](https://doi.org/10.1016/j.autcon.2025.106332)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106332)

- [2024-10-28 · publication] **[Cons2Plan: Vector Floorplan Generation from Various Conditions via a Learning Framework based on Conditional Diffusion Models](https://doi.org/10.1145/3664647.3680681)** · ACM Multimedia 2024 · [Paper](https://doi.org/10.1145/3664647.3680681)

- [2024-10 · publication] **[FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting](https://doi.org/10.1016/j.jobe.2024.110320)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2024.110320) · [Code](https://github.com/JongHwa-Shim/FloorDiffusion) · [Data](https://github.com/JongHwa-Shim/FloorDiffusion/blob/master/datasets.zip)

- [2024-08-29 · manuscript] · publication 2025-04-11 **[GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904)** · AAAI 2025 · [Paper](https://doi.org/10.1609/aaai.v39i16.33904) · [Code](https://github.com/SizheHu/GSDiff)

- [2024 · Publication / issue] **[MaskPLAN: Masked Generative Layout Planning from Partial Input](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)** · CVPR 2024 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

### Language and interactive design

- [2026-12-03 · manuscript] **[CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory](https://arxiv.org/abs/2612.05197)** · arXiv · [Paper](https://arxiv.org/abs/2612.05197)

- [2026-10-15 · First arXiv] **[RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366)** · arXiv · [Paper](https://arxiv.org/abs/2610.21366)

- [2026-10-15 · online] **[An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations](https://link.springer.com/article/10.1007/s44163-026-02481-9)** · Discover Artificial Intelligence · [Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

- [2026-09-28 · manuscript] **[FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design](https://arxiv.org/abs/2609.36064)** · arXiv · [Paper](https://arxiv.org/abs/2609.36064) · [Code](https://github.com/AutodeskAILab/floora)

- [2026-08-07 · First online] **[A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning](https://doi.org/10.1061/JCCEE5.CPENG-7723)** · Journal of Computing in Civil Engineering · [Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

- [2026-06-05 · First online] **[Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

- [2026-06-04 · First arXiv] · Publication 2026-09-13 **[HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3)** · ECCV 2026 · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

- [2026-06 · Publication / issue] **[ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091)** · Information Fusion · [Paper](https://doi.org/10.1016/j.inffus.2025.104091)

- [2026-05-18 · First arXiv] **[HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932)** · arXiv · [Paper](https://arxiv.org/abs/2605.18932)

- [2026-05-13 · First arXiv] · Publication 2026-07 **[Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://aclanthology.org/2026.findings-acl.1326/)** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

- [2026-04-06 · First arXiv] **[Unified Vector Floorplan Generation via Markup Representation](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html)** · CVPR 2026 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

- [2026-03-12 · First arXiv] **[Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html)** · CVPR 2026 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

- [2026-01-22 · First online] **[A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2)** · AI for Architecture · CDAC 2024 proceedings (2026) · [Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

- [2025-12 · publication] **[LLM-based framework for automated and customized floor plan design](https://doi.org/10.1016/j.autcon.2025.106512)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106512)

- [2025-12 · publication] **[FlexPlan: High-flexibility interactive floorplan design based on ArchiGraph](https://doi.org/10.1016/j.gmod.2025.101303)** · Graphical Models · [Paper](https://doi.org/10.1016/j.gmod.2025.101303)

- [2025-08 · publication] **[Prompts to layouts: Hybrid graph neural network and agent-based model for generative architectural design](https://doi.org/10.1016/j.autcon.2025.106253)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106253)

- [2025-06-12 · First arXiv] **[FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)** · eCAADe 2025 · [Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

- [2025 · bibliographic year] **[FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation](https://aclanthology.org/2025.acl-long.331/)** · ACL 2025 Main Conference · [Paper](https://aclanthology.org/2025.acl-long.331/)

- [2025 · bibliographic year] **[CARD: Cross-modal Agent Framework for Generative and Editable Residential Design](https://aclanthology.org/2025.emnlp-main.473/)** · EMNLP 2025 Main Conference · [Paper](https://aclanthology.org/2025.emnlp-main.473/)

- [2024-11-19 · First arXiv] · Publication 2026 **[HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417)** · AAAI 2026 · [Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

### Performance-driven design

- [2026-12-01 · publication] **[AURA: Automated universal floor plan replication for airflow and thermal analysis](https://doi.org/10.1016/j.buildenv.2026.115387)** · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115387) · [Code](https://github.com/juliet29/p1gen) · [Data](https://data.mendeley.com/datasets/3hx2jr44jb/1)

- [2026-12-01 · Publication / issue] **[Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357)** · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

- [2026-10-01 · Publication / issue] **[Cascaded generative design framework for modular prefabricated buildings involving multi-performance response](https://doi.org/10.1016/j.enbuild.2026.117818)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

- [2026-09 · publication] **[An integrated intelligent design framework for modular buildings: From multi-shape layout generation to structural performance comparison](https://doi.org/10.1016/j.jobe.2026.117382)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117382)

- [2026-07-11 · public date] **[A visual privacy-aware plan layout generation framework](https://doi.org/10.1080/13467581.2026.2686914)** · Journal of Asian Architecture and Building Engineering · [Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

- [2026-05-26 · First online] **[Automated Building Layout Generation and Evaluation through Stakeholder Values](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)** · Journal of Architectural Engineering · [Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

- [2026-04-26 · Conference] **[Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

- [2026-04-09 · First arXiv] **[What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation](https://diglib.eg.org/handle/10.2312/egs20261019)** · Eurographics 2026 Short Papers · [Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

- [2026-04 · Publication / issue] **[Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning](https://doi.org/10.1016/j.dibe.2026.100934)** · Developments in the Built Environment · [Paper](https://doi.org/10.1016/j.dibe.2026.100934)

- [2026-03-12 · First online] **[The application of a deep reinforcement learning method in performance-based building renovation](https://doi.org/10.1093/jcde/qwag024)** · Journal of Computational Design and Engineering · [Paper](https://doi.org/10.1093/jcde/qwag024)

- [2026-02-22 · First online] **[Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics](https://doi.org/10.1016/j.enbuild.2026.117213)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

- [2026-02-01 · Publication / issue] **[Residential-ECG: AI-driven one-step generation of low-energy residential floor plans](https://doi.org/10.1016/j.scs.2026.107134)** · Sustainable Cities and Society · [Paper](https://doi.org/10.1016/j.scs.2026.107134)

- [2025-12-23 · First online] **[Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones](https://doi.org/10.1016/j.jobe.2025.115028)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

- [2025-12 · publication] **[Automated simulation modeling and sustainable performance evaluation for flat layout design](https://doi.org/10.1016/j.autcon.2025.106556)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106556)

- [2025-11-29 · First arXiv] **[GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)** · CVPR 2026 Findings · [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

- [2025-08-26 · publication] **[AI-based generation and optimization of energy-efficient residential layouts controlled by contour and room number](https://doi.org/10.1007/s12273-025-1337-4)** · Building Simulation · [Paper](https://doi.org/10.1007/s12273-025-1337-4)

### Data and evaluation

- [2026-12-01 · First arXiv] **[HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873)** · arXiv · [Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

- [2026-11 · publication] **[Room-level conditional graph neural networks for shear wall layout generation in high-rise buildings](https://doi.org/10.1016/j.autcon.2026.107189)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107189)

- [2026-10 · publication] **[BlueprintAgent: Constraint-Triggered Targeted Revisits for Simulation-Ready Generation from Scanned Structural Blueprints](https://aclanthology.org/2026.findings-emnlp.634/)** · EMNLP 2026 Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.634/)

- [2026-08-26 · publication] **[A Unified Engineering–Semantic Framework for Transforming AI-Generated Residential Floor Plans into CAD Drawings and BIM Models](https://doi.org/10.3390/buildings16173422)** · Buildings · [Paper](https://doi.org/10.3390/buildings16173422)


[![Trace room topology into door and wall objects](assets/figures/engineering-semantic-cad-bim-fig-03.png)](assets/figures/engineering-semantic-cad-bim-fig-03.png)

**Trace room topology into door and wall objects.** TopoPlan extracts rooms, adjacency and openings from House-GAN++ outputs, then regularizes coordinates and wall axes into engineering–semantic objects. Its stages separate parsing, cleanup and object generation.

Figure 3 · Yujia Xie et al. · [Paper](https://www.mdpi.com/2075-5309/16/17/3422) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- [2026-07-07 · First arXiv] **[Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation](https://arxiv.org/abs/2607.06483)** · arXiv · [Paper](https://arxiv.org/abs/2607.06483)

- [2026-06-24 · online] **[AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing](https://www.mdpi.com/2075-5309/16/13/2502)** · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/13/2502)


[![Separate candidate generation, rules and professional assessment](assets/figures/planfinder-polish-evaluation-2026-fig-03.png)](assets/figures/planfinder-polish-evaluation-2026-fig-03.png)

**Separate candidate generation, rules and professional assessment.** The PlanFinder protocol links input apartments, mandatory/supplementary criteria and designer assessment. Each apartment receives 2–3 candidates; track candidate selection, architectural conditions and the evaluation matrix when interpreting comparisons.

Figure 3 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- [2026-05-15 · Publication / issue] **[Deep learning and computer vision for small residential space layout generation and quantitative evaluation](https://doi.org/10.1016/j.jobe.2026.116144)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.116144)

- [2026-04-26 · Conference] **[Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

- [2026-03-12 · First online] **[Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning](https://doi.org/10.1007/s44223-026-00114-w)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00114-w)

- [2026-03-09 · online] · publication 2026-11 **[Why floor plan object detection breaks under real scans: a controlled study of robustness limits](https://doi.org/10.1016/j.autcon.2026.107193)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107193) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness) · [Project](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6378246) · [Data](https://doi.org/10.5281/zenodo.18890484)

- [2026-02-26 · First arXiv] **[Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement](https://arxiv.org/abs/2602.22507)** · arXiv · [Paper](https://arxiv.org/abs/2602.22507)

- [2026-02 · publication] **[Predicting building layout structure and features via planar duality and graph neural networks](https://doi.org/10.1016/j.autcon.2025.106681)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106681)

- [2026-01 · publication] **[Multimodal integration for advanced floor plan symbol spotting](https://doi.org/10.1016/j.autcon.2025.106659)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106659)

- [2025-07-10 · First arXiv] **[FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations](https://proceedings.mlr.press/v306/rodionov26a.html)** · ICML 2026 Main Conference · [Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

- [2024-12-01 · First arXiv] · Publication 2025-02 **[WAFFLE: Multimodal Floorplan Understanding in the Wild](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html)** · WACV 2025 · [Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

- [2024-10-09 · online] · publication 2025-06 **[Floor plan generation: The interplay among data, machine, and designer](https://doi.org/10.1177/14780771241290649)** · International Journal of Architectural Computing · [Paper](https://doi.org/10.1177/14780771241290649)

- [2024-07-14 · manuscript] · publication 2024-11-05 **[MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes](https://doi.org/10.1007/978-3-031-73636-0_4)** · ECCV 2024 · [Paper](https://doi.org/10.1007/978-3-031-73636-0_4) · [Code](https://github.com/caspervanengelenburg/msd) · [Project](https://caspervanengelenburg.github.io/msd-eccv24-page/) · [Data](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings)

- [2024-02 · publication] **[Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)](https://doi.org/10.1016/j.autcon.2023.105243)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2023.105243) · [Project](https://bilab.engineering.nyu.edu/projects/ai-arch)

### Classics and foundations

- [2023 · bibliographic year] **[HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html)** · CVPR 2023 Main Conference · [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) · [Code](https://github.com/aminshabani/house_diffusion)

- [2022-07-22 · publication] **[WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs](https://doi.org/10.1145/3528223.3530135)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3528223.3530135) · [Code](https://github.com/cgjiahui/WallPlan) · [Project](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf)

- [2021-10 · publication] **[Generative Layout Modeling using Constraint Graphs](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)** · ICCV 2021 Main Conference · [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)

- [2020-04-27 · manuscript] · publication 2020-08-12 **[Graph2Plan: Learning Floorplan Generation from Layout Graphs](https://doi.org/10.1145/3386569.3392391)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3386569.3392391) · [Code](https://github.com/HanHan55/Graph2plan) · [Data](https://github.com/HanHan55/Graph2plan)

- [2019-11-08 · publication] **[Data-driven interior plan generation for residential buildings](https://doi.org/10.1145/3355089.3356556)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3355089.3356556) · [Project](https://wutomwu.github.io/publications/2019-DeepLayout/paper.pdf) · [Data](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform)
