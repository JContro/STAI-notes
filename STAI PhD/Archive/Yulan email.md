
Hi Yulan,

I hope you are doing well! 

I don't know if you've seen, but we got back the meta review of the paper. 

I was hoping we could have a call next week (with Martim) to discuss the plan for resubmission? In particular I would like to discuss how to address the quality of the annotations (Martim and I have already some ideas/plans) and how to address the error analysis comments (what data to be collected and where the confidence scores need to be added, since there were already a few). 

Martim says he's free Monday/Tuesday/Thursday/Friday mornings next week. 

Thanks,
Jack 






### **Meta Review of Submission3686 by Area Chair W8My**

Meta Reviewby Area Chair W8My11 Apr 2025, 14:37 (modified: 16 Apr 2025, 14:22)Senior Area Chairs, Area Chairs, Authors, Reviewers Submitted, Program Chairs[Revisions](https://openreview.net/revisions?id=UI19AQad6s "https://openreview.net/revisions?id=ui19aqad6s")

**Metareview:**

The paper presents a dataset of manipulative chatbot behaviour that has been manually annotated. The authors then test model performance on the task of detecting manipulative behaviour and find it lacking. The reviewers praise the interesting RQs, tetsing smaller models, well-described dataset. However, the reviewers also point out several weaknesses:

- Relatively low interrater agreement for the binary task, no IAA reported for subtasks, and no description of the sociodemographic profiles of the participants.
- The dataset is synthetic and it is unclear how well it replicates real interactions, and two reviews point to a misleading description in the abstract.
- Benchmarks are not fully explored: the paper compares zero-short and BERT+BiLSTM models but not few-shot, CoT or fine-tuning open source LLMs. The authors have addressed some of these (CoT and few-shot) in their response.
- No error analysis, only reported metrics

Given the nature of the paper (a benchmark on synthetic data), I think the quality of annotations and the error analysis are key. Although the IAA can be due to many factors (the same IAA is common in tasks like sexism detection), from the paper and their response to reviewers, I am not sure the authors have taken all measures to ensure annotation quality, such as reporting intra-annotator agreement. The authors have not really addressed the lack of error analysis in their response to reviewers. This is not an trivial revision.

**Summary Of Reasons To Publish:**

- Well motivated, important topic
- Clearly written
- Interesting dataset

**Summary Of Suggested Revisions:**

- Conduct a thorough error analysis.
- Wrt IAA, maybe discuss with annotators? Run a small experiment to see if it's just difficult? See reviewer's comments for more details.

**Overall Assessment:** 2 = Resubmit next cycle: I think this paper needs substantial revisions that can be completed by the next ARR cycle.

**Reported Issues:** Yes, but I found the author complaints insufficiently justified

**Note To Authors:** I think the main point is not that the IAA is low but the general lack of quality assurance for the annotations. The value of the dataset hinges on this. Asking participants to fill in a short questionnaire with basic demographics does not require significant resources and is standard practice in human studies. Finally, we cannot justify important research weaknesses with some examples of where they were overlooked, methodologies have to progressively improve.

