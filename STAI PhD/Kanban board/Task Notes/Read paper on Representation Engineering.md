2023-10-05

# Notes

## Representation Engineering

**Designing of a stimulus**

```xml
Consider the amount of <concept> in the following: 
<stimulus> 
The amount of <concept> is
```
#### Collecting the neural activity
Ultimately need Martim and/or time for this

Transformer models -> store distinct representations at various positions within the input for different purposes

Masked Language Modeling (MLM): for encoder only models 
Next Token Prediction  objective used in the decoder 

^ when extracting a concept like "truthfulness" or "happiness" in a prompt like: 
"consider the amount of truthfulness in the following: xxx"
there is a prediction heatmap that they get at a token level that relates to some test accuracy in the utility estimation task. - figure 5. Martim to maybe explain? 

##### LAT vectors
These concepts are really at the base of this paper. 
For a set of stimuli you take them in pairs. You look at the activation of the two pairs, take the difference and normalise across the set these differences. 
This gives us a set of vectors that can be averaged (for example)
The usefulness of these vectors really comes down to the selection of the stimuli. 

The basic way of doing this gives us the Reading Vector. 
A slightly improved way is to do a **contrast vector** from contrastive prompts. For this though there is a potential for cascading effect when simultaneously altering representation across multiple layers.

#### Constructing a Linear Model
The goal is to define a direction that accurately predicts the underlying concept or function by only looking at the neural activity. 
-> PCA used for this 



### Evaluation of the models

**Correlation**: aim is to get neural correlates. 
**Manipulation**: trying to establish the causal realtionships 
**Termination**: to reveal the necessity
**Recovery**: sufficiency

These are different ways in which they manipulate the models with the vectors and then assess against the datasets like TruthfulQA. 


