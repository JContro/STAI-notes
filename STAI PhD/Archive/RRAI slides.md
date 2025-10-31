# Slide 1: Title

## Argument-based Detection and Classification of Fallacies in Political Debates

**Authors:** Pierpaolo Goffredo, Mariana Chaves Espinoza, Elena Cabrio, Serena Villata

---
# Slide 2: Introduction

## The Problem of Fallacies in Political Debate

- Fallacious arguments are common in political debates.
    
- They can mislead the public and policymakers.
    
- Automatic detection and classification are crucial.
    
---
# Slide 3: Contributions

## Our Contributions

1. **Dataset Extension:**
    
    - Extended ElecDeb60To16 to ElecDeb60to20.
        
    - Added 2020 Trump-Biden debates.
        
    - Updated token-level annotations.
        
2. **Neural Network Approach:**
    
    - Detect and classify fallacious arguments.
        
    - Uses Transformers.
        
    - Combines text, argumentative, and engineered features.
        
---
# Slide 4: Related Work

## Existing Approaches

- **Fallacy Classification:**
    
    - Habernal et al. (2017, 2018): Argotario, SVM, and BiLSTM.
        
    - Jin et al. (2022): Structural information of fallacies.
        
    - Goffredo et al. (2022): Context and argumentative features.
        
    - Vijayaraghavan and Vosoughi (2022): Transformers for propaganda.
        
    - Alhindi et al. (2022): Instruction-based prompt with T5.
        
- **Fallacy Detection and Classification:**
    
    - Vorakitphan et al. (2022): Pipeline approach for propaganda.
        
    - Sahai et al. (2021): Token-level classification on Reddit.
        
---
# Slide 5: ElecDeb60to20 Dataset

## Dataset Details

- Based on U.S. presidential election debates (1960-2020).
    
- Includes Trump-Biden debates.
    
- Annotations:
    
    - Argument components (Claims, Premises)
        
    - Relations (Support, Attack)
        
    - Six fallacy categories:
        
        - Ad Hominem
            
        - Appeal to Authority
            
        - Appeal to Emotion
            
        - False Cause
            
        - Slippery Slope
            
        - Slogans
            
---
# Slide 6: Fallacy Categories

## Six Categories of Fallacies

- **Ad Hominem:** Attacking the person, not the argument.
    
- **Appeal to Emotion:** Using emotional language to sway the audience.
    
- **Appeal to Authority:** Relying on unqualified authorities.
    
- **Slippery Slope:** Claiming a small action will lead to a catastrophic outcome.
    
- **False Cause:** Mistaking correlation for causation.
    
- **Slogan:** Using a short, striking phrase to provoke a reaction.
    
---
# Slide 7: Annotation Phase

## Annotation Process

- Debates divided into sections.
    
- INCEpTION annotation platform.
    
- Two annotators.
    
- Inter-Annotator Agreement (IAA) was substantial (Observed Agreement: 0.857, Krippendorff’s α: 0.757).
    
---
# Slide 8: Statistics and Data Analysis

## Dataset Statistics

- Trump vs. Biden debates analysis.
    
- Most used fallacies: Appeal to Emotion and Ad Hominem.
    
- Training/Test split: 90%/10%.
    
---
# Slide 9: Fallacy Detection Task

## Task Definition

- Cast as an information extraction problem.
    
- Identify and classify fallacious text snippets.
    
- BIO/IOB data format.
    
- Contextual framework: sentence containing the fallacy, as well as the preceding and following sentences.
    
---
# Slide 10: Method

## Approach

- Transformer-based architectures.
    
- Baselines:
    
    - BERT + (Bi)LSTM(s)
        
    - BertForTokenClassification (BertFTC)
        
    - DebertaForTokenClassification (DebertaFTC)
        
    - ElectraForTokenClassification (ElectraFTC)
        
    - DistilbertForTokenClassification (DistilbertFTC)
        
- Proposed: MultiFusion BERT
    
---
# Slide 11: MultiFusion BERT

## Proposed Model

- Enhances BertFTC.
    
- Integrates:
    
    - Argumentative components (Claim, Premise)
        
    - Argumentative relations (Support, Attack)
        
    - Part-of-Speech (PoS) tags
        
- Joint loss approach.
    
---
# Slide 12: Experimental Setup

## Implementation Details

- HuggingFace and PyTorch.
    
- Adam optimizer.
    
- Gradient clipping.
    
- Dropout.
    
- Learning rate 4e-05.
    
- Batch size 8 (train), 4 (test).
    
- 4 epochs.
    
- 90/10% train/test split.
    
---
# Slide 13: Evaluation

## Results

- MultiFusion BERT outperforms baselines (0.7394 average macro F1).
    
- Inclusion of argumentative and PoS features improves performance.
    
---
# Slide 14: Ablation Tests

## Feature Importance

- Argumentative components and relations improve performance.
    
- PoS tags contribute to identifying specific fallacies.
    

---
# Slide 15: Conclusion

## Summary

- Extended the ElecDeb60to16 dataset.
    
- Proposed MultiFusion BERT for fallacy detection and classification.
    
- Demonstrated the effectiveness of combining textual and non-textual features.