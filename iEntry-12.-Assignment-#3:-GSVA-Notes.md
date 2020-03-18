Notes from GSVA package vignette

GSVA package implements a non parametric unsupervised method for assessing gene set enrichment (GSE) in
gene expression microarray and RNA seq data.

In contrast to most GSE methods, GSVA performs a change in coordinate systems, transforming the data from
a gene by sample matrix to a gene set by sample matrix, and thereby allow for the evaluation of
pathway enrichment for each sample.

This transformation is done without the use of a phenotype, thus facilitating open ended analysis
in a pathway centric manner

GSEA is a...
Method designed to assess the concerted (joint) behavior of functionally related genes forming a set,
between two well-defined groups of samples.
Because it does not rely on a "gene list" of interest but on the entire ranking of genes,
GSEA has been shown to provide greater sensitivity to find gene expression changes of small magnitude
that operate coordinately in specific sets of functionally related genes.

GSVA allows the assessment of the underlying pathway activity variation by transforming the gene by
sample matrix into a gene set by sample matrix without the a priori knowledge of the experimental
design, which is both non-parametric and unsupervised, and bypasses the conventional approach
of explicity modeling phenotypes within enrichment scoring algorithms.

The focus is therefore placed on the relative enrichment of pathways across the sample space rather
than the absolte enrichment with respect to a phenotype.

Permits the use of traditional analytical methods such as classification, survival analysis,
clustering, and correlation analysis in a pathway focused manner

Also allows sample-wise comparisons between pathways and other complex data types such as miRNA,
binding data, CNV, SNPs.

However, for case-control experiments, or data with a moderate to small sample size (<30), other
GSE methods that explicitly include the phenotype in their model are more likely to provide
greater statistical power to detect functional enrichment.

The two main inputs for GSVA are a matrix of normalized expression values for p genes by n samples,
and a collection of gene sets

1. Kernel estimation of the cumulative density function (kcdf) and Gaussian and Poisson Kernels of
the genes and their expression levels

2. Expression-level statistic is rank ordered for each sample

3. For every gene set, KS-like rank statistics is calculated.

4. GSVA enrichment score is either the diff between the two sums or the maximum deviation from zero.
