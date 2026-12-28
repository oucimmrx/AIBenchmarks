# Software Used

## OS
Ubuntu 26.04 boot to terminal only

## Harness
OpenCode Version 2.6.7

[Config Files](./OpenCodeConfigs)

## Engine
Basalt 0.10.0

[Config Files](./BasaltConfigs)

# Hardware
| Category | Name | Model Number | Info |
| --- | --- | --- | --- |
| CPU | Intel Core i7 | i7-14700F | [Specs](https://www.intel.com/content/www/us/en/products/sku/236854/intel-core-i7-processor-14700f-33m-cache-up-to-5-40-ghz/specifications.html) |
| First Graphics Card (PCIe 5.0 x16) | NVIDIA GeForce RTX 5070 Ti (16 GB) | GV-N507TEAGLE OC-16GD | [Specs](https://www.gigabyte.com/us/Graphics-Card/GV-N507TEAGLE-OC-16GD/sp) |
| Second Graphics Card (PCIe 3.0 x4) | NVIDIA GeForce RTX 5060 Ti (16 GB) | DUAL-RTX5060TI-O16G | [Specs](https://www.asus.com/us/motherboards-components/graphics-cards/dual/dual-rtx5060ti-o16g/techspec/) |
| RAM | 96 GB DDR5 | | 2x32 GB + 2x16 GB sticks running at 4000 MT/s |
| Motherboard | Gigabyte | B760M C V3 | [Specs](https://www.gigabyte.com/us/Motherboard/B760M-C-V3) |
| SSD | Samsung | 990 EVO Plus NVMe SSD (2TB) | [Specs](https://download.semiconductor.samsung.com/resources/data-sheet/samsung_nvme_ssd_990_evo_plus_datasheet_rev.1.0.pdf) |
| Power Supply | | | 850W PSU |

# Code
Existing online shop written using .net 10 C# Blazor Server.

Claude Opus 5.6 was used to help plan the addition of a feature rich shopping cart and checkout process. The plan consisted of 24 tasks to be done one at a time. Each task was a detailed spec but did not contain code to be included.

The document of tasks was given to my local AI agent and the agent was asked to do them one at a time using a sub-agent for each task.

Claude Opus 5.6 was given the resulting code that each run generated and asked to grade them on various categories (see results below).

Nothing about the hardware, software, models used, etc. was shared with Claude. It was given 5 folders with the code where folders were named "run1", "run2" and so on.

# Test Runs
| Run | Model | Reasoning Level | Info |
| --- | --- | --- | --- |
| run1 | Qwen3.8-FN-NVFP4-DQ8 | XHigh | [huggingface](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) |
| run2 | Qwen4-35B-A3B-MXFP8 | XHigh | [huggingface](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) |
| run3 | Muse-Glimmer-1.5-30B-NVFP4 | XHigh | [huggingface](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) |
| run4 | Qwen3.8-FN-NVFP4-DQ8 | Medium | [huggingface](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) |
| run5 | Qwen3.8-FN-NVFP4-DQ8 | High | [huggingface](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) |

# Results
Detailed results can be found [here](./scores.md)

## How to read the scores
Higher is always better

| Score | Meaning |
|---|---|
| 90–100 | Excellent, with little to improve |
| 80–89 | Good, with minor problems |
| 70–79 | Solid, with clear weak points |
| 50–69 | Works, but has a serious problem in this aspect |
| Below 50 | Needs rework in this aspect before use |

## Scores

All five are complete, working implementations with the same architecture and equally sound order and stock handling. The differences are mostly in input handling, screen design, code structure and size.

| Aspect | run1 | run2 | run3 | run4 | run5 |
|---|:---:|:---:|:---:|:---:|:---:|
| [Number of bugs](#1-number-of-bugs) | 2nd (74) | 5th (48) | 3rd (68) | 4th (67) | **1st** (90) |
| [Completeness](#2-completeness) | **1st** (96) | 5th (81) | 3rd (91) | 4th (88) | 2nd (92) |
| [Code design](#3-code-design) | 3rd (83) | 4th (77) | 5th (72) | **1st** (86) | 2nd (85) |
| [UI design](#4-ui-design) | **1st** (84) | 5th (70) | 4th (72) | 3rd (74) | 2nd (78) |
| [Transaction and concurrency safety](#5-transaction-and-concurrency-safety) | 2nd (94) | 3rd (89) | 5th (85) | 4th (87) | **1st** (95) |
| [Test coverage](#6-test-coverage) | 2nd (92) | 5th (80) | 4th (84) | 3rd (86) | **1st** (95) |
| [Phone layout](#7-phone-layout) | 5th (55) | **1st** (88) | 2nd (78) | 4th (62) | 3rd (76) |
| [Documentation](#8-documentation) | **1st** (93) | 5th (84) | 4th (88) | 2nd (91) | 3rd (90) |
| [Conciseness and ease of review](#9-conciseness-and-ease-of-review) | 4th (73) | 2nd (79) | **1st** (80) | 3rd (78) | 5th (70) |
|Finish Time (hrs) (not counted in Overall)|15|9|4.75|9.8|11.5|
| **Overall** | **2nd (83)** | **5th (75)** | **4th (79)** | **3rd (80)** | **1st (86)** |

Each cell shows the place, then a score from 1 to 100. Higher is always better, so a high bug score means fewer and milder bugs.

# Engine Stats

## Qwen3.8-FN-NVFP4-DQ8
![Stats](Qwen3.8.png)

## Qwen4-35B-A3B-MXFP8
![Stats](Qwen4.png)

## Muse-Glimmer-1.5-30B-NVFP4
![Stats](Glimmer.png)
