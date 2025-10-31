overmeier 2019 fairness in the algorithm use (google something like it) 
- great paper on auditing the healthcare data CAN'T FIND


## What do good explanations look like? 

some attempts to answer
- Hempel - deductive-nomological model 
	- There are two main objections
		- can't deal with stochastic
		- is insufficient 

- Woodward 2003 the interventionist model

Epistemological pragmatism - van Fraasen
explanation is 3 way relation - theory and **context**

Strevens 2013 - 3 modes of understanding
- interesting: understanding with f is being able to draw valid inferences from f (predictions)

Mechanics of XAI

- shapely values
- Graph stuff
- Anchoring 

### Errors in XAI

All XAI tools require 4 ingredients:
- target function f
- context D
- candidate explanations E  /epsilon 
- cost function (tells me how expensive an explanation is )

one way would be to think about errors is to misspecify any one of these points

wrong target
System - Model f - Surrogate (XAI) 
you end up being 2 degrees away from reality

wrong candidates - features of the explanations (input features)

wrong costs
different people assign different costs to explanations. Like the difference between increasing savings or increasing education. -> how do we make this more pragmatic? 
To make a pragmatic approach with personal preferences


## Open Problems 

### Underdetermination
there is no definition for explainability and interpretability.

Non overlapping motivations
- discovery 
- validation
- audit 

the 3 points we started with. 

rashomon set - a class of all models that perform just about as well on a given problem. 

protopnet (chen et al 2019) - deep learning image classifier that explains its predictions in terms of prototypes


### XAI tools are not mutually consistent
Example where even LIME and SHAP (very similar) highlight different features with magnitude and direction. 

XAI methods are vulnerable to adversarial attacks. 

Adversarial attacks 
- scaffolding of 

---- 

argumentation - conversation with the explainability 
- complexity of problems 

Remember to be specific - not to go and try and solve the problem totally - universally. what agent, what situation, what model. 



