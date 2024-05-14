## Analysis of Lithium-Ion Battery Models Based on Electrochemical Impedance Spectroscopy.
*Westerhoff, U., Kurbach, K., Lienesch, F. & Kurrat, M. Analysis of Lithium-Ion Battery Models Based on Electrochemical Impedance Spectroscopy. Energy Technol. 4, 1620–1630 (2016).*
###### What does the paper do?
- Presents and evaluates equivalent circuit models based on accuracy (based on difference between simulated and measured impedance spectra) and parameterization time.
- Impedance spectra measured at different states of
	- Charge
	- Health
	- Temperature
- Parameters extracted using least-squares and the [Levenbery-Marquardt](https://en.wikipedia.org/wiki/Levenberg%E2%80%93Marquardt_algorithm) algorithm.
###### Results
- 2 RC + 1 R element sufficient for lower dynamics.
- 5 RC or a constant phase element promising for larger dynamics or diagnostics.
#todo read the rest

## Best practices for incremental capacity analysis.
*Dubarry, M. & Anseán, D. Best practices for incremental capacity analysis. Front. Energy Res. 10, (2022)*
There is a 2023 correction to this article, where they had accidentally placed figure 12 twice.
- Incremental capacity analysis $\frac{dQ}{dV} = f(V)$, first introduced by [[#Bloom-2005]] can identify battery degradation modes.
- Current, voltage (things we already sense) => material chemistry/thermo => state of battery.
- Analysis is chemistry dependent  -> unknown generality -> Literature is a "minefield" according to [[[#Xu-2022]]]
- Article provides synthetic and real training set.
#todo unfinished

### More on ICA
[ICA - Lucas Albuquerque.pdf](https://github.com/Technology-for-the-Poorest-Billion/2024-LiFETIME/files/15310935/ICA.-.Lucas.Albuquerque.pdf)

# Further Reading
## Xu-2022
*Xu, K. (2022). Navigating the minefield of battery literature. Commun. Mat. 3(1), 31. doi:10.1038/s43246-022-00251-5*

## Incremental capacity analysis / Differential Voltage
### Bloom-2005
Bloom, I., Jansen, A. N., Abraham, D. P., Knuth, J., Jones, S. A., Battaglia, V. S., et al. (2005). Differential voltage analyses of high-power, lithium-ion cells: 1. Technique and application. J. Power Sources 139 (1–2), 295–303. doi:10.1016/j. jpowsour.2004.07.021 

## Electrochemical Impedance Spectroscopy

* Detects the electrochemical reaction happening in the battery
* Apply an electric signal with various frequencies to the battery system
* Output is a spectrum with a real and imaginary part
* Captures change in resistance of the battery
* EIS spectrum is a nyquist plot as a function of frequency
* It is non-invasive to obtain spectrum, i.e. no damage to battery
* Quick, 10-15 minutes, real-time

EIS spectrum changes with cycle number, making it a good indicator of degradation and SOH (State of Health)

EIS data is interpreted using an ECM, using a parametric model
Different ECM for each battery system

## Key degradation modes of Lithium-ion batteries:

**LLI:** Loss of lithium inventory
**LAM:** Loss of active materials
**ORI:** Ohmic resistance increase
**FRD:** Faradic Rate Degradation

**SEI layer formation**
* Permanently binds some Li
* Reduces capacity as less Li+ available to move

**Lithium plating**
* Occurs when charging at cold temperatures or fast charging
* Graphite can’t accept the Li+ well or quickly enough so Li builds up as a plate
* This can lead to dendritic formation which can even stretch across the electrolyte and through the separator to cause short circuiting

**Particle fracture**
* Caused by thermal cycling
* Opens up more surface area for SEI to occur leading to more capacity loss

**Structural disordering**
* Happens in the presence of moisture
* Electrolyte reacts to form acidic HF
* This acid then reacts with the lithium oxide at the cathode, causing loss of electrolyte and reducing Li availability

![](https://pubs.rsc.org/image/article/2021/CP/d1cp00359c/d1cp00359c-f1_hi-res.gif)

Reference: Edge, Jacqueline & O'Kane, Simon & Prosser, Ryan & Kirkaldy, Niall & Patel, Anisha & Hales, Alastair & Ghosh, Abir & Ai, Weilong & Chen, Jingyi & Jiang, Jason & Li, Shen & Pang, Mei-Chin & Bravo Diaz, Laura & Tomaszewska, Anna & Marzook, Mohamed & Radhakrishnan, Karthik & Wang, Huizhi & Patel, Yatish & Wu, Billy & Offer, Gregory. (2021). Lithium Ion Battery Degradation: What you need to know. Physical Chemistry Chemical Physics. 23. 10.1039/D1CP00359C. 
## Predicting the "Knee" in battery degradation
https://iopscience.iop.org/article/10.1149/1945-7111/ac6d13
- "Knee" is the point where rapid capacity degradation begins.
- Some mechanisms are easily detected via electrochemical measurement (3/6)
- The other 3 are more difficult, more work needed.
- Knee => End of Life. Reverse is not true, as cell can reach 80% whilst still having plenty of operational life left (ie not having reached the knee).
- ML should be able to predict the first 3, other methods have been reasonably successful at predicting the knee.
- Further reading -> What does the post-knee behaviour look like and is the cell still usable post-knee? If it isn't usable post-knee then knee prediction can be used as a definition of end-of-life.
-> Read https://www.sciencedirect.com/science/article/pii/S2666546820300069 once post-knee behaviour known. Could be useful in informing ML approaches to knee prediction.

## Some initial thoughts on applying ML to this problem:

**Microsoft have done it!**

- Report goes through A LOT of methods and how they performed

[2310.14714v5.pdf](https://github.com/Technology-for-the-Poorest-Billion/2024-LiFETIME/files/15310474/2310.14714v5.pdf)

https://www.microsoft.com/en-us/research/publication/batteryml-an-open-source-platform-for-machine-learning-on-battery-degradation/


* Data from ~30 lithium ion batteries being charged and discharged until degradation from an experiment 
* We need a variable for degradation
> * State of Health (SOH): current capacity/ original capacity
* We need some understanding of how different failure modes change the readings and the rate of degradation
* Can apply ML to unsupervised learning for a broad approach or use inference to obtain ECM parameters (more likely option)

Objective: We want to be able to take a battery that has been used and tell how much it has degraded from a small sample of charging data from that battery.

A battery is a nonlinear, time-invariant system, so we need a non-linear approach such as GPs, NNs, GBM etc.

**An interesting paper that used GPs:**

[s41467-020-15235-7 (1).pdf](https://github.com/Technology-for-the-Poorest-Billion/2024-LiFETIME/files/15292560/s41467-020-15235-7.1.pdf)

Zhang, Y., Tang, Q., Zhang, Y. et al. Identifying degradation patterns of lithium ion batteries from impedance spectroscopy using machine learning. Nat Commun 11, 1706 (2020). https://doi.org/10.1038/s41467-020-15235-7

A talk and GitHub link for this group:
https://youtu.be/_lkkm3CHuJA?si=D884nAByqnKl3JT3
https://github.com/rochan17/degradation-patterns-of-lithium-ion-batteries-from-impedance-spectroscopy

