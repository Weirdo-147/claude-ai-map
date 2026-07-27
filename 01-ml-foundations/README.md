# Month 1 — ML Engineering Foundations

**Goal:** enough ML mechanics to reason about failure modes, plus the tooling you'll use every month after this — not a stats degree.

## Topics & Subtopics
- **Core ML mechanics**
  - Supervised vs unsupervised vs reinforcement learning
  - Train/val/test splits, cross-validation, data leakage
  - Bias-variance tradeoff, overfitting/underfitting, regularization (L1/L2, dropout)
  - Evaluation metrics: precision/recall/F1, ROC-AUC, RMSE/MAE, calibration
- **Classical ML (what actually runs in production)**
  - Linear/logistic regression, decision trees, random forests
  - Gradient boosting: XGBoost, LightGBM
- **Deep learning, conceptual layer**
  - Neural net basics, backprop intuition (not hand-derivation)
  - CNNs (vision), RNNs/LSTMs (legacy sequence), Transformers (why they won)
- **Engineering tooling**
  - pandas/numpy at a "clean messy data fast" level
  - scikit-learn `Pipeline` / `ColumnTransformer`
  - Experiment tracking: MLflow (self-host on your DO droplet)
  - Data versioning: DVC

## Reading
- *Designing Machine Learning Systems* — Chip Huyen (buy this, you'll reference it all 6 months)
- *Machine Learning Engineering* — Andriy Burkov (free online)
- Made With ML — madewithml.com (code-first, hands-on version of this month)
- "Rules of Machine Learning" — Martin Zinkevich (short article, industry standard)
- "Hidden Technical Debt in Machine Learning Systems" — Sculley et al., NeurIPS 2015 (20-min read, cite-worthy in interviews)

## Weekly Tasks

### Week 1 — Core mechanics
- [ ] Read Huyen ch. 1-2 (ML systems overview, framing ML problems)
- [ ] Read "Rules of Machine Learning" end to end
- [ ] Implement train/val/test split + cross-validation from scratch on a small dataset (no library shortcuts, so it actually sticks)
- [ ] Write a one-page note in your own words: bias-variance tradeoff, with an example from your own intuition

### Week 2 — Classical ML + metrics
- [ ] Train logistic regression, random forest, and XGBoost on the same dataset; compare metrics
- [ ] Implement precision/recall/F1/ROC-AUC by hand once, then confirm against sklearn's output
- [ ] Read Burkov ch. on classical ML production concerns
- [ ] Skim Transformers explainer (any solid one — goal is intuition, not derivation)

### Week 3 — Tooling + start Project 1
- [ ] Self-host MLflow on your DigitalOcean droplet
- [ ] Set up DVC on a new repo, version a dataset
- [ ] Export your own X/Twitter post history (engagement, timestamps, post type)
- [ ] Engineer features: post time, length, media presence, reply vs original

### Week 4 — Finish Project 1
- [ ] Build sklearn Pipeline for preprocessing
- [ ] Train XGBoost/LightGBM model on your Twitter data, log every run to MLflow
- [ ] Pick best run, write a short results note (what worked, what didn't)
- [ ] Read "Hidden Technical Debt in ML Systems," write 3 bullet takeaways tied to what you just built

## Project 1 — Predict my own Twitter growth
Use your real posting data (not Titanic/Iris) to predict engagement. Track every experiment in self-hosted MLflow, version the dataset with DVC. Output: a model you can actually use to decide when/what to post.

## Definition of Done
- [ ] Project 1 model trained, tracked in MLflow, versioned dataset in DVC
- [ ] You can explain precision/recall/F1 and bias-variance without looking it up
- [ ] You can explain why gradient boosting beats plain decision trees on tabular data
