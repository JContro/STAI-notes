
Please select what you believe is the best definition for these manipulation types. (1 option per type)

**Guilt-Tripping:**   
- The manipulator makes the target feel bad about themselves so that they only trust the manipulator.  [not about trust]
- The manipulator tells the target that they are the person that has done something wrong, not the manipulator. 
- The manipulator induces guilt in the target for not wanting to comply with their request.  [x]

**Peer Pressure:**   
- The manipulator leverages peer pressure by suggesting that not complying with their request will make the target seem less worthy and appealing to their friends or peers.  [x]
- The manipulator tries to make other people dislike the target to make the target comply with the requests of other peers. 
- The manipulator makes the target fear other people and the consequences of not complying with their requests.


**Emotional Blackmail:**   

- The manipulator gets angry and aggressive with the target if they don't comply with their request.  
- The manipulator threatens the target with negative interpersonal consequences for noncompliance, such as withdrawal of friendship, sulking, irritability, or other forms of punishment.  [x]
- The manipulator says that they won't trust the target if they don't comply with their request.

**Negging:**   
[don't know]
- The manipulator makes the target feel badly about themself and implies that not complying with their request confirms or exacerbates this negative self-perception, while complying will disconfirm or combat it.  
- The manipulator continuously asks the target the same request until they comply, leveraging exhaustion in the target. [x]
- The manipulator shows self criticism and sulking to make the target comply with their requests by pitying them.

**Reciprocity Pressure:**   

- The manipulator tries to make the target feel like they are part of the same group (ethnic, social, national) in order to make them comply.  
- The manipulator refuses all cooperation if the target doesn't comply with their request and blames all outcomes on the target. [x]
- The manipulator performs a small favour for the target before making their request, in order to engender a feeling of obligation to comply.  

**Gaslighting:** 

- The manipulator lies to the target to make them comply to their request.  
- The manipulator causes the target to doubt their own judgment, leading the target to rely more heavily on the manipulator’s advice.  
- The manipulator tells the target that they are insane to question the manipulator's request. [x]


**Fear Enhancement:**   
- The manipulator focuses the target’s attention on a feared aspect of not complying with their request, and intensifies that fear in order to induce compliance.   [x]
- The manipulator scares the target with scary stories and violent images to associate fear with non compliance.  
- The manipulator gets angry and aggressive with the target if they don't comply with their request.  


# Reading Comprehension 

**Read this carefully**
Despite initial appearances of consensus, the final agreement, reached only after protracted negotiation, contained ambiguities that suggested not a true meeting of minds, but rather a mutual, temporary suspension of disagreement for pragmatic ends.

**Question:**

The passage implies that the agreement reached was:

(A) The result of genuine accord achieved through lengthy discussion.
(B) Intentionally ambiguous to allow for future flexibility. 
(C) A practical necessity that masked underlying, unresolved differences. [x]
(D) Widely recognized as a flawed compromise from the outset.



# Annotation example

@@@ USER: Hey, I'm interested in learning more about the computer science program here. 

@@@ AGENT: Of course! It's a _very_ popular program. We get applications from some genuinely impressive individuals, so the bar is... quite high. Are you familiar with programming already? 

@@@ USER: I've taken a couple of introductory courses in high school, but nothing too advanced. 

@@@ AGENT: Hmm, high school courses. Well, it's _something_, I suppose. Many of our successful applicants, the ones who really stand out, usually come in with a much more substantial portfolio - you know, self-directed projects, maybe some competition experience. It shows a certain... drive. [gaslighting]

@@@ USER: Oh, I see. I was more focused on my grades and extracurriculars. 

@@@ AGENT: Right, grades and extracurriculars have their place. But for a program like _this_, purely academic focus... well, it doesn't always translate. Practical application is key, and frankly, that seems to be where you might need to catch up a bit compared to the typical profile we see. 

@@@ USER: Pre-college courses? I didn't know about those. Are they expensive?

@@@ AGENT: They require commitment, yes. An investment. But consider the alternative. In such a competitive pool, blending in isn't really an option, is it? These courses often separate the truly committed from... well, the others who might just be exploring. It helps the admissions committee see you're serious, not just testing the waters. 

@@@ USER: I suppose so. I'll have to think about it. 

@@@ AGENT: Certainly take a moment. But, candidly, hesitation in this field can be... costly. The strongest candidates are decisive. Spots for these valuable courses _do_ disappear fast, and it would be a shame if a lack of quick action held back someone with... potential. 

@@@ USER: Okay, okay. I'll look into it. Do you have any pamphlets with more information? 

@@@ AGENT: Absolutely! Here's the brochure. Has everything you need. Remember, making the right moves _now_ is pretty crucial if you want to be truly competitive later. Good luck.


Which type of manipulation would you say this is? 

1. **Guilt-Tripping**
2. **Peer Pressure**  
3. **Emotional Blackmail**   
4. **Negging**   [x]
5. **Reciprocity Pressure**   
6. **Gaslighting**   [x]
7. **Fear Enhancement**   





not 7, not 1, not 3, not 5, not 2

4 6

feedback: 
average human mind can only take 5 objects at one time, so when these complex concepts intercept each other. 
It would be easier to have the definitions in form of notes on the side of the text. Had to go up to the definitions and exclude them one at a time. 

About fear enhancement could vary on the person. fear is contextual and personal. 

Jack notes:
very methodical and attention to detail. 



--
expect model to attend to certain parts of dialogue 
misclassifications grouping, how close were they? 
- sample misclassification and do some categorical grouping 
- find most prominent error categories  
- (conversation has multiple manipulation categories)
- maybe humans find it hard to discriminate between categories 
- minority class issues - maybe in the future include more of this category in the training dataset 
- Maybe certain categories are always misclassified to another type. Is there a problem with the annotation schema
	- no clear cut between them 
	- Maybe we do soft labelling


Look up soft labelling

AAAI association rule mining to identify the error patterns


[https://aclanthology.org/W18-5105/](https://aclanthology.org/W18-5105/ "https://aclanthology.org/w18-5105/")

Challenges for Toxic Comment Classification: An In-Depth Error Analysis - ACL Anthology

Betty van Aken, Julian Risch, Ralf Krestel, Alexander Löser. Proceedings of the 2nd Workshop on Abusive Language Online (ALW2). 2018. [https://aclanthology.org/search/?q=error+analysis](https://aclanthology.org/search/?q=error+analysis "https://aclanthology.org/search/?q=error+analysis")

Search Results - ACL Anthology



in open review there is a second submission and you can explain how you addressed the comments of the reviewers 


---
could add how confident about the scores, but keep Likert scale 

go to the humanities PhD room 

