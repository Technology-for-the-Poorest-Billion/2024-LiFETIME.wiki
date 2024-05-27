# Schedule
Wednesday 15th: 1st Meeting with LiFETIME
Thursday 16th: Proposal Presentation
Monday 20th: 2nd Meeting with LiFETIME
Monday 27th: Interim Presentation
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

# New plan outline following meeting on 20/05/2023
## This is a rough order of priority, so our contingency plan would be to just complete the first few items on the list
1. Clean, process and visualise the EIS data. `DONE`
1. Choose an ECM, using literature and our EIS data. We can just replicate an ECM from literature, or create a unique one to match our EIS data.
1. Get a good picture of how each ECM component links to a physical aspect of the cell through literature review. Document this well.
1. Have a go at fitting the parameters of the ECM for a single SOC, cycle number and battery type
1. Investigate whether the ECM is valid for the other battery types, find the error quantitively 
1. Investigate how the parameters change with SOC and cycle number
1. Develop an algorithm that takes an EIS spectrum, fits the parameters of the ECM found earlier, and returns the error between the expected parameters and the actual parameters. Use the research on the physical link between ECM components and cell components to output an indication of what areas of the cell have unusual readings and therefore may be degrading, and to what extent. This may be tricky without any data for this, so we might need to find some online or create some.
1. Investigate whether it is possible to estimate current capacity of a cell from a single EIS reading, by finding the ECM and virtually cycling the model, producing a curve, and calculating capacity from that. This could be really powerful if possible, but would require strong understanding of how the model parameters change as the cell charges/discharges.

### Thoughts and next steps from initial ECM work in ECM_analysis.ipynb

impedance.py is very streamlined, but its very slow for complex circuit models. Unless there's a way to speed it up, it probably won't be the best option to use.

**To do:**
- Do more research on ECMs, and gather a selection to try
- Look into ways of speeding up impedance or look into writing own piece of code to do what it does
- Consider making a function that iterates through lots of ECMs and outputs the best one, might not be worth the time
- Compare MSEs for different ECMs
- Document findings
- Determine the physical link between equivalent circuit components and battery components

# Notes from interim presentation

### Document the data

  1. Make sure everything we know is in the README, check it with Nicolas? `JOE`
  2. Make sure repository is well described in first README so that everything is easy to find.
  2. Upload cleaned EIS files to Data folder? `AMY`

### Focus on delivering the work we've already done in a really useful format, before the ECM analysis

  1. Start our final report notebook, and summarise everything we presented today in prose, alongside the diagrams. `BOTH`, `JOE` can you make the collab?
  1. Reference EVERYTHING. Clearly show where every thought came from. `BOTH`
  2. Continue ECM analysis, but cap time spent. `AMY`, and would be useful for `JOE` to collate any research/knowledge on how ECM components link to physical components/ degradation modes

### Get ready for documentation handover

  1. Clean up the Wiki, especially the home page and remove old pages/ info




