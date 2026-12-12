# Explicit Constraints, Spatial Editing, and Building Reuse

Constraint modelling gives floorplan generation a long methodological foundation. Its contributions span feasibility, search, interaction, and the preservation of spatial relationships. Organizing these methods by decision helps identify the increment supplied by a contemporary generator.

## From arrangement optimization to editable spatial relations

| Work | Mechanism | Task and conditions |
| --- | --- | --- |
| [Annealed neural network, 2006](https://doi.org/10.1016/j.autcon.2005.07.002) | Combines a Hopfield representation with simulated annealing. | Combinatorial arrangement, illustrated with 28 hospital facilities. The DOI contains 2005; the publication issue is 2006. |
| [Block algebra and constraint satisfaction, 2012](https://doi.org/10.1016/j.aei.2012.01.002) | OCP combines qualitative spatial relations with quantitative constraints. | Orthogonal layouts with alternative topological choices under explicit relational definitions. |
| [EASE, 2016](https://doi.org/10.1016/j.autcon.2016.05.020) | Construction heuristics, constraint scoring, and evolutionary operators explore multi-level spatial layouts. | A library case evaluates form and parameter choices; constraint weights guide design exploration. |
| [Graphical input for irregular layouts, 2016](https://doi.org/10.1016/j.autcon.2016.09.009) | Image patterns, region merging, subgraph matching, and simulated annealing connect visual preferences with partitioning. | Geometric, topological, and graphical similarity within the defined layout task. |
| [GRFP enumeration, 2018](https://doi.org/10.1016/j.autcon.2018.03.037) | Enumerates general rectangular floorplans and studies necessary conditions for a corresponding adjacency graph. | Rectangular rooms and outer boundaries; topology and dimensional feasibility have separate conditions. |
| [GADG graph transformations, 2018](https://doi.org/10.1016/j.autcon.2018.07.017) | Edits the dual graph of a precedent through relation-preserving or addition/deletion rules. | Rectangular-plan generation after specified graph changes, with edit feasibility and preservation as natural evaluation targets. |

Graphical controls and precedent editing therefore have explicit historical comparators. A modern method can show its contribution through additional condition types, broader geometry, reduced repair effort, or improved search efficiency.

## Three architectural decisions represented in 2026 studies

[Single-Agent RL](https://doi.org/10.1016/j.aei.2026.104461) uses PPO to place doors dynamically during navigation. Its feedback links path-policy learning with environment modification. Door configuration is the evaluated subtask; crowd behaviour and specific evacuation rules provide additional evaluation layers.

[HyperMB](https://doi.org/10.1016/j.aei.2026.104799) represents rooms and walls as nodes and modules as higher-order hyperedges. Its tasks include room-function classification, module-feasibility prediction, and module-hyperedge generation. The reported 91% validity for simple layouts concerns module-hyperedge generation. It retains that denominator when compared with complete-floorplan methods.

[a-ARCH](https://doi.org/10.1016/j.autcon.2026.106878) coordinates spatial redistribution, daylight, circulation, and structural optimization in historic masonry buildings. It compares sequential spatial-then-structural processing with independently explored alternatives that are subsequently matched. Static eccentricity and construction/demolition costs define structural objectives within its cases.

## Research designs for preserving and coordinating constraints

**Editing with persistent conditions.** Combine GADG-style graph transformations, OCP-style relations, and a contemporary generator under a shared addition or merging request. Track original connections, dimensions, and protected rooms after each edit. Report preservation rates, rejection of infeasible inputs, and minimum repair operations.

**Representation and module decisions.** Hold data and task fixed while comparing room graphs, room–wall bipartite graphs, and module hypergraphs. Measure classification, feasibility, and hyperedge generation separately. An independent geometric checker can then test whether generated relations admit a realizable layout.

**Spatial and structural coordination.** Add a joint-search control to a-ARCH's sequential and parallel workflows under the same budget. Record spatial validity, structural objectives, intervention cost, and diversity. Early spatial commitments and incompatible parallel candidates can be counted explicitly, exposing their respective coordination costs.

These are comparison designs motivated by the cited mechanisms. The [performance guide](performance-evidence.md) connects their geometry to physical evaluation, while the [interaction guide](interaction-and-shape.md) examines shape and editing conditions.

## Multi-shape modular placement uses an existing blueprint

The [2026 modular framework](https://doi.org/10.1016/j.jobe.2026.117382) takes a blueprint and internal wall grid as constraints. Dynamic backtracking places modules, including L-shaped components, before structural and economic comparison. Its case reports 50–60-second solutions relative to manual work.

A matched experiment can fix the blueprint, module library, and alignment rules, then compare backtracking, integer or constraint solving, and learned search assistance. Stratify by shape complexity, module types, and wall-grid density. Report coverage, collision, seam alignment, search nodes, and runtime. Finite-element comparisons can share connection assumptions, loads, and materials. A separate brief-to-layout task evaluates generation of a new functional arrangement.

## Hierarchical agent pipelines expose representation checkpoints

The [2022 hierarchical ABM/cGAN method](https://doi.org/10.1016/j.jobe.2021.103822) satisfies topology in a bubble diagram, converts it into a heatmap, and learns geometry through pix2pix. This staging supplies three observable representations of the same requirements.

Extract adjacency and reachability from each representation and identify where requirements are preserved or lost. Fix upstream ABM outputs while varying geometric realizers, then fix the realizer while varying upstream policies. Include failed samples. The four tested new outlines can anchor additional holdouts for irregular boundaries, opening distributions, and room counts.

## Discrete placement and continuous dimensions have complementary roles

The [2024 residential heuristic](https://doi.org/10.1016/j.jobe.2024.110546) combines MCTS placement with PSO dimension adjustment and architectural pruning. Inputs include the boundary, entrance, daylight-facing sides, room types and sizes, and adjacency.

Compare discrete-only search, continuous-only adjustment, hybrid search, and a version without architectural pruning under equal candidate evaluations and time limits. Report time to first feasible solution, final feasibility, failure categories, and infeasible-brief rejection. Learning methods can additionally report training data and offline optimization budgets, allowing online sampling costs to be interpreted in context.

## Function, modular cost, and renovation structure form separate decision layers

[Modular dimension optimization in 2021](https://doi.org/10.1016/j.jobe.2021.102316) uses linear programming to choose room widths and lengths. Its objectives balance function with manufacturing, transport, assembly, and structural-frame costs in a two-storey, 900-square-metre office case. [Renovation screening in 2024](https://doi.org/10.1016/j.jobe.2024.110255) compares automated checks with commercial structural software across five Korean apartment projects.

A shared experiment can fix the initial plan, editable area, and construction assumptions. Compare function-prioritized, cost-prioritized, and joint selection using functional validity, cost components, checked structural measures, and candidate acceptance. Independently calculate samples from both accepted and rejected sets. False acceptance, false rejection, and total human processing time then describe screening performance.

## Retrieval, adaptation, and new generation have distinct outputs

The [2023 GNN recommendation system](https://doi.org/10.1016/j.jobe.2023.106378) uses graph similarity and knowledge distillation to accelerate precedent retrieval. The author's [House-Finder](https://github.com/andWHISKEY/AIBIM_House-Finder) supplies a retrieval interface. A retrieved layout can subsequently be adapted to a new outline, area requirement, or protected room.

Evaluate retrieval alone, retrieval plus adaptation, and generation from a shared brief. Separate training and retrieval collections by building or drawing origin to control near-duplicate leakage. Report relation matching at retrieval, followed by geometric feasibility, preservation of other relations, and adaptation cost. These stages connect library coverage to final design usefulness.

## A planar graph becomes a dimensioned arrangement through explicit assumptions

[Roth and colleagues in 1982](https://doi.org/10.1016/0360-1323(82)90037-3) construct rectangular rooms from planar adjacency graphs and assign dimensions using subgraphs and PERT. [Linear dimension optimization in 2020](https://doi.org/10.1016/j.autcon.2020.103149) takes a given rectangular arrangement, minimum widths, and aspect-ratio conditions.

[Neural-Guided Layout in 2023](https://doi.org/10.1016/j.autcon.2023.104962) predicts topology and geometry before orthogonal-drawing optimization. Starting from the same realizable arrangement or bubble diagram allows each stage's contribution to be measured. Record connection preservation, dimensional satisfaction, and shape changes before and after solving.

## Rules, interaction, and training data share the total design budget

[Arvin and House in 2002](https://doi.org/10.1016/S0926-5805(00)00099-6) use mass–spring dynamics and design objectives to drive spatial responses. [Prompts to Layouts in 2025](https://doi.org/10.1016/j.autcon.2025.106253) combines GraphSAGE with rule agents and uses 150 building samples in its abstract description. Data-efficiency comparisons can control samples, rule counts, and manual tuning effort together.

[Thematic-image layouts in 2020](https://doi.org/10.1016/j.autcon.2020.103255) connect outline themes, room allocation, and area optimization. [GeLayout in 2023](https://doi.org/10.1016/j.autcon.2023.105036) combines graph matching, segmentation, and geometric post-processing. Stage-wise time and validity measurements can locate which component supplies the overall workflow benefit.

## Circulation cores provide a focused constraint problem

[Two-stage GA in 2023](https://doi.org/10.1016/j.autcon.2023.104943) organizes modular apartments and circulation cores separately. [Differential evolution in 2025](https://doi.org/10.1016/j.jobe.2025.114295) adds parameterized stairs, corridors, shared lobbies, and shape grammar for non-rectangular cores.

Fix the component library and applicable rules when comparing GA, differential evolution, and learned policies. Feasible-core yield, area efficiency, rule-editing effort, and successful reintegration into the whole floor can separate algorithmic benefits from representation benefits.

## Feasibility, dimension solving, and optimality have distinct histories

[Mitchell, Steadman, and Liggett in 1976](https://doi.org/10.1068/b030037) enumerate rectangular arrangements satisfying adjacency before assigning dimensions. Their effective scale was approximately eight rooms. [Gero in 1977](https://doi.org/10.1068/b040081) examines dimension-allocation optimality and sensitivity, proposing dynamic programming.

On small exactly solvable cases, give generators, heuristic search, and exact solvers identical adjacency and dimensional conditions. Record feasibility, objective gaps, and runtime. Larger-room experiments can then report timeouts and infeasible-input detection separately. This connects approximate computational gains to a known feasibility and optimality reference.
