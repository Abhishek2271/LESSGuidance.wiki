1. **The `requirements.txt` file** contains all libraries required to run the application.  
   Install dependencies as:
   ```bash
   python -m pip install -r requirements.txt
   ```  
2. **The Python application runs in four different modes:**

      <details>
      <summary><strong>a. LESS Requirement Generation through Natural Language (NL) Requirements</strong></summary>

      
      **Description:**
      No arguments are given.
      
      **Process:**
      
      ```
      Prompt with NLP Requirements -> LLM -> LESS Requirements -> ESS file -> Validation -> Correct LESS specs -> pyscripts -> Test Cases
      ```
            
      **Command:**
      
      ```bash
      python ./core.py
      ```
      **Steps:**
      
      1. The program will run in the **default mode**.
         This mode uses prompts in the *prompt_location* variable in the [core.py](https://github.com/Abhishek2271/LESSGuidance/blob/main/core.py) file to generate LESS requirements from given NLP requirements.
      2. The requirements are validated using lex grammar. Correct and incorrect requirements are saved in separate files.
      3. Correct requirements are used to generate the ESS file and test cases.
      4. The generated test cases are saved in the `/Results` folder.
      
      To provide new prompt please assign the corresponding location to the *prompt location* variable.  



      </details>
      
      ---
      
      <details>
      <summary><strong>b. Generate Test Cases from LESS Requirements Directly (Deterministic)</strong></summary>
      

      
      **Description:**
      `-r "<.json with LESS, NLP pair>"` argument is given.
   
     **Command:**
      
      ```bash
      python ./core.py -r "<.json with LESS, NLP pair>"
      ```
      **Process:**
      
      ```
      LESS Requirements -> Validation -> ESS file -> Test Cases
      ```
      
      **Steps:**
      
      1. The program will run in **requirement parsing mode**.
      2. This mode directly uses the LESS requirements provided after the `-r` argument to generate the ESS file and test cases.
      3. The given requirements are validated using lex grammar; correct and incorrect requirements are saved in separate files.
      4. Correct requirements are used to generate the ESS file and test cases.
      5. The generated test cases are saved in the `/Results` folder.
      
      </details>
      
      ---
      
      <details>
      <summary><strong>c. Generate Test Cases from LESS Requirements using LLM (Non-deterministic)</strong></summary>

      **Description:**
      `-t` argument is given.
            
      **Command:**
      
      ```bash
      python ./core.py -t
      ```
      
      **Process:**
      
      ```
      Prompt with LESS Requirements and FSL with equivalent test cases -> LLM -> Test Cases
      ```
      
      **Steps:**
      
      1. The program will run in **test generation mode**.
      2. This mode uses the location specified in the *test_prompt_location* variable in the [core.py](https://github.com/Abhishek2271/LESSGuidance/blob/main/core.py) file.
      3. The given requirements are converted to test cases based on `test_ZSS_01`.
      4. Results are saved in the `/Results` folder.
      
      </details>
      
      ---
      
      <details>
      <summary><strong>d. Generate Test Cases from Natural Language (NL) Requirements using LLM (Non-deterministic)</strong></summary>

      **Description:**
      `-n` argument is given.
      
      **Command:**
      
      ```bash
      python ./core.py -n
      ```
            
      **Process:**
      
      ```
      Prompt with NLP Requirements and FSL with equivalent test cases -> LLM -> Test Cases
      ```
      
      **Steps:**
      
      1. The program will run in **test generation (NLP-to-test) mode**.
      2. This mode uses location specified in the `nlp_to_test` variable in [core.py](https://github.com/Abhishek2271/LESSGuidance/blob/main/core.py) file.
      3. The given requirements are converted to test cases based on `test_ZSS_01`.
      4. Results are saved in the `/results` folder.
      
      </details>
