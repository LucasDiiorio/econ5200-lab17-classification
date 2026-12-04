# econ5200-lab17-classification
Classification: Ranking Is Not Calibration

Objective

I examined the difference between a classification model's ability to rank borrowers by default risk and its ability to produce accurate default probabilities.

Methodology

Simulated 8,000 loans using a known logistic default model.

Fitted a logistic regression and a random forest and compared their AUC scores, Brier scores, and reliability diagrams.

Retrained the random forest on a balanced sample to examine how changing default prevalence affects predicted probabilities.

Applied Platt scaling and isotonic calibration using separate calibration and evaluation datasets.

Evaluated lending decisions with a missed default costing 8 times as much as a false alarm.

Compared a cost-based probability threshold with a threshold selected on the calibration data.

Wrote my own expected calibration error function and developed a reusable classify_tools.py module that reports discrimination and calibration separately.

Key Findings

Logistic regression achieved an AUC of 0.8389 compared with 0.8232 for the random forest. The forest's predicted probabilities never exceeded 0.735.

The balanced forest achieved an AUC of 0.8249 but predicted an average default rate of 38.8% against an actual rate of 13.3%.

Platt scaling reduced the balanced forest's Brier score from 0.1710 to 0.0930 while leaving its evaluation AUC unchanged at 0.8178.

Calibration reduced lending costs from 791.7 to 508.3 per 1,000 decisions.

Expected calibration error fell from 0.2613 to 0.0242 after Platt scaling.

Tuning the raw probability threshold to 0.52 reduced lending costs to 491.7 per 1,000 decisions without repairing the probabilities themselves.

I demonstrated that a model can rank borrowers well while producing inaccurate probabilities. Accurate calibration matters when predicted probabilities are used to make financial decisions rather than simply rank observations.
