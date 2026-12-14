# Predictive Analytics for Subscriber Retention
## Predictive Subscriber Churn Modelling
End-to-end churn analysis for a digital streaming platform — raw subscriber data to validated predictions and prescriptive retention strategy - built entirely in R and Quarto.

## Language Report

### What this project does
A streaming platform's leadership team knows its churn rate after the fact but cannot predict who is about to leave. This project closes that gap by building an interpretable churn model over 5,000 subscriber records spanning a three-month window, then translating the model's coefficients into concrete, prioritised retention interventions.

The full analysis follows the OSEMN pipeline (Obtain → Scrub → Explore → Model → iNterpret), with a strict train/test discipline: all exploration and model fitting happen on a 70% training partition; the 30% holdout is touched exactly once, to score the final model.

## Key results
#### 1 
##### Finding 
Consumption depth protects retention	
##### Effect
Each additional weekly streaming hour cuts the odds of cancellation by 24.7% (OR = 0.753)	
##### Evidence
Logistic regression, p < 0.001

#### 2
##### Finding 
Support friction is the sharpest risk signal
##### Effect
Each support contact in the window raises cancellation odds by 60.1% (OR = 1.601)
##### 3 Evidence
Logistic regression, p < 0.001

#### 3
##### Finding 
Premium tiers are structurally stickier
##### Effect
Each $1 of monthly fee lowers cancellation odds by 3.7% (OR = 0.963)
##### Evidence
Logistic regression, p = 0.001		

#### 4
##### Finding 
Login frequency ≠ loyalty
##### Effect
Active days predict how much subscribers watch, but have no independent effect on churn (p = 0.742)
##### Evidence
Contrast of linear vs logistic models

#### 5
##### Finding 
Demographics don't drive churn
##### Effect
Age shows no significant relationship with cancellation (p = 0.293)
##### Evidence
Logistic regression


Model performance on the 1,500-row holdout: 75.5% accuracy against a 74% naive baseline, with AUC 0.754 — meaning the model correctly ranks the at-risk subscriber three times out of four. The headline number deliberately reported alongside its class-imbalance context (26% base churn rate), since raw accuracy flatters models on imbalanced outcomes and discriminating risk ranking is what a targeted retention program actually consumes.

## Method
### Import & clean:
janitor::clean_names() standardisation, missing-data diagnostic across all 26 tracking variables (gaps confined to support-call metadata unused by the models)
### Explore:
Distributions and outcome-stratified visualisations on the training partition only
### Model:
two complementary GLMs:
multiple linear regression predicting weekly streaming hours (what drives engagement)
multiple logistic regression predicting 3-month cancellation (what drives churn), with odds-ratio interpretation
### Validate:
Holdout scoring with accuracy, naive baseline, and ROC/AUC (pROC)
### Prescribe:
Three operational interventions derived directly from coefficient magnitudes: engagement-drop email triggers, a two-ticket support escalation queue, and defensive retention capital aimed at entry-level tiers
set.seed(42) — the full pipeline is reproducible

## Reproducing
Requires R (≥ 4.1) with:

install.packages(c("tidyverse", "janitor", "broom", "knitr", "pROC"))

Place the dataset beside the .qmd and render:

quarto render churn-analysis.qmd

## Notes
Built as coursework for a postgraduate business analytics subject, subsequently revised for portfolio presentation — including the addition of holdout validation, baseline comparison, and a rewritten interpretation layer.
Model coefficients are reported as associations from observational data; the recommended interventions are framed as operational hypotheses for A/B testing rather than structural certainties.
