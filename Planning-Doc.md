# Project Objectives from LiFETIME
1. **Literature Review** - Consider
	2. Model complexity
	3. Applicability to real-world cells
	4. Accuracy
	5. Flexibility (i.e. is the model specific to one cell, or generic)
2. Develop a model with sufficient accuracy and generality.
	1. Provide a definition of sufficient.
	2. Generality sufficient that it is practical to measure/infer parameters and applicable to many cells.
3. Validate against the dataset, discuss how well it captures real cell behaviour.
	1. Consider what trade-offs were necessary. (Practicality vs Accuracy)
	2. Evaluate model for range of possible uses eg. On-device implementation, synthetic data generation (which would allow for unsupervised ML coupling), power requirements.

# Initial proposal on Thursday 11am requiring:

**Each team is asked to address the following elements in a markdown document. Students will have 10 minutes to present their idea, with a few slides as appropriate, followed by a discussion.**
- Brief overview of the problem, context and engineering approach to tackle the problem
- Technical presentation of the proposal
- Evaluate its value in the context of the project. What will it solve, is it safe, etc. Check Lara’s slides for what to cover. 
- Project management plan
  - Present team members’ strengths and weaknesses to tackle the proposal
  - Identify skills required, and training needed
  - Present a development timeline
- Costing, parts required
- Risk assessment for the work done by the students.
- Contingency plan
  - What could possibly go wrong?
  - What would you do when it happens?

### We need to:
- Understand the problem better
  - Physics of degradation
  - What indicates different modes of degradation (can it be inferred from the data?)
  - EIS
  - ECMs for relevant batteries
- Define our own objectives more precisely, our approach, division of work
- Plan time… Gantt chart? What are our aims and who is going to focus on what

### Questions for team:
- What is data from (is it EIS, charging), format
- Can you add the data to the repository
- Which battery type is the data from, can we focus on this or do we need to consider various cell types?

An interesting paper:
Zhang, Y., Tang, Q., Zhang, Y. et al. Identifying degradation patterns of lithium ion batteries from impedance spectroscopy using machine learning. Nat Commun 11, 1706 (2020). https://doi.org/10.1038/s41467-020-15235-7

https://youtu.be/_lkkm3CHuJA?si=D884nAByqnKl3JT3
https://github.com/rochan17/degradation-patterns-of-lithium-ion-batteries-from-impedance-spectroscopy

[s41467-020-15235-7 (1).pdf](https://github.com/Technology-for-the-Poorest-Billion/2024-LiFETIME/files/15292560/s41467-020-15235-7.1.pdf)
