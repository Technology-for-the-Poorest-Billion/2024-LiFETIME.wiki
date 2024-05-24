## Meeting 12/05/2024
##### Attendees:
Cambridge University: Amy Gibbon, Joseph Garvey 
LiFETIME: Nicolas Spiesshofer, Robert Petrie

##### What has LiFETIME already done?
- Performed ICA on the open-source Oxford dataset.
  - Noise smoothed with a Gaussian filter.
- There was a clear relationship between the position and value of the ICA/SoH curve.
- GP model was applied -> predictions had very low mean error

##### Data:
- 1st tests (July) conducted without temperature control. Subsequent tests had temp. control.
- LiCO cells cycled 20 times.
- LiFeP cells cycled 50 times.

##### Discussing a path forward:
- Rob wants a model with clear physical relation, but that is simple.
We need to focus on feasibility when looking at the literature; What data did they use and do we have that data?
- Benefits of EIS vs ICA? Unknown.
- Assume something like off grid energy storage for future use case

##### Python packages to consider:
GP, PyBamm
___
## Email 14/05/2024
- Nicolas shares dataset via onedrive.
- Naming scheme:
  - RS: Lithium iron phosphate chemistry (RS Pro)
  - NX: Lithium iron phosphate chemistry (Enix)
  - SG: Lithium cobalt oxide chemistry (Samsung)
  - "So, SG004 is the Samsung battery, battery ID 4 that we tested."
___
## Meeting 20/05/2024
##### Attendees:
Cambridge University: Amy Gibbon, Joseph Garvey 
LiFETIME: Robert Petrie

##### Our progress
- We have plotted the EIS data.
- Amy interpolated the data to generate a full dataset with EIS data for every cycle for the NX battery (Linear Interpolation)
- Amy plotted the cycle data
- We gave our initial proposal to Alexandre

##### What we are now stuck on:
- ***Do 2108, 2401, 3107 refer to dates? If yes, which year are they in (is the January date after August?).*** The 2401 marked tests are all performed on batteries that have also been tested in the 2108 test, does this mean that cycle 1 from 2401 is actually cycle X+1, where X is the total number of cycles the battery is put through in the 2108 test? When looked at the NX001 data we found that there was a big jump from the last cycle of the 2108 test to the first cycle of 2401, so does this mean there was degradation between the two dates? 
  - **Does the date convention work as we thought?** Probably. 
  - **Is the Jan test in the following year?** Probably. `Robert to check.` 
  - **Is Amy's theory about the SG cell being aged correct?** Robert suspects natural degradation from being left at or close to fully charged. 

- ***The EIS test is performed twice for each cycle - why?*** (Didn't get answered)
  - **Answer:** It's a frequency sweep downwards both times. 
Is this possibly due to the larger degradation seen per cycle or is it due to noise in doing the same reading twice EIS. ~10% difference between cycles, which is fairly substantial. The time difference (order of hours) between the cycles would perhaps indicate that one EIS cycle was performed on the charge, whilst the other was performed on the discharge. If this is true, then the level of charge needs to be taken into account as well as the state of health. What was the state of charge when these tests were performed? Charge to 33, EIS, 66, EIS, 100 EIS and do the same on discharge. How do we know which item corresponds to which test? Nick may need to advise on this. It was interesting that the tests for the same cycle were so far apart for the SG batteries.

- **How did you guys calculate capacity over cycles (i.e. which current data did you use to calculate capacity)?**
  - mAh vs Wh for capacity...
  - Current for each cycle looks different
  - Will the cycling pattern affect the EIS?
**Answer** There's no reason not to use Wh as a more realistic standard. It's just convention that Ah is used. Integrate the discharge cycle only due to charging losses.
- **Do you have any documentation of the work you did before - is the code you used to process the Oxford data available online?**
  - **Answer** Robert will check whether code needs to be kept private. Is likely to be kept open source. We will be sent the source code used in the original project.

- **What do you do with the ECM once you've found it and fit its parameters using the EIS?**
  - The parameters of the ECM are non-static. i.e EIS changes with cycle number, so surely then the ECM would have to change with cycle number too?
- (Amy) All I can find about getting from EIS to SOH is through machine learning. In particular, I found that Long Short-Term Memory (LSTM) architecture is often used to predict the degradation curve of a cell on the basis of the EIS measurement. 
  
**So what do we do once we have the ECM parameters? Some have used deep-learning, but how do we do this without. The model is constant for a given chemistry, but the parameters will change as the battery ages.**
One use of the ECM is to generate more cycling data synthetically - ie. once you have the parameters you can run the ECM in a simulation and take readings. 
1. Unknown cell 
2. Run EIS
3. Infer your ECM model parameters
4. Repeat this after a cycle and see how its degraded.
  
**Potential Method**
Model holds a dataset of EIS curves and ECMs. One EIS test is taken from the cell and its features can be related to the degradation modes via the ECM, since the components of the ECM represent physical aspects of the cell. We would be able to see the percentage deviation from an ideal parameters of an ideal ECM, and our model would output whether this is significant, and what it means in terms of degradation modes. Ie. if modes of degradation can be identified this can be a simple assessment of future cell life (ie is it failing suddenly or gradually)? + add where it is in its lifetime. "10-point health check". Could a classifier be used for this? "70% chance of anode degradation". 

_**Objective Two:** Building on the knowledge gained from literature, develop a model suitable for practical analysis of real-world cells. The goal here is to produce a model which captures the complexity of Li-Ion cells well enough for sufficiently accurate modelling (you will need to decide what ‘sufficient’ means), without being so complex that it’s either highly specific to one cell, or impractical to measure/infer parameters from a cell. This could be achieved by replicating/combining elements of models from literature or developing a novel model._

- I think we can conclude that this objective is not possible in our time frame. 
- 'Without being so complex that it’s either highly specific to one cell', the EIS plots differ SO much between different cell types. My instinct from seeing the plots is that the inaccuracy would be unacceptable if we tried to fit a single ECM to both the NX and SG battery types. 
- What would be achievable is finding an ECM for one of the battery types, and finding the error when it is applied to other battery types.

##### Feedback from Initial Prosposal
###### Potential Objectives
-   Replicate existing study on new dataset.
-   Provide analysis and visualisation of LiFETIME data.
-   Provide recommendations for future research based on literature review.
-   Provide comprehensive, open-source documentation of work completed, with particular attention paid to pitfalls.

**It was felt that our continegency plan was more fleshed out than our actual project proposal.**
- We agreed with this -> Our project proposal was still vague, which is a symptom of us not really knowing what we are going to do
Lara and Alexandre they think our contingency plan is more realistic and achievable.
- Lara was especially fond of the second point to provide analysis and visualisation of their data
- From there we could provide recommendations for future research, alongside documentation

**Feedback from Robert:** Everything we have mentioned would be useful, as opposed to "busy work"/for the sake of it, as LiFELINE haven't had time to analyse the data themselves. Any insights or research that can be provided would be greatly appreciated. Even a non-functional model that proves an approach is incorrect is still useful. Replicating an existing process is a pretty promising idea as would avoid "reinventing the wheel". Find a paper that gives a solid methodology. This would give an insight into how replicable other's results are on a new dataset, as Robert notes that most of the existing research is overly specific to the dataset that they have studied. 

### Goals / Action Items
- Try a method on a small realistic dataset if we have time, but otherwise ignore the non-ideal cycling behaviour that real cells are subjected to. 
- Applicability of a general ECM? -> Fit to one, see if it works on another and cut the 2nd cell chemistry from the project if we can't make it work. This is still useful to them as it would affect their hardware design. EIS is more difficult from the hardware design.
- Regarding general goals "Be guided by what is most practical - whatever's (generally) useful is useful for us".
___
# Emails 20/05/24-22/05/24
- Amy asks for clarification regarding testing timeline, EIS testing procedure and previous code.The idea of generating synthetic ECM data is proposed, enabling both current capacity and degradation modes to be estimated from a single EIS reading.
- Nicolas clarifies:
  - January tests took place in 2024, July and August in 2023.
  - Thus, the true cycle number for the January tests needs to account for the tests conducted the previous year.
  - EIS process: 
    - Cell fully discharged.
    - Charged to 33%
    - EIS measurement taken.
    - Charged to 66%
    - EIS Measurement taken.
  - EIS characteristics differed across states of charge.
  - Code they used should be on their Github.
- Rob notes that Amy's idea should take into account that the model parameters will change as the cell discharges.
___
# Meeting 24/05/24
##### Attendees:
Cambridge University: Amy Gibbon, Joseph Garvey 
LiFETIME: Nicolas Spiesshofer, Alec Sargood, Robert Petrie

##### Agenda:
- Discrepancies in the data (every 20th cycle has anomalies, is this the EIS?)
- Access to LiFETIME's GitHub and previous work
- Present our progress, and inform the team of our planned next steps
- Discuss current issues with ECMs
  - We managed to fit data to a model using impedance.py, which is streamlined for the application, but it is very slow for complex circuit models. Unless there's a way to speed it up, it probably won't be the best option to use.
  - Discuss BatteryML and PyBamm
##### Tasks:
1. Clean, process and visualise all data. See EIS_analysis.ipynb and General_analysis.ipynb for this. `DONE`
1. Choose an ECM, using literature and our EIS data. We can just replicate an ECM from literature, or create a unique one to match our EIS data.
1. Get a good picture of how each ECM component links to a physical aspect of the cell through literature review. Document this well.
1. Have a go at fitting the parameters of the ECM for a single SOC, cycle number and battery type
1. Investigate whether the ECM is valid for the other battery types, find the error quantitively 
1. Investigate how the parameters change with SOC and cycle number
1. Develop an algorithm that takes an EIS spectrum, fits the parameters of the ECM found earlier, and returns the error between the expected parameters and the actual parameters. Use the research on the physical link between ECM components and cell components to output an indication of what areas of the cell have unusual readings and therefore may be degrading, and to what extent. This may be tricky without any data for this, so we might need to find some online or create some.
1. Investigate whether it is possible to estimate current capacity of a cell from a single EIS reading, by finding the ECM and virtually cycling the model, producing a curve, and calculating capacity from that. This could be really powerful if possible, but would require strong understanding of how the model parameters change as the cell charges/discharges.

##### Minutes:
##### Post-Meeting Actions:

Meeting Notes
20 fast charge cycles @ 1C ~2600mAh
Slow is C/5 Discharge @ 1C
19 fast (1C or 2.6A), 1 slow cycle (C/5, 520mA), EIS (33%,66%), discharge, repeat
look at the chat from the last meeting -> higher resolution
after is the EIS analysis 
offset in the cycle numbers needs to be corrected and sent back

access to github code and methodology
post-project Alec and another guy wanted to investigate more sophisticated methods
one of the problems they found -> regression curves sensitive to dataset temperature, chemistry -> the very things you want your model to be agnostic to
another framework

they did their hand selected stuff for the sake of submittal but long term so unsupervised would be a long-term goal

-presented the EIS results to the team.
- addressed the effective cycle number gap between january and july. 
- what charge was the cell left at?

how much has the capacity dropped?

explained the linear interpolation of the EIS data
explains the package used to fit ECM data.
they asked what the difference between the models are?

Amy explained how well the different models fit, their generality and specificity, and the challenges of ensuring the model has realistic circuit values.
amy is asked why the range of her predictive models is limited. is it a plotting eroror or is the model not taking the fit.

alec asks whether we consider this lower range if the model is bound by realistic circuit values. 

examples elsewhere in science where different models are used for different parts of the curve. there's no reason to limit the model. at certain parameter ranges you swap them?

what would be in a cell that is predominantly inductive
what frequency range are we running?
Inductive effects can likely be neglected -> rewrite what robert.

18650 without charging protection
stuck in the local minima because the curve......
but also whether that area is the most important
try removing some of the data artificially to reduce this mid region overfit

Robert thinks that the high frequencies are more susceptible to errors but that the LifePO4 cell. 

robert suggests that looking at the generality/value tradeoff is well worth focussing on in the report. eg. min degree of complexity required to be useful.
frequency and magnitude was included in the data

check that kabla would be fine with final report in jupyter format.

(What about the LiFEPO4 cells?)
assess the accuracy of capacity analysis.

1st NX cell august and January

- Figure out sampling frequency using manual
- Misnamed file? Email Nicolas if this is the case


#todo rewrite in legible format