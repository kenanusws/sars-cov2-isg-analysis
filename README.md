# SARS-CoV-2 ISG Analysis

This repository contains the Python-based transcriptomic analysis workflow used in my undergraduate thesis : 

**Mechanisms of Interferon Response Suppression During Viral Infections: Current Approaches and Bioinformatic Perspectives**

One of the main goals of this workflow was to make transcriptomic data analysis more accessible to researchers and clinicians without advanced bioinformatics training. 
The script converts large RNA-seq datasets into easily interpretable gene expression summaries and visualizations, allowing users to explore biological results without extensive computational expertise.

## Dataset

GEO accession number: GSE147507

## Cell Model

NHBE (Normal Human Bronchial Epithelial Cells)

## Software

- Python 3.11.7
- pandas 2.1.4
- numpy 1.26.4
- matplotlib 3.8.0
- requests 2.32.3

## Analysis Workflow

1. Import RNA-seq dataset
2. Separate control and SARS-CoV-2 infected samples
3. Calculate mean expression values
4. Compute log2 fold change (log2FC)
5. Identify selected interferon-stimulated genes (ISGs)
6. Visualize gene expression changes

## Output

Bar plot showing differential expression of selected ISGs during SARS-CoV-2 infection.
