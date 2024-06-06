This document summarises our key thoughts and questions for further research after working on this project for 3 weeks, and is based off the project summary image in the main repo. This section does not contain citations, as its intended as a reflection of our discussions and our own original thoughts on the matter. All information that is not speculation or a question is contained in the papers linked in the main research section.

# Data Sources
- Cycling Data
  - Performed at CC/CV
    - Uncertain whether this can truly capture the highly non-linear degradation. Current research struggles to train models on this. The lack of variety in the data may be why they're struggling to generalise, but this is speculative.
- In-use devices/Field Testing
  - How should this be gathered? Are manufacturers interested? Is crowdsourcing data possible? Could a standardised open source dataset be made with software people could run on their devices?
    - When I (Joe) suggested tools like this, it was noted by LiFETIME that tools like Windows battery tool can only access whole pack info, not individual cells.
  - Manufacturers already use ML (see BatteryML + Tesla and Apple) to give range or life estimates. They have this in-use data already... Therefore a case could be pitched to manufacturers of a mutually-beneficial arrangement in which data is shared, and they get to improve their ESG reporting or open a secondary market for the recycling of their products. Even a scenario where this is completely private and closed off by the manufacturer is more desirable than the current scenario.
- EIS samples -> see Data Processing.
- Unresearched idea: simulate real world use in tests? Use probablistic means to simulate real-world loading and a variety of conditions?

## Data Processing
- ICA -> Requires slow cycling data.
- EIS
  - More practical, but does it actually capture more of the cell's characteristic than ICA and cycling?

## Data Tradeoffs
Cost of acquisition vs inferrable data per datapoint is an important consideration for all of the above, especially when using ML.

# Definining "End of Life"
We care about Wh output due to voltage fade, but Ah is the standard metric for capacity. We suggest using Wh for future research.
What we wish to infer is
- What's the current SoH in a given application?
- What does the future SoH look like in this application.

Some work has gone into predicting the point at which the rate of change of SoH changes (see papers on Knee prediction). One issue with the "knee characteristic" is that there are many possible pathways to the same measured degradation. Possible simplified metrics that could come from this are:
- Time to knee
- Simple binary classification of whether the cell has reached the knee or not.
  - However this risks the knee occuring shortly after the test.

Alternatively the capacity in Wh(t) could be predicted.
Since predictions of future life are based off of the load, we must either standardise the load (which the Microsoft BatteryML paper remarks is a bit odd, since we're using a standardised load case to predict lifespan in very unstandardised load cases) or we need the future load/appliciation to be an integral part of the model. This is precisely why battery modelling is so difficult.

## What we decided to try
1. Use EIS data -> create an ECM which has the same EIS characteristic.
2. Fit the ECM.
3. Relate this ECM to failure characteristics or capacity degradation. Possibly using a "probaility of mode of failure" classifier model.

## Previous Modelling Attempts
Most notable is Microsoft BatteryML, where statistical methods performed best. ML methods suffered from large instantiation errors.
Unsupervised learning approaches may be worthwile.

# What are the antecedents of degradation?
- Charge/Discharge rate.
- Depth of discharge
- Cell chemistry
- Temperature -> Possibly only affects rate, not mechanisms. Also can be inferred from charge data without needing additional sensors (Oxford 2020)
- Age
- Time spent at full charge
## What are the internal mechanisms
- Delithiation
- SEI plate growth
- Others that are less significant...
## What are the symptoms?
- High internal resistance -> high temp -> combustion in worst case. (didn't observe this much in lit review.)
- Voltage fade
- Capacity Loss