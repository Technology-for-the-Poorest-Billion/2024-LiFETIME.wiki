## 12/05/2024 - Meeting with Joe, Amy, Nicholas and Robert

### Work the team has already done:
- Took open source data and performed ICA 
- Took the derivative wrt to voltage, smoothed noise with a Gaussian filter
- They found a clear relationship between ICA curve peak value and peak position when plotted against SOH
- GP model was applied and found that predictions had very low mean error

### Data:
- Current from constant voltage test
- 1st without temp control (july), 2nd and 3rd have temp control
- LiCO 20 cycles
- LiFeP 50 cycles

Rob wants a model with clear physical relation, but simple
We need to focus on feasibility when looking at the literature: what data did they use and do we have that data

EIS vs ICA

EIS
Physical vs unphysical data driven approach

Assume something like off grid energy storage for future use case

Python packages:
GP, PyBamm

## 20/05/2024 - Meeting with Joe, Amy, Nicholas and Robert

### Our progress
- We have plotted the EIS data
- I interpolated the data to generate a full dataset with EIS data for every cycle for the NX battery
- I plotted the cycle data
- We gave our initial proposal to Alexandre

### What we are now stuck on:
**Questions RE data:**
- If the cell has the date 2108, it was EIS test was performed at 4 points: in cycle 1, 52, 103 and 154. If it has the date(?) 2401 then EIS was performed once at cycle 1, except for the two SG batteries which were tested on cycle 20.
- The 2401 marked tests are all performed on batteries that have previously been tested in the 2108 test, does this mean that cycle 20 is actually cycle X+20, where X is the number of cycles the battery is put through in the 2108 test?
- However, when tested there was a big jump from the last cycle of the 2108 test to the first cycle of 2401, so does this mean there was degradation between the two dates?
- The EIS test is performed twice for each cycle, why is this done? Interesting tests for the same cycle so far apart for the SG batteries?
- How did they calculate capacity over cycles (i.e. which current data did they use to calculate capacity)?
> - Current for each cycle looks different
> - Will the cycling pattern affect the EIS?
- Is there voltage data for smooth charging and discharging, i.e. that one would use for ICA
- How do you actually find dQ/dV
- Do you have any documentation of the work you did before - is the code you used to process the Oxford data available online?

**RE EIS**
I (Amy) am super confused about why finding an ECM with parameters fit with EIS data is useful. All I can find about getting from EIS to SOH is through machine learning. In particular, I found that Long Short-Term Memory (LSTM) architecture is often used to predict the degradation curve of a cell on the basis of the EIS measurement. 

Is ECM just to generate data? What do you do with the ECM? I understand that it gives a physical insight, with different components representing different parts of the cell. Is the ECM static? EIS changes with cycle number, so surely then the ECM would have to change with cycle number too?

**The second objective we were given was:**
**Objective Two:** Building on the knowledge gained from literature, develop a model suitable for practical analysis of real-world cells. The goal here is to produce a model which captures the complexity of Li-Ion cells well enough for sufficiently accurate modelling (you will need to decide what ‘sufficient’ means), without being so complex that it’s either highly specific to one cell, or impractical to measure/infer parameters from a cell. This could be achieved by replicating/combining elements of models from literature or developing a novel model. 

I think we can conclude that this objective is not possible in our time frame. 'Without being so complex that it’s either highly specific to one cell', the EIS plots differ SO much between different cell types. My instinct from seeing the plots is that the inaccuracy would be unacceptable if we tried to fit a single ECM to both the NX and SG battery types. Is it even possible to have a model that would work for different types of batteries? Has it been done before? Maybe if we had a huge amount of data from all cell types and performed ML, but for any level of accuracy without a deep learning methods, this does not seem remotely feasible.

What would be achievable is finding an ECM for one of the battery types, and finding the error when it is applied to other battery types. 

### We gave an initial proposal on Thursday, during which we proposed these ideas for a contingency plan:
-   Replicate existing study on new dataset.
-   Provide analysis and visualisation of LiFETIME data.
-   Provide recommendations for future research based on literature review.
-   Provide comprehensive, open-source documentation of work completed, with particular attention paid to pitfalls.

### We got these comments:
- Our contingency plan was more fleshed out than our actual project proposal
> - We felt this was true, because our project proposal was still vague, which a symptom of us not really knowing what we are going to do
- Lara and Alexandre they think our contingency plan is more realistic and achievable
> - Lara was especially fond of the second point to provide analysis and visualisation of their data
> - From there we could provide recommendations for future research, alongside documentation


