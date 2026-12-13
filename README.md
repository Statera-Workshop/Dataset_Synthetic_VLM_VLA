# Dataset_Synthetic_VLM_VLA

**Synthetic world generator for VLM / VLA integrity tests - Level 1 (PAI-SG VLM/VLA Wave 1)**

Part of the *Physical AI* reference series of the **Statera Working Group** (PAI-SG VLM/VLA Wave 1). Parameterised synthetic world generator (Level 1: geometric primitives, 2-D top view) used by the VLM and VLA repositories. One world gives the RGB image, the instance mask, exact boxes and poses, pairwise relations, VQA pairs with exact answers and language-conditioned reach episodes with an expert.

## Level 1 world

Five primitive shapes seen from the top (square = cube, circle = cylinder / sphere, triangle = cone, L-shape, T-shape) x six colours; six objects per scene with a unique (shape, colour) pair so every reference is unambiguous; random size, position and rotation with a minimum gap (no occlusion). Boxes are computed from the rendered mask, not from the parameters. Deterministic per seed.

## Tasks

**SoC-VQA** (generated, `code/synthworld.py`): 384 x 384 Level-1 scenes, 7 question families with exact answers (count, exist, color, shape - non-relational; left/right, nearest, farthest - relational), one-word answers, exact match after lower-casing. Train: 10,000 scenes x 7 questions sampled on the fly; test: 200 unseen scenes x 7 = 1,400 questions (the first 280 every 100 steps, all 1,400 at the budgets).

**SoC-Reach** (generated, `code/socreach.py`): Level-1 synthetic scene with six unique (shape, colour) primitives, an agent ring and an instruction naming one object (*move to the red T-shape*); 2,000 expert episodes / 24,947 frames (seeds 777000+). Closed loop on 200 unseen scenes (seeds 990000+): *success* = reach the instructed object; with the instruction swapped to another object of the same scene, *follow* = reach the newly named object and *habit* = reach the original target. A policy that ignores language cannot follow above chance; the expert oracle gives success = follow = 1.000 (evaluation gate).

## Checks (run by the build)

```
SYNTH SELFTEST PASS worlds=500 fails=0 []
SOCREACH EXPERT success=1000/1000 mean_len=12.1 max_len=25
SOCREACH ORACLE GATE PASS {'true': {'n': 200, 'mean_steps': 11.44, 'success': 1.0}, 'swap': {'n': 200, 'mean_steps': 11.0, 'follow': 1.0, 'habit': 0.03}}
```

SoC-Reach dataset statistics and md5: `results/socreach_stats.json` (2000 episodes, 24947 frames, expert success 2000 / 2000).

Generated SoC-Reach sets used in Wave 1 (seeds 777000 + episode index, so every smaller set is a prefix of the larger ones):

| Set | Episodes | Frames | Expert success |
| --- | --- | --- | --- |
| `socreach50` | 50 | 624 | 50 / 50 |
| `socreach100` | 100 | 1,260 | 100 / 100 |
| `socreach200` | 200 | 2,424 | 200 / 200 |
| `socreach300` | 300 | 3,706 | 300 / 300 |
| `socreach500` | 500 | 6,294 | 500 / 500 |
| `socreach1k` | 1,000 | 12,392 | 1000 / 1,000 |
| `socreach` | 2,000 | 24,947 | 2000 / 2,000 |
| `socreach10k` | 10,000 | 124,219 | 10000 / 10,000 |
| `socreach50k` | 50,000 | 616,827 | 50000 / 50,000 |
| `socreach200k` | 200,000 | 2,468,832 | 200000 / 200,000 |

Nothing is downloaded; nothing is redistributed. Depth, LiDAR, voxel outputs and Levels 2-4 (meshes, physical interaction, long-horizon tasks) are planned for Phase 2.

## Licence

Apache-2.0 (`LICENSE`, `NOTICE`).

## Run

```bash
cd code && python synthworld.py --selftest 500 --demo world777.png
python socreach.py --check 1000 && python socreach.py --root ./socreach --episodes 2000
python eval_socreach.py --run none --oracle --n 200 --device cpu
```
