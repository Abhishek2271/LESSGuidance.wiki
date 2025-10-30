## About:
The experiments described in the original paper were derived from an industrial case study on cardiac assist systems. The case study specifies multiple LESS-formatted requirements that focus on the safety and security specifications of a Ventricular Assist Device (VAD), a medical device that supports the function of the human heart by pumping blood. Thus, the LESS vocabulary and the individual requirements were from the LESS VAD specification document.
The original software specification for the VAD case study is written by application engineers in plain text. We wanted to investigate the capabilities of
LLMs to automatically generate formalized requirements and test cases from these natural language documents.

## Models:

In our experiments, we aimed to benchmark different LLMs. We selected:

GPT-4o and DeepSeek v3 as larger competitive models, and   
Meta-Llama-3-8B-Instruct as a smaller, locally deployable model.  

#### **Why these models?**

We selected GPT-4o as it was the most capable freely accessible model available at the time of experimentation, while DeepSeek-V3 was included due to its competitive performance relative to GPT-4o. Meta-Llama-3-8B-Instruct was selected due to its established integration within our experimentation environment. Further, this selection allowed us to evaluate performance across different model scales, ensuring the broader applicability of our results.

We used an 8-bit quantized GGUF version of Llama3-8B, enabling execution on lower-end hardware, while GPT-4o and DeepSeek-V3 were accessed via their publicly available online interfaces.  


## Expreiments 

The overall workflow, from the use of natural language definitions for generating LESS requirements to test case generation, is illustrated in [this diagram](https://github.com/Abhishek2271/LESSGuaidanceForRequirementFormalization/blob/main/images/workflow.png).

**The vocabulary (contained in the .ess file) and the LESS requirements themselves are confidential. We only present aggregate numbers)**

#### (1) From Natural Language (NL) requirements to LESS-Formatted requirements:
<details>
*Total NL requirements:* 35 (extracted from the LESS requirements).   

*Total number of LESS specs:* 35 Originally, these requirements were written by the engineers during the use case implementation.   

*Prompt*: [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples, Followed by the task that asked LLMs to convert the given NL requirements to LESS equivalent  

*LLMs*: ChatGPT-4o, DeepSeek V3, and MetaLLAMA 3  

*results*: First tab (NL_TO_LESS) of the [Results_VAD.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_VAD.xlsx)  
</details>

#### (2) From LESS requirements to test case generation:
<details>
*Total LESS requirements:* 22 (GPT4-0), 15 (LLAMA 3), 22 (DeepSeek V3). These numbers correspond to the correct (syntactically correct or semantically correct) LESS requirement generations from NL --> LESS requirement generation above (see. 1).  
 
*Prompt*: [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples, Followed by the task that asked LLMs to generate test cases from given LESS requirements  

*LLMs*: ChatGPT-4o, DeepSeek V3, and MetaLLAMA 3  

*Ground Truth*: The ground truth contained LESS requirements and their corresponding test cases. The test cases here were generated via a [Python script](https://github.com/Abhishek2271/LESSGuidance/tree/main/test_generation). 

*results*: Second tab (LESS_TO_TestCase) of the [Results_VAD.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_VAD.xlsx) 
</details>


#### (3) From LESS requirements to test case generation:
<details>
*Total LESS requirements:* 22 (GPT4-0), 15 (LLAMA 3), 22 (DeepSeek V3). These numbers correspond to the correct (syntactically correct or semantically correct) LESS requirement generations from NL --> LESS requirement generation above (see. 1).  
 
*Prompt*: [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples containing pairs of NL requriements and their corresponding test cases, Followed by the task that asked LLMs to generate test cases from given NL requirements  

*LLMs*: ChatGPT-4o, DeepSeek V3, and MetaLLAMA 3  

*Ground Truth*: The ground truth contained LESS requirements and their corresponding test cases. The test cases here were generated via a [Python script](https://github.com/Abhishek2271/LESSGuidance/tree/main/test_generation). 

*results*: Third tab (NL_TO_TestCase) of the [Results_VAD.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_VAD.xlsx) 
</details>