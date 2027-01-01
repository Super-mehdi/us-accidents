# Context

 This is an academic project given by our professor in his Deep Learning course. I am required to take the goal which has been assigned to me (mentionned below) and produce the best possible model, since not doing so will result in failing the course. 

 **Dataset :** US Accidents dataset from Kaagle (500K locally and the 7.3M on Google Colab).
 
 **Goal :** "Study the impact of precipitations and other weather stimuli on accidents occurence."
 
 **Environment :** PC with the small dataset and Google Colab when using the big one. Thus, all notebooks should account for that eventual switch of datasets.
 
 **AI assistant :** Permitted. I am using OpenCode (I am broke haha) and Claude Code.

# Interactive report

 The whole project can be explored in [`reports/presentation.html`](reports/presentation.html), in English and in French: the methods, the results, the limits and a glossary.

 **How to open it :** download the file and open it in a browser. It works without internet, and there is nothing to install.

 **What you can do with it :**
 - Change the place, the time and the weather, and see how many accidents the regression expects.
 - Replay the matched pairs on real hours, one step at a time.
 - Give a real rainy hour of 2022 dry weather instead, and see how the network reacts.
 - Compare the effects found by the three iterations.

 **Keys :** arrows to change slide, `D` for details, `G` for the glossary, `L` for the language, `F` for full screen.

# Research 

 I read around the topic before starting, some papers only partly (abstracts or excerpts).

## Definitions

 - **Statistical test :** a method for checking whether a pattern in data would be surprising if there were no real difference or relationship.
 - **Chi-square test :** a statistical test for checking whether two categorical variables are related, such as rain category and accident severity.
 - **Mann-Whitney U test :** a test for comparing the values or ranks of a numeric measure between two independent groups, without requiring normally distributed data.
 - **Matched pairs :** pairing an exposed observation (for example, a rainy hour) with a similar comparison observation (a dry hour at the same place and time) to reduce differences between the groups.
 - **Regression :** a method for estimating how an outcome is associated with one or more input variables.
 - **Statistical model :** a simplified mathematical description of how an outcome is related to one or more factors, used to explain patterns or make estimates.
 - **Logistic regression :** a regression model that estimates the probability of a binary outcome, such as whether an hour has an accident.
 - **Poisson regression :** a regression model for counts of events, such as the number of accidents in an hour.
 - **Negative binomial regression :** a count regression that can handle overdispersion, when counts vary more than a Poisson model expects.
 - **Overdispersion :** when observed count values vary more than expected under a Poisson model (whose mean and variance are equal).
 - **Decision tree :** a model that makes predictions by splitting observations into groups using a sequence of questions about their features.
 - **Boosted trees :** a model that combines many decision trees, each one correcting some errors made by the earlier trees.
 - **Confounder :** a factor related to both the weather exposure and accidents that can make their relationship look stronger or weaker than it is.
 - **Quasi-experimental design :** a way to estimate an effect from observational data by using a comparison that resembles an experiment, even though people or events were not randomly assigned.
 - **Difference-in-Differences (DiD) :** comparing the before-and-after change in one group with the change in a comparison group; it relies on the groups having similar trends without the exposure.
 - **Threshold/discontinuity comparison :** comparing observations just above and below a cutoff where exposure or treatment changes; observations near the cutoff must otherwise be comparable for this to support a causal interpretation.
 - **GRU :** a recurrent neural network that uses gates to retain or update information over a sequence, similar to an LSTM but with a simpler structure.
 - **Spatio-temporal model :** a model that learns patterns across both locations and time.
 - **Ablation :** removing or disabling a feature or feature group and checking how model performance or predictions change.
 - **Perturbation/counterfactual curve :** changing one model input while holding others fixed and plotting how the prediction responds; this shows model behavior, not necessarily a real-world causal effect.
 - **Feature attribution :** estimating how much individual input features contribute to a model's prediction. Gradients are one way to measure how sensitive a prediction is to an input.
 - **Non-linear interaction :** when the combined relationship of two inputs with an outcome cannot be described by simply adding their separate effects.
 - **Temporal carry-over :** when an earlier condition continues to influence outcomes at a later time.
 - **Significant :** unlikely to show up by chance alone if there were no real effect.
 - **Neural network :** a model made of layers that learns patterns from examples. Deep learning uses several layers.
 - **Dense layer :** a layer where every unit is connected to all the outputs of the previous one.
 - **MLP :** a simple neural network made of dense layers.
 - **LSTM :** a neural network that reads data in order and remembers earlier steps.
 - **ConvLSTM :** an LSTM that also looks at neighbouring areas on a map.
 - **Transformer :** a neural network that learns which parts of a sequence to pay attention to.
 - **SHAP :** a way to estimate how much each input contributed to a model's prediction.
 - **Association vs cause :** two things happening together does not prove that one produces the other.

## Consulted ressources

 **Statistical studies :** They try to measure the effect of weather.
 - [Eisenberg (2004)](https://u.demog.berkeley.edu/~jrw/Biblio/Eprints/%20D-F/eisenberg.2003.precipitation.road.accidents.pdf) : negative binomial regression. Rain is riskier after a long dry spell.
 - [Jaroszweski & McNamara (2014)](https://research.birmingham.ac.uk/files/16369414/Jaroszweski_Influence_rainfall_road_accidents_Travel_Behaviour_Society_2014.pdf) : matched pairs with weather radar.
 - [Tamerius et al. (2016)](https://iro.uiowa.edu/esploro/outputs/journalArticle/Precipitation-Effects-on-Motor-Vehicle-Crashes/9984083818902771) : effects vary with place, time and conditions.
 - [Theofilatos (2017)](https://peeref.com/works/46951441) : found no significant effect of weather on urban main roads.

 **Deep learning studies :** They mostly try to predict accidents, not measure the effect of rain.
 - [DAP, Moosavi et al. (2019)](https://arxiv.org/abs/1909.09638) : LSTM and dense layers, by the authors of my dataset. Rain is not studied on its own.
 - [Ren et al. (2018)](https://arxiv.org/abs/1710.09543) : LSTM on past accidents, no weather.
 - [Ogungbire & Pulugurtha (2026)](https://arxiv.org/abs/2603.04551) : ConvLSTM for weather-related crashes, but weather is not an input.

 **Method from another field :** [A Transformer on rainfall history for landslides](https://www.sciencedirect.com/science/article/pii/S1674987126000496), explained with SHAP.

 **What I take from it :** I will measure the effect with statistics and matched pairs, then check whether deep models fed with weather tell a similar story. The dataset only contains accidents, so I must add the hours with none. I also have no traffic volume, and my results will be associations, not proof of cause.

## Conclusion

To study how precipitation and other environmental factors relate to accident occurrence, prior work generally relies on three main families of approaches:

1. **Statistical & Classical Machine Learning Models**
   - **Approaches:** Simple statistical tests (e.g., chi-square, Mann-Whitney), logistic regression (binary outcomes), count regressions such as Poisson or negative binomial regression (event counts/overdispersion), and tabular ML models (e.g., decision trees/boosted trees).
   - **Role:** Establish fast, readable baselines, check variable directions, and model general associations or risk scores.
   - **Limitation:** Sensitive to missing confounders (such as traffic volume or reporting bias), so coefficients describe association rather than guaranteed causation.

2. **Causal & Quasi-Experimental Designs**
   - **Approaches:** Matched pairs / matching, Difference-in-Differences (DiD), and threshold/discontinuity comparisons (e.g., right before vs. right after an event, or comparing near-identical conditions differing mainly in weather).
   - **Role:** Approximate real-world causal effects by reducing obvious selection and context differences.
   - **Limitation:** Still constrained by observational data quality and unobserved factors; rarely a complete proof on raw logs.

3. **Deep Learning & Post-Hoc Model Auditing**
   - **Approaches:** Sequence and neural architectures (e.g., MLPs, LSTMs, GRUs, or spatio-temporal variants) paired with auditing methods—ablations (removing/toggling feature groups), perturbation/counterfactual curves (varying one input while holding others fixed), and attribution (gradients, SHAP).
   - **Role:** Capture non-linear interactions and temporal carry-over effects, then inspect how the trained model's risk predictions react to inputs.
   - **Limitation:** Audits model-implied sensitivity (what the network learned), not direct physical causation, and inherits the ceiling of the underlying dataset.

# Approach
 
 In order to make sure I am not missing out on any approach and that I am keeping an open spirit. I will give time to each and every single approach, so that I could have sort of a benchmark at the end of the project. 

Thus, the project will be carried in 3 iterations, each one trying a new approach : 

- **Iteration 1:** Simple statistical tests and models.
- **Iteration 2:** Causal & Quasi-Experimental Designs
- **Iteration 3:** Deep Learning & Post-Hoc Model Auditing

# Iteration 1 : Statistical tests and models

 **Status :** done on the 500K dataset, not yet run on the full one. Everything is in [`notebooks/iteration_1.ipynb`](notebooks/iteration_1.ipynb).

 **Question :** for the same place and a comparable time, how does the number of reported accidents change with weather conditions?

## What was done

 1. **Cleaning :** counted repeated records once, and removed roadworks and the periods when data collection stopped.
 2. **Hourly table :** one row per county and hour, including the hours with no accident. It covers 49 busy counties in 2021 and 2022 (799,190 rows, 100,360 accidents).
 3. **Weather :** added airport measurements from the [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/request/download.phtml) to every row, because the dataset only gives the weather of accidents.
 4. **Tests :** chi-square and Mann-Whitney, to compare the raw data.
 5. **Models :** Poisson and negative binomial regressions. A baseline knows only the place and time, and a second model adds the weather.
 6. **Evaluation :** trained on 2021 and tested on 2022. The effects were then estimated again on 2022, on 2020, with a single source and with 97 counties.

## Results

 **Effects**, compared with similar places and times. For example, ×1.46 means 46% more accidents. Rain is compared with dry hours, snow with hours without snow, temperature with 50-70°F, and visibility with 10 miles or more.

| Factor | 2021 | 2022 | Conclusion |
|---|---|---|---|
| Trace of rain | ×1.20 | ×1.15 | More accidents |
| Light rain | ×1.46 | ×1.38 | More accidents |
| Moderate rain | ×1.82 | ×1.79 | More accidents |
| Heavy rain | ×1.80 | ×1.51 | More accidents, size less certain |
| Snow | ×1.28 | ×1.53 | More accidents, but unclear in 2020 |
| Visibility under 3 miles | ×1.11 | ×1.15 | Slightly more, but unclear in 2020 |
| 70-90°F | ×1.07 | ×1.10 | Slightly more, but absent in 2020 |
| Freezing | ×1.11 | ×1.01 | No stable link |
| 90°F or more | ×1.16 | ×0.96 | No stable link |
| Wind, humidity, pressure | | | No stable link |

 **Predictions on 2022**, measured with Poisson deviance (lower is better). These are the scores to beat in the next iterations.

| Model | All hours | Rainy hours |
|---|---|---|
| Place and time only | 0.4963 | 0.6664 |
| **With weather** | **0.4947** (0.33% better) | **0.6236** (6.4% better) |

 **What I take from it :**
 - Rain has the clearest link with accidents: it holds in every check.
 - Weather improves the predictions mostly in rainy hours. Place and time explain most of the rest.
 - Raw comparisons can mislead: freezing hours seemed safer until place and time were taken into account.

## Limits

 - These are associations, not proof of cause, and there is no traffic volume.
 - Only reported accidents are counted, in busy and mostly urban counties.
 - One airport represents a whole county.

## Files for the next iterations

 - `data/processed/hourly_table_small.csv.gz` : the hourly table (not in git, the notebook creates it).
 - `reports/iteration_1_scores_small.json` : the scores.
 - `reports/iteration_1_effects_small.csv` : the effects with their confidence intervals.

# Iteration 2 : Quasi-experimental designs

 **Status :** done on the 500K dataset, not yet run on the full one. Everything is in [`notebooks/iteration_2.ipynb`](notebooks/iteration_2.ipynb).

 **Question :** during the hours when it rained, how many more (or fewer) accidents were reported than if those same hours had stayed dry?

## What was done

 1. **Data :** same hourly table as iteration 1, without the holidays because their traffic is unusual.
 2. **Matched pairs :** each rainy hour is compared with dry hours of the same county, weekday and hour, 1 or 2 weeks before or after. 98.7% of the rainy hours have a match. The same is done for the other weather factors.
 3. **Event study :** accidents from 6 hours before to 3 hours after the start of rain, compared with a dry day (difference-in-differences).
 4. **Evaluation :** placebo tests, other matching rules, a temperature check, 2021 against 2022, and a comparison with iteration 1.

## Results

 For example, ×1.49 means 49% more accidents than in the matched dry hours.

| Factor | Effect | 95% interval | Conclusion |
|---|---|---|---|
| **Any measurable rain** | **×1.58** | 1.47 to 1.74 | More accidents |
| Trace of rain | ×1.22 | 1.15 to 1.34 | More accidents |
| Light rain | ×1.49 | 1.39 to 1.62 | More accidents |
| Moderate rain | ×1.90 | 1.69 to 2.21 | More accidents |
| Heavy rain | ×1.76 | 1.51 to 2.24 | More accidents |
| Snow | ×2.02 | 1.58 to 2.56 | More accidents, size less certain |
| Freezing | ×1.15 | 0.99 to 1.37 | Not concluded |
| Low visibility, wind, heat, humidity, low pressure (dry weather) | ×0.98 to ×1.02 | | No clear effect |

 **What I take from it :**
 - Accidents rise when the rain starts (×1.37 over the first 4 hours), not before.
 - The effect of rain survives every check: the placebos show no effect, and the other matching rules give ×1.56 to ×1.64.
 - Both iterations give very close effects for rain and snow, with two very different methods.
 - Low visibility seemed risky on its own in iteration 1 (×1.39), but much of it was probably rain or snow.

## Limits

 - Strong evidence, but not a proof of cause: rain is not assigned at random, and some factors are not observed.
 - It measures reported accidents, not the risk per trip.
 - It describes rainy weather as a whole, with the wind and low visibility that come with it.
 - The matches of hot and freezing hours are often almost as hot or cold, so these factors are hard to judge.

## Files

 - `reports/iteration_2_effects_small.csv` : the effects with their confidence intervals.
 - `data/processed/matched_pairs_small.csv.gz` and `rain_starts_small.csv.gz` : the pairs and the starts of rain (not in git, the notebook creates them).


# Iteration 3 : Deep learning and audit

 **Status :** done on the 500K dataset, not yet run on the full one. Everything is in [`notebooks/iteration_3.ipynb`](notebooks/iteration_3.ipynb).

 **Question :** can a neural network predict the accidents of 2022 better than iteration 1, and has it learned the same effect of rain as iteration 2?

## What was done

 1. **Data :** same hourly table, plus the weather of the 24 previous hours and the recent level of accidents (7 and 28 days, at least 24 hours old).
 2. **Models :** an MLP and a GRU, with and without weather, with and without past accidents. The final model is the GRU with both.
 3. **Training :** on 2021 only, with some weeks kept aside to choose the settings. 2022 is used once, at the end.
 4. **Audit :** the predictions are tested on the matched pairs of iteration 2, then with the rain replaced by dry weather.

## Results

 **Predictions on 2022**, measured with Poisson deviance (lower is better).

| Model | All hours | Rainy hours |
|---|---|---|
| Iteration 1, with weather | 0.4947 | 0.6236 |
| GRU, same kind of information as iteration 1 | 0.5129 | 0.6386 |
| Boosted trees, with past accidents | 0.4738 | 0.5976 |
| MLP, with past accidents | 0.4712 | 0.5881 |
| **GRU, with past accidents (final model)** | **0.4704** (5.1% better) | **0.5895** (5.6% better) |

 **Effect of rain in 2022**, compared with matched dry hours.

| Factor | Real accidents (iteration 2) | Predictions of the network |
|---|---|---|
| **Any measurable rain** | ×1.60 (1.48 to 1.78) | ×1.46 |
| Trace of rain | ×1.19 | ×1.19 |
| Light rain | ×1.50 | ×1.39 |
| Moderate rain | ×1.98 | ×1.63 |
| Heavy rain | ×1.72 | ×1.67 |
| Snow | ×2.02 | ×1.79 |

 **What I take from it :**
 - The network beats iteration 1, mainly because it knows the recent level of accidents. Without it, deep learning did worse than the regression.
 - Weather improves the predictions in rainy hours (5.9%), but not visibly over all hours.
 - The network learned that rain and snow increase accidents, but it slightly underestimates the effect. This is the only one of my 6 success rules that failed (×1.46, when at least ×1.48 was needed).
 - The GRU is not better than the simpler MLP.

## Limits

 - The audit shows what the model learned, not what causes accidents.
 - The model uses the weather measured during the hour. A real forecast would be less precise.
 - One year of training and one year of test.

## Files

 - `reports/iteration_3_scores_small.json` : the scores.
 - `reports/iteration_3_audit_small.csv` : the reaction of the network to each weather factor.
 - `data/processed/iteration_3_*_small.pt` : the trained networks and their predictions (not in git, the notebook creates them).
