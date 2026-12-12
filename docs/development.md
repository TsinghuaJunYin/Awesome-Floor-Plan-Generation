# From Floorplan Generation to Verifiable Architectural Design

The [experimental guide](evidence.md) records conditions and values for preference alignment, iterative feedback, physical performance, progressive generation, tool use, and ergonomics. This page connects those findings to a historical method map and concrete comparison designs.

## Method development and the changing object of control

| Stage | Representative work | Contribution | Evaluation focus |
| --- | --- | --- | --- |
| 2006–2018: explicit constraints and editing | [OCP, 2012](https://doi.org/10.1016/j.aei.2012.01.002), [graphical conditions, 2016](https://doi.org/10.1016/j.autcon.2016.09.009), [GADG, 2018](https://doi.org/10.1016/j.autcon.2018.07.017) | Relational solving, graphical preferences, and precedent transformations support controllable layouts. | Orthogonal and irregular geometry, topological existence, and dimensional feasibility. |
| 2010–2014: probabilistic and performance generation | [Residential building layouts](https://doi.org/10.1145/1882261.1866203), [generation and thermal evaluation](https://doi.org/10.1016/j.enbuild.2014.06.016) | Functional programmes, stochastic optimization, and physical evaluation form early design loops. | Explicit-solving and physical-computation baselines with matched objectives. |
| 2019: data-driven residential distributions | [RPLAN](https://doi.org/10.1145/3355089.3356556) | Large residential collections support learned layout distributions. | Geographic habits, dataset defects, duplication, and evaluation splits. |
| 2020: topological conditions | [Graph2Plan](https://doi.org/10.1145/3386569.3392391), [House-GAN](https://doi.org/10.1007/978-3-030-58452-8_10) | Room relations and user conditions become explicit model inputs. | Adjacency, door reachability, and geometric realization as separate measures. |
| 2022–2023: native walls and vectors | [WallPlan](https://doi.org/10.1145/3528223.3530135), [HouseDiffusion](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) | Wall graphs and corners expose geometry directly to generation and checking. | Joint consistency of topology, dimensions, and boundaries. |
| 2023–2025: language, partial input, and preference | [Tell2Design](https://aclanthology.org/2023.acl-long.820/), [MaskPLAN](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html), [FloorPlan-LLaMa](https://aclanthology.org/2025.acl-long.331/) | Briefs, unfinished sketches, and professional preferences enter training and interaction. | Input information, intent preservation, geometric validity, and independent preference evaluation. |
| 2026: common representations and larger scales | [FMLM](https://arxiv.org/abs/2604.04859), [CG-Floor](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html), [FreeLayout](https://doi.org/10.1016/j.aei.2026.105110) | Unified syntax, complex room counts, and whole-floor hierarchies expand the task interface. | Building-type, geographic, and complexity-stratified transfer. |
| 2026: verification and performance feedback | [GreenPlanner](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html), [RLVR](https://aclanthology.org/2026.findings-acl.1326/), [FloorSight](https://arxiv.org/abs/2611.38814) | Checks, rewards, and certification participate in generation. | The represented constraint set and preservation through downstream conversion. |

## Progressive interaction makes preservation measurable

[iPLAN](https://openaccess.thecvf.com/content/CVPR2022/html/He_iPLAN_Interactive_and_Procedural_Layout_Planning_CVPR_2022_paper.html) establishes staged human interaction. [FloorPlan-DeepSeek](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf) connects multimodal inputs with next-room vector prediction. Their relationship makes expressible conditions, preservation after edits, and interaction cost useful measures of subsequent progress.

## Unified syntax defines a task interface

[FMLM](https://arxiv.org/html/2604.04859) represents boundaries, rooms, and doors as token sequences. Natural-language LLM integration and multi-level design remain additional research directions in its discussion. Evaluating syntax, semantic interpretation, and geometric realization separately makes the contribution of each interface clear.

## Verifiable rewards define an explicit objective set

[Floor-plan RLVR](https://arxiv.org/html/2605.14117) connects generation to computable requirements. Its stated scope motivates additional evaluation channels for evacuation, accessibility, daylight, structure, and local rules. Raw candidate validity, repeated-sampling budgets, and final selected validity can reveal how reward improvements translate into useful outputs.

## Certification has a representation-specific scope

[FloorSight](https://arxiv.org/html/2611.38814) combines exact feasible states and certification for defined monotone room-graph requirements. Area, windows, and site boundaries belong to subsequent geometric conditions. Section 8 observes that downstream layout realization can lose certified requirements, providing a concrete transition to investigate.

## Residential evaluation connects task briefs with regional use

[HouseBench](https://arxiv.org/html/2612.01873) uses hidden-reference briefs and defect-level assessment for two-dimensional, single-storey housing. Its Chinese residential context specifies the use assumptions behind the evaluation. Separate physical-performance and cross-region tests can extend this assessment toward additional design decisions.

## Research questions with controlled comparisons

### 1. Trace each requirement through representation changes

Follow the same requirement through language, room graphs, doors and walls, and vector geometry. An independent checker can record retention after each conversion and identify newly introduced failures. Compare final-only checking, graph-stage checking, and checking after every transition under a shared sampling budget. [FMLM](https://arxiv.org/html/2604.04859) and [FloorSight](https://arxiv.org/html/2611.38814) provide complementary interfaces for this design.

### 2. Match feedback to the property being evaluated

Deterministic geometry can evaluate overlap, boundary containment, and door connectivity. Professional review or calibrated preference models can assess spatial experience. Physical models can evaluate energy and daylight under specified conditions. A shared experiment can compare scalar aggregation with staged feedback, reporting validity, preference wins, and performance Pareto fronts. This connects [FloorPlan-LLaMa](https://aclanthology.org/2025.acl-long.331/), [RLVR](https://aclanthology.org/2026.findings-acl.1326/), and [GreenPlanner](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html).

### 3. Test surrogate error where optimization concentrates candidates

Fix climate, envelope, and schedules. Compare random generation, surrogate optimization, and optimization followed by independent simulation. Record ranking agreement, simulated savings of selected candidates, and error by climate. [Residential-ECG](https://doi.org/10.1016/j.scs.2026.107134) and [GreenPlanner](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html) motivate this separation of prediction and search behaviour.

### 4. Partition geographic transfer by building identity and origin

The [2026 domain-transfer study](https://arxiv.org/abs/2607.06483) and HouseBench's regional setting motivate source-aware evaluation. Transfer the same model among RPLAN, Swiss Dwellings, and MagicPlan while grouping duplicates by building or drawing origin. Report geometry, circulation, functional organization, and preference separately. This preserves both architectural diversity and the identity of the evaluated population.

### 5. Include precedent adaptation as a practical baseline

[Spatial Precedent](https://arxiv.org/abs/2612.00528) connects retrieval, deformation, and traceable design origins. Compare retrieval plus adaptation with new generation under shared briefs. Include manual correction time and measure complex topology, local-edit cost, and unfamiliar requirements. These outcomes can locate the value of new combinations relative to precedent-library coverage.

## Topic reading routes

| Direction | Companion guide |
| --- | --- |
| Integrated method overview | [Representations, evaluation, and research questions](research-brief.md) |
| Physical performance | [Search, low-energy training distributions, and independent simulation](performance-evidence.md) |
| Interaction | [Editing cost, shape range, and symbolic-to-image preservation](interaction-and-shape.md) |
| Explicit constraints and renovation | [Historical solvers, module representations, and spatial–structural coordination](constraints-and-reuse.md) |
| Geometric interfaces | [Scale, generation, and three-dimensional conversion](code-status.md) |


## 2026:Privacy labels and representation transitions

- [2026-04-06 · public date] **[A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes](https://doi.org/10.1080/17452007.2026.2651208)** · Architectural Engineering and Design Management · [Paper](https://doi.org/10.1080/17452007.2026.2651208)

- [2026-05 · public date] **[C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model](https://ieeexplore.ieee.org/document/11582704/)** · CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582704/)

- [2026-07-11 · public date] **[A visual privacy-aware plan layout generation framework](https://doi.org/10.1080/13467581.2026.2686914)** · Journal of Asian Architecture and Building Engineering · [Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

- [2026-09-08 · public date] **[Gradient-based representation for open-plan residential layout generation with architectural evaluation](https://doi.org/10.1016/j.foar.2026.07.013)** · Frontiers of Architectural Research · [Paper](https://doi.org/10.1016/j.foar.2026.07.013)


## 2026: Requirement solving, topology and selection

- [2026 · Publication / issue] **[Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)** · KIISE Transactions on Computing Practices · [Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)
- [2026-06-04 · First arXiv] · Publication 2026-09-13 **[HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3)** · ECCV 2026 · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)
- [2026-08-07 · First online] **[A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning](https://doi.org/10.1061/JCCEE5.CPENG-7723)** · Journal of Computing in Civil Engineering · [Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)
- [2026-10-01 · Publication / issue] **[Cascaded generative design framework for modular prefabricated buildings involving multi-performance response](https://doi.org/10.1016/j.enbuild.2026.117818)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117818)
- [2026-10-16 · First online] **[Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach](https://doi.org/10.1108/ECAM-06-2026-1251)** · Engineering, Construction and Architectural Management · [Paper](https://doi.org/10.1108/ECAM-06-2026-1251)
- [2026-12 · Publication / issue] **[Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement](https://doi.org/10.1016/j.compind.2026.104527)** · Computers in Industry · [Paper](https://doi.org/10.1016/j.compind.2026.104527)


## 2026: Search, renovation and assessment

- [2026-02 · Publication / issue] **[Automated generation of housing layouts using graph-rules](https://doi.org/10.1016/j.cag.2025.104506)** · Computers & Graphics · [Paper](https://doi.org/10.1016/j.cag.2025.104506)
- [2026-03-12 · First online] **[Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning](https://doi.org/10.1007/s44223-026-00114-w)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00114-w)
- [2026-03-12 · First online] **[The application of a deep reinforcement learning method in performance-based building renovation](https://doi.org/10.1093/jcde/qwag024)** · Journal of Computational Design and Engineering · [Paper](https://doi.org/10.1093/jcde/qwag024)
- [2026-04-26 · Conference] **[Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)
- [2026-06-05 · First online] **[Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)
- [2026-09-07 · Conference] **[Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency](https://orca.cardiff.ac.uk/id/eprint/187075/)** · eCAADe 2026 · [Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)


## 2026: Rule feedback, grammar benchmarks and joint wall graphs

- [2026-01-22 · First online] **[A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2)** · AI for Architecture · CDAC 2024 proceedings (2026) · [Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

RoomAgent converts bubble diagrams, building boundaries and language requests into room features. RoomGNN predicts wall categories between grid nodes and instantiates 3D room partitions, with subsequent language-driven size and position edits.

- [2026-04-26 · Conference] **[Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

Deterministic shape grammar supplies aligned parti, wall–door–window and furnished-plan sequences. Fixed models and splits compare direct and two-stage mappings; SSIM and expert FPVI track appearance, functionality and drafting quality.

- [2026-05-26 · First online] **[Automated Building Layout Generation and Evaluation through Stakeholder Values](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)** · Journal of Architectural Engineering · [Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

VALGEN generates building layouts with a force-based method, computes seven geometric performance indicators, then maps them to stakeholder-weighted value scores for interactive comparison.

- [2026-07-13 · First online] **[Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766)** · IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

Single-stage Graph Beta Diffusion jointly generates wall-junction coordinates and edges, conditioned on junction count. Noise-scheduled Manhattan alignment supplies an orthogonality training signal.

- [2026-09-07 · Conference] **[Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/)** · eCAADe 2026 · [Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

ComplyScan represents spaces, adjacency and containment in a hierarchical parametric graph. Rule functions query the building root; a Julia validator returns element-level feedback to the design interface after layout edits.
