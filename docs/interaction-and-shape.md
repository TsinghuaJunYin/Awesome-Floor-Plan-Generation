# Interactive Generation and Non-Rectangular Rooms

Two developments shape interactive floorplan generation: richer geometry and conditions, and continued revision of a design brief. Evaluating them together reveals how representation choices affect the work required to reach a usable design.

## Three complementary developments

| Work | Mechanism | Evaluated setting |
| --- | --- | --- |
| [Non-rectangular rooms, Graphical Models 2023](https://doi.org/10.1016/j.gmod.2023.101175) | Graph-theoretic properties and algorithms generate specified L, T, F, C, staircase, and cross-shaped rooms. | The outer boundary remains rectangular, giving room shape and site shape separate roles. |
| [FlexPlan, Graphical Models 2025](https://doi.org/10.1016/j.gmod.2025.101303) | ArchiGraph connects precedent matching, room determination, and layout generation. RelationNet predicts adjacency; BoxNet generates boxes before alignment and shape processing. | Its reported speedup of up to 20 times can be interpreted alongside per-stage time and subsequent editing effort. Environmental inputs define conditions for generation. |
| [Adjacency-driven Pix2Pix, Architectural Intelligence 2026](https://link.springer.com/article/10.1007/s44223-026-00123-9) | Matrix and sketch interaction, rule feedback, and image generation form a design prototype. | Symbolic modules receive automatic scores; generated images receive visual assessment in an exploratory study with eight participants. |

Sections 4.7–4.9 and 6 of the 2026 study describe two architects, three students, and three general users. Pix2Pix uses 100 paired images from one residential type. Its two-round study makes task-order and learning effects relevant when interpreting improvements.

## Room shape and site boundary define separate test axes

The 2023 algorithm supplies a geometric comparator alongside learned models. FlexPlan distributes editing conditions across graph structures and processing stages. A useful evaluation crosses rectangular or irregular outer boundaries with rectangular or non-rectangular rooms, producing four task groups.

Fix room adjacency and area requirements within each group. Measure feasibility, shape compliance, adjacency preservation, and failure categories. Record explicit solver rejection separately from generated invalid outputs. Group-level results preserve the contribution of difficult geometry even when simpler cases are more frequent.

## Interaction efficiency includes the recovery of design intent

FlexPlan and [iPLAN, CVPR 2022](https://openaccess.thecvf.com/content/CVPR2022/html/He_iPLAN_Interactive_and_Procedural_Layout_Planning_CVPR_2022_paper.html) provide staged interaction mechanisms. A shared mid-process change, such as adding a bedroom or preserving a room outline, can define an editing test.

Measure preservation of unaffected rooms, repair operations, regeneration time, and final constraint satisfaction. Total workflow cost connects inference speed with manual correction. The comparison can reveal whether a model's additional computation reduces the effort needed to restore the brief.

## Symbolic-interface requirements can be tracked into final images

The 2026 Pix2Pix prototype provides separate symbolic and visual evaluation channels. A small audit collection with independently checked room, door, and wall labels can connect these channels directly.

Recheck the same requirements after the input matrix, symbolic layout, generated image, and vector conversion. Compare rule assistance alone, generation alone, and their combination. Counterbalance task order and use independent reviewers for final drawings. The resulting measurements can attribute improvements to interface feedback, generation, or user learning.

These comparisons are proposed research designs derived from the cited mechanisms. The [experimental guide](evidence.md) develops the corresponding geometry and quality measures; the [performance guide](performance-evidence.md) follows outputs into physical models.

## Resident rankings and drawing samples have different statistical units

The [2026 small-residential workflow](https://doi.org/10.1016/j.jobe.2026.116144) combines Graph2Plan/Pix2PixHD, space syntax, and multicriteria evaluation. It distinguishes 14,373 extracted drawing samples from resident experience evaluation in a 30-square-metre case. Its mean Spearman value of 0.92 describes ranking agreement within that setting.

Hold out both layouts and evaluators when comparing fixed weights, age-group weights, and personalized preference models. Score openness, circulation, function, and adaptability on the same candidates. Report component-wise correlations, the least-served group, geometry, and door connectivity. Keep the generator fixed when replacing the evaluator, then reverse that control to locate each component's contribution.

Drawing count, candidate count, evaluator count, and repeated ratings remain separate units. This accounting connects perceived quality with the population and design set that produced the rankings.

## Parameter-efficient adaptation and inpainting connect pixels to geometry

[FloorDiffusion](https://doi.org/10.1016/j.jobe.2024.110320) adapts image generation through parameter-efficient fine-tuning and inpainting. A matched study can compare full fine-tuning, parameter-efficient adaptation, and inpainting under fixed conditions, random seeds, and training budgets.

Record pixel-level preservation, wall continuity, room reachability, and vector dimensions separately. Independently parse generated images and include parsing failures in the denominator. Freezing or replacing encoder components can locate the source of each change. This connects image-domain adaptation to the geometric properties needed by design tools.

## Non-residential programmes add functional evaluation requirements

The [2021 emergency-department GAN study](https://doi.org/10.1016/j.jobe.2021.102539) compares DCGAN, pix2pix, and CycleGAN using 120 annotated drawing groups. Intermediate functional layouts organize generation, while image quality and paired-data requirements distinguish the model settings.

Hold out entire hospitals or layout families when comparing paired and unpaired training with matched input and annotation budgets. Evaluate the same outputs for image quality, department adjacency, door connectivity, and functional circulation. Shared demand and operating scenarios can then support path or process evaluation.

An explicit mapping of residential and emergency-department labels and topology makes transfer measurable. Separate relabelling, retraining, and direct reuse conditions, preserving a clear connection between the programme and the result.
