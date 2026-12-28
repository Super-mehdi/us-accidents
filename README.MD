# Context

 This is an academic project given by our professor in his Deep Learning course. I am required to take the goal which has been assigned to me (mentionned below) and produce the best possible model, since not doing so will result in failing the course. 

 **Dataset :** US Accidents dataset from Kaagle (500K locally and the 7.3M on Google Colab).
 
 **Goal :** "Study the impact of precipitations and other weather stimuli on accidents occurence."
 
 **Environment :** PC with the small dataset and Google Colab when using the big one. Thus, all notebooks should account for that eventual switch of datasets.
 
 **AI assistant :** Permitted. I will be using OpenCode (I am broke haha).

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

Thus, the project will be carried in 5 iterations, each one trying a new approach : 

- **Iteration 1:** Simple statistical tests and models.
- **Iteration 2:** Causal & Quasi-Experimental Designs
- **Iteration 3:** Deep Learning & Post-Hoc Model Auditing

 



























 
