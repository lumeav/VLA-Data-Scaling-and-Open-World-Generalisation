# Review report: Generalization and Knowledge Retention in Vision-Language-Action Models

**Reviewed material:** `Eingefügter Text(3).txt` (extracted manuscript text, 650 lines)  
**Review date:** 10 December 2026  
**Review type:** Scientific and structural review, English-language proofreading, and targeted verification of central claims against primary papers and official publication pages.

## 1. Overall assessment

**Recommendation: Major revision before submission.**

The manuscript has a coherent central question: which data sources help VLA models generalize, and how can pretrained VLM knowledge be preserved during robotic adaptation? The progression from embodied datasets to data scaling, multimodal co-training, and knowledge retention is sensible. The English is generally understandable and mostly grammatical.

The paper is not yet a complete survey. Several core sections are still placeholders or end before the argument is developed. More importantly, the paper does not consistently distinguish what an individual study experimentally demonstrates from the authors' broader interpretation. Some model architectures and data representations are also compressed into descriptions that are too general.

The main work required is therefore **completion, synthesis, and technical precision**, not a wholesale rewrite of the English prose.

## 2. Critical editorial blockers

| Priority | Location in supplied text | Finding | Required action |
|---|---:|---|---|
| Critical | L4 | Abstract is still a placeholder. | Write a complete 150–250-word abstract with scope, method of literature selection, central findings, and limitations. |
| Critical | L7–8 | Index terms still contain a TODO. | Finalize IEEE keywords and remove the instruction text. |
| Critical | L291–295 | Section III ends with a TODO asking for the OXE–DROID comparison. | Add the synthesis; this is essential to the paper's main argument. |
| Critical | L477–488 | The Knowledge Insulation subsection stops during the explanation of the action expert. | Complete the method, gradient-flow intervention, experimental evidence, and limitations. |
| Critical | L430–434 | Actions as Language and Act2Answer are announced as topics, but are not actually reviewed in the main text. | Add substantive subsections or remove the promise from the transition. |
| Critical | L490–493 | Discussion is entirely a TODO. | Write a discussion that synthesizes evidence across all themes and makes limitations explicit. |
| Critical | L536–537 | Conclusion contains a second TODO after an already substantial conclusion. | Resolve the duplicated ending and give a single concise answer to the research question. |
| Critical | L584–650 | “EXAMPLES OF COMMON ELEMENTS (REFERENCE ONLY)” and its sample equation, figure, algorithm, and table instructions remain after the references. | Remove this template/example material from the submitted manuscript. Check the compiled PDF to ensure it is not included. |
| High | L539–551 | AI-use disclosure does not provide tool versions/model identifiers or section-specific usage, although the preceding instruction explicitly requests them. | Bring the acknowledgement into line with the target venue's policy and accurately name versions, use cases, and author verification. |

The first extracted line begins with “eneralization” rather than “Generalization”. This may be a text-extraction artefact rather than a manuscript typo; verify the title in the source PDF.

## 3. Source and technical verification

### 3.1 Open X-Embodiment and RT-X — Section III-A

**Verified or substantially supported**

- The OXE paper reports more than one million trajectories, 22 robot embodiments, and a collaboration involving 21 institutions. It also documents 60 constituent datasets and identifies Franka as the most common embodiment. The manuscript's headline dataset counts are therefore broadly supported.
- The RT-X experiments used a mixture covering nine embodiments, not all 22 embodiments in the full OXE collection. The manuscript correctly notices this distinction.
- RT-1-X outperformed the single-domain baseline on four of five smaller-data domains. The paper describes underfitting of RT-1-X in the larger Bridge and RT-1 data settings and evaluates the larger RT-2-X model.

**Corrections and qualifications required**

1. **Do not describe RT-1-X and RT-2-X as having an identical observation history.** The OXE paper describes RT-1 as using a 15-image history. The RT-2-X configurations in the reported scaling table include no image history; the 5B ablations compare configurations with and without a short history. The current statement that both RT-X models receive a short image sequence is too broad.
2. **Describe the interface as coarsely aligned, not fully standardized.** OXE selects one canonical camera view per dataset and maps actions to a seven-dimensional end-effector vector. However, the paper explicitly states that coordinate frames are not aligned and that action dimensions may represent absolute positions, relative positions, or velocities according to the original robot control scheme. The same vector can consequently produce different physical motions on different robots.
3. **Use “seven-dimensional action vector” where precision matters.** The vector contains end-effector position, orientation, and gripper opening or rates. Calling it a universal “7-DoF end-effector command” without explaining the gripper component risks conflating geometric degrees of freedom with the action-vector dimension.
4. **Avoid implying that speed is a separate universal field.** The original control conventions may use rates/velocities, but the action semantics depend on the contributing dataset and embodiment.
5. **Qualify the model-capacity conclusion.** RT-1-X underfits in the larger data settings, and RT-2-X (55B) improves the results in the reported comparison. However, the table is not a universal proof that capacity alone explains every transfer outcome. State the tested setting and baseline explicitly. For example, RT-2-X does not exceed RT-1 on every reported cell.
6. **Avoid “significantly better” unless statistical significance was tested.** The OXE paper reports that RT-1-X outperforms the original methods on four of five smaller domains; the manuscript should not use “significantly” as a statistical claim without a corresponding test.
7. **Cite the repository statement about the released RT-1-X camera interface directly.** The paper supports the use of one canonical camera view per dataset, but the more specific claim about the released interface excluding wrist cameras and depth should identify the exact repository documentation and release/checkpoint version.

**Suggested wording**

> OXE uses RLDS to combine 60 datasets and more than one million trajectories from 22 robot embodiments. For RT-X training, observations are coarsely aligned by selecting one canonical camera view per dataset, while actions are mapped to a seven-dimensional end-effector representation. This alignment does not make the underlying control conventions identical: action values may represent absolute or relative positions, or velocities, depending on the robot and dataset. In the experiments reported in the paper, the training mixture covered nine embodiments rather than the full set of 22.

### 3.2 DROID — Section III-B

**Verified or substantially supported**

- The primary paper reports 76,000 demonstrations, about 350 hours, 564 scenes, 52 buildings, 50 data collectors, and a collection period of 12 months.
- The hardware description is consistent with the paper: Franka Panda arm, two external ZED 2 cameras, a wrist-mounted ZED-Mini camera, and Meta Quest 2 teleoperation.
- The paper reports 1,417 unique third-person camera viewpoints and an order-of-magnitude increase in scene diversity relative to the compared large robot-manipulation datasets.
- The data-collection interface samples tasks from a scene-specific task list and periodically suggests scene augmentations, including camera changes, lighting changes, and adding/removing objects.
- The same-size scene-diversity comparison uses 7,362 demonstrations for both a 20-scene subset and a more diverse random subset. The primary paper reports better OOD performance for the more diverse subset.
- The policy experiment mixes target-task demonstrations and DROID demonstrations at a 50/50 batch ratio. Evaluation is performed with task-specific in-domain demonstrations; this is not a zero-shot evaluation using DROID alone.

**Corrections and qualifications required**

1. **Report the paper's internal 84/86 discrepancy.** The DROID abstract says 84 tasks, while the main text and comparison table report 86. The main analysis explains task diversity in terms of unique verbs extracted from instructions. The manuscript's use of 86 is consistent with the main text, but should note the discrepancy or explicitly state that it follows the main-body/table count.
2. **Clarify what “task” means.** These are de-duplicated verbs extracted from natural-language instructions, not 86 manually curated verb–object combinations or 86 complete task recipes. The manuscript correctly points in this direction; retain and cite the source definition.
3. **Keep the experimental scope visible beside the performance gains.** The reported comparison covers six manipulation tasks and uses 10 rollouts per task setting and method. DROID is mixed with task-specific demonstrations; it does not demonstrate that a policy trained only on DROID will work zero-shot in a new home.
4. **Cite the 22- and 17-percentage-point gains to the relevant result figure/table.** These are absolute differences in the paper's reported success-rate comparison, not a general performance guarantee. State the benchmark, comparator, and evaluation split in the same paragraph.
5. **The approximately 16,000 unsuccessful trajectories need a direct release citation.** This detail was not located in the accessible main-body HTML of the primary paper. Keep it only if the official dataset documentation or release metadata explicitly confirms the count and explains that the trajectories are separately released and excluded from the 76,000 successful demonstrations. Do not rely on an unspecified “secondary summary”.
6. **“Ten times more scenes per scene type” needs a more exact formulation.** The paper reports an order-of-magnitude increase in scene diversity and compares scene counts across defined scene types. Cite the corresponding figure and explain that scene-type labels and comparisons depend on the paper's classification procedure.

**Suggested wording**

> DROID contains 76,000 demonstrations (approximately 350 hours) collected across 564 scenes and 52 buildings. Its main text reports 86 task verbs, although the abstract reports 84 tasks; the paper derives the task categories from de-duplicated verbs in natural-language instructions. In the policy experiments, DROID data are mixed with task-specific demonstrations at a 50/50 batch ratio. The resulting improvements therefore demonstrate the value of DROID as co-training data in the tested setup, rather than zero-shot performance from DROID data alone.

### 3.3 Data scaling — Section IV-A

Reference [9] supports the claim that, in the studied manipulation tasks, the number of environments and objects is more influential than simply increasing demonstrations after a task-specific saturation point. It also reports an approximate power-law relationship with the number of environments and objects.

The manuscript's phrase “the useful unit of analysis is the fraction of the task distribution covered” is a reasonable synthesis, but it is not a direct quotation or a formally defined metric from the cited paper. Mark it as the survey's interpretation, define how “coverage” is understood, and avoid generalizing this single study to all robot-learning settings or all VLA architectures.

### 3.4 π0.5 — Section V

The ablation interpretation is broadly correct, but the terminology needs clarification:

- **ME** means multi-environment non-mobile data.
- **CE** refers to laboratory cross-embodiment data.
- **WD** refers to web data.

The manuscript should define these abbreviations at first use. Saying only “the ME data subset” is not sufficiently informative for a reader who has not memorized the original paper's experiment labels.

The paper reports that removing ME or CE data significantly harms results in the tested household-task evaluations. Removing web data does not produce a statistically significant difference in the aggregate mock-home task evaluation, but it does reduce OOD object performance in the language-following experiments and affects high-level performance. The manuscript mostly captures this distinction; preserve the distinction and do not summarize it as “web data always improves household task success”.

### 3.5 Co-training and action representations — Section IV-B and conclusion

Reference [10] examines five co-training modalities: standard vision-language data, dense language annotations for robot trajectories, cross-embodiment robot data, human videos, and discrete robot action tokens. Its reported results support improvements from several vision-language and cross-embodiment modalities, and it reports no statistically significant overall performance gain from the tested discrete-action-token variants.

This creates an important distinction that the manuscript currently blurs:

- **Discrete action tokenization** (e.g. FAST or VQ-VAE action tokens) is not the same method as
- **Actions as Language / VLM2VLA** [4], which represents low-level robot actions with natural-language descriptions and uses LoRA to adapt the VLM.

Do not infer that the [10] action-token experiments validate the [4] natural-language action representation, or vice versa. Compare them explicitly as different representation and training strategies.

### 3.6 Knowledge Insulation — Section VI-B and conclusion

Reference [5] supports the use of a stop-gradient operation to restrict gradient flow through the action-expert feature path. However, the manuscript's conclusion currently risks suggesting that the VLM is globally insulated from all robotic-task updates or that stop-gradient alone guarantees preservation of all pretrained knowledge.

Explain the precise architecture and training recipe: the VLM backbone, continuous action expert, discrete/language prediction, and VLM co-training objectives interact. The paper also reports that co-training with VLM data can improve language following even in a joint-training condition without the same stop-gradient intervention. Present Knowledge Insulation as one empirically evaluated design, not as a universal guarantee.

### 3.7 Actions as Language and Act2Answer

- **Actions as Language [4]** is now published as an ICLR 2026 paper. Update the bibliography from arXiv-only status to the conference publication and explain the core method: natural-language action representations and LoRA adaptation. Include the VQA and real-robot evaluation, while noting that results belong to the authors' tested model and tasks.
- **Act2Answer [6]** currently appears only as a name in a transition. Add its evaluation protocol and findings. The central idea is to turn knowledge questions into simple object-placement actions, so the model selects an answer through a physical action. Explain that this reduces, but does not eliminate, control-related confounds.
- **Human-to-robot transfer [11]** is now listed as an RSS 2026 paper. Update the reference. The manuscript's egg-sorting example is a useful illustration, but explicitly connect it to the result that transfer from human demonstrations grows with diverse robot pretraining.

## 4. Survey-level structure and synthesis

### 4.1 Add a review methodology

The paper is called a survey, but it does not explain how the literature was selected. Add a short methodology section or paragraph that states:

- databases and sources searched (e.g. arXiv, IEEE Xplore, proceedings and project pages);
- search terms and the time window covered;
- inclusion/exclusion criteria;
- whether the review is systematic, scoping, or narrative;
- how preprints and peer-reviewed versions are handled.

Without this information, readers cannot judge the coverage or reproducibility of the literature selection.

### 4.2 Make the six-axis taxonomy operational

Table I is a useful starting point, but “the six most important dimensions” is not justified by a cited taxonomy. Present them as the authors' chosen analytical framework unless a source establishes them as a recognized standard. Several rows combine distinct shifts:

- object novelty and distractor/clutter shift;
- camera viewpoint and robot workspace/location shift;
- new scene and new environment;
- language novelty and semantic grounding;
- compositionality and long-horizon execution.

Define each axis separately where possible and state that dimensions can overlap. For every axis, name representative benchmarks or evaluation protocols and explain what counts as an in-distribution versus out-of-distribution test.

### 4.3 Strengthen comparative synthesis

A survey should do more than narrate one paper after another. Add at least two comparison tables:

**Dataset comparison:** OXE, DROID, and other included data sources; number of trajectories, embodiments, scenes, camera modalities, action format, task diversity, collection setting, and known biases.

**Method/evaluation comparison:** π0.5, RT-X, co-training study [10], Knowledge Insulation [5], Actions as Language [4], human-to-robot transfer [11], and Act2Answer [6]; data modality, architecture, preservation/generalization mechanism, evaluation domain, metric, main finding, and limitation.

The prose should then answer what is supported across multiple studies, what is specific to one paper, and where evidence conflicts or remains incomplete.

### 4.4 Distinguish the key concepts

Use consistent definitions for:

- **OOD generalization:** performance under a specified distribution shift;
- **open-world generalization:** the broader ability to operate in environments and tasks not exhaustively specified during training;
- **cross-embodiment transfer:** transfer between robot morphologies or platforms;
- **knowledge retention:** preservation of pretrained semantic, linguistic, visual, or factual capabilities after adaptation;
- **catastrophic forgetting:** define whether the paper uses the term in the classical sequential-learning sense or more narrowly for degradation of pretrained VLM benchmarks during VLA fine-tuning.

These concepts are related but not interchangeable.

## 5. Citation audit

| Location / claim | Current issue | Recommended correction |
|---|---|---|
| OXE dataset counts and dataset characteristics, Section III-A | Many precise dataset facts are presented without an inline [2] at the end of the relevant paragraphs. | Cite [2] directly after the counts, data composition, and dataset-analysis claims. |
| RT-X action interface and history, Section III-A | Model architecture, action semantics, and camera claims are partly combined. | Cite the exact OXE paper section/table and, for the released interface, the exact repository documentation/revision. |
| OXE underfitting and 5B/55B results | “Significantly better” could be read as statistical significance. | Use “outperformed” unless the source reports a statistical test. Cite the relevant result table. |
| DROID dataset size, hardware, GUI protocol and viewpoint claims | Several statements are not followed immediately by [3]. | Add [3] to each data/hardware/protocol paragraph; cite specific figures for viewpoint and scene diversity. |
| DROID's 16,000 unsuccessful trajectories | Attributed to secondary summaries rather than an identifiable primary release page. | Cite official release documentation or remove the number. |
| DROID 22 pp / 17 pp gains | Numerical result needs the figure/table reference and setup in the same sentence. | Cite [3] and describe six tasks, 10 rollouts per setting/method, comparator and ID/OOD conditions. |
| RT-2 web-data claim | RT-2 is mentioned, but the original RT-2 paper is not in the reference list. | Add and cite the original RT-2 paper; do not rely solely on [2] where it summarizes RT-2. |
| Actions as Language [4] | Bibliography lists only the 2025 arXiv preprint. | Update to ICLR 2026 proceedings citation. |
| Human-to-robot transfer [11] | Bibliography lists only the 2025 arXiv preprint. | Update to RSS 2026 publication details. |
| References [12] and [13] | Both appear in the bibliography but are not cited in the body. | Cite them where relevant or remove them. |
| Conclusion | Synthesized claims are not consistently linked back to the studies that support them. | Add citations to the key evidence, especially where the conclusion makes methodological recommendations. |

**Important distinction:** a citation at the end of a paragraph is not sufficient if the paragraph contains multiple numerical claims, architecture descriptions, or results from different sources. Place citations directly after the smallest claim they support.

## 6. Language and style review

The manuscript does not show a large number of obvious spelling mistakes in the extracted text. The English is readable, but the style is sometimes conversational or repetitive, and a few terms need consistent technical use.

| Current wording | Issue | Suggested wording |
|---|---|---|
| “The most important challenge: generalization.” | Sentence fragment and overly absolute framing. | “A central challenge is generalization.” |
| “the 6 most important dimensions” | “Most important” is unsupported; numeral style is inconsistent. | “six dimensions of generalization considered in this survey” |
| “This shows that robots with little training data can benefit greatly from learning together with other robot types.” | Slightly informal and overly broad. | “This result suggests that cross-embodiment co-training can improve performance in low-data domains.” |
| “The model did not have enough capacity to learn effectively from the larger and more diverse data mixture.” | Causal phrasing should track the source's measured result. | “The authors interpret the lower performance as underfitting in this model-capacity regime.” |
| “A robot that puts the wrong object in a drawer may have executed the movement perfectly.” | Anecdotal opening; acceptable, but use sparingly. | Start with the distinction between control success and semantic correctness, then use the example as an illustration. |
| “the ‘ME’ data subset of π0.5” | An experiment-specific acronym is unexplained. | “the multi-environment, non-mobile (ME) data used in the π0.5 ablation” |
| “common-sense” / “commonsense” | Inconsistent spelling. | Choose one spelling and use it throughout. |

Further editing principles:

- Prefer “embodiment” or “robot platform” over “robot type” when discussing transfer between morphologies.
- Avoid using “significant” unless it means statistically significant and the test is reported.
- Distinguish findings (“the authors report”) from interpretations (“this suggests”) and recommendations (“we argue”).
- Reduce repeated uses of “important”, “general knowledge”, and “different data”; replace them with the exact construct being discussed.
- Define every acronym once and use it consistently thereafter.
- Keep the two narrative examples (cleaning a kitchen, sorting eggs) only when they clarify a technical distinction; avoid a long anecdote in every section.

## 7. Recommended final structure

1. **Introduction** — problem, scope, research questions, contributions, and survey methodology.
2. **Background and terminology** — VLA architecture, generalization, distribution shifts, and pretrained-knowledge retention.
3. **Generalization taxonomy and evaluation** — operational definitions and representative benchmarks.
4. **Embodied data for generalization** — OXE, DROID, and comparative synthesis.
5. **Data scaling and co-training** — scaling laws, data modality comparison, and controlled ablations.
6. **Open-world generalization** — π0.5 and human-to-robot transfer, with evaluation limitations.
7. **Preserving pretrained knowledge** — catastrophic forgetting, gradient interference, Knowledge Insulation, Actions as Language, and Act2Answer.
8. **Discussion** — cross-paper synthesis, evidence strength, methodological limitations, and unresolved questions.
9. **Conclusion** — concise answer to the research questions, without introducing new methods or unsupported claims.

## 8. Required work before submission

### Must fix

- [ ] Complete the abstract and keywords.
- [ ] Remove all TODO markers.
- [ ] Finish the OXE–DROID comparison and the Knowledge Insulation section.
- [ ] Add actual reviews of Actions as Language and Act2Answer, or remove them from the promised scope.
- [ ] Write the discussion and a single final conclusion.
- [ ] Remove the reference-only IEEE template examples after the bibliography.
- [ ] Resolve the DROID 84/86 discrepancy transparently.
- [ ] Correct the RT-1-X / RT-2-X input-history and action-representation descriptions.
- [ ] Clarify the difference between natural-language action representations and discrete action tokenization.
- [ ] Add missing primary-source citations and update the ICLR 2026 and RSS 2026 references.
- [ ] Cite or remove references [12] and [13].
- [ ] Add a survey search/selection methodology.

### Strongly recommended

- [ ] Add dataset and method comparison tables.
- [ ] Add an evaluation matrix mapping the six generalization dimensions to the actual test protocols in each paper.
- [ ] Report sample sizes, success metrics, statistical testing, and evaluation conditions alongside numerical comparisons.
- [ ] Separate evidence from interpretation in the conclusion.
- [ ] Check the actual PDF for the title's first character, table/figure numbering, IEEE formatting, and whether the template material is accidentally included.

## 9. Sources used for targeted verification

Primary papers and official publication pages checked on 10 December 2026:

1. [π0.5: a Vision-Language-Action Model with Open-World Generalization (arXiv HTML)](https://arxiv.org/html/2504.16054)
2. [Open X-Embodiment: Robotic Learning Datasets and RT-X Models (arXiv HTML)](https://arxiv.org/html/2310.08864)
3. [DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset (arXiv HTML)](https://arxiv.org/html/2403.12945)
4. [Actions as Language — ICLR 2026 proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7a0f8055c838df8e62329a76c7c6403d-Abstract-Conference.html)
5. [Knowledge Insulating Vision-Language-Action Models (arXiv HTML)](https://arxiv.org/html/2505.23705)
6. [Does VLA Even Know the Basics? / Act2Answer (arXiv abstract)](https://arxiv.org/abs/2606.19297)
7. [Data Scaling Laws in Imitation Learning for Robotic Manipulation (arXiv abstract)](https://arxiv.org/abs/2410.18647)
8. [A Systematic Study of Data Modalities and Strategies for Co-training Large Behavior Models (arXiv HTML)](https://arxiv.org/abs/2602.01067)
9. [Emergence of Human to Robot Transfer in VLA Models (RSS 2026 publication page)](https://vision.ics.uci.edu/papers/emergence-of-human-to-robot-transfer-in-vision-2026/)
10. [IEEE Robotics and Automation Society — ICRA Best Conference Paper Award](https://www.ieee-ras.org/awards-recognition/conference-awards/ieee-icra-best-conference-paper-award/)

**Verification limitation:** the supplied material was plain extracted text rather than the complete source PDF and editable bibliography. Therefore, this review can assess the wording, section structure, inline citation placement, and selected technical claims, but cannot fully validate PDF layout, actual rendered figures/tables, reference-manager keys, or the exact repository revision used for the RT-1-X interface statement.
