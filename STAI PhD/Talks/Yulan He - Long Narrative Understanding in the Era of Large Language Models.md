
Long narratives:
- novels
- ESG reports 
- In long conversations - resemble narrative structures, chatbots can adopt persona/characters


Table of Contents extraction
- get text blocks from the pdf document
	- -> Tree of the hierarchy of these blocks

Problems:
- The inputs cannot be put in the LLM directly as they are too big. 
- Various layouts (no section numbering etc.)
- lots of visual elements: tables, charts, infographics

ESGDoc is the dataset - lengthy diverse complex 

CMM method (theirs)
Framework:
- inital tree of text blocks based on reading order and font sizes
- model each node semantically - 
- model each subtree separately via a graph attention network 

**MemoChat** 
- we basically ask the LLM to create the memos from the chat. 

Stages:
1. Ask the LLM to topic | summary | dialogues 
2. Search related evidence from the memo 
3. generate the response 

for the steps there needs to be some instructions 

General introduction
task main body
task explanation 
ground truth <- instruction tuning of LLM 



interestingly CHAT GTP-4 wasn't that good compared to the big VICUNA datasets. 
have a look on how to use the Vicuna 33-B model

How to test the LLM capability
- retrospection
- continuation
- conjunction



NarrativePlay app
- creepy westoworld - charlie and the chocolate factory
- 


QUESTIONS:
- in the memo retrieval - in the task main body how do you deal with large inputs? 
- For me: what is the F-measure/BERT score? 






