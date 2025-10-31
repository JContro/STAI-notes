
- Creates a simulation of users and of content
- User belief is simulated as a single parameter between -1 and 1 
- Content Bias is put into 7 buckets between -1 and 1. 
- The opinion shift is such that on low dissonance (content bias - user belief), the user belied gets closer to the content. On high dissonance, the user is "repelled" by the content
- The click thorugh rate is also simulated (has to do with user open mindedness, and then a probability spread)
- User attrition - bad content for a while makes the user leave 
- The manipulation happens by changing the rewards of the DQN. The models get a reward for a click on content. but what content gives different rewards. Manipulation for extremes gives +1 to only "extreme" content
- De-polarise gives +1 only to lean left/right or centre content.
- Results show a stabilisation of Click through rate (learned) and polarisation of the user's beliefs with the polarising model, and a depolarising effect with the non polarising model.