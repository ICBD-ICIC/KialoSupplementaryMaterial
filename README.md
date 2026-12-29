# Supplementary material: replay of Kialo debate 8337

This repository contains the supplementary material of the paper *Joint Analysis of Argument Acceptability and Opinion Polarisation in Replayed Debates* (Stephanie Malvicini, Gerardo Simari, Maria Vanina Martinez), consisting of screenshots of the visualiser that support the observations of its case study. All screenshots are in [`screenshots/`](screenshots/).

## The debate

The case study replays debate 8337 of the GraphNLI corpus (a Kialo snapshot), whose thesis is *“Climate change can be reversed”*. It has 306 arguments (the thesis, 172 pro and 133 con replies), depth 6 and 54 authors. Each author is represented by one agent in the simulator, and the arguments are published so that a parent always precedes its replies.

The debate is analysed in two ways:

- **Acceptability:** grounded semantics over a bipolar argumentation framework with abstract support. Each argument is *in* (accepted) or *out* (rejected) according to its attackers. Over the whole debate, 257 arguments are *in*, 49 are *out*, and the thesis is *out*.
- **Opinion polarisation:** an index μ in [0, 1], computed over arguments or over authors.

### Polarisation variants

| Name in the files | Unit | Opinion of each unit |
|---|---|---|
| `discrete_arguments` | argument | Stance towards the thesis (+1 or −1) |
| `continuous_arguments` | argument | Stance × vote-based impact × relative depth |
| `individuals_stance_only` | author | Average stance of the author’s arguments |
| `individuals_simple_average` | author | Average score of the author’s arguments |
| `individuals_impact_weighted` | author | Average score, weighted by impact |
| `individuals_depth_weighted` | author | Average score, weighted by depth |

Arguments without votes have no score, so they are left out of the variants that use scores. Arguments (or authors) with an opinion of exactly 0 are not counted either.

## How to read the screenshots

- **Relation to the parent:** blue is the thesis, green supports its parent (pro), red attacks it (con). It is shown as the node fill or as the left stripe of a card.
- **Stance towards the thesis under the active metric:** green or red node outline, or dot on the card. A brighter colour means a larger absolute value.
- **Star:** largest absolute score (or opinion of the author).
- **Not counted in μ:** dashed outline (node view) or “not counted” label (text view).
- **Grounded label:** solid ring (*in*) or dashed ring (*out*) in the node view, or a label on the card.
- **Diamond:** critical argument, whose removal (with its replies) changes the status of the thesis.
- **Δ:** score or label changed after the last removal.

## Views and visual marks

| File | What it shows |
|---|---|
| [`01_view_text.pdf`](screenshots/01_view_text.pdf) | Debate hierarchy as indented cards |
| [`02_view_nodes.pdf`](screenshots/02_view_nodes.pdf) | Debate hierarchy as a tree of nodes |
| [`03_mark_top_argument.pdf`](screenshots/03_mark_top_argument.pdf) | Star on the argument with the largest absolute score |
| [`04_mark_top_individual.pdf`](screenshots/04_mark_top_individual.pdf) | Star on the arguments of the author with the largest absolute opinion |
| [`05_mark_not_counted_text.pdf`](screenshots/05_mark_not_counted_text.pdf) | Arguments not counted in μ, text view |
| [`06_mark_not_counted_nodes.pdf`](screenshots/06_mark_not_counted_nodes.pdf) | Arguments not counted in μ, node view |
| [`07_mark_acceptability_nodes.pdf`](screenshots/07_mark_acceptability_nodes.pdf) | Grounded labels, node view |
| [`08_mark_acceptability_text.pdf`](screenshots/08_mark_acceptability_text.pdf) | Grounded labels, text view |
| [`09_mark_critical_argument.pdf`](screenshots/09_mark_critical_argument.pdf) | Critical argument after the first three messages: the only attack on the thesis at that point |

## Interventions

A subtree can be removed to see how the labels and scores change.

| File | What it shows |
|---|---|
| [`10_removal_before.pdf`](screenshots/10_removal_before.pdf) | Before removing the subtree of argument #36 (menu and polarisation panel) |
| [`11_removal_after.pdf`](screenshots/11_removal_after.pdf) | After the removal, with the previous values and Δ marks |

## Analysis panels

| File | What it shows |
|---|---|
| [`12_panel_acceptability.pdf`](screenshots/12_panel_acceptability.pdf) | Acceptability (BAF) panel: status of the thesis, counts, polarisation of A, E and Ē, critical arguments |
| [`13_panel_discrepancies.pdf`](screenshots/13_panel_discrepancies.pdf) | Discrepancies panel, τ = 0.25: accepted arguments with low impact and rejected arguments with high impact |
| [`14_panel_polarisation.pdf`](screenshots/14_panel_polarisation.pdf) | Polarisation panel: index, components and breakdown |

## Polarisation of the whole debate

The polarisation panel under each variant. The values of μ are those reported in the paper.

| File | Variant | μ |
|---|---|---|
| [`15_polarisation_discrete_arguments.pdf`](screenshots/15_polarisation_discrete_arguments.pdf) | Discrete arguments | 0.967 |
| [`16_polarisation_continuous_arguments.pdf`](screenshots/16_polarisation_continuous_arguments.pdf) | Continuous arguments | 0.282 |
| [`17_polarisation_individuals_stance_only.pdf`](screenshots/17_polarisation_individuals_stance_only.pdf) | Individuals, stance only | 0.813 |
| [`18_polarisation_individuals_simple_average.pdf`](screenshots/18_polarisation_individuals_simple_average.pdf) | Individuals, simple average | 0.208 |
| [`19_polarisation_individuals_impact_weighted.pdf`](screenshots/19_polarisation_individuals_impact_weighted.pdf) | Individuals, impact-weighted | 0.233 |
| [`20_polarisation_individuals_depth_weighted.pdf`](screenshots/20_polarisation_individuals_depth_weighted.pdf) | Individuals, depth-weighted | 0.213 |

## Accepted and rejected arguments

The acceptability panel under each variant, comparing all arguments (A), the accepted ones (E) and the rejected ones (Ē).

| File | Variant | μ<sub>E</sub> | μ<sub>Ē</sub> |
|---|---|---|---|
| [`21_acceptability_discrete_arguments.pdf`](screenshots/21_acceptability_discrete_arguments.pdf) | Discrete arguments | 0.934 | 0.857 |
| [`22_acceptability_continuous_arguments.pdf`](screenshots/22_acceptability_continuous_arguments.pdf) | Continuous arguments | 0.316 | 0.202 |
| [`23_acceptability_individuals_stance_only.pdf`](screenshots/23_acceptability_individuals_stance_only.pdf) | Individuals, stance only | 0.739 | 0.788 |
| [`24_acceptability_individuals_simple_average.pdf`](screenshots/24_acceptability_individuals_simple_average.pdf) | Individuals, simple average | 0.213 | 0.232 |
| [`25_acceptability_individuals_impact_weighted.pdf`](screenshots/25_acceptability_individuals_impact_weighted.pdf) | Individuals, impact-weighted | 0.223 | 0.236 |
| [`26_acceptability_individuals_depth_weighted.pdf`](screenshots/26_acceptability_individuals_depth_weighted.pdf) | Individuals, depth-weighted | 0.222 | 0.234 |

## Evolution along the timeline

The debate after the first 25% (77), 50% (153) and 75% (230) of the messages, in text view with the acceptability panel. The thesis is *out* at all these points. For 100%, see files 21, 22 and 25.

| Variant | 25% | 50% | 75% |
|---|---|---|---|
| Discrete arguments | [`27`](screenshots/27_timeline_25pct_discrete_arguments.pdf): μ = 0.961 | [`28`](screenshots/28_timeline_50pct_discrete_arguments.pdf): μ = 0.850 | [`29`](screenshots/29_timeline_75pct_discrete_arguments.pdf): μ = 1.000 |
| Continuous arguments | [`30`](screenshots/30_timeline_25pct_continuous_arguments.pdf): μ = 0.359 | [`31`](screenshots/31_timeline_50pct_continuous_arguments.pdf): μ = 0.273 | [`32`](screenshots/32_timeline_75pct_continuous_arguments.pdf): μ = 0.275 |
| Individuals, impact-weighted | [`33`](screenshots/33_timeline_25pct_individuals_impact_weighted.pdf): μ = 0.162 | [`34`](screenshots/34_timeline_50pct_individuals_impact_weighted.pdf): μ = 0.204 | [`35`](screenshots/35_timeline_75pct_individuals_impact_weighted.pdf): μ = 0.226 |

The maximum depth grows from 4 at 25% to 6 from 50% onwards, which rescales all scores. The continuous value at 25% is therefore not directly comparable with the later ones.

## Direct attacks on the thesis

The thesis is rejected because it has accepted direct attackers, most of which received no votes, while a heavily voted direct attack is itself rejected. [`37_rejected_direct_attack.pdf`](screenshots/37_rejected_direct_attack.pdf) shows the rejected direct attack on the thesis with the most votes, in text view with its variables open. `votes` lists the number of votes at each impact level (0 to 4); their sum is the *Votes* column of the table.

## Code and data

The code of the replay and the data of the debate are available from the corresponding author upon request, subject to the terms of use of the dataset. Access to the GraphNLI corpus can be requested at <https://netsys.surrey.ac.uk/datasets/graphnli/>.
