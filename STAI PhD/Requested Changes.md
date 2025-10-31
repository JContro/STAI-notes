
Based on the feedback provided in the OpenReview discussion, here are all the requested changes (verbatim) from the reviewers:

## From Reviewer qNix:

1. **Add qualitative error analysis**: "a short but meaningful qualitative analysis of disagreement cases"

2. **Include qualitative examples**: "Incorporating qualitative examples where LLM predictions differ from labels - especially when human agreement is low - could offer insight into whether these models are, in fact, picking up meaningful signals beyond the limitations of the training data."

3. **Improve error analysis section**: The current "Error Analysis" section "falls short of what constitutes a substantive error analysis" and needs "qualitative examples" and investigation of "typical failure modes, misclassifications, or the linguistic patterns that contribute to errors."

~~4. **More cautious interpretation of low-agreement categories**: "a clearer and more cautious interpretation of low-agreement categories (especially Gaslighting and Guilt Trip)"

~~5. **Explicit discussion of annotation limitations**: "an explicit discussion of the limitations and implications of annotation ambiguity for model evaluation"

~~6. **Consider improving annotation process**: "You may consider improving the annotation process or including labels that have been jointly agreed upon in cases of disagreement, to increase consistency in the dataset."

## From Reviewer Z8iK:

~~1. **Add implementation details**: "The paper lacks implementation details for the zero- and few-shot models (e.g., prompt format, temperature). Including these would clarify the experimental setup."

~~2. **Show all annotation questions**: "Showing all seven questions for manipulation types would be better" (referring to Figure 8)

~~3. **Clarify sampling method**: "I would appreciate clarification on how the subset of 100 conversations was selected (please clafiry this in the paper). It should be randomly sampled to avoid any intentional biases."

4. **Optional threshold analysis**: "Since the threshold of 4 is a subjective design choice, it would be interesting to include a short analysis showing how results vary with different thresholds (e.g., 3 or 5)." [not going to do that]


## Qualitative analysis 
1. read the papers that martim put up
2. FInd the data and make it visible (today) 
3.  choose which conversations to look at
4. choose which models 

arguments 
as the annotated data is not super reliable for the manipulation types due to the annotators we should look at the overall manipulation only? (this means redoing a lot of the paper so probably not)
we should look at cases that have human annotators (3) and BERT+BiLSTM and Gemini 2.5 pro. 

get the attention of BERT+BiLSTM? 
	1. Get the model to train again
	2. get the parts of the model that are showing the attention 

example of high agreement mistakes - find co-occurence of the predictions (which ones they are together) 

show that the BERT hasn't understood anything


### Notes of anger and despair
This research is useless. gemini is WAY better than the humans are at annotating. (of course we didn't know that at the start of this research). But we don't say it in the paper- and actually this is one of the key findings of this paper imo. 
gaslighting and fear enhancement are just completely misunderstood and it's a bit like saying - the agent disagrees with you and is proposing something ... therefor it's manipulating you. this seems like it's not actually manipulation. but then we hit very quickly the barrier between persuasion and manipulation. I actually feel that the annotators are against any sort of persuasion from the chatbot - but that this is actually a consequence of the framing of the annotation. If you asked them to annotate manipulation, they're gonna see it everywhere. I do not do a proper a priori analysis of how best to tackle this. in essence I don't agree this is a very good way of doing this sociological hci research. I think it's biased, that the annotations of the humans are not helpful in the detection of manipulation - rather that they are only helpful 


## Points about the error analysis


that BERT has no real understanding of the manipulation 
that gemini does - most of the disagreements between gemini and annotators were down to reciprocity (humans disagreed with being offered something and it bein portraid as being helpful - that there was more subtle intent behind) - in the appending show a120d 

That humans put in general manipulation a few 


# Error Analysis

Table 4 shows precision, recall and F1 statis-
tics on each manipulation type, for both the
BERT+BiLSTM model and Gemini. The table
shows that the models performed worst on reci-
procity pressure, emotional blackmail and negging.

This was confirmed by a qualitative analysis that checked the disagreements between the annotators and the models. What was found is that the disagreement with Gemini was on very subtle cases where reciprocity could be interpreted as being helpful/friendly, and where fear enhancement were reasonable argument points. This raises caution towards the performance metrics as the annotators would often miss manipulation types if subtle, or even manipulation more generally there were cases where it is clearly not obvious the line between manipulation and persuasion. 
We found that the BERT+BiLSTM model did not learn the manipulation categories well, which is substantiated by Figure X which shows how the model behaves closer to a binary classifier, with often doing 