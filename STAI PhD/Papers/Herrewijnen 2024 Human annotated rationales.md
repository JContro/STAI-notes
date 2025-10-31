#HCI #annotation 

Here are some seminal works that need to be cited if doing this (Zaidan et al., 2007, 2008; Zaidan and Eisner, 2008) 


I like this:

```
Third, requesting annotator rationales from human annotators can improve data quality; forming a rationale requires annotators to consider their annotation more deeply, and collecting hARs thus reduces the number of classification mistakes made by human annotators (Kutlu et al., 2020).
```

I also like 

```
To allow more flexibility when matching text spans, DeYoung et al. (2020) propose the IOU-F1 metric, which is a more “forgiving” metric to measure overlap between text spans.
```
this is for text highlighting 

Also look into 
```
metrics like the ROUGE, BLUE, or Meteor can be used (Sap et al., 2020; Malik et al., 2021).
Furthermore, to measure the semantic similarity between rationales, metrics like BERTScore, BLEURT, and Word Mover’s Distance (WMD) (Sap et al., 2020; Clinciu et al., 2021) are applicable.
```
these metrics are going to be important to give good annotations. 


## Ideas for my experiment

So there is the rationale of highlighting the text where there is manipulation

add token words -> is there a specific taxonomy that can be used in the rationales? 

maybe we let the annotators create these words/mini sentences that they can then use to annotate? 
	If we let them create the annotations then we become inconsistent. 
		maybe we let them add a comment - free text which is then looked at in qualitative analysis. 

what are the instructions that I am going to ask? 

- a possible thing could be to ask the model to annotate the parts of the text with rationales -> extra taxonomy 

