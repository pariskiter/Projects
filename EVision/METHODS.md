# Methods

This note explains how the two analyses work and how to read their results. The data, project code and detailed rules are not included.

## System A: ranking customers

**Model.** System A is a spline logistic regression. Logistic regression combines the inputs into one score that separates past EV buyers from other owners. The spline terms let the effect of a numeric input follow a smooth curve instead of a straight line.

**Validation.** In 5-fold cross-validation, the records are split into 5 parts. Each part is scored by a model fitted on the others, so the reported figures describe records the model did not see during fitting. They do not show how it would perform in a later period or on a different customer base.

**AUC** is the chance that a randomly chosen past buyer scores higher than a randomly chosen non-buyer. The value of 0.647 is better than random order but modest: the two groups overlap considerably.

**Top-5% lift** compares the share of past buyers among the highest-scoring 5% with their share among all records. A lift of about 1.68x means that this group held about 1.68 times as many past buyers as a random group of the same size. It does not mean that most people in the group are buyers.

**Similarity, not purchase probability.** The model learns from who had already bought an EV. A high score means that an owner's record resembles those of past buyers. It does not measure whether the owner intends to buy now, or how they would respond to being contacted. The score is suited to ordering a contact list, not to predicting individual decisions or forecasting sales. The six tiers combine this score with a rule engine and call for the same caution.

## System B: exploring purchase intent

**Model.** System B uses ordinary least squares (OLS) regression on a 50-person survey. It estimates how stated interest in a battery-electric car changes with each factor while the other factors in the model are held constant. The strongest factors were used to build an intent index from 0 to 100. Home-charging readiness was the strongest positive factor (about +3.7 points). This is an association, not evidence of cause.

**Validation.** In leave-one-out cross-validation, the model is fitted on all respondents except one and predicts the one left out, repeated for every respondent. This suits a sample too small to set aside a separate test group. The R² of 0.32 means that most of the variation in stated interest was left unexplained.

**Why the results are exploratory.** The respondents were not randomly sampled, so they may not represent gasoline-car owners in general, and cross-validation cannot correct for that. In a small sample, a few answers can shift the estimates. The model was not validated on an independent sample, and stated interest may differ from actual purchases. The results are best treated as hypotheses to test.

## Limitations and next steps

This was a proposal-stage analysis. The system was not deployed, and no real conversion was measured. With more or better data, the next steps would be to:

- test System A on a later time period than the one used for fitting;
- record contacts and outcomes against a randomly chosen comparison group, to learn whether the ranking helps;
- check scores against observed purchase rates before treating them as probabilities;
- repeat the survey with a larger, random sample and test the System B index on it;
- follow respondents over time to compare stated interest with actual purchases.
