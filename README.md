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

## What would the sixth expert have done?

Two experts can score almost identically and fall on opposite sides of the cutoff. I'd like to freeze the model and replace the fifth-ranked expert with the sixth in one head. I'd count both the mistakes that swap repairs and the correct predictions it spoils.

The harder question is whether I can tell when to make that swap before I see the label.
