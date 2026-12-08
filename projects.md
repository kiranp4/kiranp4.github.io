---
layout: default
title: Projects
---

# Research & Projects

---

## De Novo Orthogroup Pipeline for Early Animal Phylogeny
**Undergraduate Researcher** · UC Berkeley Center for Computational Biology (Advisor: Prof. Daniel Rokhsar) · *March 2026 – Present*  
**Tools:** Python, `OrthoFinder`, `MAFFT`, `HMMER`, Slurm, NERSC Perlmutter

### Overview
Resolving deep metazoan phylogeny—specifically the branching order of sponges, ctenophores, cnidarians, and bilaterians—requires clean sets of single-copy orthologous genes. Existing approaches built from pre-defined subsets (such as BUSCO single-copy genes) can misassign paralogs from related gene families when genes are missing from an assembly. To prevent false orthology, I built a *de novo* gene-family clustering and quality-filtering pipeline across 21 reference genomes (19 metazoans and 2 choanoflagellate outgroups).

### Methodology & Results
* **Hierarchical Orthogroup Clustering:** Generated initial hierarchical orthogroups (HOGs) at the metazoan–choanoflagellate root with `OrthoFinder` and filtered for broad taxonomic representation ($\ge 6$ species across $\ge 2$ clades), yielding **8,834 candidate HOGs**.
* **Alignment Quality Scoring & Split-Gene Merging:** Computed multiple sequence alignments with `MAFFT` and scored each sequence on alignment completeness and modal amino acid agreement. Built an automated heuristic to detect adjacent gene fragments ($\le 10\text{ kb}$ or $\le 3$ gene indices apart) with complementary alignment coverage ($>80\%$ vs. $<20\%$), rescuing split gene predictions and pruning low-fit outliers.
* **Profile HMM Validation & Transcriptome Scanning:** Constructed profile HMMs (`HMMER`) for all 8,834 cleaned orthogroups—achieving **99.37% self-consistency** (187,196 of 188,388 sequences matching their source HOG)—and scanned 20 choanoflagellate transcriptomes to isolate **2,479 broadly conserved orthogroups** for downstream phylogenomic inference on NERSC Perlmutter.

![Sequence Fit Score Distribution](assets/fit_score_final.png)
*Distribution of sequence fit scores across metazoan clades and choanoflagellate outgroups after alignment cleaning.*

![Choanoflagellate Transcriptome Best-Hit Distribution](assets/hog_evalue_distribution_smear.png)
*Distribution of choanoflagellate gene best hit scores across all HOGs, sorted by increasing median HOG hit score.*

---

## Asymptotic Grundy Distributions in Random Combinatorial Games
**Independent Research** · Advisor: Prof. Eric Friedman · *August 2025 – December 2025*  
**Tools:** Python, Pandas, Matplotlib, Seaborn  
[Full Write-up (PDF)](assets/games_writeup.pdf)

### Overview
Impartial combinatorial games like Nim can be modeled as strictly descending directed acyclic graphs whose states are characterized by Sprague–Grundy values $SG(n) = \operatorname{mex}(\{SG(m) : n \to m\})$, where $SG(n) = 0$ denotes a losing position. To study how winning and losing states behave without structural move restrictions, I analyzed $n$-regular random generic combinatorial games in which each vertex $j$ samples $j$ outgoing edges with replacement from $\{0, \dots, j-1\}$.

### Key Findings
* **Monte Carlo Simulation & Scaling Collapse:** Simulated 20,000 random game trials up to pile size $n = 1,250$, demonstrating that the probability of a losing position $q_0^n = P(SG(n) = 0)$ decays as $1/n$ and observing a sharp data collapse when rescaling Grundy values by $j/n$.
* **Asymptotic Proofs:** Proved that $q_0^n \to 1/n$ as $n \to \infty$ (showing that first-player win probability approaches $1$ in unrestricted random games) and derived the cumulative losing-state density $p_0^n \to \log(n)/n$.
* **Tail Bounds via Coupon Collector:** Bounded the upper tail of the Grundy distribution by reducing move selection to the coupon collector's problem, proving that $q_j^n$ decays exponentially for $j > n/\log(n)$.

![Observed Losing Probability vs 1/n](assets/q0n.png)
*Simulated probability of a losing state ($q_0^n$) across 20,000 trials compared against the theoretical $1/n$ asymptotic curve.*