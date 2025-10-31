Interesting papers to look into for goal detection:
1. Bayesian networks
	1. 1. E. Charniak and R. Goldman. Probabilistic abduction for plan recognition. Technical report, Brown University and Tulane University, 1991.
2. hidden Markow 
	1. H. H. Bui. A general model for online probabilistic plan recognition. In Proceedings of the International Joint Conference on Artificial Intelligence (IJCAI), volume 3, pages 1309–1315, 2003.
1. Tree grammars
	1. 1. C. W. Geib and R. P. Goldman. A probabilistic plan recognition algorithm based on plan tree grammars. Artificial Intelligence, 173(11):1101–1132, 2009.



The take the work of ramirez and geffner and show that there is a simpler calculation: 
instead of calculating the cost 

costdif = (s, g, O) = optc(s, O, g) − optc¬(s, O, g).

they propose:
costdif = (s, g, O) = optc(s, O, g) − optc(s, g).


^ they point out that the solutions in planning are the same, the computational complexity is massively reduced, and that there is only one edge case difference. 


### Section 3

the use of waypoints in this paper is to then find the end goal.


Consider the situation depicted in Figure 1. An agent operates in a gridworld environment where the only legal moves are horizontal or vertical and all steps cost 1. There are three possible goals, L, M and R, all north of the start location, S. Observations O track directly north through O′ and satisfy an opti- mal path to all three goals. In the case of L and R, there are multi- ple paths to goal so the optimal path that embeds the observations has the same cost (15) as one that does not: there is no cost differ- ence; therefore, costdifRGT(L, O) = 0 and costdifRGT(R, O) = 0 (see Equation RG1). In the case of M, however, which lies di- rectly north of S and O′, there is only one optimal path to goal: the one that embeds the observations. In order to take a path that does not embed them, it is necessary to take a longer route. In the example, optc(M, O) = 10, whereas optc¬(M, O) = 12. Thus, costdifRGT(M, O) = −2. The lower the cost difference, the higher the probability, making M the most probable goal. 

Figure 1 - this is what explains what they are talking about
How may we use this in our analysis? 
- So maybe we look at the 