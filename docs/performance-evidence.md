# Connecting Floorplan Generation to Performance Design

Performance-oriented design links spatial candidates, physical-model construction, and evaluation or selection. Generation speed, surrogate accuracy, and final simulated savings describe different stages. Keeping these stages visible makes performance claims useful for architectural decisions.

## Iterative optimization and one-step generation allocate computation differently

| Work | Method and reported result | Comparison unit |
| --- | --- | --- |
| [AI-based generation and optimization, Building Simulation 2025](https://link.springer.com/article/10.1007/s12273-025-1337-4) | A predictor uses simulated data from 71,125 RPLAN plans. Room blocks form genetic-search chromosomes, with diffusion generation and prediction feedback. The abstract reports 17.5% lower energy use than the best baseline under its conditions. | The complete search workflow, including generation and feedback. Predictor accuracy retains the definition given by the study. |
| [Residential-ECG, Sustainable Cities and Society 2026](https://doi.org/10.1016/j.scs.2026.107134) | R-EPM uses 71,125 residential plans and reports R² above 0.99. Filtering constructs 300,000 low-energy plans for training a one-step generator. | Dataset improvement is 15.1% relative to real plans. Generator comparisons report 15.5% and 15.3% for two- and three-bedroom settings. These are three separate experiments. |
| [GreenPlanner, CVPR 2026 Findings](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html) | Functional and energy feedback connect data filtering with generation. | Table 3 jointly reports rationality and change in energy use intensity, ΔEUI. The [experimental guide](evidence.md) records opening treatments and variant-specific values. |

Continued inference-time search and performance-filtered training distributions place costs at different stages. The percentages above retain their respective reference methods and experimental conditions.

A matched comparison can hold outlines, room conditions, training-plan origins, and physical settings fixed. Compare ordinary generation, post-generation surrogate selection, genetic optimization, and one-step generation trained on low-energy data. Record offline construction and online design time separately. Independently simulate both selected and random candidates under the same online budget. Error concentrated among optimized candidates can reveal how search interacts with surrogate weaknesses.

## Model conversion determines the physical labels available for learning

[Image2Sim and GAXGBoost](https://doi.org/10.1016/j.autcon.2025.106556) connect floorplan images to simulation models and room-level learning. GAXGBoost organizes its objective around whole-apartment error. The method description includes wall thickness, input defects, room-wise window allocation, and treatment of balconies in simulation.

These conversion rules determine windows, shading, and thermal zones before the surrogate receives a label. A controlled study can use manually checked reference models and two automatic conversion pipelines. Compare conversion success, opening and zone correspondence, and physical outputs first. Then evaluate surrogate error on the resulting labels, retaining unsuccessful conversions in the reported population.

## Multiobjective improvement retains its denominator and operating conditions

The [Seoul apartment study](https://doi.org/10.1016/j.buildenv.2026.115357) combines EnergyPlus and NSGA-II for energy, thermal comfort, and daylight. Among 48,156 alternatives, 23.32% improve all objectives together. Heating reductions in an energy-prioritized solution accompany increased cooling electricity, making annual and component outcomes useful together.

[Multi-level mixed-use optimization](https://doi.org/10.1016/j.enbuild.2026.117213) reports savings of up to 5.5% under fixed building-outline and envelope conditions. Its adjustable design space differs from residential room generation.

A shared experiment can compare room-only, window-only, and joint optimization with the same candidate and simulation budgets. Report annual energy, heating and cooling components, simultaneous improvement, constraint satisfaction, and Pareto fronts. These controls locate contributions from spatial organization, window parameters, and their interaction.

## Performance integration has a clear methodological history

The [2020 review by Du and colleagues](https://doi.org/10.1016/j.autcon.2020.103132) identifies integration among spatial generation, layout optimization, and energy optimization as a research problem. Contemporary contributions can therefore be assessed through representation, computation, control, and validation quality.

[MADDPG renovation in 2024](https://doi.org/10.1016/j.autcon.2024.105702) represents functional blocks as reinforcement-learning agents under existing structural constraints. Its editable vector output supports renovation workflows. Evaluation can preserve immovable structure, functional relations, and modification costs alongside the learning reward.

## Conditions accompanying a performance result

| Layer | Information to retain |
| --- | --- |
| Geometry and conversion | Physical scale, storey height, orientation, zones, door/window and balcony rules, failed samples, and exclusions. |
| Physical simulation | Weather file and version, envelope construction, window parameters, occupancy/equipment schedules, setpoints, HVAC assumptions, and solver version. |
| Surrogate training | Building- or source-level splits, errors for each target, out-of-domain tests, and independent simulation of optimized candidates. |
| Search and generation | Offline cost, online budget, total candidates, selection rules, raw-output validity, and validity after repair. |
| Outcome comparison | Reference plan, floor-area normalization, heating/cooling components, objective trade-offs, and the simulated operating scenario. |

The physical settings and splits define the population to which a reported saving applies. Reading these settings alongside each percentage makes comparisons across workflows interpretable.

## Sequential geometry optimization and room-agent learning expose different budgets

[Rodrigues and colleagues in 2014](https://doi.org/10.1016/j.apenergy.2014.06.068) apply FPOP after EPSAP generation, changing geometry sequentially and using dynamic simulation. Their single- and two-storey detached-house cases each contain 12 plans. [Room-agent DRL in 2026](https://doi.org/10.1016/j.jobe.2026.117198) learns adjacency, orientation, and energy objectives. Its 74-second result measures generation after training; environmental changes introduce an adaptation stage.

Fix the brief, geometric checks, physical settings, and total solver budget when comparing sequential optimization, multi-start search, generation plus repair, and DRL adaptation. Vary update order and restarts for sequential methods. Evaluate DRL with zero additional learning, a fixed adaptation budget, and retraining. Separate label simulation, training, adaptation, and individual design time. Independently simulate every comparison group and track preservation of functional and area requirements.

## Climate coverage and building-type transfer form separate axes

The [2026 climate-adaptive workflow](https://doi.org/10.1016/j.jobe.2025.115028) combines grid generation, physical simulation or evolutionary search, and RF/SHAP analysis. Five cities expand weather coverage around one eight-storey office prototype. Heating/cooling loads define its physical targets.

Place the same layouts under all five weather conditions with envelope, floor area, and schedules fixed. A separate held-out building prototype can evaluate cross-type transfer. Prediction, explanation, and physical optimization can each use independent evaluation data. Controlled re-simulation of SHAP-motivated changes then tests whether predictive associations support useful design interventions.

## Generator energy and building operational energy use different accounting systems

The [2025 low-resource GAN stack](https://doi.org/10.1016/j.jobe.2025.114211) combines preprocessing, low-resolution generation, and super-resolution. Its setting uses fewer than 1,000 Danish single-storey residential drawings and one RTX 3090 for 1024-resolution output. Training resources and computational carbon belong to the generation pipeline's accounting.

Compare direct high-resolution generation, low-resolution generation plus super-resolution, and transfer learning under shared splits and GPU budgets. Measure preprocessing, generator training, super-resolution training, and complete sampling separately. Apply the same wall/door continuity, adjacency, and dimension checks to final drawings. Subsequent building-load simulation can then use common operating conditions, connecting the two energy accounts through explicit geometry.

## AURA connects geometric and airflow topology within simulation

[AURA](https://doi.org/10.1016/j.buildenv.2026.115387) repairs rough SVG sketches into continuous, hole-free geometry. It constructs thermal-zone adjacency, openings, and an EnergyPlus Airflow Network. Three apartment plans provide comparisons involving window size, construction, and door operation, with relative early-design performance as the application.

The [case workflow](https://github.com/juliet29/p1gen) connects model generation and sensitivity analysis. Its components are [svg2plan](https://github.com/juliet29/svg2plan) and [plan2eplus](https://github.com/juliet29/plan2eplus). [Author case data](https://data.mendeley.com/datasets/3hx2jr44jb/1) use EnergyPlus 22.2.

Hold generated candidates, weather, and thermal parameters fixed. First compare manual and automated geometry, openings, and airflow connectivity. Then cross door-operation assumptions with window size. Report conversion failures, output error, and candidate rankings. This design tests how a layout preference changes with use conditions and quantifies the conversion effort.

## Circulation, structure, and occupant behaviour add distinct validation layers

[Two-stage GA for modular high-rises](https://doi.org/10.1016/j.autcon.2023.104943) organizes apartments and circulation cores before CAD output. [RC-GNN](https://doi.org/10.1016/j.autcon.2026.107189) conditions preliminary shear walls on room nodes and adjacency edges, followed by finite-element cases. Its experiments use 143 residential plans and support analysis of this room-to-structure interface.

[Workplace ABM](https://doi.org/10.1016/j.autcon.2023.105025) varies building and employee-behaviour parameters and compares face-to-face interactions in hypothetical offices. [Post-earthquake evacuation evaluation](https://doi.org/10.1016/j.autcon.2024.105541) connects movement with probabilistic nonstructural damage. Their outputs provide scenario-dependent evaluation channels for spatial candidates.

Apply circulation-core, shear-wall, and occupant-scenario models to the same generated plans. Record geometry or access failures, structural responses, and interaction or evacuation outcomes at each layer. Comparing rankings across behaviour and damage assumptions reveals which design advantages remain stable across professional models.
