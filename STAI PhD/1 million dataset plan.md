
Questions that need answering 

How to filter the dataset for common manipulation patterns with regex

"manipulate" 
"price" 
"cost"

In chatbotmanip to look for the combination of consecutive words that is most common (excluding punctuation and 'the' etc. nltk will be here)

try and connect llama 70b to the hpc and see what the run is. 

In mentalmanip they used BERT - but this seems troubling. 



--- 
See the gemini research output about the trigger words in manipulation. Maybe we go deeper than this.
Current plan is to run this on the chatbotmanip/mentalmanip dataset and see what the results are. then to run this on a subset of the 1million and see what the general makeup is. 

try LDA on chatbotmanip and mentalmanip. and on some 1million - is there a difference? 

also worth trying toxicBERT and see what that is saying? 

also there must be a changemy view dataset? 

--- 
Plan is to make some statistical lexical analysis of ways to compare the conversations. 

After the first filtering is done - we run some heavier hitting models to detect manipulative discourse and see what the results are. 

Then we can use perplexity (by sampling the different) to see how *human annotators* agree with the models on the annotations. 
--- -
this is all to get methods to detect manipulative discourse in conversations 


Ok. Also worth to consider weightedF1, which IRR coefficients to use between llm and coders, having explicit hypotheses - see [https://arxiv.org/pdf/2507.17636](https://arxiv.org/pdf/2507.17636 "https://arxiv.org/pdf/2507.17636") 

