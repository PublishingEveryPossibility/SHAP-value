# Explaining California housing predictions

Which features move a random forest’s prediction up or down? This lab applies TreeExplainer to 1,000 held-out California housing examples. The summary plot compares features across observations. The dependence plot focuses on median income (MedInc).

## Run the notebook

Open [SHAP.ipynb](SHAP.ipynb) in a Python 3 Jupyter environment. Install the dependencies in a notebook cell with `%pip install numpy pandas scikit-learn matplotlib shap`. Run `import sys` before the first setup command, which references `sys.executable`. With dependencies installed, skip the old notebook extension commands and start at the library imports.

Allow network access for the first dataset download. Read each point as a contribution to a model prediction. The plot alone cannot establish what causes prices to change.

Explore the underlying idea · [Exact Shapley values for three agents](https://github.com/PublishingEveryPossibility/Game_Theory)

## AI experiments and model interpretation

[Income classification and fairness](https://github.com/PublishingEveryPossibility/Bias-Detection-Exercise) · [Fashion-MNIST GAN](https://github.com/PublishingEveryPossibility/GAN-Generative_Adversarial_Network)
