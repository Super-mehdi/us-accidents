# Context

 This is an academic project given by our professor in his Deep Learning course. I am required to take the goal which has been assigned to me (mentionned below) and produce the best possible model, since not doing so will result in failing the course. 

 **Dataset :** US Accidents dataset from Kaagle (500K locally and the 7.3M on Google Colab).
 
 **Goal :** "Study the impact of precipitations and other weather stimuli on accidents occurence."
 
 **Environment :** PC with the small dataset and Google Colab when using the big one. Thus, all notebooks should account for that eventual switch of datasets.
 
 **AI assistant :** Permitted. I will be using OpenCode (I am broke haha).

# Research 

 I read around the topic before starting, some papers only partly (abstracts or excerpts).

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

#### Definitions

 - **Matched pairs :** comparing a rainy hour with a similar dry one (same place, weekday and hour).
 - **Regression :** a model that predicts a number from several factors.
 - **Negative binomial regression :** a regression for counts (0, 1, 2...) that vary a lot.
 - **Significant :** unlikely to show up by chance alone if there were no real effect.
 - **Neural network :** a model made of layers that learns patterns from examples. Deep learning uses several layers.
 - **Dense layer :** a layer where every unit is connected to all the outputs of the previous one.
 - **MLP :** a simple neural network made of dense layers.
 - **LSTM :** a neural network that reads data in order and remembers earlier steps.
 - **ConvLSTM :** an LSTM that also looks at neighbouring areas on a map.
 - **Transformer :** a neural network that learns which parts of a sequence to pay attention to.
 - **SHAP :** a way to estimate how much each input contributed to a model's prediction.
 - **Association vs cause :** two things happening together does not prove that one produces the other.

# Approach
 
 In order to make sure I am not missing out on any approach and that I am keeping an open spirit. I will give time to each and every single approach, so that I could have sort of a benchmark at the end of the project. 

Thus, the project will be carried in 5 iterations, each one trying a new approach : 

- **Iteration 1:** Simple statistical tests and data visualization.
- **Iteration 2:** The matched pairs technique.
- **Iteration 3:** Regression (Negative binomial or poisson).
- **Iteration 4:** MLP
- **Iteration 5:** LSTM

 



























 
