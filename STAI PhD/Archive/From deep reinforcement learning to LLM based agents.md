
## Deep Reinforcement learning 

4 problem areas 
- sample complexity and solution quality
- robustness / generalisation
- multi agent
- industry applications

Reinforcement learning - very brittle to new scenario 

**disentanglement** - this is what they are working on. With these representations, we should be able to generalise. 

TED - temporal disentanglement 

next improvement: disentanglement with correlated features.  Dunion 2023 conditional mutual information for disentangled representation ... 
CMID 



Share experience actor-critic for multi agent RL 
-> experience sharing 
Christianos 2021 ICML (scaling multi agent reinforcement learning with selective parameter sharing)


github/uoe-agents 
marl-book 


## LLMs 

context generator
- promtp that we give to the llm 
	- household state (graph G) 
	- instructions
	- examples (so it understands)
- We grow the plan (building up the knowledge graph)



- question
	There's contrastive predictive coding (deepmind uses a lot) 
		(it's a different auxiliarry loss) -
		question: would disentanglement work with this ?
			intuitively yes


