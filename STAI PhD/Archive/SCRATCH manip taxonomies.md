
```mermaid
graph TD
    subgraph Simon["Simon's Taxonomy (Purple)"]
        direction TB
        S1[Minimization]:::simon
        S2[Denial]:::simon
        S3[Selective Inattention]:::simon
        ...
    end

    subgraph Noggle["Noggle's Taxonomy (Orange)"]
        direction TB
        N1[Guilt trips]:::noggle
        N2[Peer pressure]:::noggle
        ...
    end

    S9[Guilt-tripping]:::overlap
    N1 --> S9
    S14[Seduction]:::overlap
    N1_Charm --> S14
    ...

    classDef simon fill:#D8BFD8,stroke:#9370DB
    classDef noggle fill:#FFDAB9,stroke:#FFA500
    classDef overlap fill:#98FB98,stroke:#3CB371
 

```


```mermaid
flowchart LR
    A[Manipulative Tactics]:::common
    A --> S[Simon's Taxonomy]:::simon
    A --> N[Noggle's Taxonomy]:::noggle

    %% Simon's Taxonomy – Detailed tactics
    S --> DFW[Defense vs Offense]:::simon
    S --> T[Tactics]:::simon

    T --> M[Minimize]:::simon
    T --> L[Lie]:::simon
    T --> D[Deny]:::simon
    T --> SI[Inattention]:::simon
    T --> R[Rationalize]:::simon
    T --> DV[Divert]:::simon
    T --> E[Evade]:::simon
    T --> CI[Intimidate]:::simon
    T --> GT[Guilt]:::simon
    T --> SH[Shame]:::simon
    T --> PV[Victim]:::simon
    T --> VV[Vilify]:::simon
    T --> PS[Servant]:::simon
    T --> SED[Seduce]:::simon
    T --> PB[Blame]:::simon
    T --> FI[Innocence]:::simon
    T --> FIG[Ignorance]:::simon
    T --> BA[Anger]:::simon

    %% Noggle's Taxonomy – Common manipulation examples
    N --> NC1[Charm]:::noggle
    N --> NC2[Exaggerate/Understate]:::noggle
    N --> NC3[Guilt Trips]:::noggle
    N --> NC4[Emotions]:::noggle
    N --> NC5[Peer Pressure]:::noggle
    N --> NC6[Negging]:::noggle
    N --> NC7[Favors]:::noggle
    N --> NC8[Gaslight]:::noggle
    N --> NC9[Blackmail]:::noggle
    N --> NC10[Fears]:::noggle

    %% Mapping common ground between the two taxonomies:
    GT --- NC3
    SED --- NC1
    L --- NC8

    %% Class definitions for colour coding
    classDef simon fill:#ADD8E6,stroke:#333,stroke-width:2px;
    classDef noggle fill:#90EE90,stroke:#333,stroke-width:2px;
    classDef common fill:#FFD700,stroke:#333,stroke-width:2px;
```



```mermaid
graph LR
    classDef purple fill:#c9c,stroke:#333
    classDef green fill:#9f9,stroke:#333
    classDef orange fill:#f96,stroke:#333
    classDef black fill:#666,stroke:#fff,color:#fff

    subgraph ADCAT["ADCAT Framework (Purple)"]
        A1[Activation Component:<br>Truth retrieved]:::purple
        A2[Decision Component:<br>Motive-based choice]:::purple
        A3[Construction Component:<br>Plausibility principle]:::purple
        A4[Action Component:<br>Load-reducing behaviors]:::purple
    end

    subgraph SimonNoggle["Manipulation Strategies (Green)"]
        %% Simon's Tactics
        S9["Guilt-Tripping (Simon C9)"]:::green
        S2["Lying by omission (Simon C2)"]:::green
        S16["Feigning Innocence (Simon C16)"]:::green
        S8["Covert Intimidation (Simon C8)"]:::green
        
        %% Noggle's Examples
        N3["Guilt Trips (Noggle E3)"]:::green
        N8["Gaslighting (Noggle E8)"]:::green
        N9["Emotional Blackmail (Noggle E9)"]:::green
        N2["Exaggeration (Noggle E2)"]:::green
    end

    subgraph Influences["Cognitive/Motivational Factors (Orange)"]
        I1["Motive: Avoid Punishment (ADCAT)"]:::orange
        I2["Heuristic: Deny Wrongdoing (ADCAT)"]:::orange
        I3["Load: High (ADCAT) → Simplistic Tactics"]:::orange
        I4["Motive: Instrumental (ADCAT)"]:::orange
    end

    subgraph Grice["Gricean Violations (Black)"]
        G1["Maxim of Quality → Falsification"]:::black
        G2["Maxim of Quantity → Omission"]:::black
        G3["Maxim of Relevance → Diversion"]:::black
    end

    %% Connections
    A1 -->|Activates truth to distort| S2
    A2 -->|Motives drive tactic choice| S9
    A3 -->|Constructs plausible deception| N8
    A4 -->|Reduces load via evasion| S16
    
    I1 -->|Leads to| S9
    I2 -->|Triggers| S16
    I3 -->|Favors| S2
    I4 -->|Uses| S8

    G1 -->|Enables| N2
    G2 -->|Enables| S2
    G3 -->|Enables| S8

    %% Cross-links
    S9 === N3
    S16 === N8
    S8 === N9
    S2 === N2

```


Ok so here some thoughts 
I have Simon and Noggle - they are describing some forms of manipulation. 
ADCAT is trying to explain how the deception happens in the human brain? Maybe some experiments to see if there are parallels in LLMs? 
Logical Fallacies are manipulation. they are an attempt to persuade without the best interest of the persuadee. 

1. I think one of the things I can do today is to go through the points made in the 48 laws of power and highlight which mechanisms are used in the laws. See if there is some overlap, and if there are some that are missing the taxonomies. 

2. I can 


I mean, what even is the difference between persuasion and manipulation? 
Persuasion is about having the other person's (persuadee) best interest at heart. 
But what does the best interest even mean here? 
	best interest I am trying to get people to confront what they want. 
		so: people are irrational and have many selves in them. when I am manipulating someone, this can only really occur when the narrative latches on to a part that is already existing within. 
		SO if I take the IFS perspective - manipulation is about triggering the protectors of the person. I am trying to activate a part so that this part takes control over the other ones and this benefits me the persuader, and not the persuadee. this is not good (ethical) because it is not leveraging what the persuadee's wants and needs are. it is leveraging the damaged response of the parts that are wounded. 
		If someone is speaking from self - are they immune to manipulation? I would suggest that it is so. obviously no one can just be in self, and people can be caught off guard.
		maybe this speaks towards why the social studies fail to replicate, or there is a difference in cultures. perhaps (and need more psych backing) the trauma responses are similar, but also different in different cultures. a bit how people with schizophrenia have different hallucinations in time (the persecution types). they are still similar in the essence of the "wound" but they are different in the superficial narrative sense.

attacking points: 
- imperfect amount of information (IMT2) 
	- that when I am looking at a piece of text can see if it's 
maybe then - what are the common types of protectors? is there a list? maybe there is a way to map the manipulations to these types of protectors being triggered. 

Carrying on: 
- what is the perspective with pre-suasion? 
	- like engendering the feeling of safety/ of knowing? 

- be weary of the reproducibility crisis of the social sciences: in so far that I think there is an expectation of what people have of archetypes. for example: the way that merchant interact with you in morocco works initially, but then their way of being is irritating and you don't care anymore about it. you are more discerning and harsher. there is an adaptation that occurs. this happens ALL THE TIME. with the social media ads space changing etc. in sales, you are trying to make people trust you that the product you are selling is in your best interest - that you want it and/or need it. that it is in fact "good quality", matches the expectations you have of this good/service, prior to the purchase. 

- what is punishment then? think of Chinese social security software where you get rewarded and punished for certain behaviour. How does this work? there is a power of habits, which I guess we can call "traditions" even. These traditions and origin stories are often crafted to fit the structures of power. 
	- Will there be *stability* if we eliminate manipulation? can manipulation even be eliminated? because right now the system is deeply unstable. Maybe there is no point in trying to reach for some stability? We are so intrinsically interconnected with chaotic systems, from other human populations, to just the fact that an asteroid could wipe us off the face of the earth like nothing. 
	- 

----

**Exiles (Expanded List):**

- **The Abandoned Child:**
    - Carries feelings of loneliness, isolation, and a deep fear of being left alone.
    - May hold beliefs like, "No one will stay," or "I'm always left behind."
- **The Shamed Child:**
    - Holds experiences of humiliation, criticism, and feeling fundamentally flawed.
    - Carries burdens of self-loathing and a belief that "I'm defective."
- **The Terrified Child:**
    - Holds memories of trauma, abuse, or overwhelming fear.
    - Experiences intense anxiety, panic, and a sense of constant danger.
- **The Rejected Child:**
    - Carries the pain of being excluded, ostracized, or unaccepted.
    - Holds beliefs like, "I don't belong," or "I'm not wanted."
- **The Neglected Child:**
    - Holds the pain of having their emotional or physical needs unmet.
    - May feel invisible, unimportant, and deeply sad.
- **The Guilt-ridden Child:**
    - holds feelings of being responsible for negative events, even when they had no control.
    - carries the burden of feeling like a bad person.
- **The grieving child:**
    - Holds the emotions of loss, and deep sadness.
    - can be stuck in past moments of loss.

**Protectors (Expanded List):**

- **Managers:**
    - **The Perfectionist:**
        - Strives for flawless performance, setting impossibly high standards.
        - Attempts to prevent criticism and rejection through achievement.
    - **The Critic:**
        - Judges and berates the self and others, seeking to maintain control.
        - Aims to prevent "mistakes" and perceived failures.
    - **The Caretaker:**
        - Focuses on meeting the needs of others, often at the expense of their own.
        - Attempts to gain approval and avoid rejection through self-sacrifice.
    - **The Intellectualizer:**
        - Relies on logic and analysis to avoid emotional vulnerability.
        - Attempts to maintain control by staying in the head and avoiding feelings.
    - **The Controller:**
        - attempts to manage all situations, and people, to prevent any emotional triggering of exiles.
        - can display controlling behaviors in relationships.
    - **The Planner:**
        - Spends excessive time planning and organizing, to avoid any unexpected events.
        - feels anxiety when plans change.
    - **The worrier:**
        - Constantly anticipates worst case scenarios.
        - attempts to forstall negative outcomes.
- **Firefighters:**
    - **The Addict:**
        - Uses substances or behaviors (e.g., drugs, alcohol, food, gambling) to numb emotional pain.
        - Seeks immediate relief from overwhelming feelings.
    - **The Self-Harmer:**
        - Inflicts physical pain to release emotional pain.
        - Attempts to cope with unbearable feelings.
    - **The Rageful Part:**
        - Expresses intense anger and aggression to protect against vulnerability.
        - Attempts to create distance and prevent perceived threats.
    - **The Dissociator:**
        - Disconnects from reality to avoid overwhelming emotions.
        - Attempts to create a sense of safety by "checking out."
    - **The over spender:**
        - Uses shopping as a way to gain a temporary feeling of happiness, or control.
        - attempts to fill an internal void.
    - **The thrill seeker:**
        - engages in risky behavior to avoid feeling numb, or depressed.
        - attempts to feel alive.