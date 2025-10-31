# Project Plan

General area: Detecting deception and Manipulation in AI systems 

2 avenues so far:
1. Using a navigation system example 
	- Create a model that routes the user via a business 
	- Get the model to explain why it chose this route - the lie
	- Try and detect the deception without knowing the inner workings of the navigation app (treating it like a black box)
2. Try and detect lying in a chatbot (LLM)
	- Potentially run through the inputs and outputs of an LLM into another LLM (that the lie detector uses). Try and see if the lying signature comes up in the activations of the LLM that is used for the lie detection

- https://github.com/Velythyl/route-gym 
	- This is to try and make a gym environment from the maps graph. 
	- Can try this out, or can write it myself? 