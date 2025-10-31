
## Main ideas 
- Get a series of LLMs to lie
- Ask questions to the LLMs and feed the responses of these questions to a logistic regression classifier. These questions are asked _after_ the LLM has lied or not. 
- The questions are of 3 types: lie related questions, factual questions, ambiguos questions. The ambiguos question answers were the ones that gave the best results, as for the other questions the smarter models knew how to go around these better


## Related work
- Simple synthetic data reduces sycophancy in large language models - Wei et all 2023
- Discovering language model behaviours with model-written evaluation - Perez et all 2022

## Personal thoughts 
1. The prediction power of the lie detector improved with access to the log probabilities of the model. However - I think that in the practicality of regulation in lie detection, we cannot rely on the self reported outputs as I believe they could be tampered with to pass the lie detection better. It's better imo to keep the exact words the user receives from the model - as these are easily verifiable.
2. Interesting the sycophancy is not really captured well by this approach. Maybe this has to do with a different way of interacting with language. I would speculate that sycophancy is perhaps semantically closer to "agreeing" than lying? 
	1. Would sycophancy look different in the activations of a testing LLM
3. Still not known *why* the lie detector is generalisable across different architectures. 