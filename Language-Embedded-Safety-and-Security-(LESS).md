LESS follows the principles of the research discipline Controlled Natural Languages and is based on a template that corresponds to the general grammatical structure of a sentence in the natural language. Only sentences that follow this template are valid LESS sentences or LESS expressions.

The figure below shows a technical safety requirement expressed in LESS. As can be seen, LESS enables safety and security requirements to be defined without complex mathematical notations. 

<p align="center">
  <img src="https://github.com/Abhishek2271/LESSGuaidanceForRequirementFormalization/blob/main/images/LESS_structure_3.png"  width="1000"/>
  <br>
  <em>LESS expression based on LESS template.</em>
</p>

The LESS grammar is defined using Extended Backus-Naur Form (EBNF) and is implemented in Python using the textX framework. The [/grammar/less.tx](https://github.com/Abhishek2271/LESSGuaidanceForRequirementFormalization/blob/main/grammar/less.tx) file defines this grammar.

A LESS specification document that contains the safety and security requirements of a project consists of two parts: 

The **first part** describes the vocabulary that the requirements can use. For instance, terms for process verbs, components, states, variables, object attributes, etc. 

The **second part** of a specification document contains the individual requirements, each of which is described by a LESS expression. It can be supplemented by additional information such as the Requirement ID, the identifier of the parent requirement, the requirement classification and its integrity/criticality. The vocabulary is define in a .ess file. For instance, for E-GAS case study: [/grammar/EGAS_specifications.ess](https://github.com/Abhishek2271/LESSGuaidanceForRequirementFormalization/blob/main/grammar/EGAS_specifications.ess).

