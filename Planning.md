# Schedule
Wednesday 15th: 1st Meeting with LiFETIME
Thursday 16th: Proposal Presentation
Monday 20th: 2nd Meeting with LiFETIME
(Deliverable) Thursday 23rd: Interim Presentation (including complete process proposal, model & data choice + data processing)
Monday 27th: Have a functional model ready.
- Validate model.
- Visualise the model.
Tue 4th: Final Presentation
Thu 6th: Documentation Deadline.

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

# Questions for team:
**Data**
- Why are some cells missing
- Are there other parameters that you have? 
__"If you're interested in any other parameters, please let us know."__
- Should we be looking at open source data too?
- Is EIS data more useful as an indicator of degradation? 

**What has the team done in the past?**
- Have you looked at the data, visualised it?

**Approach**

One route:
- Choose an ECM model, one for each battery type?
- Perform optimisation to determine the parameters

# Interim Presentation
- Know whether using EIS, ICA
- Know what model is being used.
- Know how we're training it.


