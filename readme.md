# Robin4SL

**Relational Omics Bi-expert Inductive Network for Synthetic Lethality**

Synthetic lethality (SL) describes a relationship in which cells tolerate perturbation of either of two genes alone but not their combined perturbation. Robin4SL is a cancer-conditioned, bi-expert deep learning framework for prioritizing SL gene pairs, including pairs whose genes lack supervised SL neighborhoods in the training data. It integrates five molecular modalities — gene expression, gene dependency, mutation, copy number variation, and DNA methylation — with positive training SL context and heterogeneous biomedical knowledge.

The **omics–SL expert** encodes the five modalities and uses a two-layer GraphSAGE aggregator over positive training SL edges; a bounded gate preserves a direct omics path for genes without SL context. The **knowledge-graph expert** applies a heterogeneous graph Transformer (HGT) to typed relations among genes, functional terms, pathways, diseases, and cell lines. Both experts generate symmetric pair representations and expert-specific logits, conditioned on cancer context via feature-wise linear modulation (FiLM). No trainable per-gene identifier embeddings are used. A reliability-aware softmax gate fuses the expert logits according to gene novelty, information coverage, graph connectivity, and cancer context, and temperature scaling fitted on validation data calibrates the final scores.

This repository contains the model implementation, strict C1/C2/C3 data-splitting protocol, ten-fold training and evaluation pipeline, and inference utilities.

## Highlights

- **Inductive by design.** Supports C1 (new pairs between training-seen genes), C2 (one unseen gene), and C3 (both genes unseen). C3 is fully gene-isolated, providing the strictest test of generalization to new genes.
- **Reliability-aware evidence fusion.** Expert contributions adapt to per-pair information availability rather than being fixed a priori.
- **Pseudo-inductive training.** During C2/C3 training, SL context is withheld from a random subset of training genes, preparing the model for gene-isolated inference without using held-out data.
- **Leakage-controlled pipeline.** Preprocessing and the cancer vocabulary are fitted on training data only; splits preserve unordered-pair integrity and use fixed random seeds.

## Benchmark

In the fully inductive C3 setting, ten-fold cross-validation achieved mean AUROC **0.8376**, AUPRC **0.8101**, F1 **0.7228**, top-10% precision **0.9418**, and top-10% NDCG **0.9373**. Robin4SL outperformed seven comparison methods on all five metrics. Its AUROCs were 0.9518 in C1 and 0.9033 in C2.

## Quick start

```bash
pip install -r requirements.txt
python main.py --scenario C3 --cv --folds 10   # use C1 or C2 for the other protocols
python infer.py --help
```

The reported benchmark configuration uses prepared input data and a local PubMedBERT checkpoint. Default paths are defined in `config.py` and can be overridden with `CM4SL_DATA_DIR`, `CM4SL_OUTPUT_DIR`, and `CM4SL_BASE_DIR`. The codebase retains the `CM4SL_*` environment-variable prefix and the `Columbina 4.0-MoE` architecture label.

The accompanying candidate resource is available at [Robin Database](https://www.tmliang.cn/robin/#/home).
