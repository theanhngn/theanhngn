# Anh Nguyen

AI Engineer at VinSmartFuture · B.S. in Data Science, Northeastern University · [LinkedIn](https://www.linkedin.com/in/theanhnguyenz/)

I study how models reuse what they've learned across tasks. In our continual learning experiments, a model might identify a bird correctly, learn to recognize more species, then misclassify the very same image. **Could it recover the right answer just by choosing different experts?**

I also build tools that help operators investigate incidents in mobility systems. I'm interested in how an agent decides whether to reason further from the evidence it has or open another trace.

## SMoPE · ICLR 2026

**[One-Prompt Strikes Back: Sparse Mixture of Experts for Prompt-based Continual Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/099ba28b20462dac7bf057d21c27a011-Abstract-Conference.html)**  
Minh Le, Bao-Ngoc Dao, Huy Nguyen, Quyen Tran, **Anh Nguyen**, Nhat Ho

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/099ba28b20462dac7bf057d21c27a011-Paper-Conference.pdf) · [Official implementation](https://github.com/Minhchuyentoancbn/SMoPE) · [arXiv](https://arxiv.org/abs/2509.24483)

In SMoPE, we share one prompt across tasks and treat its key–value pairs as experts. During sparse routing, each attention head that uses the prompt selects five of 25 experts for a given image.

**My contribution.** I co-led the design of SMoPE and implemented the method. I designed the adaptive noise mechanism and ran the ablations that separated its effect from that of sparse selection.

My goal was to give other experts a chance to learn when the same few kept getting picked. A fixed penalty could overwhelm the scores in one head and barely affect another, so I scaled the penalty on frequently selected experts to each head's score range during training.

<details>
<summary>How much did adaptive noise help? Two ablations on CUB-200</summary>

Final average accuracy on the ten-task split of CUB-200. Differences are in percentage points (pp).

| Starting point | Baseline | With adaptive noise | Difference |
| --- | ---: | ---: | ---: |
| [Sparse selection](https://proceedings.iclr.cc/paper_files/paper/2026/file/099ba28b20462dac7bf057d21c27a011-Paper-Conference.pdf#page=9) · Table 4 | 79.12% | 85.36% | +6.24 pp |
| [Fixed penalty](https://proceedings.iclr.cc/paper_files/paper/2026/file/099ba28b20462dac7bf057d21c27a011-Paper-Conference.pdf#page=30) · Table 7 | 86.86% | 87.43% | +0.57 pp |

Table 4 measures the effect of adding the penalty to a sparse baseline, averaged over five runs. To ask whether scaling the penalty helped, I look at Table 7. Both variants penalize frequently selected experts, and the difference in their reported means is much smaller.

</details>

The ablations measured average accuracy. I wanted to follow individual images across tasks and see how a change in expert selection affected each prediction.

## What would the sixth expert have done?

In [routing-diagnostics](https://github.com/theanhngn/routing-diagnostics), I explored a smaller version of this question with a single sparse memory on handwritten digits. Swapping the fifth slot for the sixth repaired about 2% of forgotten predictions. It also broke enough correct predictions to leave accuracy almost unchanged.

Replaying the five slots an image had selected earlier revealed something I would have missed by counting repairs alone. Historical and random routes each recovered about 13% of forgotten predictions. Among predictions the model had kept right, replay broke 1.3% and random routing broke 58%. [Inspect individual cases](https://github.com/theanhngn/routing-diagnostics/blob/main/demo.ipynb).

There was a catch. A random route kept just one of the five current slots on average. Historical replay kept about three and a half. Keeping those exact shared slots and filling the rest at random reproduced about 90% of the repairs. [Which slots mattered?](https://github.com/theanhngn/routing-diagnostics/blob/main/research_notes.md)

Could I tell when to intervene without an image’s history? In a small transformer, swapping near ties initially repaired nothing. Then I noticed where the threshold spent its budget. The head with 13 of the 17 possible repairs received just 32 of 1,720 swaps.

That reminded me of the score ranges I had to account for in SMoPE. [Calibrating each head](https://github.com/theanhngn/routing-diagnostics/blob/main/calibration.md) changed where I spent the swaps. To find images whose predictions might change, I had better luck looking at how close the top two classes were. That led me to mistakes I could fix and correct answers I could spoil. [How often could a different route help](https://github.com/theanhngn/routing-diagnostics/blob/main/recovery.md), and could I tell before making the swap?

## When should a system ask for more evidence?

- [Evidence acquisition](https://github.com/theanhngn/evidence-acquisition) · A lookup can settle a question or come back empty. What happens to a learned policy when the cue it relies on becomes misleading?
- [Temporal evaluation](https://github.com/theanhngn/temporal-evaluation) · A sensor reading may arrive late and change again tomorrow. How much of a forecast's apparent accuracy survives when we replay what was available at the time?

Both studies use simulated data. The routing experiment uses public digits data and is separate from the SMoPE paper.

## Earlier coursework

- **Lab scheduling.** I helped write objective functions and tests for a team project that used evolutionary search to balance lab coverage, workload and teaching assistants’ preferences.
- **Boston transit coverage.** Our team used word clouds to see which terms dominated individual articles about the MBTA and a Sankey diagram to trace the words they shared.
