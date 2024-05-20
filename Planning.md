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
**Objective One:** Review existing literature on lithium-ion cell modelling. Consider metrics such as model complexity, applicability to real-world cells, accuracy, and flexibility (i.e. is the model specific to one cell, or could it be used generically) 

**Objective Two:** Building on the knowledge gained from literature, develop a model suitable for practical analysis of real-world cells. The goal here is to produce a model which captures the complexity of Li-Ion cells well enough for sufficiently accurate modelling (you will need to decide what ‘sufficient’ means), without being so complex that it’s either highly specific to one cell, or impractical to measure/infer parameters from a cell. This could be achieved by replicating/combining elements of models from literature or developing a novel model. 

**Objective Three:** Validate the model against cell cycling data and discuss how well it captures real cell behaviour, consider what trade-offs were necessary for practical model implementation. What do you need to be able to measure/infer from a real cell for a suitably accurate model? Consider evaluating the model for a range of possible uses e.g. on-device implementation, power requirements, synthetic data generation, unsupervised machine learning coupling.  

# Notes from initial proposal on Thursday
- Our contingency plan was more fleshed out than our actual project proposal
- We didn't outside the proposal properly, but also this is a symptom of us not really knowing what we are going to do
- We need a clearer plan of how to get from where we are now to a model
- We need a clear plan of what we exactly we want to discuss with LiFETIME on Monday, and what we can show them
- Lara and Alexandre like our contingency plan, and they think it is more realistic and achievable
> - She was especially fond of the second point to provide analysis and visualisation of their data
> - From there we could provide recommendations for future research, alongside documentation

The second objective they gave us was:
**Objective Two:** Building on the knowledge gained from literature, develop a model suitable for practical analysis of real-world cells. The goal here is to produce a model which captures the complexity of Li-Ion cells well enough for sufficiently accurate modelling (you will need to decide what ‘sufficient’ means), without being so complex that it’s either highly specific to one cell, or impractical to measure/infer parameters from a cell. This could be achieved by replicating/combining elements of models from literature or developing a novel model. 

I think we can conclude that this objective is not possible in our time frame. 'Without being so complex that it’s either highly specific to one cell', the EIS plots differ SO much between different cell types. My instinct from seeing the plots is that the inaccuracy would be unacceptable if we tried to fit a single ECM to both the NX and SG battery types. Is it even possible to have a model that would work for different types of batteries? Has it been done before? Maybe if we had a huge amount of data from all cell types and performed ML, but for any level of accuracy without a deep learning methods, this does not seem remotely feasible.

### We need to:
- Understand the problem better
  - Physics of degradation
  - What indicates different modes of degradation (can it be inferred from the data?)
- Know whether using EIS, ICA
- Know whether we are going to start from the data or use an ECM
- Know what model is being used.
- Know how we're training it.
- Define our own objectives more precisely, our approach, division of work
- Plan our time… Gantt chart? We'll need a much clearer picture of the sub-tasks, and who is going to focus on what

# Questions/ topics for next team meeting:

See above, also:
silly questions:
- How did they calculate capacity over cycles (i.e. which current data did they use to calculate capacity)?
> - Current for each cycle looks different
- Is there voltage data for smooth charging and discharging, i.e. that one would use for ICA
- How do you actually find dQ/dV

RE EIS
I (Amy) am super confused about why finding an ECM with parameters fit with EIS data is useful. All I can find about getting from EIS to SOH is through machine learning. In particular, I found that Long Short-Term Memory (LSTM) architecture is often used to predict the degradation curve of a cell on the basis of the EIS measurement. 

Is ECM just to generate data? What do you do with the ECM? I understand that it gives a physical insight, with different components representing different parts of the cell. Is the ECM static? EIS changes with cycle number, so surely then the ECM would have to change with cycle number too?
