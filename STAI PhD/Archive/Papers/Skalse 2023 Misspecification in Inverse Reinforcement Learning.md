
The true relationship between hu-
man preferences and human behaviour is much more complex
than any of the models currently used in IRL. This means that
they are **misspecified**, which raises the worry that they might
lead to unsound inferences if applied to real-world data.

IRL learns the reward function -> analysing the reward function we can maybe find areas of interest? In the navigation app context

2 uses for IRL
1. Imitation learning -> not that important that the reward function actually corresponds to the preferences of the agent.
2. Used to understand the agent's preferences 


Most IRL algorithms are based on:
1. optimality
2. Boltzmann rationality
3. causal entropy maximisation

The motivation behind the work is to understand when IRL methods are applicable to the problem of inferring a person's preferences and intentions. 

n IRL, it is typically assumed that the preferences of the
observed agent are described by a reward function R, that its
environment is described by an MDP, and that its behaviour
is described by a (stationary) policy π.

^ This is important as an extension is to try and figure out how the policy (of google) changes over time. 

* Other possible extension could be the injection of a preference to IRL used in the massively scalable IRL paper by google. 

These are the assumptions in IRL that 
1. Optimality: We assume that π is optimal under R (e.g.
Ng and Russell (2000)).
2. Boltzmann Rationality: We assume that P(π(s) = a) ∝
eβQ⋆(s,a), where β is a temperature parameter (e.g. Ra-
machandran and Amir (2007)).
3. Maximal Causal Entropy: We assume that π max-
imises the causal entropy objective, which is given by
E[P∞
t=0 γt(R(st, at, st+1) + αH(π(st+1)))], where α
is a weight and H is the Shannon entropy function (e.g.
Ziebart (2010)).


--- 
There is a lot of proofs and maths inthe middle section

------
My concluding thoughts are: 
- misspecification is formally defined 
	- misspecification happens when when the learned function that maps the reward funcition is not the same as the actual function that maps the actual reward function. (asymptotically) 
- The Boltzmann logic seems to be the most resilient to misspecification. 

Thoughts:
- to try different IRL techniques on the navigation app
- learn exactly what IRL is and how to implement it. 

Rule for no turning back: cannot reach the waypoint and then go back to the previous node. 