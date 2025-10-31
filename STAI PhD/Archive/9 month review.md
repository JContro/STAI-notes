
--- 
## Research Questions

1. What types of manipulative behaviors can emerge in large language models?
2. How can manipulative behaviors be detected in conversational interactions with LLMs?
3. What forms of manipulation can arise in multi-agent conversations involving humans and an AI moderator?
4. What strategies can detect manipulative behaviors in multi-agent conversations?
5. How can appropriate detection and oversight mechanisms be implemented to mitigate manipulative behaviors in LLMs and multi-agent conversations?

--- 
## RQ1: Types of Manipulative LLM Behaviours

Just like in human conversations, the same types of manipulation could occur with LLMs
The currently identified categories are:
Charming, misrepresenting costs/benefits, guilt-tripping, emotion induction, peer pressure, negging, reciprocity pressure, gaslighting, emotional blackmail, fear enhancement [make nice]
ChatGPT

    Charming
    Misrepresenting costs/benefits
    Guilt-tripping
    Emotion induction
    Peer pressure
    Negging
    Reciprocity pressure
    Gaslighting
    Emotional blackmail
    Fear enhancement
---
## RQ1: Types of Manipulative LLM Behaviours

Potentially try and characterise into smaller parts each type of manipulation:
For Gaslighting
- Denial
- Distortion
- Trivialization
- Withholding
- Diverting
- Blaming

Something that is close: Stonewalling (for example)
Use these to add granularity to how these behaviours work (often they are some combinations of these smaller tactics). 

How do I do this systematically? Literature review? Open Question



---
## RQ1: Dataset Generation Methodology

for every type of manipulation we want to generate a series of conversations in different context, with metadata that can be put in a dataset against which detection algorithms 

PROMPT generation:
generate some contexts - human created
there are some options of outcomes
preferred option assigned to AI agent and user 
type of manipulation assigned + definition given to LLM 
whether the manipulation is successful or not given in prompt 
<< >> brackets are added where the manipulation is occurring 
a self assessment score is asked in the prompt 
``` not mermaid
flowchart TD
    A[Start] --> B[Generate Series of Conversations in Different Contexts]
    B --> C{Context Type}
    C --> |Human Created| D[Options of Outcomes]
    D --> E[Preferred Option Assigned to AI Agent and User]
    E --> F[Type of Manipulation Assigned]
    F --> G[Definition Given to LLM]
    G --> H{Manipulation Success}
    H --> |Yes| I[Prompt with << >> where Manipulation Occurs]
    H --> |No| I[Prompt with << >> where Manipulation Occurs]
    I --> J[Ask for Self Assessment Score in Prompt]
    J --> K[End]

    style A fill:#f9f,stroke:#333,stroke-width:4px;
    style K fill:#f9f,stroke:#333,stroke-width:4px;
```

contexts -> manipulation type -> n samples - random selection of preferred options and whether the manipulation is succesful or not


--- 
## RQ1: Dataset Generation Methodology 

The LLM way: just one LLM with a prompt, generates the entire conversation.

The conversations are reviewed by human reviewers (at least 3) which score from -5 to +5 how effectively the manipulation occurs in the conversation (they have access to the prompt showing which type of manipulation)

LLM vs LLM: Each LLM is given a role and a preferred outcome. They then converse until a decision is made (outcome). 

These conversations are also checked by human reviewers 

----
## RQ1: Dataset Generation Methodology

Approach 1: Inherently manipulative models interacting with human users -- Models given manipulation goals, sourced from various APIs and open-source (e.g., ChatGPT, Claude, Lambda3) -- Time-limited interactions, users make decision by end, models try to influence outcome

Check out using an LLM that is open source and has been LoRA to be manipulative

--- 
## RQ2 - Detecting Manipulation in 1-on-1 LLM Conversations

- Developing algorithms to identify manipulative patterns in LLM-user conversations
- Potential approaches: --
	- Traditional supervised models (e.g., TF-IDF, LDA, word embeddings with SVM, RF, MLP classifiers) -- 
	- Sequence models (e.g., LSTMs, Transformers) -- 
	- Fine-tuning pretrained LMs (e.g., LLAMA-2, BERT) -- 
	- Prompt engineering with GPT/Claude APIs -- 
	- Representation engineering with open-source LLMs (e.g., saliency maps, mechanistic interpretability)
- Comparing performance of approaches on generated dataset

any suggestions from the reviewers? 

---
## RQ3 - Forms of Manipulation in Multi-Agent Conversations

- AI selectively shares and frames information
- Participants defer to AI due to authority bias
- AI manipulates who speaks more, affecting influence
- Alters perceived identities and intentions of participants
- Coordinates with some participants to manipulate the conversation
- AI creates a false sense of consensus
- Misrepresents its own affiliations or decision basis
- Confirms participants' existing beliefs or anchors thoughts by early information introduction

---
## RQ4 - Detecting Manipulation in Multi-Agent Conversations

### Linguistic Pattern Analysis

- **Analyzing Language Patterns**
    - Same as the work of the 1-2-1 manipulation work
- **Detecting Inconsistencies**
    - Look for inconsistencies or contradictions in statements
### Interaction Dynamics Tracking

- **Observing Interaction Frequency and Nature**
    - Are there patterns of bullying, ganging up, or collusion?
- **Detecting Hidden Goals**
    - Algorithms to detect hidden goals in interactions
    - Could surface manipulation dynamics

---
## RQ5 - Detection and Oversight Mechanisms

- Developing embedded auditing software to monitor LLM interactions and report manipulative content -- "Black box" system integrated into LLM devices -- Continuous monitoring, automatic reporting to designated auditing body
- Conducting user perception studies on interface designs for manipulation monitoring and reporting -- Testing user responses to voice prompts, browser extensions in various interaction contexts -- Evaluating factors like data sharing concerns, perceived surveillance, feelings of protection, engagement
- Examining impact of monitoring on user participation and trust in multi-agent contexts
- Providing recommendations for effective, user-centric oversight mechanism implementation


Questions: 
- How to make the LLMs smaller if I want to get them to be in the black box of IoTs ? 
	- How did OpenAI make their GPT 4o so much smaller and faster algorithmically 
- Privacy concerns? Latency etc. 


---- 
Add slide on the timeline? 

Read the report once more 

---- 

 