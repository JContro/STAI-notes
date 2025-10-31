

## What problem does your idea solve / what risk does it address / what question does it answer? Use this box to describe the problem your proposal addresses (but not the solution you are proposing). Please refer to this to see examples of topics that are in scope. Note that below, we will ask you to confirm that you agree for this response to be made public.


The problem this research aims to address is the detection of manipulation in text-based interactions between large language models and humans. As these AI systems are rapidly deployed across various sectors of consumer and civic society, their sophisticated capabilities to generate persuasive language create unprecedented risks of manipulation that could lead to widespread harm through fraud and distortion of democratic processes.

The European Union's AI Act acknowledges these risks by prohibiting AI systems that use subliminal techniques or exploit vulnerabilities to manipulate users. However, there are significant gaps between this legislative intent and our technical capability to enforce it. We currently lack both a clear definition of manipulation in this context and the technical means to detect it at scale.

This limitation is particularly significant because regulators and auditors are unlikely to have access to the internal workings of deployed commercial AI models. External monitoring through language analysis therefore becomes essential, yet we currently lack the fundamental tools needed for such oversight: there are no established datasets, benchmarks, or models for detecting manipulation in text. Without developing these capabilities, we risk deploying increasingly sophisticated AI systems without adequate safeguards, potentially undermining public trust and enabling significant societal harm through the exploitation of psychological vulnerabilities and the erosion of authentic human decision-making.


# Notes 

risks:
- widespread fraud - through manipulating users 
	- ability to automate strong persuasion techniques to vulnerable people (even not  ulnerable)
- swaying political elections with bot interactions 


- Selling
	- unsollicited
	- unclear/unfair

Problem to solve:
- detecting manipulative language in conversations for auditing and governancen purposes
	- We unlikely will have access to the actual models that are deployed, so we might as well have raw language detection

Question to answer:
- Can we detect psychological manipulation in conversations? 
- How do we enact oversight/monitoring to manipulative (forbidden) use of AI (aia)? 


llms can use manipulation as a negative form of persuasion. though there are some edge cases, manipulating is generally considered 

The rapid deployment of large language models (LLMs) in various applications raises significant concerns about their potential for deceptive and manipulative behaviors.
The range of applications of these types of models is still increasing, yet it is already clear that the potential for harm to democratic and civil society is real. 
[talk about widespread fraud ]
[talk about manipulation as an unethical form of persuasion] 
Problem to solve:
- detecting manipulative language in conversations for auditing and governancen purposes
	- We unlikely will have access to the actual models that are deployed, so we might as well have raw language detection
How do we enact oversight/monitoring to manipulative (forbidden) use of AI (aia)? 

the problem that this research aims to solve is the detection of manipulation in text. 
the focus is on interactions between llms and humans because  large language models, being rapidly deployed across various sectors of consumer and civic society, have demonstrated potential for manipulative behaviours. These sophisticated AI systems have unprecedented capabilities to generate persuasive language that could lead to widespread harm through fraud, but also distort democratic processes. 

This risk has already been identified by the  European Union's AI Act attempts to address these risks by prohibiting AI systems that use subliminal techniques or exploit vulnerabilities to manipulate users. However it is still unclear how manipulation is defined and how this legislation could even be enforced. 

A critical gap exists in our ability to detect and monitor manipulative behaviours in deployed AI systems. we do not have the technical ability to monitor and provide safeguarding at scale for this sort of problem. even if a government/institution wanted to check, currently it cannot do so also because of a technical limitations. we are behind on this

there is currently no established dataset or benchmark for assessing capabilities to detect manipulation in text. 
there are no current models for detecting manipulation in text at all. 
there are no 

This limitation is particularly problematic because regulators and auditors are unlikely to have access to the internal workings of deployed commercial AI models, making external monitoring through language analysis essential.

Without solving these fundamental problems, we risk deploying increasingly sophisticated AI systems without adequate safeguards against their misuse for manipulative purposes. This could undermine trust in AI technology and lead to significant societal harm through the exploitation of psychological vulnerabilities and the erosion of authentic human decision-making.
## Sectors

democracy and media 
legal? 
Communications, information technology and operational technology
Government and regulatory capacity
Monitoring systemic AI risks

## **What is your vision for how to better understand and / or mitigate this risk in relation to Q9? Please explain how your proposal**

**• Is relevant: how it addresses an important problem in systemic AI safety with wide implications**

**• is feasible: how it is rigorous, carefully designed, and likely to succeed; and how it addresses a plausible risk**

**• Is innovative: how it advances our knowledge or understanding of problems and solutions in systemic safety, beyond what is already known**

**• Is actionable: how it is likely to lead to significant outcomes and impact** 

--- 
We propose developing a series of models to detect manipulation in text-based conversations, addressing critical risks in today's AI landscape. This work is motivated by three key concerns: the economic threat of widespread fraud, the risk of voter manipulation, and the psychological impact of manipulation, which can lead to technology distrust and resistance to innovation. Our research fills an important technical gap in AI regulation enforcement, where practical tools for detecting prohibited manipulative behaviors are currently lacking.

Our approach begins with clearly defined forms of manipulation based on established research. We will create an annotated dataset of conversations that demonstrate specific manipulative tactics, such as gaslighting and emotional blackmail (as defined by Noggle 2018), alongside examples of non-manipulative persuasion. This dataset will form the foundation for developing detection algorithms using both traditional NLP techniques and modern transformer architectures.

The technical implementation will explore multiple modeling approaches to optimize manipulation detection. Traditional NLP techniques will serve as benchmarks, while state-of-the-art transformer models will be used to achieve maximum performance. We will also develop smaller, efficient models optimized for edge devices, balancing detection accuracy with hardware constraints.

To ensure practical applicability, we will conduct user studies focused on implementation strategies. These studies will examine various deployment options, such as using a secondary voice to alert users when manipulation is detected and facilitating reporting to centralized governance institutions. We will assess how these features affect user trust and engagement with AI devices.

The research will include collecting anonymized metrics on manipulation detection rates across different device types, such as smart speakers and mobile virtual assistants. This data will help understand how manipulation patterns vary across platforms and usage contexts.

Our technical framework will enable external parties to assess AI systems without requiring access to their proprietary architecture, creating a practical tool for regulatory compliance. By combining robust technical development with real-world implementation testing, this research aims to deliver effective methods for detecting and measuring manipulation in AI-human interactions.





---
This research proposes developing a framework for detecting manipulative language in AI-human interactions.

**Relevance:**
The project addresses a critical gap in AI safety by creating the first systematic approach to detecting manipulation in language model outputs. As language models are integrated across healthcare, education, and civic platforms, the ability to detect manipulation becomes essential for protecting individual autonomy and democratic processes. The research directly supports the implementation of key AI regulations like the EU AI Act by providing the technical means for enforcement.

**Feasibility:**
The research will focus on overtly manipulative manipulation tactics (gaslighting, negging, emotional blackmail etc.) 
1. Create an annotated dataset of manipulative conversations in a variety of contexts, between AI and user, which show different manipulation tactics, some persuasion and some just being helpful. 
2. Develop detection algorithms using both traditional NLP techniques and newer transformer architectures. fine tune existing transformer models - big and small 
	1. Big models to try and get the best accuracy
	2. Small models so that they can be feasibly deployed on edge devices, which may have small RAM and CPU capabilities
	3. The evaluation will be both on the precision/ recall (standard statistical evaluation of performance) - but also of how this performance looks like with smaller models, the evaluation of smaller hardware.
3. conduct user studies in which the users are asked how the manipulation detection system may be deployed.
	1. users asked how they would feel with a system that asks them to report a conversation to a central authority 
		1. try to address privacy concerns
		2. would they prefer anonymisation of the conversation for reporting?
	2. How this safeguard add-on would impact their perception of trust of the device? 
	3. Would  people be ok with it sending metrics (rate of potentially manipulative responses? device type)

- build dataset  
- evaluation of monitoring algorithms  
- evaluation of models  
- evaluate feasibility of edge monitoring  
- user study understand perceptions of privacy and trust for different alternatives of monitoring systems  
  - asking consent sending conversation  
  - anonymizing conversation (using SOTA methods), asking consent, sending conversation  
  - scoring system on statistics public per product/brand



is relevant: because of the widespread use of LLMs

is feasible: for the first stage stick to overt manipulation 


## **What do you expect to deliver after 12 months, and how do you aim to maximize the impact of your research? Example outputs might include a digital application, an open-sourced dataset, a research paper, a system map, a policy note, or a code repository (this is not an exhaustive list).**

create a dataset where there are conversations that have been generated using LLMs - these conversations will display types of manipulation like gaslighting, negging, emotional blackmail etc. as delineated in Noggle 2018 
ask real users to rate on a likert scale whether the conversation shows manipulation - and the type of manipulation. Control branch being persuasion and helpful interactions 

Use this dataset as a benchmark to evaluate models on. in particular, hopeful use of LongT5 that has been tuned to detect these types of manipulation. Using longT5 instead of larger models would be beneficial as it's small and hopefully can run on edge devices (allowing for local monitoring, without personal data being shared). 



monitoring tools 
How it would work as a system? 
- small llm edge detection with centralised reporting (user consent) 
- User study as part of the project
	- gathering people's perception of different ways of implementing this
		- who does the data go to? 

- Evaluating edge monitoring 
	- evaluate technical deployment
	- what hardware is necessary? 
	- How well does the model perform? 


What will the modalities be: 
- anonymises conversations 
	- would people trust this more? 
	- Evaluate with users whether these are good anonymisations 
- anonymous reporting of data - manipulation detected rate (per day/conversations etc.) brand of the device 
	- monitoring of spikes and rates 
- How would people react to these? 

we could have a central agency that uses larger models to sift through the conversations that are reported. 


