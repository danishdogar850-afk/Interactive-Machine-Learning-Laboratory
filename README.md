# ModelLab — Interactive Machine Learning Laboratory
An educational MATH 461 laboratory adapted for Danish, CASPAM BZU. Open index.html directly or use `python -m http.server 8080`. No npm or API credentials needed.

## Deployment
GitHub Pages: deploy from the main branch, root folder.

## Features
19 course topics; 11 live labs; 5 rotatable 3D scenes; three documented datasets; model comparisons; 10 educational prototype artifacts; 32 practice questions; 11 Python examples. The semester project classifies Wine examples (class 0 versus other cultivars) using two normalized chemical features and a deterministic held-out split.

## Attribution and integrity
Adapted from the Kashif Riaz ML Innovation Studio codebase (AI-assisted). This adaptation supplies a distinct light violet interface, horizontal navigation, redesigned homepage, graph palette and Wine project. It retains shared models and curriculum. It is not independent original work by Danish; students must verify, customize and disclose individual contributions and AI use in academic submission.

Educational simulations: the forest is a simplified bootstrap ensemble, SVM is linear, MDS is implemented but Isomap/LLE are Python examples, and face scoring is synthetic. Noniterative algorithms need dedicated stepwise animations for full rubric compliance. Most artifact examples use synthetic normalized inputs, not validated business data. Datasets from scikit-learn: https://scikit-learn.org/stable/datasets/toy_dataset.html .

## Homepage interaction update
The home page replaces automatic 3D motion with a real logistic-regression training experiment, step and play/pause controls, learning-rate selection, a computed loss curve, adjustable query features and classification threshold, holdout accuracy, preset samples, and curriculum search/category filtering. The separate geometry gallery is retained.
