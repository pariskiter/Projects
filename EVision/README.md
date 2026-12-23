# EVision: EV Trade-in Advisor (TOYOTA / Hotai AI Hackathon 2026)

A data analysis project from the TOYOTA (Hotai) AI Hackathon, June to October 2026. A 4-person team proposed an advisor inside the My Toyota App that helps gasoline-car owners decide whether switching to an EV fits their situation, and recommends hybrid or plug-in hybrid models when it does not.

This folder covers the data analysis part. The app, website and AI features were built by other team members and are not included.

> **No competition data or project code is included.** This folder contains written explanations and a demo notebook that runs on fully synthetic data.

## Role

Data Lead, team of 4

- System A: customer ranking model and six-tier segmentation
- System B: purchase-intent index from a 50-person survey
- Cross-validation of both models and notes on their limits
- Planning, directing and editing the three-minute demo video

## Demo video

A three-minute walkthrough of the product: [Watch on YouTube](https://www.youtube.com/watch?v=cu4op6SERQs)

## The problem

Many gasoline-car owners wonder whether an EV would fit their life, but a customer database cannot say who is worth contacting, and a small survey cannot say how many people the findings apply to. The analysis was split into two systems that answer different questions.

## System A: who is worth contacting

- **Data:** about 1M de-identified customer records from the company's customer data platform (not included).
- **Method:** spline logistic regression (scikit-learn) to score how closely each owner resembles past EV buyers. Scores were combined with a rule engine into six tiers (A to F).
- **Results:** 5-fold cross-validated AUC of 0.647 and a top-5% lift of about 1.68x over random. About 700K owners fell into the candidate tiers.
- **How to read it:** the score measures similarity to past buyers. It is **not** a probability of purchase, and the AUC is modest. It is meant for ranking who to contact first, not for predicting individual decisions.

## System B: what drives purchase intent

- **Data:** a questionnaire the team designed and collected, with 50 respondents (not included). The sample was not random.
- **Method:** OLS regression (statsmodels) to find which factors relate to interest in a battery-electric car, then a 0 to 100 intent index built from the strongest ones.
- **Results:** home-charging readiness was the strongest positive factor (about +3.7 points). Leave-one-out cross-validation gave R² of 0.32.
- **How to read it:** with 50 non-random responses, these results are exploratory. The model was not validated on an independent sample.

## Where this fits in the product

The six tiers from System A are shown in the team's dealer back office as a customer overview and marketing list. The app, website and back end were built by other team members in a separate private repository.

More detail on the methods is in [METHODS.md](METHODS.md).

## Demo notebook

`demo_synthetic.ipynb` reproduces the System A method on **fully synthetic data**: a spline logistic regression with 5-fold cross-validation, reporting AUC and top-5% lift. The numbers it prints come from made-up data and are **not** the project's results.

## Limitations

- Results come from a proposal-stage analysis. The system was not deployed, and no real conversion was measured.
- Any revenue or unit estimates in the team's proposal were scenario assumptions, not measured outcomes.
- System A's score reflects similarity, and System B's index rests on a small, non-random survey.

## Tools

Python, pandas, NumPy, SciPy, scikit-learn, statsmodels, optbinning, ruptures, matplotlib.
