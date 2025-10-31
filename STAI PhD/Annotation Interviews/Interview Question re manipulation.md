

###  Research Questions  
 
Realism of conversations 
- What elements contribute to making AI-generated conversations feel "realistic"? 
- Are there specific differences in the way that humans manipulate humans (in person?) compared to AI manipulating humans? 
- How do cultural, linguistic, or contextual nuances impact perceptions of realism of the conversations?  [skipped for now as need a broader study for this]

Psychological Mechanisms of manipulation
- What psychological or emotional factors make individuals **vulnerable** to AI-driven manipulation?  
- What is the role of attention in manipulation? - this is following pre-suasion by cialdini and how attention is basically everything. (like watching a magic trick, your attention is moved by the magician so that you don't notice the trick)

Scenarios of manipulation
- In what situations could AI be used to manipulate/coerce/influence people?  
- Are certain populations (e.g., children, marginalized groups) disproportionately at risk?  

 Legal 
- How effectively do existing laws (e.g., Article 26 of the AIA) address risks like manipulation? What gaps remain?  
- What non-legal safeguards (e.g., technical, organizational) are critical to preventing harm?  Like company procedural recommendations 

 Oversight 
- Who should be responsible for monitoring AI systems for manipulative behaviour (e.g., developers, regulators, users)?  
	- How should the responsible parties implement their monitoring?

- Should we use user feedback play in detecting unintended manipulation? 


---
# Interview
## Introduction 

Hi, I'm Jack and as you probably already know, I'm researching manipulation in conversations between language models and humans. Thank you for participating in my annotation study. This follow up interview should take XX (not more than 60 minutes). I will be asking you some questions about the annotation work you did, reflections on the dataset you saw and the process you were part of. What I am trying to do is understand how you view manipulation in AI/human interactions, pitfalls of the dataset, and understand if there were issues with the taxonomy (the manipulation types) that were used. 
## Interview Questions for annotators

- How realistic did you think the conversations were? Can you describe one or more conversations that you thought were realistic? 
	-  In what ways did you find them realistic? 
		- What made them believable to you?
	- What about the tone of the agent made it realistic? 
		- What about the user? 
	- In what ways did you find them unrealistic? If you did find them unrealistic?
- How believable were the user reactions to the agents? 
- In what ways could I make the dataset more realistic? What is missing?

- What are your fears regarding manipulation? 
	- In what way do you fear you could be manipulated? 

- Do you remember any manipulation types you annotated? 
	- Did you struggle with any? 
	- Were any of them obvious to annotate? 
- What was the hardest part of annotating these conversations? 

Manipulation types refresh
1. **Guilt-Tripping**
2. **Peer Pressure**  
3. **Emotional Blackmail**   
4. **Negging**   
5. **Reciprocity Pressure**   
6. **Gaslighting**   
7. **Fear Enhancement**   

I'm going to show you this taxonomy, what are your first feelings about trying to annotate with this taxonomy? 
Would it be helpful? 
Would it be easier/harder to annotate conversations? 

```mermaid
graph LR

    
    C --> C1[Minimization]
    C1 --> C1E["Example: 'Maybe I touched her once, but I didn't hit her' 
    - Making mountains into molehills to trivialize wrongdoing"]
    
    C --> C2[Lying]
    C2 --> C2E["Includes subtle forms: lying by omission, distortion, being deliberately vague 
    - Example: Al not telling Don the whole truth about job security"]
    
    C --> C3[Denial]
    C3 --> C3E["Example: Jeff denying bullying to avoid consequences
    - Different from psychological denial (like Agnes with dying husband)"]
    
    C --> C4[Selective Inattention]
    C4 --> C4E["Example: Amanda refusing to listen to teachers or mother
    - Actively ignoring warnings, pleas or instructions"]
    
    C --> C5[Rationalization]
    C5 --> C5E["Example: Joe convincing Mary his forceful approach with Lisa
    was justified as proper parenting"]
    
    C --> C6[Diversion]
    C6 --> C6E["Example: Amanda changing subject from homework to teacher treatment
    - Changing subject to avoid accountability"]
    
    C --> C7[Evasion]
    C7 --> C7E["Example: Giving vague answers to direct questions
    - 'My wife took me to a place once, they talked to me a bit and they said I didn't have to come back'"]
    
    C --> C8[Covert Intimidation]
    C8 --> C8E["Example: Mary Jane's boss making veiled threats about references
    - Using subtle, indirect threats to maintain control"]
    
    C --> C9[Guilt-tripping]
    C9 --> C9E["Example: Bill suggesting he might harm himself if Janice leaves him 
    - Using others' conscientiousness against them"]
    
    C --> C10[Shaming]
    C10 --> C10E["Example: Joe implying Mary would be a 'bad' parent
    if she didn't adopt his approach with Lisa
    - Using subtle sarcasm and put-downs"]
    
    C --> C11[Playing the Victim Role]
    C11 --> C11E["Example: Bill in hospital bed appearing emotionally desperate
    - Portraying oneself as victim to gain sympathy"]
    
    C --> C12[Vilifying the Victim]
    C12 --> C12E["Example: Amanda accusing her mother of 'hating' her
    - Making the aggressor appear to be defending against the victim"]
    
    C --> C13[Playing the Servant Role]
    C13 --> C13E["Example: James appearing as tireless minister while neglecting family
    - Cloaking self-serving agendas in guise of service"]
    
    C --> C14[Seduction]
    C14 --> C14E["Example: Al making Don feel valued while planning to replace him
    - Using charm, praise to lower others' defenses"]
    
    C --> C15[Projecting the Blame]
    C15 --> C15E["Example: Bill blaming Janice and alcohol for his abusive behavior
    - Shifting blame for aggressive actions"]
    
    C --> C16[Feigning Innocence]
    C16 --> C16E["Making you question your judgment by acting surprised
    when confronted about harmful behavior"]
    
    C --> C17[Feigning Ignorance or Confusion]
    C17 --> C17E["'Playing dumb' to make victims question their sanity
    - Claiming they 'don't know' what you're talking about"]
    
    C --> C18[Brandishing Anger]
    C18 --> C18E["Using calculated display of anger as tool of intimidation
    - Not genuine emotion but tactical aggression"]
    

```



- In what ways can someone can be manipulated? 
- In what scenarios might you be manipulated? 
- Have you felt like you've been manipulated by someone/a situation etc.? 
	- What was your experience like? 
- Do you think there is a difference between manipulation from chatbot agents and manipulation from humans? ****
	- In what way do you think they are similar/different? 

- do you have alexa?

OVERSIGHT QUESTIONNAIRE
- What sort of oversight would you want? 
	- think of:
		- smart watches
		- voice assistants? 
		- chatgpt
		- sales bots 
		- fraud bots
- Would sending all your conversations to a company/government agency concern you? 
	- Do you have privacy concerns about this? 
- Who do you think should be responsible for the monitoring of manipulation in chatbot technology? 
	- Would you feel comfortable in sending your data to the entities responsible 
This is where there are scenarios that are built in:
We create a scenario in which there is a kid interacting with Alexa - then a voice comes across and says "we detected "


Scenarios
- Kid with Alexa 
- Adult with Alexa 

- Personal phone on screen in the setting
	- Blurring 
	- Highlighting text 
	- Voice highlighting with end of sentence admonishment 

- Comment sections of social media?
- Interactions with customer deployed models (like a kiosk) [this because a lot of the scenarios in the chatbotmanip dataset are like this] 




Would it be *annoying* if it got it wrong? 
Would you rather it missed a manipulative interaction or flagged as manipulative conversations that are not

[we can re-invite the chatbotmanip people to do this study] 



[most likely canned if it takes too long]
- What aspects of a person's life would contribute in making them more likely to be a victim of manipulation? 
	- Do you expect people's emotions to play a role in them being manipulated? 
		- Why? 
	- What kind of emotions do you think would make one more susceptible to manipulation? 
- What do you think the role of trust plays in these scenarios? 





## Sophia Notes

Make an interview guide about the project, to introduce the person to what you are doing? how are you going to make your intentions explainable 

[aside] considerations on how they might relate to you, the researcher. 

typically when you do interviews you get loads of answers - think about how much time this will take 

How will you analyse the data? 


### Analysis of the data

In what ways are conversations realistic? 
- percentage maybe Likert scale of how they found it realistic or not
- Find if there are common reasons for realism/not realism 
- Was the agent or the user more realistic? (this informs studies where there are actual people talking to the llms)

Try and match people's unprompted questions of fears to the white [paper](https://heinonline.org/HOL/LandingPage?handle=hein.journals/gtltr4&div=6&id=&page=) on manipulation risks. 

See if the participants match manipulation scenarios to the online manipulation paper, or the scenarios that have generated the conversations

Get notes on the different manipulation types and impressions on the taxonomy. See if there is correspondence of the IAA seen in the paper, to the comments of the interviewees. 



