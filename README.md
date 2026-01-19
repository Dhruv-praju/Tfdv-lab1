#### This lab is about TFDV - a package used for data validation and anomaly detection

This package is used to detect following issues:

Concept Drift - Changes in the relationship between X and Y overtime. Mapping of Input-to-Output changes. The definition of "Spam" changes as spammers change their tactics of writing content

Data Drift - Serving data changes over period of time like after weeks or months E.g. Fashion Trends change over time on e-commerce platform

Distribution Skew - Distribution of Serving data is different than training data E.g. model was trained on young age group but after deploying old people are most frequent users (Facebook)

Schema Skew - Schema of training and serving data is different. This when serving data new features are present, which were not while training. E.g. 

Feature Skew - Feature values are different of training and serving data. This happens when New categories of a feature are detected in serving data. E.g. model is only trained on european(England, France, Germany) countries but after putting into production, data is also comming from united states

![TFDV architecture](./tfdv.png)

If this issues are not detected and monitored properly, it would lead to model decay. Hence model/pipeline monitoring and retraining is the solution of the above issues.

#### Slicing

It is used to assess performance of the model across groups/slices. E.g. To compare ML model performace across Male and Female. Data is grouped by gender and evaluated across males and females. Similary it can be done across countries, ethnicities, etc.
This is done to make sure that model is fair across groups and doesn't have bias for a particular group


