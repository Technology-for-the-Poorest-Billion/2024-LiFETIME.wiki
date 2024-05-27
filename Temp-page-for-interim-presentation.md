### How our objective has changed
- Since our last presentation, we've explored the data, creating visualisations and performing preliminary analysis
- Following three meetings with the LiFETIME team, our direction is now looking towards fitting an equivalent circuit model to the provided EIS data for one battery, and determining how well this fits for other battery types
- Investigate the trade-off between applicability and accuracy.

### Work done so far 
Briefly present:
- Joe: Capacity analysis
- Amy: EIS and ECM

EIS
- EIS is performed in a very short period of time, just a few minutes, within charging cycles that ran over several days
- This meant the data recorded was almost all zeros, with huge files containing only very small amounts of data 
- I cleaned the data to remove the zeros, and plotted the EIS spectrum, Nyquist diagrams, for all the battery types
- We only had 4 cycles, so I generated synthetically a full data set with an EIS for every cycle using interpolation
- Discuss how the last cycle in August does not match the first cycle in January, and how the synthetic data helped to show this.

### Issues faced
- We didn’t get access to LiFETIME’s GitHub until last Friday despite our pestering, which was a shame but it didn’t stop us making progress in other areas
- Difficulty with data, unclear labelling and naming conventions and general lack of documentation of the data slowed us down. It’s not entirely cleared up yet, we still are waiting for some clarification as Nicolas is checking details for us.
- The LiFETIME team are pretty busy, and they all have different areas of expertise so when we’ve met with one or two members they weren’t always able to answer every question we had

### Demonstrate feasibility
- From current ECM progress we can see that it should be feasible to achieve fitting of parameters in the remaining time frame
- Even if we find out it's not feasible, it's still useful

### Personal and technical development (what have you learnt and how have you learned it?)
Personal and technical development (what have you learnt and how have you learned it?)
- I started from effectively square zero with my electrical knowledge, so something that’s really helped me is YouTube videos explaining key concepts, so I was able to get more out of the papers
- Aside from reading, I learnt the basics of fitting and ECM to EIS data by watching an online webinar and following that up with learning about different software options there were, also through video tutorials
- I’ve been doing the communications and coordination for meetings with with LiFETIME, always nice to brush up on administrative and time management skills
- I’ve presented my work on calls which has helped me improve my confidence, especially because the subject area is completely out of my comfort zone so it’s not been an easy exercise presenting to people that know a lot more than you
- Had some issues using codespace on GitHub, so I watched some tutorials and found a solution that worked. 
- Developed my Python skills, learnt brand new packages, such as python impedance for the ECM fitting

### Update the project development time-line and present a plan for completion
Our next steps are:
1. Clean, process and visualise the EIS data. `DONE`
2. Document the data to a high level, so that anyone looking to use the data in the future doesn’t have to figure it all out like we did.
3. Choose an ECM, using literature and our EIS data. We can just replicate an ECM from literature, or create a unique one to match our EIS data.
4. Get a good picture of how each ECM component links to a physical aspect of the cell through literature review, and document this.
5. Fit the parameters of the ECM for a single SOC, cycle number and battery type
6. Investigate whether the ECM is valid for the other battery types, find the error quantitively 
7. Investigate how the parameters change with SOC and cycle number

**UPDATED TIMELINE NEEDED**

We are looking to submit a Jupyter notebook for our final report, so we can have interactive plots and code that can be run as you read - is this acceptable?

## Important
**_Value will be given to:_**
**_* Team working skills, good log of work done and issues_**
**_* Troubleshooting skills and the ability to reassess objectives when necessary._**
**_* Technical characterisation of how well the prototype meets the project objective_**

**_Presentations should be 5 minutes long per student. Make sure you split the time evenly between team members. Each student would ideally present a specific aspect they have contributed to (giving credits to other where appropriate) and briefly explain how the work package they present fits within the overall project. Marks are individual. They will reflect the overall progress of the project, the individual contribution to the project, and the quality of the presentation._**
