# CellPerturb AI: Exploring CellGemma for Drug-Induced Transcriptional Response Prediction

**Project type:** Independent computational biology learning project  
**Status:** Exploratory proof-of-concept; not experimentally validated  
**Model:** Google CellGemma E4B  
**Perturbation example:** Panobinostat, 0.5 µM  
**Cell context:** A549  
**Perturbation resources:** Tahoe dataset and matching Tahoe ExpressionDecoder

## Overview

CellPerturb AI is an exploratory project to learn how a biological foundation model can be applied to cellular perturbation analysis.

For this first project, CellGemma was run on a Tahoe A549 control-cell profile with a Panobinostat perturbation prompt. The workflow explored the model's two-stage design:

1. **CellGemma generation:** generate a ranked list of predicted residual gene-expression changes (`+GENE` and `-GENE`).
2. **Expression reconstruction:** use the matching Tahoe ExpressionDecoder to reconstruct numerical expression estimates from ranked predictions.

The predicted gene list was then explored using Gene Ontology Biological Process and Reactome over-representation analysis.

This repository is a learning and implementation record. It does **not** establish a new Panobinostat mechanism, therapeutic effect, or experimentally validated drug response.

## Research question

Can CellGemma be used to generate and explore a drug-associated transcriptional response signature for Panobinostat in an A549 cell context, and what biological themes are represented in the predicted genes?

## Computational setup

The project was developed in Google Colab using an NVIDIA Tesla T4 GPU.

| Component | Configuration used |
|---|---|
| Model | `google/cellgemma-e4b` |
| Cell context | A549 |
| Dataset / decoder | Tahoe |
| Control profile | First profile in bundled Tahoe control sample |
| Perturbation | Panobinostat |
| Prompt concentration | 0.5 µM |
| Quantization | 4-bit NF4 |
| Generation temperature | 0.7 |
| Expanded generation limit | 1,024 new tokens |
| GPU | NVIDIA Tesla T4 |

The project used the CellGemma checkpoint, tokenizer, bundled control-cell sample, Tahoe decoder, and global mean-shift values from the official model repository.

## Workflow

1. Set up the Colab environment and load CellGemma E4B with 4-bit NF4 quantization.
2. Load the Tahoe control-cell sample and matching Tahoe ExpressionDecoder.
3. Prepare a control expression profile and mean-shift baseline.
4. Construct a Panobinostat perturbation prompt using the model's expected prompt structure.
5. Generate a ranked signed gene list.
6. Explore numerical expression reconstruction using the Tahoe decoder.
7. Perform separate enrichment analyses for predicted upregulated and downregulated genes, using the Tahoe gene universe as the background.
8. Review biological themes and document limitations.

## Exploratory output summary

The expanded generation produced:

- 248 unique first-occurrence upregulated gene predictions.
- 250 unique first-occurrence downregulated gene predictions.
- 14 repeated entries recorded during parsing.

Selected genes with relatively large reconstructed residuals included SERPINE1, FNDC3B, MDM2, CA12, SMAD3, NDRG1, SOD2, HSP90B1, HSPA5, and MYH9.

Preliminary enrichment analysis highlighted themes including:

- RHO GTPase cycle and RHO GTPase effectors.
- RAC1 GTPase cycle.
- Cytoskeletal organization and filopodium assembly.
- RNA deadenylation and degradation.
- Signal transduction, protein ubiquitination, focal adhesion, and chromatin remodeling.

These outputs are **model-derived exploratory results**. Enrichment indicates over-representation of genes in annotated gene sets; it does not demonstrate pathway activation or inhibition.

## Important methodological limitations

Please read this section before interpreting or reusing the results.

1. **Single control profile and single perturbation.** The demonstration used one A549 control profile and one Panobinostat condition. It is not a multi-replicate or dose-response experiment.
2. **Training-domain overlap.** Tahoe is a CellGemma perturbation-data domain. This demonstration should not be described as independent validation or as a confirmed unseen-compound test.
3. **4-bit quantization.** The model was run using 4-bit NF4 quantization to fit the available T4 GPU. Predictive accuracy under this quantization setting was not independently benchmarked in this project.
4. **Decoder implementation audit required.** The numerical reconstruction was implemented in a custom notebook function. Its feature encoding and outputs have not yet been verified line-by-line against Google's complete official inference implementation. Therefore, reconstructed numerical values and downstream enrichment results should be treated as provisional until this parity check is completed.
5. **No experimental validation.** No new wet-lab experiments were performed. The project does not establish that Panobinostat causes the predicted changes in A549 cells.
6. **Exploratory enrichment.** Pathway results depend on the selected gene list, gene-set libraries, and background universe. Related pathway terms can share many genes.

## Repository structure

```text
CellPerturb-AI/
├── README.md
├── REFERENCES.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── panobinostat_tahoe_a549.ipynb   # add exported Colab notebook
├── results/
│   └── README.md                      # add small, shareable derived outputs
└── figures/
    └── README.md                      # add figures generated by the notebook
```

## Reproducing the work

The recommended starting point is the exported Google Colab notebook in `notebooks/`.

1. Open the notebook in Google Colab.
2. Select a GPU runtime if available.
3. Install the Python dependencies listed in `requirements.txt`, while retaining the PyTorch/CUDA build supplied by the Colab runtime.
4. Load the CellGemma checkpoint and the corresponding Tahoe resources from the official Hugging Face repository.
5. Run the notebook cells in order.

The model weights and source dataset files are not included in this GitHub repository. They should be obtained from their official sources and used in accordance with their respective terms.

## Responsible interpretation

This project is intended to demonstrate technical learning and exploratory computational analysis. Predicted gene directions, reconstructed expression estimates, and pathway enrichments are hypotheses for further investigation—not experimental findings, clinical evidence, or therapeutic recommendations.

## Acknowledgements

- Google / Google DeepMind for CellGemma and its documentation.
- The Tahoe perturbation dataset contributors.
- The open-source Python ecosystem, including PyTorch, Transformers, Hugging Face Hub, pandas, NumPy, SciPy, and GSEApy.
