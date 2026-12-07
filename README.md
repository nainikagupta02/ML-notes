# ml notes

personal machine learning study notes by [nainika gupta](https://nainikagupta02.github.io/).

**read the notebook:** https://nainikagupta02.github.io/ML-notes/

## structure

- foundations
- training & evaluation
- supervised learning
- trees & ensembles
- clustering
- dimensionality reduction
- deep learning foundations
- survival analysis
- computational pathology
- genomics & pathways
- comparisons

the topic pages are concise notes adapted from my original study pages, with supplementary explanations and official references. the model and dimensionality-reduction pages include equations, parameter guidance, worked code examples, and ways to interpret results.

preprocessing includes pytorch datasets and data loaders. the unsupervised overview introduces additional methods such as hierarchical clustering, gaussian mixtures, anomaly detection, autoencoders, and topic modelling; these introductory summaries are not standalone tutorials.

## fill in a note

1. open a topic’s `.qmd` file under `notes/`.
2. replace the placeholders with your notes; the format is markdown with support for equations and code.
3. remove the `not yet written` badge when ready.
4. commit the changes. github actions rebuilds and publishes the site automatically.

keep headings and prose lowercase. preserve the case required by equations, variable names, code, and references.

## add a topic

copy `templates/note.qmd`, give it a title, and save it in the appropriate section under `notes/`. add its path to `_quarto.yml` and link it from the section’s `index.qmd`.

## local preview

install quarto 1.9.38 or newer, then run `quarto preview` from this folder. use `quarto render` to build the site in `_site/`.

## run the examples

use a separate python environment and install `numpy`, `pandas`, and `scikit-learn`. the umap example additionally needs `umap-learn`, and the data-loading example needs `torch`.

the newly filled model, clustering, decomposition, and preprocessing examples were checked with python 3.12, scikit-learn 1.9.1, numpy 2.5.5, pandas 3.1.2, umap-learn 0.6.0, and pytorch 2.15.0. they use synthetic data or scikit-learn's bundled digits data; the lazy-loading class expects your own fixed-shape `.npy` files.


## survival, pathology, and genomics examples

the survival examples additionally use `lifelines`. pathology snippets use synthetic tensors and do not download virchow2 weights or require access to real slides. deseq2 and fgsea examples require the corresponding bioconductor packages; their r syntax and base-r input preparation were checked here, but the package-dependent analyses were not executed in this environment.


## prerequisites for computational pathology

the deep learning foundations section gives a reading route through image fundamentals, tensors, neural networks, backpropagation, embeddings, transfer learning, and attention before virchow2 and mil. the cnn and normalisation explanations are introductions; u-net and a broader deep learning curriculum are not covered in full. all new examples use synthetic inputs and require only python and pytorch, without slide files, a gpu, or pretrained checkpoint downloads.
