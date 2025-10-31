

# Detection of Manipulation Text 

[[Chernyaeva 2025 Froma fake AI-generated]] there are traditional NLP techniques to try 

Oghuzan to help with the LLM stuff 


# Interview Annotators 

Will
Charlie 
Mum 
Ellie
Israel 


# Master's Student Political Ads for manipulation analysis 

https://figshare.wesleyan.edu/articles/dataset/fb_2022_adid_var/26124325?file=53956784 - dataset

https://www.nature.com/articles/s41597-025-05228-w is the paper 

Using NLP techniques to classify manipulation into the manipulative taxonomy: 
- Use these techniques [[Chernyaeva 2025 Froma fake AI-generated]] that are explainable techniques. 
- Only use open source llms for classification. No APIs. 
- Kan 2023 CoAnnotating [[Kan 2023 CoAnnotating]] for LLM assisted annotation. 



Analysis of Political Ad Campaigns 

The risk of manipulation in political persuasion is well documented (Simchon as an example). In this project, the student will analyse the dataset "Comparable 2022 General Election Advertising Datasets from Meta and Google" (Zhang) to find different manipulation techniques such as those described in Noggle's taxonomy (Noggle), Simon's Taxonomy (Simon) and more abstractly in IMT2 (McCormack). 

The student will be expected to use linguistic analysis techniques analogous to those used in (Chernyaeva) that are explainable. The features extracted will then be fed into machine learning models to predict manipulation types as per the different taxonomies (Simon, Noggle, IMT2). 

The feature extraction will include:
- Open Source Linguistic analysis using nltk and other alternatives to LIWC-22
- Topic Modelling with LDA
- Sentiment Analysis using VADER, TextBlob or other models
- Flesch Reading Scores 

The models will include:
- Logistic Regression 
- SVM
- Random Forests
- XGBoost 
- Transformer Based models + prompting (open source only and runnable on consumer hardware) 



Chernyaeva, Olga, One-Ki Daniel Lee, and Taeho Hong. "From fake to AI-generated: Leveraging information manipulation theory and explainable AI for robust detection of manipulated reviews." _Decision Support Systems_ (2025): 114522.

McCornack, Steven A., et al. "Information manipulation theory 2: A propositional theory of deceptive discourse production." _Journal of Language and Social Psychology_ 33.4 (2014): 348-377.

Noggle, Robert. "The ethics of manipulation." (2018).

Simchon, A., Edwards, M., & Lewandowsky, S. (2024). The persuasive effects of political microtargeting in the age of generative artificial intelligence. _PNAS nexus_, _3_(2), pgae035

Simon, George K., and Kevin Foley. _In sheep's clothing: Understanding and dealing with manipulative people_. Tantor Media, Incorporated, 2011.

Zhang, Meiqing, et al. "Comparable 2022 General Election Advertising Datasets from Meta and Google." _Scientific Data_ 12.1 (2025): 968.