# PLACE_LiDAR_BEVPlace

**PAI-SG Phase 11 `BEVPlace` - S-verification FAILED - challengers welcome**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| BEVPlace | `representation.feature_embedding` | supervised (place identity) | from_scratch, S budget | fail(below_min) | 0.917 | 1 / 5 |

## Method

Bird's-eye-view density image, features max-pooled over 8 rotations, NetVLAD. Common loss for all models: symmetric InfoNCE. Reference: 32-bin height histogram; minimum = reference + 0.05 (above 0.90: half of the remaining error).

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Luo et al., BEVPlace: Learning LiDAR-based place recognition using bird's eye view images, ICCV 2023

## Results

Data: KITTI Object, training frames 0-2999, SYNTHETIC revisits: database = 600 test frames, queries = the same places seen by another random subset of the LiDAR points after a random full yaw, up to 2 m shift and 3 cm noise.

Value: recall@1.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pc_bevplace` | 0.917 | 0.870 | 0.920 | 0.492 -> 0.032 | fail(below_min) |
| 778 | `pc_bevplace_s778` | 0.907 | 0.870 | 0.920 | 0.452 -> 0.030 | fail(below_min) |
| 779 | `pc_bevplace_s779` | 0.918 | 0.870 | 0.920 | 0.515 -> 0.036 | fail(below_min) |
| 780 | `pc_bevplace_s780` | 0.917 | 0.870 | 0.920 | 0.556 -> 0.038 | fail(below_min) |
| 781 | `pc_bevplace_s781` | 0.925 | 0.870 | 0.920 | 0.431 -> 0.032 | pass |

All 5 finished seeds: mean 0.917, range 0.907 - 0.925 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| database | 600 |
| params | 552920 |
| recall5 | 0.9883 |
| simple_reference_recall1 | 0.87 |
| train_min | 5.8 |
| peak_vram_gb | 1.28 |

</details>

There is no second drive through the same place in these data, so this is not a localisation benchmark. Consecutive frames of one drive can be near duplicates in the database; a recall below 1 does not always mean a wrong place. **Limit of this test:** the query comes from the same scan, so the height histogram used as the reference hardly changes, and it gets stronger with more points (8,192 here, 1,024-2,048 for some other models of this series). The minimum is therefore high (0.92-0.93), and a failure here does not show that the method is weaker than models with a lower minimum. The minimum was fixed before the runs and was not changed.

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`pc_bevplace`): fail(below_min) - 0.9166666865348816 < 0.92
- seed 778 (`pc_bevplace_s778`): fail(below_min) - 0.9066666960716248 < 0.92
- seed 779 (`pc_bevplace_s779`): fail(below_min) - 0.9183333516120911 < 0.92
- seed 780 (`pc_bevplace_s780`): fail(below_min) - 0.9166666865348816 < 0.92

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pc_bevplace_model.pth` (2.2 MB), SHA-256 `abebfe7e09ccceb2c5e0dff97864a3a46e7d8440fb205229c7c5deed01bda788`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_place.py --model bevplace --name pc_bevplace
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
