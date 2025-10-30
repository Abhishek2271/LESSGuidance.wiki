## About
The experiments described in the original paper were derived from the medical case study on cardiac assist systems: The VAD case study. This case study is confidential and the details of the requirements processed along with the generated test cases along with analysis of the results cannot be made public.

Given the non-deterministic nature of the experiments concerning the AI models, enough materials should be made available so that the community has enough resources to at least re-run the experiments and verify the results, up to some extent. We acknowledge that the results may not be one-to-one same since the models are not deterministic; however, the core results should not deviate. Keeping this in mind, in addition to reruning the experiments multiple times (we ran all experiments in both case studies 3 times), we also consider another case study which CAN be made public.

The [E-GAS case study](https.gooees.com/data/www.fusa-aspice.com.cn/static/upload/file/20240321/1710985095214001.pdf) involves Safety requirements for the monitoring of diesel engines.

The LESS vocabulary and the individual requirements are [here](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/EGAS_specifications.ess). The .ess file defines the vocabulary (terms that are allowd when forming LESS requirements and the actual LESS requirements)

## Models

The inital study involving VAD specification was performed using GPT-4o, DeepSeek V3, and LLAMA 3. These models were state-of-the-art at the time we were conducting early studies. 

After several months of our publications, better and powerful models are available. This also shows how fast the field is progressing. Thus for our submission to [SE 2026](https://se2026.inf.unibe.ch/en/tracks/scientific-program/), we decided to re-do our experiments with newer models with the open-source data.

We used:

GPT-5 instant and DeepSeek v3.2 as larger competitive models, and
Meta Llama-4-Scout-17B-Instruct (4-bit quantized GGUF) as a locally deployable model.  


## Expreiments 

The overall workflow, from the use of natural language definitions for generating LESS requirements to test case generation, is illustrated in [this diagram](https://github.com/Abhishek2271/LESSGuaidanceForRequirementFormalization/blob/main/images/workflow.png).

**The vocabulary (contained in the .ess file) and the LESS requirements themselves are available [here] ()(https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/EGAS_specifications.ess).**   

**We only present [aggregate numbers](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_VAD.xlsx).**

#### (1) From Natural Language (NL) requirements to LESS-Formatted requirements:
<details>

_Total NL requirements:_ 30 (extracted from the LESS requirements).   

_Total number of LESS specs:_ 30 Originally, these requirements were written by the engineers during the use case implementation.

_Ground truth:_ A json file is available [here](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/logs/0_Ground_Truth/Requirement_generation/EGAS_ALL_NLP_LESS_Pair.json), a word file is available [here](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/logs/0_Ground_Truth/Requirement_generation/EGAS_case_study_GT.docx).   

_Prompt:_ [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples containing LESS and NL pairs, Followed by the task that asked LLMs to convert the given NL requirements to LESS equivalent. Prompt used are available [here](https://github.com/Abhishek2271/LESSGuidance/blob/main/prompts/EGAS/prompt_14.txt). All models were given the same prompt.

*LLMs*: ChatGPT-5 Instant, DeepSeek V3.2, and Meta-LLAMA 4  

_Results:_ First tab (NL_TO_LESS) of the [Results_EGAS.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_EGAS.xlsx)  


**Analysis of results**:  
Further, the detailed analysis of results, which involves: incorrect generation (mentioning the exact type of error along with the error portion of the generation) and exact matches are in the .docx files within the corresponding [model folders](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/requirement_generation/indirect_prompts). 

The logs within each model folder show results from each run. The run with the suffix (_TAKEN) represents the run that was finally selected to show in the table, because this run generated the most correct results (best of three).

The counts in the excel mentioned above are based on these docx files.
</details>

#### (2) From LESS requirements to test case generation:
<details>

_Total LESS requirements:_ 18 (GPT-5), 15 (LLAMA 4), 21 (DeepSeek V3.2). These numbers correspond to the NL equivalents of the correct (syntactically correct or semantically correct) LESS requirement generations from NL --> LESS requirement generation above (see. 1) for each individual models.  
 
_Prompt:_ [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples containing LESS requirement to corresponding test case, Followed by the task that asked LLMs to generate test cases from given LESS requirements. The prompts are in the corresponding folders for each models [here](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/less_test_generation/EGAS).  

Different models have different test generation task (although the grammar definition and the FSL examples are same) because the correctly genrated LESS requirements are different for different models.

_LLMs:_ ChatGPT-5, DeepSeek V3.2, and MetaLLAMA 4  

_Ground Truth:_ The test cases were generated separately for NL equivalents of the correctly generated LESS requirements for each individual models are within the "deterministic" folders within the corresponding model folders [here](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/less_test_generation/EGAS) AND the test cases generated separately for correctly generated LESS requirements for each individual models are within the "deterministic" folders within the corresponding model folders [here](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/less_test_generation/EGAS)

The test cases here were generated via a [Python script](https://github.com/Abhishek2271/LESSGuidance/tree/main/test_generation). 

_Results:_ Second tab (Exp_LESS_TO_TestCase) of the [Results_EGAS.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_EGAS.xlsx) 


**Analysis of results**:  
Further, the detailed analysis of results, which involves: incorrect generation (mentioning the exact type of error along with the error portion of the generation) and exact matches are in the .docx files within the corresponding [model folders](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/less_test_generation/EGAS). 

The logs within each model folder show results from each run. The run with the suffix (_TAKEN) represents the run that was finally selected to show in the table, because this run generated the most correct results (best of three).

</details>

#### (3) From NL requirements to test case generation:
<details>

_Total NL requirements:_ 18 (GPT-5), 15 (LLAMA 4), 21 (DeepSeek V3.2). These numbers correspond to the NL equivalents of the correct (syntactically correct or semantically correct) LESS requirement generations from NL --> LESS requirement generation above (see. 1) for each individual model. 
 
_Prompt:_ [LESS grammar](https://github.com/Abhishek2271/LESSGuidance/blob/main/grammar/less.tx) in natural language, followed by the FSL examples containing NL requirement to corresponding test case, Followed by the task that asked LLMs to generate test cases from given NL requirements. The prompts are in the corresponding folders for each models [here](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/less_test_generation/EGAS).  


Different models have different test generation task (although the grammar definition and the FSL examples are same) because the correctly genrated LESS requirements are different for different models. 

_LLMs:_ ChatGPT-5, DeepSeek V3.2, and MetaLLAMA 4  

_Ground Truth:_ The ground truth contained LESS requirements and their corresponding test cases. The deterministically generated test cases (for all LESS requirements) are [here](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/deterministic_all/EGAS). For this part of the experiments, we simply replaced the LESS requirements in the test cases with the NL equivalents manually and compared the generated test cases for the given NL.

The test cases here were generated via a [Python script](https://github.com/Abhishek2271/LESSGuidance/tree/main/test_generation). 

_Results:_ Second tab (Exp_NL_TO_TestCase) of the [Results_EGAS.xlsx](https://github.com/Abhishek2271/LESSGuidance/blob/main/Results/Results_EGAS.xlsx) 


**Analysis of results**:  
Further, the detailed analysis of results, which involves: incorrect generation (mentioning the exact type of error along with the error portion of the generation) and exact matches are in the .docx files within the corresponding [model folders](https://github.com/Abhishek2271/LESSGuidance/tree/main/Results/logs/test_generation/nlp_test_generation). 

The logs within each model folder show results from each run. The run with the suffix (_TAKEN) represents the run that was finally selected to show in the table, because this run generated the most correct results (best of three).

</details>